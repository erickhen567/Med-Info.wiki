# Controle de Risco

Nesta página, detalhamos as ações de controle de qualidade baseadas em testes de software. Cada ação foi desenhada para monitorar e mitigar os modos de falha identificados na análise FMEA de produto.

## Plano de Ações de Controle

### [AC-01] Teste de Busca por Nome
* **Descrição:** Realizar uma busca utilizando o nome exato e parcial de um medicamento cadastrado na base de dados. O teste é considerado bem-sucedido se o sistema retornar o item correspondente com todos os seus dados.
* **Referência:** Controla o modo de falha **F1**.

### [AC-02] Teste de Equivalência por Substância
* **Descrição:** Pesquisar por uma substância ativa específica e validar se a lista de resultados exibe todos os medicamentos equivalentes (genéricos ou similares) vinculados a essa substância.
* **Referência:** Controla o modo de falha **F2**.

### [AC-03] Validação de Campos Obrigatórios na Exibição
* **Descrição:** Acessar a tela de detalhes de diversos medicamentos e verificar se informações críticas (descrição, rótulo, posologia e problemas tratados) estão visíveis e sem truncamento de texto.
* **Referência:** Controla o modo de falha **F3**.

### [AC-04] Teste de Penetração: Camada de Autenticação
* **Descrição:** Tentar acessar as funcionalidades de administração (como exclusão de registros ou configuração de sistema) utilizando uma conta com perfil de "Usuário Comum" e também sem estar logado. O sistema deve bloquear o acesso.
* **Referência:** Controla o modo de falha **F4**.

### [AC-05] Teste de Unicidade de Cadastro (Anti-Duplicidade)
* **Descrição:** Tentar realizar o cadastro de um medicamento utilizando um nome e uma data de lote que já existam no banco de dados. O sistema deve emitir um alerta de erro e impedir a gravação.
* **Referência:** Controla o modo de falha **F5**.

### [AC-06] Verificação de Feedback de Busca Negativa
* **Descrição:** Inserir termos aleatórios ou inexistentes no campo de pesquisa. O sistema deve exibir claramente a mensagem "Nenhum resultado encontrado" em vez de uma tela em branco ou erro de código.
* **Referência:** Controla o modo de falha **F6**.

### [AC-07] Teste de Fronteira: Formato de Data
* **Descrição:** Inserir datas inválidas (ex: 32/13/2026) ou formatos incorretos no formulário de cadastro. O sistema deve realizar a validação no front-end e no back-end, rejeitando a entrada.
* **Referência:** Controla o modo de falha **F7**.

### [AC-08] Verificação de Persistência de Auditoria (Logs)
* **Descrição:** Realizar uma alteração em um registro existente e, em seguida, consultar o módulo de auditoria/log para verificar se a data, a hora e o usuário responsável pela alteração foram registrados corretamente.
* **Referência:** Controla o modo de falha **F8**.