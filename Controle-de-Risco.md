# Controle de Risco

## CR-01 – Cadastro não persistido
**Modo de Falha Controlado:** Medicamento não é salvo.
**Descrição do Teste:**
Realizar cadastro de um medicamento válido e verificar se os dados foram persistidos corretamente no banco de dados.

---

## CR-02 – Cadastro duplicado
**Modo de Falha Controlado:** Cadastro duplicado.
**Descrição do Teste:**
Tentar cadastrar o mesmo medicamento duas vezes e verificar se o sistema bloqueia a segunda operação.

---

## CR-03 – Conversão incorreta de quantidade
**Modo de Falha Controlado:** Quantidade incorreta armazenada.
**Descrição do Teste:**
Informar diferentes valores numéricos e verificar se o valor salvo corresponde ao valor informado.

---

## CR-04 – Atualização não persistida
**Modo de Falha Controlado:** Alteração não é salva.
**Descrição do Teste:**
Atualizar a quantidade de um medicamento e verificar a persistência após nova consulta ao banco.

---

## CR-05 – Atualização de registro incorreto
**Modo de Falha Controlado:** Medicamento errado é atualizado.
**Descrição do Teste:**
Executar atualizações utilizando IDs válidos e inválidos e verificar se apenas o registro correto é alterado.

---

## CR-06 – Consulta inconsistente
**Modo de Falha Controlado:** Quantidade exibida incorretamente.
**Descrição do Teste:**
Comparar os valores retornados pela API com os dados armazenados diretamente no banco de dados.

---

## CR-07 – Exclusão indevida
**Modo de Falha Controlado:** Medicamento removido indevidamente.
**Descrição do Teste:**
Validar a obrigatoriedade de confirmação antes da exclusão do registro.

---

## CR-08 – Validação de campos obrigatórios
**Modo de Falha Controlado:** Campos obrigatórios vazios aceitos.
**Descrição do Teste:**
Enviar requisições sem nome do medicamento ou sem quantidade e verificar se o sistema rejeita a operação.

---

## CR-09 – Quantidade negativa
**Modo de Falha Controlado:** Valores negativos aceitos.
**Descrição do Teste:**
Tentar cadastrar medicamentos com quantidade menor que zero e validar o bloqueio da operação.

---

## CR-10 – Falha de conexão
**Modo de Falha Controlado:** Lista de medicamentos não carrega.
**Descrição do Teste:**
Simular indisponibilidade do banco de dados e verificar se o sistema apresenta mensagem de erro apropriada.

---

## CR-11 – Busca por nome
**Modo de Falha Controlado:** F1 – Falha na busca por nome.
**Descrição do Teste:**
Realizar busca com nome exato e parcial de medicamento cadastrado. O teste é considerado bem-sucedido se o sistema retornar o item correspondente com todos os seus dados.

---

## CR-12 – Equivalência por substância
**Modo de Falha Controlado:** F2 – Falha na busca por substância.
**Descrição do Teste:**
Pesquisar por substância ativa específica e validar se a lista de resultados exibe todos os medicamentos equivalentes (genéricos ou similares) vinculados a essa substância.

---

## CR-13 – Exibição de campos obrigatórios
**Modo de Falha Controlado:** F3 – Exibição de dados incompletos.
**Descrição do Teste:**
Acessar a tela de detalhes de diversos medicamentos e verificar se informações críticas (descrição, rótulo, posologia e problemas tratados) estão visíveis e sem truncamento de texto.

---

## CR-14 – Controle de acesso administrativo
**Modo de Falha Controlado:** F4 – Acesso indevido.
**Descrição do Teste:**
Tentar acessar funcionalidades de administração utilizando conta com perfil de usuário comum e também sem estar logado. O sistema deve bloquear o acesso em ambos os casos.

---

## CR-15 – Unicidade de cadastro
**Modo de Falha Controlado:** F5 – Cadastro duplicado.
**Descrição do Teste:**
Tentar cadastrar medicamento com nome e data de lote já existentes no banco de dados. O sistema deve emitir alerta de erro e impedir a gravação.

---

## CR-16 – Feedback de busca negativa
**Modo de Falha Controlado:** F6 – Falha ao informar ausência de resultados.
**Descrição do Teste:**
Inserir termos inexistentes no campo de pesquisa e verificar se o sistema exibe claramente a mensagem "Nenhum resultado encontrado" em vez de tela em branco ou erro de código.

---

## CR-17 – Validação de formato de data
**Modo de Falha Controlado:** F7 – Data inválida aceita no cadastro.
**Descrição do Teste:**
Inserir datas inválidas (ex.: 32/13/2026) ou em formato incorreto no formulário de cadastro. O sistema deve realizar a validação no front-end e no back-end, rejeitando a entrada.

---

## CR-18 – Persistência de auditoria
**Modo de Falha Controlado:** F8 – Falha no registro de alterações.
**Descrição do Teste:**
Alterar um registro existente e consultar o módulo de auditoria para verificar se a data, a hora e o usuário responsável pela alteração foram registrados corretamente.

---

## CR-19 – Performance de busca
**Modo de Falha Controlado:** F9 – Busca lenta (>2s).
**Descrição do Teste:**
Utilizar ferramentas de stress para garantir que o tempo de resposta da API de busca seja inferior a 2 segundos sob carga normal de uso.

---

## CR-20 – Mensagens de feedback de interface
**Modo de Falha Controlado:** F10 – Sem feedback de erro na interface.
**Descrição do Teste:**
Validar se, ao realizar operação inválida ou busca sem resultados, o sistema exibe mensagem de feedback clara e compreensível ao usuário.

---

## Legenda de Modos de Falha

| ID | Modo de Falha |
|:--:|--------------|
| S1 | Medicamento não é salvo |
| S2 | Cadastro duplicado (estoque) |
| S3 | Quantidade incorreta armazenada |
| S4 | Alteração não é salva |
| S5 | Medicamento errado é atualizado |
| S6 | Quantidade exibida incorretamente |
| S7 | Medicamento removido indevidamente |
| S8 | Campos obrigatórios vazios aceitos |
| S9 | Valores negativos aceitos |
| S10 | Lista de medicamentos não carrega |
| F1 | Falha na busca por nome |
| F2 | Falha na busca por substância |
| F3 | Exibição de dados incompletos |
| F4 | Acesso indevido (autenticação) |
| F5 | Cadastro duplicado (sistema de busca) |
| F6 | Falha ao informar ausência de resultados |
| F7 | Data inválida aceita no cadastro |
| F8 | Falha no registro de alterações (log) |
| F9 | Busca lenta (>2s) |
| F10 | Sem feedback de erro na interface |
