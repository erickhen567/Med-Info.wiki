# Relatório de Execução — Teste de API 1

## Endpoint Testado
`POST /medicamentos`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 27/05/2026 |

---

## Casos de Teste e Evidências

### CT01 — Dados válidos com token
- **Resultado esperado:** `201 — Medicamento cadastrado com sucesso`
- **Resultado obtido:** `201 — Medicamento cadastrado com sucesso`
- **Status:** ✅ Aprovado

<img width="549" height="730" alt="api1-ct01" src="https://github.com/user-attachments/assets/2904ff01-7d8a-439a-837c-44f4528ea111" />


---

### CT02 — Sem token de autenticação
- **Resultado esperado:** `401 — Token não fornecido`
- **Resultado obtido:** `401 — Token não fornecido`
- **Status:** ✅ Aprovado

<img width="558" height="730" alt="api1-ct02" src="https://github.com/user-attachments/assets/fec6459b-e7d5-46eb-b29f-d8b8331eaf6c" />


---

### CT03 — Campos obrigatórios ausentes
- **Resultado esperado:** `400 — Campos obrigatórios ausentes`
- **Resultado obtido:** `400 — Campos obrigatórios ausentes`
- **Status:** ✅ Aprovado

<img width="555" height="730" alt="api1-ct03" src="https://github.com/user-attachments/assets/c5cb1764-8fe3-491f-9bdb-fc3f00aa3bdb" />


---

### CT04 — Data em formato inválido
- **Resultado esperado:** `400 — Data inválida`
- **Resultado obtido:** `400 — Data inválida`
- **Status:** ✅ Aprovado

<img width="553" height="730" alt="api1-ct04" src="https://github.com/user-attachments/assets/fd580d69-c7a9-470e-96ed-555b4d87e956" />


---

### CT05 — Medicamento duplicado
- **Resultado esperado:** `409 — Medicamento duplicado`
- **Resultado obtido:** `409 — Medicamento duplicado`
- **Status:** ✅ Aprovado

<img width="558" height="732" alt="api1-ct05" src="https://github.com/user-attachments/assets/e3979d4a-7445-4105-a4e8-4655742002e1" />


---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /medicamentos`, sem divergências entre resultado obtido e resultado esperado.
