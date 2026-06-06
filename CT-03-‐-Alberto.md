ID Inexistente

| Campo | Detalhe |
|-------|---------|
| **ID** | CT-Alberto-03 |
| **Título** | Atualização com ID que não existe no sistema |
| **Técnica** | Partição de Equivalência |
| **Partição** | P3 — ID inexistente |
| **Rastreabilidade** | RF6 / HU8 |
| **Dados de Entrada** | `PUT /medicamentos/99999` · body: `{ "descricao": "Nova descrição" }` · Header: `Authorization: Bearer {token_admin}` |
| **Resultado Esperado** | `404 — Medicamento não encontrado` |
