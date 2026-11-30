# Planos

Cada plano guarda o diagnóstico, as decisões e o desenho de um assunto. O que está
construído e vale como referência fica nos docs técnicos (`docs/*.md` e
`docs/endpoints/`); o que está aberto fica na fila única,
[`PROXIMAS_EXECUCOES.md`](PROXIMAS_EXECUCOES.md).

Estado em 20/10/2026, depois da promoção da develop para a main (PR #39).

## Em aberto

| plano | assunto | o que falta |
|---|---|---|
| [`PROXIMAS_EXECUCOES.md`](PROXIMAS_EXECUCOES.md) | fila única de prioridades | itens 1 a 7 (Terraform do banco e dos buckets, avisos, burstable, série B da Azure, M13, M1) |
| [`PLANO_CICLO_DE_VIDA_DO_PRECO.md`](PLANO_CICLO_DE_VIDA_DO_PRECO.md) | o preço envelhece e a fatura o renova | P3.3 (fatura renovando preço) e P3.4 (quórum), desenhados e não construídos |
| [`PLANO_SCORE_V5_LOCKIN.md`](PLANO_SCORE_V5_LOCKIN.md) | lock-in pelo inventário e pela classe no score | `score-7rs-v5`, com o autor do PR #32 |
| [`PLANO_DECISION_SUPPORT_COMPACTO.md`](PLANO_DECISION_SUPPORT_COMPACTO.md) | `decision_support` compacto para o agente | alinhar com o time do MCP antes de expor a rota |
| [`PLANO_ALTERACOES_DE_TELA.md`](PLANO_ALTERACOES_DE_TELA.md) | mudanças de tela decididas, para o front | itens 1 (premissa 1 vCPU = 1 vCPU) e 2 (estado da reanálise na lista) |

## Entregues

Ficam como registro do porquê de cada decisão. O que sobrou de cada um está na fila.

| plano | assunto | pendência que sobrou |
|---|---|---|
| [`PLANO_ESTRATEGIA_SPRINT_TERRAFORM.md`](PLANO_ESTRATEGIA_SPRINT_TERRAFORM.md) | mapa da sprint de Terraform e decisões do usuário (2.x) | melhorias M1–M13 passaram para a fila |
| [`PLANO_EQUIVALENTES_E_TARIFAS.md`](PLANO_EQUIVALENTES_E_TARIFAS.md) | tabela de equivalentes, tarifa pela quantidade, curadoria | fila de curadoria |
| [`PLANO_PRECISAO_OCI.md`](PLANO_PRECISAO_OCI.md) | régua oficial, preço e DE-PARA da OCI | M11 e M12 |
| [`PLANO_PRECO_NAO_COMPUTE.md`](PLANO_PRECO_NAO_COMPUTE.md) | rede por tipo, plano de controle, segredos, CDN | — |
| [`PLANO_CENARIOS_DE_ENTRADA.md`](PLANO_CENARIOS_DE_ENTRADA.md) | fatura com e sem ID, com e sem inventário | — |
| [`PLANO_ESCOPO_DE_MIGRACAO.md`](PLANO_ESCOPO_DE_MIGRACAO.md) | migrar uma aplicação ou um serviço com tudo que vai junto | — |
| [`PLANO_AUTORIDADE_V3_E_PRECISAO.md`](PLANO_AUTORIDADE_V3_E_PRECISAO.md) | lote da autoridade (entregue como v4) e fila de precisão | `perf_coef` (espera a fonte, decisão 2.7) |
| [`PLANO_LOCKIN_INVENTARIO.md`](PLANO_LOCKIN_INVENTARIO.md) | acoplamento por serviço | C1 e a classe foram para o `PLANO_SCORE_V5_LOCKIN` |
| [`PLANO_EMPACOTAMENTO.md`](PLANO_EMPACOTAMENTO.md) | compute pela capacidade-hora e compromisso de compute | — |
| [`PLANO_PRECO_REGIONAL.md`](PLANO_PRECO_REGIONAL.md) | preço por região, fontes oficiais, família, payback | — |
| [`PLANO_SNAPSHOT_AGENTE.md`](PLANO_SNAPSHOT_AGENTE.md) | snapshot de leitura e envio idempotente do agente | o MCP confirmar a idempotência pelo conteúdo |
| [`PLANO_INVENTARIO_API.md`](PLANO_INVENTARIO_API.md) | inventário, topologia, dependências, Terraform com rede | I10, bloqueada pelo D1 |
| [`PLANO_CONFERENCIA_DE_SERVICOS.md`](PLANO_CONFERENCIA_DE_SERVICOS.md) | o que cada serviço vira na análise, nas quatro nuvens; scripts de exportação da fatura | — |
| [`PLANO_CUR_BIGQUERY.md`](PLANO_CUR_BIGQUERY.md) | exports detalhados (CUR 2.0, BigQuery, Azure, OCI) | — |
| [`PLANO_TERRAFORM.md`](PLANO_TERRAFORM.md) | primeira geração de Terraform (set/2026) | continuou no `PLANO_ESTRATEGIA_SPRINT_TERRAFORM` |
| [`PLANO_API_V2.md`](PLANO_API_V2.md) | equilíbrio entre a IA e o backend (ago/2026) | continuou no `PLANO_SNAPSHOT_AGENTE` |

## Regra

Plano novo nasce aqui, com uma linha nesta tabela. Quando é entregue, o que vira
referência vai para os docs técnicos, a linha passa para **Entregues** e o que sobrou
entra na fila.
