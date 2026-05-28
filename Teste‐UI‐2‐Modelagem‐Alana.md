# Modelagem — Teste de Interface 2

## Interface
Tela de Login do Administrador (`admin.html`)

## Técnica Utilizada
Particionamento de Equivalência

## Descrição
Testa a funcionalidade de autenticação da tela administrativa do sistema Med Info.
Referências: **RF5**, **HU11**, **HU12**, **RN12**.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Credenciais válidas | Email e senha corretos do administrador | Painel administrativo exibido |
| P2 | Email com formato inválido | Email sem o símbolo `@` | Mensagem de erro: Email inválido |
| P3 | Senha incorreta | Email correto, senha errada | Mensagem de erro: Credenciais inválidas |
| P4 | Campos vazios | Formulário enviado sem preencher nenhum campo | Mensagem de validação |
| P5 | Email inexistente | Email com formato válido, mas não cadastrado | Mensagem de erro: Credenciais inválidas |

---

## Casos de Teste

### CT01 — Partição P1: Credenciais válidas

| Campo | Valor |
|-------|-------|
| Email | admin@medinfo.com |
| Senha | Admin@123 |

**Resultado esperado:** Painel administrativo exibido com botão "Sair" visível.

---

### CT02 — Partição P2: Email com formato inválido

| Campo | Valor |
|-------|-------|
| Email | adminmedinfo.com |
| Senha | Admin@123 |

**Resultado esperado:** Mensagem de erro `Email inválido` exibida na tela.

---

### CT03 — Partição P3: Senha incorreta

| Campo | Valor |
|-------|-------|
| Email | admin@medinfo.com |
| Senha | SenhaErrada999 |

**Resultado esperado:** Mensagem de erro `Credenciais inválidas` exibida na tela.

---

### CT04 — Partição P4: Campos vazios

| Campo | Valor |
|-------|-------|
| Email | (vazio) |
| Senha | (vazio) |

**Resultado esperado:** Mensagem de validação `Preencha email e senha.` exibida na tela.

---

### CT05 — Partição P5: Email inexistente

| Campo | Valor |
|-------|-------|
| Email | usuarioInexistente@medinfo.com |
| Senha | Admin@123 |

**Resultado esperado:** Mensagem de erro `Credenciais inválidas` exibida na tela.
