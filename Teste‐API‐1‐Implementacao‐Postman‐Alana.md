# Implementação no Postman — CT01 Busca por Nome Válido

```
GET http://localhost:3000/api/medicamentos?nome=Paracetamol
```

## Configuração padrão da requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação

Não aplicável — endpoint público.

---

## Caso de Teste 01 — Busca com nome válido

### Query Params

| Key | Value |
|-----|-------|
| nome | Paracetamol |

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
