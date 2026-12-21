# Tracker de Rastreabilidade

Cada item dos documentos do pacote está ligado à origem na transcrição (`[hh:mm] Nome`) ou no código (caminho de arquivo). Itens marcados como **proposta** nos documentos (detalhamento de implementação não discutido) apontam para a fala mais próxima que motiva a necessidade; quando a lacuna é do próprio desenho, o Tipo traz "lacuna da análise". Itens de proposta sem fala nem código, como o tamanho do batch e o formato hexadecimal da assinatura, não têm linha.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Três clientes B2B (Atlas, MaxDistribuição, Nova Cargo) pedem notificação em tempo real | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | docs/PRD.md | Contexto | Clientes fazem polling em GET /orders, integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-03 | docs/PRD.md | Restrição | Atlas pode migrar para concorrente se não entregar até fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-04 | docs/PRD.md | Restrição | Webhook é apenas outbound (plataforma envia, cliente recebe) | TRANSCRICAO | [09:02] Marcos |
| PRD-PER-01 | docs/PRD.md | Cenário | Cliente escolhe status que quer ouvir (ex.: SHIPPED e DELIVERED) | TRANSCRICAO | [09:33] Marcos |
| PRD-PER-02 | docs/PRD.md | Cenário | Usuário do cliente gerencia webhooks pela API com JWT do nosso sistema | TRANSCRICAO | [09:32] Marcos |
| PRD-PER-03 | docs/PRD.md | Cenário | Cliente consulta histórico de entregas (últimos 100) | TRANSCRICAO | [09:34] Marcos |
| PRD-PER-04 | docs/PRD.md | Cenário | Admin reprocessa eventos da DLQ | TRANSCRICAO | [09:36] Sofia |
| PRD-PER-05 | docs/PRD.md | Cenário | Marcos documenta a integração no portal de desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Notificação em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Meta 3 de 3 clientes solicitantes com webhook ativo (meta derivada do pedido dos 3 clientes) | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Zero mudança de status sem evento na outbox | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Prazo de 3 sprints incluindo revisão de segurança | TRANSCRICAO | [09:47] Larissa |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Janela de retentativas de cerca de 15 horas | TRANSCRICAO | [09:17] Diego |
| PRD-OOS-01 | docs/PRD.md | Fora de escopo | Email ao cliente quando o webhook falha | TRANSCRICAO | [09:37] Larissa |
| PRD-OOS-02 | docs/PRD.md | Fora de escopo | Rate limiting de saída (observar e decidir depois) | TRANSCRICAO | [09:39] Larissa |
| PRD-OOS-03 | docs/PRD.md | Fora de escopo | Dashboard visual para o cliente | TRANSCRICAO | [09:40] Larissa |
| PRD-OOS-04 | docs/PRD.md | Fora de escopo | Arquivamento de eventos entregues (cerca de 30 dias) | TRANSCRICAO | [09:08] Diego |
| PRD-OOS-05 | docs/PRD.md | Fora de escopo | Múltiplos workers e ordenação global | TRANSCRICAO | [09:13] Larissa |
| PRD-OOS-06 | docs/PRD.md | Fora de escopo | Recebimento de webhooks dos clientes | TRANSCRICAO | [09:02] Marcos |
| PRD-OOS-07 | docs/PRD.md | Fora de escopo | Exactly-once descartado | TRANSCRICAO | [09:25] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook (POST) com url e lista de status; secret gerada e devolvida | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | customer_id no body ou no path, não do JWT | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Editar webhook (PATCH) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Remover webhook (DELETE) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Listar webhooks de um customer (GET) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtro de eventos por status aplicado na inserção da outbox | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas via GET /webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Rotação de secret com antiga válida por 24h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Replay de DLQ via POST /admin/webhooks/dead-letter/:id/replay, ADMIN, com log de quem fez | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Emitir evento na mudança de status, atomicamente | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Payload JSON enxuto sem items com campos definidos | TRANSCRICAO | [09:43] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Headers X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id, Content-Type | TRANSCRICAO | [09:44] Sofia |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Retry com backoff 1m/5m/30m/2h/12h e DLQ ao esgotar | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Recusar URL não https com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | Snapshot do pedido no momento da mudança | TRANSCRICAO | [09:52] Larissa |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência abaixo de 10s | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Worker em polling de 2s em processo separado | TRANSCRICAO | [09:10] Larissa |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Timeout de 10s por chamada HTTP | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Payload máximo de 64 KB; acima, erro | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | HMAC-SHA256 com secret única por endpoint | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Ordenação só por order_id com single-worker | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Reuso dos padrões do projeto e prefixo WEBHOOK_ | TRANSCRICAO | [09:30] Larissa |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Identificadores em UUID | TRANSCRICAO | [09:51] Larissa |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Revisão de segurança de pelo menos 2 dias úteis | TRANSCRICAO | [09:46] Sofia |
| PRD-RSK-01 | docs/PRD.md | Risco | Atlas migra por atraso no prazo (fim de novembro vs 3 sprints) | TRANSCRICAO | [09:45] Marcos |
| PRD-RSK-02 | docs/PRD.md | Risco | Cliente processa eventos duplicados | TRANSCRICAO | [09:25] Sofia |
| PRD-RSK-03 | docs/PRD.md | Risco | Vazamento de secret de cliente | TRANSCRICAO | [09:22] Diego |
| PRD-RSK-04 | docs/PRD.md | Risco | Falha da outbox impede mudança de status (intencional) | TRANSCRICAO | [09:40] Bruno |
| PRD-RSK-05 | docs/PRD.md | Risco | Rajada de chamadas a um cliente (50 pedidos/min) | TRANSCRICAO | [09:38] Diego |
| PRD-RSK-06 | docs/PRD.md | Risco | Worker único é ponto único de falha | TRANSCRICAO | [09:11] Diego |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança de Sofia antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Portal de desenvolvedor documentado por Marcos | TRANSCRICAO | [09:40] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Painel visual é projeto do time de frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-TST-01 | docs/PRD.md | Estratégia de testes | Testes de integração seguem o padrão Vitest existente | CODIGO | tests/orders.test.ts |
| RFC-TLDR-01 | docs/RFC.md | Decisão | Resumo: outbox + worker separado + HMAC + retry/DLQ + at-least-once | TRANSCRICAO | [09:48] Larissa |
| RFC-CTX-01 | docs/RFC.md | Contexto | HTTP dentro da transação travaria mudanças de status e não teria rollback aceitável | TRANSCRICAO | [09:04] Bruno |
| RFC-CTX-02 | docs/RFC.md | Contexto | Transação de changeStatus atualiza pedido, histórico e estoque | CODIGO | src/modules/orders/order.service.ts |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Disparo síncrono no OrderService | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams / fila dedicada (overengineering) | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger/listener do banco; MySQL não tem LISTEN/NOTIFY | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Apenas 3 tentativas | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-07 | docs/RFC.md | Alternativa descartada | Guardar só order_id e renderizar no envio | TRANSCRICAO | [09:52] Larissa |
| RFC-OPEN-01 | docs/RFC.md | Questão em aberto | Rate limiting de saída: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| RFC-OPEN-02 | docs/RFC.md | Questão em aberto | Escala para múltiplos workers (particionar ou lock pessimista) | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-03 | docs/RFC.md | Questão em aberto | Alerta por email ao cliente, próxima fase | TRANSCRICAO | [09:37] Larissa |
| RFC-OPEN-04 | docs/RFC.md | Questão em aberto | Arquivamento de eventos entregues | TRANSCRICAO | [09:08] Diego |
| RFC-OPEN-05 | docs/RFC.md | Questão em aberto (lacuna da análise) | Contagem exata de tentativas: 5 tentativas vs 5 intervalos (soma 14,6h) | TRANSCRICAO | [09:17] Diego |
| RFC-OPEN-06 | docs/RFC.md | Questão em aberto (lacuna da análise) | Formato da assinatura durante o grace period de 24h | TRANSCRICAO | [09:21] Sofia |
| RFC-OPEN-07 | docs/RFC.md | Questão em aberto (lacuna da análise) | Proteção em repouso da secret; revisão de Sofia | TRANSCRICAO | [09:46] Sofia |
| RFC-OPEN-08 | docs/RFC.md | Questão em aberto (lacuna da análise) | Evento na criação do pedido não foi discutido; create grava histórico PENDING | CODIGO | src/modules/orders/order.service.ts |
| RFC-RSK-01 | docs/RFC.md | Risco | Prazo: fim de novembro vs 3 sprints | TRANSCRICAO | [09:46] Larissa |
| RFC-RSK-02 | docs/RFC.md | Risco | Revisão de segurança de 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| RFC-RSK-03 | docs/RFC.md | Risco | Crescimento da outbox mitigado por índices e batch pequeno | TRANSCRICAO | [09:08] Diego |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL, mesma transação do status | TRANSCRICAO | [09:08] Larissa |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em polling de 2s em processo separado | TRANSCRICAO | [09:10] Larissa |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Decisão | 5 tentativas, backoff 1m/5m/30m/2h/12h, DLQ em tabela separada | TRANSCRICAO | [09:17] Larissa |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | HMAC-SHA256, secret por endpoint, rotação com 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| ADR-007 | docs/adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md | Decisão | publishWebhookEvent(tx, ...) na transação, payload snapshot | TRANSCRICAO | [09:52] Bruno |
| ADR-001-A | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Tabela cresce e disputa o MySQL; arquivamento fora do escopo | TRANSCRICAO | [09:08] Diego |
| ADR-001-B | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa | Redis Streams descartado | TRANSCRICAO | [09:07] Diego |
| ADR-001-C | docs/adrs/ADR-001-outbox-no-mysql.md | Restrição | Índices em status e created_at; leitura em batch pequeno | TRANSCRICAO | [09:08] Diego |
| ADR-002-A | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa | Trigger não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| ADR-002-B | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição | Worker é entry-point novo src/worker.ts e npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-002-C | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição | PrismaClient próprio no worker, mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| ADR-002-D | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Single-worker: ordering por order_id, não global | TRANSCRICAO | [09:13] Larissa |
| ADR-002-E | docs/adrs/ADR-002-worker-separado-em-polling.md | Referência de código | src/server.ts é o modelo de entry-point (bootstrap, shutdown) | CODIGO | src/server.ts |
| ADR-003-A | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Alternativa | Retry indefinido deixa evento pendurado | TRANSCRICAO | [09:15] Diego |
| ADR-003-B | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Alternativa | 3 tentativas é pouco (manutenção de 2h) | TRANSCRICAO | [09:16] Diego |
| ADR-003-C | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Decisão | DLQ em tabela webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-D | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Decisão | Replay manual por endpoint admin, recoloca como pendente | TRANSCRICAO | [09:18] Diego |
| ADR-003-E | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Restrição | Timeout de 10s tratado como falha | TRANSCRICAO | [09:42] Diego |
| ADR-003-F | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Trade-off | Cliente fora por 15h já tem problema sério; aceitável | TRANSCRICAO | [09:17] Marcos |
| ADR-004-A | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | HMAC sobre corpo no header X-Signature | TRANSCRICAO | [09:20] Sofia |
| ADR-004-B | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | Secret única por endpoint (global descartada) | TRANSCRICAO | [09:21] Sofia |
| ADR-004-C | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | Rotação via API; antiga vale 24h | TRANSCRICAO | [09:21] Sofia |
| ADR-004-D | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Restrição | URL https validada no schema Zod | TRANSCRICAO | [09:23] Sofia |
| ADR-004-E | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Restrição | X-Timestamp para detecção de replay | TRANSCRICAO | [09:44] Diego |
| ADR-004-F | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Contexto | Cliente já vazou secret em log da aplicação dele | TRANSCRICAO | [09:22] Diego |
| ADR-005-A | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Trade-off | Responsabilidade de idempotência passa ao cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-005-B | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Alternativa | Exactly-once exigiria coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| ADR-005-C | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Restrição | event_id UUID gerado na entrada da outbox | TRANSCRICAO | [09:25] Diego |
| ADR-005-D | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Restrição | Headers fechados: X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| ADR-006-A | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Módulo src/modules/webhooks com controller, service, repository, routes, schemas | TRANSCRICAO | [09:27] Bruno |
| ADR-006-B | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Erros WEBHOOK_* estendendo AppError | TRANSCRICAO | [09:28] Bruno |
| ADR-006-C | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Logger Pino e error middleware sem mudanças | TRANSCRICAO | [09:29] Bruno |
| ADR-006-D | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | requireRole reaproveitado no replay | TRANSCRICAO | [09:36] Larissa |
| ADR-006-E | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Referência de código | AppError com statusCode, errorCode, details | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-F | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Referência de código | Subclasses InsufficientStockError e InvalidStatusTransitionError | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-G | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Referência de código | errorMiddleware trata AppError, ZodError e Prisma | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-H | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Referência de código | requireRole(...roles) com ADMIN e OPERATOR | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-006-I | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Referência de código | Logger Pino com redact | CODIGO | src/shared/logger/index.ts |
| ADR-006-J | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Referência de código | Composição de módulos em buildControllers | CODIGO | src/app.ts |
| ADR-007-A | docs/adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md | Decisão | Inserção na outbox na mesma transação; falha causa rollback | TRANSCRICAO | [09:40] Bruno |
| ADR-007-B | docs/adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md | Decisão | Função pura recebendo tx, sem injetar repository | TRANSCRICAO | [09:41] Diego |
| ADR-007-C | docs/adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md | Decisão | Filtro por status na inserção | TRANSCRICAO | [09:34] Bruno |
| ADR-007-D | docs/adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md | Restrição | Payload enxuto sem items | TRANSCRICAO | [09:43] Diego |
| ADR-007-E | docs/adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md | Restrição | Limite de 64 KB; erra em vez de truncar | TRANSCRICAO | [09:24] Diego |
| ADR-007-F | docs/adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md | Referência de código | changeStatus em $transaction com update e orderStatusHistory.create | CODIGO | src/modules/orders/order.service.ts |
| ADR-007-G | docs/adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md | Alternativa | Inserir fora da transação perde a garantia | TRANSCRICAO | [09:41] Diego |
| FDD-CTX-01 | docs/FDD.md | Contexto | Polling de clientes em GET /orders motivou a feature | TRANSCRICAO | [09:00] Marcos |
| FDD-ESC-01 | docs/FDD.md | Exclusão | Fora de escopo: email, rate limiting, dashboard, arquivamento | TRANSCRICAO | [09:37] Larissa |
| FDD-DADO-01 | docs/FDD.md | Modelo de dados | Tabela webhook_outbox com índices em status e created_at | TRANSCRICAO | [09:08] Diego |
| FDD-DADO-02 | docs/FDD.md | Modelo de dados | Estados da outbox: pendente, processando, falhou, entregue | TRANSCRICAO | [09:08] Diego |
| FDD-DADO-03 | docs/FDD.md | Modelo de dados | Tabela webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-DADO-04 | docs/FDD.md | Modelo de dados | Configuração guarda url, secret, customer_id e ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADO-05 | docs/FDD.md | Modelo de dados | IDs UUID Char(36) como no schema Prisma | CODIGO | prisma/schema.prisma |
| FDD-DADO-06 | docs/FDD.md | Modelo de dados | Tabela de histórico de entregas com sucesso/falha, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-DADO-07 | docs/FDD.md | Modelo de dados | Uma linha de outbox por webhook interessado; X-Webhook-Id identifica o cadastro | TRANSCRICAO | [09:44] Sofia |
| FDD-FLX-01 | docs/FDD.md | Fluxo | publishWebhookEvent(tx, order, from, to) no changeStatus | TRANSCRICAO | [09:41] Bruno |
| FDD-FLX-02 | docs/FDD.md | Fluxo | Filtro de status e snapshot do payload na inserção | TRANSCRICAO | [09:52] Diego |
| FDD-FLX-03 | docs/FDD.md | Fluxo | Worker em loop de 2s lendo pendentes mais antigos em batch | TRANSCRICAO | [09:09] Diego |
| FDD-FLX-04 | docs/FDD.md | Fluxo | Ordenação por created_at do outbox | TRANSCRICAO | [09:12] Diego |
| FDD-FLX-05 | docs/FDD.md | Fluxo | Backoff 1m/5m/30m/2h/12h; soma cerca de 15h | TRANSCRICAO | [09:17] Diego |
| FDD-FLX-06 | docs/FDD.md | Fluxo | Esgotadas as tentativas, evento vai para DLQ | TRANSCRICAO | [09:17] Larissa |
| FDD-FLX-07 | docs/FDD.md | Fluxo | Replay recoloca na outbox como pendente e loga quem executou | TRANSCRICAO | [09:36] Sofia |
| FDD-FLX-08 | docs/FDD.md | Fluxo | Rotação: antiga válida 24h em paralelo | TRANSCRICAO | [09:21] Sofia |
| FDD-FLX-09 | docs/FDD.md | Fluxo | Worker espelha src/server.ts (bootstrap e shutdown) | CODIGO | src/server.ts |
| FDD-FLX-10 | docs/FDD.md | Fluxo | Payload acima de 64 KB não é enviado | TRANSCRICAO | [09:23] Sofia |
| FDD-CT-01 | docs/FDD.md | Contrato | Payload do evento com event_id, event_type, timestamp, order_id, order_number, from_status, to_status, customer_id, total_cents | TRANSCRICAO | [09:43] Diego |
| FDD-CT-02 | docs/FDD.md | Contrato | Headers X-Event-Id, X-Signature, X-Timestamp, Content-Type | TRANSCRICAO | [09:44] Diego |
| FDD-CT-03 | docs/FDD.md | Contrato | Header X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| FDD-CT-04 | docs/FDD.md | Contrato | POST /webhooks: url, events, secret devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| FDD-CT-05 | docs/FDD.md | Contrato | GET /webhooks por customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CT-06 | docs/FDD.md | Contrato | PATCH /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CT-07 | docs/FDD.md | Contrato | DELETE /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CT-08 | docs/FDD.md | Contrato | POST /webhooks/:id/rotate-secret (caminho proposto, comportamento da reunião) | TRANSCRICAO | [09:21] Sofia |
| FDD-CT-09 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries, últimos 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-CT-10 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay, ADMIN | TRANSCRICAO | [09:35] Diego |
| FDD-CT-11 | docs/FDD.md | Contrato | customerId no body ou path, não no JWT | TRANSCRICAO | [09:32] Larissa |
| FDD-CT-12 | docs/FDD.md | Contrato | CRUD aberto a qualquer role autenticada | TRANSCRICAO | [09:37] Sofia |
| FDD-CT-13 | docs/FDD.md | Contrato | Rotas montadas sob /api/v1 | CODIGO | src/app.ts |
| FDD-CT-14 | docs/FDD.md | Contrato | Formato de resposta paginada reaproveitável | CODIGO | src/shared/http/response.ts |
| FDD-ERR-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND 404 | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL 400 | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED 422 | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE (regra de 64 KB) | TRANSCRICAO | [09:24] Larissa |
| FDD-ERR-05 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND no replay | TRANSCRICAO | [09:18] Diego |
| FDD-ERR-06 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT após 10s | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-07 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_FAILED em resposta não 2xx | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-08 | docs/FDD.md | Erro | Formato { error: { code, message, details } } do middleware | CODIGO | src/middlewares/error.middleware.ts |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10s | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Entrega fora da transação isola clientes lentos | TRANSCRICAO | [09:04] Bruno |
| FDD-RES-03 | docs/FDD.md | Resiliência | Worker em processo separado sobrevive a restart da API | TRANSCRICAO | [09:11] Diego |
| FDD-RES-04 | docs/FDD.md | Resiliência | Sem fallback por email | TRANSCRICAO | [09:37] Larissa |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logs com o Pino existente | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Logs em snake_case como server_started; redact de campos sensíveis | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | requestId gerado no request logger para correlação | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | Log de quem fez o replay | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-05 | docs/FDD.md | Observabilidade | Sem biblioteca de métricas/tracing nas dependências; métricas e tracing são proposta | CODIGO | package.json |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent dentro de $transaction | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Enum de status e transições | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Integração | Schema Zod com nativeEnum(OrderStatus) | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-INT-04 | docs/FDD.md | Integração | Novos erros estendem AppError e são exportados em index | CODIGO | src/shared/errors/index.ts |
| FDD-INT-05 | docs/FDD.md | Integração | requireRole e authenticate | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | validate com Zod | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Registro de router do módulo | CODIGO | src/routes/index.ts |
| FDD-INT-08 | docs/FDD.md | Integração | PrismaClient via createPrismaClient no worker | CODIGO | src/config/database.ts |
| FDD-INT-09 | docs/FDD.md | Integração | env.ts exige JWT_SECRET; atenção no worker | CODIGO | src/config/env.ts |
| FDD-INT-10 | docs/FDD.md | Integração | Novos models e migration | CODIGO | prisma/schema.prisma |
| FDD-INT-11 | docs/FDD.md | Integração | Script npm run worker ao lado de dev e start | CODIGO | package.json |
| FDD-INT-12 | docs/FDD.md | Integração | Mesmo banco e Prisma; script worker e src/worker.ts | TRANSCRICAO | [09:11] Larissa |
| FDD-DEP-01 | docs/FDD.md | Dependência | MySQL 8.0 do docker-compose; sem infra nova | CODIGO | docker-compose.yml |
| FDD-DEP-02 | docs/FDD.md | Dependência | Sem infra adicional (time pequeno) | TRANSCRICAO | [09:07] Diego |
| FDD-DEP-03 | docs/FDD.md | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-ACE-01 | docs/FDD.md | Critério de aceite | Atomicidade entre mudança de status e outbox | TRANSCRICAO | [09:41] Diego |
| FDD-ACE-02 | docs/FDD.md | Critério de aceite | Entrega abaixo de 10s | TRANSCRICAO | [09:10] Marcos |
| FDD-ACE-03 | docs/FDD.md | Critério de aceite | Replay só ADMIN | TRANSCRICAO | [09:36] Sofia |
| FDD-ACE-04 | docs/FDD.md | Critério de aceite | Rotação com 24h de coexistência | TRANSCRICAO | [09:22] Sofia |
| FDD-RSK-01 | docs/FDD.md | Risco | Eventos fora de ordem após retry (limitação conhecida) | TRANSCRICAO | [09:13] Larissa |
| FDD-RSK-02 | docs/FDD.md | Risco | Cliente ignora X-Event-Id | TRANSCRICAO | [09:26] Marcos |
| FDD-RSK-03 | docs/FDD.md | Risco | Prazo de 3 sprints vs fim de novembro | TRANSCRICAO | [09:45] Marcos |
