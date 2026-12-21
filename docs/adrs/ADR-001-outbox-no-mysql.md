# ADR-001: Padrão Outbox no MySQL existente

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (decisão fechada em [09:08] Larissa)
- **Decisores:** Larissa, Diego, Bruno
- **Relacionados:** [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-007](ADR-007-evento-na-mesma-transacao-com-snapshot.md), [RFC](../RFC.md), [FDD](../FDD.md)

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pedem notificação quando o status de um pedido muda. Hoje fazem polling em `GET /orders` ([09:00] Marcos). A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), uma transação Prisma que atualiza `orders`, insere em `order_status_history` e mexe em `stock_quantity` ([09:04] Bruno).

Um HTTP call dentro dessa transação travaria mudanças de status de outros pedidos quando um cliente fosse lento, e não há rollback aceitável se o cliente estiver fora do ar ([09:04] Bruno). Era preciso um mecanismo que desacoplasse a entrega da transação sem abrir a chance de status mudar sem evento sair.

## Decisão

Adotar o **padrão Outbox no MySQL já existente**. Na mesma transação SQL que atualiza `orders` e `order_status_history`, insere-se uma linha na tabela `webhook_outbox` ([09:06] Diego). Um worker separado ([ADR-002](ADR-002-worker-separado-em-polling.md)) lê a tabela e dispara as chamadas HTTP.

- A tabela tem índice no campo de status (pendente, processando, falhou, entregue) e em `created_at`; o worker lê só os pendentes, em batch pequeno ([09:08] Diego).
- Chave primária em UUID, como o resto do projeto ([09:51] Larissa).
- Arquivamento de linhas entregues (cerca de 30 dias) fica **fora desta feature** ([09:08] Diego).

## Alternativas Consideradas

1. **Disparo síncrono dentro do `OrderService`.** Descartado: acopla a latência do cliente à transação de estoque e histórico, e não tem semântica de rollback aceitável ([09:04] Bruno; [09:06] Diego "síncrono está fora de questão").
2. **Redis Streams (ou fila equivalente).** Descartado: exige subir mais infraestrutura; para um time pequeno, "Redis Cluster pra isso é overengineering" ([09:07] Larissa, Diego).

## Consequências

**Positivas**
- Atomicidade: se a transação commita, o evento existe; se dá rollback, o evento some junto ([09:06] Diego).
- Nenhuma infraestrutura nova: usa o MySQL e o Prisma que já existem.
- A tabela serve de trilha de auditoria dos eventos.

**Negativas / trade-offs**
- A tabela cresce e disputa o MySQL com o tráfego principal; mitigado por índices e batch pequeno, e o arquivamento fica como trabalho futuro.
- Throughput limitado pelo polling do MySQL, bem abaixo do que uma fila dedicada alcançaria. Aceito porque o requisito é entrega em menos de 10s ([09:02] Marcos).
- Toda mudança de status passa a escrever uma linha a mais; se a inserção falhar, a mudança de status inteira dá rollback (intencional, [09:40] Bruno).
