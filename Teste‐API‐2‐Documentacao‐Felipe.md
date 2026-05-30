# Documentação do Endpoint — Teste de API 2

## Endpoint
`GET /medicamentos/:id`

## Descrição
Responsável pela busca e exibição dos dados completos de um medicamento específico identificado pelo seu ID.
Endpoint público — não requer autenticação.
Referências: **RF3**, **HU3**, **HU4**, **HU5**, **HU6**.

---

## Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Path Parameters
| Parâmetro | Tipo | Obrigatório | Descrição | Exemplo |
|-----------|------|-------------|-----------|---------|
| `id` | number | Sim | ID único do medicamento | `/medicamentos/1` |

---

## Respostas

### 200 — Medicamento encontrado
```json
{
  "status": "sucesso",
  "dados": {
    "id": 1,
    "nome": "Paracetamol 500mg",
    "substancias": ["Paracetamol"],
    "dataCriacao": "01/01/1956",
    "descricao": "Analgésico e antipirético utilizado para alívio de dores leves a moderadas e redução de febre.",
    "problemasTratados": ["Cefaleia", "Febre", "Dores musculares", "Odontalgia"],
    "informacoesRotulo": "Tomar 1 comprimido a cada 6 horas. Não exceder 4 comprimidos por dia.",
    "tipoMedicamento": "genérico",
    "categoriaTerapeutica": "Analgésico",
    "disponivelRedePublica": true,
    "criadoEm": "2026-05-27T10:00:00.000Z"
  }
}
```

### 404 — Medicamento não encontrado
```json
{
  "status": "erro",
  "mensagem": "Medicamento não encontrado",
  "codigoErro": "NAO_ENCONTRADO",
  "timestamp": "2026-05-27T10:00:00Z"
}
```
