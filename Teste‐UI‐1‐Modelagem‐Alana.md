# Modelagem — Teste de Interface 1

## Interface
Tela de Busca de Medicamentos (`index.html`)

## Técnica Utilizada
Tabela de Decisão

## Descrição
Testa a funcionalidade de pesquisa de medicamentos da tela pública do sistema Med Info.
Referências: **RF1**, **RF2**, **HU1**, **HU2**, **HU14**, **RN1**, **RN4**.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|-----------------|------|------|------|------|------|
| R1 — Tipo de busca selecionado | Por Nome | Por Nome | Por Nome | Por Substância | Por Nome |
| R2 — Campo de busca preenchido | S | S | S | S | N |
| R3 — Valor existe no banco | S | S (parcial) | N | S | — |
| **Resultado esperado** | Exibe resultados | Exibe resultados | Nenhum resultado | Exibe resultados | Mensagem de validação |

---

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Busca por nome completo existente

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | Paracetamol |

**Resultado esperado:** Lista de medicamentos exibida com ao menos 1 resultado.

---

### CT02 — Busca por nome parcial existente

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | dipiro |

**Resultado esperado:** Lista de medicamentos exibida com ao menos 1 resultado.

---

### CT03 — Busca por nome inexistente

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | medicamentoQueNaoExiste99 |

**Resultado esperado:** Mensagem informando que nenhum medicamento foi encontrado (RN4).

---

### CT04 — Busca por substância existente

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Substância |
| Campo de busca | Dipirona |

**Resultado esperado:** Lista de medicamentos que contêm a substância informada.

---

### CT05 — Busca com campo vazio

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | (vazio) |

**Resultado esperado:** Mensagem de validação informando que é necessário digitar algo para pesquisar.
