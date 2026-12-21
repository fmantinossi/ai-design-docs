# ADR-004: Autenticação por HMAC-SHA256 com secret por endpoint e rotação

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (decisão em [09:22] Sofia)
- **Decisores:** Sofia, Larissa, Diego, Bruno
- **Relacionados:** [ADR-005](ADR-005-entrega-at-least-once-com-event-id.md), [FDD](../FDD.md)

## Contexto

Os eventos carregam dados de pedidos e saem para endpoints fora da nossa infraestrutura. O cliente precisa validar que a requisição veio da plataforma e que o payload não foi adulterado ([09:19] Sofia). Já houve cliente que vazou uma secret em log de aplicação ([09:22] Diego), então o raio de impacto de um vazamento importa.

## Decisão

1. **HMAC-SHA256 sobre o corpo do request**, enviado no header `X-Signature` ([09:20] Sofia).
2. **Uma secret única por endpoint de webhook**, nunca uma secret global da plataforma ([09:21] Sofia). A secret é gerada pela plataforma e devolvida na criação ([09:31] Marcos).
3. **Rotação pela API:** o cliente pede uma nova secret; a antiga continua válida por **24 horas** em paralelo e depois deixa de valer ([09:21] Sofia, fechado em [09:22]).
4. A tabela de configuração guarda `url`, `secret`, `customer_id` e estado ativo ([09:21] Bruno, Sofia).
5. **URL obrigatoriamente `https`**, validada no schema Zod; `http` é recusado com erro de validação ([09:23] Sofia). Isso é uma validação, não uma decisão arquitetural separada.
6. O header `X-Timestamp` (momento do envio) permite ao cliente detectar replay ([09:44] Diego).
7. Geração de secret e HMAC passam por **revisão de segurança de pelo menos dois dias úteis** antes do deploy ([09:46] Sofia).

## Alternativas Consideradas

1. **Secret global da plataforma.** Descartada: se vaza uma, vazam todas ([09:21] Sofia).
2. **Sem assinatura, confiando só em TLS.** Descartada de fato pela necessidade explícita de autenticidade e integridade do payload ([09:19] Sofia). TLS fica como requisito complementar, não substituto.
3. **Secret sem rotação.** Implicitamente descartada: exige rotação com grace period porque já houve vazamento por parte de cliente ([09:21] a [09:22]).

## Consequências

**Positivas**
- Vazamento de uma secret afeta um único endpoint.
- HMAC-SHA256 é padrão de mercado; "todo cliente sério tem biblioteca pra isso" ([09:20] Sofia).
- Rotação sem janela de indisponibilidade para o cliente.

**Negativas / trade-offs**
- A secret precisa ser **armazenada de forma recuperável** (HMAC exige o valor original para assinar), o que torna a tabela de configuração um alvo sensível. O modo de proteção em repouso não foi discutido; está no [RFC](../RFC.md) como questão em aberto.
- Durante o grace period há dois segredos válidos por endpoint, o que complica a assinatura e a verificação. O formato exato de enviar as duas assinaturas não foi discutido e fica como questão em aberto.
- O cliente tem de implementar a verificação do seu lado.
