# Documentação do Endpoint — Teste de API 2

## Endpoint
`DELETE /medicamentos/:id`

## Descrição
Responsável pela exclusão de um medicamento do sistema Med Info.
Restrito a usuários administradores autenticados via token JWT.
Verifica a existência do medicamento antes de realizar a exclusão.
Referências: **RF7**, **HU9**, **RN9**.

---

## Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {token} |

### Path Parameters
| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `id` | number | Sim | ID do medicamento a ser excluído |

### Body
Não aplicável.

---

## Respostas

### 200 — Medicamento removido com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Medicamento removido com sucesso"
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

### 401 — Token inválido
```json
{
  "status": "erro",
  "mensagem": "Token inválido ou expirado",
  "codigoErro": "TOKEN_INVALIDO",
  "timestamp": "2026-05-27T10:00:00Z"
}
```

### 404 — Medicamento não encontrado
```json
{
  "status": "erro",
  "mensagem": "Medicamento não encontrado",
  "codigoErro": "NAO_ENCONTRADO",
  "timestamp": "2026-05-27T10:00:00Z"
}
```
