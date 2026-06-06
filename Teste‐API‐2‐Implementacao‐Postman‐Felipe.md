# Implementação no Postman — CT-01 Pesquisa por Nome

## Configuração padrão

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação

Não aplicável — endpoint público.

---

## CT-01A — Nome válido (Paracetamol)

```
GET http://localhost:3000/api/medicamentos?nome=Paracetamol
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});

pm.test("Deve retornar ao menos um resultado", function () {
  var json = pm.response.json();
  pm.expect(json.dados.length).to.be.above(0);
});

pm.test("Resultado deve conter Paracetamol", function () {
  var json = pm.response.json();
  pm.expect(json.dados[0].nome).to.include("Paracetamol");
});
```

---

## CT-01B — Nome inválido (RemedioInexistente123)

```
GET http://localhost:3000/api/medicamentos?nome=RemedioInexistente123
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});

pm.test("Lista deve estar vazia", function () {
  var json = pm.response.json();
  pm.expect(json.dados.length).to.eql(0);
});

pm.test("Sistema deve informar ausência de resultados", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Nenhum medicamento encontrado");
});
```
