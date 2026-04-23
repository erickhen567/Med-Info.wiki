<html>
<body>
<!--StartFragment--><h2><span>Tabela FMEA</span></h2>
Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação de Controle
-- | -- | -- | -- | -- | -- | -- | -- | --
Pesquisa por nome (RF1) | Não retorna medicamentos existentes | Usuário não encontra informação necessária | Erro na consulta ao banco | 8 | 5 | 4 | 160 | Teste de busca por nome
Pesquisa por substância (RF2) | Não encontra medicamentos equivalentes | Perda de informação relevante | Falha na indexação de substâncias | 8 | 4 | 5 | 160 | Teste de busca por substância
Exibição de dados (RF3) | Informações incompletas | Usuário toma decisão com base em dados incorretos | Dados não obrigatórios não validados (RN5) | 10 | 4 | 5 | 200 | Teste de integridade de dados
Exibição de data (RF3/RN8) | Data em formato incorreto | Confusão ou interpretação errada | Falha na validação de formato | 6 | 5 | 4 | 120 | Teste de formatação de data
Cadastro (RF4) | Cadastro incompleto | Banco de dados inconsistente | Falha na validação de campos obrigatórios | 9 | 5 | 4 | 180 | Teste de validação de cadastro
Cadastro duplicado (RF8) | Permite duplicidade | Dados redundantes | Falha na verificação de duplicidade | 7 | 6 | 4 | 168 | Teste de duplicidade
Edição (RF6) | Alterações não são salvas | Informações desatualizadas | Falha na persistência | 8 | 4 | 5 | 160 | Teste de edição
Exclusão (RF7) | Remove dado correto indevidamente | Perda de informação | Falha na validação antes da exclusão | 9 | 3 | 5 | 135 | Teste de exclusão
Segurança (RF5 / RN12) | Usuário não autenticado acessa funções admin | Violação de integridade do sistema | Falha no controle de acesso | 10 | 3 | 3 | 90 | Teste de autenticação
Controle de acesso (RN13) | Usuário comum altera dados | Corrupção de dados | Falha de autorização | 10 | 4 | 3 | 120 | Teste de autorização
Log de alterações (RN11) | Alterações não registradas | Falta de rastreabilidade | Falha no mecanismo de log | 7 | 5 | 6 | 210 | Teste de auditoria
Performance (RNF2) | Busca lenta (>2s) | Má experiência do usuário | Consulta ineficiente | 6 | 6 | 5 | 180 | Teste de desempenho
Filtro (RF10) | Filtro não funciona corretamente | Resultados irrelevantes | Erro na lógica de filtro | 7 | 5 | 4 | 140 | Teste de filtro
Resultado vazio (HU14) | Não informa ausência de resultados | Usuário confuso | Falha na interface | 5 | 6 | 4 | 120 | Teste de feedback

<!--EndFragment-->
</body>
</html>