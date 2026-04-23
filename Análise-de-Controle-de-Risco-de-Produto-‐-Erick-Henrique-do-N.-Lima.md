<html>
<body>
<!--StartFragment-->
Função | Modo de Falha (F#) | Efeito | Causa | S | O | D | RPN | Ação
-- | -- | -- | -- | -- | -- | -- | -- | --
Pesquisa por nome | F1: não retorna medicamento existente | Usuário não encontra o remédio | Erro na query | 8 | 5 | 4 | 160 | Teste de busca com nome válido
Pesquisa por substância | F2: não retorna equivalentes | Usuário perde opções | Falha no filtro | 7 | 5 | 4 | 140 | Teste com substância válida
Exibição de dados | F3: dados incompletos | Informação incorreta | Erro no banco/interface | 9 | 4 | 3 | 108 | Teste de exibição completa
Controle de acesso | F4: usuário comum acessa admin | Risco de segurança | Falha de autenticação | 10 | 3 | 3 | 90 | Teste de permissão
Cadastro | F5: permite duplicidade | Dados inconsistentes | Falha de validação | 8 | 4 | 4 | 128 | Teste de duplicidade
Pesquisa | F6: não informa 'não encontrado' | Confusão do usuário | Falha de tratamento | 6 | 5 | 5 | 150 | Teste de mensagem
Cadastro | F7: aceita data inválida | Erro nos dados | Validação incorreta | 7 | 4 | 4 | 112 | Teste de formato
Auditoria | F8: não registra alteração | Perda de rastreabilidade | Falha de log | 8 | 3 | 5 | 120 | Teste de log

<!--EndFragment-->
</body>
</html>