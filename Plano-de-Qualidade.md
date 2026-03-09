Para garantir que o nosso sistema de consulta de remédios não seja apenas "mais um software", mas sim uma ferramenta confiável para quem precisa de informação de saúde, estruturamos este plano com base na ISO/IEC 25010. O foco aqui é o equilíbrio entre o que o usuário vê (facilidade de uso) e o que acontece nos bastidores (segurança e performance).

1. O que vamos priorizar (Atributos de Qualidade)
Escolhemos quatro pilares que fazem sentido para a realidade deste projeto:

Funcionalidade (O básico bem feito): Não adianta o sistema ser bonito se a informação do remédio estiver incompleta. Nossa meta é que 100% das funcionalidades de busca e cadastro (RF1 a RF10) funcionem exatamente como planejado nos testes de aceitação.

Performance (Rapidez na resposta): Quem procura um remédio geralmente tem pressa. Por isso, o critério é que qualquer pesquisa no banco de dados seja resolvida em menos de 2 segundos.

Segurança (Blindagem dos dados): Como temos perfis de Administrador e Usuário Comum, a integridade é sagrada. O índice aqui é zero tolerância: ninguém sem login pode conseguir editar ou apagar um medicamento.

Usabilidade (Simplicidade): O sistema deve ser tão direto que um usuário novo consiga achar o que precisa em menos de 45 segundos, sem precisar ler um manual.

2. Como vamos validar tudo isso?
Para saber se atingimos esses índices, não vamos apenas "testar por cima". Vamos usar métodos claros:

Métricas que vamos acompanhar
Taxa de Sucesso: A porcentagem de casos de teste que passaram de primeira.

Tempo de Resposta: Cronometrar o delay entre o clique na busca e o resultado na tela.

Rastreabilidade de Alterações: Verificar se cada edição de remédio gerou um log correto, para sabermos quem mudou o quê.

Ferramentas na prática
Para o nosso ambiente desktop (Windows 10+), faremos uma mistura de testes manuais (focados na experiência do usuário) e automação básica com Selenium ou Cypress para as tarefas repetitivas, como o login e a busca por substâncias.

3. Realidade Acadêmica vs. Cenário Profissional
No contexto desta disciplina, conseguimos validar bem a lógica e a interface. Porém, em um cenário de mercado (um sistema do SUS, por exemplo), precisaríamos ir além:

Testes de Estresse: Usaríamos ferramentas como o JMeter para simular milhares de pessoas acessando ao mesmo tempo. Aqui no projeto, testamos apenas o fluxo individual, mas no mundo real, o servidor precisaria aguentar um "pico" de acessos sem cair.

Pentests (Segurança Ofensiva): Em um ambiente profissional, contrataríamos especialistas para tentar "invadir" o sistema, garantindo que as regras de acesso (RN12) sejam impossíveis de quebrar.

Auditorias de Acessibilidade: Usaríamos leitores de tela profissionais para garantir que cidadãos com deficiência visual consigam consultar os rótulos dos medicamentos com total autonomia.