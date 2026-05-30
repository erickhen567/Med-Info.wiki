# Análise e Controle de Risco de Produto

## Tabela FMEA

| Função | Modo de Falha | Efeito da Falha | Causa Técnica | S | O | D | RPN | Ação Recomendada |
|----------|----------|----------|----------|---|---|---|---|----------|
| Registrar medicamento | Medicamento não é salvo | Item não aparece no estoque | Exceção gerada pelo comando INSERT não é tratada pelo back-end, interrompendo a gravação | 8 | 4 | 3 | 96 | Criar teste de persistência e tratamento de exceções |
| Registrar medicamento | Cadastro duplicado | Controle incorreto do estoque | Tabela do banco não possui restrição UNIQUE para nome e lote do medicamento | 6 | 5 | 4 | 120 | Implementar validação de duplicidade |
| Registrar quantidade | Quantidade incorreta armazenada | Divergência de estoque | Conversão incorreta do campo quantidade de String para Integer durante o processamento | 8 | 4 | 4 | 128 | Testes unitários para conversão de tipos |
| Atualizar estoque | Alteração não é salva | Dados desatualizados | Método de atualização executa UPDATE mas não realiza commit da transação | 8 | 3 | 4 | 96 | Testes de integração para atualização |
| Atualizar estoque | Medicamento errado é atualizado | Corrupção dos dados | Endpoint utiliza ID recebido na requisição sem validar sua correspondência com o registro | 9 | 3 | 5 | 135 | Validação de integridade dos identificadores |
| Consultar estoque | Quantidade exibida incorretamente | Usuário recebe informação errada | Consulta SQL recupera coluna incorreta devido a erro na instrução SELECT | 7 | 4 | 4 | 112 | Revisão e testes das consultas SQL |
| Excluir medicamento | Medicamento removido indevidamente | Perda de informações | Endpoint DELETE não exige confirmação nem valida o ID antes da exclusão | 8 | 3 | 5 | 120 | Implementar confirmação e validação |
| Registrar medicamento | Campos obrigatórios vazios aceitos | Dados incompletos no sistema | DTO de cadastro não possui validações obrigatórias para nome e quantidade | 7 | 4 | 3 | 84 | Implementar validações no back-end |
| Registrar quantidade | Valores negativos aceitos | Estoque inconsistente | Ausência de regra de validação que impeça números menores que zero | 9 | 3 | 3 | 81 | Criar validação de domínio |
| Consultar estoque | Lista de medicamentos não carrega | Usuário não consegue visualizar estoque | Falha de conexão com banco de dados não é tratada pelo Repository | 8 | 3 | 4 | 96 | Implementar tratamento de erros de conexão |

---

## Matriz FMEA (Severidade × Ocorrência)

| Severidade ↓ / Ocorrência → | Baixa (1-3) | Média (4-6) | Alta (7-10) |
|----------------------------|-------------|-------------|-------------|
| Alta (7-10) | 🟡 Médio | 🟠 Alto | 🔴 Crítico |
| Média (4-6) | 🟢 Baixo | 🟡 Médio | 🟠 Alto |
| Baixa (1-3) | 🟢 Baixo | 🟢 Baixo | 🟡 Médio |
