# Relatório de Execução — Teste de Interface 1

## Interface Testada
Tela de Busca de Medicamentos — `http://localhost:5500/index.html`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:5500/index.html |
| Data de execução | 27/05/2026 |

## Arquivo de teste
[teste_busca_medicamento.robot](../tests/robot/teste_busca_medicamento.robot)

## Comando de execução utilizado
```bash
robot teste_busca_medicamento.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Busca por nome completo | Exibe resultados | Exibe resultados | ✅ Aprovado |
| CT02 — Busca por nome parcial | Exibe resultados | Exibe resultados | ✅ Aprovado |
| CT03 — Nome inexistente | Mensagem de nenhum resultado | Mensagem de nenhum resultado | ✅ Aprovado |
| CT04 — Busca por substância | Exibe resultados | Exibe resultados | ✅ Aprovado |
| CT05 — Campo vazio | Mensagem de validação | Mensagem de validação | ✅ Aprovado |

![Report Busca](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/report-busca.png)

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/erickhen567/Med-Info/blob/main/tests/alana/report_busca.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/erickhen567/Med-Info/blob/main/tests/alana/log_busca.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/erickhen567/Med-Info/blob/main/tests/alana/output_busca.xml) |
---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de busca de medicamentos, sem divergências entre os resultados esperados e os resultados obtidos.
