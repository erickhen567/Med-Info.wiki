# T4 – Exclusão de medicamento

**Tipo:** Teste de Aceite

**Técnica:** Tabela de Decisão

**Requisito:** R4

| Medicamento Existe | Confirma Exclusão | Resultado |
|-------------------|-------------------|------------|
| Sim | Sim | Exclui |
| Sim | Não | Não exclui |
| Não | Sim | Erro |
| Não | Não | Erro |