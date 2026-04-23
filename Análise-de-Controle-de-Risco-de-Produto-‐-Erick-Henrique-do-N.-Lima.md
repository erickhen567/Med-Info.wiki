# Análise e Controle de Risco de Produto

Esta análise FMEA (Failure Mode and Effects Analysis) identifica os modos de falha do sistema de medicamentos, avaliando Severidade (S), Ocorrência (O) e Detecção (D).

## 1. Tabela FMEA Detalhada

| Função | Modo de Falha (F#) | Efeito | Causa | S | O | D | RPN | Ação de Controle |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| Pesquisa | F1: Não retorna medicamento | Usuário não encontra o item | Erro na query SQL | 8 | 5 | 4 | *160* | Teste de busca por nome |
| Pesquisa | F2: Não encontra equivalentes | Perda de opção de compra | Falha na indexação | 8 | 4 | 5 | *160* | Teste de busca por substância |
| Exibição | F3: Informações incompletas | Decisão baseada em dados errados | Falha de integração | 10 | 4 | 5 | *200* | Teste de integridade |
| Segurança | F4: Acesso admin indevido | Violação de dados (LGPD) | Falha de autenticação | 10 | 3 | 3 | *90* | Teste de permissão |
| Cadastro | F5: Cadastro duplicado | Inconsistência no banco | Falha de validação | 7 | 6 | 4 | *168* | Teste de duplicidade |
| Auditoria | F8: Falha no log | Perda de rastreabilidade | Erro no serviço de log | 7 | 5 | 6 | *210* | Teste de auditoria |
| Performance | F9: Busca lenta (>2s) | Má experiência do usuário | Consulta ineficiente | 6 | 6 | 5 | *180* | Teste de desempenho |
| Interface | F10: Sem feedback de erro | Usuário confuso | Falha no tratamento de erro | 5 | 6 | 4 | *120* | Teste de feedback |

## 2. Matriz de Prioridade (Severidade x Ocorrência)

| S \ O | Baixa (1-3) | Média (4-6) | Alta (7-10) |
| :--- | :---: | :---: | :---: |
| *Crítica (8-10)* | 🟡 Médio (F4) | 🔴 ALTO (F1, F3) | 🔴 ALTO |
| *Média (5-7)* | 🟢 Baixo | 🟡 Médio (F5, F8) | 🔴 ALTO |
| *Baixa (1-4)* | 🟢 Baixo | 🟢 Baixo | 🟡 Médio (F9, F10) |

*Legenda:*
* 🔴 *RPN ≥ 160:* Risco Crítico - Exige automação imediata.
* 🟡 *120 ≤ RPN < 160:* Risco Médio - Monitoramento preventivo.
* 🟢 *RPN < 120:* Risco Baixo - Testes manuais periódicos.