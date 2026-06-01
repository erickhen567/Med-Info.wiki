# Documentação do Endpoint — Teste de API 2

## Endpoint
`POST /auth/login`

## Descrição
Responsável pela autenticação de usuários administradores no sistema Med Info.
Recebe email e senha, valida as credenciais e retorna um token JWT válido por 24 horas.
Referências: **RF5**, **HU11**, **RN12**.

---

## Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Body
```json
{
  "email": "string",
  "senha": "string"
}
```

---

## Respostas

### 200 — Login realizado com sucesso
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

### 400 — Campos obrigatórios ausentes
```json
{
  "status": "erro",
  "mensagem": "Email e senha são obrigatórios",
  "codigoErro": "CAMPOS_OBRIGATORIOS",
  "timestamp": "2026-05-27T10:00:00Z"
}
```

### 400 — Email inválido
```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-05-27T10:00:00Z"
}
```

### 401 — Credenciais inválidas
```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-05-27T10:00:00Z"
}
```
