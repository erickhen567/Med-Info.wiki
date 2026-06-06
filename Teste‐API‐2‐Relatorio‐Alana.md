# Relatório de Execução de Testes — CT02 Busca Inválida

## Endpoint testado

```
GET /api/medicamentos?nome=MedicamentoInexistente
```

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 06/06/2026 |

## Casos de Teste e Evidências

### CT02 — Busca com entrada inválida

**Resultado esperado:** 200 — Sistema informa que nenhum resultado foi encontrado
**Resultado obtido:** 200 — Sistema informa que nenhum resultado foi encontrado
**Status:** Aprovado

Evidência (Response Body — Postman)

```json
{
  "status": "sucesso",
  "mensagem": "Nenhum medicamento encontrado",
  "dados": []
}
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|:---------------:|:---------:|:----------:|
| 1 | 1 | 0 |

## Conclusão

O teste executado apresentou conformidade com o comportamento esperado. Ao realizar busca com entrada sem correspondência, o sistema retornou corretamente a mensagem "Nenhum medicamento encontrado", atendendo à regra de negócio RN4.
