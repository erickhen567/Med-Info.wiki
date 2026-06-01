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
-----------------------------------------------------------------------------------------
A matriz de rastreabilidade deve:
•	Ter uma linha para cada teste
•	Ter uma coluna para cada requisito (R#x) e modo de falha (F#x)
•	Indicar, em cada célula, o estado do teste em relação ao requisito ou modo de falha
Os testes representados na matriz devem incluir:
•	Testes de aceite (relacionados aos requisitos)
•	Testes de controle de falha (relacionados aos modos de falha)
O grupo deve atribuir índices únicos para:
•	Cada teste de aceite (ex: T1, T2…)
•	Cada teste de controle de falha (ex: TF1, TF2…)
•	Cada requisito (R1, R2…)
•	Cada modo de falha (F1, F2…)
Estados dos testes:
•	P: Pendente
•	C: Em construção
•	I: Implementado
•	A: Aprovado
•	R: Reprovado
•	-: Não se aplica

<img width="868" height="684" alt="image" src="https://github.com/user-attachments/assets/c1fac203-435e-44d1-a27f-a77062778d28" />

Legenda dos Estados
•	P: Pendente
•	C: Em construção
•	I: Implementado
•	A: Aprovado
•	R: Reprovado
•	-: Não se aplica
