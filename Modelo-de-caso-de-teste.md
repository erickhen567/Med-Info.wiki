Este modelo de caso de teste foi definido com o objetivo de padronizar a documentação dos testes do sistema, garantindo clareza, organização e rastreabilidade entre requisitos, modos de falha e validações realizadas.
O uso de um modelo padronizado permite que todos os testes sigam a mesma estrutura, facilitando a leitura, manutenção e execução dos testes ao longo do desenvolvimento do sistema.


Template de Caso de Teste

ID:

Nome:

Tipo: (Aceite / Controle de Falha)

Técnica: (Partição / Borda / Decisão)

Requisito / Falha:

Objetivo:

Entrada:

Passos:

Resultado Esperado:

Status:


Instruções para preenchimento
ID
Identificador único do teste. Deve seguir um padrão sequencial.
Exemplo: CT01, CT02, CT03


Nome
Descrição curta e objetiva do teste, indicando claramente o que está sendo validado.
Exemplo: Busca por nome válido


Tipo
Define a finalidade do teste:
Aceite: valida um requisito do sistema
Controle de Falha: valida um modo de falha identificado na FMEA


Técnica
Indica a técnica de teste de caixa preta utilizada:
Partição: separa entradas válidas e inválidas
Borda: valida limites de entrada
Decisão: valida regras e condições


Requisito / Falha
Indica a relação do teste com:
um requisito (ex: R1, R2)
um modo de falha (ex: F1, F2)
Pode conter ambos quando aplicável.


Objetivo
Descreve de forma clara o que o teste pretende validar.

Entrada
Define os dados que serão utilizados na execução do teste.

Passos
Descreve o fluxo de execução do teste de forma simples e objetiva.
Exemplo:
Acessar a funcionalidade
Inserir os dados
Executar a ação


Resultado Esperado
Define o comportamento correto esperado do sistema após a execução do teste.


Status
Indica o estado atual do teste:
P = Pendente
C = Em construção
I = Implementado
A = Aprovado
R = Reprovado


Observação
Este modelo foi reduzido para manter simplicidade e clareza, sem perder os elementos essenciais de rastreabilidade e validação exigidos no projeto.

