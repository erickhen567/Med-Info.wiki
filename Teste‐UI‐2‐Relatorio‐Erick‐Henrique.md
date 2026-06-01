# Relatório de Execução — Teste de Interface 2

## Interface Testada
Tela de Busca por Categoria Terapêutica — `http://localhost:5500/index.html`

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
[teste_busca_categoria.robot](https://github.com/erickhen567/Med-Info/blob/main/tests/erick_henrique/robot/teste_busca_categoria.robot)

## Comando de execução utilizado
```bash
python3 -m robot teste_busca_categoria.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Categoria existente | Exibe resultados | Exibe resultados | ✅ Aprovado |
| CT02 — Categoria parcial | Exibe resultados | Exibe resultados | ✅ Aprovado |
| CT03 — Categoria inexistente | Nenhum resultado | Nenhum resultado | ✅ Aprovado |
| CT04 — Campo vazio | Mensagem de validação | Mensagem de validação | ✅ Aprovado |
| CT05 — Múltiplos resultados | Múltiplos resultados | Múltiplos resultados | ✅ Aprovado |

> <img width="1600" height="1231" alt="report-ui2" src="https://github.com/user-attachments/assets/21db6aaa-d2fb-4211-a299-0e370655a483" />

---

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/erickhen567/Med-Info/blob/main/tests/erick_henrique/robot/report_detalhes.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/erickhen567/Med-Info/blob/main/tests/erick_henrique/robot/log_busca_categoria.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/erickhen567/Med-Info/blob/main/tests/erick_henrique/robot/output_busca_categoria.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de busca por categoria terapêutica, sem divergências entre os resultados esperados e os resultados obtidos.
