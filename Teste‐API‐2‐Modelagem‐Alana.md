# Modelagem — Teste de API 2

## Endpoint
`GET /medicamentos?nome={valor}`

## Técnica Utilizada
Particionamento de Equivalência + Análise de Valor Limite

## Descrição
Testa o endpoint de busca de medicamentos por nome no sistema Med Info.
O endpoint retorna uma lista de medicamentos disponíveis na rede pública que correspondam ao nome informado.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Nome completo existente | Nome exato de um medicamento cadastrado | 200 — Lista com resultados |
| P2 | Nome parcial existente | Parte do nome de um medicamento cadastrado | 200 — Lista com resultados |
| P3 | Nome inexistente | Nome que não corresponde a nenhum medicamento | 404 — Nenhum resultado |
| P4 | Busca por substância | Substância ativa de um medicamento cadastrado | 200 — Lista com resultados |

## Análise de Valor Limite

| Índice | Caso | Descrição | Resultado Esperado |
|--------|------|-----------|-------------------|
| VL1 | Busca com 1 caractere | Valor mínimo de entrada | 200 ou 404 conforme resultado |
| VL2 | Busca vazia (sem parâmetro) | Sem filtro — retorna todos | 200 — Todos os medicamentos |

---

## Casos de Teste

### CT01 — Partição P1: Nome completo existente
```
GET /medicamentos?nome=Paracetamol 500mg
```
**Resultado esperado:** `200 — Lista com ao menos 1 medicamento cujo nome contenha "Paracetamol 500mg"`

---

### CT02 — Partição P2: Nome parcial existente
```
GET /medicamentos?nome=dipiro
```
**Resultado esperado:** `200 — Lista com medicamentos cujo nome contenha "dipiro"`

---

### CT03 — Partição P3: Nome inexistente
```
GET /medicamentos?nome=xyzMedicamentoInexistente
```
**Resultado esperado:** `404 — Nenhum medicamento encontrado`

---

### CT04 — Partição P4: Busca por substância
```
GET /medicamentos?substancia=Dipirona Monoidratada
```
**Resultado esperado:** `200 — Lista com medicamentos que contêm a substância informada`

---

### CT05 — Valor Limite VL2: Busca sem parâmetro
```
GET /medicamentos
```
**Resultado esperado:** `200 — Lista com todos os medicamentos disponíveis`
