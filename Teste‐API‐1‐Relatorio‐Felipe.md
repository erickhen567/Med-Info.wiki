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

> 📸 _Inserir print do Postman aqui_

---

### CT02 — Sem token de autenticação
- **Resultado esperado:** `401 — Token não fornecido`
- **Resultado obtido:** `401 — Token não fornecido`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT03 — Campos obrigatórios ausentes
- **Resultado esperado:** `400 — Campos obrigatórios ausentes`
- **Resultado obtido:** `400 — Campos obrigatórios ausentes`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT04 — Data em formato inválido
- **Resultado esperado:** `400 — Data inválida`
- **Resultado obtido:** `400 — Data inválida`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT05 — Medicamento duplicado
- **Resultado esperado:** `409 — Medicamento duplicado`
- **Resultado obtido:** `409 — Medicamento duplicado`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /medicamentos`, sem divergências entre resultado obtido e resultado esperado.
