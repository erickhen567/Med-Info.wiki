# Modelagem — Teste de Interface 1

## Interface
Tela de Busca de Medicamentos (`index.html`) — Listagem Geral

## Técnica Utilizada
Análise de Valor Limite

## Descrição
Testa a funcionalidade de listagem geral de medicamentos na tela pública do sistema Med Info,
com foco nos limites da quantidade de resultados exibidos e no comportamento da interface.
Referências: **RF1**, **HU1**, **HU14**, **RN3**.

---

## Análise de Valor Limite

| Índice | Caso | Condição | Resultado Esperado |
|--------|------|----------|-------------------|
| VL1 | Listagem completa | Nenhum filtro aplicado | Todos os medicamentos exibidos |
| VL2 | Busca com 1 caractere | Valor mínimo no campo | Resultados ou mensagem de vazio |
| VL3 | Busca com nome exato | Nome completo do medicamento | Exatamente 1 resultado |
| VL4 | Busca sem preencher campo | Campo vazio ao pesquisar | Mensagem de validação |
| VL5 | Troca de tipo de busca | Mudar filtro sem pesquisar | Placeholder atualizado |

---

## Casos de Teste

### CT01 — Listagem completa sem filtros

| Ação | Valor |
|------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | (qualquer letra presente em todos) |

**Resultado esperado:** Múltiplos medicamentos exibidos na lista.

---

### CT02 — Busca com 1 caractere

| Ação | Valor |
|------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | L |

**Resultado esperado:** Lista com medicamentos cujo nome contenha "L".

---

### CT03 — Busca com nome exato

| Ação | Valor |
|------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | Metformina 850mg |

**Resultado esperado:** Exatamente 1 resultado correspondente ao nome exato.

---

### CT04 — Campo vazio ao pesquisar

| Ação | Valor |
|------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | (vazio) |

**Resultado esperado:** Mensagem de validação informando que é necessário digitar algo.

---

### CT05 — Troca do tipo de busca

| Ação | Valor |
|------|-------|
| Ação | Selecionar "Por Substância" no dropdown |
| Campo de busca | (não preencher) |

**Resultado esperado:** Placeholder do campo atualizado para "Ex: Dipirona Monoidratada".
