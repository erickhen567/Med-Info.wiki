# TF2 – Bloqueio de cadastro duplicado

**Tipo:** Controle de Falha

**Técnica:** Tabela de Decisão

**Modo de Falha:** F2

| Registro Existe | Novo Cadastro | Resultado |
|----------------|--------------|------------|
| Sim | Sim | Bloqueia |
| Não | Sim | Permite |