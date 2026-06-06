# Relatório de Execução — CT-04 Limite Máximo de Caracteres

## Endpoint testado

```
POST /api/medicamentos
```

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 06/06/2026 |

## CT-04A — Nome com 255 caracteres

**Resultado esperado:** 201 — Medicamento cadastrado com sucesso
**Resultado obtido:** 201 — Medicamento cadastrado com sucesso
**Status:** Aprovado

```json
{ "status": "sucesso", "mensagem": "Medicamento cadastrado com sucesso" }
```

---

## CT-04B — Nome com 256 caracteres

**Resultado esperado:** 400 — Nome excede o limite de 255 caracteres
**Resultado obtido:** 400 — Nome excede o limite de 255 caracteres
**Status:** Aprovado

```json
{ "status": "erro", "mensagem": "Nome excede o limite de 255 caracteres", "codigoErro": "NOME_MUITO_LONGO" }
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|:---------------:|:---------:|:----------:|
| 2 | 2 | 0 |

## Conclusão

O sistema aplicou corretamente o limite de 255 caracteres: o nome no limite foi aceito e o nome acima do limite foi rejeitado conforme esperado.
