# Relatório de Execução — Teste de API 1

## Endpoint Testado
`GET /medicamentos`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 27/05/2026 |

---

## Casos de Teste e Evidências

### CT01 — Listagem sem filtros
- **Resultado esperado:** `200 — Todos os medicamentos`
- **Resultado obtido:** `200 — Todos os medicamentos`
- **Status:** ✅ Aprovado

<img width="556" height="736" alt="api1-ct01" src="https://github.com/user-attachments/assets/1e01dcc6-af2e-49cc-843d-15df550333b6" />


---

### CT02 — Filtro por nome válido (Losartana)
- **Resultado esperado:** `200 — Lista com medicamento Losartana`
- **Resultado obtido:** `200 — Lista com medicamento Losartana`
- **Status:** ✅ Aprovado

<img width="564" height="725" alt="api1-ct02" src="https://github.com/user-attachments/assets/2a1f82ee-1a8c-4c0d-bff0-f87402d4928b" />


---

### CT03 — Filtro por categoria (Hipoglicemiante)
- **Resultado esperado:** `200 — Lista com medicamentos da categoria`
- **Resultado obtido:** `200 — Lista com medicamentos da categoria`
- **Status:** ✅ Aprovado

<img width="559" height="728" alt="api1-ct03" src="https://github.com/user-attachments/assets/fcda8609-d4d3-4363-9990-b0368e2168e6" />


---

### CT04 — Filtro com valor inexistente
- **Resultado esperado:** `404 — Nenhum resultado`
- **Resultado obtido:** `404 — Nenhum resultado`
- **Status:** ✅ Aprovado

<img width="561" height="735" alt="api1-ct04" src="https://github.com/user-attachments/assets/945501f9-4b43-45fb-814c-944c9eac0f59" />


---

### CT05 — Parâmetro com 1 caractere
- **Resultado esperado:** `200 — Lista com resultados`
- **Resultado obtido:** `200 — Lista com resultados`
- **Status:** ✅ Aprovado

<img width="556" height="732" alt="api1-ct05" src="https://github.com/user-attachments/assets/9b303974-d4b7-477b-b63f-9dd6089a4fa6" />

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `GET /medicamentos`, sem divergências entre resultado obtido e resultado esperado.
