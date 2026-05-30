# Modelagem — Teste de Interface 2

## Interface
Tela de Busca e Visualização de Detalhes do Medicamento (`index.html`)

## Técnica Utilizada
Particionamento de Equivalência

## Descrição
Testa a funcionalidade de visualização dos detalhes completos de um medicamento ao clicar em um resultado da busca na tela pública do sistema Med Info.
Referências: **RF3**, **HU3**, **HU4**, **HU5**, **HU6**.

---

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Medicamento encontrado e selecionado | Busca retorna resultado e usuário clica para ver detalhes | Modal com dados completos exibido |
| P2 | Busca sem resultado | Nenhum medicamento encontrado para o termo | Mensagem de nenhum resultado |
| P3 | Visualização de substâncias | Modal aberto exibe substâncias do medicamento | Campo substâncias preenchido |
| P4 | Visualização de problemas tratados | Modal aberto exibe problemas tratados | Campo problemas preenchido |
| P5 | Fechar modal de detalhes | Usuário fecha o modal após visualizar | Modal fechado |

---

## Casos de Teste

### CT01 — Busca e visualização de detalhes

| Ação | Valor |
|------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | Paracetamol |
| Ação após busca | Clicar no resultado |

**Resultado esperado:** Modal com dados completos do Paracetamol 500mg exibido.

---

### CT02 — Busca sem resultado

| Ação | Valor |
|------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | MedicamentoInexistente99 |

**Resultado esperado:** Mensagem de nenhum medicamento encontrado (RN4).

---

### CT03 — Verificação de substâncias no modal

| Ação | Valor |
|------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | Dipirona |
| Ação após busca | Clicar no resultado e verificar substâncias |

**Resultado esperado:** Campo substâncias do modal exibe "Dipirona Monoidratada".

---

### CT04 — Verificação de problemas tratados no modal

| Ação | Valor |
|------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | Amoxicilina |
| Ação após busca | Clicar no resultado e verificar problemas |

**Resultado esperado:** Campo problemas tratados do modal preenchido corretamente.

---

### CT05 — Fechar modal de detalhes

| Ação | Valor |
|------|-------|
| Tipo de busca | Por Nome |
| Campo de busca | Metformina |
| Ação após busca | Clicar no resultado, depois fechar o modal |

**Resultado esperado:** Modal fechado e tela de busca visível novamente.
