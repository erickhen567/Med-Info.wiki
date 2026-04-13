## CT03 – Validação de data

- ID: CT03<br>
- Nome: Validação de data<br>
- Tipo: Controle de Falha<br>
- Técnica: Borda<br>
- Requisito / Falha: RN8 / F7<br>
- Objetivo: Validar formato de data<br><br>

- Entrada:<br>
01/01/2020 (válido)<br>
32/01/2020 (inválido)<br><br>

- Passos:<br>
1. Inserir data no cadastro<br>
2. Tentar salvar o medicamento<br><br>

- Resultado Esperado: O sistema deve aceitar a data válida e rejeitar a inválida<br><br>

- Status: Implementado<br>