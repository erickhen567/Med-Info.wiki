# Relatório de Execução de Testes — CT01 Busca por Nome Válido

## Endpoint testado

```
GET /api/medicamentos?nome=Paracetamol
```

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 06/06/2026 |

## Casos de Teste e Evidências

### CT01 — Busca com nome válido

**Resultado esperado:** 200 — Lista de medicamentos compatíveis exibida
**Resultado obtido:** 200 — Lista de medicamentos compatíveis exibida
**Status:** Aprovado

Evidência (Response Body — Postman)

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

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|:---------------:|:---------:|:----------:|
| 1 | 1 | 0 |

## Conclusão

O teste executado apresentou conformidade com o comportamento esperado. A busca pelo nome "Paracetamol" retornou corretamente os medicamentos compatíveis cadastrados no sistema.
