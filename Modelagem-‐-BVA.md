# Modelagem BVA — Teste de Caixa Preta

## Projeto
Med Info — Sistema de Consulta de Medicamentos da Rede Pública

## Técnica
**BVA (Boundary Value Analysis) — Análise de Valor Limite aplicada ao Teste de Caixa Preta**

## Descrição
O Teste de Caixa Preta analisa o sistema **sem conhecimento do código interno**,
focando apenas nas entradas e saídas esperadas.
A Análise de Valor Limite (BVA) concentra os testes nos **valores extremos** das partições de entrada,
pois erros tendem a se concentrar nas fronteiras.

```
Valor mínimo - 1  |  Valor mínimo  |  Valor médio  |  Valor máximo  |  Valor máximo + 1
      ❌          |       ✅        |      ✅        |       ✅       |        ❌
```

---

## Endpoint Escolhido
`POST /auth/login` — Autenticação do administrador

---

## Identificação dos Limites

### Campo: `email`

| Limite | Valor | Tipo |
|--------|-------|------|
| Abaixo do mínimo | `""` (vazio) | Inválido |
| Mínimo válido | `"a@b.co"` (7 chars com @) | Válido |
| Valor típico | `"admin@medinfo.com"` | Válido |
| Sem símbolo @ | `"adminmedinfo.com"` | Inválido |
| Email não cadastrado | `"naoexiste@medinfo.com"` | Inválido |

### Campo: `senha`

| Limite | Valor | Tipo |
|--------|-------|------|
| Abaixo do mínimo | `""` (vazia) | Inválido |
| Mínimo (1 char) | `"A"` | Inválido (credencial errada) |
| Valor correto exato | `"Admin@123"` | Válido |
| Com espaço | `"Admin @123"` | Inválido |
| Muito longa (50 chars) | `"Admin@123Admin@123Admin@123Admin@123Admin@123Adm@1"` | Inválido |

---

## Tabela de Casos de Teste BVA

| CT | Campo Testado | Valor no Limite | Resultado Esperado | Tipo de Limite |
|----|--------------|-----------------|-------------------|----------------|
| CT01 | senha | `""` (vazia) | 400 — Campos obrigatórios | Abaixo do mínimo |
| CT02 | senha | `"A"` (1 char) | 401 — Credenciais inválidas | Mínimo |
| CT03 | senha | `"Admin@123"` (correta) | 200 — Login realizado com sucesso | Valor válido |
| CT04 | senha | `"Admin @123"` (com espaço) | 401 — Credenciais inválidas | Fronteira inválida |
| CT05 | email | `""` (vazio) | 400 — Campos obrigatórios | Abaixo do mínimo |
| CT06 | email | `"adminmedinfo.com"` (sem @) | 400 — Email inválido | Fronteira inválida |
| CT07 | email | `"admin@medinfo.com"` (correto) | 200 — Login realizado com sucesso | Valor válido |
| CT08 | email | `"naoexiste@medinfo.com"` | 401 — Credenciais inválidas | Fora do domínio |

---

## Casos de Teste Detalhados

### CT01 — Senha vazia (abaixo do mínimo)
```json
{
  "email": "admin@medinfo.com",
  "senha": ""
}
```
**Resultado esperado:** `400 — Campos obrigatórios`
**Fronteira:** Valor abaixo do limite mínimo aceitável

---

### CT02 — Senha com 1 caractere (valor mínimo)
```json
{
  "email": "admin@medinfo.com",
  "senha": "A"
}
```
**Resultado esperado:** `401 — Credenciais inválidas`
**Fronteira:** Valor no limite mínimo — formato válido, mas credencial incorreta

---

### CT03 — Credenciais corretas (valor válido)
```json
{
  "email": "admin@medinfo.com",
  "senha": "Admin@123"
}
```
**Resultado esperado:** `200 — Login realizado com sucesso`
**Fronteira:** Valor dentro da partição válida

---

### CT04 — Senha com espaço (fronteira inválida)
```json
{
  "email": "admin@medinfo.com",
  "senha": "Admin @123"
}
```
**Resultado esperado:** `401 — Credenciais inválidas`
**Fronteira:** Valor na fronteira — caractere especial que não deveria ser aceito

---

### CT05 — Email vazio (abaixo do mínimo)
```json
{
  "email": "",
  "senha": "Admin@123"
}
```
**Resultado esperado:** `400 — Campos obrigatórios`
**Fronteira:** Valor abaixo do limite mínimo aceitável

---

### CT06 — Email sem @ (fronteira inválida)
```json
{
  "email": "adminmedinfo.com",
  "senha": "Admin@123"
}
```
**Resultado esperado:** `400 — Email inválido`
**Fronteira:** Formato no limite — ausência do caractere obrigatório @

---

### CT07 — Email correto (valor válido)
```json
{
  "email": "admin@medinfo.com",
  "senha": "Admin@123"
}
```
**Resultado esperado:** `200 — Login realizado com sucesso`
**Fronteira:** Valor dentro da partição válida

---

### CT08 — Email inexistente (fora do domínio)
```json
{
  "email": "naoexiste@medinfo.com",
  "senha": "Admin@123"
}
```
**Resultado esperado:** `401 — Credenciais inválidas`
**Fronteira:** Valor com formato válido mas fora do domínio cadastrado

---

## Implementação no Postman (Windows)

### Configuração
```
URL: http://localhost:3000/auth/login
Método: POST
Header: Content-Type: application/json
```

### Execução no Windows
```
1. Abrir Postman
2. Importar a collection do projeto
3. Executar cada CT na ordem da tabela
4. Verificar status code e body de resposta
```

---

## Resumo dos Resultados

| Total de testes | Válidos (200) | Inválidos esperados (400/401) |
|----------------|---------------|-------------------------------|
| 8 | 2 | 6 |

## Conclusão
A Análise de Valor Limite aplicada ao endpoint `POST /auth/login` identificou 8 casos de teste
concentrados nas fronteiras dos campos `email` e `senha`, garantindo cobertura dos pontos
mais propensos a erros sem necessidade de testar todos os valores possíveis.
