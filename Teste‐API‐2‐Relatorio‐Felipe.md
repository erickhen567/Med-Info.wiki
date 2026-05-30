# Relatório de Execução — Teste de API 2

## Endpoint Testado
`GET /medicamentos/:id`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 27/05/2026 |

---

## Casos de Teste e Evidências

### CT01 — ID válido existente (id=1)
- **Resultado esperado:** `200 — Dados completos do medicamento`
- **Resultado obtido:** `200 — Dados completos do medicamento`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT02 — Outro ID válido existente (id=3)
- **Resultado esperado:** `200 — Dados completos do medicamento`
- **Resultado obtido:** `200 — Dados completos do medicamento`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT03 — ID inexistente (id=99999)
- **Resultado esperado:** `404 — Medicamento não encontrado`
- **Resultado obtido:** `404 — Medicamento não encontrado`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT04 — ID inválido (texto)
- **Resultado esperado:** `404 — Medicamento não encontrado`
- **Resultado obtido:** `404 — Medicamento não encontrado`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT05 — ID mínimo (id=1)
- **Resultado esperado:** `200 — Dados do primeiro medicamento`
- **Resultado obtido:** `200 — Dados do primeiro medicamento`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `GET /medicamentos/:id`, sem divergências entre resultado obtido e resultado esperado.
