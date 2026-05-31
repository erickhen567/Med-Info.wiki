# Modelagem — Teste de Interface 1

## Interface
Tela de Busca de Medicamentos (`index.html`) — Filtro por Substância

## Técnica Utilizada
Tabela de Decisão

## Descrição
Testa a funcionalidade de pesquisa de medicamentos por substância ativa na tela pública do sistema Med Info.
Referências: **RF2**, **HU2**, **HU14**, **RN1**, **RN4**.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|-----------------|------|------|------|------|------|
| R1 — Tipo "Por Substância" selecionado | S | S | S | S | S |
| R2 — Campo de busca preenchido | S | S | S | S | N |
| R3 — Substância existe no banco | S | S (parcial) | N | S (múltiplos) | — |
| **Resultado esperado** | Exibe resultados | Exibe resultados | Nenhum resultado | Múltiplos resultados | Mensagem de validação |

---

## Casos de Teste

### CT01 — Substância completa existente

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Substância |
| Campo de busca | Dipirona Monoidratada |

**Resultado esperado:** Lista com ao menos 1 medicamento contendo a substância informada.

---

### CT02 — Substância parcial existente

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Substância |
| Campo de busca | Amox |

**Resultado esperado:** Lista com medicamentos cuja substância contenha "Amox".

---

### CT03 — Substância inexistente

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Substância |
| Campo de busca | SubstanciaInexistente99 |

**Resultado esperado:** Mensagem informando que nenhum medicamento foi encontrado (RN4).

---

### CT04 — Substância com múltiplos resultados

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Substância |
| Campo de busca | a |

**Resultado esperado:** Lista com múltiplos medicamentos.

---

### CT05 — Campo de busca vazio

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Substância |
| Campo de busca | (vazio) |

**Resultado esperado:** Mensagem de validação informando que é necessário digitar algo para pesquisar.
