# P3 Marcos de produção

Alvo: Domínio. Precisa antes: P1. Detalhado em 06/12/2026.

## Escopo

P3 trata da sequência de portões pela qual um jogo passa da ideia à versão final: conceito, protótipo, vertical slice (ou first playable), alpha, beta, release candidate e gold, com o que cada marco tem de conter, quem o aceita, como se escreve o critério de aceitação e o que acontece quando o marco não é cumprido. O nó cobre o porquê do modelo em fases (o custo de mudar uma decisão cresce quando a produção de conteúdo começa), as definições concorrentes de cada marco e a escolha de uma delas para o próprio projeto, o documento de marcos com teste de aceitação e avaliação de risco, a revisão de marco, a ligação entre marco e dinheiro num contrato com publisher, e a adaptação de tudo isso a um estúdio pequeno sem publisher, que precisa inventar os próprios portões e os próprios prazos externos.

A fronteira com os vizinhos fica assim. P1 é dono da estimativa, do cronograma, do erro da estimativa e da decisão de cortar escopo contra uma data; P3 usa o cronograma como dado e fica com a definição do que cada data entrega e de como se verifica. P2 é dono do sprint, do backlog e das cerimônias; aqui o sprint aparece só como o intervalo entre dois marcos. P4 é dono do QA, do bug tracking como processo, do polimento e do postmortem; P3 fica com os critérios de bug e de polimento que um marco exige para ser aceito. I3 é dono do ciclo de protótipo e playtest de design; M2 é dono do playtest formal como instrumento de pesquisa; P3 só marca em que portão cada tipo de teste acontece. V2 é dono do calendário de lançamento, das revisões da loja e da data; P3 entrega a ele o build gold e a data em que cada marco fica pronto. U4 e U5 são donos do financiamento e do contrato; P3 fica com o mecanismo marco-aceitação-pagamento como parte do processo de produção. H3 e A6 são donos de branch, build e automação; aqui entram só o code freeze e o build que roda numa máquina que não é a sua como condição de aceitação.

O alvo é Domínio. Na prática, o dono do plano precisa conseguir: escrever do zero o plano de marcos de um jogo de cerca de quatro meses (o R4 da árvore), com, para cada marco, entregáveis, teste de aceitação verificável por terceiros, riscos e responsáveis; justificar por que adotou uma definição de alpha e não outra; levar o jogo pelos portões e, em cada revisão, decidir entre seguir, cortar ou parar com base no critério escrito, não no humor do momento; reconhecer quando um vertical slice ou um alpha está sendo declarado sem cumprir o critério; e adaptar o modelo para quem não tem publisher (portões próprios, eventos externos como prazo, Playtest ou Early Access como beta público). Prazos, limites e regras de loja citados aqui valem na data da conferência, 06/12/2026.

## Tópicos

### Unidade 1: Por que existem fases e portões

- **Pré-produção e produção são trabalhos diferentes.** Na formulação de Cerny, a pré-produção é a fase de "capturar o raio": não se faz um jogo, faz-se um design de jogo, por protótipos sucessivos que vão virando fases; a produção é construir o jogo. O que tem de sair resolvido da pré-produção são os 3 C (character, camera, control), o visual, a tecnologia-chave e o design. [F13]
- **O custo de mudança muda de ordem na produção.** Keith mostra o mecanismo: na produção se fabricam milhares de assets que dependem de valores descobertos antes; mudar a altura do pulo de um platformer obriga a refazer centenas de bordas e barreiras. Por isso as métricas de movimento têm de ser descobertas e travadas na pré-produção, e o portão entre as duas fases existe para proteger esse investimento. [F23]
- **Quanto custa a pré-produção.** Cerny estima a pré-produção em cerca de 30% do orçamento total e defende que ela economiza dinheiro porque o publisher arrisca 30% em vez de 100%; para jogos que venderiam menos de 50 mil unidades, a regra dele é que, em geral, só sejam feitos se puderem ser cortados na marca dos 30%. [F14]
- **O modelo de quatro fases de Lemarchand.** O livro-texto do nó organiza o processo em ideação, pré-produção, produção completa e pós-produção, com um apêndice próprio para as fases, marcos e entregáveis; a sequência de capítulos vai do fim da ideação ao vertical slice e ao game design macro como entregáveis de pré-produção, depois alpha, beta, release candidate e certificação. Na USC CTIN 489 as quatro fases são os quatro marcos que dão nota (20, 30, 50 e 60 pontos de 200). [F1, F2]
- **Estágios em Scrum.** O livro de Keith trata a mesma tensão do ponto de vista ágil: na segunda edição o capítulo de gestão de projeto tem seções sobre a necessidade de estágios, a mistura de estágios, a gestão de estágios por releases e a "production debt", e o capítulo de stakeholders trata o modelo stage-gate e a pré-produção ágil. Só o sumário foi lido; o conteúdo das seções fica em "Lacunas". [F25]
- **Produção como fluxo, não como sprint.** Para a fase de produção de conteúdo, Keith propõe Lean e Kanban em vez de sprints de duas a quatro semanas: o exemplo dele é uma fase de 16 semanas de ciclo dividida em zonas de cerca de 12 dias, com seis estágios (roteiro 5, concept 10, level design 20, arte final 30, áudio 10, ajuste 7 pessoas-dia por zona), takt time de 10 dias e um quadro Heijunka; o ciclo caiu de 16 para 7 semanas. O que importa para P3: o portão de entrada em produção é o momento em que esse pipeline passa a valer. [F23]
- **Ciclos de release mudaram, os portões não sumiram.** Keith registra que o ciclo de feedback no mobile foi de anos para semanas, enquanto um ciclo de console tem uma única entrega, talvez duas com o patch do dia um; um jogo vendido como produto fechado ainda depende de portões. [F24]

### Unidade 2: Do conceito ao protótipo

- **Protótipo descartável e protótipo evolutivo como marcos separados.** A Cornell CS 3152 separa o Gameplay Prototype, primeiro software, que pode ser descartável e em qualquer linguagem, do Technical Prototype, que é evolutivo e já tem de estar na tecnologia final (LibGDX). Antes deles vem um protótipo não digital, e os marcos formais só começam depois dele. Para o dono do plano, a decisão é a mesma: o protótipo de pergunta pode ser feito em qualquer coisa; o protótipo técnico já roda na engine em C. [F3]
- **Concept como primeiro marco com entregável técnico.** Na CMU 53-472 o Marco 1 (semana 4 de 16) pede resultados de investigação, designs conceituais, rascunho do plano de produção e uma prova de conceito da tecnologia ou da mecânica central; não vale nota, só retorno. [F32]
- **Prova de conceito técnica antes do plano detalhado.** A Toronto CSC404 junta no mesmo marco um design sem perguntas em aberto, uma prova de conceito técnica das mecânicas centrais e um cronograma até o alpha com tarefas atômicas, responsável e data. [F11]
- **Fim da ideação como decisão.** Lemarchand dedica capítulos a project goals e ao fim da ideação antes de "ganhar controle do processo"; na CTIN 489 a ideação produz um protótipo individual por semana, e o Project Goals Statement é entregue e revisado antes do vertical slice. [F1, F2]
- **Conceito cancelado ainda é um resultado.** No postmortem de Ratchet & Clank, a Insomniac passou cerca de seis meses em pré-produção de outro conceito (I5), parou em 20 de março de 2001, e o conceito básico de Ratchet & Clank saiu em duas semanas; protótipos de armas tomaram cerca de três meses e vários foram descartados. [F27]

### Unidade 3: Vertical slice e first playable

- **First playable publicável segundo Cerny.** O entregável do fim da pré-produção tem: duas fases em qualidade publicável, escopo do jogo definido, um pouco de variedade, todas as features locais e as globais necessárias, direção de arte definida, comportamento de inimigos e do jogador totalmente definido e tecnologia básica pronta, mais um macro design de cerca de cinco páginas. O greenlight acontece nesse marco. [F13]
- **Se não sai o first playable, cancela.** A regra de Cerny é que um projeto que não consegue produzir o first playable publicável não vale ser publicado e "não vai melhorar milagrosamente" na produção; se os consumidores não ficam muito animados com as primeiras fases, cancelar cedo e começar outro conceito. [F13, F15]
- **Construa uma fase do meio, não a primeira.** A "primeira fase" que se julga é a primeira que se constrói, não a que abre o jogo; Cerny recomenda começar por uma fase do meio do jogo e fazer a primeira fase quando o jogo já é compreendido. [F15]
- **O vertical slice no livro de Lemarchand.** Três capítulos tratam o que é um vertical slice, como construí-lo e o vertical slice como entregável de pré-produção, ao lado de concentric development e do game design macro (com o macro de Uncharted 2 em apêndice). Na CTIN 489 o slice tem de trazer um "beautiful corner", é acompanhado de um game design macro (a visão de 10.000 pés do projeto) e de um burndown chart, e é avaliado em "Brain Trusts" e revisões de marco com slide deck. [F1, F2]
- **Slice cruza todas as disciplinas.** O tutorial da USC Games no Unity define o vertical slice como o primeiro grande marco, um pedaço de jogo que captura o núcleo e passa por programação, áudio, arte e design; o método pede identificar o núcleo, listar features e assets com prioridade 1, 2 ou 3 e se ater à lista. A definição de dicionário, que a Wikipedia atribui a Chandler, é a de um marco que demonstra progresso em todos os componentes do projeto. [F12, F22]
- **Slice como fase inteira com assets quase finais.** Na CMU 15-466 o Vertical Slice vem cerca de uma semana depois do protótipo e pede uma fase ou área inteira com assets quase finais, apresentada num "trade show" com keynote roteirizado de 5 minutos (sem slides nem vídeo, um jogador e um narrador) seguido de playtest. [F33]
- **Slice como alpha.** Em vários cursos o slice e o alpha são o mesmo marco: na CMU 53-472 o "Alpha Prototype" (semana 7) é um vertical slice com a mecânica central num ambiente maior, pipeline avaliado e início de playtest externo; na Toronto CSC404 o Alpha Demo é um vertical slice jogável com música, efeitos, modelos e animações do personagem principal. Isso diverge da definição de alpha como feature complete (Unidade 5) e precisa ser resolvido por escrito no plano. [F32, F11]
- **Slice em escolas de formação longa.** A ENJMIN põe o foco do terceiro semestre do projeto no vertical slice; a Rubika exige maquete jogável com júri de pré-produção e vertical slice antes da construção do jogo; a DigiPen dedica o GAM 300 inteiro à pré-produção (tecnologia, ferramentas, design, arte e áudio). [F36, F37, F35]
- **Concentric development como estratégia de construção.** Lemarchand trata o desenvolvimento concêntrico como capítulo próprio entre playtest e o entregável do slice, e a CTIN 489 o ensina na mesma semana do vertical slice: o slice é construído do núcleo para fora. O conteúdo do capítulo não foi lido; fica a posição no método. [F1, F2]

### Unidade 4: O plano de marcos e a revisão de marco

- **Estrutura do documento de marcos.** Na Cornell CS 3152 cada marco tem título, descrição curta, data de entrega, datas de produção, apresentadores e quatro seções: Deliverables, Test for Acceptance, Risk Assessment e Contributors. O teste de aceitação tem de ser concreto: "playable gameplay prototype" não basta. Esconder por que se falhou é proibido; a avaliação de risco existe para isso. [F3]
- **A equipe propõe o próprio critério de nota.** O mesmo documento pede que cada equipe diga como quer ser avaliada em cada marco (o que valeria A, o que valeria B). É o equivalente acadêmico de negociar o critério de aceitação antes da entrega. [F3]
- **O documento de marcos não se revisa; o relatório corrige o rumo.** A Cornell diz que o documento de marcos não deve ter várias versões, porque os marcos vão mudar muito; a mudança é registrada nos relatórios quinzenais, que também não se revisam e sempre andam para a frente. [F3, F8]
- **Relatório quinzenal com previsto contra realizado.** Cada relatório tem progresso (tarefas com estimativa anterior e horas reais, total de horas por pessoa) e previsão para o próximo marco (tarefa, prazo interno, horas estimadas e prioridade, com as de baixa prioridade marcadas como opcionais), a cerca de 10 horas por pessoa por semana; erros repetidos de um relatório para o outro perdem pontos. [F8]
- **Marco verificável por um terceiro.** Mullich pede que cada marco seja escrito de modo que uma terceira pessoa saiba, só pela descrição, o que ele deve cumprir, com procedimento de verificação incluído; um documento de design técnico é um bom marco inicial. Definições publicadas de alpha, beta e release candidate deixam espaço demais para interpretação e por isso têm de ser reescritas por projeto. [F16]
- **Relatório antes da entrega.** Para reduzir rejeição, Mullich recomenda mandar antes da entrega um relatório detalhado do que o marco vai e não vai incluir, e combinar quem revisa e como as features serão interpretadas; isso só funciona se quem revisa tem autoridade para aprovar. [F17]
- **Revisão de marco como evento.** Lemarchand tem capítulo próprio para milestone reviews e outro para scheduling logo antes; a CTIN 489 faz revisões de marco com slide deck no vertical slice, no alpha, no beta e no release candidate, e põe as revisões na mesma semana dos Brain Trusts. [F1, F2]
- **Calendário de referência de um semestre.** Para um projeto de cerca de quatro meses, as escolas espaçam assim: Cornell CS 3152 (15 semanas) com protótipo técnico na 9, alpha na 11, beta na 13 e golden master na 15; CMU 53-472 (16 semanas) com conceito na 4, slice na 7, 50 a 60% na 12 e final na 16; CMU 15-466 com protótipo, slice cerca de uma semana depois, build out, polish e presskit; Utah 3710 com protótipo nas semanas 4 a 7, slice nas 8 a 11 e build final nas 12 a 14. [F38, F32, F33, F34]
- **Sprints de duas semanas entre marcos.** Na Cornell cada marco fecha um sprint de duas semanas (Sprint 1 não digital até Sprint 7 showcase), e o alpha é tratado como a prova de meio de semestre; na Utah 3710 de verão o semestre todo tem só três sprints (pré-produção e protótipo; slice e alpha; beta até gold). [F3, F10, F34]
- **Tracking do progresso por burndown.** A CTIN 489 pede um burndown chart no slice e uma revisão do burndown na semana do alpha; o gráfico é a evidência de ritmo que acompanha a revisão de marco. [F2]

### Unidade 5: Alpha

- **Alpha como feature complete.** Na definição industrial que a Wikipedia registra, alpha é o ponto em que a jogabilidade-chave está implementada, os assets estão parcialmente prontos e o jogo é feature complete, embora features ainda possam ser revistas após teste e pequenas features possam entrar ou sair. Na definição genérica de software, alpha termina num feature freeze. [F20, F21]
- **Alpha em Lemarchand: feature complete e sequence complete.** Na CTIN 489 o alpha é "feature complete" e "sequence complete", ou seja, todas as features e a sequência inteira do jogo presentes, ainda sem o conteúdo final; o livro trata a fase alpha junto com bug tracking e tem capítulo sobre "stubbing things in", o uso de substitutos para fechar a sequência. [F2, F1]
- **Alpha como jogo completo menos o conteúdo.** A Cornell diz que, idealmente, o alpha é o jogo completo sem conteúdo e exige duas coisas: um editor de fases que mostra o layout e permite clicar e colocar desafios, adicionando e removendo durante a demo (editar XML ou JSON à mão não serve), e uma fase pequena e completa com desafios claramente identificáveis. Editores de terceiros como o Tiled são permitidos, mas o código que lê a saída tem de ser da equipe. [F4, F5]
- **Ferramenta de conteúdo como critério de alpha.** O critério da Cornell liga o alpha ao pipeline de produção: se o conteúdo vai ser feito na fase seguinte, a ferramenta que o produz tem de existir no alpha. Em 2024 bastava "alguma evidência" de editor; em 2026 o editor completo passou a ser exigido e é fortemente recomendado até o alpha. Para uma engine própria em C, isso põe o editor de fases (T10) no caminho crítico do alpha. [F3, F4]
- **Alpha sem crash que bloqueie teste.** Mullich define o alpha como features implementadas o suficiente para teste, com alguns assets ainda provisórios e nenhum crash que impeça testar qualquer feature. [F16]
- **Alpha medido pelo jogador.** A Filament Games define a saída do alpha por comportamento observado: quase feature complete, um jogador novo do público-alvo joga com pouca orientação externa, arte e UI bastam para manter o jogador no core loop, desempenho minimamente viável na plataforma principal, efeitos sonoros-chave presentes e jogadores do público-alvo querendo continuar sozinhos. [F19]
- **Alpha na NYU.** No Thesis II da NYU o semestre começa com uma versão alpha, descrita como completa em funcionalidades e ainda crua. [F40]
- **O que acontece no alpha além do build.** No caso de Ratchet & Clank, os filmes foram convertidos para MPEG antes do alpha, os assets foram para localização na Europa no pré-alpha, e o jogo inteiro foi testado com consumidores no alpha depois de quatro testes de foco que adicionavam cerca de 25% do jogo cada. [F27]
- **Formal playtest e métricas a partir do alpha.** Na CTIN 489 o alpha vem com o primeiro playtest formal (roteiro, questionário, entrevista de saída e telemetria), e Lemarchand põe tipos de teste, playtest formal e métricas de jogo entre a produção completa e a fase alpha. P3 só fixa o portão; o método é de M2. [F2, F1]

### Unidade 6: Beta

- **Beta como content complete.** Na CTIN 489 o beta é "content complete" e abre a pós-produção; na Wikipedia o beta é feature e asset complete, só se corrigem bugs, nenhum bug pode impedir o lançamento e não se mexe em features, assets ou código, dois a três meses antes do code release. [F2, F20]
- **Beta na Cornell: progressão, não conteúdo final.** O beta da Cornell pede um jogo claramente reconhecível, ainda inacabado, com progressão visível, em geral três fases de dificuldade crescente; todo elemento marcado como crítico na especificação de gameplay tem de estar pronto, features desejáveis só entram depois que o jogo crítico tem level design e teste, arte pode estar em andamento, e depois do beta o trabalho se limita a ajustar parâmetros e montar fases com elementos existentes. [F6]
- **O beta é avaliado pelo design de fases.** A apresentação do beta na Cornell é até 75% jogo, com um jogando e outro narrando por roteiro ensaiado, e slides de level design sem arte com filosofia de design, pelo menos três padrões básicos e um padrão composto. [F6]
- **Beta com critérios de jogador e de som.** A Filament exige no beta a duração-alvo completa, nenhuma arte provisória, título e logo finais, arte de acordo com o guia de estilo, a maioria dos jogadores novos sem orientação externa, todo efeito e música implementados, toda interação com som, e frame rate-alvo na maioria dos cenários testados e jogável em todos. [F19]
- **Beta segundo Mullich.** Revisões de feature travadas (só depuração depois), assets finais "quase 100%" implementados e muito poucos bugs graves e reproduzíveis. [F16]
- **Code freeze entre alpha e beta.** Na sequência industrial da Wikipedia, o code freeze (só correção de bugs, nada de código novo) vem três a quatro meses antes do code release, antes do beta. [F20]
- **Fechado e aberto.** Beta fechado é limitado a um público restrito, beta aberto é público; na Cornell CS 5152 os marcos depois do alpha são exatamente closed beta e open beta. [F21, F42]
- **Steam Playtest como beta de PC.** O Steam Playtest é um app filho gratuito do jogo principal, com inscrição na página do jogo, acesso limitado (em lotes, com filtro por país) ou aberto, sem NDA, com playtime, reviews e wishlists separados do jogo; as chaves de playtest vão até cerca de 50.000, e acima disso o teste é tratado como beta aberto, analisado caso a caso (conferido em 06/12/2026). Para teste confidencial a Valve indica chaves com página oculta ou release override keys, limitadas a 2.500 por app. [F29]
- **Early Access é para alpha ou beta jogável, não para conceito.** A Valve diz que Early Access é para jogos em estado de alpha ou beta jogável, não é crowdfunding nem pré-venda, exige ao menos um trailer de gameplay, proíbe prometer datas e features, e não serve para jogo já terminado; sai-se dele quando o jogo é feature complete e não muda mais significativamente, e um jogo lançado não volta para Early Access (conferido em 06/12/2026). [F30]
- **Alcançar o público na fase beta.** Lemarchand põe "Reaching the Audience for Our Game" entre o alpha e o beta, e a CTIN 489 faz o beta com playtest formal, telemetria e convites a testadores externos. [F1, F2]

### Unidade 7: Release candidate, gold e certificação

- **Release candidate.** Um RC é um build que pode virar o produto final se nenhum bug grave aparecer, sem showstopper conhecido; "code complete" é o acordo de que nenhum código novo entra, só correção de defeitos, documentação e dados. Na sequência da Wikipedia o primeiro RC fica pronto três a quatro semanas antes do code release, que é testado contra o plano de QA. [F21, F20]
- **Gold master, RTM e disponibilidade.** O gold master é o build final que serve de matriz; RTM ("going gold") é o ponto em que a qualidade basta para distribuição, e vem antes da disponibilidade geral, com intervalo de dias a meses. Sem mídia física, o equivalente é o release to web. [F21, F20]
- **Gold segundo um estúdio.** O critério de gold da Filament inclui nenhum defeito de classe A, B ou C e muito poucos de D e E, UI completa, voz de acordo com o roteiro, áudio nivelado, variedade sonora sem repetição perceptível e frame rate-alvo em todos os cenários testados. A escala de severidade é do estúdio, não uma norma. [F19]
- **Golden master acadêmico: instalável e sem crash ao abrir.** A Cornell exige no golden master um executável de verdade, não um JAR, empacotado com jpackage e o runtime embutido, construído na plataforma de destino, de preferência Windows e macOS; executável que trava ao abrir perde pontos, e o build tem de ser algo que a equipe aceitaria pôr para download. O último bloco da apresentação é um mini-postmortem. [F7]
- **"Se não está no jogo, não existe."** A regra da Cornell para o golden master: nada que não esteja no build é creditado na apresentação. O critério vale para qualquer revisão de marco. [F7]
- **Release candidate no fim da pós-produção.** Lemarchand trata a pós-produção, o marco de release candidate e o processo de certificação em capítulos sucessivos; a CTIN 489 fecha com revisão do release candidate e entrega postmortem e trailer no exame final. [F1, F2]
- **Certificação para quem publica em PC.** Para o dono do plano, que publica em PC, o portão externo equivalente é a revisão de build da Steam: pelo menos um build no branch padrão, um depot, um trailer de gameplay, build funcional para cada plataforma listada, pelo menos 5 minutos jogados pela Steam nos últimos 7 dias, e envio da página com pelo menos 7 dias úteis de antecedência (conferido em 06/12/2026). Os prazos e a ordem desses passos são de V2; aqui entra só que o RC tem de passar por esse portão. [F31]
- **Os últimos 10%.** Derek Yu avisa que detalhes finais, correção de bugs e polimento demoram muito mais do que o esperado e que haverá várias "voltas finais" antes da verdadeira. [F28]

### Unidade 8: Marco, aceitação e dinheiro

- **Marco como gatilho de pagamento.** Num contrato de desenvolvimento, os milestone deliverables são assets intermediários e finais entregues ao publisher, e a aprovação de cada um libera o adiantamento que financia a etapa seguinte; a sequência antiga era assinatura, alpha jogável, beta completo e gold master, cada um aceito antes do pagamento correspondente. [F18, F20]
- **Marcos rígidos e default técnico.** Buscaglia mostra o risco: projetos escopados 24 a 30 meses antes, marcos detalhados tirados do documento de design, e marco perdido virando default técnico, que permite ao publisher rescindir por justa causa ("for cause"), pior para o desenvolvedor do que a rescisão por conveniência, que costuma pagar parte dos adiantamentos restantes. [F18]
- **Marcos flexíveis.** A proposta de Buscaglia: o primeiro marco é a assinatura, o segundo se baseia num protótipo ou documento existente, e cada marco seguinte é especificado a partir do anterior em reuniões periódicas, com ajuste dos adiantamentos para mudanças aprovadas. [F18]
- **Financiamento por pré-produção.** No Method, a pré-produção tem prazo negociado e entregáveis rígidos, e o greenlight é no first playable; se o projeto for cancelado, o publisher fica com a propriedade intelectual mas não pode passá-la a outra equipe, e o desenvolvedor pode comprá-la pelo custo de desenvolvimento até ali. [F13]
- **Por que marcos são rejeitados.** A lista de Mullich: build que não roda nas máquinas do publisher, marco fora dos termos, interpretação vaga ou mutável, progresso que parece fraco, estouro de orçamento usado como pretexto, marco que não impressiona o marketing, publisher negociando com outra equipe, período de revisão no fim, e problemas de caixa do publisher. [F17]
- **Entregar para ser aprovado.** Testar o build num sistema separado, incluir instalador e software de terceiros, garantir que nenhum crash impeça a avaliação, confirmar que há revisor disponível no período de revisão e cobrar uma primeira impressão. Perder o período de revisão em geral não é tratado como quebra de contrato, então a relação pessoal pesa. [F17]
- **Pagamento concentrado no fim.** Pesar os pagamentos no fim reduz a exposição do publisher e joga o risco no desenvolvedor; agendas definidas por necessidade de negócio, e não por estimativa, estão entre as causas de marco perdido. [F16]
- **Data fixa de marketing.** Em Ratchet & Clank a data era fixa porque o marketing da Sony dependia dela e perder uma semana antes do Natal custava caro; o jogo saiu no prazo em todos os territórios, com 18 de 20 fases planejadas e cerca de 90% do design, e com a equipe "sempre em crunch". [F27]

### Unidade 9: Marcos para um estúdio pequeno sem publisher

- **Sem publisher, o portão é seu.** O que um publisher faria (aceitar, recusar, cancelar) tem de ser feito pelo próprio estúdio contra o critério escrito; Cerny põe a decisão de cancelar no first playable e a pergunta é se os consumidores ficam muito animados, não se o desenvolvedor gosta. [F13, F15]
- **Revisores de fora.** A CTIN 489 usa Brain Trusts (revisão por colegas) no vertical slice e no alpha; a NYU Capstone usa críticas regulares com críticos externos nos marcos; a Cornell faz playtest em seção depois do alpha. Para o solo dev, o revisor externo é o substituto do publisher. [F2, F40, F4]
- **Eventos como prazo de marco.** Derek Yu recomenda usar prêmios, competições e eventos como prazos reais, porque forçam decisões difíceis e agenda realista; a CMU 15-466 e a Cornell fecham o semestre com uma festa de lançamento e um showcase público com build travado antes do início. [F28, F33, F3]
- **Cortar para cumprir o marco.** Quando atrasa, cortar o que não é essencial e manter o núcleo que já se provou divertido; se precisar parar, o projeto seguinte deve ser menor, e ideias que exigiriam refazer tudo vão para o próximo jogo. A Toronto CSC404 pede que o relatório de playtest recomende cortar ou consertar, com preferência por cortar, e define o release como pronto para lançar mesmo sem algumas features. [F28, F11]
- **Não recomeçar.** Código bagunçado e lições aprendidas aparecem em toda fase; recomeçar costuma levar ao mesmo problema mais adiante. É um risco de marco: um reinício depois do alpha apaga todos os portões já passados. [F28]
- **Não fazer tecnologia própria sem necessidade.** Derek Yu aconselha não escrever a própria tecnologia se não for preciso. O dono do plano escolheu engine própria, então o plano de marcos dele precisa de um portão a mais que os cursos não têm: a engine tem de estar suficiente para o jogo antes do vertical slice, e o editor de fases antes do alpha (como na Cornell). [F28, F4]
- **Contra o crunch.** Lemarchand põe um capítulo "Against Crunch" logo depois do entregável do vertical slice, e a CTIN 489 dá a aula na semana da revisão do slice; a Cornell diz explicitamente que não espera trabalho nas férias, porque o tempo do sprint já desconta a pausa. [F1, F2, F10]
- **Formato de entrega em escala de semestre.** Os cursos que o mapa cita para o R4 terminam com o mesmo pacote: build final, postmortem e trailer (CMU 53-472: trailer de 30 a 60 s e vídeo de 3 min; CTIN 489: postmortem e trailer; Utah 3710: jogo final, wrap kit e postmortem valendo 25%; Toronto: página no itch.io com trailer de 90 s e builds Windows e macOS). [F32, F2, F34, F11]
- **Pequenas equipes reais e os mesmos portões.** A UMBC 493, de equipe e com foco em empreendedorismo, avalia pitch, protótipo, sprints, alpha, beta e demo; a DigiPen leva o mesmo projeto por pré-produção (GAM 300), produção até o público-alvo achar o jogo envolvente (GAM 350) e pós-produção com polimento e material de marketing (GAM 375). [F39, F35]

## Como aparece na prática

- Insomniac, Ratchet & Clank → seis meses de pré-produção num conceito cancelado, novo conceito em duas semanas, uma fase a cada seis semanas, quatro testes de foco de cerca de 25% cada até o jogo inteiro no alpha, localização no pré-alpha, data fixa cumprida à custa de crunch e de 2 de 20 fases cortadas. Mostra marcos internos dentro de uma data externa imóvel. [F27]
- Cerny, Method → first playable com duas fases publicáveis como portão de greenlight, pré-produção em cerca de 30% do orçamento, cancelamento cedo em vez de esperança na produção. Mostra o marco como decisão de investimento. [F13, F14, F15]
- Cornell CS 3152 → sete marcos em sprints de duas semanas, documento de marcos com teste de aceitação e risco, alpha amarrado ao editor de fases e golden master amarrado ao instalador. Mostra critérios de aceitação concretos e verificáveis num curso que usa engine/biblioteca de código. [F3, F4, F6, F7, F8]
- Filament Games → critérios de saída de alpha, beta e gold escritos em termos de comportamento do jogador, áudio, frame rate e severidade de bug. Mostra como um estúdio pequeno transforma "alpha" em checklist próprio. [F19]
- Keith, exemplo de produção de fases → takt de 10 dias e ciclo de 16 para 7 semanas. Mostra o que muda depois que o portão de produção é atravessado. [F23]
- Contrato publisher-desenvolvedor → aprovação do marco libera adiantamento, marco perdido pode virar default técnico. Mostra por que a redação do marco é um problema jurídico e de caixa, não só de produção. [F16, F17, F18]
- Valve, Playtest e Early Access → a loja oferece um beta fechado ou aberto sem vender (Playtest) e um beta pago com regras (Early Access). Mostra como o estúdio sem publisher pode dar ao beta um público de verdade. [F29, F30]

## Armadilhas e erros comuns

- Usar "alpha" sem definir: para uns é o vertical slice, para outros feature complete; o marco vira disputa. Escreva a definição do projeto. [F11, F16, F20, F32]
- Teste de aceitação vago ("protótipo jogável"); a Cornell recusa explicitamente. [F3]
- Esconder no relatório o motivo de ter falhado um marco em vez de registrá-lo como risco. [F3]
- Entregar um build que só roda na máquina de quem fez; é o primeiro motivo de rejeição na lista de Mullich e perde pontos na Cornell se trava ao abrir. [F17, F7]
- Agenda definida pela necessidade do negócio em vez da estimativa, sem plano de contingência, com "design as you go". [F16]
- Tratar a pré-produção como produção e travar as métricas tarde, obrigando a refazer conteúdo. [F23]
- Continuar um projeto que não produziu o first playable esperando que a produção resolva. [F13]
- Recomeçar do zero ou trocar de ideia no meio; adiar a ideia nova para o próximo jogo. [F28]
- Pôr jogo em Early Access sem um jogo jogável, ou prometer datas e features. [F30]
- Subestimar os últimos 10% e o crunch que vem com uma data fixa. [F28, F27]
- Acreditar que a aceitação informal do publisher protege: o contrato continua permitindo rescisão por justa causa. [F18]

## Fora do alvo

- Estimativa, cronograma, erro da estimativa e corte de escopo contra data: P1.
- Mecânica de sprint, backlog e retrospectiva: P2.
- Bug tracking como processo, plano de QA, polimento e escrita do postmortem: P4.
- Roteiro, questionário, telemetria e ética do playtest formal: M2.
- Ciclo de protótipo e iteração de design: I3.
- Calendário de lançamento, revisão de página, Next Fest e data de lançamento: V2.
- Cláusulas de contrato, propriedade intelectual e recuperação de adiantamento: U5; fontes de financiamento: U4.
- Certificação de console (requisitos técnicos de Sony, Microsoft e Nintendo): o livro de Lemarchand tem capítulo, mas o dono do plano publica em PC; fica para quando houver porte.
- Branch de release, build reproduzível e automação: H3 e A6.
- Produção de jogo como serviço contínuo (live ops) além do lançamento: o livro de Keith tem capítulo, mas o R4 e o R5 são jogos fechados.

## Livros e materiais para fichar

| Obra | Capítulos ou partes | Unidades | Por que esta |
|---|---|---|---|
| Richard Lemarchand, *A Playful Production Process: For Game Designers (and Everyone)*, MIT Press, 2021 | cap. 7-11, 13-15, 17-22, 27-29, 31-34 e apêndice A | 1, 3, 4, 5, 6, 7, 9 | É o livro obrigatório da USC CTIN 489 e o material da árvore para o nó; o sumário segue exatamente os marcos. |
| Clinton Keith, *Agile Game Development: Build, Play, Repeat*, 2ª ed., Pearson (ano não conferido na página da editora) | cap. 9 (seção de demos de marketing e hardening sprints), cap. 10 (estágios, production debt, lean production), cap. 17 (stage-gate, pré-produção ágil) | 1, 4, 9 | Liga os estágios ao método ágil que P2 usa; só o sumário foi aberto. |
| Heather Maxwell Chandler, *The Game Production Toolbox*, Routledge/CRC (2019 segundo a Wikipedia; ano não conferido na página da editora) | cap. 6 (prototipagem), 7 (schedule), 14 (executando o plano), 18 (QA), 20 (releasing to players) | 1, 4, 7, 8 | Visão de produtor, com desenvolvedor e publisher (cap. 2) e parte legal (cap. 3); sumário aberto. |
| Mark Cerny, "Method" (palestra, cópia de slides em SlideShare) | inteira | 1, 3, 8, 9 | A formulação original do first playable publicável e do greenlight na pré-produção. |
| Cornell CS 3152, páginas de tarefas (2025 e 2026) | documento de marcos, alpha, beta, golden master, relatório quinzenal | 4, 5, 6, 7 | O conjunto mais completo de critérios de aceitação por marco encontrado aberto. |
| Jeremy Gibson Bond, *Introduction to Game Design, Prototyping, and Development*, 2ª ed. | sumário não aberto | 2, 3 | Obrigatório na Utah 3710 (cópia do repositório); não conferido. |

## Fontes

F1. Sumário de Richard Lemarchand, *A Playful Production Process*, MIT Press, 2021, na listagem da livraria preigu.de, https://preigu.de/buecher/a-playful-production-process/120175550 (lida: sumário completo, 36 capítulos e apêndices). A página da MIT Press devolveu 403.

F2. Syllabus USC CTIN 489 Intermediate Game Development, Spring 2025, Robyn To (lida pela cópia do repositório, `pesquisa-curriculos/nav-usc-syllabi-design.md`: cronograma semana a semana, definição de alpha como feature e sequence complete, beta como content complete, vertical slice com beautiful corner, notas por marco).

F3. Cornell CS 3152, "Milestone Document", Spring 2026, https://www.cs.cornell.edu/courses/cs3152/2026sp/assignments/a5 (lida: página inteira; sete marcos, estrutura do documento, regra de não revisão).

F4. Cornell CS 3152, "Alpha Release", Spring 2026, https://www.cs.cornell.edu/courses/cs3152/2026sp/assignments/a12 (lida: página inteira).

F5. Cornell CS 3152, "Alpha Release", Spring 2025, https://www.cs.cornell.edu/courses/cs3152/2025sp/assignments/a12 (lida: página inteira).

F6. Cornell CS 3152, "Beta Release", Spring 2025, https://www.cs.cornell.edu/courses/cs3152/2025sp/assignments/a14/ (lida: página inteira).

F7. Cornell CS 3152, "Golden Master", Spring 2025, https://www.cs.cornell.edu/courses/cs3152/2025sp/assignments/a16/ (lida: página inteira).

F8. Cornell CS 3152, "Alpha Release Report" (relatório quinzenal), Spring 2025, https://www.cs.cornell.edu/courses/cs3152/2025sp/assignments/r3/ (lida: página inteira).

F9. Cornell CS 3152, índice de tarefas, Spring 2025, https://www.cs.cornell.edu/courses/cs3152/2025sp/assignments/ (lida: lista de 18 tarefas e 6 relatórios com datas; usada para localizar F6 a F8).

F10. Cornell CS 3152, anúncio "Two-Week Sprint" do alpha, Spring 2025, https://www.cs.cornell.edu/courses/cs3152/2025sp/announcement/alpha (lida: página inteira).

F11. University of Toronto CSC404, "Deliverables Overview", https://www.cs.toronto.edu/~elias/csc404/deliverables.shtml (lida: página inteira; ano do curso não identificado na página).

F12. Unity Learn, curso "Design and Publish Your Original Game" (USC Games Unlocked), tutorial "Your first milestone: vertical slice", https://learn.unity.com/course/design-and-publish-your-original-game-unity-usc-games-unlocked/unit/milestones/tutorial/your-first-milestone-vertical-slice (lida: página inteira).

F13. Mark Cerny, slides "Method" (Cerny Games), cópia em SlideShare sem data e não oficial, https://www.slideshare.net/holtt/cerny-method (lida: texto dos slides).

F14. Game Developer, "Conversations From GDC Europe: Mark Cerny, Jonty Barnes, Jason Kingsley", 2002, https://gamedeveloper.com/marketing/conversations-from-gdc-europe-mark-cerny-jonty-barnes-jason-kingsley (lida: parte de Cerny; números de 30% e 50 mil unidades conferidos em 06/12/2026).

F15. GameIndustry.com, entrevista com Mark Cerny, https://www.gameindustry.com/?p=18844 (lida: página inteira; data não registrada na leitura).

F16. David Mullich, "Milestones and Glass Houses: Preventing Your Development Schedule from Shattering, Part 1", Game Developer, 30/07/2013, https://www.gamedeveloper.com/production/milestones-and-glass-houses-preventing-your-development-schedule-from-shattering-part-1 (lida: página inteira).

F17. David Mullich, mesma série, Part 2, Game Developer, 06/08/2013, https://www.gamedeveloper.com/production/milestones-and-glass-houses-preventing-your-development-schedule-from-shattering-part-2 (lida: página inteira).

F18. Tom Buscaglia, "Game Law: A Case for Flexible Milestone Deliverables", Game Developer (originalmente Gamasutra), 27/10/2005, https://www.gamedeveloper.com/business/game-law-a-case-for-flexible-milestone-deliverables (lida: página inteira).

F19. Filament Games, "Alpha, Beta, Gold: commitment to high-quality game development" (blog), https://www.filamentgames.com/blog/alpha-beta-gold-commitment-high-quality-game-development (lida: página inteira; data não registrada).

F20. Wikipedia, "Video game development", https://en.wikipedia.org/wiki/Video_game_development (lida: seções de pré-produção, produção, marcos, pós-produção e crunch; prazos relativos ao code release conferidos em 06/12/2026).

F21. Wikipedia, "Software release life cycle", https://en.wikipedia.org/wiki/Software_release_life_cycle (lida: definições de pre-alpha a GA).

F22. Wikipedia, "Vertical slice", https://en.wikipedia.org/wiki/Vertical_slice (lida: página inteira, curta; atribui a definição a Chandler, *The Game Production Toolbox*, 2019, que não foi aberta nesse trecho).

F23. Clinton Keith, "Beyond Scrum: Lean and Kanban for Game Developers", Game Developer, 11/11/2008, https://www.gamedeveloper.com/audio/beyond-scrum-lean-and-kanban-for-game-developers (lida: página inteira).

F24. Clinton Keith, "Looking back on a decade of coaching and training agile game development", Game Developer, https://gamedeveloper.com/business/looking-back-on-a-decade-of-coaching-and-training-agile-game-development (lida: página inteira; data não registrada).

F25. Sumário de Clinton Keith, *Agile Game Development: Build, Play, Repeat*, 2ª ed., Pearson, https://www.pearson.com/store/en-us/p/agile-game-development-build-play-repeat/P200000000362/9780136527817 (lida: sumário com seções).

F26. Sumário de Heather Maxwell Chandler, *The Game Production Toolbox*, Routledge/CRC, https://www.routledge.com/The-Game-Production-Toolbox/Chandler/p/book/9781138341708 (lida: sumário de 20 capítulos).

F27. "Postmortem: Insomniac Games' Ratchet & Clank", Game Developer, https://www.gamedeveloper.com/game-platforms/postmortem-insomniac-games-i-ratchet-clank-i- (lida: página inteira; autor e data não registrados na leitura).

F28. Derek Yu, "Finishing a Game", https://makegames.tumblr.com/post/1136623767/finishing-a-game (lida: página inteira).

F29. Steamworks, "Steam Playtest", https://partner.steamgames.com/doc/features/playtest (lida: página inteira; limites conferidos em 06/12/2026).

F30. Steamworks, "Early Access", https://partner.steamgames.com/doc/store/earlyaccess (lida: página inteira; conferida em 06/12/2026).

F31. Steamworks, "Review Process", https://partner.steamgames.com/doc/store/review_process (lida: página inteira; prazos conferidos em 06/12/2026).

F32. CMU 53-472 Game Design, Prototyping and Production, Spring 2019, https://courses.ideate.cmu.edu/53-472/s2019/index.html%3Fp=9.html (lida: página inteira; marcos, pesos e entregas finais).

F33. CMU 15-466 Computer Game Programming, outono de 2024 e 2025 (lida pela cópia do repositório, `pesquisa-curriculos/nav-cmu-15466.md`: vertical slice, keynote, cronograma final). A página do keynote não abriu (erro de certificado).

F34. Utah GAMES 3710, Spring 2025 e Summer 2025, e FILM 3710 Fall 2017 (lida pela cópia do repositório, `pesquisa-curriculos/utah-eae.md`).

F35. DigiPen, GAM 300, 350 e 375 (lida pela cópia do repositório, `pesquisa-curriculos/digipen.md`).

F36. ENJMIN, projeto do M2 com foco no vertical slice (lida pela cópia do repositório, `pesquisa-curriculos/enjmin.md`).

F37. Rubika, blocos de competência BC05, BC07 e BC08 (lida pela cópia do repositório, `pesquisa-curriculos/rubika.md`).

F38. Cornell CS 3152, cronograma de 15 semanas, Spring 2025 (lida pela cópia do repositório, `pesquisa-curriculos/cursos-abertos.md`).

F39. UMBC ART 485 / CMSC 493 Team-based Game Development, Spring 2024 (lida pela cópia do repositório, `pesquisa-curriculos/negocio-e-gestao.md`).

F40. NYU Game Center, Capstone e Thesis I/II (lida pela cópia do repositório, `pesquisa-curriculos/nyu-game-center.md`).

F41. Naughty Dog, post sobre a palestra de Lemarchand no Develop 2008, https://naughtydog.com/blog/richard_lemarchand_at_develop_2008 (lida: página inteira; o PDF dos slides que ela indica devolveu 404, então nada dele foi usado).

F42. Cornell CS 4152/5152, marcos technical prototype, alpha, closed beta e open beta, página de 2024 (lida pela cópia do repositório, `pesquisa-curriculos/engines.md`).

## Sem fonte conferida

- Critério de saída da pré-produção específico para engine própria (o que a engine tem de suportar antes do vertical slice). O tópico da Unidade 9 junta a regra da Cornell sobre o editor com a escolha do dono do plano; nenhuma fonte lida trata de engine própria como portão.
- Uso de branch de release e de tag por marco no controle de versão, para que cada build de marco seja reproduzível. Pertence em parte a H3, mas o critério "o build do marco pode ser refeito" não apareceu em nenhuma fonte lida.

## Lacunas

- O limite de buscas na web desta sessão foi atingido no meio do trabalho; as fontes depois disso foram abertas por URL conhecida ou achada antes. Faltou procurar crítica ao vertical slice (o slice que vira demo de marketing e consome a pré-produção) e um postmortem de jogo indie com plano de marcos explícito.
- O conteúdo dos capítulos de Lemarchand (o que exatamente é um beautiful corner, o que o apêndice A lista) não foi lido; a página da MIT Press devolveu 403 e só o sumário e a cópia do syllabus da USC estão aqui. As definições de alpha (feature e sequence complete) e beta (content complete) vêm da cópia do syllabus, não do livro.
- As seções de Keith sobre stage-gate, production debt e estágios não abriram (O'Reilly devolveu 403); só o sumário foi lido.
- Os slides de Lemarchand no Develop 2008 (404) e a cobertura do postmortem de Uncharted 2 no GDC 2010 (GameSpot e Prima com 403) não abriram; números de duração da pré-produção de Uncharted 2 ficaram de fora.
- Divergência de definição: alpha é um vertical slice jogável na CMU 53-472 e na Toronto CSC404 [F32, F11], é o jogo sem conteúdo com editor de fases na Cornell [F4], e é feature complete na Wikipedia, na USC CTIN 489 e na NYU [F20, F2, F40]. A definição mais conservadora (exige mais) é a de feature complete com sequência completa.
- Divergência de momento do first playable: no Method ele fecha a pré-produção, que custa cerca de 30% do orçamento [F13, F14]; na Wikipedia ele ocorre 12 a 18 meses antes do code release [F20]. As duas medidas não são comparáveis diretamente (fração de orçamento contra distância em meses).
- Divergência sobre o beta: só correção de bugs e nenhum asset novo na Wikipedia [F20]; arte ainda em andamento e conteúdo sendo montado na Cornell [F6]. A mais conservadora é a da Wikipedia.
- A transcrição de aula da MIT CMS.611J (2014) foi baixada pela ferramenta e convertida, mas trata de project one e equipes, não de marcos; descartada.
- A página do keynote da CMU 15-466 não abriu (certificado); o tutorial "Vertical Slice - Part Two" do Unity Learn e os slides da aula 0 da Cornell não responderam.
- Não houve fonte sobre os requisitos técnicos de certificação de console; o capítulo 34 de Lemarchand existe, mas não foi lido.
