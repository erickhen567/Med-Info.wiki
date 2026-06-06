Sem Token de Autenticação

| Campo | Detalhe |
|-------|---------|
| **ID** | CT-Alberto-02 |
| **Título** | Requisição sem cabeçalho de autenticação |
| **Técnica** | Partição de Equivalência |
| **Partição** | P2 — Sem token de autenticação |
| **Rastreabilidade** | RF6 / HU8 / RN9 |
| **Dados de Entrada** | `PUT /medicamentos/1` · body: `{ "descricao": "Nova descrição" }` · Header: (sem Authorization) |
| **Resultado Esperado** | `401 — Token não fornecido` |
