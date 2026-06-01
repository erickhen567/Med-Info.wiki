# Relatório de Execução — Teste de API 1

## Endpoint Testado
`PUT /medicamentos/:id`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 27/05/2026 |

---

## Casos de Teste e Evidências

### CT01 — Atualização com dados válidos
- **Resultado esperado:** `200 — Medicamento atualizado com sucesso`
- **Resultado obtido:** `200 — Medicamento atualizado com sucesso`
- **Status:** ✅ Aprovado

> <img width="561" height="729" alt="api1-ct01" src="https://github.com/user-attachments/assets/22f2881d-4b99-4983-9f02-168e058c00d4" />

---

### CT02 — Sem token de autenticação
- **Resultado esperado:** `401 — Token não fornecido`
- **Resultado obtido:** `401 — Token não fornecido`
- **Status:** ✅ Aprovado

> <img width="553" height="731" alt="api1-ct02" src="https://github.com/user-attachments/assets/cb9a8307-0ef8-4623-a572-2f5915189126" />

---

### CT03 — ID inexistente
- **Resultado esperado:** `404 — Medicamento não encontrado`
- **Resultado obtido:** `404 — Medicamento não encontrado`
- **Status:** ✅ Aprovado

> <img width="554" height="734" alt="api1-ct03" src="https://github.com/user-attachments/assets/eb034bd6-725a-433b-94fa-9337252a646f" />

---

### CT04 — Data em formato inválido
- **Resultado esperado:** `400 — Data inválida`
- **Resultado obtido:** `400 — Data inválida`
- **Status:** ✅ Aprovado

> <img width="556" height="729" alt="api1-ct04" src="https://github.com/user-attachments/assets/2dbe828a-6c62-4de4-bb67-8c2c21318896" />

---

### CT05 — Token inválido
- **Resultado esperado:** `401 — Token inválido`
- **Resultado obtido:** `401 — Token inválido`
- **Status:** ✅ Aprovado

> <img width="549" height="732" alt="api1-ct05" src="https://github.com/user-attachments/assets/dc5f6515-ad62-4266-967a-c7a3dc830276" />

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `PUT /medicamentos/:id`, sem divergências entre resultado obtido e resultado esperado.
