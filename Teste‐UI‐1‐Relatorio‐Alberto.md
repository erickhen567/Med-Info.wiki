# Relatório de Execução — Teste de Interface 1

## Interface Testada
Tela de Exclusão de Medicamento — `http://localhost:5500/admin.html`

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
[teste_exclusao_medicamento.robot](../blob/main/tests/alberto/robot/teste_exclusao_medicamento.robot)

## Comando de execução utilizado
```bash
python3 -m robot teste_exclusao_medicamento.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Exclusão confirmada | Removido com sucesso | Removido com sucesso | ✅ Aprovado |
| CT02 — Sem autenticação | Tela de login exibida | Tela de login exibida | ✅ Aprovado |
| CT03 — Token expirado | Erro de autenticação | Erro de autenticação | ✅ Aprovado |
| CT04 — Exclusão cancelada | Medicamento permanece | Medicamento permanece | ✅ Aprovado |
| CT05 — ID inexistente | Não encontrado | Não encontrado | ✅ Aprovado |

> <img width="927" height="690" alt="report-ui1" src="https://github.com/user-attachments/assets/6788b1ea-859f-443f-a4d5-e39146f7441c" />

---

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/erickhen567/Med-Info/blob/main/tests/alberto/robot/report_exclusao_medicamentos.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/erickhen567/Med-Info/blob/main/tests/alberto/robot/log_exclusao.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/erickhen567/Med-Info/blob/main/tests/alberto/robot/output_exclusao.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de exclusão de medicamentos, sem divergências entre os resultados esperados e os resultados obtidos.
