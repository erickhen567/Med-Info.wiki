# Relatório de Execução — Teste de API 2

## Endpoint Testado
`POST /auth/login`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 27/05/2026 |

---

## Casos de Teste e Evidências

### CT01 — Senha vazia
- **Resultado esperado:** `400 — Campos obrigatórios`
- **Resultado obtido:** `400 — Campos obrigatórios`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT02 — Senha com 1 caractere
- **Resultado esperado:** `401 — Credenciais inválidas`
- **Resultado obtido:** `401 — Credenciais inválidas`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT03 — Credenciais corretas
- **Resultado esperado:** `200 — Login realizado com sucesso`
- **Resultado obtido:** `200 — Login realizado com sucesso`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT04 — Senha com espaço
- **Resultado esperado:** `401 — Credenciais inválidas`
- **Resultado obtido:** `401 — Credenciais inválidas`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

### CT05 — Email inexistente com formato válido
- **Resultado esperado:** `401 — Credenciais inválidas`
- **Resultado obtido:** `401 — Credenciais inválidas`
- **Status:** ✅ Aprovado

> 📸 _Inserir print do Postman aqui_

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados com Análise de Valor Limite apresentaram conformidade com o comportamento esperado do endpoint `POST /auth/login`, sem divergências entre resultado obtido e resultado esperado.
