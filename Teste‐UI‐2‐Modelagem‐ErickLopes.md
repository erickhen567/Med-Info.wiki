# Modelagem — Teste de Interface 2

## Interface
Fluxo Completo — Busca, Detalhes e Navegação (`index.html`)

## Técnica Utilizada
Tabela de Decisão

## Descrição
Testa o fluxo completo de navegação do usuário na tela pública: buscar um medicamento,
visualizar seus detalhes e retornar à tela de busca.
Referências: **RF1**, **RF3**, **HU1**, **HU3**, **HU4**, **HU5**, **HU6**.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|-----------------|------|------|------|------|------|
| R1 — Busca retorna resultado | S | N | S | S | S |
| R2 — Usuário clica no resultado | S | — | S | S | S |
| R3 — Modal de detalhes abre | S | — | S | S | S |
| R4 — Dados completos exibidos | S | — | S | N | S |
| R5 — Usuário fecha o modal | S | — | N | S | S |
| **Resultado esperado** | Fluxo completo | Mensagem de vazio | Modal permanece | Dados incompletos | Tela de busca restaurada |

---

## Casos de Teste

### CT01 — Fluxo completo: busca → detalhes → fechar

| Passo | Ação |
|-------|------|
| 1 | Buscar "Paracetamol" por nome |
| 2 | Clicar no resultado exibido |
| 3 | Verificar modal com dados completos |
| 4 | Fechar o modal |
| 5 | Verificar retorno à tela de busca |

**Resultado esperado:** Todos os passos executados com sucesso.

---

### CT02 — Busca sem resultado não exibe modal

| Passo | Ação |
|-------|------|
| 1 | Buscar "MedicamentoInexistente99" |
| 2 | Verificar que nenhum resultado aparece |

**Resultado esperado:** Mensagem de nenhum resultado, sem modal aberto.

---

### CT03 — Modal permanece aberto ao não fechar

| Passo | Ação |
|-------|------|
| 1 | Buscar "Amoxicilina" |
| 2 | Clicar no resultado |
| 3 | Verificar modal aberto |
| 4 | Não fechar o modal |

**Resultado esperado:** Modal visível com dados do medicamento.

---

### CT04 — Verificar campos obrigatórios no modal

| Passo | Ação |
|-------|------|
| 1 | Buscar "Metformina" |
| 2 | Clicar no resultado |
| 3 | Verificar presença de: nome, substâncias, data, descrição, problemas, rótulo |

**Resultado esperado:** Todos os campos obrigatórios (RN5) visíveis no modal.

---

### CT05 — Múltiplas buscas consecutivas

| Passo | Ação |
|-------|------|
| 1 | Buscar "Paracetamol" e abrir modal |
| 2 | Fechar modal |
| 3 | Buscar "Dipirona" e abrir novo modal |
| 4 | Verificar dados do novo medicamento |

**Resultado esperado:** Segunda busca exibe dados corretos do novo medicamento.
