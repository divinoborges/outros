# IU Confere na pipeline — Especificação

| | |
|---|---|
| **Time** | SDD Foundry |
| **Produto** | IU Confere |
| **Data** | 03/12/2026 |
| **Status** | Proposta para validação em um único repositório |

## 1. Objetivo

Rodar o IU Confere como uma etapa do GitHub Actions quando um PR vai para a `main`. A etapa pede a validação, aguarda e publica o relatório de aderência em Markdown, conciliando PR, PRD e GMUD.

Requisitos que guiaram o desenho:

- **Nenhum script no projeto.** Toda a lógica fica em um workflow reutilizável; cada repositório tem só um arquivo de chamada.
- **A pipe se autentica sozinha** na API do IU Confere.
- **O worker continua sendo worker.** A pipe não executa o IU Confere, só dispara e mostra o resultado.
- **Validação isolada.** Funciona em um repositório só, sem alterar o template da esteira.

Fora do escopo deste documento: o MCP do IU Confere para uso sob demanda pelo agente do dev.

## 2. Como funciona

1. Um PR para a `main` é aberto, atualizado ou tem a descrição editada.
2. O workflow `IU Confere` dispara, em paralelo com a esteira oficial.
3. A etapa obtém um token (OIDC do GitHub Actions ou secret) e chama `POST /validacoes` com os dados do PR.
4. A API grava o pedido no bucket e devolve um ID.
5. O evento do S3 aciona o worker do IU Confere.
6. O worker extrai o ID do PRD e o da GMUD da descrição do PR, busca o PRD, o diff do PR e a GMUD, roda o grafo e grava o relatório.
7. A etapa consulta `GET /validacoes/{id}` até o relatório ficar pronto.
8. O Markdown é publicado no resumo do job, em um comentário no PR e como output do workflow.

A etapa aparece como um check separado no PR, chamado "IU Confere". Ela não entra como estágio dentro da pipe do template.

## 3. Arquivos

Os dois arquivos ficam em `.github/workflows/`.

| Arquivo | Onde fica | Papel |
|---|---|---|
| `iu-confere.yml` | Em cada repositório consumidor | Gatilho e chamada |
| `iu-confere-reusable.yml` | Hoje no próprio repositório; depois em um repositório central | Toda a lógica |

### 3.1 `iu-confere.yml` (arquivo de chamada)

```yaml
# IU Confere - arquivo de chamada
#
# E o unico arquivo que um repositorio consumidor precisa ter. Roda quando um
# PR para a main e aberto, atualizado ou tem a descricao editada, em paralelo
# com a esteira oficial.

name: IU Confere

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, edited]

permissions:
  contents: read
  id-token: write        # a pipe se autentica na API com o token OIDC do GitHub
  pull-requests: write   # para comentar o relatorio no PR

concurrency:
  group: iu-confere-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  confere:
    # Em validacao: o reutilizavel fica no proprio repositorio.
    # Quando for para o template, troque por:
    #   uses: SUA-ORG/SEU-REPO-CENTRAL/.github/workflows/iu-confere-reusable.yml@v1
    uses: ./.github/workflows/iu-confere-reusable.yml
    with:
      api_url: ${{ vars.IU_CONFERE_API_URL }}
      runs_on: '"ubuntu-latest"'   # troque pelo runner da esteira, ex.: '["self-hosted","linux"]'
      bloquear: false              # modo informativo durante a validacao
    secrets:
      api_token: ${{ secrets.IU_CONFERE_TOKEN }}   # opcional; sem ele, usa OIDC
```

### 3.2 `iu-confere-reusable.yml` (workflow reutilizável)

Dependências no runner: `bash`, `curl` e `jq`.

```yaml
# IU Confere - workflow reutilizavel
#
# Toda a logica fica aqui: autentica, chama a API do IU Confere, aguarda o
# relatorio de aderencia e publica o Markdown (resumo do job, comentario no PR
# e output). Os repositorios consumidores so precisam de um arquivo de chamada
# (veja iu-confere.yml); nenhum script precisa existir no projeto.
#
# Dependencias no runner: bash, curl e jq.

name: IU Confere (reutilizável)

on:
  workflow_call:
    inputs:
      api_url:
        description: URL base da API do IU Confere (sem barra no final).
        required: true
        type: string
      runs_on:
        description: >-
          Runner em JSON. Ex.: '"ubuntu-latest"' ou '["self-hosted","linux"]'.
          Use o mesmo runner da esteira se a API for interna.
        required: false
        type: string
        default: '"ubuntu-latest"'
      timeout_minutes:
        description: Tempo maximo do job, em minutos.
        required: false
        type: number
        default: 15
      poll_seconds:
        description: Intervalo entre consultas ao resultado, em segundos.
        required: false
        type: number
        default: 15
      bloquear:
        description: >-
          false (padrao) = modo informativo, o job nunca falha, so avisa.
          true = o job falha se a entrega nao for aderente, se der erro ou
          se o tempo esgotar.
        required: false
        type: boolean
        default: false
      comentar_no_pr:
        description: Publica o relatorio como comentario no PR (atualiza o mesmo comentario a cada execucao).
        required: false
        type: boolean
        default: true
      oidc_audience:
        description: Audience do token OIDC do GitHub, usado quando nenhum api_token e informado.
        required: false
        type: string
        default: iu-confere
    secrets:
      api_token:
        description: >-
          Token fixo para a API (opcional). Se vazio, a pipe se autentica com
          o token OIDC do proprio GitHub Actions.
        required: false
    outputs:
      resultado:
        description: aderente | nao_aderente | sem_veredito | erro | tempo_esgotado
        value: ${{ jobs.confere.outputs.resultado }}
      validacao_id:
        description: ID da validacao devolvido pela API.
        value: ${{ jobs.confere.outputs.validacao_id }}
      relatorio_md:
        description: Relatorio de aderencia em Markdown.
        value: ${{ jobs.confere.outputs.relatorio_md }}

jobs:
  confere:
    name: IU Confere
    runs-on: ${{ fromJSON(inputs.runs_on) }}
    timeout-minutes: ${{ inputs.timeout_minutes }}
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    outputs:
      resultado: ${{ steps.validar.outputs.resultado }}
      validacao_id: ${{ steps.validar.outputs.validacao_id }}
      relatorio_md: ${{ steps.validar.outputs.relatorio_md }}
    steps:
      - name: Validar aderência ao PRD
        id: validar
        shell: bash
        env:
          API_URL: ${{ inputs.api_url }}
          API_TOKEN: ${{ secrets.api_token }}
          OIDC_AUDIENCE: ${{ inputs.oidc_audience }}
          TIMEOUT_MIN: ${{ inputs.timeout_minutes }}
          POLL: ${{ inputs.poll_seconds }}
          BLOQUEAR: ${{ inputs.bloquear }}
          PR_NUMERO: ${{ github.event.pull_request.number }}
          PR_TITULO: ${{ github.event.pull_request.title }}
          PR_DESCRICAO: ${{ github.event.pull_request.body }}
          PR_URL: ${{ github.event.pull_request.html_url }}
          BRANCH_ORIGEM: ${{ github.event.pull_request.head.ref }}
          BRANCH_DESTINO: ${{ github.event.pull_request.base.ref }}
          COMMIT_SHA: ${{ github.event.pull_request.head.sha || github.sha }}
          RUN_URL: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
        run: |
          set -euo pipefail

          RELATORIO="$RUNNER_TEMP/iu-confere-relatorio.md"
          RESP="$RUNNER_TEMP/iu-confere-resposta.json"
          : > "$RELATORIO"
          API="${API_URL%/}"
          ID=""

          # Encerra o job: publica o Markdown e decide se passa, avisa ou falha.
          encerrar() {  # $1 = resultado, $2 = mensagem
            local resultado="$1" mensagem="$2" delim
            if [ ! -s "$RELATORIO" ]; then
              printf '## IU Confere\n\n%s\n' "$mensagem" > "$RELATORIO"
            fi
            cat "$RELATORIO" >> "$GITHUB_STEP_SUMMARY"
            delim="IU_CONFERE_$(date +%s%N)"
            {
              echo "resultado=$resultado"
              echo "validacao_id=$ID"
              echo "relatorio_md<<$delim"
              cat "$RELATORIO"
              echo
              echo "$delim"
            } >> "$GITHUB_OUTPUT"
            if [ "$resultado" = "aderente" ]; then
              echo "$mensagem"
              exit 0
            fi
            if [ "$BLOQUEAR" = "true" ]; then
              echo "::error title=IU Confere::$mensagem"
              exit 1
            fi
            echo "::warning title=IU Confere::$mensagem"
            exit 0
          }

          # Token da chamada: o secret, se informado; senao o OIDC do GitHub
          # (renovado a cada chamada, porque expira em poucos minutos).
          token() {
            if [ -n "${API_TOKEN:-}" ]; then
              printf '%s' "$API_TOKEN"
              return 0
            fi
            if [ -z "${ACTIONS_ID_TOKEN_REQUEST_URL:-}" ]; then
              return 1
            fi
            curl -sS --fail --max-time 30 \
              -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
              "${ACTIONS_ID_TOKEN_REQUEST_URL}&audience=${OIDC_AUDIENCE}" | jq -r '.value'
          }

          if [ -z "$API" ]; then
            encerrar erro "A URL da API do IU Confere não foi configurada (input api_url)."
          fi
          if ! TOKEN="$(token)" || [ -z "$TOKEN" ]; then
            encerrar erro "Não foi possível autenticar: informe o secret api_token ou dê a permissão id-token: write ao workflow."
          fi

          # 1. Inicia a validacao
          PAYLOAD=$(jq -n \
            --arg repositorio "$GITHUB_REPOSITORY" \
            --arg pr_numero "$PR_NUMERO" \
            --arg pr_titulo "$PR_TITULO" \
            --arg pr_descricao "$PR_DESCRICAO" \
            --arg pr_url "$PR_URL" \
            --arg branch_origem "$BRANCH_ORIGEM" \
            --arg branch_destino "$BRANCH_DESTINO" \
            --arg commit_sha "$COMMIT_SHA" \
            --arg run_url "$RUN_URL" \
            '{origem: "github-actions", repositorio: $repositorio,
              pr_numero: ($pr_numero | tonumber? // null), pr_titulo: $pr_titulo,
              pr_descricao: $pr_descricao, pr_url: $pr_url,
              branch_origem: $branch_origem, branch_destino: $branch_destino,
              commit_sha: $commit_sha, run_url: $run_url}')

          HTTP=$(curl -sS -o "$RESP" -w '%{http_code}' --max-time 60 -X POST "$API/validacoes" \
            -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
            --data "$PAYLOAD") || HTTP=000
          if [[ ! "$HTTP" =~ ^2 ]]; then
            encerrar erro "A API do IU Confere respondeu HTTP $HTTP ao iniciar a validação."
          fi
          ID=$(jq -r '.id // empty' "$RESP" 2>/dev/null || true)
          if [ -z "$ID" ]; then
            encerrar erro "A API do IU Confere não devolveu o ID da validação."
          fi
          echo "Validação iniciada: $ID"

          # 2. Aguarda o resultado
          LIMITE=$(( TIMEOUT_MIN * 60 - 90 ))
          if [ "$LIMITE" -lt 30 ]; then LIMITE=30; fi
          INICIO=$(date +%s)
          FALHAS=0
          ETAPA_ANTERIOR=""
          while :; do
            TOKEN="$(token || true)"
            HTTP=$(curl -sS -o "$RESP" -w '%{http_code}' --max-time 60 "$API/validacoes/$ID" \
              -H "Authorization: Bearer $TOKEN") || HTTP=000
            if [[ "$HTTP" =~ ^2 ]]; then
              FALHAS=0
              STATUS=$(jq -r '.status // empty' "$RESP" 2>/dev/null || true)
              case "$STATUS" in
                concluido)
                  jq -r '.relatorio_md // empty' "$RESP" > "$RELATORIO"
                  ADERENTE=$(jq -r '.aderente | tostring' "$RESP")
                  if [ "$ADERENTE" = "true" ]; then
                    encerrar aderente "Entrega aderente ao PRD."
                  elif [ "$ADERENTE" = "false" ]; then
                    encerrar nao_aderente "O relatório aponta pontos não aderentes ao PRD. Veja o resumo do job."
                  fi
                  encerrar sem_veredito "A validação terminou sem informar se a entrega é aderente."
                  ;;
                erro)
                  MSG=$(jq -r '.mensagem // "sem detalhes"' "$RESP")
                  encerrar erro "O IU Confere não conseguiu concluir a validação: $MSG"
                  ;;
                *)
                  ETAPA=$(jq -r '.etapa // empty' "$RESP" 2>/dev/null || true)
                  if [ -n "$ETAPA" ] && [ "$ETAPA" != "$ETAPA_ANTERIOR" ]; then
                    echo "Em andamento: $ETAPA"
                    ETAPA_ANTERIOR="$ETAPA"
                  fi
                  ;;
              esac
            else
              FALHAS=$(( FALHAS + 1 ))
              echo "Consulta falhou (HTTP $HTTP), tentativa $FALHAS de 5."
              if [ "$FALHAS" -ge 5 ]; then
                encerrar erro "A API do IU Confere ficou indisponível durante a consulta (HTTP $HTTP)."
              fi
            fi
            if [ $(( $(date +%s) - INICIO )) -ge "$LIMITE" ]; then
              encerrar tempo_esgotado "A validação $ID não terminou no tempo limite. O relatório ainda pode ser gerado; rode o job de novo para consultar."
            fi
            sleep "$POLL"
          done

      - name: Comentar o relatório no PR
        if: ${{ !cancelled() && inputs.comentar_no_pr && github.event.pull_request.number }}
        continue-on-error: true
        shell: bash
        env:
          GH_TOKEN: ${{ github.token }}
          PR_NUMERO: ${{ github.event.pull_request.number }}
          RUN_URL: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
        run: |
          set -euo pipefail

          RELATORIO="$RUNNER_TEMP/iu-confere-relatorio.md"
          CORPO_JSON="$RUNNER_TEMP/iu-confere-comentario.json"
          if [ ! -s "$RELATORIO" ]; then
            echo "Sem relatório para comentar."
            exit 0
          fi

          # O marcador permite atualizar sempre o mesmo comentario.
          MARCA='<!-- iu-confere -->'
          CORPO=$(head -c 60000 "$RELATORIO")
          if [ "$(wc -c < "$RELATORIO")" -gt 60000 ]; then
            CORPO="$CORPO"$'\n\n'"_Relatório truncado. Versão completa: ${RUN_URL}_"
          fi
          jq -n --arg body "$MARCA"$'\n'"$CORPO" '{body: $body}' > "$CORPO_JSON"

          BASE="$GITHUB_API_URL/repos/$GITHUB_REPOSITORY"
          gh_api() {
            curl -sS --fail --max-time 60 \
              -H "Authorization: Bearer $GH_TOKEN" \
              -H "Accept: application/vnd.github+json" "$@"
          }

          EXISTENTE=$(gh_api "$BASE/issues/$PR_NUMERO/comments?per_page=100" \
            | jq -r --arg m "$MARCA" '[.[] | select(.body | contains($m))][0].id // empty')
          if [ -n "$EXISTENTE" ]; then
            gh_api -X PATCH "$BASE/issues/comments/$EXISTENTE" --data @"$CORPO_JSON" > /dev/null
            echo "Comentário atualizado."
          else
            gh_api -X POST "$BASE/issues/$PR_NUMERO/comments" --data @"$CORPO_JSON" > /dev/null
            echo "Comentário criado."
          fi
```

## 4. Parâmetros do workflow reutilizável

### Entradas

| Entrada | Padrão | Descrição |
|---|---|---|
| `api_url` | obrigatória | URL base da API do IU Confere |
| `runs_on` | `"ubuntu-latest"` | Runner, em JSON. Ex.: `["self-hosted","linux"]` |
| `timeout_minutes` | `15` | Tempo máximo do job |
| `poll_seconds` | `15` | Intervalo entre consultas |
| `bloquear` | `false` | `false` só avisa; `true` falha o job |
| `comentar_no_pr` | `true` | Publica o relatório como comentário no PR |
| `oidc_audience` | `iu-confere` | Audience do token OIDC |

Secret opcional: `api_token`. Se informado, tem prioridade sobre o OIDC.

A espera pelo relatório termina 90 segundos antes do `timeout_minutes`, para o job conseguir publicar o aviso de tempo esgotado. Com o padrão, são cerca de 13 minutos de espera.

### Saídas

| Saída | Descrição |
|---|---|
| `resultado` | Veredito da execução (tabela abaixo) |
| `validacao_id` | ID devolvido pela API |
| `relatorio_md` | Relatório de aderência em Markdown |

### Resultados possíveis

| `resultado` | Quando acontece | `bloquear: false` | `bloquear: true` |
|---|---|---|---|
| `aderente` | Relatório pronto e aderente | Passa | Passa |
| `nao_aderente` | Relatório pronto e não aderente | Passa com aviso | Falha |
| `sem_veredito` | Relatório pronto sem o campo `aderente` | Passa com aviso | Falha |
| `erro` | Falha de autenticação, da API ou do worker | Passa com aviso | Falha |
| `tempo_esgotado` | Relatório não ficou pronto a tempo | Passa com aviso | Falha |

## 5. Configuração no GitHub

### 5.1 Para validar em um repositório

1. Criar uma branch e copiar os dois arquivos para `.github/workflows/`.
2. Em Settings → Secrets and variables → Actions → Variables, criar `IU_CONFERE_API_URL` com a URL base da API.
3. Na mesma tela, em Secrets, criar `IU_CONFERE_TOKEN` com um token que a API aceite.
4. Em `iu-confere.yml`, trocar `runs_on` pelo runner da esteira, se a API for interna.
5. Abrir um PR dessa branch para a `main`, com o ID do PRD e o da GMUD na descrição.

O próprio PR que adiciona os arquivos já dispara o workflow. Se a API ainda não existir, o check aparece com um aviso de erro no resumo, sem barrar o merge; isso já prova que o lado do GitHub está funcionando.

### 5.2 Escopo do secret e da variável

- **No repositório:** o secret só pode ser usado por workflows daquele repositório. Qualquer pessoa com permissão de escrita pode criar um workflow que o use, mas ninguém consegue ler o valor depois de salvo. O valor da variável fica visível.
- **Na organização:** secrets e variáveis podem ser criados no nível da organização, com alcance para todos os repositórios, só privados e internos, ou uma lista selecionada. Precisa de um administrador da organização. O arquivo de chamada não muda.

### 5.3 Autenticação

| Opção | Como funciona | Quando usar |
|---|---|---|
| Token fixo | Secret `IU_CONFERE_TOKEN` enviado como `Bearer` | Validação rápida em um repositório |
| OIDC | A pipe pede um token ao GitHub Actions e a API valida | Uso global, pelo template |

Com OIDC nenhum repositório guarda segredo, e cada chamada chega identificada com o repositório de origem, o que permite liberar ou bloquear por repositório. Com um token compartilhado, a API não sabe quem está chamando e um vazamento obriga a trocar em todo lugar.

Para aceitar OIDC, a API precisa validar no token:

- a assinatura, com as chaves públicas do emissor;
- o emissor (`https://token.actions.githubusercontent.com` no github.com; em GitHub Enterprise Server o emissor é outro e precisa ser confirmado);
- a audience (`iu-confere`);
- o repositório de origem (claim `repository`).

## 6. Contrato da API

Todas as chamadas levam `Authorization: Bearer <token>`.

### 6.1 `POST {api_url}/validacoes`

Corpo enviado pela pipe:

```json
{
  "origem": "github-actions",
  "repositorio": "org/repo",
  "pr_numero": 42,
  "pr_titulo": "...",
  "pr_descricao": "... ID do PRD e da GMUD ...",
  "pr_url": "https://github.com/org/repo/pull/42",
  "branch_origem": "feature/x",
  "branch_destino": "main",
  "commit_sha": "...",
  "run_url": "https://github.com/org/repo/actions/runs/..."
}
```

Resposta esperada: qualquer HTTP 2xx com `{"id": "..."}`.

A pipe não envia o diff nem extrai os IDs. O IU Confere lê a descrição, identifica PRD e GMUD e busca o conteúdo do PR.

### 6.2 `GET {api_url}/validacoes/{id}`

| Situação | Resposta |
|---|---|
| Processando | `{"status": "em_andamento", "etapa": "texto opcional"}` |
| Pronto | `{"status": "concluido", "aderente": true, "relatorio_md": "..."}` |
| Falhou | `{"status": "erro", "mensagem": "..."}` |

A pipe tolera até 5 falhas seguidas de consulta antes de desistir. O campo `etapa` é opcional e aparece no log do job como progresso.

## 7. O que muda na API e no worker

Esta seção é uma proposta; os nomes de prefixo e de arquivo podem ser ajustados.

### 7.1 API

- **`POST /validacoes`:** valida o token, gera um ID, grava o corpo recebido em `validacoes/{id}/pr.json` e devolve o ID.
- **`GET /validacoes/{id}`:** olha o prefixo `validacoes/{id}/`. Se existe o relatório, devolve `concluido`; se existe um arquivo de erro, devolve `erro`; senão, `em_andamento`.

A API só grava e lê no bucket. Ela não fala com a fila nem com o worker.

### 7.2 Bucket

| Objeto | Quem grava | Conteúdo |
|---|---|---|
| `validacoes/{id}/pr.json` | API | Dados do PR recebidos da pipe |
| `validacoes/{id}/status.json` | Worker | Etapa atual do grafo (opcional) |
| `validacoes/{id}/relatorio.md` | Worker | Relatório de aderência |
| `validacoes/{id}/resultado.json` | Worker | Veredito (`aderente`: true ou false) |
| `validacoes/{id}/erro.json` | Worker | Mensagem de erro, se falhar |
| `prs/{id_do_prd}/{repo}-{numero}.json` | Worker | Índice dos PRs de um mesmo PRD |

### 7.3 Worker

1. Configurar o evento do S3 para o prefixo `validacoes/` chegar na fila do worker, filtrando só o `pr.json`, para o relatório gravado não disparar o worker de novo.
2. Rotear pelo prefixo: `pr.json` é validação de PR; a spec.md continua no fluxo atual.
3. Extrair o ID do PRD e o da GMUD da descrição do PR.
4. Registrar o PR no índice `prs/{id_do_prd}/`, para enxergar os outros PRs do mesmo PRD.
5. Buscar o PRD na base de artefatos, o diff do PR no GitHub e o conteúdo da GMUD.
6. Rodar o grafo comparando PRs + GMUD × PRD e gravar relatório e veredito.

O worker precisa de duas credenciais novas: uma para ler PRs no GitHub e uma para consultar a GMUD.

### 7.4 Atalho para validar rápido

Antes de mexer no worker, a API pode devolver um relatório fixo: o `POST` devolve um ID qualquer e o `GET` devolve `concluido` com um Markdown de exemplo. Isso mostra a etapa rodando no PR de ponta a ponta; depois o relatório fixo é trocado pelo worker real.

## 8. Caminho para o template

1. Mover `iu-confere-reusable.yml` para um repositório central e criar uma tag (ex.: `v1`).
2. Liberar o repositório central para ser usado pelos demais (Settings → Actions → Access).
3. Em `iu-confere.yml`, trocar a linha `uses:` por `SUA-ORG/SEU-REPO-CENTRAL/.github/workflows/iu-confere-reusable.yml@v1`.
4. Trocar o token fixo por OIDC, ou criar o secret e a variável no nível da organização.
5. Combinar com o time da esteira a inclusão do arquivo de chamada no template.
6. Mudar `bloquear` para `true` quando o time confiar no relatório.

## 9. O que foi testado

- Sintaxe dos dois workflows validada com `actionlint`.
- Os scripts foram executados contra uma API simulada em 11 cenários: aderente, não aderente (informativo e bloqueando), OIDC, sem autenticação, erro do worker, HTTP 500 ao iniciar, API instável na consulta, resposta sem veredito, URL vazia e tempo esgotado. Também foram testadas a criação e a atualização do comentário no PR.
- **Não foi testado:** uma execução real no GitHub da empresa (runner, permissões, OIDC e políticas da organização), nem a API e o worker reais, que ainda não têm esses endpoints.

## 10. Pontos em aberto

| Ponto | O que definir |
|---|---|
| Acesso à GMUD | Existe API para o worker ler o conteúdo da GMUD? |
| Formato na descrição do PR | Padrão fixo para o ID do PRD e o da GMUD, de preferência no template de PR |
| Leitura do PR pelo worker | Qual credencial o worker usa para ler diff e descrição no GitHub |
| Runner | Qual runner alcança a API interna e tem `curl` e `jq` |
| Políticas da organização | Se a pasta `.github/` é protegida ou se há restrição para criar workflows |
| Tempo de validação | Quanto o grafo leva, para ajustar `timeout_minutes` |
| Emissor do OIDC | Confirmar o emissor no GitHub da empresa |
| Critério de aderência | Qual resultado do relatório vira `aderente: false` |

## 11. Desenhos relacionados

Arquivos draw.io entregues junto com este documento:

| Arquivo | O que mostra |
|---|---|
| `SDD Foundry - Posicionamento.drawio` | A SDD Foundry entre a Plataforma de Produtização e a de Engenharia |
| `SDD Foundry - Do PRD ao consumo.drawio` | O PRD entra pela API, dispara os dois fluxos e fica disponível para consulta |
| `IU Confere - Casos de uso.drawio` | Os dois momentos de validação: no início e antes da produção |
| `IU Confere - Tres formas de acionar.drawio` | Eventos, pipeline e MCP sob demanda, com o mesmo relatório |
