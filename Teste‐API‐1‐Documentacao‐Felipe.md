# Documentação da API — Cadastro de Medicamento com Validação de Data

## Endpoint

```
POST /api/medicamentos
```

## Descrição

Responsável pelo cadastro de novos medicamentos. Valida o formato e a existência da data de fabricação (DD/MM/AAAA).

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
  "dataFabricacao": "DD/MM/AAAA",
  "descricao": "string"
}
```

## Respostas

### 201 — Cadastrado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Medicamento cadastrado com sucesso",
  "dados": { "id": 4, "nome": "Ibuprofeno", "dataFabricacao": "31/12/2025" }
}
```

### 400 — Data inválida

```json
{
  "status": "erro",
  "mensagem": "Data inválida. Use o formato DD/MM/AAAA",
  "codigoErro": "DATA_INVALIDA"
}
```
