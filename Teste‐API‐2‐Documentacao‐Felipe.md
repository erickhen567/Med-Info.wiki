# Documentação da API — Pesquisa de Medicamento por Nome

## Endpoint

```
GET /api/medicamentos
```

## Descrição

Permite pesquisar medicamentos disponíveis na rede pública pelo nome comercial.

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Query Parameters

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| nome | string | Nome ou parte do nome do medicamento |

## Respostas

### 200 — Resultado encontrado

```json
{
  "status": "sucesso",
  "total": 1,
  "dados": [
    {
      "id": 2,
      "nome": "Paracetamol",
      "substancias": ["Paracetamol"],
      "categoriaTerap": "Analgésico",
      "tipo": "referencia",
      "dataFabricacao": "20/02/2024"
    }
  ]
}
```

### 200 — Nenhum resultado

```json
{
  "status": "sucesso",
  "mensagem": "Nenhum medicamento encontrado",
  "dados": []
}
```
