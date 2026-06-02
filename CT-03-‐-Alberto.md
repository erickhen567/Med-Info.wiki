| ID   | CT03 |
|------|------|
| Nome | Cadastro de Medicamento - Valores Inválidos |
| Objetivo | Validar comportamento do sistema ao inserir dados inválidos no campo de dosagem do medicamento |
| Pré-condição | Sistema em execução e tela de cadastro de medicamento disponível |
| Entradas | Letras (ex.: "ABC"), Caracteres especiais (ex.: "@#$"), Espaços em branco, Valor nulo |
| Passos | 1. Inserir letras no campo de dosagem e salvar. 2. Inserir caracteres especiais no campo de dosagem e salvar. 3. Inserir apenas espaços em branco. 4. Deixar o campo vazio e salvar. |
| Resultado Esperado | 1. Rejeita letras com mensagem de erro. 2. Rejeita caracteres especiais com mensagem de erro. 3. Rejeita espaços em branco com mensagem de erro. 4. Rejeita campo vazio com mensagem de erro. |
| Critério de Sucesso | Sistema impede valores inválidos no cadastro de medicamentos e informa corretamente o usuário |
