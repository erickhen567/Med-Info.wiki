# Implementação no Postman — CT01 Cadastro de Medicamento

```
POST http://localhost:3000/medicamentos
```

## Configuração padrão da requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 — Cadastro com dados válidos

### Body (Request)

```json
{
  "nome": "Dipirona",
  "quantidade": 100
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 201", function () {
  pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});
```
