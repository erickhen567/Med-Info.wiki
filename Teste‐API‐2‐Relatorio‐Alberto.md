# Relatório de Execução — Teste de API 2

## Endpoint Testado
`DELETE /medicamentos/:id`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 27/05/2026 |

---

## Casos de Teste e Evidências

### CT01 — ID válido com token (id=4)
- **Resultado esperado:** `200 — Medicamento removido com sucesso`
- **Resultado obtido:** `200 — Medicamento removido com sucesso`
- **Status:** ✅ Aprovado

> <img width="553" height="735" alt="api2-ct01" src="https://github.com/user-attachments/assets/18710bae-b455-4ae8-9f6a-6a004d4bec99" />

---

### CT02 — Sem token de autenticação
- **Resultado esperado:** `401 — Token não fornecido`
- **Resultado obtido:** `401 — Token não fornecido`
- **Status:** ✅ Aprovado

> <img width="553" height="734" alt="api2-ct02" src="https://github.com/user-attachments/assets/320dc68e-ba7d-43d0-8b9d-25d4319250bc" />

---

### CT03 — ID inexistente (id=99999)
- **Resultado esperado:** `404 — Medicamento não encontrado`
- **Resultado obtido:** `404 — Medicamento não encontrado`
- **Status:** ✅ Aprovado

> <img width="557" height="735" alt="api2-ct03" src="https://github.com/user-attachments/assets/f6159c42-f6bd-481e-8efe-f04fbb854735" />

---

### CT04 — Token inválido
- **Resultado esperado:** `401 — Token inválido`
- **Resultado obtido:** `401 — Token inválido`
- **Status:** ✅ Aprovado

> <img width="553" height="730" alt="api2-ct04" src="https://github.com/user-attachments/assets/d4c2b074-d3ff-4edd-979a-6519919924b1" />

---

### CT05 — ID zero
- **Resultado esperado:** `404 — Medicamento não encontrado`
- **Resultado obtido:** `404 — Medicamento não encontrado`
- **Status:** ✅ Aprovado

> <img width="559" height="730" alt="api2-ct05" src="https://github.com/user-attachments/assets/6d92f1ad-d0e2-4f94-a29a-0bf9b82778b8" />

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `DELETE /medicamentos/:id`, sem divergências entre resultado obtido e resultado esperado.
