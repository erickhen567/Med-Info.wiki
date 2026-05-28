# Modelagem PE — Cobertura de Caminhos

## Projeto
Med Info — Sistema de Consulta de Medicamentos da Rede Pública

## Técnica
**PE (Path Coverage) — Cobertura de Caminhos**

## Descrição
A Cobertura de Caminhos é uma técnica de teste que garante que **todos os caminhos possíveis**
de execução de um trecho de código sejam percorridos ao menos uma vez.
Cada decisão (if/else) cria ramificações que precisam ser testadas em todas as combinações.

```
Nó Inicial → Decisão 1 → Decisão 2 → Nó Final
                ↓               ↓
            Caminho A       Caminho B
```

---

## Função Analisada
`POST /medicamentos` — Rota de cadastro de medicamento

---

## Grafo de Fluxo de Controle

```
[INÍCIO]
    |
    ▼
[D1] Token presente?
    |           |
   NÃO         SIM
    |           |
[401 TOKEN  [D2] Perfil é administrador?
 AUSENTE]       |           |
               NÃO         SIM
                |           |
           [403 ACESSO  [D3] Campos obrigatórios presentes?
            NEGADO]         |           |
                           NÃO         SIM
                            |           |
                       [400 CAMPOS  [D4] Data no formato DD/MM/AAAA?
                        OBRIG.]         |           |
                                       NÃO         SIM
                                        |           |
                                   [400 DATA   [D5] Medicamento duplicado?
                                    INVÁLIDA]       |           |
                                                   SIM         NÃO
                                                    |           |
                                               [409 DUPLIC.  [201 CADASTRADO
                                                ADO]          COM SUCESSO]]
                                                              |
                                                           [FIM]
```

---

## Identificação dos Caminhos

| Caminho | Decisões | Descrição |
|---------|----------|-----------|
| **C1** | D1=NÃO | Sem token → 401 |
| **C2** | D1=SIM → D2=NÃO | Token presente, perfil inválido → 403 |
| **C3** | D1=SIM → D2=SIM → D3=NÃO | Admin, campos ausentes → 400 |
| **C4** | D1=SIM → D2=SIM → D3=SIM → D4=NÃO | Admin, campos ok, data inválida → 400 |
| **C5** | D1=SIM → D2=SIM → D3=SIM → D4=SIM → D5=SIM | Admin, tudo ok, duplicado → 409 |
| **C6** | D1=SIM → D2=SIM → D3=SIM → D4=SIM → D5=NÃO | Admin, tudo ok, sem duplicata → 201 |

**Total de caminhos independentes: 6**

---

## Casos de Teste por Caminho

### CT01 — Caminho C1: Sem token
```json
Headers: (sem Authorization)
Body:
{
  "nome": "Ibuprofeno 400mg",
  "substancias": ["Ibuprofeno"],
  "dataCriacao": "10/05/1969",
  "descricao": "Anti-inflamatório.",
  "problemasTratados": ["Dor"],
  "informacoesRotulo": "Tomar com alimentos."
}
```
**Caminho percorrido:** D1=NÃO
**Resultado esperado:** `401 — TOKEN_AUSENTE`

---

### CT02 — Caminho C2: Token de usuário comum (não admin)
```json
Headers: Authorization: Bearer {token_usuario_comum}
Body:
{
  "nome": "Ibuprofeno 400mg",
  "substancias": ["Ibuprofeno"],
  "dataCriacao": "10/05/1969",
  "descricao": "Anti-inflamatório.",
  "problemasTratados": ["Dor"],
  "informacoesRotulo": "Tomar com alimentos."
}
```
**Caminho percorrido:** D1=SIM → D2=NÃO
**Resultado esperado:** `403 — ACESSO_NEGADO`

> Nota: No Med Info, todos os tokens são de administrador. Para simular este caminho, use um token com perfil diferente ou um token manipulado.

---

### CT03 — Caminho C3: Admin com campos ausentes
```json
Headers: Authorization: Bearer {token_admin}
Body:
{
  "nome": "Ibuprofeno 400mg"
}
```
**Caminho percorrido:** D1=SIM → D2=SIM → D3=NÃO
**Resultado esperado:** `400 — CAMPOS_OBRIGATORIOS`

---

### CT04 — Caminho C4: Admin, campos ok, data inválida
```json
Headers: Authorization: Bearer {token_admin}
Body:
{
  "nome": "Ibuprofeno 400mg",
  "substancias": ["Ibuprofeno"],
  "dataCriacao": "1969-05-10",
  "descricao": "Anti-inflamatório.",
  "problemasTratados": ["Dor"],
  "informacoesRotulo": "Tomar com alimentos."
}
```
**Caminho percorrido:** D1=SIM → D2=SIM → D3=SIM → D4=NÃO
**Resultado esperado:** `400 — DATA_INVALIDA`

---

### CT05 — Caminho C5: Admin, tudo ok, medicamento duplicado
```json
Headers: Authorization: Bearer {token_admin}
Body:
{
  "nome": "Paracetamol 500mg",
  "substancias": ["Paracetamol"],
  "dataCriacao": "01/01/1956",
  "descricao": "Analgésico.",
  "problemasTratados": ["Febre"],
  "informacoesRotulo": "1 comprimido a cada 6h."
}
```
**Caminho percorrido:** D1=SIM → D2=SIM → D3=SIM → D4=SIM → D5=SIM
**Resultado esperado:** `409 — MEDICAMENTO_DUPLICADO`

---

### CT06 — Caminho C6: Admin, tudo ok, cadastro com sucesso
```json
Headers: Authorization: Bearer {token_admin}
Body:
{
  "nome": "Ibuprofeno 400mg",
  "substancias": ["Ibuprofeno"],
  "dataCriacao": "10/05/1969",
  "descricao": "Anti-inflamatório não esteroidal.",
  "problemasTratados": ["Inflamação", "Dor", "Febre"],
  "informacoesRotulo": "Tomar com alimentos. Não exceder 3 comprimidos ao dia.",
  "tipoMedicamento": "genérico",
  "categoriaTerapeutica": "Anti-inflamatório"
}
```
**Caminho percorrido:** D1=SIM → D2=SIM → D3=SIM → D4=SIM → D5=NÃO
**Resultado esperado:** `201 — Medicamento cadastrado com sucesso`

---

## Implementação no Postman (Windows)

```
URL: http://localhost:3000/medicamentos
Método: POST
Header: Content-Type: application/json
Header: Authorization: Bearer {token}
```

### Como obter o token no Windows
```
1. Abrir Postman
2. Criar requisição POST: http://localhost:3000/auth/login
3. Body: { "email": "admin@medinfo.com", "senha": "Admin@123" }
4. Executar e copiar o valor de dados.token
5. Usar no header Authorization: Bearer {token copiado}
```

---

## Métricas de Cobertura

| Métrica | Valor |
|---------|-------|
| Total de nós | 8 |
| Total de arestas | 10 |
| Total de caminhos independentes | 6 |
| Casos de teste gerados | 6 |
| Cobertura de caminhos | 100% |

## Resumo dos Resultados

| CT | Caminho | Status Esperado | Decisões Percorridas |
|----|---------|-----------------|---------------------|
| CT01 | C1 | 401 | D1=NÃO |
| CT02 | C2 | 403 | D1=SIM, D2=NÃO |
| CT03 | C3 | 400 | D1=SIM, D2=SIM, D3=NÃO |
| CT04 | C4 | 400 | D1=SIM, D2=SIM, D3=SIM, D4=NÃO |
| CT05 | C5 | 409 | D1=SIM, D2=SIM, D3=SIM, D4=SIM, D5=SIM |
| CT06 | C6 | 201 | D1=SIM, D2=SIM, D3=SIM, D4=SIM, D5=NÃO |

## Conclusão
A Cobertura de Caminhos aplicada ao endpoint `POST /medicamentos` identificou **6 caminhos independentes**
de execução, exigindo 6 casos de teste para atingir 100% de cobertura.
Cada decisão do código foi exercitada em ambas as direções (SIM e NÃO),
garantindo que nenhum caminho de erro permaneça não testado.
