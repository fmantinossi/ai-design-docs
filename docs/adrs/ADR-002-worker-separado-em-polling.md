# ADR-002: Worker em processo separado com polling de 2 segundos

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (decisão em [09:10] Larissa)
- **Decisores:** Larissa, Diego, Bruno, Marcos
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [FDD](../FDD.md)

## Contexto

Com a outbox em MySQL ([ADR-001](ADR-001-outbox-no-mysql.md)), alguém precisa ler os eventos e chamar os endpoints dos clientes. O requisito de produto é que "abaixo de 10 segundos" já conta como tempo real ([09:02] Marcos). Hoje o único entry-point é `src/server.ts`, que sobe o Express e faz shutdown de `prisma` em `SIGINT`/`SIGTERM`.

## Decisão

1. O worker lê a outbox por **polling em loop a cada 2 segundos**, buscando os eventos pendentes mais antigos ([09:09] Diego; fechado em [09:10] Larissa). A latência mínima no pior caso é de 2 segundos, aceita.
2. O worker roda em **processo separado** da API ([09:11] Diego), para que um restart da API não derrube o worker.
3. Entry-point **novo** `src/worker.ts` (a criar na implementação) com o script `npm run worker` ([09:11] Larissa); a lógica de processamento fica em `src/modules/webhooks/webhook.worker.ts` (a criar) ou `webhook.processor.ts` ([09:28] Bruno).
4. O worker abre o **seu próprio `PrismaClient`**, mesmo banco e mesma `DATABASE_URL` ([09:30] Bruno).
5. **Single-worker.** A ordenação é por `created_at` da outbox, o que dá ordem por `order_id` apenas enquanto houver um único worker; não é garantia global ([09:12] Diego, [09:13] Larissa).

## Alternativas Consideradas

1. **Trigger ou notificação do banco (estilo LISTEN/NOTIFY do Postgres).** Descartada: o MySQL não tem listener nativo; uma trigger só executa SQL e não avisa processo externo, então seria preciso improvisar com arquivo ou endpoint ([09:09] Diego).
2. **Worker dentro do mesmo processo da API.** Descartada: um restart da API perderia o worker ([09:11] Diego).
3. **Múltiplos workers em paralelo.** Adiada: quebraria a ordenação; seria possível particionar por `order_id` ou usar lock pessimista, mas "é problema do futuro" ([09:12] a [09:13] Diego).

## Consequências

**Positivas**
- Simples de operar e de testar; cabe na stack atual (mesmo repositório, mesma imagem Node).
- Ciclo de vida independente da API.
- Ordenação por `order_id` sai de graça com um worker único.

**Negativas / trade-offs**
- Latência mínima de até 2s mais o tempo de envio (dentro do orçamento de 10s).
- Polling gera consultas contínuas ao MySQL mesmo sem eventos.
- Ponto único de falha e sem escala horizontal: a limitação de ordenação está documentada e a evolução é uma **questão em aberto** no [RFC](../RFC.md).
- Um segundo processo precisa ser implantado, monitorado e reiniciado.
