# Modelagem — Teste de API 1

## Endpoint
`GET /medicamentos`

## Técnica Utilizada
Particionamento de Equivalência + Análise de Valor Limite

## Descrição
Testa o endpoint de listagem geral de medicamentos disponíveis na rede pública do Brasil.
Quando nenhum parâmetro é informado, retorna todos os medicamentos cadastrados.
Referências: **RF1**, **RF2**, **RF10**, **HU1**, **RN3**.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Listagem sem filtros | Requisição sem parâmetros | 200 — Todos os medicamentos |
| P2 | Filtro por nome válido | Parâmetro nome com valor existente | 200 — Medicamentos filtrados |
| P3 | Filtro por categoria válida | Parâmetro categoria com valor existente | 200 — Medicamentos filtrados |
| P4 | Filtro com valor inexistente | Parâmetro com valor não cadastrado | 404 — Nenhum resultado |

## Análise de Valor Limite

| Índice | Caso | Descrição | Resultado Esperado |
|--------|------|-----------|-------------------|
| VL1 | Parâmetro vazio | Valor do filtro em branco | 200 — Todos os medicamentos |
| VL2 | Parâmetro com 1 caractere | Valor mínimo de busca | 200 ou 404 conforme resultado |

---

## Casos de Teste

### CT01 — Partição P1: Listagem sem filtros
```
GET /medicamentos
```
**Resultado esperado:** `200 — Lista com todos os medicamentos disponíveis na rede pública`

---

### CT02 — Partição P2: Filtro por nome válido
```
GET /medicamentos?nome=Losartana
```
**Resultado esperado:** `200 — Lista com medicamentos cujo nome contenha "Losartana"`

---

### CT03 — Partição P3: Filtro por categoria válida
```
GET /medicamentos?categoria=Hipoglicemiante
```
**Resultado esperado:** `200 — Lista com medicamentos da categoria Hipoglicemiante`

---

### CT04 — Partição P4: Filtro com valor inexistente
```
GET /medicamentos?nome=MedicamentoXYZ999
```
**Resultado esperado:** `404 — Nenhum medicamento encontrado`

---

### CT05 — Valor Limite VL2: Parâmetro com 1 caractere
```
GET /medicamentos?nome=L
```
**Resultado esperado:** `200 — Lista com medicamentos cujo nome contenha "L"`
