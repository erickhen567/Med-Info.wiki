# CT-06 - Regras de Cadastro e Duplicidade

Este caso de teste valida a inteligência do sistema ao processar novos cadastros, garantindo que dados inválidos sejam rejeitados e que medicamentos já existentes não sejam duplicados.

## Tabela de Decisão

| Condições | Regra 1 (Sucesso) | Regra 2 (Erro Dados) | Regra 3 (Duplicado) |
| :--- | :---: | :---: | :---: |
| Todos os campos obrigatórios preenchidos? | Sim | Não | Sim |
| Medicamento já existe no banco? | Não | - | Sim |
| *Ação: Confirmar Cadastro?* | *Sim (Sucesso)* | *Não (Erro)* | *Não (Erro)* |

---

## Detalhes Técnicos

| Campo | Detalhe |
| :--- | :--- |
| *ID* | CT-06 |
| *Tipo* | Aceite e Controle de Falha |
| *Técnica* | Tabela de Decisão |
| *Rastreabilidade* | Requisito R4, R5 / Modo de Falha F4, F5 |
| *Pré-condições* | Usuário logado com perfil de administrador. |

## Passos de Execução
1. Acessar o formulário de "Novo Cadastro".
2. Preencher os campos conforme as regras da tabela acima.
3. Clicar no botão "Salvar".