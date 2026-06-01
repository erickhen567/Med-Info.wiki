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

> 📸 _Inserir print do Postman aqui_

---

### CT02 — Filtro por nome válido (Losartana)
- **Resultado esperado:** `200 — Lista com medicamento Losartana`
- **Resultado obtido:** `200 — Lista com medicamento Losartana`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT03 — Filtro por categoria (Hipoglicemiante)
- **Resultado esperado:** `200 — Lista com medicamentos da categoria`
- **Resultado obtido:** `200 — Lista com medicamentos da categoria`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT04 — Filtro com valor inexistente
- **Resultado esperado:** `404 — Nenhum resultado`
- **Resultado obtido:** `404 — Nenhum resultado`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT05 — Parâmetro com 1 caractere
- **Resultado esperado:** `200 — Lista com resultados`
- **Resultado obtido:** `200 — Lista com resultados`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `GET /medicamentos`, sem divergências entre resultado obtido e resultado esperado.
