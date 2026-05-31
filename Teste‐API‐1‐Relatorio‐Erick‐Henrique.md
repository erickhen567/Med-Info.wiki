# Relatório de Execução — Teste de API 1

## Endpoint Testado
`GET /medicamentos?substancia={valor}`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 27/05/2026 |

---

## Casos de Teste e Evidências

### CT01 — Substância completa existente
- **Resultado esperado:** `200 — Lista com ao menos 1 medicamento`
- **Resultado obtido:** `200 — Lista com 1 medicamento`
- **Status:** ✅ Aprovado

> <img width="525" height="581" alt="api1-ct01" src="https://github.com/user-attachments/assets/313ad338-b53e-41b4-8ea9-fdc114daad43" />

---

### CT02 — Substância parcial existente
- **Resultado esperado:** `200 — Lista com ao menos 1 medicamento`
- **Resultado obtido:** `200 — Lista com 1 medicamento`
- **Status:** ✅ Aprovado

> <img width="533" height="606" alt="api1-ct02" src="https://github.com/user-attachments/assets/6e175b5b-5b83-4a93-8a2a-769ad9e38ed2" />

---

### CT03 — Substância inexistente
- **Resultado esperado:** `404 — Nenhum resultado`
- **Resultado obtido:** `404 — Nenhum resultado`
- **Status:** ✅ Aprovado

> <img width="521" height="601" alt="api1-ct03" src="https://github.com/user-attachments/assets/374778e1-2628-43b4-88b8-302782985550" />

---

### CT04 — Substância com múltiplos resultados
- **Resultado esperado:** `200 — Múltiplos medicamentos`
- **Resultado obtido:** `200 — Múltiplos medicamentos`
- **Status:** ✅ Aprovado

> <img width="527" height="603" alt="api1-ct04" src="https://github.com/user-attachments/assets/98af147a-a3a6-4611-be3e-3dcde67f8475" />

---

### CT05 — Busca sem parâmetro
- **Resultado esperado:** `200 — Todos os medicamentos`
- **Resultado obtido:** `200 — Todos os medicamentos`
- **Status:** ✅ Aprovado

> <img width="529" height="600" alt="api1-ct05" src="https://github.com/user-attachments/assets/bf5f5c00-1f9f-4996-8a46-2c6d03036753" />

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `GET /medicamentos?substancia=`, sem divergências entre resultado obtido e resultado esperado.
