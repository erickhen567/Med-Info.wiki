# Modelagem TDD — Desenvolvimento Orientado a Teste

## Projeto
Med Info — Sistema de Consulta de Medicamentos da Rede Pública

## Técnica
**TDD (Test-Driven Development)** — Desenvolvimento Orientado a Teste

## Descrição
O TDD é uma técnica de desenvolvimento onde os testes são escritos **antes** da implementação do código.
O ciclo se repete em três etapas:

```
🔴 RED   → Escrever um teste que falha (funcionalidade ainda não existe)
🟢 GREEN → Implementar o mínimo de código para o teste passar
🔵 REFACTOR → Melhorar o código sem quebrar os testes
```

---

## Endpoint Escolhido
`POST /medicamentos` — Cadastro de medicamento

---

## Ciclo TDD Aplicado

### 🔴 ETAPA 1 — RED: Escrever o teste antes da implementação

Antes de existir qualquer código de cadastro, escrevemos o teste:

```javascript
// teste: cadastro.test.js
describe('POST /medicamentos', () => {

  it('CT01 - deve retornar 201 ao cadastrar medicamento válido', async () => {
    const resposta = await request(app)
      .post('/medicamentos')
      .set('Authorization', `Bearer ${tokenAdmin}`)
      .send({
        nome: 'Ibuprofeno 400mg',
        substancias: ['Ibuprofeno'],
        dataCriacao: '10/05/1969',
        descricao: 'Anti-inflamatório não esteroidal.',
        problemasTratados: ['Dor', 'Febre'],
        informacoesRotulo: 'Tomar com alimentos.'
      });

    expect(resposta.status).toBe(201);
    expect(resposta.body.status).toBe('sucesso');
    expect(resposta.body.mensagem).toBe('Medicamento cadastrado com sucesso');
  });

  it('CT02 - deve retornar 401 sem token de autenticação', async () => {
    const resposta = await request(app)
      .post('/medicamentos')
      .send({ nome: 'Ibuprofeno 400mg' });

    expect(resposta.status).toBe(401);
    expect(resposta.body.codigoErro).toBe('TOKEN_AUSENTE');
  });

  it('CT03 - deve retornar 400 com campos obrigatórios ausentes', async () => {
    const resposta = await request(app)
      .post('/medicamentos')
      .set('Authorization', `Bearer ${tokenAdmin}`)
      .send({ nome: 'Ibuprofeno 400mg' });

    expect(resposta.status).toBe(400);
    expect(resposta.body.codigoErro).toBe('CAMPOS_OBRIGATORIOS');
  });

  it('CT04 - deve retornar 400 com data em formato inválido', async () => {
    const resposta = await request(app)
      .post('/medicamentos')
      .set('Authorization', `Bearer ${tokenAdmin}`)
      .send({
        nome: 'Ibuprofeno 400mg',
        substancias: ['Ibuprofeno'],
        dataCriacao: '1969-05-10',
        descricao: 'Anti-inflamatório.',
        problemasTratados: ['Dor'],
        informacoesRotulo: 'Tomar com alimentos.'
      });

    expect(resposta.status).toBe(400);
    expect(resposta.body.codigoErro).toBe('DATA_INVALIDA');
  });

  it('CT05 - deve retornar 409 ao cadastrar medicamento duplicado', async () => {
    const resposta = await request(app)
      .post('/medicamentos')
      .set('Authorization', `Bearer ${tokenAdmin}`)
      .send({
        nome: 'Paracetamol 500mg',
        substancias: ['Paracetamol'],
        dataCriacao: '01/01/1956',
        descricao: 'Analgésico.',
        problemasTratados: ['Febre'],
        informacoesRotulo: '1 comprimido a cada 6h.'
      });

    expect(resposta.status).toBe(409);
    expect(resposta.body.codigoErro).toBe('MEDICAMENTO_DUPLICADO');
  });

});
```

**Resultado esperado nesta etapa:** ❌ Todos os testes falham (RED) — o endpoint ainda não existe.

---

### 🟢 ETAPA 2 — GREEN: Implementar o mínimo para passar

```javascript
// routes/medicamentos.routes.js
router.post('/', verificarAdmin, (req, res) => {
  const { nome, substancias, dataCriacao, descricao, problemasTratados, informacoesRotulo } = req.body;

  // Valida campos obrigatórios
  if (!nome || !substancias || !dataCriacao || !descricao || !problemasTratados || !informacoesRotulo) {
    return res.status(400).json({ status: 'erro', codigoErro: 'CAMPOS_OBRIGATORIOS' });
  }

  // Valida formato de data
  const regexData = /^\d{2}\/\d{2}\/\d{4}$/;
  if (!regexData.test(dataCriacao)) {
    return res.status(400).json({ status: 'erro', codigoErro: 'DATA_INVALIDA' });
  }

  // Verifica duplicidade
  if (db.existeDuplicado(nome, dataCriacao)) {
    return res.status(409).json({ status: 'erro', codigoErro: 'MEDICAMENTO_DUPLICADO' });
  }

  const novo = db.cadastrar(req.body, req.usuario.email);
  return res.status(201).json({ status: 'sucesso', mensagem: 'Medicamento cadastrado com sucesso', dados: novo });
});
```

**Resultado esperado nesta etapa:** ✅ Todos os testes passam (GREEN).

---

### 🔵 ETAPA 3 — REFACTOR: Melhorar o código

```javascript
// Extraindo a validação para uma função separada (melhoria de legibilidade)
function validarCamposObrigatorios(body) {
  const campos = ['nome', 'substancias', 'dataCriacao', 'descricao', 'problemasTratados', 'informacoesRotulo'];
  return campos.filter(c => !body[c] || (Array.isArray(body[c]) && body[c].length === 0));
}

router.post('/', verificarAdmin, (req, res) => {
  const camposFaltando = validarCamposObrigatorios(req.body);
  if (camposFaltando.length > 0) {
    return res.status(400).json({
      status: 'erro',
      mensagem: `Campos obrigatórios ausentes: ${camposFaltando.join(', ')}`,
      codigoErro: 'CAMPOS_OBRIGATORIOS'
    });
  }
  // ... restante do código
});
```

**Resultado esperado nesta etapa:** ✅ Todos os testes continuam passando após a refatoração.

---

## Resumo dos Casos de Teste

| CT | Descrição | Etapa | Resultado |
|----|-----------|-------|-----------|
| CT01 | Cadastro com dados válidos | GREEN | ✅ 201 |
| CT02 | Sem token de autenticação | GREEN | ✅ 401 |
| CT03 | Campos obrigatórios ausentes | GREEN | ✅ 400 |
| CT04 | Data em formato inválido | GREEN | ✅ 400 |
| CT05 | Medicamento duplicado | GREEN | ✅ 409 |

## Conclusão
A aplicação do TDD ao endpoint `POST /medicamentos` garantiu que toda a lógica de validação foi definida pelos testes antes da implementação, resultando em um código mais confiável e com comportamento previsível.
