# Implementação no Postman — Teste de API 1

## Endpoint
`POST http://localhost:3000/medicamentos`

## Configuração da Requisição

### Headers
| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {token obtido no POST /auth/login} |

> ⚠️ Para obter o token, execute primeiro `POST /auth/login` com as credenciais `admin@medinfo.com` / `Admin@123` e copie o valor do campo `dados.token`.

---

## Caso de Teste 01 — Dados válidos com token

### Body (Request)
```json
{
  "nome": "Ibuprofeno 400mg",
  "substancias": ["Ibuprofeno"],
  "dataCriacao": "10/05/1969",
  "descricao": "Anti-inflamatório não esteroidal utilizado para dor e inflamação.",
  "problemasTratados": ["Inflamação", "Dor", "Febre"],
  "informacoesRotulo": "Tomar com alimentos. Não exceder 3 comprimidos ao dia.",
  "tipoMedicamento": "genérico",
  "categoriaTerapeutica": "Anti-inflamatório"
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 201", function () {
  pm.response.to.have.status(201);
});
pm.test("Status deve ser sucesso", function () {
  var json = pm.response.json();
  pm.expect(json.status).to.eql("sucesso");
});
pm.test("Mensagem deve ser Medicamento cadastrado com sucesso", function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});
pm.test("Deve retornar o medicamento cadastrado com ID", function () {
  var json = pm.response.json();
  pm.expect(json.dados.id).to.be.a("number");
});
```

---

## Caso de Teste 02 — Sem token de autenticação

### Body (Request)
```json
{
  "nome": "Ibuprofeno 400mg",
  "substancias": ["Ibuprofeno"],
  "dataCriacao": "10/05/1969",
  "descricao": "Anti-inflamatório...",
  "problemasTratados": ["Inflamação"],
  "informacoesRotulo": "Tomar com alimentos."
}
```
> ⚠️ Remover o cabeçalho Authorization antes de enviar.

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 401", function () {
  pm.response.to.have.status(401);
});
pm.test("Código do erro deve ser TOKEN_AUSENTE", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("TOKEN_AUSENTE");
});
```

---

## Caso de Teste 03 — Campos obrigatórios ausentes

### Body (Request)
```json
{
  "nome": "Ibuprofeno 400mg"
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

## Caso de Teste 04 — Data em formato inválido

### Body (Request)
```json
{
  "nome": "Ibuprofeno 400mg",
  "substancias": ["Ibuprofeno"],
  "dataCriacao": "1969-05-10",
  "descricao": "Anti-inflamatório...",
  "problemasTratados": ["Inflamação"],
  "informacoesRotulo": "Tomar com alimentos."
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 400", function () {
  pm.response.to.have.status(400);
});
pm.test("Código do erro deve ser DATA_INVALIDA", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("DATA_INVALIDA");
});
```

---

## Caso de Teste 05 — Medicamento duplicado

### Body (Request)
```json
{
  "nome": "Paracetamol 500mg",
  "substancias": ["Paracetamol"],
  "dataCriacao": "01/01/1956",
  "descricao": "Analgésico e antipirético...",
  "problemasTratados": ["Febre"],
  "informacoesRotulo": "1 comprimido a cada 6h."
}
```

### Testes (Postman → aba Tests)
```javascript
pm.test("Status code deve ser 409", function () {
  pm.response.to.have.status(409);
});
pm.test("Código do erro deve ser MEDICAMENTO_DUPLICADO", function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql("MEDICAMENTO_DUPLICADO");
});
```

---

## Como executar no Postman

1. Execute primeiro `POST /auth/login` e copie o token
2. Crie uma nova requisição `POST http://localhost:3000/medicamentos`
3. No cabeçalho `Authorization`, cole `Bearer {token copiado}`
4. Execute cada caso de teste alterando o body conforme descrito
