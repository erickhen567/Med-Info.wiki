Identificador: CT02

| ID   | CT02 |
|------|------|
| Nome | Cadastro de Data - Valores de Borda |
| Objetivo | Validar comportamento do sistema ao inserir valores mínimos e máximos permitidos |
| Pré-condição | Sistema em execução e campo de data disponível |
| Entradas | Data mínima (01/01/1900), Data máxima (31/12/2100), Data abaixo do mínimo (31/12/1899), Data acima do máximo (01/01/2101) |
| Passos | 1. Inserir data mínima e salvar. 2. Inserir data máxima e salvar. 3. Inserir data abaixo do mínimo. 4. Inserir data acima do máximo. |
| Resultado Esperado | 1. Aceita data mínima. 2. Aceita data máxima. 3. Rejeita data abaixo do mínimo com mensagem de erro. 4. Rejeita data acima do máximo com mensagem de erro. |
| Critério de Sucesso | Sistema valida corretamente os limites e impede valores fora da faixa |
