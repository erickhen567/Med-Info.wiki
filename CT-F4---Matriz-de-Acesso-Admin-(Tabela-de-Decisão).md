### Tabela de Decisão para Controle de Acesso

| Condição / Regra | Regra 1 (Admin) | Regra 2 (User) | Regra 3 (Deslogado) |
| :--- | :---: | :---: | :---: |
| **Usuário está Logado?** | Sim | Sim | Não |
| **Perfil é Administrador?** | Sim | Não | Não |
| **Ação: Acessar Configurações?** | **Permitir** | **Bloquear** | **Bloquear** |

**Objetivo:** Validar se a proteção de rota está funcionando conforme o perfil.
**Referência:** Modo de Falha F4 (Acesso indevido).