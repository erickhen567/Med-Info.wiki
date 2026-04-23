# Monitoramento: Rastreabilidade

Esta matriz de rastreabilidade vincula os Requisitos (R) e os Modos de Falha (F) aos seus respectivos Testes de Aceite (T) e Testes de Controle de Falha (TF).

## Legenda de Estados
* *P:* Pendente | *C:* Em construção | *I:* Implementado | *A:* Aprovado | *R:* Reprovado | *-:* Não se aplica

## Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *T1* | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T2* | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T3* | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T4* | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T5* | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T6* | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T7* | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T8* | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - |
| *T9* | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| *T10* | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - |
| *TF1* | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - |
| *TF2* | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - |
| *TF3* | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - |
| *TF4* | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - |
| *TF5* | - | - | - | - | - | - | - | - | - | - | - | - | - | - | R | - | - | - | - | - |
| *TF6* | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - |
| *TF7* | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - |
| *TF8* | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - |
| *TF9* | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - |
| *TF10* | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A |

> *Análise da Matriz:* Note que o teste *TF5* (Cadastro Duplicado) está marcado como *R (Reprovado)*, indicando que o sistema permitiu a entrada de dados redundantes, o que requer correção na lógica de validação do banco de dados.