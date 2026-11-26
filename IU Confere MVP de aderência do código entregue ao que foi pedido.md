# IU Confere: MVP de aderência do código entregue ao que foi pedido

## Problema

A liderança quer saber o quanto do que entra em produção corresponde ao que foi pedido. Hoje não dá para responder, porque nada liga o item de origem (PRD, feature ou história) ao código que foi entregue.

## O que o MVP faz

O IU Confere é uma aplicação web. Recebe uma lista de origens (PRD, feature ou história) e uma lista de PRs, compara os critérios de aceite com o código desses PRs e devolve um relatório de aderência. A relação é N para N: uma ou várias origens, um ou vários PRs, de um ou vários repositórios.

## Para quem

- **PM:** cliente principal. Não opera nada: recebe o link do relatório e só lê.
- **Tech lead:** opera o MVP. Informa as origens e os PRs, gera o relatório e manda o link ao PM.
- **Liderança:** patrocinadora. Acompanha só o número consolidado.

## Como funciona

1. **Entrada:** em uma tela, o tech lead informa os IDs das origens no board e os links dos PRs.
2. **Leitura das origens:** um agente lê cada origem pelo MCP do board e extrai os critérios de aceite. Se a origem for texto livre, como um PRD, ele propõe a lista numerada de critérios, que fica visível no relatório.
3. **Leitura do código:** o agente lê cada PR pela API do GitHub (descrição, diff e testes).
4. **Avaliação:** o agente classifica cada critério como atendido, parcial ou não atendido, apontando o PR, o arquivo e o teste que servem de evidência. PR que não atende nenhuma origem conta como escopo extra.
5. **Entrega:** a aplicação gera uma página de relatório com link, que o tech lead manda ao PM.

## O que o relatório traz

O relatório tem três camadas: o número em cima e a descrição só onde há problema.

- **Topo, quantitativo:** o placar, como "7 de 9 critérios atendidos", os PRs e repositórios analisados e o escopo extra (PRs da lista que não atendem nenhuma origem ÷ total de PRs). É o que a liderança consome.
- **Meio, qualitativo:** só os critérios parciais ou não atendidos, cada um com uma frase de justificativa e o link do PR. É o que o PM lê primeiro.
- **Fim, recolhido:** os critérios atendidos, com a evidência para quem quiser auditar.

Número sozinho não diz o que fazer, e texto sozinho não dá para comparar entre entregas.

## Fora do MVP

- Integração com a ferramenta de GMUD. As únicas integrações são o MCP do board e o GitHub.
- Descoberta automática de PRs. No MVP, a lista de PRs é informada à mão.
- Disparo automático a cada merge e envio automático do relatório. No MVP, o tech lead gera e manda o link.
- PM marcando desvios como combinados ou falha dentro da plataforma.
- Dashboard consolidado para a liderança.
- Bloqueio de merge ou de deploy por aderência baixa.

## Riscos e limites

- **PR não é produção:** o MVP mede os PRs informados. Ligar isso a cada GMUD fica para depois.
- **Lista de PRs incompleta:** um PR que ficou fora da lista não é avaliado, e o critério que ele atende aparece como não atendido.
- **A IA pode errar:** por isso a evidência fica sempre visível e a palavra final é do PM.
- **Critério vago gera avaliação vaga:** a qualidade do relatório depende da qualidade dos critérios de aceite.
- **Aderência alta não garante que o pedido estava certo.**

## Como validar

Antes de construir a tela, rodar o motor como uma skill de protótipo em 2 ou 3 casos já entregues e comparar o relatório com a avaliação do próprio PM. O MVP passa se o PM concordar com a maioria dos status e conseguir ler um relatório em poucos minutos.

## Pontos em aberto

- Que decisão a liderança toma quando a aderência vem baixa?
- Trabalho técnico sem item de origem (refatoração, correção de bug) conta como escopo extra ou tem um tipo próprio?
