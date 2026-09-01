1. INTRODUÇÃO
No contexto contemporâneo da engenharia de software, onde ecossistemas digitais sustentam desde operações financeiras críticas até plataformas de entretenimento global, a Qualidade de Software deixou de ser um diferencial competitivo para se tornar um requisito fundamental de sobrevivência. Sistemas modernos exigem resiliência, corretude algorítmica, fluidez na experiência do usuário e robustez estrutural contra vulnerabilidades cibernéticas. Neste cenário, a disciplina de Qualidade e Teste de Software (QTS) consolida-se como a espinha dorsal do ciclo de vida de desenvolvimento, garantindo que o produto entregue atenda perfeitamente aos requisitos especificados e às expectativas implícitas dos usuários finais.
Este documento apresenta um estudo técnico sobre a fundamentação conceitual do Teste de Software, estabelecendo uma análise comparativa entre suas duas grandes vertentes: os Testes Funcionais e os Testes Não Funcionais. Ao longo desta pesquisa, são apresentados os objetivos, as características, as metodologias e as taxonomias de cada tipo de teste, culminando em dez estudos de caso práticos (cinco funcionais e cinco não funcionais), com fluxos de execução, critérios de aceite e parâmetros de validação.
Elaborado no âmbito do componente curricular de Qualidade e Teste de Software do 3°A MTEC em Desenvolvimento de Sistemas da ETEC Prof. Basilides de Godoy, sob orientação do Prof. Nilson Jose Alcides, este estudo visa preencher a lacuna entre a teoria acadêmica rigorosa e a prática diária no mercado de tecnologia, alinhando-se integralmente às normas ABNT e ao repositório público documentado via GitHub Wiki.
2. CONCEITO DE TESTE DE SOFTWARE
O teste de software é o processo sistemático, dinâmico e contínuo de verificação e validação de um sistema computacional ou componente, projetado para avaliar se o produto satisfaz os requisitos especificados e para identificar discrepâncias — conhecidas como falhas, defeitos ou bugs — entre o comportamento esperado e o comportamento real observado em execução.
Sob a ótica do International Software Testing Qualifications Board (ISTQB), testar não se resume apenas a 'executar testes para encontrar erros'. O teste de software é um processo abrangente do ciclo de vida que inclui planejamento, análise, modelagem, implementação, execução, relatórios de progresso e avaliação da qualidade do artefato de software. Ele atua como um mecanismo crítico de mitigações de riscos e prevenção de custos, embasado pela clássica Regra de Boehm: quanto mais tardiamente um defeito é descoberto na cadeia de desenvolvimento (por exemplo, em produção versus na fase de levantamento de requisitos), exponencialmente mais custosa torna-se a sua correção.
Fundamentalmente, o teste opera em duas frentes de avaliação complementares:
• Verificação ('O sistema está sendo construído corretamente?'): Avalia a conformidade das entregas com relação às especificações técnicas e modelos arquiteturais previamente definidos.
• Validação ('O sistema correto está sendo construído?'): Garante que a aplicação satisfaz de maneira real e eficaz as necessidades do usuário no seu ambiente operacional real.
3. TESTES FUNCIONAIS
3.1. O que são Testes Funcionais
Os Testes Funcionais são uma categoria de testes focada estritamente na verificação do comportamento externo do software em relação às suas especificações funcionais e regras de negócio. Essa abordagem foca no 'O QUE' o sistema faz. Em termos práticos, o testador submete dados de entrada específicos (inputs) ao sistema e analisa se a resposta gerada (outputs) e a alteração do estado interno coincidem com os resultados esperados, desconsiderando a arquitetura interna ou a eficiência computacional do código fonte.
3.2. Objetivo dos Testes Funcionais
O objetivo primário dos testes funcionais é assegurar que todos os recursos, fluxos de navegação, cálculos e processamentos de dados da aplicação operem em conformidade absoluta com os requisitos funcionais estabelecidos na documentação do projeto (como histórias de usuário, casos de uso ou especificações de requisitos). Seus objetivos secundários incluem a validação do tratamento de exceções, a integridade dos dados transitados e a garantia de que as alterações de código não introduziram regressões funcionais.
3.3. Principais Características
Dentre as características marcantes dos testes funcionais, destacam-se:
1. Abordagem Caixa-Preta (Black-Box): A modelagem dos testes é baseada na especificação do sistema, sem necessidade de acesso ao código-fonte ou detalhes de implementação interna.
2. Foco Orientado ao Negócio: Centra-se na perspectiva e nas necessidades operacionais do usuário final e do analista de negócios.
3. Validação de Entrada e Saída: Opera essencialmente no mapeamento entre conjunto de dados de entrada e seus respectivos outputs esperados.
4. Execução Manual ou Automatizada: Podem ser executados manualmente por analistas de QA ou automatizados por meio de frameworks como Selenium, Cypress, Playwright e JUnit.
3.4. Tipos de Testes Funcionais Utilizados
No espectro dos testes funcionais, utilizam-se diversas modalidades estratégicas ao longo do ciclo de vida:
• Teste Unitário: Validação da menor unidade testável do código (função ou método) de forma isolada.
• Teste de Integração: Validação das interfaces e da comunicação entre múltiplos módulos ou serviços integrados.
• Teste de Sistema: Avaliação do sistema completo e integrado para verificar o cumprimento de todos os requisitos de ponta a ponta.
• Teste de Regressão: Reexecução de testes anteriores para garantir que modificações, melhorias ou correções de bugs não danificaram funcionalidades existentes que estavam estáveis.
• Teste de Aceitação (UAT): Validação final conduzida pelos usuários finais ou clientes para aprovação de implantação em produção.
3.5. Exemplos Práticos de Testes Funcionais (5 Cenários)
Exemplo 1 — Validação de Autenticação com Credenciais Inválidas:
Cenário: Tentativa de autenticação de usuário em plataforma web com senha incorreta.
• Entrada: E-mail 'usuario.teste@email.com' e Senha 'SenhaIncorreta123!'.
• Procedimento: Acessar a página de Login, preencher os campos com os dados informados e clicar no botão 'Entrar'.
• Comportamento Esperado: O sistema deve recusar o acesso, manter o usuário na tela de login, exibir uma mensagem clara em vermelho 'E-mail ou senha inválidos' e incrementar o contador de tentativas incorretas.
• Critério de Aceite: Nenhuma sessão JWT deve ser gerada e o token de autenticação não deve ser armazenado no LocalStorage.
Exemplo 2 — Processamento de Regra de Negócio para Cupom Expirado:
Cenário: Processamento de checkout de e-commerce aplicando cupom de desconto expirado.
• Entrada: Carrinho de compras com valor total de R$ 200,00 e código de cupom 'SUMMER2025' (com data de validade ultrapassada).
• Procedimento: Inserir o código no campo 'Cupom de Desconto' e acionar o botão 'Aplicar'.
• Comportamento Esperado: O sistema deve recalcular ou manter o valor total em R$ 200,00, sem aplicar abatimento, exibindo a notificação de erro 'O cupom informado está expirado'.
• Critério de Aceite: O valor final da fatura deve permanecer inalterado e o cupom não deve ser registrado no pedido.
Exemplo 3 — Validação de Campos Obrigatórios em Formulário de Cadastro:
Cenário: Cadastro de novo usuário em sistema bancário sem o preenchimento do campo obrigatório CPF.
• Entrada: Formulário preenchido com Nome, Data de Nascimento e Endereço, deixando o campo 'CPF' em branco.
• Procedimento: Submeter o formulário clicando em 'Finalizar Cadastro'.
• Comportamento Esperado: O envio do formulário deve ser bloqueado, destacando visualmente a caixa do campo CPF e exibindo a mensagem explicativa 'O campo CPF é obrigatório para prosseguir'.
• Critério de Aceite: Nenhuma requisição POST de inserção deve ser concluída no banco de dados e o foco deve ser movido para o campo pendente.
Exemplo 4 — Teste de Limite de Transferência Financeira (PIX):
Cenário: Transferência bancária via PIX excedendo o limite diário estabelecido para o perfil do cliente.
• Entrada: Conta com limite diário de PIX fixado em R$ 1.000,00; tentativa de envio de R$ 1.500,00 no mesmo dia.
• Procedimento: Digitar a chave PIX de destino, informar o valor de R$ 1.500,00 e confirmar com a senha transacional.
• Comportamento Esperado: A transação deve ser interceptada e bloqueada, apresentando o alerta 'Transação não autorizada: o valor excede seu limite diário disponível de R$ 1.000,00'.
• Critério de Aceite: O saldo da conta origem deve permanecer totalmente intacto e o registro do bloqueio deve ser logado como tentativa excedida.
Exemplo 5 — Validação de Regra de Estoque Insuficiente:
Cenário: Inserção de produto no carrinho de compras com quantidade superior ao estoque físico disponível.
• Entrada: Produto com saldo em estoque de apenas 3 unidades; solicitação de adição de 10 unidades.
• Procedimento: Na página do produto, selecionar a quantidade '10' e clicar em 'Adicionar ao Carrinho'.
• Comportamento Esperado: O sistema deve recusar a operação e exibir o aviso 'Quantidade indisponível em estoque. Estoque atual: 3 unidades'.
• Critério de Aceite: A quantidade adicionada ao carrinho deve ser ajustada para zero ou no máximo limitada ao estoque máximo de 3 unidades, sem permitir overselling.
4. TESTES NÃO FUNCIONAIS
4.1. O que são Testes Não Funcionais
Os Testes Não Funcionais correspondem à categoria de testes focada em avaliar a qualidade de execução, o desempenho estrutural e a experiência operacional da aplicação sob diferentes condições contextuais. Se os testes funcionais avaliam 'O QUE' o sistema faz, os testes não funcionais analisam 'COMO' o sistema faz. Esta análise aborda atributos de qualidade fundamentais como tempo de resposta, estabilidade sob carga, resiliência contra ataques, facilidade de navegação e portabilidade entre diferentes ambientes.
4.2. Objetivo dos Testes Não Funcionais
O objetivo primário dos testes não funcionais é mitigar os riscos associados à degradação do sistema em ambiente real de produção. Eles buscam quantificar e otimizar a eficiência da arquitetura do software, assegurando alta disponibilidade, tempos de resposta satisfatórios, proteção de dados confidenciais, conformidade com legislações (como a LGPD) e uma experiência agradável e inclusiva para todos os perfis de usuários.
4.3. Principais Características
As características centrais dos testes não funcionais englobam:
1. Abordagem Holística e Métricas Quantitativas: Mede variáveis mensuráveis como tempo de latência (ms), vazão (throughput em TPS), uso de CPU/Memória (%) e taxa de erros (%).
2. Dependência de Ferramentas Especializadas: Exigem o suporte de softwares avançados para simulação de carga, análise de vulnerabilidades e inspeção de recursos (ex: JMeter, K6, OWASP ZAP, SonarQube).
3. Foco em Arquitetura e Infraestrutura: Avaliam não apenas o código fonte, mas também a capacidade dos servidores, bancos de dados, redes e balanceadores de carga.
4.4. Principais Categorias
A norma ISO/IEC 25010 e a prática de mercado dividem os testes não funcionais em diversas categorias essenciais:
• Desempenho: Avalia a velocidade, o tempo de resposta e a estabilidade da aplicação em cenários operacionais típicos ou de estresse.
• Segurança: Verifica se as informações e os ativos digitais do sistema estão protegidos contra acessos não autorizados, vazamento de dados e ataques cibernéticos.
• Usabilidade: Examina o grau de facilidade, intuição e satisfação com que os usuários conseguem interagir e atingir seus objetivos no sistema.
• Compatibilidade: Garante que a aplicação funcione perfeitamente em múltiplos sistemas operacionais, navegadores, dispositivos móveis e resoluções de tela.
• Confiabilidade: Avalia a capacidade do sistema em manter um nível de desempenho especificado durante um determinado período de tempo sem falhas e sua capacidade de recuperação após sinistros.
• Escalabilidade: Mede a capacidade da aplicação em expandir ou reduzir sua capacidade computacional e atender a um crescimento exponencial de usuários ou volumes de dados sem perder qualidade.
4.5. Exemplos Práticos de Testes Não Funcionais (5 Cenários)
Exemplo 1 — Teste de Desempenho e Carga em Pico de Tráfego:
Categoria: Desempenho / Carga.
• Cenário: Simulação de acessos concorrentes em portal de e-commerce durante evento de Black Friday.
• Ferramenta/Método: Script de teste com Apache JMeter simulando 10.000 usuários simultâneos acessando a Home e executando pesquisas durante 15 minutos.
• Comportamento Esperado: O tempo médio de resposta das páginas deve permanecer abaixo de 2 segundos, a utilização de CPU dos servidores não deve exceder 80% e a taxa de falhas (HTTP 5xx) deve ser inferior a 0,1%.
• Métricas Aceitas: Latência p95 < 2,5s; vazão constante de pelo menos 1.200 requisições por segundo.
Exemplo 2 — Teste de Segurança contra SQL Injection:
Categoria: Segurança / Injeção de Código.
• Cenário: Verificação de vulnerabilidades a ataques de SQL Injection no formulário de busca de produtos.
• Ferramenta/Método: Submissão do payload de teste "' OR '1'='1" no campo de busca de texto via OWASP ZAP.
• Comportamento Esperado: O sistema deve tratar e sanitizar adequadamente os caracteres especiais de entrada utilizando Prepared Statements (queries parametrizadas), sem retornar erros brutos de banco de dados ou expor registros não autorizados.
• Métricas Aceitas: O resultado da busca deve retornar lista vazia ou tratar como texto literal, com resposta HTTP status 200 seguro e sem rastros de stacktrace.
Exemplo 3 — Teste de Usabilidade e Acessibilidade (WCAG):
Categoria: Usabilidade e Acessibilidade Web.
• Cenário: Avaliação de conformidade com as diretrizes de acessibilidade WCAG 2.1 nível AA no portal governamental.
• Ferramenta/Método: Inspeção com a ferramenta Lighthouse/Axe e navegação assistida por leitor de tela (NVDA) utilizando apenas o teclado (tecla Tab).
• Comportamento Esperado: Todos os elementos interativos devem possuir foco visível e ordem lógica de tabulação; todas as imagens informativas devem possuir atributos 'alt' descritivos e o contraste de cor entre texto e fundo deve atender à razão mínima de 4.5:1.
• Métricas Aceitas: Pontuação de Acessibilidade no Lighthouse superior a 95/100 e navegação 100% funcional sem o uso de mouse.
Exemplo 4 — Teste de Compatibilidade Cross-Browser:
Categoria: Compatibilidade Cross-Browser e Responsividade.
• Cenário: Validação do layout e da funcionalidade de um Dashboard Analítico em múltiplos navegadores e dispositivos.
• Ferramenta/Método: Execução de testes de regressão visual automatizados via BrowserStack testando nos navegadores Google Chrome (Windows), Safari (macOS), Firefox (Linux) e no dispositivo móvel iPhone 14 (iOS).
• Comportamento Esperado: A interface gráfica deve se adaptar responsivamente, mantendo o alinhamento correto das tabelas, menus e gráficos, sem quebras de layout, sobreposição de elementos ou perda de usabilidade em telas menores que 768px.
• Métricas Aceitas: Divergência crítica de layout nula (Visual Regression Threshold < 1%) e funcionalidade totalmente preservada em todos os navegadores alvos.
Exemplo 5 — Teste de Escalabilidade e Auto-Scaling em Nuvem:
Categoria: Escalabilidade e Elasticidade de Infraestrutura.
• Cenário: Avaliação da capacidade de escalonamento automático (Auto-scaling) da infraestrutura em nuvem diante de picos repentinos de carga.
• Ferramenta/Método: Aumento abrupto da carga de trabalho simulada de 500 para 8.000 usuários concorrentes em menos de 3 minutos via K6/AWS CloudWatch.
• Comportamento Esperado: Os acionadores de auto-scaling do cluster Kubernetes / AWS EC2 devem detectar a subida de uso de CPU (>75%) e provisionar novas instâncias/pods em menos de 120 segundos, mantendo a disponibilidade da aplicação.
• Métricas Aceitas: Nenhuma queda de serviço (Zero Downtime) e estabilização automática da latência em parâmetros pré-definidos após o spin-up dos nós.

5. CONCLUSÃO
A partir da sólida investigação teórica e prática desenvolvida nesta pesquisa, evidencia-se que os Testes Funcionais e os Testes Não Funcionais não constituem disciplinas isoladas ou concorrentes, mas sim dois pilares indivisíveis da garantia de qualidade no desenvolvimento de software moderno.
Um sistema perfeitamente funcional que atenda a todas as regras de negócio, porém apresente tempos de resposta lentos, interface confusa ou falhas críticas de segurança, fracassará inescapavelmente no mercado. Da mesma forma, uma arquitetura de altíssimo desempenho e blindada contra invasões torna-se inútil se os cálculos de negócio estiverem incorretos ou se os dados cadastrais forem corrompidos.
Portanto, a implementação equilibrada, automatizada e contínua de ambas as modalidades de testes — integrada às esteiras modernas de CI/CD (Integração Contínua e Entrega Contínua) — consolida-se como a única estratégia eficaz para assegurar a entrega de soluções de software robustas, seguras, escaláveis e verdadeiramente centradas na satisfação do usuário final.
6. REFERÊNCIAS BIBLIOGRÁFICAS E GITHUB WIKI
Abaixo estão listadas as referências técnicas e acadêmicas utilizadas na fundamentação deste documento, acompanhadas do link oficial do GitHub Wiki onde toda a documentação complementar e scripts de apoio estão mantidos:
• INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD (ISTQB). Certified Tester Foundation Level (CTFL) Syllabus v4.0. ISTQB, 2023.
• ISO/IEC/IEEE 25010:2011. Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — System and software quality models. ISO, 2011.
• PRESSMAN, Roger S.; MAXIM, Bruce R. Engenharia de Software: uma abordagem profissional. 8. ed. Porto Alegre: AMGH, 2016.
• SOMMERVILLE, Ian. Engenharia de Software. 10. ed. São Paulo: Pearson Education do Brasil, 2019
