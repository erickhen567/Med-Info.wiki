# Modelo de Caso de Teste

Este padrão deve ser seguido para a criação de todos os casos de teste do projeto, garantindo a rastreabilidade e a clareza na execução.

## Template Padrão

| Campo | Descrição |
| :--- | :--- |
| *ID* | Identificador único (ex: CT-01, CT-F1) |
| *Tipo* | Aceite ou Controle de Falha |
| *Técnica* | Partição de Equivalência, Valor de Borda ou Tabela de Decisão |
| *Rastreabilidade* | Requisito (R#) e Modo de Falha (F#) relacionados |
| *Pré-condições* | Estado necessário do sistema antes do teste |
| *Passos* | Sequência numerada de ações |
| *Entradas* | Dados inseridos durante o teste |
| *Resultado Esperado* | Comportamento esperado do sistema |

---
## Instruções
1. Utilize *Partição de Equivalência* para campos de texto e buscas.
2. Utilize *Valor de Borda* para limites de caracteres e datas.
3. Utilize *Tabela de Decisão* para regras de negócio e permissões de acesso.
# Modelagem de Casos de Teste

Índice de testes modelados utilizando técnicas de Caixa Preta.

### 🧩 Partição de Equivalência
* [[CT-01 - Pesquisa por Nome Válida]]
* [[CT-02 - Pesquisa por Nome Inválida]]

### 📏 Análise de Valor de Borda
* [[CT-03 - Limite Mínimo: Campo Vazio]]
* [[CT-04 - Limite Máximo de Caracteres]]

### 📊 Tabela de Decisão
* [[CT-05 - Controle de Acesso Administrativo]]
* [[CT-06 - Regras de Cadastro e Duplicidade]]