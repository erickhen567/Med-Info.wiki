# Modelagem — Teste de Interface 2

## Interface
Tela Administrativa — Edição de Medicamento via API (`admin.html`)

## Técnica Utilizada
Particionamento de Equivalência

## Descrição
Testa a funcionalidade de edição de medicamentos existentes no painel administrativo do sistema Med Info.
Referências: **RF6**, **HU8**, **RN9**, **RN11**.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Admin autenticado com dados válidos | Edição com token válido e dados corretos | Medicamento atualizado com sucesso |
| P2 | Sem autenticação | Acesso sem login | Tela de login exibida |
| P3 | Data em formato inválido | Campo data fora do padrão DD/MM/AAAA | Mensagem de data inválida |
| P4 | ID inexistente | Tentativa de editar medicamento removido | Mensagem de não encontrado |
| P5 | Campo de descrição atualizado | Apenas descrição alterada | Dados atualizados corretamente |

---

## Casos de Teste

### CT01 — Edição com dados válidos

| Ação | Valor |
|------|-------|
| Situação | Admin logado |
| Medicamento | Paracetamol 500mg (id=1) |
| Campo alterado | Descrição |
| Novo valor | Analgésico atualizado para uso público |

**Resultado esperado:** Medicamento atualizado com sucesso.

---

### CT02 — Tentativa de edição sem autenticação

| Ação | Valor |
|------|-------|
| Situação | Usuário não logado |
| Ação | Tentar acessar admin.html |

**Resultado esperado:** Tela de login exibida, painel não acessível.

---

### CT03 — Edição com data em formato inválido

| Ação | Valor |
|------|-------|
| Situação | Admin logado |
| Campo alterado | Data de criação |
| Novo valor | 1956-01-01 (formato errado) |

**Resultado esperado:** Mensagem de data inválida exibida.

---

### CT04 — Edição de medicamento inexistente

| Ação | Valor |
|------|-------|
| Situação | Admin logado |
| ID | 99999 (inexistente) |
| Campo alterado | Descrição |

**Resultado esperado:** Mensagem de medicamento não encontrado.

---

### CT05 — Edição somente da descrição

| Ação | Valor |
|------|-------|
| Situação | Admin logado |
| Medicamento | Dipirona Monoidratada 500mg (id=2) |
| Campo alterado | Descrição |
| Novo valor | Analgésico de uso amplo atualizado |

**Resultado esperado:** Apenas a descrição atualizada, demais campos inalterados.
