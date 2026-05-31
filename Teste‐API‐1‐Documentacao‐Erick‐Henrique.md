# Documentação do Endpoint — Teste de API 1

## Endpoint
`GET /medicamentos?substancia={valor}`

## Descrição
Responsável pela busca de medicamentos disponíveis na rede pública do Brasil filtrados por substância ativa.
Retorna todos os medicamentos que contenham a substância informada no parâmetro.
Referências: **RF2**, **HU2**, **RN1**, **RN3**, **RN4**.

---

## Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Query Parameters
| Parâmetro | Tipo | Obrigatório | Descrição | Exemplo |
|-----------|------|-------------|-----------|---------|
| `substancia` | string | Não | Substância ativa do medicamento | `?substancia=Dipirona Monoidratada` |

---

## Respostas

### 200 — Medicamentos encontrados
```json
{
  "status": "sucesso",
  "total": 1,
  "dados": [
    {
      "id": 2,
      "nome": "Dipirona Monoidratada 500mg",
      "substancias": ["Dipirona Monoidratada"],
      "dataCriacao": "15/03/1922",
      "descricao": "Analgésico e antipirético de amplo uso na rede pública...",
      "problemasTratados": ["Febre", "Cólica", "Dor pós-operatória"],
      "informacoesRotulo": "Adultos: 1 comprimido até 4 vezes ao dia...",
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
