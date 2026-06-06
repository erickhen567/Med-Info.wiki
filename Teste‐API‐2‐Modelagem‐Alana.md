# CT02 – Busca Inválida

**ID:** CT02
**Tipo:** Aceite
**Técnica:** Partição de Equivalência
**Requisito / Falha:** R1 / F6

## Objetivo

Validar que o sistema exibe mensagem adequada ao realizar busca com entrada vazia ou sem correspondência.

## Classes de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|:------:|:--------:|-----------|-------------------|
| P1 | Nome válido | Nome de medicamento existente | Lista de medicamentos exibida |
| P2 | Entrada inválida | Campo vazio ou sem correspondência | Mensagem informando ausência de resultados |

## Caso de Teste

### CT02 — Partição P2: Entrada inválida

**Passos:**
1. Acessar a tela de busca
2. Não preencher o campo (entrada vazia)
3. Clicar em pesquisar

**Dados de Entrada:**
- Nome: (campo vazio)

**Resultado Esperado:** O sistema deve exibir mensagem informando que nenhum resultado foi encontrado.
