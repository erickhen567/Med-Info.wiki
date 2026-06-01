# Modelagem — Teste de API 2

## Endpoint
`DELETE /medicamentos/:id`

## Técnica Utilizada
Particionamento de Equivalência + Análise de Valor Limite

## Descrição
Testa o endpoint de exclusão de medicamentos no sistema Med Info.
O endpoint é restrito a administradores autenticados e verifica se o medicamento existe antes de excluir.
Referências: **RF7**, **HU9**, **RN9**.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | ID válido com token | ID existente e token admin válido | 200 — Removido com sucesso |
| P2 | Sem token de autenticação | Requisição sem o cabeçalho Authorization | 401 — Token não fornecido |
| P3 | ID inexistente | ID que não corresponde a nenhum medicamento | 404 — Não encontrado |
| P4 | Token inválido | Token JWT incorreto ou expirado | 401 — Token inválido |

## Análise de Valor Limite

| Índice | Caso | Descrição | Resultado Esperado |
|--------|------|-----------|-------------------|
| VL1 | ID válido mínimo | Menor ID existente no sistema | 200 — Removido com sucesso |
| VL2 | ID zero | Valor abaixo do mínimo válido | 404 — Não encontrado |

---

## Casos de Teste

### CT01 — Partição P1: ID válido com token
```
DELETE /medicamentos/4
```
**Header:** `Authorization: Bearer {token}`
**Resultado esperado:** `200 — Medicamento removido com sucesso`

---

### CT02 — Partição P2: Sem token de autenticação
```
DELETE /medicamentos/3
```
**Header:** (sem Authorization)
**Resultado esperado:** `401 — Token não fornecido`

---

### CT03 — Partição P3: ID inexistente
```
DELETE /medicamentos/99999
```
**Header:** `Authorization: Bearer {token}`
**Resultado esperado:** `404 — Medicamento não encontrado`

---

### CT04 — Partição P4: Token inválido
```
DELETE /medicamentos/2
```
**Header:** `Authorization: Bearer tokeninvalido123`
**Resultado esperado:** `401 — Token inválido`

---

### CT05 — Valor Limite VL2: ID zero
```
DELETE /medicamentos/0
```
**Header:** `Authorization: Bearer {token}`
**Resultado esperado:** `404 — Medicamento não encontrado`
