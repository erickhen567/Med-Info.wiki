# Relatório de Execução — CT-01 Pesquisa por Nome

## Endpoint testado

```
GET /api/medicamentos
```

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 06/06/2026 |

## CT-01A — Nome válido (Paracetamol)

**Resultado esperado:** 200 — Item exibido corretamente
**Resultado obtido:** 200 — Item exibido corretamente
**Status:** Aprovado

```json
{
  "status": "sucesso",
  "total": 1,
  "dados": [{ "id": 2, "nome": "Paracetamol", "categoriaTerap": "Analgésico" }]
}
```

---

## CT-01B — Nome inválido (RemedioInexistente123)

**Resultado esperado:** 200 — Mensagem "Nenhum medicamento encontrado"
**Resultado obtido:** 200 — Mensagem "Nenhum medicamento encontrado"
**Status:** Aprovado

```json
{
  "status": "sucesso",
  "mensagem": "Nenhum medicamento encontrado",
  "dados": []
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|:---------------:|:---------:|:----------:|
| 2 | 2 | 0 |

## Conclusão

Ambos os casos de teste apresentaram conformidade com o comportamento esperado, validando corretamente as classes de equivalência válida e inválida da pesquisa por nome.
