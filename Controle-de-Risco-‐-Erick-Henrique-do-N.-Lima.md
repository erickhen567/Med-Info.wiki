# Controle de Risco

Plano de ações de teste baseados nos riscos identificados na FMEA.

### [AC-01] Teste de Busca por Nome (Ref: F1)
* *Descrição:* Validar se medicamentos existentes são retornados corretamente ao pesquisar pelo nome exato.

### [AC-03] Teste de Integridade de Dados (Ref: F3)
* *Descrição:* Garantir que campos obrigatórios (Rótulo, Data, Descrição) não fiquem vazios na exibição para o usuário.

### [AC-08] Teste de Auditoria e Rastreabilidade (Ref: F8)
* *Descrição:* Verificar se o sistema gera um log de sistema para cada alteração de dado sensível.

### [AC-09] Teste de Performance de Busca (Ref: F9)
* *Descrição:* Utilizar ferramentas de stress para garantir que o tempo de resposta da API de busca seja inferior a 2 segundos.

### [AC-10] Teste de Mensagens de Feedback (Ref: F10)
* *Descrição:* Validar se, ao realizar uma busca sem resultados, o sistema exibe a mensagem "Nenhum medicamento encontrado".