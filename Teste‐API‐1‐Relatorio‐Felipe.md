# Relatório de Execução — CT-02 Cadastro de Data (BVA)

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

## CT-02A — Data 31/12/2025 (limite válido)

**Resultado esperado:** 201 — Medicamento cadastrado com sucesso
**Resultado obtido:** 201 — Medicamento cadastrado com sucesso
**Status:** Aprovado

```json
{ "status": "sucesso", "mensagem": "Medicamento cadastrado com sucesso", "dados": { "dataFabricacao": "31/12/2025" } }
```

---

## CT-02B — Data 01/01/2026 (limite válido)

**Resultado esperado:** 201 — Medicamento cadastrado com sucesso
**Resultado obtido:** 201 — Medicamento cadastrado com sucesso
**Status:** Aprovado

```json
{ "status": "sucesso", "mensagem": "Medicamento cadastrado com sucesso", "dados": { "dataFabricacao": "01/01/2026" } }
```

---

## CT-02C — Data 32/12/2025 (data inexistente)

**Resultado esperado:** 400 — Data inválida
**Resultado obtido:** 400 — Data inválida
**Status:** Aprovado

```json
{ "status": "erro", "mensagem": "Data inválida. Use o formato DD/MM/AAAA", "codigoErro": "DATA_INVALIDA" }
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|:---------------:|:---------:|:----------:|
| 3 | 3 | 0 |

## Conclusão

Os três valores de borda foram processados corretamente: datas válidas aceitas com 201 e data inexistente (32/12) rejeitada com 400.
