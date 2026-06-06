# Documentação da API — Busca de Medicamento por Nome

## Endpoint

```
GET /api/medicamentos
```

## Descrição

Permite a pesquisa de medicamentos disponíveis na rede pública pelo nome comercial.

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Query Parameters

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| nome | string | Nome ou parte do nome do medicamento |

### Exemplo de Requisição

```
GET /api/medicamentos?nome=Paracetamol
```

## Respostas

### 200 — Resultados encontrados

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

### 200 — Nenhum resultado encontrado

```json
{
  "status": "sucesso",
  "mensagem": "Nenhum medicamento encontrado",
  "dados": []
}
```
