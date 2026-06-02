# Modelagem — Teste de API 1

## Endpoint
`PUT /medicamentos/:id`

## Técnica Utilizada
Particionamento de Equivalência

## Descrição
Testa o endpoint de edição de medicamentos existentes no sistema Med Info.
O endpoint é restrito a administradores autenticados e valida os dados antes de atualizar.
Referências: **RF6**, **HU8**, **RN9**, **RN11**.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Dados válidos com token | Atualização de campo com token admin e ID existente | 200 — Atualizado com sucesso |
| P2 | Sem token de autenticação | Requisição sem o cabeçalho Authorization | 401 — Token não fornecido |
| P3 | ID inexistente | ID que não corresponde a nenhum medicamento | 404 — Não encontrado |
| P4 | Data em formato inválido | Campo dataCriacao fora do padrão DD/MM/AAAA | 400 — Data inválida |
| P5 | Token inválido | Token JWT expirado ou incorreto | 401 — Token inválido |

---

## Casos de Teste

### CT01 — Partição P1: Atualização com dados válidos
```
PUT /medicamentos/1
```
```json
{
  "descricao": "Analgésico e antipirético atualizado para uso na rede pública."
}
```
**Header:** `Authorization: Bearer {token}`
**Resultado esperado:** `200 — Medicamento atualizado com sucesso`

---

### CT02 — Partição P2: Sem token de autenticação
```
PUT /medicamentos/1
```
```json
{
  "descricao": "Nova descrição"
}
```
**Header:** (sem Authorization)
**Resultado esperado:** `401 — Token não fornecido`

---

### CT03 — Partição P3: ID inexistente
```
PUT /medicamentos/99999
```
```json
{
  "descricao": "Nova descrição"
}
```
**Header:** `Authorization: Bearer {token}`
**Resultado esperado:** `404 — Medicamento não encontrado`

---

### CT04 — Partição P4: Data em formato inválido
```
PUT /medicamentos/1
```
```json
{
  "dataCriacao": "1956-01-01"
}
```
**Header:** `Authorization: Bearer {token}`
**Resultado esperado:** `400 — Data de criação deve estar no formato DD/MM/AAAA`

---

### CT05 — Partição P5: Token inválido
```
PUT /medicamentos/1
```
```json
{
  "descricao": "Nova descrição"
}
```
**Header:** `Authorization: Bearer tokeninvalido123`
**Resultado esperado:** `401 — Token inválido`
