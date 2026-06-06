# Documentação da API — Controle de Acesso Administrativo

## Endpoint testado

```
POST /api/medicamentos
```

## Descrição

Endpoint restrito a administradores. Valida as três regras de acesso da tabela de decisão.

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {token} (obrigatório) |

## Respostas

### 201 — Admin autenticado (Regra 1)

```json
{ "status": "sucesso", "mensagem": "Medicamento cadastrado com sucesso" }
```

### 403 — Usuário comum (Regra 2)

```json
{
  "status": "erro",
  "mensagem": "Acesso restrito a administradores",
  "codigoErro": "ACESSO_NEGADO"
}
```

### 401 — Sem autenticação (Regra 3)

```json
{
  "status": "erro",
  "mensagem": "Token não fornecido",
  "codigoErro": "TOKEN_AUSENTE"
}
```
