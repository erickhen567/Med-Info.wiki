# Modelagem — Teste de API 1

## Endpoint
`GET /medicamentos?substancia={valor}`

## Técnica Utilizada
Particionamento de Equivalência

## Descrição
Testa o endpoint de busca de medicamentos por substância ativa no sistema Med Info.
O endpoint retorna uma lista de medicamentos disponíveis na rede pública que contenham a substância informada.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Substância completa existente | Nome exato da substância de um medicamento cadastrado | 200 — Lista com resultados |
| P2 | Substância parcial existente | Parte do nome da substância de um medicamento cadastrado | 200 — Lista com resultados |
| P3 | Substância inexistente | Substância que não corresponde a nenhum medicamento | 404 — Nenhum resultado |
| P4 | Substância com múltiplos resultados | Substância presente em mais de um medicamento | 200 — Lista com múltiplos resultados |

---

## Casos de Teste

### CT01 — Partição P1: Substância completa existente
```
GET /medicamentos?substancia=Dipirona Monoidratada
```
**Resultado esperado:** `200 — Lista com ao menos 1 medicamento contendo a substância "Dipirona Monoidratada"`

---

### CT02 — Partição P2: Substância parcial existente
```
GET /medicamentos?substancia=Amox
```
**Resultado esperado:** `200 — Lista com medicamentos cuja substância contenha "Amox"`

---

### CT03 — Partição P3: Substância inexistente
```
GET /medicamentos?substancia=SubstanciaInexistente99
```
**Resultado esperado:** `404 — Nenhum medicamento encontrado`

---

### CT04 — Partição P4: Substância com múltiplos resultados
```
GET /medicamentos?substancia=a
```
**Resultado esperado:** `200 — Lista com múltiplos medicamentos`

---

### CT05 — Busca sem parâmetro de substância
```
GET /medicamentos
```
**Resultado esperado:** `200 — Lista com todos os medicamentos disponíveis`
