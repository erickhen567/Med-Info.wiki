# Implementação no Postman — CT-02 Cadastro de Data (BVA)

## Pré-requisito: Login

Execute primeiro `POST /api/auth/login` com `admin@medinfo.com` / `admin123` para obter o token.

---

## CT-02A — Data 31/12/2025 (limite válido)

```
POST http://localhost:3000/api/medicamentos
```

### Body (Request)

```json
{
  "nome": "Ibuprofeno BVA1",
  "substancias": ["Ibuprofeno"],
  "dataFabricacao": "31/12/2025",
  "descricao": "Anti-inflamatório para dores e febre."
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 201", function () {
  pm.response.to.have.status(201);
});
pm.test("Data 31/12/2025 aceita", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});
```

---

## CT-02B — Data 01/01/2026 (limite válido)

### Body (Request)

```json
{
  "nome": "Ibuprofeno BVA2",
  "substancias": ["Ibuprofeno"],
  "dataFabricacao": "01/01/2026",
  "descricao": "Anti-inflamatório para dores e febre."
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 201", function () {
  pm.response.to.have.status(201);
});
pm.test("Data 01/01/2026 aceita", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});
```

---

## CT-02C — Data 32/12/2025 (data inexistente)

### Body (Request)

```json
{
  "nome": "Ibuprofeno BVA3",
  "substancias": ["Ibuprofeno"],
  "dataFabricacao": "32/12/2025",
  "descricao": "Anti-inflamatório para dores e febre."
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
  pm.response.to.have.status(400);
});
pm.test("Data 32/12/2025 rejeitada", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("DATA_INVALIDA");
});
```
