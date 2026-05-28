# Relatório de Execução — Teste de Interface 2

## Interface Testada
Tela de Login do Administrador — `http://localhost:5500/admin.html`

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
[teste_login_admin.robot](../tests/robot/teste_login_admin.robot)

## Comando de execução utilizado
```bash
robot teste_login_admin.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT01 — Credenciais válidas | Painel admin exibido | Painel admin exibido | ✅ Aprovado |
| CT02 — Email inválido | Email inválido | Email inválido | ✅ Aprovado |
| CT03 — Senha incorreta | Credenciais inválidas | Credenciais inválidas | ✅ Aprovado |
| CT04 — Campos vazios | Preencha email e senha | Preencha email e senha | ✅ Aprovado |
| CT05 — Email inexistente | Credenciais inválidas | Credenciais inválidas | ✅ Aprovado |

![Report Login](https://raw.githubusercontent.com/erickhen567/Med-Info/main/tests/alana/evidencias/report-login.png)

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/erickhen567/Med-Info/blob/main/tests/alana/report_login.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/erickhen567/Med-Info/blob/main/tests/alana/log_login.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/erickhen567/Med-Info/blob/main/tests/alana/output_login.xml) |
---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login do administrador, sem divergências entre os resultados esperados e os resultados obtidos.
