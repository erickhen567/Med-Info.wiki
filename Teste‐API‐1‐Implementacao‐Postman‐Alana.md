# Implementação no Postman — Teste de API 1

## Endpoint
`POST http://localhost:3000/auth/login`

## Configuração da Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação
Não aplicável (este é o endpoint de geração do token).

---

## Caso de Teste 01 — Credenciais válidas

### Body (Request)
```json
{
  "email": "admin@medinfo.com",
  "senha": "Admin@123"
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
pm.test("Deve retornar token JWT", function () {
  var json = pm.response.json();
  pm.expect(json.dados.token).to.be.a("string");
  pm.expect(json.dados.token.length).to.be.greaterThan(10);
});
pm.test("Mensagem deve ser Login realizado com sucesso", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});
```

---

## Caso de Teste 02 — Email com formato inválido

### Body (Request)
```json
{
  "email": "adminmedinfo.com",
  "senha": "Admin@123"
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 400", function () {
  pm.response.to.have.status(400);
});
pm.test("Mensagem deve ser Email inválido", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Email inválido");
});
pm.test("Código do erro deve ser EMAIL_INVALIDO", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("EMAIL_INVALIDO");
});
```

---

## Caso de Teste 03 — Senha incorreta

### Body (Request)
```json
{
  "email": "admin@medinfo.com",
  "senha": "SenhaErrada999"
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 401", function () {
  pm.response.to.have.status(401);
});
pm.test("Mensagem deve ser Credenciais inválidas", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
pm.test("Código do erro deve ser CREDENCIAIS_INVALIDAS", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("CREDENCIAIS_INVALIDAS");
});
```

---

## Caso de Teste 04 — Campo senha ausente

### Body (Request)
```json
{
  "email": "admin@medinfo.com"
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 400", function () {
  pm.response.to.have.status(400);
});
pm.test("Código do erro deve ser CAMPOS_OBRIGATORIOS", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("CAMPOS_OBRIGATORIOS");
});
```

---

## Caso de Teste 05 — Email inexistente no sistema

### Body (Request)
```json
{
  "email": "usuario@medinfo.com",
  "senha": "Admin@123"
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 401", function () {
  pm.response.to.have.status(401);
});
pm.test("Mensagem deve ser Credenciais inválidas", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
```

---

## Como executar no Postman

1. Abra o Postman
2. Clique em **Import** e selecione o arquivo `med-info-collection.json` do repositório
3. Certifique-se de que a API está rodando em `http://localhost:3000`
4. Selecione a pasta **Teste 1 - POST /auth/login**
5. Execute cada caso de teste individualmente ou clique em **Run** para executar todos
