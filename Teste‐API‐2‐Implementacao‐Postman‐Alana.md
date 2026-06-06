# Implementação no Postman — CT02 Busca Inválida

```
GET http://localhost:3000/api/medicamentos?nome=MedicamentoInexistente
```

## Configuração padrão da requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação

Não aplicável — endpoint público.

---

## Caso de Teste 02 — Busca com entrada sem correspondência

### Query Params

| Key | Value |
|-----|-------|
| nome | MedicamentoInexistente |

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});

pm.test("Lista de resultados deve estar vazia", function () {
  var json = pm.response.json();
  pm.expect(json.dados.length).to.eql(0);
});

pm.test("Sistema deve informar ausência de resultados", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Nenhum medicamento encontrado");
});
```
