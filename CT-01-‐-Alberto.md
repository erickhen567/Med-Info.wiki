Atualização com Dados Válidos

| Campo | Detalhe |
|-------|---------|
| **ID** | CT-Alberto-01 |
| **Título** | Atualização de medicamento com dados válidos |
| **Técnica** | Partição de Equivalência |
| **Partição** | P1 — Dados válidos com token |
| **Rastreabilidade** | RF6 / HU8 / RN9 / RN11 |
| **Dados de Entrada** | `PUT /medicamentos/1` · body: `{ "descricao": "Analgésico e antipirético atualizado para uso na rede pública." }` · Header: `Authorization: Bearer {token_admin}` |
| **Resultado Esperado** | `200 — Medicamento atualizado com sucesso` |
