# Tabela FMEA Unificada

> **RPN = S × O × D** | Severidade (S): 1 = sem impacto → 10 = crítico | Ocorrência (O): 1 = improvável → 10 = quase certo | Detecção (D): 1 = quase certa → 10 = indetectável

---

## 1. Tabela FMEA Completa

| Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação |
|--------|--------------|--------|-------|:-:|:-:|:-:|:---:|------|
| Autenticação de usuário | Senha incorreta não é rejeitada | Usuário não autorizado acessa o sistema | Validação de senha não implementada no backend | 9 | 4 | 6 | **216** | Teste de penetração verificando bypass de autenticação |
| Cálculo de preço no carrinho | Preço total calculado incorretamente | Cliente paga valor errado, prejuízo financeiro | Erro de arredondamento na fórmula de cálculo | 8 | 5 | 5 | **200** | Teste de unidade com casos de borda de arredondamento |
| Salvamento de dados no banco | Dados não são persistidos após crash | Perda de informações do usuário | Falha no tratamento de exceção de conexão com banco | 9 | 3 | 7 | **189** | Teste de recuperação de desastre (chaos testing) |
| Exibição de imagem do produto | Imagem não carrega ou aparece quebrada | Usuário não visualiza produto, redução de conversão | URL da imagem inválida ou servidor de imagens offline | 6 | 6 | 4 | **144** | Teste de integração verificando disponibilidade de assets |
| Validação de campo de e-mail | E-mail inválido é aceito no cadastro | Dados corrompidos no banco, problemas em envio de e-mails | Regex de validação incompleta ou ausente | 5 | 7 | 5 | **175** | Teste de validação com inputs malformados (fuzzing) |
| Pesquisa | F1: Não retorna medicamento | Usuário não encontra o item | Erro na query SQL | 8 | 5 | 4 | **160** | Teste de busca por nome |
| Pesquisa | F2: Não encontra equivalentes | Perda de opção de compra | Falha na indexação | 8 | 4 | 5 | **160** | Teste de busca por substância |
| Exibição | F3: Informações incompletas | Decisão baseada em dados errados | Falha de integração | 10 | 4 | 5 | **200** | Teste de integridade |
| Segurança | F4: Acesso admin indevido | Violação de dados (LGPD) | Falha de autenticação | 10 | 3 | 3 | **90** | Teste de permissão |
| Cadastro | F5: Cadastro duplicado | Inconsistência no banco | Falha de validação | 7 | 6 | 4 | **168** | Teste de duplicidade |
| Auditoria | F8: Falha no log | Perda de rastreabilidade | Erro no serviço de log | 7 | 5 | 6 | **210** | Teste de auditoria |
| Performance | F9: Busca lenta (>2s) | Má experiência do usuário | Consulta ineficiente | 6 | 6 | 5 | **180** | Teste de desempenho |
| Interface | F10: Sem feedback de erro | Usuário confuso | Falha no tratamento de erro | 5 | 6 | 4 | **120** | Teste de feedback |
| Registrar medicamento | Medicamento não é salvo | Item não aparece no estoque | Exceção gerada pelo INSERT não é tratada pelo back-end, interrompendo a gravação | 8 | 4 | 3 | **96** | Criar teste de persistência e tratamento de exceções |
| Registrar medicamento | Cadastro duplicado | Controle incorreto do estoque | Tabela do banco não possui restrição UNIQUE para nome e lote do medicamento | 6 | 5 | 4 | **120** | Implementar validação de duplicidade |
| Registrar quantidade | Quantidade incorreta armazenada | Divergência de estoque | Conversão incorreta do campo quantidade de String para Integer durante o processamento | 8 | 4 | 4 | **128** | Testes unitários para conversão de tipos |
| Atualizar estoque | Alteração não é salva | Dados desatualizados | Método de atualização executa UPDATE mas não realiza commit da transação | 8 | 3 | 4 | **96** | Testes de integração para atualização |
| Atualizar estoque | Medicamento errado é atualizado | Corrupção dos dados | Endpoint utiliza ID recebido na requisição sem validar sua correspondência com o registro | 9 | 3 | 5 | **135** | Validação de integridade dos identificadores |
| Consultar estoque | Quantidade exibida incorretamente | Usuário recebe informação errada | Consulta SQL recupera coluna incorreta devido a erro na instrução SELECT | 7 | 4 | 4 | **112** | Revisão e testes das consultas SQL |
| Excluir medicamento | Medicamento removido indevidamente | Perda de informações | Endpoint DELETE não exige confirmação nem valida o ID antes da exclusão | 8 | 3 | 5 | **120** | Implementar confirmação e validação |
| Registrar medicamento | Campos obrigatórios vazios aceitos | Dados incompletos no sistema | DTO de cadastro não possui validações obrigatórias para nome e quantidade | 7 | 4 | 3 | **84** | Implementar validações no back-end |
| Registrar quantidade | Valores negativos aceitos | Estoque inconsistente | Ausência de regra de validação que impeça números menores que zero | 9 | 3 | 3 | **81** | Criar validação de domínio |
| Consultar estoque | Lista de medicamentos não carrega | Usuário não consegue visualizar estoque | Falha de conexão com banco de dados não é tratada pelo Repository | 8 | 3 | 4 | **96** | Implementar tratamento de erros de conexão |
| Pesquisa por nome | F1: não retorna medicamento existente | Usuário não encontra o remédio | Erro na query | 8 | 5 | 4 | **160** | Teste de busca com nome válido |
| Pesquisa por substância | F2: não retorna equivalentes | Usuário perde opções | Falha no filtro | 7 | 5 | 4 | **140** | Teste com substância válida |
| Exibição de dados | F3: dados incompletos | Informação incorreta | Erro no banco/interface | 9 | 4 | 3 | **108** | Teste de exibição completa |
| Controle de acesso | F4: usuário comum acessa admin | Risco de segurança | Falha de autenticação | 10 | 3 | 3 | **90** | Teste de permissão |
| Cadastro | F5: permite duplicidade | Dados inconsistentes | Falta de validação | 8 | 4 | 4 | **128** | Teste de duplicidade |
| Pesquisa | F6: não informa 'não encontrado' | Confusão do usuário | Falta de tratamento | 6 | 5 | 5 | **150** | Teste de mensagem |
| Cadastro | F7: aceita data inválida | Erro nos dados | Validação incorreta | 7 | 4 | 4 | **112** | Teste de formato |
| Auditoria | F8: não registra alteração | Perda de rastreabilidade | Falha de log | 8 | 3 | 5 | **120** | Teste de log |

---

## 2. Matriz de Prioridade (Severidade × Ocorrência)

| S \ O | Baixa (1-3) | Média (4-6) | Alta (7-10) |
|:------|:-----------:|:-----------:|:-----------:|
| **Crítica (8-10)** | 🔴 ALTO | 🔴 ALTO | 🔴 ALTO |
| **Média (5-7)** | 🟢 Baixo | 🟡 Médio | 🔴 ALTO |
| **Baixa (1-4)** | 🟢 Baixo | 🟢 Baixo | 🟡 Médio |

**Legenda:** 🔴 ALTO — ação imediata | 🟡 Médio — planejar mitigação | 🟢 Baixo — monitorar

---

## 3. Itens por Célula da Matriz

### 🔴 Crítica / Baixa Ocorrência (S: 8-10 | O: 1-3)

| Função | Modo de Falha | S | O | RPN |
|--------|--------------|:-:|:-:|:---:|
| Salvamento de dados no banco | Dados não são persistidos após crash | 9 | 3 | **189** |
| Segurança | F4: Acesso admin indevido | 10 | 3 | **90** |
| Atualizar estoque | Alteração não é salva | 8 | 3 | **96** |
| Atualizar estoque | Medicamento errado é atualizado | 9 | 3 | **135** |
| Excluir medicamento | Medicamento removido indevidamente | 8 | 3 | **120** |
| Registrar quantidade | Valores negativos aceitos | 9 | 3 | **81** |
| Consultar estoque | Lista de medicamentos não carrega | 8 | 3 | **96** |
| Controle de acesso | F4: usuário comum acessa admin | 10 | 3 | **90** |
| Auditoria | F8: não registra alteração | 8 | 3 | **120** |

### 🔴 Crítica / Média Ocorrência (S: 8-10 | O: 4-6)

| Função | Modo de Falha | S | O | RPN |
|--------|--------------|:-:|:-:|:---:|
| Autenticação de usuário | Senha incorreta não é rejeitada | 9 | 4 | **216** |
| Cálculo de preço no carrinho | Preço total calculado incorretamente | 8 | 5 | **200** |
| Pesquisa | F1: Não retorna medicamento | 8 | 5 | **160** |
| Pesquisa | F2: Não encontra equivalentes | 8 | 4 | **160** |
| Exibição | F3: Informações incompletas | 10 | 4 | **200** |
| Registrar medicamento | Medicamento não é salvo | 8 | 4 | **96** |
| Registrar quantidade | Quantidade incorreta armazenada | 8 | 4 | **128** |
| Pesquisa por nome | F1: não retorna medicamento existente | 8 | 5 | **160** |
| Exibição de dados | F3: dados incompletos | 9 | 4 | **108** |
| Cadastro | F5: permite duplicidade | 8 | 4 | **128** |

### 🟡 Média / Média Ocorrência (S: 5-7 | O: 4-6)

| Função | Modo de Falha | S | O | RPN |
|--------|--------------|:-:|:-:|:---:|
| Exibição de imagem do produto | Imagem não carrega ou aparece quebrada | 6 | 6 | **144** |
| Cadastro | F5: Cadastro duplicado | 7 | 6 | **168** |
| Auditoria | F8: Falha no log | 7 | 5 | **210** |
| Performance | F9: Busca lenta (>2s) | 6 | 6 | **180** |
| Interface | F10: Sem feedback de erro | 5 | 6 | **120** |
| Registrar medicamento | Cadastro duplicado | 6 | 5 | **120** |
| Consultar estoque | Quantidade exibida incorretamente | 7 | 4 | **112** |
| Registrar medicamento | Campos obrigatórios vazios aceitos | 7 | 4 | **84** |
| Pesquisa por substância | F2: não retorna equivalentes | 7 | 5 | **140** |
| Pesquisa | F6: não informa 'não encontrado' | 6 | 5 | **150** |
| Cadastro | F7: aceita data inválida | 7 | 4 | **112** |

### 🔴 Média / Alta Ocorrência (S: 5-7 | O: 7-10)

| Função | Modo de Falha | S | O | RPN |
|--------|--------------|:-:|:-:|:---:|
| Validação de campo de e-mail | E-mail inválido é aceito no cadastro | 5 | 7 | **175** |

---

## 4. Escala de Classificação

| Critério | Escala 1-10 |
|:--------:|-------------|
| **Severidade (S)** | 1 = sem impacto; 10 = crítico (risco de segurança / perda total) |
| **Ocorrência (O)** | 1 = extremamente improvável; 10 = quase certo de acontecer |
| **Detecção (D)** | 1 = detecção quase certa; 10 = praticamente indetectável |
| **RPN** | S × O × D (varia de 1 a 1000); maior RPN = maior prioridade de ação |
