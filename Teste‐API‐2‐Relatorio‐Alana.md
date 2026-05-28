# Relatório de Execução — Teste de API 2

## Endpoint Testado
`GET /medicamentos`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 27/05/2026 |

---

## Casos de Teste e Evidências

### CT05 — Busca com nome existente (Paracetamol)
- **Resultado esperado:** `200 — Lista com ao menos 1 medicamento`
- **Resultado obtido:** `200 — Lista com 1 medicamento`
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "sucesso",
  "total": 1,
  "dados": [
    {
      "id": 1,
      "nome": "Paracetamol 500mg",
      "substancias": ["Paracetamol"],
      "categoriaTerapeutica": "Analgésico"
    }
  ]
}
```
![CT05](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/api2-ct05.png)

---

### CT06 — Busca com nome parcial (dipiro)
- **Resultado esperado:** `200 — Lista com ao menos 1 medicamento`
- **Resultado obtido:** `200 — Lista com 1 medicamento`
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "sucesso",
  "total": 1,
  "dados": [
    {
      "id": 2,
      "nome": "Dipirona Monoidratada 500mg"
    }
  ]
}
```
![CT06](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/api2-ct06.png)

---

### CT07 — Busca com nome inexistente
- **Resultado esperado:** `404 — Nenhum resultado`
- **Resultado obtido:** `404 — Nenhum resultado`
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "erro",
  "mensagem": "Nenhum medicamento encontrado para os critérios informados",
  "codigoErro": "NENHUM_RESULTADO",
  "timestamp": "2026-05-27T10:00:00.000Z"
}
```
![CT07](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/api2-ct07.png)

---

### CT08 — Busca por substância (Dipirona Monoidratada)
- **Resultado esperado:** `200 — Lista com ao menos 1 medicamento`
- **Resultado obtido:** `200 — Lista com 1 medicamento`
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "sucesso",
  "total": 1,
  "dados": [
    {
      "id": 2,
      "nome": "Dipirona Monoidratada 500mg",
      "substancias": ["Dipirona Monoidratada"]
    }
  ]
}
```
![CT08](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/api2-ct08.png)

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 4 | 4 | 0 |

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `GET /medicamentos`, sem divergências entre resultado obtido e resultado esperado.
