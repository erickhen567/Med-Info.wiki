# Documentação do Endpoint — Teste de API 1

## Endpoint
`POST /medicamentos`

## Descrição
Responsável pelo cadastro de novos medicamentos no banco de dados do sistema Med Info.
Restrito a usuários administradores autenticados via token JWT.
Referências: **RF4**, **HU7**, **RN5**, **RN9**, **RN10**, **RN11**.

---

## Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {token} |

### Body
```json
{
  "nome": "string",
  "substancias": ["string"],
  "dataCriacao": "DD/MM/AAAA",
  "descricao": "string",
  "problemasTratados": ["string"],
  "informacoesRotulo": "string",
  "tipoMedicamento": "string",
  "categoriaTerapeutica": "string"
}
```

> **Campos obrigatórios:** `nome`, `substancias`, `dataCriacao`, `descricao`, `problemasTratados`, `informacoesRotulo`

---

## Respostas

### 201 — Medicamento cadastrado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Medicamento cadastrado com sucesso",
  "dados": {
    "id": 6,
    "nome": "Ibuprofeno 400mg",
    "substancias": ["Ibuprofeno"],
    "dataCriacao": "10/05/1969",
    "descricao": "Anti-inflamatório não esteroidal...",
    "problemasTratados": ["Inflamação", "Dor", "Febre"],
    "informacoesRotulo": "Tomar com alimentos...",
    "tipoMedicamento": "genérico",
    "categoriaTerapeutica": "Anti-inflamatório",
    "disponivelRedePublica": true,
    "criadoEm": "2026-05-27T10:00:00.000Z"
  }
}
```

### 400 — Campos obrigatórios ausentes
```json
{
  "status": "erro",
  "mensagem": "Campos obrigatórios ausentes: substancias, descricao",
  "codigoErro": "CAMPOS_OBRIGATORIOS",
  "timestamp": "2026-05-27T10:00:00Z"
}
```

### 400 — Data inválida
```json
{
  "status": "erro",
  "mensagem": "Data de criação deve estar no formato DD/MM/AAAA",
  "codigoErro": "DATA_INVALIDA",
  "timestamp": "2026-05-27T10:00:00Z"
}
```

### 401 — Token não fornecido
```json
{
  "status": "erro",
  "mensagem": "Token de autenticação não fornecido",
  "codigoErro": "TOKEN_AUSENTE",
  "timestamp": "2026-05-27T10:00:00Z"
}
```

### 409 — Medicamento duplicado
```json
{
  "status": "erro",
  "mensagem": "Já existe um medicamento com este nome e data de criação",
  "codigoErro": "MEDICAMENTO_DUPLICADO",
  "timestamp": "2026-05-27T10:00:00Z"
}
```
