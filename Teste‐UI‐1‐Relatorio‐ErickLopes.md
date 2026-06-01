# Relatório de Execução — Teste de Interface 1

## Interface Testada
Tela de Listagem Geral de Medicamentos — `http://localhost:5500/index.html`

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

[[teste_listagem_medicamentos.robot](../blob/main/tests/ericklopes/robot/teste_listagem_medicamentos.robot)](https://github.com/erickhen567/Med-Info/blob/49b7b360b63342f3ce010177f6d7d1430a90c62f/tests/erick_lopes/robot/teste_listagem_medicamentos.robot)

## Comando de execução utilizado
```bash
python3 -m robot teste_listagem_medicamentos.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Listagem completa | Múltiplos resultados | Múltiplos resultados | ✅ Aprovado |
| CT02 — 1 caractere | Lista com resultados | Lista com resultados | ✅ Aprovado |
| CT03 — Nome exato | 1 resultado | 1 resultado | ✅ Aprovado |
| CT04 — Campo vazio | Mensagem de validação | Mensagem de validação | ✅ Aprovado |
| CT05 — Troca de tipo | Placeholder atualizado | Placeholder atualizado | ✅ Aprovado |

<img width="882" height="694" alt="report-ui1" src="https://github.com/user-attachments/assets/5638af3b-190b-4d81-8f25-27c371747583" />


---

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [report-ui1.html ](https://github.com/erickhen567/Med-Info/blob/5ba2c8b1dd97d558dce96163068a98e73baf8e21/tests/erick_lopes/robot/report-ui1.html)|
| log.html | Log detalhado da execução | [log_listagem.html ](https://github.com/erickhen567/Med-Info/blob/5ba2c8b1dd97d558dce96163068a98e73baf8e21/tests/erick_lopes/robot/log_listagem.html)|
| output.xml | Resultado bruto da execução |[output_listagem.xml](https://github.com/erickhen567/Med-Info/blob/5ba2c8b1dd97d558dce96163068a98e73baf8e21/tests/erick_lopes/robot/output_listagem.xml)|

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de listagem de medicamentos, sem divergências entre os resultados esperados e os resultados obtidos.
