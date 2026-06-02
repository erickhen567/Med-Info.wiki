| ID   | CT05 |
|------|------|
| Nome | Controle de Acesso Geral - Teste de Aceitação |
| Objetivo | Validar se o sistema restringe corretamente o acesso às funcionalidades de acordo com o perfil do usuário |
| Pré-condição | Sistema em execução, usuários cadastrados com diferentes perfis (ex.: paciente, médico, administrador) |
| Entradas | Usuário paciente, Usuário médico, Usuário administrador |
| Passos | 1. Usuário paciente tenta acessar tela de gerenciamento de medicamentos. 2. Usuário médico tenta acessar a mesma tela. 3. Usuário administrador tenta acessar a mesma tela. |
| Resultado Esperado | 1. Paciente é bloqueado e recebe mensagem de acesso negado. 2. Médico acessa parcialmente (apenas leitura ou prescrição). 3. Administrador acessa totalmente e consegue cadastrar, editar e excluir medicamentos. |
| Critério de Sucesso | Sistema aplica corretamente as regras de acesso conforme o perfil do usuário |
