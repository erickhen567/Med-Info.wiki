# Análise e Controle de Risco de Produto

Esta página detalha a análise de riscos de produto para a plataforma de integração de serviços de telemedicina, utilizando a metodologia FMEA (Failure Mode and Effects Analysis) para antecipar possíveis falhas e definir estratégias de mitigação.

## 1. Tabela FMEA (Failure Mode and Effects Analysis)

A tabela abaixo apresenta os modos de falha identificados, seus efeitos no sistema e as causas prováveis, acompanhados dos índices de Severidade (S), Ocorrência (O) e Detecção (D). O RPN (Risk Priority Number) é calculado como $S \times O \times D$.

| Função | Modo de Falha (F#) | Efeito | Causa | S | O | D | RPN | Ação |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| Pesquisa por nome | F1: não retorna medicamento existente | Usuário não encontra o remédio | Erro na query | 8 | 5 | 4 | 160 | Teste de busca com nome válido |
| Pesquisa por substância | F2: não retorna equivalentes | Usuário perde opções | Falha no filtro | 7 | 5 | 4 | 140 | Teste com substância válida |
| Exibição de dados | F3: dados incompletos | Informação incorreta | Erro no banco/interface | 9 | 4 | 3 | 108 | Teste de exibição completa |
| Controle de acesso | F4: usuário comum acessa admin | Risco de segurança | Falha de autenticação | 10 | 3 | 3 | 90 | Teste de permissão |
| Cadastro | F5: permite duplicidade | Dados inconsistentes | Falha de validação | 8 | 4 | 4 | 128 | Teste de duplicidade |
| Pesquisa | F6: não informa 'não encontrado' | Confusão do usuário | Falha de tratamento | 6 | 5 | 5 | 150 | Teste de mensagem |
| Cadastro | F7: aceita data inválida | Erro nos dados | Validação incorreta | 7 | 4 | 4 | 112 | Teste de formato |
| Auditoria | F8: não registra alteração | Perda de rastreabilidade | Falha de log | 8 | 3 | 5 | 120 | Teste de log |

## 2. Matriz FMEA

A representação gráfica abaixo correlaciona a **Severidade** e a **Ocorrência** das falhas listadas na tabela anterior, permitindo uma visualização rápida dos riscos que exigem maior atenção.

### Visualização da Matriz (Severidade x Ocorrência)

| S \ O | 1-2 (Raro) | 3-4 (Pouco) | 5-6 (Frequente) | 7-10 (Muito) |
| :--- | :---: | :---: | :---: | :---: |
| **9-10 (Crítico)** | 🟢 | 🟡 (F4, F3) | 🔴 | 🔴 |
| **7-8 (Alto)** | 🟢 | 🟡 (F8) | 🟡 (F1, F2, F5, F7) | 🔴 |
| **4-6 (Médio)** | 🟢 | 🟢 | 🟡 (F6) | 🟡 |
| **1-3 (Baixo)** | 🟢 | 🟢 | 🟢 | 🟢 |

**Legenda:**
- 🔴 **Crítico:** Ação imediata necessária.
- 🟡 **Moderado:** Monitoramento e testes prioritários.
- 🟢 **Baixo:** Risco aceitável sob controle.