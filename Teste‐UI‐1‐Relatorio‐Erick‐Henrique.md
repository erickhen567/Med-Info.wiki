# Relatório de Execução — Teste de Interface 1

## Interface Testada
Tela de Busca por Substância — `http://localhost:5500/index.html`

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
[teste_busca_substancia.robot](https://github.com/erickhen567/Med-Info/blob/main/tests/erick_henrique/robot/teste_busca_substancia.robot)

## Comando de execução utilizado
```bash
python3 -m robot teste_busca_substancia.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Substância completa | Exibe resultados | Exibe resultados | ✅ Aprovado |
| CT02 — Substância parcial | Exibe resultados | Exibe resultados | ✅ Aprovado |
| CT03 — Substância inexistente | Nenhum resultado | Nenhum resultado | ✅ Aprovado |
| CT04 — Múltiplos resultados | Múltiplos resultados | Múltiplos resultados | ✅ Aprovado |
| CT05 — Campo vazio | Mensagem de validação | Mensagem de validação | ✅ Aprovado |

> <img width="887" height="706" alt="report-ui1" src="https://github.com/user-attachments/assets/c662de92-364f-45bb-ab7e-42c0385c9fec" />

---

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/erickhen567/Med-Info/blob/main/tests/erick_henrique/robot/report_cadastro.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/erickhen567/Med-Info/blob/main/tests/erick_henrique/robot/log_busca_categoria.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/erickhen567/Med-Info/blob/main/tests/erick_henrique/robot/output_busca_substancia.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de busca por substância, sem divergências entre os resultados esperados e os resultados obtidos.
