# ADR-005: Garantia de entrega at-least-once com `X-Event-Id`

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (decisão em [09:26] Larissa)
- **Decisores:** Larissa, Diego, Sofia, Marcos
- **Relacionados:** [ADR-003](ADR-003-retry-backoff-e-dlq.md), [ADR-004](ADR-004-hmac-sha256-secret-por-endpoint.md), [FDD](../FDD.md)

## Contexto

Com retry ([ADR-003](ADR-003-retry-backoff-e-dlq.md)) e um worker que pode falhar entre enviar e marcar como entregue, o mesmo evento pode ser enviado mais de uma vez. É preciso escolher a semântica de entrega e dar ao cliente um modo de lidar com duplicatas.

## Decisão

1. A plataforma garante **at-least-once**: o cliente pode receber o mesmo evento duas vezes e precisa estar preparado ([09:24] Diego).
2. Cada evento ganha um **UUID gerado quando entra na outbox**, enviado no header `X-Event-Id`; o cliente deduplica por esse id do lado dele ([09:25] Diego).
3. O mesmo UUID também vai no campo `event_id` do payload ([09:43] Diego).
4. Marcos documenta o comportamento de forma destacada no portal de desenvolvedor ([09:26] Marcos).

Headers fechados na reunião: `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` ([09:44] Diego, Sofia).

## Alternativas Consideradas

1. **Exactly-once.** Descartada: exigiria coordenação dos dois lados e é muito mais complexo ([09:25] Diego).
2. **At-most-once (sem retry).** Não foi proposta isoladamente, mas é incompatível com a política de retry decidida em [ADR-003](ADR-003-retry-backoff-e-dlq.md); perderia eventos quando o cliente estivesse fora do ar.

## Consequências

**Positivas**
- Nenhum evento é perdido quando a transação principal commitou.
- Modelo conhecido pelo mercado ("Stripe faz assim, GitHub faz assim", [09:25] Diego); resolve "99% dos casos".
- Implementação simples no worker, sem coordenação distribuída.

**Negativas / trade-offs**
- Responsabilidade de idempotência transferida ao cliente ([09:25] Sofia); exige documentação clara no portal.
- Eventos duplicados e fora de ordem podem ocorrer quando há retry: a ordenação só é preservada por `order_id` e enquanto houver um único worker ([ADR-002](ADR-002-worker-separado-em-polling.md)).
