# Documentação do Endpoint — Teste de API 1

## Endpoint
`PUT /medicamentos/:id`

## Descrição
Responsável pela atualização dos dados de um medicamento existente no sistema Med Info.
Restrito a usuários administradores autenticados via token JWT.
Registra automaticamente a data e o responsável pela alteração.
Referências: **RF6**, **HU8**, **RN9**, **RN11**.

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
| `id` | number | Sim | ID do medicamento a ser atualizado |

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

> Todos os campos são opcionais — apenas os campos enviados serão atualizados.

---

## Respostas

### 200 — Medicamento atualizado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Medicamento atualizado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Paracetamol 500mg",
    "descricao": "Analgésico e antipirético atualizado para uso na rede pública.",
    "atualizadoEm": "2026-05-27T10:00:00.000Z",
    "atualizadoPor": "admin@medinfo.com"
  }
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
