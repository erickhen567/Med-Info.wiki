# Documentação do Endpoint — Teste de API 2

## Endpoint
`GET /medicamentos`

## Descrição
Responsável pela busca de medicamentos disponíveis na rede pública do Brasil.
Permite filtrar por nome, substância ativa ou categoria terapêutica via query parameters.
Referências: **RF1**, **RF2**, **RF10**, **HU1**, **HU2**, **HU13**, **RN1**, **RN3**, **RN4**.

---

## Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Query Parameters (opcionais)
| Parâmetro | Tipo | Descrição | Exemplo |
|-----------|------|-----------|---------|
| `nome` | string | Busca por nome comercial ou parte do nome | `?nome=paracetamol` |
| `substancia` | string | Busca pela substância ativa | `?substancia=Dipirona` |
| `categoria` | string | Filtra por categoria terapêutica | `?categoria=Antibiótico` |

> Se nenhum parâmetro for informado, retorna todos os medicamentos disponíveis.

---

## Respostas

### 200 — Medicamentos encontrados
```json
{
  "status": "sucesso",
  "total": 1,
  "dados": [
    {
      "id": 1,
      "nome": "Paracetamol 500mg",
      "substancias": ["Paracetamol"],
      "dataCriacao": "01/01/1956",
      "descricao": "Analgésico e antipirético...",
      "problemasTratados": ["Cefaleia", "Febre"],
      "informacoesRotulo": "Tomar 1 comprimido a cada 6 horas...",
      "tipoMedicamento": "genérico",
      "categoriaTerapeutica": "Analgésico",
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
