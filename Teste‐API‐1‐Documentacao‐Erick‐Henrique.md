# Documentação da API — Limite de Caracteres no Cadastro

## Endpoint

```
POST /api/medicamentos
```

## Descrição

Valida o limite máximo de caracteres do campo `nome` ao cadastrar um medicamento. O sistema aceita até 255 caracteres e rejeita entradas com 256 ou mais.

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {token} |

### Body

```json
{
  "nome": "string (máx. 255 caracteres)",
  "substancias": ["string"],
  "dataFabricacao": "DD/MM/AAAA",
  "descricao": "string"
}
```

## Respostas

### 201 — Nome aceito (até 255 chars)

```json
{
  "status": "sucesso",
  "mensagem": "Medicamento cadastrado com sucesso"
}
```

### 400 — Nome excede limite

```json
{
  "status": "erro",
  "mensagem": "Nome excede o limite de 255 caracteres",
  "codigoErro": "NOME_MUITO_LONGO"
}
```
