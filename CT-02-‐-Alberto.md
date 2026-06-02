1. Dados do Caso
<img width="362" height="305" alt="image" src="https://github.com/user-attachments/assets/264c2396-f849-4555-a2a4-b3f76399e3b9" />

2. Propósito
Confirmar que um usuário consegue adicionar um produto disponível ao carrinho de compras e que o item aparece corretamente na lista com quantidade = 1 e preço atualizado.

3. Condições Previas
Antes de iniciar o teste, garantir:

Usuário está logado no sistema

Produto existe no catálogo com estoque > 0

Produto ID: PROD-001 (ex: "Camiseta Azul" - R$ 49,90)

Carrinho está vazio inicialmente

Sistema e catálogo estão operacionais

4. Informações de Entrada
<img width="725" height="186" alt="image" src="https://github.com/user-attachments/assets/c56aafdd-82fb-4efc-9d74-19cf8098eae0" />

Classes de Equivalência Identificadas
Para o campo "Produto":
<img width="719" height="143" alt="image" src="https://github.com/user-attachments/assets/f15e7f94-6b7b-4884-84b0-f3d1aee9a9a3" />

Para o campo "Quantidade":
<img width="727" height="110" alt="image" src="https://github.com/user-attachments/assets/35f759e1-708d-4587-a227-e398930b6155" />

5. Procedimento de Teste
<img width="719" height="331" alt="image" src="https://github.com/user-attachments/assets/5e855d7b-5953-481f-ba35-e540ca7be881" />

6. Comportamento Esperado
Após executar os passos, o sistema deve:
<img width="716" height="302" alt="image" src="https://github.com/user-attachments/assets/93718ed9-3824-4a66-ab4f-ab37706a409d" />

Valores Esperados
<img width="715" height="192" alt="image" src="https://github.com/user-attachments/assets/901a10c5-0a9b-41fc-b5e3-682fc33042ef" />

7. Execução Real (Preencher após teste)
<img width="721" height="226" alt="image" src="https://github.com/user-attachments/assets/2f1b16e8-44f6-4449-9009-67e38afc1889" />

Se falhou, descreva o problema:
_______________________________________________________
_______________________________________________________

8. Validação
<img width="714" height="261" alt="image" src="https://github.com/user-attachments/assets/febf14f7-62fc-47d4-adf7-58f2cf2a801c" />
Critério de aprovação: Todos os 6 itens devem ser ✓

9. Fundamentação da Técnica
Partição de Equivalência
Conceito: Agrupar entradas que devem ser tratadas da mesma forma pelo sistema. Em vez de testar todos os produtos possíveis, testamos um representante de cada classe.

Aplicação neste caso:
Todos os produtos do sistema
         │
         ├──────────────────────┬────────────────────┐
         ▼                      ▼                    ▼
   ┌──────────┐          ┌──────────┐        ┌──────────┐
   │ PRODUTO  │          │ PRODUTO  │        │ PRODUTO  │
   │ EM ESTOQUE│         │ FORA DE  │        │ NÃO      │
   │ ✓        │          │ ESTOQUE  │        │EXISTENTE │
   │          │          │ ✗        │        │ ✗        │
   │TESTADO:A │          │(outro    │        │(outro    │
   │ CT-A-002 │          │ caso)    │        │ caso)    │
   └──────────┘          └──────────┘        └──────────┘
Vantagens usadas aqui:

Reduz testes de ~1000 produtos para 1 teste por classe

Garante cobertura do comportamento principal

Foco no cenário de aceite (usuário consegue comprar)

10. Ligação com Análise de Risco (FMEA)
<img width="728" height="373" alt="image" src="https://github.com/user-attachments/assets/bef737af-36d7-4193-81ea-77bcd45aff7f" />

Rastreabilidade:
Requisito R-CARR-01 → FMEA (RPN=72) → CT-A-002-PE → Execução
11. Evidências Requeridas
Anexar ao final do teste:

Foto da tela do produto antes de adicionar

Foto da notificação de sucesso

Foto do carrinho com o item listado

Capture do badge "1" no ícone do carrinho

12. Testes Relacionados
<img width="730" height="190" alt="image" src="https://github.com/user-attachments/assets/10e7358a-d988-4561-b97d-1dc0d29668e9" />

13. Histórico
<img width="727" height="72" alt="image" src="https://github.com/user-attachments/assets/36b7227f-75d6-479a-b404-689cb0d5bff2" />

Aprovado por: _ Data: //

Status: ☑️ Pronto para execução ☐ Em andamento ☐ Concluído






