# Relatório de Execução — Teste de API 2

## Endpoint Testado
`GET /medicamentos?categoria={valor}`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 27/05/2026 |

---

## Casos de Teste e Evidências

### CT01 — Categoria existente (Analgésico)
- **Resultado esperado:** `200 — Lista com medicamentos da categoria`
- **Resultado obtido:** `200 — Lista com medicamentos da categoria`
- **Status:** ✅ Aprovado

> <img width="521" height="604" alt="api2-ct01" src="https://github.com/user-attachments/assets/7d1835b3-c463-47a9-adc0-c7a576947354" />

---

### CT02 — Categoria parcial (Analg)
- **Resultado esperado:** `200 — Lista com ao menos 1 medicamento`
- **Resultado obtido:** `200 — Lista com ao menos 1 medicamento`
- **Status:** ✅ Aprovado

> <img width="520" height="601" alt="api2-ct02" src="https://github.com/user-attachments/assets/18f738ea-9431-4877-93f9-1122d692f709" />

---

### CT03 — Categoria inexistente
- **Resultado esperado:** `404 — Nenhum resultado`
- **Resultado obtido:** `404 — Nenhum resultado`
- **Status:** ✅ Aprovado

> <img width="519" height="600" alt="api2-ct03" src="https://github.com/user-attachments/assets/8c8d5daf-0b74-46b9-a72a-80e43ca7e770" />

---

### CT04 — Categoria com múltiplos resultados
- **Resultado esperado:** `200 — Múltiplos medicamentos`
- **Resultado obtido:** `200 — Múltiplos medicamentos`
- **Status:** ✅ Aprovado

> <img width="913" height="1600" alt="api2-ct04" src="https://github.com/user-attachments/assets/9775b2c9-65a0-4f09-8d58-caa37c5e73dc" />

---

### CT05 — Busca sem parâmetro
- **Resultado esperado:** `200 — Todos os medicamentos`
- **Resultado obtido:** `200 — Todos os medicamentos`
- **Status:** ✅ Aprovado

> <img width="524" height="601" alt="api2-ct05" src="https://github.com/user-attachments/assets/1aa505a9-1aaa-42e8-9f76-48bd5575a856" />

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `GET /medicamentos?categoria=`, sem divergências entre resultado obtido e resultado esperado.
