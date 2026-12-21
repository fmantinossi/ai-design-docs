# ADR-006: Reuso máximo dos padrões existentes do projeto

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (decisão em [09:30] Larissa)
- **Decisores:** Larissa, Bruno, Diego
- **Relacionados:** [ADR-002](ADR-002-worker-separado-em-polling.md), [FDD](../FDD.md) (seção "Integração com o sistema existente")

## Contexto

O OMS já tem uma estrutura modular consolidada. A feature de webhooks precisa se encaixar sem introduzir um estilo paralelo, e o time é pequeno ([09:07] Diego). Os pontos reaproveitáveis, verificados no código:

- Módulos em `src/modules/<dominio>/` com `*.controller.ts`, `*.service.ts`, `*.repository.ts`, `*.routes.ts` e `*.schemas.ts` (ex.: `src/modules/orders/`).
- Hierarquia de erros em `src/shared/errors/app-error.ts` (`AppError` com `statusCode`, `errorCode`, `details`) e `src/shared/errors/http-errors.ts` (`NotFoundError`, `ConflictError`, `UnprocessableEntityError`, `InvalidStatusTransitionError`, `InsufficientStockError`, entre outras), com códigos em caixa alta como `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION`.
- `src/middlewares/error.middleware.ts`, que já traduz `AppError`, `ZodError` e erros conhecidos do Prisma.
- `src/middlewares/auth.middleware.ts`, com `authenticate` e `requireRole(...roles)`.
- `src/middlewares/validate.middleware.ts`, que valida body, query e params com Zod.
- Logger Pino em `src/shared/logger/index.ts`.
- Composição manual de dependências em `src/app.ts` (`buildControllers`) e roteamento em `src/routes/index.ts`.

## Decisão

Webhook é **um módulo igual aos outros**, sem dependências novas de framework ([09:30] Larissa):

1. Pasta `src/modules/webhooks/` com controller, service, repository, routes e schemas ([09:27] Bruno); o processamento do worker em `webhook.worker.ts` ou `webhook.processor.ts` ([09:28] Bruno).
2. Erros do módulo estendem `AppError` e usam o prefixo **`WEBHOOK_`** (`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`, ...) ([09:28] Bruno, [09:29] Larissa).
3. Logs com o **Pino** existente; nada de logger novo ([09:29] Bruno).
4. O **error middleware** centralizado trata os erros do módulo sem alteração ([09:29] Bruno).
5. Schemas **Zod** e `validate()` para entrada, incluindo a regra de `https` ([09:23] Sofia).
6. `requireRole('ADMIN')` no endpoint de replay ([09:36] Larissa).
7. IDs em UUID, como o resto do projeto ([09:51] Larissa).
8. O worker tem **seu próprio `PrismaClient`**, pois o Prisma é por processo ([09:30] Bruno).

## Alternativas Consideradas

1. **Serviço isolado com stack própria** (outro repositório, ou outra biblioteca de logs e validação). Plausível, mas descartada implicitamente pela decisão de reuso máximo; custo de manutenção maior para um time pequeno.
2. **Módulo com padrão novo de erros** (por exemplo, códigos numéricos). Descartada: quebraria a convenção de `errorCode` textual já consumida pelo error middleware e pelos clientes da API.

## Consequências

**Positivas**
- Curva de aprendizado quase nula e revisão de código mais rápida.
- O error middleware, a autenticação e o logger funcionam "sem precisar mudar nada" ([09:29] Bruno).
- Testes seguem o padrão de `tests/` (Vitest) existente.

**Negativas / trade-offs**
- Herdamos as limitações atuais: o Pino é a única observabilidade existente e não há biblioteca de métricas nem de tracing em `package.json`; qualquer adição seria nova dependência, fora do que foi decidido.
- O `requireRole` só conhece `ADMIN` e `OPERATOR`; o CRUD fica aberto a qualquer role autenticada "por enquanto" ([09:36] Sofia).
- O `OrderService` passa a depender de uma função do módulo de webhooks ([ADR-007](ADR-007-evento-na-mesma-transacao-com-snapshot.md)), criando acoplamento entre módulos.
