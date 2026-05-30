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