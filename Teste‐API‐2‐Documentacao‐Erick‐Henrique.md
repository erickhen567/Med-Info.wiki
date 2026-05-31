# Documentação do Endpoint — Teste de API 2

## Endpoint
`GET /medicamentos?categoria={valor}`

## Descrição
Responsável pela busca de medicamentos disponíveis na rede pública filtrados por categoria terapêutica.
Retorna todos os medicamentos que pertençam à categoria informada no parâmetro.
Referências: **RF10**, **HU13**, **RN2**, **RN3**, **RN4**.

---

## Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Query Parameters
| Parâmetro | Tipo | Obrigatório | Descrição | Exemplo |
|-----------|------|-------------|-----------|---------|
| `categoria` | string | Não | Categoria terapêutica do medicamento | `?categoria=Analgésico` |

---

## Respostas

### 200 — Medicamentos encontrados
```json
{
  "status": "sucesso",
  "total": 2,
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
    },
    {
      "id": 2,
      "nome": "Dipirona Monoidratada 500mg",
      "substancias": ["Dipirona Monoidratada"],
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
