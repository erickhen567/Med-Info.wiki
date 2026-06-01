# Modelagem — Teste de Interface 1

## Interface
Tela Administrativa — Exclusão de Medicamento (`admin.html`)

## Técnica Utilizada
Tabela de Decisão

## Descrição
Testa a funcionalidade de exclusão de medicamentos no painel administrativo do sistema Med Info.
Referências: **RF7**, **HU9**, **RN9**.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|-----------------|------|------|------|------|------|
| R1 — Admin autenticado | S | N | S | S | S |
| R2 — Medicamento existe na lista | S | S | S | S | N |
| R3 — Confirmação de exclusão | S | S | S | N | S |
| R4 — Token ainda válido | S | S | N | S | S |
| **Resultado esperado** | Removido com sucesso | Redirecionado ao login | Erro de autenticação | Exclusão cancelada | Item não encontrado |

---

## Casos de Teste

### CT01 — Exclusão com admin autenticado e confirmação

| Ação | Valor |
|------|-------|
| Situação | Admin logado |
| Ação | Clicar em "Excluir" em um medicamento da lista |
| Confirmação | Confirmar no diálogo |

**Resultado esperado:** Medicamento removido da lista com sucesso.

---

### CT02 — Tentativa de exclusão sem autenticação

| Ação | Valor |
|------|-------|
| Situação | Usuário não logado |
| Ação | Tentar acessar admin.html diretamente |

**Resultado esperado:** Tela de login exibida, painel admin não acessível.

---

### CT03 — Exclusão com token expirado

| Ação | Valor |
|------|-------|
| Situação | Admin logado com token expirado (simulado) |
| Ação | Clicar em "Excluir" em um medicamento |
| Confirmação | Confirmar no diálogo |

**Resultado esperado:** Mensagem de erro de autenticação.

---

### CT04 — Cancelamento da exclusão

| Ação | Valor |
|------|-------|
| Situação | Admin logado |
| Ação | Clicar em "Excluir" em um medicamento |
| Confirmação | Cancelar no diálogo |

**Resultado esperado:** Medicamento permanece na lista, nenhuma alteração realizada.

---

### CT05 — Exclusão de medicamento já removido

| Ação | Valor |
|------|-------|
| Situação | Admin logado |
| Ação | Tentar excluir ID que não existe |

**Resultado esperado:** Mensagem de medicamento não encontrado.
