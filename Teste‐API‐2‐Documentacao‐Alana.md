# Documentação da API — Busca de Medicamento com Entrada Vazia

## Endpoint

```
GET /api/medicamentos
```

## Descrição

Valida o comportamento do sistema ao receber uma busca com campo de nome vazio, verificando se a resposta informa corretamente a ausência de resultados.

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Query Parameters

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| nome | string | Campo enviado vazio |

### Exemplo de Requisição

```
GET /api/medicamentos?nome=MedicamentoInexistente
```

## Respostas

### 200 — Nenhum resultado encontrado

```json
{
  "status": "sucesso",
  "mensagem": "Nenhum medicamento encontrado",
  "dados": []
}
```
