# T1 – Cadastro de Medicamento Válido

**Tipo:** Teste de Aceite
**Técnica:** Partição de Equivalência
**Requisito:** R1

## Objetivo

Validar o cadastro de medicamentos com dados válidos.

## Classes de Equivalência

### Válida
- Nome preenchido
- Quantidade maior que zero

### Inválida
- Nome vazio
- Quantidade negativa

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|:------:|:--------:|-----------|-------------------|
| P1 | Nome vazio | Campo nome enviado em branco | Nome é obrigatório |
| P2 | Quantidade negativa | Quantidade menor que zero | Quantidade inválida |
| P3 | Dados válidos | Nome preenchido e quantidade maior que zero | Medicamento cadastrado com sucesso |

## Caso de Teste

### CT01 — Partição P3: Dados válidos

**Dados de Entrada:**
- Nome: Dipirona
- Quantidade: 100

**Resultado Esperado:** Medicamento cadastrado com sucesso.
