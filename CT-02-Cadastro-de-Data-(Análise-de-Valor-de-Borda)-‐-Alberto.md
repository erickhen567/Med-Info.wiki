# Implementação no Postman — Teste de API 1

## Endpoint
`PUT http://localhost:3000/medicamentos/:id`

## Configuração da Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {token obtido no POST /auth/login} |

> ⚠️ Para obter o token, execute primeiro `POST /auth/login` com `admin@medinfo.com` / `Admin@123` e copie o valor de `dados.token`.

---

## Caso de Teste 01 — Atualização com dados válidos

### URL
```
PUT http://localhost:3000/medicamentos/1
```

### Body (Request)
```json
{
  "descricao": "Analgésico e antipirético atualizado para uso na rede pública."
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});
pm.test("Status deve ser sucesso", function () {
  var json = pm.response.json();
  pm.expect(json.status).to.eql("sucesso");
});
pm.test("Mensagem deve ser Medicamento atualizado com sucesso", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Medicamento atualizado com sucesso");
});
```

---

## Caso de Teste 02 — Sem token de autenticação

### URL
```
PUT http://localhost:3000/medicamentos/1
```

### Body (Request)
```json
{
  "descricao": "Nova descrição"
}
```
> ⚠️ Remover o cabeçalho Authorization antes de enviar.

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 401", function () {
  pm.response.to.have.status(401);
});
pm.test("Código do erro deve ser TOKEN_AUSENTE", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("TOKEN_AUSENTE");
});
```

---

## Caso de Teste 03 — ID inexistente

### URL
```
PUT http://localhost:3000/medicamentos/99999
```

### Body (Request)
```json
{
  "descricao": "Nova descrição"
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 404", function () {
  pm.response.to.have.status(404);
});
pm.test("Código do erro deve ser NAO_ENCONTRADO", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("NAO_ENCONTRADO");
});
```

---

## Caso de Teste 04 — Data em formato inválido

### URL
```
PUT http://localhost:3000/medicamentos/1
```

### Body (Request)
```json
{
  "dataCriacao": "1956-01-01"
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 400", function () {
  pm.response.to.have.status(400);
});
pm.test("Código do erro deve ser DATA_INVALIDA", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("DATA_INVALIDA");
});
```

---

## Caso de Teste 05 — Token inválido

### URL
```
PUT http://localhost:3000/medicamentos/1
```

### Header
`Authorization: Bearer tokeninvalido123`

### Body (Request)
```json
{
  "descricao": "Nova descrição"
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 401", function () {
  pm.response.to.have.status(401);
});
pm.test("Código do erro deve ser TOKEN_INVALIDO", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("TOKEN_INVALIDO");
});
```

---

## Como executar no Postman

1. Execute `POST /auth/login` e copie o token
2. Crie uma nova requisição `PUT http://localhost:3000/medicamentos/{id}`
3. No cabeçalho `Authorization`, cole `Bearer {token}`
4. Execute cada caso de teste alterando a URL e o body conforme descrito
