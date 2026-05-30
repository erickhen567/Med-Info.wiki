# Modelagem — Teste de API 1

## Endpoint
`POST /medicamentos`

## Técnica Utilizada
Particionamento de Equivalência

## Descrição
Testa o endpoint de cadastro de novos medicamentos no sistema Med Info.
O endpoint é restrito a administradores autenticados e valida os campos obrigatórios antes de salvar.
Referências: **RF4**, **HU7**, **RN5**, **RN9**, **RN10**.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Dados válidos com token | Todos os campos obrigatórios preenchidos corretamente com token admin | 201 — Cadastrado com sucesso |
| P2 | Sem token de autenticação | Requisição sem o cabeçalho Authorization | 401 — Token não fornecido |
| P3 | Campos obrigatórios ausentes | Requisição sem um ou mais campos obrigatórios | 400 — Campos obrigatórios ausentes |
| P4 | Data em formato inválido | Campo dataCriacao fora do padrão DD/MM/AAAA | 400 — Data inválida |
| P5 | Medicamento duplicado | Nome e data de criação já existentes no sistema | 409 — Medicamento duplicado |

---

## Casos de Teste

### CT01 — Partição P1: Dados válidos com token
```json
{
  "nome": "Ibuprofeno 400mg",
  "substancias": ["Ibuprofeno"],
  "dataCriacao": "10/05/1969",
  "descricao": "Anti-inflamatório não esteroidal utilizado para dor e inflamação.",
  "problemasTratados": ["Inflamação", "Dor", "Febre"],
  "informacoesRotulo": "Tomar com alimentos. Não exceder 3 comprimidos ao dia.",
  "tipoMedicamento": "genérico",
  "categoriaTerapeutica": "Anti-inflamatório"
}
```
**Header:** `Authorization: Bearer {token}`
**Resultado esperado:** `201 — Medicamento cadastrado com sucesso`

---

### CT02 — Partição P2: Sem token de autenticação
```json
{
  "nome": "Ibuprofeno 400mg",
  "substancias": ["Ibuprofeno"],
  "dataCriacao": "10/05/1969",
  "descricao": "Anti-inflamatório...",
  "problemasTratados": ["Inflamação"],
  "informacoesRotulo": "Tomar com alimentos."
}
```
**Header:** (sem Authorization)
**Resultado esperado:** `401 — Token não fornecido`

---

### CT03 — Partição P3: Campos obrigatórios ausentes
```json
{
  "nome": "Ibuprofeno 400mg"
}
```
**Header:** `Authorization: Bearer {token}`
**Resultado esperado:** `400 — Campos obrigatórios ausentes`

---

### CT04 — Partição P4: Data em formato inválido
```json
{
  "nome": "Ibuprofeno 400mg",
  "substancias": ["Ibuprofeno"],
  "dataCriacao": "1969-05-10",
  "descricao": "Anti-inflamatório...",
  "problemasTratados": ["Inflamação"],
  "informacoesRotulo": "Tomar com alimentos."
}
```
**Header:** `Authorization: Bearer {token}`
**Resultado esperado:** `400 — Data de criação deve estar no formato DD/MM/AAAA`

---

### CT05 — Partição P5: Medicamento duplicado
```json
{
  "nome": "Paracetamol 500mg",
  "substancias": ["Paracetamol"],
  "dataCriacao": "01/01/1956",
  "descricao": "Analgésico...",
  "problemasTratados": ["Febre"],
  "informacoesRotulo": "1 comprimido a cada 6h."
}
```
**Header:** `Authorization: Bearer {token}`
**Resultado esperado:** `409 — Já existe um medicamento com este nome e data de criação`
