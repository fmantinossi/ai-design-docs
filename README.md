# Da Reunião ao Documento: Design Docs do Sistema de Webhooks de Notificação de Pedidos

> Enunciado original do desafio: [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia) (também no histórico deste repositório, `git show e7f6311:README.md`).

## Sobre o desafio

Uma empresa com um Order Management System (Node.js, TypeScript, Prisma e MySQL) decidiu, numa reunião de cerca de 55 minutos, construir um sistema de webhooks para notificar clientes B2B quando o status de um pedido muda. A reunião gerou decisões, requisitos, descartes e dúvidas, mas nada foi registrado além da transcrição (`TRANSCRICAO.md`).

A tarefa é transformar a transcrição e o código existente em um pacote de design docs, acionável o suficiente para o time começar a implementar: PRD, RFC, FDD, ADRs e um Tracker que liga cada item à origem. A entrega é só documental; `src/`, `prisma/` e `tests/` não foram alterados.

## Ferramentas de IA utilizadas

- **Claude Code (CLI)**, modelo Claude Sonnet 5.5: único agente usado. Leu a transcrição e o código, planejou, escreveu todos os documentos e rodou as verificações em scripts. O trabalho ficou na minha mão como maestro: pedi o plano, revisei os pontos de ambiguidade e aprovei a execução.
- **Scripts Python executados pelo próprio agente:** não são uma ferramenta de IA, mas foram a ferramenta de auditoria (existência de caminhos, timestamps do tracker).

## Workflow adotado

A ordem seguiu a sugerida pelo enunciado, com um plano aprovado antes de escrever:

1. **Plano primeiro.** Pedi uma avaliação do enunciado e um plano de resolução, sem mexer em nada. O plano listou critérios de maior risco e as armadilhas da transcrição (itens descartados, correções feitas durante a reunião, lacunas).
2. **Contextualização.** Leitura integral de `TRANSCRICAO.md` e do código relevante: `order.service.ts`, `order.status.ts`, `shared/errors`, os middlewares de auth, erro, validação e request logger, `routes/index.ts`, `app.ts`, `server.ts`, `config/`, `schema.prisma`, `docker-compose.yml` e `package.json`.
3. **ADRs** (7), depois **RFC**, **FDD**, **PRD** e **Tracker**, nessa ordem, como o enunciado recomenda: cada documento herda as decisões do anterior em vez de redescobri-las.
4. **README** por último, quando o processo já estava completo.
5. **Revisão final** por scripts contra a checklist de critérios de aceite.

Regra de ouro adotada para evitar alucinação: todo detalhe que a reunião **não** discutiu (nomes de coluna, o caminho da rotação de secret, o status do replay, métricas e tracing) é marcado como **proposta** no texto e entra no Tracker como "lacuna da análise" ou fica sem linha, em vez de ser apresentado como decisão.

## Prompts customizados

**1. Prompt de planejamento (usado como foi escrito):**

```text
Plan: avalie o @README.md e elabore um plano para resolução deste desafio.
```

Resultado: o plano com as armadilhas da transcrição (email, rate limiting, dashboard e arquivamento fora de escopo; `customer_id` no body ou path em vez de vir do JWT; replay de DLQ só para `ADMIN`).

**2. Prompt dirigido de extração e filtragem (adaptado do enunciado; é a instrução que guiou a produção dos ADRs, RFC e PRD):**

```text
Leia TRANSCRICAO.md linha a linha e classifique cada item em: decisão fechada,
requisito funcional, requisito não funcional, restrição, descartado, adiado/em aberto.
Para cada item registre o timestamp [hh:mm] e o falante exatos. Não invente: se um
detalhe necessário à implementação não foi dito, rotule como "proposta" e não como
decisão. Itens descartados ou adiados nunca podem aparecer como requisito; eles vão
para "Fora de escopo" (PRD) ou "Questões em aberto" (RFC).
```

**3. Prompt dirigido de integração com o código (adaptado do enunciado; guiou a seção do FDD):**

```text
Para cada ponto do código que a reunião cita (changeStatus, AppError e subclasses,
requireRole, error middleware, Pino, src/server.ts), abra o arquivo real, confirme que
existe e descreva exatamente como o módulo de webhooks se integra. Não cite nenhum
caminho que você não tenha lido. Arquivos novos devem aparecer como "a criar".
```

Observação de honestidade: o prompt 1 é literal; os prompts 2 e 3 descrevem a instrução de trabalho que adotei a partir do enunciado, e não uma transcrição da conversa.

## Iterações e ajustes

Foram **três ciclos principais**: plano, geração dos documentos e auditoria por scripts. Os ajustes concretos:

1. **Ambiguidade das "5 tentativas".** A reunião fala em 5 tentativas e em cinco intervalos (1m/5m/30m/2h/12h) cuja soma é de cerca de 14,6 h, igual às "quase 15 horas" de Diego ([09:17]). Isso só fecha com o envio inicial mais 5 retentativas. Em vez de escolher em silêncio, o FDD adota essa leitura e o RFC registra a dúvida como Q5 para os revisores.
2. **Correção em cima da fala de Marcos.** Ele falou em `customer_id` implícito do JWT ([09:31]) e foi corrigido por Bruno e Larissa ([09:32]). Os documentos seguem a versão corrigida: o `customerId` vem no body ou no path.
3. **Lacunas inventáveis.** A IA tende a preencher o que falta (formato da assinatura durante a rotação, criptografia da secret, evento na criação do pedido, métricas e tracing). Tudo isso virou questão em aberto no RFC ou "proposta" no FDD. Em particular, o `package.json` não tem biblioteca de métricas ou tracing, então esse trecho do FDD não afirma o que o projeto tem.
4. **Verificação por script.** A checagem de caminhos acusou `src/worker.ts` e `src/modules/webhooks/webhook.worker.ts` como inexistentes. São arquivos novos propostos na reunião; corrigi os textos para "a criar" e "novo", de modo que nenhum documento afirme que já existem. A checagem de timestamps do Tracker (cada `[hh:mm] Nome` precisa ter uma fala correspondente em `TRANSCRICAO.md`) passou sem divergências.
5. **Tracker.** 197 linhas, 84% com fonte `TRANSCRICAO` (meta: 70%) e 31 com `CODIGO`, todas com caminho de arquivo existente.

## Como navegar a entrega

Ordem de leitura sugerida (do mais alto nível ao mais baixo):

1. [`docs/PRD.md`](docs/PRD.md): por que e o quê (problema, escopo, requisitos, riscos).
2. [`docs/RFC.md`](docs/RFC.md): proposta técnica, alternativas descartadas e questões em aberto.
3. [`docs/adrs/`](docs/adrs/): cada decisão fechada.
   - [ADR-001](docs/adrs/ADR-001-outbox-no-mysql.md): Outbox no MySQL
   - [ADR-002](docs/adrs/ADR-002-worker-separado-em-polling.md): Worker separado em polling
   - [ADR-003](docs/adrs/ADR-003-retry-backoff-e-dlq.md): Retry, backoff e DLQ
   - [ADR-004](docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md): HMAC-SHA256 com secret por endpoint
   - [ADR-005](docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md): At-least-once com `X-Event-Id`
   - [ADR-006](docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md): Reuso dos padrões do projeto
   - [ADR-007](docs/adrs/ADR-007-evento-na-mesma-transacao-com-snapshot.md): Evento na transação com snapshot
4. [`docs/FDD.md`](docs/FDD.md): como construir (fluxos, contratos, erros `WEBHOOK_*`, integração com o código).
5. [`docs/TRACKER.md`](docs/TRACKER.md): de onde veio cada item.

A transcrição de origem está em [`TRANSCRICAO.md`](TRANSCRICAO.md).
