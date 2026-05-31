# Implementação no Postman — Teste de API 1

## Endpoint
`GET http://localhost:3000/medicamentos?substancia={valor}`

## Configuração da Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação
Não aplicável (endpoint público).

---

## Caso de Teste 01 — Substância completa existente

### URL
```
GET http://localhost:3000/medicamentos?substancia=Dipirona Monoidratada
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
pm.test("Deve retornar ao menos 1 medicamento", function () {
  var json = pm.response.json();
  pm.expect(json.total).to.be.greaterThan(0);
});
pm.test("Resultado deve conter a substância informada", function () {
  var json = pm.response.json();
  var temSubstancia = json.dados.some(m =>
    m.substancias.some(s => s.toLowerCase().includes("dipirona"))
  );
  pm.expect(temSubstancia).to.be.true;
});
```

---

## Caso de Teste 02 — Substância parcial existente

### URL
```
GET http://localhost:3000/medicamentos?substancia=Amox
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});
pm.test("Deve encontrar medicamentos com substância parcial", function () {
  var json = pm.response.json();
  pm.expect(json.total).to.be.greaterThan(0);
});
```

---

## Caso de Teste 03 — Substância inexistente

### URL
```
GET http://localhost:3000/medicamentos?substancia=SubstanciaInexistente99
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 404", function () {
  pm.response.to.have.status(404);
});
pm.test("Status deve ser erro", function () {
  var json = pm.response.json();
  pm.expect(json.status).to.eql("erro");
});
pm.test("Código do erro deve ser NENHUM_RESULTADO", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("NENHUM_RESULTADO");
});
```

---

## Caso de Teste 04 — Substância com múltiplos resultados

### URL
```
GET http://localhost:3000/medicamentos?substancia=a
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});
pm.test("Deve retornar múltiplos medicamentos", function () {
  var json = pm.response.json();
  pm.expect(json.total).to.be.greaterThan(1);
});
```

---

## Caso de Teste 05 — Busca sem parâmetro

### URL
```
GET http://localhost:3000/medicamentos
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});
pm.test("Deve retornar todos os medicamentos", function () {
  var json = pm.response.json();
  pm.expect(json.total).to.be.greaterThan(0);
});
```

---

## Como executar no Postman

1. Abra o Postman
2. Crie uma nova requisição do tipo **GET**
3. Certifique-se de que a API está rodando em `http://localhost:3000`
4. Execute cada caso de teste individualmente alterando o parâmetro `substancia` na URL
