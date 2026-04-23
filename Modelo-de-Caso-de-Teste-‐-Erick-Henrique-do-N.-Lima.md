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