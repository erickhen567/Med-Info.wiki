# CT01 – Busca por Nome Válido

**ID:** CT01
**Tipo:** Aceite
**Técnica:** Partição de Equivalência
**Requisito / Falha:** R1 / F1

## Objetivo

Validar que o sistema retorna corretamente medicamentos ao realizar busca por nome válido.

## Classes de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|:------:|:--------:|-----------|-------------------|
| P1 | Nome válido | Nome de medicamento existente no sistema | Lista de medicamentos compatíveis exibida |
| P2 | Nome inválido | Nome sem correspondência no banco | Nenhum resultado encontrado |

## Caso de Teste

### CT01 — Partição P1: Nome válido

**Passos:**
1. Acessar a tela de busca
2. Inserir o nome do medicamento
3. Clicar em pesquisar

**Dados de Entrada:**
- Nome: Paracetamol

**Resultado Esperado:** O sistema deve exibir uma lista de medicamentos compatíveis.
