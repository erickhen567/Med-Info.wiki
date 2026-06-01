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

<img width="557" height="730" alt="api2-ct01" src="https://github.com/user-attachments/assets/ff799bfa-ceff-4df2-accd-8b3f79910c31" />

---

### CT02 — Senha com 1 caractere
- **Resultado esperado:** `401 — Credenciais inválidas`
- **Resultado obtido:** `401 — Credenciais inválidas`
- **Status:** ✅ Aprovado

<img width="561" height="731" alt="api2-ct02" src="https://github.com/user-attachments/assets/1593911f-b44d-475a-8c81-b820097982d7" />
---

### CT03 — Credenciais corretas
- **Resultado esperado:** `200 — Login realizado com sucesso`
- **Resultado obtido:** `200 — Login realizado com sucesso`
- **Status:** ✅ Aprovado

<img width="557" height="728" alt="api2-ct03" src="https://github.com/user-attachments/assets/b06274c4-61d8-41d7-aa09-9c8ace838915" />

---

### CT04 — Senha com espaço
- **Resultado esperado:** `401 — Credenciais inválidas`
- **Resultado obtido:** `401 — Credenciais inválidas`
- **Status:** ✅ Aprovado

<img width="563" height="732" alt="api2-ct04" src="https://github.com/user-attachments/assets/11525a3e-8867-43cb-bd98-c98cf920cef3" />

---

### CT05 — Email inexistente com formato válido
- **Resultado esperado:** `401 — Credenciais inválidas`
- **Resultado obtido:** `401 — Credenciais inválidas`
- **Status:** ✅ Aprovado

<img width="554" height="727" alt="api2-ct05" src="https://github.com/user-attachments/assets/587b0496-a399-4e90-b73e-2304b58d1004" />

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados com Análise de Valor Limite apresentaram conformidade com o comportamento esperado do endpoint `POST /auth/login`, sem divergências entre resultado obtido e resultado esperado.
