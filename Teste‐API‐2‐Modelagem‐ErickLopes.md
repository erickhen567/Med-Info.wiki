# Modelagem — Teste de API 2

## Endpoint
`POST /auth/login`

## Técnica Utilizada
Análise de Valor Limite

## Descrição
Testa o endpoint de autenticação do administrador com foco nos limites dos campos de entrada,
especialmente no tamanho e formato da senha e do email.
Referências: **RF5**, **HU11**, **RN12**.

> **Diferencial desta modelagem:** enquanto outros testes do mesmo endpoint usam Particionamento de Equivalência
> para testar partições válidas e inválidas, esta modelagem aplica Análise de Valor Limite para
> identificar comportamentos nos extremos dos campos de entrada.

---

## Análise de Valor Limite — Campo Senha

| Índice | Caso | Valor | Resultado Esperado |
|--------|------|-------|-------------------|
| VL1 | Senha vazia (0 chars) | `""` | 400 — Campos obrigatórios |
| VL2 | Senha com 1 caractere | `"A"` | 401 — Credenciais inválidas |
| VL3 | Senha correta exata | `"Admin@123"` | 200 — Login realizado com sucesso |
| VL4 | Senha com espaços | `"Admin @123"` | 401 — Credenciais inválidas |
| VL5 | Email inexistente com formato válido | `"naoexiste@medinfo.com"` | 401 — Credenciais inválidas |

---

## Casos de Teste

### CT01 — Senha vazia
```json
{
  "email": "admin@medinfo.com",
  "senha": ""
}
```
**Resultado esperado:** `400 — Campos obrigatórios`

---

### CT02 — Senha com 1 caractere
```json
{
  "email": "admin@medinfo.com",
  "senha": "A"
}
```
**Resultado esperado:** `401 — Credenciais inválidas`

---

### CT03 — Credenciais corretas
```json
{
  "email": "admin@medinfo.com",
  "senha": "Admin@123"
}
```
**Resultado esperado:** `200 — Login realizado com sucesso`

---

### CT04 — Senha com espaço
```json
{
  "email": "admin@medinfo.com",
  "senha": "Admin @123"
}
```
**Resultado esperado:** `401 — Credenciais inválidas`

---

### CT05 — Email inexistente com formato válido
```json
{
  "email": "naoexiste@medinfo.com",
  "senha": "Admin@123"
}
```
**Resultado esperado:** `401 — Credenciais inválidas`
