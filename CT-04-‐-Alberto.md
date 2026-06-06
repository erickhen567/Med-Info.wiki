Data em Formato Inválido

| Campo | Detalhe |
|-------|---------|
| **ID** | CT-Alberto-04 |
| **Título** | Atualização com data fora do padrão DD/MM/AAAA |
| **Técnica** | Partição de Equivalência |
| **Partição** | P4 — Data em formato inválido |
| **Rastreabilidade** | RF6 / HU8 / RN8 |
| **Dados de Entrada** | `PUT /medicamentos/1` · body: `{ "dataFabricacao": "1956-01-01" }` · Header: `Authorization: Bearer {token_admin}` |
| **Resultado Esperado** | `400 — Data inválida. Use o formato DD/MM/AAAA` |
