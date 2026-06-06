# CT-05 – Controle de Acesso Administrativo

**ID:** CT-05
**Técnica:** Tabela de Decisão
**Rastreabilidade:** Requisito R5 / Falha F4 e F6

## Objetivo

Validar que apenas usuários autenticados com perfil de administrador podem acessar funções de cadastro.

## Tabela de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
|-----------|:-------:|:-------:|:-------:|
| Usuário autenticado? | Sim | Sim | Não |
| Perfil é Administrador? | Sim | Não | — |
| **Ação: Permitir Acesso?** | **Sim** | **Não** | **Não** |

## Casos de Teste

### CT-05A — Regra 1: Admin autenticado
**Resultado Esperado:** Acesso permitido — 201 Medicamento cadastrado com sucesso.

### CT-05B — Regra 2: Usuário comum autenticado
**Resultado Esperado:** Acesso negado — 403 Acesso restrito a administradores.

### CT-05C — Regra 3: Sem autenticação
**Resultado Esperado:** Acesso negado — 401 Token não fornecido.
