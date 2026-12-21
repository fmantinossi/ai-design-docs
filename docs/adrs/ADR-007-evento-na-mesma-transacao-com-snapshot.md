# ADR-007: Evento publicado na transação do `changeStatus` com snapshot do payload

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (decisões em [09:41] Diego e [09:52] Bruno)
- **Decisores:** Bruno, Diego, Larissa
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md), [FDD](../FDD.md)

## Contexto

O ponto de integração com o código atual é `OrderService.changeStatus` em `src/modules/orders/order.service.ts`. Hoje, dentro de `this.prisma.$transaction(async (tx) => { ... })`, ele valida a transição (`canTransition`), debita ou repõe estoque, faz `tx.order.update` e `tx.orderStatusHistory.create`. É preciso decidir **como** o evento entra na outbox e **o que** ele guarda.

## Decisão

1. A inserção na `webhook_outbox` acontece **dentro da mesma transação** de `changeStatus`. Se a inserção falhar, ocorre rollback: "não pode ter caso de status mudar e evento não sair" ([09:40] Bruno; [09:41] Diego "se ficar fora da transação, perde a garantia toda").
2. O acoplamento se faz por uma **função `publishWebhookEvent(tx, order, fromStatus, toStatus)`** que recebe o `tx` da transação corrente, sem injetar o repository inteiro no `OrderService` ([09:41] Bruno, Diego).
3. **Filtro de eventos na inserção:** só entram na outbox os eventos de webhooks cuja lista de status contém o novo status; se nenhum webhook do customer o quer, nada é inserido ([09:33] Marcos; [09:34] Bruno).
4. **Snapshot:** o evento guarda o payload **já renderizado na hora da inserção**, não apenas o `order_id`, para refletir o estado do pedido quando o status mudou ([09:52] Larissa, Diego, Bruno).
5. Formato do payload (enxuto, sem `items`): `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos como `total_cents` ([09:43] Diego).
6. Limite de **64 KB** por payload; acima disso, erro, sem truncar ([09:23] Sofia, [09:24] Diego, Larissa).

## Alternativas Consideradas

1. **Injetar o repository de webhook no `OrderService`.** Descartada em favor de uma função pura que recebe o `tx` ([09:41] Diego).
2. **Guardar só o `order_id` e renderizar o payload no envio.** Descartada: se o pedido mudar depois, o evento deixaria de refletir o momento da mudança, "caso esquisito" ([09:52] Larissa).
3. **Inserir na outbox depois do commit (fora da transação).** Descartada: perde a atomicidade ([09:41] Diego).
4. **Filtrar por status só no envio.** Descartada: inserir linhas que ninguém quer gasta espaço na tabela ([09:34] Bruno).

## Consequências

**Positivas**
- Consistência forte entre estado do pedido e eventos emitidos.
- O `OrderService` fica com uma única chamada nova e uma dependência pequena.
- O worker não precisa consultar pedidos; o payload é autocontido e estável mesmo se o pedido mudar de novo.

**Negativas / trade-offs**
- A transação de `changeStatus` fica mais longa: uma consulta de webhooks do customer e N inserções a mais por mudança (N = webhooks interessados).
- Uma falha na camada de webhooks (por exemplo, tabela indisponível) **impede a mudança de status**: acoplamento operacional aceito explicitamente.
- O snapshot duplica dados de pedido na outbox e na DLQ.
- A reunião só trata de `changeStatus`; se a criação do pedido (`OrderService.create`, status inicial `PENDING`) deve emitir evento **não foi discutido** e consta como questão em aberto no [RFC](../RFC.md).
