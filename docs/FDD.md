# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Status** | Rascunho para revisão (Larissa, Bruno, Diego) |
| **Documentos** | [PRD](PRD.md) · [RFC](RFC.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

**Convenção de origem.** Itens com referência `[hh:mm] Nome` foram ditos na reunião. Itens marcados **(proposta)** são detalhamento de implementação necessário mas **não discutido**; precisam de confirmação na revisão e estão rastreados como tal no [Tracker](TRACKER.md). Os caminhos de endpoint são relativos ao prefixo `/api/v1` montado em `src/app.ts`.

---

## 1. Contexto e motivação técnica

Clientes B2B fazem polling em `GET /orders` para saber se um pedido mudou ([09:00] Marcos). A aplicação não tem eventos, filas ou webhooks. A mudança de status ocorre na transação de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que atualiza o pedido, grava `order_status_history` e ajusta estoque ([09:04] Bruno). Entregar HTTP dentro dela é inviável; por isso adotamos o padrão outbox ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)).

## 2. Objetivos técnicos

- Evento registrado atomicamente com a mudança de status; "não pode ter caso de status mudar e evento não sair" ([09:40] Bruno).
- Entrega em menos de 10 segundos no caminho feliz ([09:02] Marcos), com polling de 2s ([09:10] Larissa).
- Entrega at-least-once, assinada, com retry e DLQ ([ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md), [ADR-004](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md), [ADR-005](adrs/ADR-005-entrega-at-least-once-com-event-id.md)).
- Reuso dos padrões existentes ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)).

## 3. Escopo e exclusões

**Dentro:** tabelas de configuração, outbox, DLQ e histórico de entregas; `publishWebhookEvent`; worker; CRUD de webhooks; rotação de secret; `GET deliveries`; replay admin; erros `WEBHOOK_*`.

**Fora (explicitamente descartado ou adiado na reunião):**
- Email ao cliente quando o webhook falha ([09:37] Larissa).
- Rate limiting de saída; observar e decidir depois ([09:39] Larissa).
- Dashboard visual para o cliente ([09:40] Larissa).
- Arquivamento de eventos entregues ([09:08] Diego).
- Múltiplos workers e ordenação global ([09:13] Larissa).
- Recebimento de webhooks do cliente (somente outbound) ([09:02] Marcos).
- Alteração de `src/`, `prisma/` e `tests/` neste momento; este FDD é só especificação.

## 4. Modelo de dados

Todos os IDs são UUID `@db.Char(36)`, como em `prisma/schema.prisma` ([09:51] Larissa). Nomes de colunas e tabelas abaixo são **(proposta)**, exceto `webhook_outbox` e `webhook_dead_letter`, citados na reunião ([09:06], [09:18] Diego).

| Tabela | Campos principais |
| --- | --- |
| `webhooks` | `id`, `customer_id` → `customers`, `url`, `secret`, `previous_secret`, `previous_secret_expires_at`, `events` (JSON com lista de `OrderStatus`), `active`, `created_at`, `updated_at` ([09:21] Bruno; [09:33] Marcos) |
| `webhook_outbox` | `id` (= `X-Event-Id`), `webhook_id`, `order_id`, `event_type`, `payload` (JSON snapshot), `status` (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED`), `attempts`, `next_attempt_at`, `last_error`, `created_at`. Índices em `status` e `created_at` ([09:08] Diego) |
| `webhook_dead_letter` | `id`, `outbox_event_id`, `webhook_id`, `payload`, `failure_reason`, `failed_at`, `replayed_at`, `replayed_by` ([09:18] Diego; `replayed_*` por [09:36] Sofia) |
| `webhook_deliveries` | `id`, `outbox_event_id`, `webhook_id`, `attempt`, `success`, `http_status`, `response_body` (truncado), `duration_ms`, `error_code`, `created_at` ([09:34] Marcos: sucesso/falha, payload, response, tempo de resposta) |

- **Uma linha de outbox por webhook interessado**: o filtro por status é aplicado na inserção ([09:34] Bruno) e o `X-Webhook-Id` identifica o cadastro ([09:44] Sofia).
- Os quatro estados da outbox são os citados em [09:08] Diego (pendente, processando, falhou, entregue); os nomes em inglês seguem o enum `OrderStatus` do Prisma.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox

Dentro de `OrderService.changeStatus`, depois de `tx.orderStatusHistory.create` e antes do `findUnique` final:

```ts
// order.service.ts, dentro de this.prisma.$transaction(async (tx) => { ... })
await publishWebhookEvent(tx, order, from, to);   // [09:41] Bruno
```

`publishWebhookEvent(tx, order, fromStatus, toStatus)` ([09:41] Bruno, Diego):

1. Busca em `webhooks` os registros `active` do `order.customerId` cujo `events` contém `toStatus` (filtro na inserção, [09:34] Bruno).
2. Se não houver nenhum, retorna sem inserir ([09:34] Bruno).
3. Para cada webhook, monta o **snapshot** do payload (seção 6.1) e insere em `webhook_outbox` com `status = PENDING` e um UUID novo, que será o `event_id` ([09:25] Diego, [09:52] Larissa).
4. Qualquer exceção propaga e causa **rollback de toda a mudança de status** ([09:40] Bruno).

Observação: o `order` já carregado em `changeStatus` traz `status` antigo; o snapshot deve usar `to` como novo status e os campos `orderNumber`, `customerId` e `totalCents` do pedido.

### 5.2 Processamento pelo worker

Entry-point **novo** `src/worker.ts` (ainda não existe), espelhando `src/server.ts` (log de `*_started`, tratamento de `SIGINT` e `SIGTERM`, `prisma.$disconnect()`), com `PrismaClient` próprio ([09:30] Bruno) e lógica no arquivo novo `src/modules/webhooks/webhook.worker.ts` ([09:28] Bruno).

Laço a cada 2 segundos ([09:09] Diego):

1. Seleciona um batch pequeno de linhas `PENDING` com `next_attempt_at <= agora`, ordenadas por `created_at` ([09:08] Diego, [09:12] Diego). Tamanho do batch **(proposta)**: 10.
2. Marca a linha como `PROCESSING`.
3. Valida o tamanho do payload serializado; se exceder 64 KB, não envia, e a linha vai direto à DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` ([09:23] Sofia, [09:24] Larissa). Tratar como falha **não retentável** é **(proposta)**.
4. Assina o corpo (seção 6.2) e faz `POST` na `url` com timeout de 10s ([09:42] Diego).
5. Registra a tentativa em `webhook_deliveries`.
6. Resposta **2xx (proposta)**: marca `DELIVERED`. Qualquer outro resultado (não 2xx, timeout, erro de rede): segue o fluxo de retry.

Recuperação de falha do próprio worker **(proposta)**: linhas `PROCESSING` há mais que o timeout de envio mais uma margem voltam a `PENDING` na inicialização; isso é compatível com at-least-once e pode gerar duplicata.

### 5.3 Retry

- Falha com tentativas restantes: incrementa `attempts`, grava `last_error` e define `next_attempt_at` conforme a tabela, voltando a linha para `PENDING` ([09:15] a [09:17] Diego).
- Intervalos: **1 min, 5 min, 30 min, 2 h, 12 h** ([09:17] Larissa).

| Retentativa | Espera após a falha anterior |
| --- | --- |
| 1ª | 1 minuto |
| 2ª | 5 minutos |
| 3ª | 30 minutos |
| 4ª | 2 horas |
| 5ª | 12 horas |

Soma: cerca de 14,6 horas, coerente com "quase 15 horas entre a primeira falha e a última tentativa" ([09:17] Diego). Isso implica **envio inicial + 5 retentativas**; a contagem está aberta como Q5 no [RFC](RFC.md).

**Limitação conhecida:** um evento em espera de retry não bloqueia eventos posteriores do mesmo `order_id`, então a ordem só é garantida enquanto não houver falhas, e sempre só por `order_id` com um único worker ([09:12] Diego, [09:13] Larissa). Consumidores devem usar `timestamp` e `from_status`/`to_status` para reordenar (**proposta** de orientação ao cliente).

### 5.4 DLQ e replay

- Esgotadas as tentativas: linha da outbox vai a `FAILED` e é copiada para `webhook_dead_letter` com payload, motivo e timestamp ([09:17] Larissa, [09:18] Diego).
- `POST /admin/webhooks/dead-letter/:id/replay` ([09:18] Diego): exige `ADMIN` ([09:36] Larissa, Sofia), recoloca a linha na outbox como `PENDING` com `attempts = 0` (**proposta**), registra em log e em `replayed_by`/`replayed_at` quem fez o replay ([09:36] Sofia).

### 5.5 Rotação de secret

1. O cliente chama o endpoint de rotação ([09:21] Sofia).
2. O sistema move a secret atual para `previous_secret`, define `previous_secret_expires_at = agora + 24h`, gera nova secret e a devolve ([09:21] Sofia).
3. Até a expiração, a antiga segue válida em paralelo; depois, é descartada ([09:21] Sofia).

O formato de enviar a assinatura durante o grace period está em aberto (Q6 no [RFC](RFC.md)).

## 6. Contratos

### 6.1 Evento enviado ao cliente

`POST <url do webhook>` com corpo JSON enxuto, sem `items` ([09:43] Diego, [09:44] Bruno):

```json
{
  "event_id": "7b0c3b6e-6d1d-4f5e-9d44-6c7c1b3f2a10",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-12T14:03:22.000Z",
  "order_id": "0d3f2c9e-5b0a-4f0e-8d57-1c2b3a4d5e6f",
  "order_number": "ORD-000123",
  "from_status": "PAID",
  "to_status": "PROCESSING",
  "customer_id": "9a1b2c3d-4e5f-4a6b-8c7d-0e1f2a3b4c5d",
  "total_cents": 125000
}
```

Headers ([09:44] Diego, Sofia):

| Header | Valor |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento, para dedup do cliente |
| `X-Signature` | HMAC-SHA256 do corpo com a secret do endpoint |
| `X-Timestamp` | Momento do envio, para detecção de replay |
| `X-Webhook-Id` | `id` do cadastro de webhook |

Assinatura: `HMAC_SHA256(secret, corpo_bruto)` ([09:20] Sofia, [09:22] Sofia). Codificação em hexadecimal **(proposta)**. O limite do corpo é 64 KB ([09:24] Larissa). Os valores do exemplo são ilustrativos; os campos, `event_type` e os headers vêm da reunião.

### 6.2 API de configuração

Todas exigem `authenticate`. O CRUD aceita qualquer role autenticada ([09:36] Marcos, [09:37] Sofia). O `customerId` vem no body ou no path e não do JWT ([09:32] Larissa). Campos de request em camelCase, como os demais schemas (`src/modules/orders/order.schemas.ts`) **(proposta)**.

#### POST /webhooks: cadastrar

Request:

```json
{
  "customerId": "9a1b2c3d-4e5f-4a6b-8c7d-0e1f2a3b4c5d",
  "url": "https://api.atlas.example/hooks/orders",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:

```json
{
  "id": "5e2f1a40-8c0e-4a61-9b0d-3f6a7c8d9e10",
  "customerId": "9a1b2c3d-4e5f-4a6b-8c7d-0e1f2a3b4c5d",
  "url": "https://api.atlas.example/hooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_example_only_returned_once",
  "createdAt": "2026-11-12T14:00:00.000Z"
}
```

A secret é gerada pela plataforma e devolvida na criação ([09:31] Marcos). Devolvê-la **apenas** na criação e na rotação é **(proposta)**.

Status: `201`; `400 WEBHOOK_INVALID_URL` (URL `http`) ou `400 VALIDATION_ERROR`; `401`; `404 NOT_FOUND` (customer inexistente, reaproveitando `NotFoundError`).

#### GET /webhooks?customerId=:uuid: listar

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "5e2f1a40-8c0e-4a61-9b0d-3f6a7c8d9e10",
      "customerId": "9a1b2c3d-4e5f-4a6b-8c7d-0e1f2a3b4c5d",
      "url": "https://api.atlas.example/hooks/orders",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true
    }
  ]
}
```

Lista os webhooks de um customer ([09:33] Bruno). O formato do envelope deve seguir `paginated()` de `src/shared/http/response.ts` **(proposta)**. A secret não é devolvida. Status: `200`; `400 VALIDATION_ERROR`; `401`.

#### PATCH /webhooks/:id: editar

Request:

```json
{ "url": "https://api.atlas.example/hooks/v2/orders", "events": ["PAID", "SHIPPED"], "active": true }
```

Response `200 OK`: o objeto do webhook, igual ao do `GET`. Edita `url`, lista de status e estado ativo ([09:33] Bruno, [09:21] Bruno). Status: `200`; `400 WEBHOOK_INVALID_URL`; `401`; `404 WEBHOOK_NOT_FOUND`.

#### DELETE /webhooks/:id: remover

Response `204 No Content` ([09:33] Bruno). Status: `204`; `401`; `404 WEBHOOK_NOT_FOUND`. O que acontece com eventos pendentes de um webhook removido **não foi discutido** (**proposta**: eventos `PENDING` do webhook são descartados; a decisão cabe à revisão).

#### POST /webhooks/:id/rotate-secret: rotacionar secret

Rota **(proposta)**; a reunião define o comportamento ([09:21] Sofia) e não o caminho.

Response `200 OK`:

```json
{
  "id": "5e2f1a40-8c0e-4a61-9b0d-3f6a7c8d9e10",
  "secret": "whsec_new_example_only_returned_once",
  "previousSecretExpiresAt": "2026-11-13T14:10:00.000Z"
}
```

Status: `200`; `401`; `404 WEBHOOK_NOT_FOUND`.

#### GET /webhooks/:id/deliveries: histórico de entregas

Response `200 OK` ([09:34] Marcos: últimos 100, sucesso/falha, payload, response, tempo de resposta):

```json
{
  "data": [
    {
      "id": "c1d2e3f4-0000-4000-8000-000000000001",
      "eventId": "7b0c3b6e-6d1d-4f5e-9d44-6c7c1b3f2a10",
      "attempt": 1,
      "success": false,
      "httpStatus": 503,
      "responseBody": "Service Unavailable",
      "durationMs": 412,
      "payload": { "event_type": "order.status_changed", "to_status": "PROCESSING" },
      "createdAt": "2026-11-12T14:03:24.000Z"
    }
  ]
}
```

Limite de 100 itens por consulta, mais recentes primeiro ([09:34] Marcos). Status: `200`; `401`; `404 WEBHOOK_NOT_FOUND`.

#### POST /admin/webhooks/dead-letter/:id/replay: reprocessar DLQ

Sem body. Exige `requireRole('ADMIN')` ([09:36] Larissa).

Response `202 Accepted` **(proposta de status)**:

```json
{ "id": "a9b8c7d6-0000-4000-8000-000000000002", "status": "PENDING", "replayedBy": "<user id do JWT>" }
```

Status: `202`; `401`; `403 FORBIDDEN` (role `OPERATOR`); `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.

## 7. Matriz de erros

Erros novos estendem `AppError` ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)) e saem pelo `errorMiddleware` no formato `{ error: { code, message, details? } }` ([09:29] Bruno). Prefixo `WEBHOOK_` ([09:29] Larissa).

| Código | HTTP | Quando | Origem do nome |
| --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente em GET/PATCH/DELETE/rotação/deliveries | Citado em [09:28] Bruno |
| `WEBHOOK_INVALID_URL` | 400 | URL não `https` ou malformada | Citado em [09:28] Bruno; regra de [09:23] Sofia |
| `WEBHOOK_SECRET_REQUIRED` | 422 | Webhook sem secret utilizável no momento de assinar | Nome citado em [09:28] Bruno; semântica proposta |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 (interno ao worker) | Payload acima de 64 KB; não envia, vai à DLQ | Regra de [09:23] Sofia, [09:24] Larissa; nome proposto |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Replay de item de DLQ inexistente | Nome proposto; fluxo de [09:18] Diego |
| `WEBHOOK_DELIVERY_TIMEOUT` | n/a (registrado em `webhook_deliveries`) | Sem resposta em 10s | Regra de [09:42] Diego; nome proposto |
| `WEBHOOK_DELIVERY_FAILED` | n/a (registrado) | Resposta não 2xx ou erro de rede | Nome proposto |

Erros reaproveitados sem novo código: `ValidationError`/`VALIDATION_ERROR` (Zod), `NotFoundError('Customer')`, `UnauthorizedError`, `ForbiddenError` (de `requireRole`).

## 8. Estratégias de resiliência

| Aspecto | Estratégia | Origem |
| --- | --- | --- |
| Timeout | 10s por chamada; estouro vira falha e retry | [09:42] Diego |
| Retry | Backoff 1m/5m/30m/2h/12h | [09:17] Larissa |
| Esgotamento | DLQ + replay manual | [09:18] Diego |
| Isolamento | Entrega fora da transação; cliente lento não trava `changeStatus` | [09:04] Bruno |
| Queda do worker | Eventos permanecem na outbox; processo é separado da API | [09:11] Diego |
| Falha do próprio worker | Reclamar linhas `PROCESSING` órfãs (proposta) | proposta |
| Fallback | Não há fallback por email nem outro canal (fora de escopo) | [09:37] Larissa |
| Duplicatas | At-least-once + `X-Event-Id` | [09:26] Larissa |

## 9. Observabilidade

A reunião só estabelece o **Pino** existente ([09:29] Bruno). O que segue sobre métricas e tracing é **(proposta)**.

**Logs (Pino, `src/shared/logger/index.ts`).** Eventos em snake_case como em `src/server.ts` (`server_started`): `worker_started`, `worker_shutdown`, `webhook_event_published`, `webhook_delivery_succeeded`, `webhook_delivery_failed`, `webhook_event_dead_lettered`, `webhook_replayed`. Campos: `eventId`, `webhookId`, `orderId`, `attempt`, `httpStatus`, `durationMs`, `errorCode`. O replay loga o `userId` de quem o executou ([09:36] Sofia). Não logar `secret` nem o corpo da assinatura; incluir `*.secret` em `redactPaths`.

**Métricas (proposta).** `webhook_outbox_pending` (gauge), `webhook_delivery_total{result}`, `webhook_delivery_duration_ms`, `webhook_dead_letter_total`, `webhook_event_age_seconds` (idade do evento mais antigo pendente, para vigiar a meta de 10s). `package.json` não tem biblioteca de métricas; até decidir, podem ser derivadas das tabelas e dos logs.

**Tracing (proposta).** Não há tracing no projeto. Correlação mínima: propagar `requestId` (gerado em `src/middlewares/request-logger.middleware.ts`) até a linha da outbox, e usar `event_id` como chave de correlação entre API, worker e cliente (`X-Event-Id`). OpenTelemetry fica como decisão futura.

## 10. Integração com o sistema existente

| Caminho | Como o módulo de webhooks se integra |
| --- | --- |
| `src/modules/orders/order.service.ts` | `changeStatus` chama `publishWebhookEvent(tx, order, from, to)` dentro de `$transaction`, depois de `tx.orderStatusHistory.create` ([09:40] Bruno, [09:41] Bruno). Mudança de uma linha mais o import. `create` não muda (Q8 do [RFC](RFC.md)). |
| `src/modules/orders/order.status.ts` | Fonte da verdade das transições; o filtro de `events` valida contra o enum `OrderStatus` do Prisma, o mesmo de `updateOrderStatusSchema` em `src/modules/orders/order.schemas.ts`. |
| `src/shared/errors/app-error.ts` e `http-errors.ts` | `WebhookNotFoundError` (404), `WebhookInvalidUrlError` (400) etc. estendem `AppError`/`NotFoundError`/`BadRequestError`/`UnprocessableEntityError` e são exportados por `src/shared/errors/index.ts`, como `InsufficientStockError` ([09:28] Bruno). |
| `src/middlewares/error.middleware.ts` | Sem mudança: já trata `AppError`, `ZodError` e Prisma ([09:29] Bruno). |
| `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas do módulo; `requireRole('ADMIN')` no replay ([09:36] Larissa). |
| `src/middlewares/validate.middleware.ts` | `validate({ body, params, query })` com schemas Zod do módulo, incluindo a regra `https` ([09:23] Sofia). |
| `src/routes/index.ts` e `src/app.ts` | Registrar `buildWebhookRouter` em `/webhooks` e o router admin em `/admin/webhooks`; instanciar repository, service e controller em `buildControllers`, como os demais módulos. |
| `src/server.ts` | Modelo para `src/worker.ts` (bootstrap, logger, shutdown em `SIGINT`/`SIGTERM`) ([09:11] Larissa). |
| `src/config/database.ts` e `src/config/env.ts` | O worker cria seu `PrismaClient` com `createPrismaClient()` na `DATABASE_URL` ([09:30] Bruno). Atenção: `env.ts` exige `JWT_SECRET`, que o worker não usa; o processo precisa recebê-lo ou o schema ser ajustado na implementação. |
| `src/shared/logger/index.ts` | Mesmo logger Pino no worker ([09:29] Bruno). |
| `prisma/schema.prisma` | Novos models e migration; IDs UUID ([09:51] Larissa). |
| `package.json` | Novo script `"worker"` (`tsx watch --env-file=.env src/worker.ts` em dev; `node` em produção), como `dev`/`start` ([09:11] Larissa). |

Padrão de teste: `tests/orders.test.ts`, `tests/setup.ts` e `tests/helpers/factories.ts`.

## 11. Dependências e compatibilidade

- **MySQL 8.0** (`docker-compose.yml`) e **Prisma 5.22** (`package.json`); mesma stack, sem infra nova ([09:07] Diego).
- **HTTP do worker e HMAC:** o Node tem `fetch` e `crypto`, e `package.json` não declara cliente HTTP; usar o nativo é **(proposta)**. `uuid` já é dependência.
- **Compatibilidade retroativa:** a API de pedidos não muda; `changeStatus` mantém contrato de entrada e saída. Quem não cadastra webhook não gera linhas na outbox.
- **Operacional:** um novo processo (`npm run worker`) por ambiente, usando o mesmo banco.
- **Pessoas:** revisão de segurança de Sofia (mínimo de dois dias úteis) antes do deploy ([09:46] Sofia).

## 12. Critérios de aceite técnicos

1. Uma mudança de status com webhook interessado cria linha na outbox na mesma transação; rollback da mudança remove o evento.
2. Sem webhook interessado no `to_status`, nenhuma linha é inserida.
3. Evento `PENDING` é entregue em menos de 10s em condições normais.
4. Todo envio leva `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type`; a assinatura valida com a secret do endpoint.
5. Resposta lenta (acima de 10s) ou não 2xx aciona retry nos intervalos 1m/5m/30m/2h/12h.
6. Esgotado o retry, o evento aparece em `webhook_dead_letter` com payload, motivo e timestamp.
7. O replay só funciona com `ADMIN` (`403` para `OPERATOR`) e registra quem executou.
8. Cadastro com `http://` retorna `WEBHOOK_INVALID_URL`; payload acima de 64 KB não é enviado.
9. Após rotação, as duas secrets valem por 24h; depois só a nova.
10. `GET /webhooks/:id/deliveries` retorna as últimas 100 tentativas com status, resposta e duração.
11. Reiniciar a API não interrompe o worker.
12. Nenhum arquivo de `src/`, `prisma/` ou `tests/` é alterado fora da implementação aprovada.

## 13. Riscos e mitigação

| Risco | Prob. | Impacto | Mitigação |
| --- | --- | --- | --- |
| Falha da outbox bloqueia `changeStatus` | Baixa | Alto | Intencional ([09:40] Bruno); monitorar erros da tabela e testar o rollback |
| Eventos fora de ordem após retry | Média | Médio | Documentar limitação ([09:13] Larissa); cliente usa `timestamp` e dedup |
| Cliente ignora `X-Event-Id` | Média | Médio | Documentação destacada no portal ([09:26] Marcos) |
| Vazamento de secret | Baixa | Alto | Secret por endpoint, rotação com 24h, redact em logs, revisão de Sofia ([09:21] a [09:22]) |
| Worker único cai | Média | Alto | Restart automático do processo; eventos ficam retidos e são reprocessados; alerta sobre `webhook_event_age_seconds` (proposta) |
| Crescimento da outbox | Média | Médio | Índices e batch pequeno ([09:08] Diego); arquivamento em trabalho futuro |
| Prazo apertado (3 sprints vs. fim de novembro) | Média | Alto | Alinhar calendário com Marcos; reservar 2 dias de revisão de segurança ([09:45] a [09:47]) |
