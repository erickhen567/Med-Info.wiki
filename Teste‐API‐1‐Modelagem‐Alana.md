# Modelagem — Teste de API 1

## Endpoint
`POST /auth/login`

## Técnica Utilizada
Particionamento de Equivalência

## Descrição
Testa o endpoint de autenticação do administrador do sistema Med Info.
O endpoint recebe email e senha e retorna um token JWT em caso de sucesso.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Credenciais válidas | Email e senha corretos do administrador | Login realizado com sucesso (200) |
| P2 | Email com formato inválido | Email sem o símbolo `@` | Email inválido (400) |
| P3 | Senha incorreta | Email correto, mas senha errada | Credenciais inválidas (401) |
| P4 | Campos ausentes | Requisição sem o campo senha | Campos obrigatórios (400) |
| P5 | Email não cadastrado | Email com formato válido, mas inexistente no sistema | Credenciais inválidas (401) |

---

## Casos de Teste

### CT01 — Partição P1: Credenciais válidas
```json
{
  "email": "admin@medinfo.com",
  "senha": "Admin@123"
}
```
**Resultado esperado:** `200 — Login realizado com sucesso`

---

### CT02 — Partição P2: Email com formato inválido
```json
{
  "email": "adminmedinfo.com",
  "senha": "Admin@123"
}
```
**Resultado esperado:** `400 — Email inválido`

---

### CT03 — Partição P3: Senha incorreta
```json
{
  "email": "admin@medinfo.com",
  "senha": "SenhaErrada999"
}
```
**Resultado esperado:** `401 — Credenciais inválidas`

---

### CT04 — Partição P4: Campo senha ausente
```json
{
  "email": "admin@medinfo.com"
}
```
**Resultado esperado:** `400 — Campos obrigatórios ausentes`

---

### CT05 — Partição P5: Email inexistente no sistema
```json
{
  "email": "usuario@medinfo.com",
  "senha": "Admin@123"
}
```
**Resultado esperado:** `401 — Credenciais inválidas`
