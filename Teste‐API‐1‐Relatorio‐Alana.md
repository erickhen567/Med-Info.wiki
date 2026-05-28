# Relatório de Execução — Teste de API 1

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

### CT01 — Login com credenciais válidas
- **Resultado esperado:** `200 — Login realizado com sucesso`
- **Resultado obtido:** `200 — Login realizado com sucesso`
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "perfil": "administrador",
    "email": "admin@medinfo.com"
  }
}
```
![CT01](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/api1-ct01.png)

---

### CT02 — Email com formato inválido
- **Resultado esperado:** `400 — Email inválido`
- **Resultado obtido:** `400 — Email inválido`
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-05-27T10:00:00.000Z"
}
```
![CT02](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/api1-ct02.png)

---

### CT03 — Senha incorreta
- **Resultado esperado:** `401 — Credenciais inválidas`
- **Resultado obtido:** `401 — Credenciais inválidas`
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-05-27T10:00:00.000Z"
}
```
![CT03](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/api1-ct03.png)

---

### CT04 — Campo senha ausente
- **Resultado esperado:** `400 — Campos obrigatórios ausentes`
- **Resultado obtido:** `400 — Campos obrigatórios ausentes`
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "erro",
  "mensagem": "Email e senha são obrigatórios",
  "codigoErro": "CAMPOS_OBRIGATORIOS",
  "timestamp": "2026-05-27T10:00:00.000Z"
}
```
![CT04](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/api1-ct04.png)

---

### CT05 — Email inexistente no sistema
- **Resultado esperado:** `401 — Credenciais inválidas`
- **Resultado obtido:** `401 — Credenciais inválidas`
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-05-27T10:00:00.000Z"
}
```
![CT05](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/api1-ct05.png)

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /auth/login`, sem divergências entre resultado obtido e resultado esperado.
