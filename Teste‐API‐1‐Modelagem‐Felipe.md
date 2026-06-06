# CT-02 – Cadastro de Data (Análise de Valor de Borda)

**ID:** CT-02
**Título:** Validação de Data de Lote
**Técnica:** Análise de Valor de Borda

## Valores de Borda

| Índice | Data | Classificação | Resultado Esperado |
|:------:|:----:|:-------------:|-------------------|
| BVA1 | 31/12/2025 | Limite válido | Medicamento cadastrado com sucesso |
| BVA2 | 01/01/2026 | Limite válido | Medicamento cadastrado com sucesso |
| BVA3 | 32/12/2025 | Data inválida | Data inválida. Use o formato DD/MM/AAAA |

## Casos de Teste

### CT-02A — Data 31/12/2025 (limite válido)
**Resultado Esperado:** Aceitar — medicamento cadastrado com sucesso.

### CT-02B — Data 01/01/2026 (limite válido)
**Resultado Esperado:** Aceitar — medicamento cadastrado com sucesso.

### CT-02C — Data 32/12/2025 (data inexistente)
**Resultado Esperado:** Rejeitar — data inválida.
