# CT-05 - Controle de Acesso Administrativo

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Usuário autenticado? | Sim | Sim | Não |
| Perfil é Administrador? | Sim | Não | - |
| *Ação: Permitir Acesso?* | *Sim* | *Não* | *Não* |

* *Técnica:* Tabela de Decisão.
* *Rastreabilidade:* Requisito R5 / Modo de Falha F4 e F6.
* *Resultado Esperado:* Apenas a Regra 1 deve permitir o acesso às funções de configuração.