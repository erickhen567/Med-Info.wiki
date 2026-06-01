# Implementação no Postman — Teste de API 1

## Endpoint
`GET http://localhost:3000/medicamentos`

## Configuração da Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação
Não aplicável (endpoint público).

---

## Caso de Teste 01 — Listagem sem filtros

### URL
```
GET http://localhost:3000/medicamentos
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
pm.test("Deve retornar múltiplos medicamentos", function () {
  var json = pm.response.json();
  pm.expect(json.total).to.be.greaterThan(1);
  pm.expect(json.dados).to.be.an("array");
});
pm.test("Todos os medicamentos devem estar disponíveis na rede pública", function () {
  var json = pm.response.json();
  json.dados.forEach(function(m) {
    pm.expect(m.disponivelRedePublica).to.be.true;
  });
});
```

---

## Caso de Teste 02 — Filtro por nome válido

### URL
```
GET http://localhost:3000/medicamentos?nome=Losartana
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});
pm.test("Resultado deve conter Losartana no nome", function () {
  var json = pm.response.json();
  var nomes = json.dados.map(m => m.nome.toLowerCase());
  pm.expect(nomes.some(n => n.includes("losartana"))).to.be.true;
});
```

---

## Caso de Teste 03 — Filtro por categoria válida

### URL
```
GET http://localhost:3000/medicamentos?categoria=Hipoglicemiante
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});
pm.test("Resultados devem ser da categoria Hipoglicemiante", function () {
  var json = pm.response.json();
  json.dados.forEach(function(m) {
    pm.expect(m.categoriaTerapeutica.toLowerCase()).to.include("hipoglicemiante");
  });
});
```

---

## Caso de Teste 04 — Filtro com valor inexistente

### URL
```
GET http://localhost:3000/medicamentos?nome=MedicamentoXYZ999
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 404", function () {
  pm.response.to.have.status(404);
});
pm.test("Código do erro deve ser NENHUM_RESULTADO", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("NENHUM_RESULTADO");
});
```

---

## Caso de Teste 05 — Parâmetro com 1 caractere

### URL
```
GET http://localhost:3000/medicamentos?nome=L
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});
pm.test("Deve retornar ao menos 1 resultado", function () {
  var json = pm.response.json();
  pm.expect(json.total).to.be.greaterThan(0);
});
```

---

## Como executar no Postman

1. Abra o Postman
2. Crie uma nova requisição do tipo **GET**
3. Certifique-se de que a API está rodando em `http://localhost:3000`
4. Execute cada caso de teste alterando a URL conforme descrito
