# Relatório de Execução — Teste de Interface 2

## Interface Testada
Fluxo Completo de Navegação — `http://localhost:5500/index.html`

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
[[teste_fluxo_navegacao.robot](../blob/main/tests/ericklopes/robot/teste_fluxo_navegacao.robot)](https://github.com/erickhen567/Med-Info/blob/49b7b360b63342f3ce010177f6d7d1430a90c62f/tests/erick_lopes/robot/teste_fluxo_navegacao.robot)

## Comando de execução utilizado
```bash
python3 -m robot teste_fluxo_navegacao.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Fluxo completo | Todos os passos OK | Todos os passos OK | ✅ Aprovado |
| CT02 — Sem resultado | Mensagem de vazio | Mensagem de vazio | ✅ Aprovado |
| CT03 — Modal aberto | Modal visível | Modal visível | ✅ Aprovado |
| CT04 — Campos obrigatórios | Todos os campos visíveis | Todos os campos visíveis | ✅ Aprovado |
| CT05 — Buscas consecutivas | Dados corretos | Dados corretos | ✅ Aprovado |

<img width="890" height="668" alt="report-ui2" src="https://github.com/user-attachments/assets/25fef0b8-b0c1-4fce-8fb7-842fecdccf04" />

---

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [[Abrir report.html](../blob/main/tests/ericklopes/report_navegacao.html)](https://github.com/erickhen567/Med-Info/blob/5ba2c8b1dd97d558dce96163068a98e73baf8e21/tests/erick_lopes/robot/report-ui2.html) |
| log.html | Log detalhado da execução | [[Abrir log.html](../blob/main/tests/ericklopes/log_navegacao.html)](https://github.com/erickhen567/Med-Info/blob/5ba2c8b1dd97d558dce96163068a98e73baf8e21/tests/erick_lopes/robot/log_navegacao.html) |
| output.xml | Resultado bruto da execução | [[Abrir output.xml](../blob/main/tests/ericklopes/output_navegacao.xml)](https://github.com/erickhen567/Med-Info/blob/5ba2c8b1dd97d558dce96163068a98e73baf8e21/tests/erick_lopes/robot/output_navegacao.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado do fluxo completo de navegação, sem divergências entre os resultados esperados e os resultados obtidos.
