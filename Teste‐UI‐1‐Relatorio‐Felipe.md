# Relatório de Execução — Teste de Interface 1

## Interface Testada
Tela de Cadastro de Medicamento — `http://localhost:5500/admin.html`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:5500/admin.html |
| Data de execução | 27/05/2026 |

## Arquivo de teste
[teste_cadastro_medicamento.robot](../blob/main/tests/felipe/robot/teste_cadastro_medicamento.robot)

## Comando de execução utilizado
```bash
python3 -m robot teste_cadastro_medicamento.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Dados válidos | Cadastrado com sucesso | Cadastrado com sucesso | ✅ Aprovado |
| CT02 — Nome vazio | Campos obrigatórios | Campos obrigatórios | ✅ Aprovado |
| CT03 — Data inválida | Data inválida | Data inválida | ✅ Aprovado |
| CT04 — Campos ausentes | Campos obrigatórios | Campos obrigatórios | ✅ Aprovado |
| CT05 — Duplicado | Medicamento duplicado | Medicamento duplicado | ✅ Aprovado |

<img width="873" height="721" alt="report-ui1" src="https://github.com/user-attachments/assets/bb823f3c-d5a0-46be-b71a-088146e4cbe4" />


---

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](../blob/main/tests/felipe/report_cadastro.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../blob/main/tests/felipe/log_cadastro.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../blob/main/tests/felipe/output_cadastro.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro de medicamentos, sem divergências entre os resultados esperados e os resultados obtidos.
