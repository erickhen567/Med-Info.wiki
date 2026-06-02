Caso de Teste 05 – Validação de Atualização de ID
Objetivo: Verificar se o sistema impede atualização quando o ID não existe.

Pré-condição: Usuário autenticado e com permissão de atualização.

Entradas:

ID válido existente → atualização aceita.

ID inexistente → operação rejeitada.

Passos:

Acessar tela de atualização.

Informar ID e novos dados.

Confirmar operação.

Resultados Esperados:

Sucesso quando ID existe.

Mensagem de erro clara quando ID não existe.