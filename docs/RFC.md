# RFC-001: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Larissa (Tech Lead) |
| **Status** | Em revisão |
| **Data** | Reunião técnica de quinta-feira, 09:00 (proposta submetida após a call) |
| **Revisores** | Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Segurança), Marcos (PM) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [Tracker](TRACKER.md) |

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B por webhooks HTTP (outbound) quando o status de um pedido muda. O evento é gravado numa tabela **outbox no MySQL, na mesma transação** de `OrderService.changeStatus`; um **worker em processo separado** lê a outbox por polling a cada 2 segundos e entrega com **HMAC-SHA256** (secret por endpoint), **retry com backoff** (1m/5m/30m/2h/12h) e **DLQ** em tabela separada. A garantia é **at-least-once**, com `X-Event-Id` para deduplicação no cliente. O módulo reutiliza os padrões existentes do projeto. Prazo estimado: 3 sprints, incluindo a revisão de segurança.

## 2. Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pedem notificação em tempo real das mudanças de status e hoje fazem polling em `GET /orders`, o que deixa a integração lenta e cara; a Atlas sugeriu migrar para um concorrente se a feature não sair no trimestre ([09:00] Marcos). "Tempo real" significa menos de 10 segundos ([09:02] Marcos). O fluxo é só de saída: a plataforma envia e o cliente recebe ([09:02] Marcos).

A aplicação não tem hoje eventos, filas ou webhooks. A mudança de status ocorre numa transação que atualiza o pedido, grava o histórico e ajusta estoque (`src/modules/orders/order.service.ts`); incluir um HTTP call ali travaria outras mudanças e não teria rollback razoável ([09:04] Bruno).

## 3. Proposta técnica

Visão geral; o detalhamento está no [FDD](FDD.md).

1. **Outbox transacional.** A mudança de status insere o evento na `webhook_outbox` dentro da mesma transação, por meio de `publishWebhookEvent(tx, ...)`. Só entram eventos que algum webhook do customer quer (filtro por status), e o payload é um snapshot. [ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-007](adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md).
2. **Worker separado.** Novo entry-point `src/worker.ts` (a criar) (`npm run worker`), com polling de 2s e `PrismaClient` próprio; single-worker. [ADR-002](adrs/ADR-002-worker-separado-em-polling.md).
3. **Entrega confiável.** Timeout de 10s, 5 tentativas com backoff exponencial, depois DLQ em `webhook_dead_letter`; replay manual via endpoint admin. [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md).
4. **Segurança.** HMAC-SHA256 no corpo (`X-Signature`), secret única por endpoint, rotação com 24h de coexistência, URL `https` obrigatória. [ADR-004](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md).
5. **Semântica.** At-least-once, com `X-Event-Id` para dedup no cliente. [ADR-005](adrs/ADR-005-entrega-at-least-once-com-event-id.md).
6. **API de configuração.** CRUD de webhooks por customer, histórico de entregas e replay de DLQ (apenas `ADMIN`).
7. **Encaixe no projeto.** Módulo `src/modules/webhooks`, erros `WEBHOOK_*`, Pino, error middleware e `requireRole` existentes. [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md).

## 4. Alternativas consideradas

| Alternativa | Por que foi descartada (trade-off) |
| --- | --- |
| **Disparo síncrono no `OrderService`** | Simples, mas acopla a latência do cliente à transação de estoque e histórico; cliente lento trava outros pedidos e fora do ar não há rollback aceitável ([09:04] Bruno, [09:06] Diego). |
| **Redis Streams / fila dedicada** | Mais throughput e reatividade, mas exige subir mais infra; para o time pequeno é overengineering ([09:07] Larissa, Diego). |
| **Trigger / notificação do banco para acordar o worker** | Menor latência em tese, mas o MySQL não tem listener nativo e a trigger só executa SQL; exigiria gambiarra com arquivo ou endpoint ([09:09] Diego). Polling de 2s já cumpre os 10s. |
| **Retry indefinido** | Nunca perde evento, mas ele fica pendurado para sempre se o cliente sumiu ([09:15] Diego). |
| **Só 3 tentativas** | Mais agressivo, porém cobre apenas cerca de 30 minutos e abandona clientes com manutenção de 2h ([09:16] Diego). |
| **Exactly-once** | Garantia mais forte, mas exige coordenação dos dois lados ([09:25] Diego). |
| **Guardar só `order_id` e renderizar ao enviar** | Payload sempre "fresco", mas o evento deixaria de refletir o momento da mudança ([09:52] Larissa). |

## 5. Questões em aberto

| # | Questão | Origem |
| --- | --- | --- |
| Q1 | **Rate limiting de saída.** Com 50 pedidos mudando em um minuto, o cliente recebe 50 chamadas. Decisão: observar e implementar se virar problema. | [09:38] Diego, [09:39] Larissa |
| Q2 | **Escala para múltiplos workers.** Perde-se a ordenação; saídas possíveis são particionar por `order_id` ou lock pessimista. Adiado. | [09:12] a [09:13] Diego |
| Q3 | **Alerta por email ao cliente** (ex.: 3 falhas seguidas). Fora desta fase; reavaliar após medir o impacto. | [09:37] Larissa |
| Q4 | **Arquivamento de eventos entregues** (cerca de 30 dias). Fora desta feature. | [09:08] Diego |
| Q5 | **Contagem exata de tentativas.** "5 tentativas" convive com 5 intervalos; o FDD adota envio inicial + 5 retentativas. Revisores devem confirmar. | [09:15] a [09:17] Diego (ambiguidade nossa) |
| Q6 | **Formato da assinatura durante a rotação.** A secret antiga vale 24h em paralelo, mas não se definiu como o cliente valida com ambas (por exemplo, duas assinaturas no header). | [09:21] Sofia (lacuna) |
| Q7 | **Proteção da secret em repouso.** HMAC exige o valor recuperável; não se discutiu criptografia da coluna. Para a revisão de segurança. | [09:46] Sofia (lacuna) |
| Q8 | **Evento na criação do pedido?** A reunião só trata de mudança de status; `OrderService.create` grava histórico `PENDING` sem `changeStatus`. | `src/modules/orders/order.service.ts` (lacuna) |

As linhas Q1 a Q4 vêm da reunião; Q5 a Q8 são lacunas identificadas na análise e dependem de confirmação dos revisores.

## 6. Impacto e riscos

**Impacto**
- `OrderService.changeStatus` ganha uma chamada dentro da transação existente; a mudança de status passa a falhar se a outbox falhar (intencional).
- Duas ou três tabelas novas (outbox, DLQ, configuração; mais histórico de entregas) e nova migration Prisma.
- Novo processo para implantar e monitorar (`npm run worker`).
- Novos clientes de API: CRUD de webhooks, `deliveries`, rotação de secret e replay admin.

**Riscos**
- *Prazo.* A Atlas quer a entrega para "fim de novembro" ([09:45] Marcos) e a estimativa é de 3 sprints ([09:46] Larissa); alinhar o calendário real antes do compromisso.
- *Worker único.* Ponto único de falha; a ordenação só vale por `order_id` ([09:13] Larissa).
- *Duplicatas.* Clientes que ignorarem o `X-Event-Id` processarão eventos em dobro; mitigar com documentação destacada no portal ([09:26] Marcos).
- *Segurança.* Revisão de ao menos dois dias úteis antes do deploy ([09:46] Sofia).
- *Crescimento da outbox.* Mitigado por índices e batch pequeno; arquivamento fica para depois ([09:08] Diego).

Fora de escopo: dashboard visual, que é projeto separado do time de frontend ([09:40] Larissa); recebimento de webhooks de clientes ([09:02] Marcos).

## 7. Decisões relacionadas

- [ADR-001 — Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker separado em polling](adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003 — Retry, backoff e DLQ](adrs/ADR-003-retry-backoff-e-dlq.md)
- [ADR-004 — HMAC-SHA256 com secret por endpoint](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md)
- [ADR-005 — At-least-once com `X-Event-Id`](adrs/ADR-005-entrega-at-least-once-com-event-id.md)
- [ADR-006 — Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007 — Evento na mesma transação com snapshot](adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md)
