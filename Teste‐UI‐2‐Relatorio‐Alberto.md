# Relatório de Execução — Teste de Interface 2

## Interface Testada
Tela de Edição de Medicamento — `http://localhost:5500/admin.html`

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
[teste_edicao_medicamento.robot](https://github.com/erickhen567/Med-Info/blob/main/tests/alberto/robot/teste_edicao_medicamento.robot)

## Comando de execução utilizado
```bash
python3 -m robot teste_edicao_medicamento.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Edição válida | Atualizado com sucesso | Atualizado com sucesso | ✅ Aprovado |
| CT02 — Sem autenticação | Tela de login | Tela de login | ✅ Aprovado |
| CT03 — Data inválida | Data inválida | Data inválida | ✅ Aprovado |
| CT04 — ID inexistente | Não encontrado | Não encontrado | ✅ Aprovado |
| CT05 — Só descrição | Apenas descrição alterada | Apenas descrição alterada | ✅ Aprovado |

> <img width="885" height="688" alt="report-ui2" src="https://github.com/user-attachments/assets/0698da49-b1f1-4831-bddc-33d6e2f617ef" />

---

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/erickhen567/Med-Info/blob/main/tests/alberto/robot/report_edicao_medicamentos.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/erickhen567/Med-Info/blob/main/tests/alberto/robot/log_exclusao.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/erickhen567/Med-Info/blob/main/tests/alberto/robot/output_exclusao.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de edição de medicamentos, sem divergências entre os resultados esperados e os resultados obtidos.
