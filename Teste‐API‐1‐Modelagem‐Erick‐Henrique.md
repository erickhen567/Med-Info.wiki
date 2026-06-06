# CT-04 – Limite Máximo de Caracteres

**ID:** CT-04
**Técnica:** Análise de Valor de Borda
**Rastreabilidade:** Requisito R1

## Objetivo

Validar que o sistema aceita nomes com até 255 caracteres e rejeita nomes com 256 ou mais caracteres.

## Valores de Borda

| Índice | Entrada | Classificação | Resultado Esperado |
|:------:|:-------:|:-------------:|-------------------|
| BVA1 | Nome com 255 caracteres | Limite válido | Medicamento cadastrado com sucesso |
| BVA2 | Nome com 256 caracteres | Fora do limite | Nome excede o limite de 255 caracteres |

## Casos de Teste

### CT-04A — Nome com 255 caracteres (limite válido)
**Resultado Esperado:** Sistema aceita — medicamento cadastrado com sucesso.

### CT-04B — Nome com 256 caracteres (fora do limite)
**Resultado Esperado:** Sistema rejeita — nome excede o limite de 255 caracteres.
