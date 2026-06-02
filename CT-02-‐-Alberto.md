Identificador: CT02
Título: Teste de valores de borda no campo de entrada
Objetivo: Verificar se o sistema trata corretamente valores mínimos e máximos permitidos no campo de entrada.
Pré-condições:

Sistema em execução.

Usuário autenticado.

Campo de entrada disponível para teste.

Entradas de teste (valores de borda):

Valor mínimo permitido (ex.: 0).

Valor máximo permitido (ex.: 100).

Valor abaixo do mínimo (ex.: -1).

Valor acima do máximo (ex.: 101).

Passos:

Inserir o valor mínimo permitido e confirmar.

Inserir o valor máximo permitido e confirmar.

Inserir valor abaixo do mínimo e confirmar.

Inserir valor acima do máximo e confirmar.

Resultado esperado:

Passo 1: Sistema aceita o valor mínimo sem erro.

Passo 2: Sistema aceita o valor máximo sem erro.

Passo 3: Sistema rejeita o valor abaixo do mínimo e exibe mensagem de erro.

Passo 4: Sistema rejeita o valor acima do máximo e exibe mensagem de erro.

Critério de sucesso:

O sistema valida corretamente os limites e impede valores fora da faixa.