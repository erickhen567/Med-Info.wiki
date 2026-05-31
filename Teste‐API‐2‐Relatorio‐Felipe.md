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

<img width="556" height="730" alt="api2-ct01" src="https://github.com/user-attachments/assets/45ce70e1-bed3-47cd-a807-71f0f233edac" />


---

### CT02 — Outro ID válido existente (id=3)
- **Resultado esperado:** `200 — Dados completos do medicamento`
- **Resultado obtido:** `200 — Dados completos do medicamento`
- **Status:** ✅ Aprovado

<img width="559" height="729" alt="api2-ct02" src="https://github.com/user-attachments/assets/780ac378-26d3-4e87-8b13-5f380abe4df9" />


---

### CT03 — ID inexistente (id=99999)
- **Resultado esperado:** `404 — Medicamento não encontrado`
- **Resultado obtido:** `404 — Medicamento não encontrado`
- **Status:** ✅ Aprovado

<img width="555" height="730" alt="api2-ct03" src="https://github.com/user-attachments/assets/e99601f1-70b5-49ab-b7ae-ed99cf2b6cfd" />


---

### CT04 — ID inválido (texto)
- **Resultado esperado:** `404 — Medicamento não encontrado`
- **Resultado obtido:** `404 — Medicamento não encontrado`
- **Status:** ✅ Aprovado

<img width="573" height="732" alt="api2-ct04" src="https://github.com/user-attachments/assets/89899b4a-0c26-4c19-91b7-7dae38ddf951" />


---

### CT05 — ID mínimo (id=1)
- **Resultado esperado:** `200 — Dados do primeiro medicamento`
- **Resultado obtido:** `200 — Dados do primeiro medicamento`
- **Status:** ✅ Aprovado

<img width="555" height="730" alt="api2-ct05" src="https://github.com/user-attachments/assets/402aa455-68df-4c4a-b041-4800e8f807d0" />


---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `GET /medicamentos/:id`, sem divergências entre resultado obtido e resultado esperado.
