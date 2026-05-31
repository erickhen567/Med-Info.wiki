# Modelagem — Teste de API 2

## Endpoint
`GET /medicamentos?categoria={valor}`

## Técnica Utilizada
Particionamento de Equivalência + Análise de Valor Limite

## Descrição
Testa o endpoint de busca de medicamentos por categoria terapêutica no sistema Med Info.
O endpoint retorna todos os medicamentos disponíveis na rede pública pertencentes à categoria informada.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Categoria existente | Categoria terapêutica cadastrada no sistema | 200 — Lista com resultados |
| P2 | Categoria parcial existente | Parte do nome de uma categoria cadastrada | 200 — Lista com resultados |
| P3 | Categoria inexistente | Categoria que não corresponde a nenhum medicamento | 404 — Nenhum resultado |
| P4 | Categoria com múltiplos resultados | Categoria com mais de um medicamento cadastrado | 200 — Múltiplos resultados |

## Análise de Valor Limite

| Índice | Caso | Descrição | Resultado Esperado |
|--------|------|-----------|-------------------|
| VL1 | Categoria em maiúsculo | Mesmo valor em caixa alta | 200 — Lista com resultados |
| VL2 | Busca sem parâmetro | Retorna todos os medicamentos | 200 — Todos os medicamentos |

---

## Casos de Teste

### CT01 — Partição P1: Categoria existente
```
GET /medicamentos?categoria=Analgésico
```
**Resultado esperado:** `200 — Lista com medicamentos da categoria Analgésico`

---

### CT02 — Partição P2: Categoria parcial
```
GET /medicamentos?categoria=Analg
```
**Resultado esperado:** `200 — Lista com medicamentos cuja categoria contenha "Analg"`

---

### CT03 — Partição P3: Categoria inexistente
```
GET /medicamentos?categoria=CategoriaInexistente99
```
**Resultado esperado:** `404 — Nenhum medicamento encontrado`

---

### CT04 — Partição P4: Categoria com múltiplos resultados
```
GET /medicamentos?categoria=Antibiótico
```
**Resultado esperado:** `200 — Lista com múltiplos medicamentos`

---

### CT05 — Valor Limite VL2: Busca sem parâmetro
```
GET /medicamentos
```
**Resultado esperado:** `200 — Lista com todos os medicamentos disponíveis`
