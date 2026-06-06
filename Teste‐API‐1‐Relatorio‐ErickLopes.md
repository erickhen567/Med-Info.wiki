# Relatório de Execução de Testes — CT01 Cadastro de Medicamento

## Endpoint testado

```
POST /medicamentos
```

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 06/06/2026 |

## Casos de Teste e Evidências

### CT01 — Cadastro com dados válidos

**Resultado esperado:** 201 — Medicamento cadastrado com sucesso
**Resultado obtido:** 201 — Medicamento cadastrado com sucesso
**Status:** Aprovado

Evidência (Response Body — Postman)

```json
{
  "status": "sucesso",
  "mensagem": "Medicamento cadastrado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Dipirona",
    "quantidade": 100
  }
}
```
<img width="1106" height="669" alt="image" src="https://github.com/user-attachments/assets/e5bbd0ad-1afa-4591-9782-45062253e46c" />



## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|:---------------:|:---------:|:----------:|
| 1 | 1 | 0 |

## Conclusão

O teste executado apresentou conformidade com o comportamento esperado do endpoint, sem divergências entre resultado obtido e resultado esperado.
