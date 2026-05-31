# Relatório de Execução — Teste de Interface 2

## Interface Testada
Tela de Visualização de Detalhes do Medicamento — `http://localhost:5500/index.html`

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
[teste_detalhes_medicamento.robot](../blob/main/tests/felipe/robot/teste_detalhes_medicamento.robot)

## Comando de execução utilizado
```bash
python3 -m robot teste_detalhes_medicamento.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Busca e visualização | Modal com detalhes exibido | Modal com detalhes exibido | ✅ Aprovado |
| CT02 — Busca sem resultado | Mensagem de nenhum resultado | Mensagem de nenhum resultado | ✅ Aprovado |
| CT03 — Substâncias no modal | Campo substâncias preenchido | Campo substâncias preenchido | ✅ Aprovado |
| CT04 — Problemas tratados | Campo problemas preenchido | Campo problemas preenchido | ✅ Aprovado |
| CT05 — Fechar modal | Modal fechado | Modal fechado | ✅ Aprovado |

<img width="879" height="677" alt="report-ui2" src="https://github.com/user-attachments/assets/e2d90419-deac-4899-89ba-8b1cd811e9ba" />


---

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](../blob/main/tests/felipe/report_detalhes.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../blob/main/tests/felipe/log_detalhes.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../blob/main/tests/felipe/output_detalhes.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de visualização de detalhes de medicamentos, sem divergências entre os resultados esperados e os resultados obtidos.
