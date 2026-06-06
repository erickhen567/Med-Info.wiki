# Implementação no Postman — CT-04 Limite Máximo de Caracteres

## Configuração padrão

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {{token}} |

### Pré-requisito

Execute `POST /api/auth/login` para obter o token antes de executar os testes.

---

## CT-04A — Nome com 255 caracteres (limite válido)

```
POST http://localhost:3000/api/medicamentos
```

### Body (Request)

```json
{
  "nome": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
  "substancias": ["Substância Teste"],
  "dataFabricacao": "01/06/2025",
  "descricao": "Medicamento para teste de limite de caracteres."
}
```

> O valor acima contém exatamente 255 caracteres "A".

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 201", function () {
  pm.response.to.have.status(201);
});
pm.test("Nome de 255 chars aceito com sucesso", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});
```

---

## CT-04B — Nome com 256 caracteres (fora do limite)

### Body (Request)

```json
{
  "nome": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
  "substancias": ["Substância Teste"],
  "dataFabricacao": "01/06/2025",
  "descricao": "Medicamento para teste de limite de caracteres."
}
```

> O valor acima contém exatamente 256 caracteres "A".

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
  pm.response.to.have.status(400);
});
pm.test("Nome de 256 chars rejeitado", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("NOME_MUITO_LONGO");
});
```
