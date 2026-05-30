# Modelagem — Teste de Interface 1

## Interface
Tela de Cadastro de Medicamento (`admin.html`) — Painel Administrativo

## Técnica Utilizada
Tabela de Decisão

## Descrição
Testa a funcionalidade de cadastro de novos medicamentos no painel administrativo do sistema Med Info.
Referências: **RF4**, **HU7**, **RN5**, **RN9**, **RN10**.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|-----------------|------|------|------|------|------|
| R1 — Admin autenticado | S | S | S | S | S |
| R2 — Nome preenchido | S | N | S | S | S |
| R3 — Data no formato DD/MM/AAAA | S | S | N | S | S |
| R4 — Campos obrigatórios preenchidos | S | S | S | N | S |
| R5 — Medicamento não duplicado | S | S | S | S | N |
| **Resultado esperado** | Cadastrado com sucesso | Nome obrigatório | Data inválida | Campos obrigatórios | Medicamento duplicado |

---

## Casos de Teste

### CT01 — Cadastro com dados válidos

| Campo | Valor |
|-------|-------|
| Nome | Ibuprofeno 400mg |
| Data de Criação | 10/05/1969 |
| Substâncias | Ibuprofeno |
| Categoria | Anti-inflamatório |
| Tipo | genérico |
| Problemas Tratados | Inflamação, Dor, Febre |
| Descrição | Anti-inflamatório não esteroidal... |
| Informações de Rótulo | Tomar com alimentos... |

**Resultado esperado:** Medicamento cadastrado com sucesso e aparece na lista.

---

### CT02 — Nome não preenchido

| Campo | Valor |
|-------|-------|
| Nome | (vazio) |
| Data de Criação | 10/05/1969 |
| Substâncias | Ibuprofeno |
| Descrição | Anti-inflamatório... |
| Informações de Rótulo | Tomar com alimentos... |

**Resultado esperado:** Mensagem de campos obrigatórios ausentes.

---

### CT03 — Data em formato inválido

| Campo | Valor |
|-------|-------|
| Nome | Ibuprofeno 400mg |
| Data de Criação | 1969-05-10 |
| Substâncias | Ibuprofeno |
| Descrição | Anti-inflamatório... |
| Informações de Rótulo | Tomar com alimentos... |

**Resultado esperado:** Mensagem de data inválida.

---

### CT04 — Campos obrigatórios ausentes

| Campo | Valor |
|-------|-------|
| Nome | Ibuprofeno 400mg |
| Data de Criação | 10/05/1969 |
| Substâncias | (vazio) |
| Descrição | (vazio) |
| Informações de Rótulo | (vazio) |

**Resultado esperado:** Mensagem de campos obrigatórios ausentes.

---

### CT05 — Medicamento duplicado

| Campo | Valor |
|-------|-------|
| Nome | Paracetamol 500mg |
| Data de Criação | 01/01/1956 |
| Substâncias | Paracetamol |
| Descrição | Analgésico... |
| Informações de Rótulo | 1 comprimido a cada 6h. |

**Resultado esperado:** Mensagem de medicamento duplicado.
