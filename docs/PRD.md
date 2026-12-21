# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Dono do produto** | Marcos (Product Manager) |
| **Status** | Aprovado na reunião técnica; pronto para implementação |
| **Documentos** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

Referências `[hh:mm] Nome` apontam para `TRANSCRICAO.md`.

## 1. Resumo e contexto

O Order Management System (OMS) passa a **notificar clientes B2B por webhook** sempre que o status de um pedido mudar, em vez de obrigá-los a consultar `GET /orders` repetidamente. A entrega é só de saída (a plataforma envia, o cliente recebe) ([09:02] Marcos). A solução técnica está no [RFC](RFC.md) e no [FDD](FDD.md).

## 2. Problema e motivação

- Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram notificação em tempo real ([09:00] Marcos).
- Hoje consultam `GET /orders` de tempos em tempos, o que deixa a integração lenta e cara para eles ([09:00] Marcos).
- Risco comercial: a Atlas indicou que pode migrar para um concorrente se a entrega não ocorrer até o fim do trimestre ([09:00] Marcos).

## 3. Público-alvo e cenários de uso

| Persona | Cenário |
| --- | --- |
| **Sistema do cliente B2B** (Atlas, MaxDistribuição, Nova Cargo) | Cadastra um endpoint `https`, escolhe os status que quer ouvir (ex.: só `SHIPPED` e `DELIVERED`) e recebe um `POST` assinado a cada mudança ([09:33] Marcos). |
| **Usuário que representa o cliente** (autenticado com JWT do nosso sistema) | Gerencia seus webhooks pela API; consulta os últimos 100 envios com sucesso/falha, resposta e tempo ([09:32] Marcos; [09:34] Marcos). |
| **Responsável de segurança do cliente** | Rotaciona a secret quando há suspeita de vazamento, com 24h para migrar ([09:21] Sofia). |
| **Administrador da plataforma** (role `ADMIN`) | Reprocessa eventos que esgotaram as tentativas ([09:36] Sofia). |
| **Marcos (PM)** | Documenta no portal de desenvolvedor como integrar e como tratar duplicatas ([09:26] Marcos; [09:40] Marcos). |

## 4. Objetivos e métricas de sucesso

| # | Objetivo | Métrica | Meta |
| --- | --- | --- | --- |
| O1 | Notificação em "tempo real" | Tempo entre a mudança de status e a primeira tentativa de entrega | **Menos de 10 segundos** ([09:02] Marcos); polling de 2s ([09:10] Larissa) |
| O2 | Eliminar o polling em `GET /orders` dos 3 clientes pedintes | Clientes com webhook ativo entre os 3 solicitantes | **3 de 3** (**proposta de meta**; a reunião não fixou um número, o pedido veio dos 3 clientes) |
| O3 | Não perder eventos confirmados | Mudança de status commitada sem evento na outbox | **0** (atomicidade, [09:40] Bruno) |
| O4 | Entregar no prazo | Duração da implementação | **3 sprints**, incluindo revisão de segurança ([09:46] Larissa, [09:47] Larissa) |
| O5 | Cobrir indisponibilidades longas do cliente | Janela de retentativas | **Cerca de 15 horas** ([09:17] Diego) |

## 5. Escopo

### Incluso
CRUD de webhooks por customer, filtro de eventos por status, secret por endpoint com rotação, histórico de entregas, retry e DLQ, replay admin, assinatura HMAC-SHA256, entrega at-least-once.

### Fora de escopo

| Item | Situação | Origem |
| --- | --- | --- |
| Email ao cliente quando o webhook falha repetidamente | Descartado desta fase; talvez próxima fase, depois de medir impacto | [09:37] Larissa |
| Rate limiting de saída por cliente | Adiado; observar e implementar se virar problema | [09:39] Larissa |
| Dashboard visual para o cliente | Descartado; só endpoints, painel é projeto do time de frontend | [09:40] Larissa |
| Arquivamento de eventos entregues (cerca de 30 dias) | Fora desta feature | [09:08] Diego |
| Múltiplos workers e ordenação global | Adiado; só ordering por `order_id` com um worker | [09:13] Larissa |
| Recebimento de webhooks vindos dos clientes | Fora; só outbound | [09:02] Marcos |
| Entrega exactly-once | Descartado | [09:25] Diego |

## 6. Requisitos funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| RF-01 | Cadastrar webhook (`POST`) com `url` e lista de status desejados; a secret é gerada pela plataforma e devolvida na criação | [09:31] Marcos |
| RF-02 | O `customer_id` é informado no body ou no path, não extraído do JWT | [09:32] Larissa |
| RF-03 | Editar webhook (`PATCH`) | [09:33] Bruno |
| RF-04 | Remover webhook (`DELETE`) | [09:33] Bruno |
| RF-05 | Listar os webhooks de um customer (`GET`) | [09:33] Bruno |
| RF-06 | Filtrar eventos por lista de status, aplicado no momento de inserir na outbox | [09:33] Marcos; [09:34] Bruno |
| RF-07 | Consultar histórico das últimas 100 entregas (`GET /webhooks/:id/deliveries`) com sucesso/falha, payload, resposta e tempo | [09:34] Marcos |
| RF-08 | Rotacionar secret pela API, mantendo a antiga válida por 24h | [09:21] Sofia |
| RF-09 | Reprocessar item da DLQ via `POST /admin/webhooks/dead-letter/:id/replay`, só `ADMIN`, registrando quem fez | [09:18] Diego; [09:36] Sofia |
| RF-10 | Emitir evento `order.status_changed` quando o status do pedido mudar, atomicamente com a mudança | [09:40] Bruno |
| RF-11 | Enviar payload JSON enxuto (sem itens) com `event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents` | [09:43] Diego |
| RF-12 | Enviar os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` | [09:44] Diego, Sofia |
| RF-13 | Tentar novamente com backoff 1m/5m/30m/2h/12h e mover para DLQ ao esgotar | [09:17] Larissa |
| RF-14 | Recusar URL que não seja `https` com erro de validação | [09:23] Sofia |
| RF-15 | O evento guarda snapshot do pedido no momento da mudança | [09:52] Larissa |

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| RNF-01 | Latência de notificação abaixo de 10s | [09:02] Marcos |
| RNF-02 | Worker em polling de 2s, em processo separado da API | [09:10] Larissa; [09:11] Diego |
| RNF-03 | Timeout de 10s por chamada HTTP | [09:42] Diego |
| RNF-04 | Payload limitado a 64 KB; acima disso, erro e não envio | [09:24] Larissa |
| RNF-05 | Assinatura HMAC-SHA256 com secret única por endpoint | [09:22] Sofia |
| RNF-06 | Entrega at-least-once, com deduplicação pelo cliente via `X-Event-Id` | [09:26] Larissa |
| RNF-07 | Ordenação por `order_id` apenas com single-worker (limitação conhecida) | [09:13] Larissa |
| RNF-08 | Reutilizar padrões do projeto: módulo, `AppError`, Pino, error middleware, prefixo `WEBHOOK_` | [09:30] Larissa |
| RNF-09 | Identificadores em UUID | [09:51] Larissa |
| RNF-10 | Revisão de segurança de pelo menos 2 dias úteis antes do deploy | [09:46] Sofia |

## 8. Decisões e trade-offs principais

| Decisão | Trade-off aceito | ADR |
| --- | --- | --- |
| Outbox no MySQL | Sem infra nova, mas a tabela cresce e disputa o banco | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Worker separado, polling de 2s | Latência mínima de até 2s, a favor de simplicidade | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| 5 tentativas com backoff e DLQ | Atraso de até cerca de 15h na pior falha | [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md) |
| HMAC-SHA256, secret por endpoint | Cliente precisa verificar assinatura; secret fica recuperável no banco | [ADR-004](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md) |
| At-least-once com `X-Event-Id` | Cliente é responsável pela deduplicação | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-event-id.md) |
| Reuso dos padrões existentes | Herda as limitações atuais de observabilidade | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| Evento na transação com snapshot | Falha da outbox impede a mudança de status | [ADR-007](adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md) |

## 9. Dependências

- Time de Pedidos (Bruno) e Plataforma (Diego) para a implementação.
- Revisão de segurança de Sofia antes do deploy ([09:46] Sofia).
- Portal de desenvolvedor, documentado por Marcos ([09:26] Marcos, [09:40] Marcos).
- Código existente: `OrderService.changeStatus`, `requireRole`, `AppError` e error middleware ([FDD, seção 10](FDD.md)).
- Time de frontend, apenas para o painel futuro, fora desta fase ([09:40] Larissa).

## 10. Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Perder o cliente Atlas por atraso (prazo "fim de novembro" vs. 3 sprints) | Média | Alto | Marcos confirma o prazo com a Atlas ([09:47] Marcos); sequenciar entregas por valor; alinhar calendário |
| Cliente processa eventos duplicados | Média | Médio | Documentar de forma destacada o at-least-once e o `X-Event-Id` ([09:26] Marcos) |
| Vazamento da secret de um cliente | Baixa | Alto | Secret por endpoint e rotação com 24h ([09:21] a [09:22]); revisão de segurança |
| Falha ou lentidão da outbox afeta mudança de status | Baixa | Alto | Intencional para garantir consistência ([09:40] Bruno); testar o rollback |
| Cliente com muitos pedidos sofre rajada de chamadas | Média | Médio | Observar e decidir depois ([09:39] Larissa); item em aberto no [RFC](RFC.md) |
| Worker único indisponível | Média | Alto | Processo separado, eventos retidos na outbox e entregues quando ele volta |

As probabilidades e os impactos são avaliação deste documento; a reunião identificou os riscos, mas não os classificou.

## 11. Critérios de aceitação

1. Quando o status de um pedido muda e o customer tem webhook interessado, o cliente recebe o `POST` em menos de 10s em condições normais.
2. Webhook configurado só para `SHIPPED` e `DELIVERED` não recebe `PAID` nem `PROCESSING`.
3. Todo envio traz os cinco headers e assinatura verificável com a secret do endpoint.
4. Cliente fora do ar recebe novas tentativas nos intervalos definidos; após a última, o evento aparece na DLQ.
5. Apenas `ADMIN` consegue reprocessar a DLQ; o replay fica registrado com o usuário.
6. Cadastro com URL `http` é recusado.
7. Após rotação, a secret antiga e a nova valem por 24h.
8. O cliente consulta as últimas 100 entregas de um webhook.
9. Nenhuma mudança de status é confirmada sem o evento correspondente.
10. Não existem email, dashboard nem rate limiting entregues (itens fora de escopo).

## 12. Estratégia de testes e validação

- **Integração (padrão Vitest de `tests/orders.test.ts`):** `changeStatus` insere na outbox; rollback remove o evento; filtro de status; cada transição do `order.status.ts`.
- **Worker:** sucesso, timeout de 10s, resposta não 2xx, progressão do backoff, movimentação para DLQ, replay.
- **Segurança:** assinatura HMAC conferida com uma implementação independente, rotação com as duas secrets, `403` para `OPERATOR` no replay, URL `http` recusada, payload acima de 64 KB. Revisão de Sofia antes do deploy.
- **Ponta a ponta:** mudança de status, entrega num servidor receptor de teste e verificação da latência abaixo de 10s.
- **Validação com o cliente:** piloto com a Atlas, de maior risco comercial, antes de ativar para todos (**proposta**).
