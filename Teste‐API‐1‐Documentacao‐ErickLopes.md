# Documentação da API — Cadastro de Medicamento

## Endpoint

```
POST /medicamentos
```

## Descrição

Responsável pelo cadastro de novos medicamentos no sistema.

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Body

```json
{
  "nome": "string",
  "quantidade": "integer"
}
```

## Respostas

### 201 — Medicamento cadastrado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Medicamento cadastrado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Dipirona",
    "quantidade": 100
  }
}
```

### 400 — Nome é obrigatório

```json
{
  "status": "erro",
  "mensagem": "Nome é obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-06-06T14:00:00Z"
}
```

### 400 — Quantidade inválida

```json
{
  "status": "erro",
  "mensagem": "Quantidade inválida",
  "codigoErro": "QUANTIDADE_INVALIDA",
  "timestamp": "2026-06-06T14:00:00Z"
}
```
