| ID   | CT05 |
|------|------|
| Nome | Controle de Acesso Administrativo - Teste de Aceitação |
| Objetivo | Validar se apenas usuários com perfil administrativo conseguem acessar funções restritas do app de medicamentos |
| Pré-condição | Sistema em execução, usuários cadastrados com diferentes perfis (administrador e comum) |
| Entradas | Usuário administrador, Usuário comum |
| Passos | 1. Usuário administrador tenta acessar tela de gerenciamento de medicamentos. 2. Usuário comum tenta acessar a mesma tela. |
| Resultado Esperado | 1. Administrador acessa e consegue realizar operações (cadastrar, editar, excluir medicamentos). 2. Usuário comum é bloqueado e recebe mensagem de acesso negado. |
| Critério de Sucesso | Sistema garante que apenas administradores tenham acesso às funções restritas de gerenciamento de medicamentos |


