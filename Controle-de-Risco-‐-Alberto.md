Controle de Risco

**Aqui está o controle de risco estruturado conforme o modelo do link que você compartilhou, baseado em testes de software e análise FMEA. Ele organiza as ações de controle em casos de teste específicos para garantir qualidade e segurança no app de medicamentos.**

---

## 📋 Plano de Ações de Controle

### [AC-01] Teste de Busca por Nome
- **Descrição:** Buscar medicamento por nome exato e parcial.  
- **Objetivo:** Garantir que o sistema retorne corretamente os dados completos.  
- **Risco controlado:** Falha de busca (F1).

---

### [AC-02] Teste de Equivalência por Substância
- **Descrição:** Pesquisar por substância ativa e validar se aparecem todos os equivalentes (genéricos/similares).  
- **Risco controlado:** Falha de equivalência (F2).

---

### [AC-03] Validação de Campos Obrigatórios
- **Descrição:** Conferir se na tela de detalhes aparecem informações críticas (descrição, rótulo, posologia, problemas tratados).  
- **Risco controlado:** Falha de exibição (F3).

---

### [AC-04] Teste de Penetração – Autenticação
- **Descrição:** Tentar acessar funções administrativas com perfil comum ou sem login.  
- **Objetivo:** Bloquear acessos indevidos.  
- **Risco controlado:** Falha de segurança (F4).

---

### [AC-05] Teste de Unicidade de Cadastro
- **Descrição:** Tentar cadastrar medicamento já existente (nome + lote).  
- **Objetivo:** Evitar duplicidade.  
- **Risco controlado:** Falha de duplicidade (F5).

---

### [AC-06] Feedback de Busca Negativa
- **Descrição:** Inserir termos inexistentes e validar se aparece mensagem clara (“Nenhum resultado encontrado”).  
- **Risco controlado:** Falha de feedback (F6).

---

### [AC-07] Teste de Fronteira – Formato de Data
- **Descrição:** Inserir datas inválidas ou em formato incorreto.  
- **Objetivo:** Validar rejeição no front-end e back-end.  
- **Risco controlado:** Falha de validação (F7).

---

### [AC-08] Persistência de Auditoria (Logs)
- **Descrição:** Alterar registro e verificar se log registra data, hora e usuário responsável.  
- **Risco controlado:** Falha de rastreabilidade (F8).
