Caso de Teste 04 – Exclusão.

| ID   | CT04 |
|------|------|
| Nome | Cadastro de Medicamento - Teste de Decisão |
| Objetivo | Validar decisões do sistema ao cadastrar medicamentos com diferentes condições |
| Pré-condição | Sistema em execução e tela de cadastro de medicamento disponível |
| Entradas | Medicamento duplicado, Medicamento sem dosagem, Medicamento com dosagem inválida, Medicamento válido |
| Passos | 1. Tentar cadastrar medicamento já existente. 2. Cadastrar medicamento sem informar dosagem. 3. Cadastrar medicamento com dosagem inválida (ex.: -10 mg). 4. Cadastrar medicamento válido com todos os campos corretos. |
| Resultado Esperado | 1. Sistema rejeita duplicado com mensagem de alerta. 2. Sistema rejeita sem dosagem com mensagem de erro. 3. Sistema rejeita dosagem inválida com mensagem de erro. 4. Sistema aceita cadastro válido e confirma operação. |
| Critério de Sucesso | Sistema toma decisões corretas em cada cenário e garante integridade dos dados de medicamentos |

