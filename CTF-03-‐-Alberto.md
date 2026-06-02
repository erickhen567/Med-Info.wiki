Validação da Quantidade Armazenada
| ID   | CTF03 |
|------|-------|
| Nome | Validação da Quantidade Armazenada de Medicamentos |
| Objetivo | Garantir que o sistema valide corretamente a quantidade de medicamentos cadastrada no estoque |
| Pré-condição | Sistema em execução, módulo de estoque de medicamentos disponível |
| Entradas | Quantidade mínima (0), Quantidade máxima permitida (ex.: 10.000), Quantidade negativa (-5), Quantidade acima do limite (15.000) |
| Passos | 1. Inserir quantidade mínima (0). 2. Inserir quantidade máxima permitida. 3. Inserir quantidade negativa. 4. Inserir quantidade acima do limite. |
| Resultado Esperado | 1. Aceita quantidade mínima como válida. 2. Aceita quantidade máxima como válida. 3. Rejeita quantidade negativa com mensagem de erro. 4. Rejeita quantidade acima do limite com mensagem de erro. |
| Critério de Sucesso | Sistema impede valores inválidos e garante integridade do estoque de medicamentos |
