<img width="921" height="324" alt="image" src="https://github.com/user-attachments/assets/b1fc7308-f116-4e55-9fab-4fb0c03a9acf" />

Matriz FMEA (Severidade × Ocorrência)
Classificação de risco:
•	Alto risco → RPN > 150
•	Médio risco → 80–150
•	Baixo risco → < 80
Representação (pode colar como pseudo-gráfico):
Severidade ↑

10 |        ● (Login inseguro)
 9 |  ● (Login falha)     ● (Sistema trava)
 8 |     ● (Cadastro falha)
 7 |
 6 |        ● (Email inválido)
    -----------------------------
      3   4   5   6   → Ocorrência
 Destaque:
•	Sistema trava (RPN 216) = risco mais crítico
•	Login falha (RPN 180) = prioridade alta

Página 2 – “Controle de Risco”
Ações de Controle Baseadas em Teste
 1. Teste de autenticação de login
•	Descrição: Verificar se o sistema bloqueia acesso com senha incorreta
•	Modo de falha relacionado: Login aceita senha errada

2. Teste de validação de dados de entrada
•	Descrição: Inserir emails inválidos e verificar rejeição
•	Modo de falha relacionado: Aceita email inválido
3. Teste de persistência de dados
•	Descrição: Validar se os dados são gravados corretamente no banco
•	Modo de falha relacionado: Dados não são salvos

4. Teste de tratamento de exceções
•	Descrição: Simular erro no sistema e verificar se não trava
•	Modo de falha relacionado: Sistema trava

5. Teste de validação de login correto
•	Descrição: Verificar se usuário válido consegue acessar normalmente
•	Modo de falha relacionado: Usuário não consegue logar

