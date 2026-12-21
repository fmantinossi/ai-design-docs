# ADR-003: Retry com backoff exponencial e DLQ em tabela separada

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (decisão em [09:17] Larissa)
- **Decisores:** Larissa, Diego, Bruno, Marcos
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-005](ADR-005-entrega-at-least-once-com-event-id.md), [FDD](../FDD.md)

## Contexto

Endpoints de clientes podem ficar fora do ar. Já houve cliente com duas horas de indisponibilidade em manutenção planejada ([09:16] Diego). É preciso uma política de nova tentativa que cubra essas janelas sem deixar eventos pendurados para sempre, e um destino para o que nunca entregar.

## Decisão

1. **Backoff exponencial com teto de tentativas:** 5 tentativas, com intervalos de **1 min, 5 min, 30 min, 2 h e 12 h**, cerca de 15 horas entre a primeira falha e a última tentativa ([09:15] a [09:17] Diego; decidido por Larissa em [09:17]).
2. **Timeout de 10 segundos** por chamada HTTP; resposta mais lenta conta como falha e marca para retry ([09:42] Diego).
3. **Esgotadas as tentativas, o evento vai para a DLQ**, uma tabela separada `webhook_dead_letter` com payload, motivo da falha e timestamp ([09:18] Diego).
4. **Reprocessamento manual** por endpoint admin (`POST /admin/webhooks/dead-letter/:id/replay`) que recoloca o evento na outbox como pendente ([09:18] Diego). Exige role `ADMIN` e registra em log quem executou ([09:36] Sofia, Larissa).

> Observação: a reunião fala em "5 tentativas" e lista cinco intervalos cuja soma (cerca de 14,6 h) bate com "quase 15 horas". O FDD interpreta como o envio inicial mais 5 retentativas; a contagem exata está registrada como questão em aberto no [RFC](../RFC.md).

## Alternativas Consideradas

1. **Retry indefinido com backoff.** Descartada: evento fica pendurado para sempre se o cliente sumiu ([09:15] Diego).
2. **3 tentativas.** Descartada: um cliente com indisponibilidade de manhã seria retentado três vezes em 30 minutos e abandonado ([09:16] Diego).
3. **Marcar como `failed` na própria outbox em vez de tabela separada.** Descartada: tabela separada deixa a leitura da outbox principal mais limpa e serve de evidência para debug e reprocessamento ([09:18] Diego).

## Consequências

**Positivas**
- Cobre indisponibilidades de horas sem intervenção humana.
- A outbox principal só contém eventos ativos, mantendo a leitura do worker barata.
- A DLQ preserva o evidence para suporte e permite replay controlado e auditado.

**Negativas / trade-offs**
- Um evento pode chegar ao cliente com atraso de até cerca de 15 horas, o que fere a noção de "tempo real" nos cenários de falha (aceito por [09:17] Marcos).
- Retentativas contribuem para entregas duplicadas; é por isso que a garantia é at-least-once ([ADR-005](ADR-005-entrega-at-least-once-com-event-id.md)).
- Replay é manual: exige operação ADMIN. Alerta por email ao cliente ficou **fora de escopo** ([09:37] Larissa).
- Duas tabelas a manter (outbox e DLQ) e uma lógica de movimentação entre elas.
