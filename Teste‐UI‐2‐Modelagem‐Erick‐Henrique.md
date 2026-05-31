# Modelagem — Teste de Interface 2

## Interface
Tela de Busca de Medicamentos (`index.html`) — Filtro por Categoria Terapêutica

## Técnica Utilizada
Particionamento de Equivalência

## Descrição
Testa a funcionalidade de pesquisa de medicamentos por categoria terapêutica na tela pública do sistema Med Info.
Referências: **RF10**, **HU13**, **HU14**, **RN2**, **RN4**.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Categoria válida existente | Categoria terapêutica cadastrada no sistema | Lista de medicamentos exibida |
| P2 | Categoria parcial existente | Parte do nome de uma categoria cadastrada | Lista de medicamentos exibida |
| P3 | Categoria inexistente | Categoria não cadastrada no sistema | Mensagem de nenhum resultado |
| P4 | Campo vazio | Formulário enviado sem preencher o campo | Mensagem de validação |
| P5 | Categoria com múltiplos resultados | Categoria com mais de um medicamento | Múltiplos resultados exibidos |

---

## Casos de Teste

### CT01 — Partição P1: Categoria válida existente

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Categoria |
| Campo de busca | Analgésico |

**Resultado esperado:** Lista com medicamentos da categoria Analgésico.

---

### CT02 — Partição P2: Categoria parcial existente

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Categoria |
| Campo de busca | Analg |

**Resultado esperado:** Lista com medicamentos cuja categoria contenha "Analg".

---

### CT03 — Partição P3: Categoria inexistente

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Categoria |
| Campo de busca | CategoriaInexistente99 |

**Resultado esperado:** Mensagem informando que nenhum medicamento foi encontrado (RN4).

---

### CT04 — Partição P4: Campo vazio

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Categoria |
| Campo de busca | (vazio) |

**Resultado esperado:** Mensagem de validação informando que é necessário digitar algo.

---

### CT05 — Partição P5: Categoria com múltiplos resultados

| Campo | Valor |
|-------|-------|
| Tipo de busca | Por Categoria |
| Campo de busca | Antibiótico |

**Resultado esperado:** Lista com múltiplos medicamentos da categoria Antibiótico.
