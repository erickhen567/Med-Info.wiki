# Monitoramento: Rastreabilidade

Esta página apresenta a Matriz de Rastreabilidade, vinculando os Requisitos de Negócio (R) e os Modos de Falha (F) aos seus respectivos testes de Aceite (T) e de Controle de Falha (TF).

## Legenda de Estados
* **P:** Pendente
* **C:** Em construção
* **I:** Implementado
* **A:** Aprovado
* **R:** Reprovado
* **-:** Não se aplica

## Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **T1** | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T2** | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T3** | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T4** | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| **T5** | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - |
| **T6** | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - |
| **T7** | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - |
| **T8** | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - |
| **TF1** | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - |
| **TF2** | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - |
| **TF3** | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - |
| **TF4** | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - |
| **TF5** | - | - | - | - | - | - | - | - | - | - | - | - | R | - | - | - |
| **TF6** | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - |
| **TF7** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - |
| **TF8** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |

> **Nota de Análise:** O teste **TF5** (Cadastro Duplicado) apresenta estado **R (Reprovado)**, indicando que a falha de integridade de dados foi detectada e o sistema permitiu a duplicidade, necessitando de correção imediata.