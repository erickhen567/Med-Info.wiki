
| ID   | CTF05 |
|------|-------|
| Nome | Validação do ID de Medicamentos |
| Objetivo | Garantir que o sistema valide corretamente o ID único de cada medicamento |
| Pré-condição | Sistema em execução, módulo de cadastro de medicamentos disponível |
| Entradas | ID válido (ex.: 12345), ID duplicado, ID nulo, ID com caracteres inválidos (ex.: "ABC@#") |
| Passos | 1. Inserir ID válido e salvar. 2. Inserir ID duplicado e salvar. 3. Inserir ID nulo. 4. Inserir ID com caracteres inválidos. |
| Resultado Esperado | 1. Aceita ID válido e confirma cadastro. 2. Rejeita ID duplicado com mensagem de erro. 3. Rejeita ID nulo com mensagem de erro. 4. Rejeita ID inválido com mensagem de erro. |
| Critério de Sucesso | Sistema garante que apenas IDs válidos e únicos sejam aceitos no cadastro de medicamentos |
