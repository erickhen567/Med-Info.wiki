# CT-01 – Pesquisa por Nome (Partição de Equivalência)

**ID:** CT-01
**Título:** Pesquisa por Nome (Classes de Equivalência)
**Técnica:** Partição de Equivalência

## Classes de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|:------:|:--------:|-----------|-------------------|
| P1 | Válida | Nome existente no sistema | Item exibido corretamente |
| P2 | Inválida | Nome não cadastrado | Mensagem "Não encontrado" |
| P3 | Inválida | Campo vazio | Mensagem "Não encontrado" |

## Casos de Teste

### CT-01A — Partição P1: Nome válido

**Dados de Entrada:** Paracetamol
**Resultado Esperado:** Mostrar o item correspondente.

---

### CT-01B — Partição P2: Nome inválido

**Dados de Entrada:** RemedioInexistente123
**Resultado Esperado:** Mostrar mensagem "Não encontrado".
