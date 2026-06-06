Token Inválido

| Campo | Detalhe |
|-------|---------|
| **ID** | CT-Alberto-05 |
| **Título** | Requisição com token JWT inválido ou expirado |
| **Técnica** | Partição de Equivalência |
| **Partição** | P5 — Token inválido |
| **Rastreabilidade** | RF6 / HU8 / RN9 |
| **Dados de Entrada** | `PUT /medicamentos/1` · body: `{ "descricao": "Nova descrição" }` · Header: `Authorization: Bearer tokeninvalido123` |
| **Resultado Esperado** | `401 — Token inválido` |
