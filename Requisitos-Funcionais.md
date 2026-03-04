Prioridade Alta:

RF1 – Pesquisa de medicamento por nome

Classificação: Funcional
Referência: RN1, RN3 - HU1

Descrição:
O sistema deve permitir que o usuário realize a pesquisa de medicamentos pelo nome comercial, retornando apenas medicamentos disponíveis na rede pública;

Critério de Aceitação (Gherkin):
Funcionalidade: Pesquisa por nome

Cenário: Buscar medicamento pelo nome
Dado que o usuário está na tela de pesquisa
Quando ele digitar "Paracetamol" no campo de busca
E clicar em pesquisar
Então o sistema deve exibir uma lista de medicamentos compatíveis disponíveis na rede pública.

RF2 – Pesquisa por substâncias

Classificação: Funcional
Referência: RN1 | HU2

Descrição:
O sistema deve permitir a pesquisa de medicamentos pelas substâncias incluídas nele;

Critério de Aceitação (Gherkin):
Funcionalidade: Pesquisa por princípio ativo

Cenário: Buscar medicamento pelas substâncias
Dado que o usuário está na tela de pesquisa
Quando ele informar "Dipirona Monoidratada"
Então o sistema deve exibir todos os medicamentos cadastrados com essa substância.

RF3 – Exibição detalhada do medicamento

Classificação: Funcional
Referência: RN5, RN6, RN7 | HU3, HU4, HU5, HU6

Descrição:
O sistema deve exibir as informações completas do medicamento selecionado, incluindo data de criação, descrição, problemas tratados e informações de rótulo.

RF4 – Cadastro de medicamento (Administrador)

Classificação: Funcional
Referência: RN5, RN9 | HU7

Descrição:
O sistema deve permitir que usuários administradores cadastrem novos medicamentos no banco de dados.

RF5 – Autenticação de administrador

Classificação: Funcional
Referência: RN9, RN13 | HU11

Descrição:
O sistema deve realizar autenticação de usuários administradores para acesso às funcionalidades restritas.

RNF1 – Controle de Acesso e Segurança de Dados

Classificação: Não Funcional – Segurança
Referência: RN9, RN13 | HU7, HU8, HU11

Descrição:
O sistema deve garantir que apenas usuários autenticados com perfil de administrador possam acessar funcionalidades de cadastro, edição e exclusão, preservando a integridade das informações do banco de dados.

Prioridade Média:

RF6 – Edição de medicamento

Classificação: Funcional
Referência: RN9, RN11 | HU7, HU8

Descrição:
O sistema deve permitir que administradores editem informações de medicamentos cadastrados.

RNF2 – Confiabilidade e Backup de Dados

Classificação: Não Funcional – Confiabilidade
Referência: RN9, RN11, RN12 | HU7, HU8, HU11

Descrição:
O sistema deve garantir a integridade das informações armazenadas, realizando backup automático diário do banco de dados para prevenir perda de dados.

RF7 – Exclusão de medicamento

Classificação: Funcional
Referência: RN9, RN10 | HU9

Descrição:
O sistema deve permitir a exclusão de medicamentos por administradores autorizados.

RF8 – Validação de duplicidade

Classificação: Funcional
Referência: RN10 | HU9

Descrição:
O sistema deve impedir o cadastro de medicamentos com mesmo nome e mesma data de fabricação já existentes.

Prioridade Baixa:

RNF3 – Desempenho na Pesquisa de Medicamentos

Classificação: Não Funcional – Desempenho
Referência: RN1, RN3 | HU1, HU2

Descrição:
O sistema deve processar e exibir os resultados das pesquisas de medicamentos em tempo adequado, garantindo agilidade na consulta das informações.

RF9 – Identificação automática da data de criação do medicamento

Classificação: Funcional
Referência: RN2, RN5 | HU3

Descrição:
O sistema deve identificar automaticamente medicamentos com base na data de criação cadastrada.

RF10 – Filtro por categoria terapêutica

Classificação: Funcional
Referência: RN2 | HU13

Descrição:
O sistema deve permitir filtrar medicamentos por categoria terapêutica.

RNF4 – Usabilidade da Interface

Classificação: Não Funcional – Usabilidade
Referência: RN1, RN5 | HU1, HU4, HU5

Descrição:
O sistema deve apresentar interface gráfica intuitiva e organizada, permitindo que usuários realizem pesquisas e visualizem informações de medicamentos sem necessidade de treinamento técnico prévio.

RNF5 – Compatibilidade com Ambiente Desktop

Classificação: Não Funcional – Portabilidade
Referência: RN1 | HU1, HU7

Descrição:
O sistema deve ser compatível com sistemas operacionais Windows 10 ou superiores, garantindo funcionamento adequado em ambiente desktop.