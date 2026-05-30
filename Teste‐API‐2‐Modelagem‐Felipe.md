# Modelagem — Teste de API 2

## Endpoint
`GET /medicamentos/:id`

## Técnica Utilizada
Particionamento de Equivalência + Análise de Valor Limite

## Descrição
Testa o endpoint de busca de detalhes completos de um medicamento específico por ID no sistema Med Info.
Referências: **RF3**, **HU3**, **HU4**, **HU5**, **HU6**.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | ID válido existente | ID de um medicamento cadastrado no sistema | 200 — Dados completos do medicamento |
| P2 | ID inexistente | ID que não corresponde a nenhum medicamento | 404 — Não encontrado |
| P3 | ID inválido (texto) | ID não numérico na URL | 404 — Não encontrado |

## Análise de Valor Limite

| Índice | Caso | Descrição | Resultado Esperado |
|--------|------|-----------|-------------------|
| VL1 | ID mínimo (1) | Primeiro medicamento cadastrado | 200 — Dados do medicamento |
| VL2 | ID muito alto (99999) | ID muito acima do último cadastrado | 404 — Não encontrado |

---

## Casos de Teste

### CT01 — Partição P1: ID válido existente
```
GET /medicamentos/1
```
**Resultado esperado:** `200 — Dados completos do Paracetamol 500mg`

---

### CT02 — Partição P1: Outro ID válido existente
```
GET /medicamentos/3
```
**Resultado esperado:** `200 — Dados completos da Amoxicilina 500mg`

---

### CT03 — Partição P2: ID inexistente
```
GET /medicamentos/99999
```
**Resultado esperado:** `404 — Medicamento não encontrado`

---

### CT04 — Partição P3: ID inválido (texto)
```
GET /medicamentos/abc
```
**Resultado esperado:** `404 — Medicamento não encontrado`

---

### CT05 — Valor Limite VL1: ID mínimo
```
GET /medicamentos/1
```
**Resultado esperado:** `200 — Dados do primeiro medicamento cadastrado`
