# Documentação do Endpoint — Teste de API 1

## Endpoint
`GET /medicamentos`

## Descrição
Responsável pela listagem e busca de medicamentos disponíveis na rede pública do Brasil.
Quando nenhum parâmetro é informado, retorna todos os medicamentos cadastrados.
Aceita filtros opcionais por nome, substância ou categoria terapêutica.
Referências: **RF1**, **RF2**, **RF10**, **HU1**, **HU2**, **HU13**, **RN1**, **RN3**, **RN4**.

---

## Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Query Parameters (todos opcionais)
| Parâmetro | Tipo | Descrição | Exemplo |
|-----------|------|-----------|---------|
| `nome` | string | Filtra por nome comercial | `?nome=Paracetamol` |
| `substancia` | string | Filtra por substância ativa | `?substancia=Dipirona` |
| `categoria` | string | Filtra por categoria terapêutica | `?categoria=Analgésico` |

> Se nenhum parâmetro for informado, retorna todos os medicamentos disponíveis na rede pública.

---

## Respostas

### 200 — Listagem com sucesso
```json
{
  "status": "sucesso",
  "total": 5,
  "dados": [
    {
      "id": 1,
      "nome": "Paracetamol 500mg",
      "substancias": ["Paracetamol"],
      "dataCriacao": "01/01/1956",
      "categoriaTerapeutica": "Analgésico",
      "tipoMedicamento": "genérico",
      "disponivelRedePublica": true
    }
  ]
}
```

### 404 — Nenhum resultado encontrado
```json
{
  "status": "erro",
  "mensagem": "Nenhum medicamento encontrado para os critérios informados",
  "codigoErro": "NENHUM_RESULTADO",
  "timestamp": "2026-05-27T10:00:00Z"
}
```
