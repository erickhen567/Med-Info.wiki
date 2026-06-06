# Relatório de Execução — CT-05 Controle de Acesso Administrativo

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

## CT-05A — Regra 1: Admin autenticado

**Resultado esperado:** 201 — Medicamento cadastrado com sucesso
**Resultado obtido:** 201 — Medicamento cadastrado com sucesso
**Status:** Aprovado

```json
{ "status": "sucesso", "mensagem": "Medicamento cadastrado com sucesso" }
```

---

## CT-05B — Regra 2: Usuário comum

**Resultado esperado:** 403 — Acesso restrito a administradores
**Resultado obtido:** 403 — Acesso restrito a administradores
**Status:** Aprovado

```json
{ "status": "erro", "mensagem": "Acesso restrito a administradores", "codigoErro": "ACESSO_NEGADO" }
```

---

## CT-05C — Regra 3: Sem autenticação

**Resultado esperado:** 401 — Token não fornecido
**Resultado obtido:** 401 — Token não fornecido
**Status:** Aprovado

```json
{ "status": "erro", "mensagem": "Token não fornecido", "codigoErro": "TOKEN_AUSENTE" }
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|:---------------:|:---------:|:----------:|
| 3 | 3 | 0 |

## Conclusão

As três regras da tabela de decisão foram validadas corretamente. Apenas administradores autenticados obtiveram acesso, confirmando o controle de acesso esperado pelo requisito R5.
