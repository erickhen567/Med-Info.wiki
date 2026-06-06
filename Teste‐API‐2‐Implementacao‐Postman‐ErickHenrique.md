# Implementação no Postman — CT-05 Controle de Acesso Administrativo

---

## CT-05A — Regra 1: Admin autenticado (acesso permitido)

**Login:** `admin@medinfo.com` / `admin123`

```
POST http://localhost:3000/api/medicamentos
Authorization: Bearer {{token_admin}}
```

### Body

```json
{
  "nome": "Medicamento Teste CT05",
  "substancias": ["Substância X"],
  "dataFabricacao": "01/06/2025",
  "descricao": "Teste de controle de acesso."
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 201", function () {
  pm.response.to.have.status(201);
});
pm.test("Admin tem acesso permitido", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});
```

---

## CT-05B — Regra 2: Usuário comum (acesso negado)

**Login:** `usuario@medinfo.com` / `user123`

```
POST http://localhost:3000/api/medicamentos
Authorization: Bearer {{token_usuario}}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 403", function () {
  pm.response.to.have.status(403);
});
pm.test("Usuário comum tem acesso negado", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("ACESSO_NEGADO");
});
```

---

## CT-05C — Regra 3: Sem autenticação (acesso negado)

```
POST http://localhost:3000/api/medicamentos
(sem Authorization header)
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 401", function () {
  pm.response.to.have.status(401);
});
pm.test("Sem token tem acesso negado", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("TOKEN_AUSENTE");
});
```
