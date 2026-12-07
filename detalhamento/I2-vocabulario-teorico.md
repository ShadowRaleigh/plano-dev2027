# I2 Vocabulário teórico

Alvo: Domínio. Precisa antes: I1. Detalhado em 06/12/2026.

## Escopo

I2 é o nó dos conceitos que explicam por que um jogo funciona: o que acontece entre as regras escritas e a experiência de quem joga. Ele cobre o problema do vocabulário de design (Church), o MDA em detalhe e as críticas que ele recebeu (DDE, a leitura de Lantz, a objeção ao formalismo), emergência e progressão no sentido de Juul e a distinção de Cook entre loops e arcs, a ideia de diversão como aprendizado (Koster, game atoms, skill atoms e skill chains), flow e o ajuste de dificuldade (Csikszentmihalyi pela leitura de Jenova Chen, e a crítica de Ventrice), meaningful play, intenção e consequência perceptível, e os modelos de motivação de jogador (autodeterminação no PENS e a dinâmica de populações de Bartle). Os números citados de páginas da web (downloads, notas de ranking, vendas) valem na data da conferência, 06/12/2026.

A fronteira com os vizinhos fica assim. I1 é dono das regras, do estado, da informação e do acaso, ou seja, do "M" do MDA; I2 começa quando as regras rodam e produzem comportamento e experiência. J1 é dono do desenho concreto do core loop e da curva de progressão e dificuldade de um jogo; I2 fica com os conceitos que justificam essas curvas (flow, skill chain, loop contra arc) e não com o ajuste numérico. J2 e J3 são donos de economia e balanceamento; aqui feedback loop aparece só como dinâmica que explica uma estética (o exemplo do Monopoly). I3 é dono do processo de playtest e iteração, M2 dos métodos de pesquisa com jogador (questionário, análise de tarefa), I6 da prática continuada de análise crítica, e N1 do vocabulário histórico e da simples identificação dos tipos de Bartle e das três camadas do MDA. L1 e L2 cuidam do ofício narrativo; a tensão entre história e intenção entra aqui só como conceito. K1 cuida de level design, incluindo Rational Level Design como técnica.

O alvo é Domínio. Na prática, a pessoa precisa conseguir: partir de uma meta de experiência escrita com vocabulário preciso (não "divertido") e derivar dinâmicas e mecânicas que a sustentem, e o contrário, partir de uma experiência observada e reconstruir a cadeia causal até as regras; dizer quando um jogo é de emergência, de progressão ou dos dois, e o que isso implica para rejogabilidade e custo de conteúdo; mapear a skill chain de um jogo e apontar onde o jogador vai travar ou se entediar; escolher entre DDA passivo e escolhas de dificuldade embutidas no gameplay; defender uma decisão de design com o framework certo e saber onde esse framework falha. Para o dono do plano, que escreve a engine em C com dados separados de comportamento, isso inclui ler o MDA e o DDE também como descrição de camadas de implementação: mecânica como representação de dados e algoritmo, dinâmica como o que o sistema faz em tempo de execução.

## Tópicos

### Unidade 1: O problema do vocabulário

- **Vocabulário formal e abstrato.** Church atribui o atraso do design em relação à tecnologia à falta de vocabulário comum: designers sabem dizer se algo é divertido, mas a análise para aí, e por isso lições de um gênero não passam para outro. Ele exige ferramentas formais (definidas com precisão, explicáveis a outro) e abstratas (não presas a um jogo): "player reward" e "player power-up curve" passam no teste; "cool stuff" e "+2 Giant Slaying Sword" não. [F2]
- **Ferramenta não é ingrediente.** Church avisa que nenhuma ferramenta torna um jogo bom por estar presente, que nem todo jogo precisa de todas e que elas podem entrar em conflito; o designer decide do que o jogo trata e usa as ferramentas, não o contrário. A lista que ele deixa em aberto (economias de recursos, aprendizado, curvas de power-up, punição e recompensa) é um programa de trabalho, não um cânone. [F2]
- **Por que o MDA pegou e as outras não.** Na aula de CMS.608 que junta Church e MDA, o professor diz que, das ferramentas formais propostas, o MDA foi praticamente a única que se firmou, e explica o motivo: ela dá ao designer uma razão de o trabalho ser difícil, porque ele controla a mecânica mas o que persegue é a estética. [F3]
- **Discurso crítico como objetivo explícito.** *Rules of Play* se organiza em "schemas" agrupados em três unidades (Rules, Play, Culture) e declara querer um discurso crítico para design: conceitos e conhecimento compartilhados, transmissíveis entre gerações de designers, que permitam crítica informada e a defesa dos jogos contra censura. [F18]
- **Classificação das ferramentas.** Horn, Cooper e Deterding, seguindo Almeida e da Silva, separam os modelos formais em quatro famílias: frameworks amplos (MDA), coleções de termos e padrões, diretrizes de design (heurísticas de jogabilidade) e linguagens de modelagem de mecânica (Machinations). Saber em que família um conceito cai diz o que ele consegue e o que não consegue responder. [F12]
- **Onde os cursos põem esse vocabulário.** O CMS.608 de 2010 dedica a sessão 3 a ideias, core dynamics, MDA e verbos (MDA e Church como leitura) e a sessão 11 a Juul sobre emergência e progressão; o CMS.300 lê Csikszentmihalyi (*Flow*, caps. 3 e 4), Bartle, Yee, MDA e Church; o plano semanal de Intro to Game Design da NYU trata flow na semana 7, junto com metas de curto e longo prazo e degenerate play. [F19, F20]

### Unidade 2: MDA em detalhe

- **Jogo como artefato, não como mídia.** A tese de fundo do MDA é que o conteúdo de um jogo é o comportamento dele, não a mídia que sai dele em direção ao jogador; por isso o consumo de um jogo é imprevisível de um jeito que livro, filme e música não são. [F1]
- **As três definições e o par regra/sistema/diversão.** O artigo decompõe o consumo em regras, sistema e "fun" e dá a cada um a contraparte de design: mecânica (componentes no nível de representação de dados e algoritmos), dinâmica (comportamento em tempo de execução das mecânicas agindo sobre a entrada do jogador e sobre a saída umas das outras ao longo do tempo) e estética (respostas emocionais desejáveis evocadas no jogador). Para quem escreve engine orientada a dados, a primeira definição é literalmente a camada de componentes e sistemas. [F1]
- **Duas direções de leitura.** Do lado do designer, mecânica gera dinâmica, que gera estética; do lado do jogador, a estética dá o tom, que aparece em dinâmicas observáveis e só por fim em mecânicas operáveis. Cada camada é uma "lente" separada mas causalmente ligada; considerar as duas direções mostra como pequenas mudanças numa camada cascateiam para as outras e puxa o design para a experiência em vez de para a lista de features. [F1]
- **Dois graus de distância.** O professor do CMS.608 resume o problema: o designer escreve as regras, elas interagem de modo muito difícil de prever, e só então surge a experiência; ele está a dois graus da coisa que quer criar, e por isso o processo só funciona com iteração. O jogador faz o caminho de volta ("por que estou sentindo isto?"), como no exemplo de Heroes of Might and Magic 3, em que a sensação de superar o outro em esperteza é rastreada até o fog of war. [F3]
- **As oito estéticas.** Sensation, Fantasy, Narrative, Challenge, Fellowship, Discovery, Expression e Submission, cada uma com uma glosa (jogo como prazer dos sentidos, faz de conta, drama, pista de obstáculos, moldura social, território inexplorado, autodescoberta, passatempo). O artigo diz que a lista não se limita a essas, e o professor do CMS.608 relata que os autores nunca a quiseram exaustiva. [F1, F3]
- **Perfis estéticos de jogos reais.** Charades: Fellowship, Expression, Challenge. Quake: Challenge, Sensation, Competition, Fantasy. The Sims: Discovery, Fantasy, Expression, Narrative. Final Fantasy: Fantasy, Narrative, Expression, Discovery, Challenge, Submission. Cada jogo persegue várias metas em proporções diferentes (Charades privilegia Fellowship; Quake, Challenge), e "Competition" aparece no perfil do Quake mesmo fora da lista de oito. [F1]
- **Modelos estéticos.** Usar a taxonomia como bússola para derivar requisitos: um jogo competitivo só funciona se os jogadores têm adversários, querem vencer e veem com clareza quem está ganhando; se não veem a condição de vitória ou acham que não podem vencer, o interesse cai. [F1]
- **Modelos dinâmicos.** Challenge nasce de pressão de tempo e jogo do oponente; Fellowship, de informação compartilhada só dentro do time ou de condições de vitória difíceis de alcançar sozinho; Expression, de sistemas de comprar, construir, editar mundo e personalizar personagem; tensão dramática, de dinâmicas que sobem, liberam e fecham. O artigo usa a distribuição de 2d6 (36 combinações) para prever quanto tempo um jogador leva para dar a volta no tabuleiro do Monopoly e avaliar mudanças de tamanho ou layout. [F1]
- **O caso Monopoly.** A dinâmica de retroalimentação positiva (quem enriquece pune os outros com eficiência crescente) faz com que só um ou poucos jogadores continuem investidos, e tensão dramática e agência se perdem. As correções propostas são mecânicas: subsídio a quem está atrás, imposto sobre quem está na frente (calculado ao passar pelo Go, ao sair da prisão ou acima de um limiar de monopólio), taxa constante para acelerar o gasto, dobrar pagamentos de monopólio, distribuir propriedades baratas ao acaso. [F1]
- **Tuning com vocabulário.** O ajuste fino vem de playtest, mas o vocabulário estético e os modelos dinâmicos dizem o que medir: um imposto que exige contas complexas pode destruir o senso de investimento por tornar difícil acompanhar quem está ganhando. [F1]
- **Mecânicas geram dinâmicas que ninguém escreveu.** Embaralhar, vazas e apostas geram blefe; armas, munição e pontos de spawn geram camping e sniping; bolas, tacos e obstáculos de água geram tacos quebrados ou afogados. [F1]
- **Não existe "mecânica de IA".** O exemplo do babysitter em três passes (tag para crianças de 3 a 7 anos com Discovery acima de Challenge e esconderijos marcados à mão; versão licenciada para 7 a 12 anos com vários bebês, pressão de tempo e estado emocional rastreado; versão de infiltração militar para 14 a 35 anos com inimigos coordenados) mostra que mudar só a meta estética obriga a criar sistemas inteiros de navegação, raciocínio e planejamento. A inteligência percebida vem da interação da lógica de IA com a lógica de gameplay, e um componente de IA não pode ser avaliado fora do efeito que produz. [F1]

### Unidade 3: Críticas e extensões do MDA

- **"Mecânica" é largo demais.** Walk, apoiado em Lantz, argumenta que no MDA "mecânica" cobre tudo o que o designer controla, inclusive arte e som, e que a representação de dados que a definição inclui é muitas vezes estética, o que cria conflito interno de termos. [F5]
- **Narrativa não cabe.** Pela leitura de Walk, narrativa não é só mecânica, não é dinâmica e não se encaixa na definição de estética; o MDA também não trata da experiência ao longo do tempo nem do conflito. Ele credita ao MDA o mérito de ter isolado a dinâmica como camada própria. [F5]
- **"Estética" é palavra carregada, e a ordem sugere linha do tempo.** O termo tem vários sentidos filosóficos e se confunde com direção de arte; a sequência M, D, A pode ser lida como etapas, quando tudo acontece ao mesmo tempo. [F5]
- **DDE: Design, Dynamics, Experience.** Design se divide em blueprint (mundo conceitual, regras em notação livre, guias de arte, narrativa, personagem e som), mechanics (implementação em código: arquitetura, entrada e saída, objetos, regras, invisível ao jogador) e interface (tudo que comunica o mundo, inclusive feedback, diegético ou não). Dynamics continua sendo o comportamento em execução, controlado só indiretamente; Experience é a jornada do jogador em três camadas: sensorial, emocional e intelectual. A separação entre blueprint, implementação e interface é a que um programador de engine reconhece de imediato. [F5]
- **O jogo como antagonista.** O DDE trata a dinâmica do jogo como antagonista do "player-subject" (conceito de Sicart), o que permite ler o jogo como narrativa e nomear o risco do descompasso entre história embutida e experiência jogada (ludonarrative disconnect, de Hocking). [F5]
- **O limite do formalismo.** O professor do CMS.608 lembra que "formal" vem também de análise da forma, e que analisar só o sistema fechado ignora com quem, onde e para quê se joga: xadrez contra um estranho, contra o pai ou no clube são experiências diferentes, e o sucesso de jogos sociais de Facebook se explica por uma função de pertencimento que nenhuma análise de mecânica captura. Ludologia e narratologia são, as duas, estruturalistas. [F3]
- **A mesma crítica na resenha de *Rules of Play*.** A resenha da York nota que o conceito central do livro aparece com força nas unidades Rules e Play e quase some na unidade Culture, e atribui isso à definição mecanicista e individual de meaningful play, que fica menos sustentável quando o jogo é analisado em contexto social. [F18]

### Unidade 4: Emergência, progressão, loops e arcs

- **Duas estruturas de desafio.** Juul define emergência como poucas regras que se combinam em muitas variações, para as quais o jogador cria estratégias (estrutura "primordial", de cartas, tabuleiro, ação e estratégia), e progressão como um conjunto predefinido de ações que o jogador executa para terminar o jogo (entrada histórica via aventura; controle de sequência pelo designer, com o risco do "trilho"). [F4]
- **Guia de estratégia contra detonado.** A regra prática de Juul: jogos de emergência têm guias de estratégia (regras de bolso, truques gerais), são rejogáveis e geram torneios; jogos de progressão têm walkthroughs (listas de ações), podem ser terminados e têm baixa rejogabilidade. [F4]
- **Emergência forte e fraca.** Juul usa a distinção de Bedau: emergência forte é, em princípio, não derivável do nível inferior; fraca é derivável, mas só por simulação. A emergência de jogos é do tipo fraco, e é isso que torna simulação e playtest obrigatórios. [F4]
- **A emergência dos designers não é a dos cientistas.** Harvey Smith chama de emergente o comportamento que o designer não previu e separa emergência desejável de indesejável, com o mine climbing de Deus Ex como exemplo. Juul responde que isso é derivável das regras e que "o designer não previu" não serve de critério. [F4]
- **Três tipos de emergência.** Interação de regras (rocket jump no Quake III, mine climbing no Deus Ex; não é emergência no sentido técnico), combinação (o leque de estados e partidas que o conjunto de regras permite) e estratégias emergentes, inclusive regras de bolso, trabalho de equipe em Counter-Strike, vantagem de grupo em EverQuest e estratégias dominantes completas. [F4]
- **Emergência não é liberdade total.** Partidas de Counter-Strike quase sempre têm tiroteio e de Monopoly sempre terminam em falência, embora nenhuma regra diga isso; um jogo cujas únicas estratégias ótimas são enfadonhas é considerado enfadonho. [F4]
- **Estrutura dupla.** EverQuest é um jogo de emergência com estruturas de progressão embutidas (as quests de NPC), e a cooperação e as sessões longas em grupo resultam do que a boa estratégia exige, não de regra explícita. Juul liga essa dupla estrutura aos MUDs de Bartle e Trubshaw (1978 a 1980). [F4]
- **Loop e arc.** Cook chama de loop a estrutura que se repete (modelo mental do jogador, ação, sistema, feedback que atualiza o modelo) e de arc a mesma estrutura sem repetição, "um loop quebrado do qual se sai na hora", como ler um livro. Loops entregam valor quando exercitados e constroem "sabedoria"; arcs entregam uma carga de feedback evocativo (o "99%" do valor) e perdem valor na segunda exposição. [F13]
- **A esteira de conteúdo.** Sequência de arcs prolonga retenção, mas quem depende disso fica preso ao content treadmill: parou de produzir conteúdo, o negócio cai. O "Golden Path" de um nível é outro nome para arc. Para um estúdio pequeno, a escolha entre jogo de loops e jogo de arcs é também uma escolha de custo de produção. [F13]
- **Exercício de desemaranhar.** Cook propõe tirar de um jogo tudo o que é arc (puzzles, missões, sequências narrativas, o que é vencível ou chato de repetir) e relata que quase sempre sobra um jogo jogável, porque arcs raramente são elementos críticos. A pergunta de trabalho é "o que se repete e o que não se repete?". [F13]

### Unidade 5: Diversão como aprendizado, atoms e skill chains

- **Padrão e esgotamento.** No excerto do livro de Koster, os filhos dele descobrem que todo jogo da velha bem jogado empata; as notas registram 125.168 partidas possíveis. Jogo fácil demais entedia, difícil demais também, e um jogo de digitação perde a graça quando todo o conteúdo foi visto. É o argumento central do livro: o tédio chega quando o padrão foi absorvido. [F8]
- **Diversão é aprender, com ressalvas.** Na palestra de dez anos depois, Koster liga diversão a dopamina (previsão de recompensa, reforço de aprendizado e memória), sugere que talvez seja mais curiosidade do que aprendizado, separa diversão de "delight" e lista razões legítimas para jogar fora da teoria (meditação, conforto, história, treino de torneio). Ele também afirma que brincadeiras de faz de conta têm mais regras que Candy Land, não menos. O livro, segundo o artigo, ainda vendia cerca de 4.000 exemplares por ano. [F9]
- **Quatro mecânicas de base.** Koster propõe que jogos giram em torno de resolver problemas por heurística, entender pessoas e relações sociais, dominar movimento físico e explorar a dificuldade humana de estimar probabilidade, e diz que são fundamentalmente matemáticas, daí a pergunta de como fazer um jogo sobre "o gosto de um pêssego". [F9]
- **Game atoms com entradas e saídas.** No texto de 2004, Koster define o atom como subsistema com entradas e saídas, encadeável em "moléculas" que também precisam cumprir os critérios, aninhável e diagramável como grafo dirigido; o escopo de um jogo é a contagem de atoms. Ele já avisa que o texto não representa mais o que pensa sobre gramática de jogo. [F10]
- **Os nove requisitos e o problema da maestria.** Preparação, senso de lugar, core mechanic sólido, variedade de desafios, variedade de habilidades, habilidade no uso, feedback variável, tratar o mastery problem (jogador forte não deve ganhar muito com conteúdo fácil; para Koster, a única correção eficaz é tornar o conteúdo baixo inútil para ele) e falha com custo. A análise mostra checkers como atom de jogada sem habilidade (unidade atômica) dentro do atom de partida, e crafting de MMO sem core mechanic nem habilidade. [F10]
- **Skill atom em cinco partes.** No modelo de Cook, como resumido por Horn, Cooper e Deterding, um skill atom é um loop entre jogador e jogo com ação (invocar uma mecânica), simulação (o jogo processa a regra e muda o estado), feedback (o jogo informa), desafio (os parâmetros que tornam a ação mais fácil ou difícil) e síntese (o jogador atualiza o modelo mental e melhora a habilidade). Simulação é exatamente o estado e a regra de I1; síntese é o que I2 acrescenta. [F12, F14]
- **Skill chains.** Atoms se organizam em grafos dirigidos pela ordem em que as habilidades dependem umas das outras (equipar a arma antes de mirar), e a cadeia termina em habilidades pré-existentes que o designer pode supor, como mover e clicar o mouse. É o único modelo de atoms que trata a ordem diacrônica de aprendizagem, não só a relação sincrônica entre sistemas. [F12]
- **Cadeia ou aninhamento.** Koster acha os diagramas de Cook lineares demais: atoms podem ser paralelos, encadeados ou componentes de outros, e a escada vai de apertar botão a pular, a pular numa saliência, a cruzar um cânion, a cruzar cinquenta cânions para salvar a princesa. Os dois concordam que grafo dirigido representa aninhamento e que a diferença é sobretudo de design de informação. [F11]
- **Skill chains são hipóteses.** Horn, Cooper e Deterding mostram que Cook e Deterding não dizem como chegaram às cadeias que publicam (no fundo, avaliação de especialista) e propõem análise cognitiva de tarefa com stimulated recall: 30 minutos de jogo, 30 de entrevista com o vídeo, codificação de cada ação que exibe os cinco elementos. No caso de Paradox, os cinco primeiros transcritos acharam quase todos os atoms; cada um seguinte acrescentou cerca de um. A cadeia de Tetris de Cook e a de Paradox saem "achatadas", com muitas habilidades de interface e poucas dependências. [F12]
- **Rational Level Design como uso do mesmo modelo.** RLD parte de flow: identifica os atoms e os parâmetros que regulam a dificuldade de cada um (distância e velocidade do inimigo para "atirar"), monta a sequência de fases introduzindo mecânicas e subindo parâmetros, e usa taxa de falha em playtest como medida. Diferente de skill chain, não modela dependência entre habilidades. [F12]

### Unidade 6: Flow e dificuldade

- **Os oito componentes de Csikszentmihalyi.** Atividade desafiadora que exige habilidade, fusão de ação e consciência, metas claras, feedback direto, concentração na tarefa, senso de controle, perda da autoconsciência e transformação do tempo; nem todos são necessários. Chen reduz a três elementos de jogo: o jogo é recompensador em si, o desafio casa com a habilidade e o jogador sente controle pessoal. [F6]
- **Flow zone e entropia psíquica.** No diagrama de Chen, pequenos desvios da expectativa são tolerados numa faixa segura; desvio grande vira ansiedade ou tédio e quebra o flow. Jogadores diferentes têm zonas diferentes, e um desenho calibrado para o jogador médio falha com o hardcore e com o novato (o tiro em FPS é trivial para um e duro o bastante para expulsar o outro logo no começo). [F6]
- **DDA passivo e seus quatro problemas.** O DDA orientado ao sistema (jogador, monitor, análise, sistema de jogo) não tem dado direto sobre o que o jogador sente; mede desempenho objetivo quando flow é subjetivo (quem se diverte pulando em Super Mario Bros. sem terminar fases); interpreta por suposição (morrer em GTA não significa falta de habilidade); e depende de preferências fixadas pelo designer. Chen registra ainda que poucas empresas implementaram DDA e menos ainda o lançaram, citando Arey e Wells (2001). [F6]
- **DDA ativo e escolha embutida.** A alternativa é dar ao jogador uma rede de atividades e dificuldades para navegar o próprio flow, o que também atende ao senso de controle. Como escolhas frequentes interrompem quem está em flow e monitores que achem o momento certo não existem, as escolhas precisam estar dentro do gameplay, até virarem intuitivas. [F6]
- **flOw como implementação.** Só nadar e comer; 20 níveis, cada um com criaturas novas; o jogador escolhe que comida comer para descer a níveis mais difíceis ou voltar a mais fáceis, pode pular um nível, e morrer devolve ao nível anterior. O protótipo em Flash 8 passou de 350.000 downloads nas duas primeiras semanas e foi ao Experimental Gameplay Workshop da GDC 2006; não há comparação publicada com e sem DDA. [F6]
- **Flow sem dificuldade.** Ventrice argumenta que reduzir flow a dificuldade equilibrada não explica The Sims nem máquinas de caça-níquel, e que para o especialista o desafio real é de nível mais alto (expressão, superar o oponente). Ele propõe três aspectos: um fluxo de escolhas aprendidas e automáticas, um fluxo de escolhas subjetivas e criativas, e uma fonte de crescimento, que pode ser aprendizado, ordem ou conexões. [F7]
- **Flow em cronograma de curso.** O GAMES 3710 de Utah (Fall 2018) dá curva de dificuldade, flow e narrativa juntos na semana 13, já com o demo em produção; o plano semanal da NYU põe flow ao lado de recompensas positivas e negativas e de exploits. Isso mostra onde o conceito é cobrado: no ajuste de um jogo que já existe. [F22, F20]

### Unidade 7: Meaningful play, intenção e consequência

- **Intenção, consequência perceptível e história.** Church define intenção como montar um plano próprio e executável em resposta à situação e às opções de jogo; consequência perceptível como reação clara do mundo à ação; história como o fio, do designer ou do jogador, que liga os eventos e empurra para o fim. Mario 64 junta as duas primeiras: controles e física consistentes, power-ups introduzidos devagar, e quando o plano falha o jogador entende por quê. [F2]
- **Consequência que parece acaso.** Em RPG, uma emboscada depois de dormir na estalagem parece aleatória, e um encontro com bandidos depois de uma bifurcação parece consequência de uma escolha invisível. Consequência funciona quando presa a uma ação intencional. [F2]
- **Ferramentas em tensão.** Aventuras apoiadas em história dão pouca intenção; o designer ganha controle sobre momentos roteirizados e tira controle do jogador. Jogos de esporte e combate de RPG têm uma camada estatística em que a mesma entrada dá resultados diferentes, o que mantém a intenção mas enfraquece a consequência percebida. Os RPGs da Square dão a cada ferramenta um domínio (história linear contada, combate com intenção); Tekken apoia intenção e consequência com movimentos visíveis e consistentes. [F2]
- **Meaningful play.** Salen e Zimmerman tratam meaningful play como a meta do design e a definem como o processo pelo qual o jogador age dentro do sistema projetado e o sistema responde; o conceito volta na relação com o acaso, no acoplamento estreito entre ação e resultado e na complexidade das regras. [F18]
- **Testar se existe decisão significativa.** No exercício de corrida com dado e fichas do CMS.608, a estética relatada é tensão e a pergunta intelectual "há decisão significativa aqui, e qual é a certa?". Os alunos acham a estratégia ótima: quem está atrás rola o dado para aumentar a variância, quem está na frente gasta ficha para reduzi-la. A decisão existe, mas é resolvível, e a experiência murcha depois disso. [F3]
- **Tensão dramática como dinâmica fabricada.** O mesmo exercício usa o "efeito American Gladiators": um obstáculo lento (a rede de carga) faz a distância entre líder e perseguidor parecer encolher sem que a posição relativa mude, e a tirolesa reabre a vantagem; o vencedor quase sempre é quem chegou primeiro à rede. Abrir e fechar a distância é uma dinâmica que nenhuma regra escreve, e serve a uma estética de tensão. [F3]

### Unidade 8: Motivação e tipos de jogador

- **Competência, autonomia e relação.** Ryan, Rigby e Przybylski aplicam a teoria da autodeterminação em quatro estudos: autonomia e competência percebidas no jogo se associam a diversão, preferência de jogo futuro e mudança de bem-estar; em MMO, relação (relatedness) prediz diversão e jogo futuro de forma independente. [F15]
- **Controle intuitivo como preço de entrada.** No PENS, controle intuitivo só aumenta a motivação via competência e autonomia; no estudo 2 ele previu resultado apenas no jogo preferido. Os autores dizem que o controle é o porteiro da experiência, não a experiência. [F15]
- **O caso Zelda contra A Bug's Life.** Com 50 estudantes jogando 40 minutos cada um, Ocarina of Time (97,8% no gamerankings) superou A Bug's Life (56,6%) em diversão, preferência e presença, e a diferença foi explicada por autonomia e competência; controle intuitivo não diferiu, porque ambos tinham controles simples. No estudo 1, com Mario 64 e 88 participantes, só competência previu quem escolheu continuar no jogo-alvo. [F15]
- **Modelo de necessidade contra tipologia.** No estudo 4, com uma comunidade de jogadores de MMO (cerca de 730 respondentes pelos graus de liberdade relatados), as medidas de autonomia, competência e relação acrescentaram variância às motivações de Yee (achievement, social, immersion); achievement previu horas por semana mas piora de humor depois de jogar. Rigby argumenta que tipologias como as de Bartle e Yee refletem a estrutura dos jogos existentes, não motivos de base. [F15]
- **Bartle como sistema dinâmico.** Além dos quatro tipos e dos dois eixos (agir ou interagir; jogadores ou mundo), Bartle descreve populações que se afetam: killers dependem de achievers como vítimas, socializers são os mais voláteis e os mais sensíveis ao número de killers, explorers são estáveis. Há quatro configurações estáveis (equilíbrio killer-achiever, dominância social, mistura equilibrada rara e robusta, servidor vazio), e empurrar demais para um quadrante transforma o MUD em aventura solo, livro online, chat ou arcade. [F16]

### Unidade 9: Do vocabulário ao projeto

- **A experiência mora na mente do jogador.** O sumário de Schell encadeia designer, experiência, local, jogo, elementos, tema, ideia, iteração e jogador, e só no capítulo 13 chega a "algumas coisas são mecânicas"; o capítulo 17 trata de curvas de interesse como forma de julgar experiências. O livro oferece mais de cem conjuntos de perguntas (as lentes) para olhar o jogo de vários ângulos. É o mesmo movimento do MDA: começar pela experiência. [F17]
- **Experience-driven contra feature-driven.** O MDA recomenda começar a investigação pela estética, passar à dinâmica e terminar na mecânica, e diz que pensar no jogador puxa o projeto para a experiência em vez das features. Na prática, isso é escrever a meta estética antes da lista de sistemas e julgar cada sistema pelo que ele produz. [F1]
- **Vocabulário em exercício avaliado.** O CTIN 541 da USC dá 15 pontos de 100 a um protótipo de meaningful play e põe meaningful play, valores nas mecânicas e agência em semanas próprias; o CMS.608 tem sessão sobre conhecer jogadores com Bartle; o 53-471 da CMU recomenda Schell como único livro. O vocabulário é cobrado em protótipo, não em prova. [F21, F19, F23]

## Como aparece na prática

- Monopoly analisado pelo MDA → uma dinâmica de retroalimentação positiva mata a tensão, e as correções são mecânicas com limiar e momento definidos (Go, prisão, valor do monopólio). [F1]
- O babysitter de Hunicke em três versões → trocar a meta estética e o público muda a arquitetura da IA inteira, de caminhos fixos a agentes com percepção e coordenação. [F1]
- Deus Ex e Quake III → mine climbing e rocket jump como interação de regras não prevista, que a equipe pode acolher ou corrigir. [F4]
- EverQuest → emergência com progressão embutida; a sessão longa em grupo vem da estratégia ótima, não de regra. [F4]
- flOw → DDA ativo por escolha de comida e de profundidade, 20 níveis, penalidade mínima por morte; mais de 350.000 downloads em duas semanas. [F6]
- Half-Life e o "Golden Path" → arcs dentro de níveis; jogos de varejo favoreciam arcs, arcade e compras in-app favorecem loops. [F13]
- Paradox (jogo de computação humana) → skill chain levantada empiricamente com análise de tarefa; saturação rápida, cadeia achatada. [F12]
- Mario 64 → intenção e consequência perceptível (Church) e, sete anos depois, competência percebida como preditor de continuar jogando (PENS). [F2, F15]
- Zelda: Ocarina of Time contra A Bug's Life → necessidades de autonomia e competência explicam a diferença de preferência entre dois jogos do mesmo gênero. [F15]
- MUDs → a proporção entre tipos de jogador define se o servidor vira "gamelike", social ou vazio. [F16]
- Corrida com dado no CMS.608 → a estratégia ótima de variância mostra uma decisão significativa que se resolve e deixa de interessar. [F3]

## Armadilhas e erros comuns

- Usar "fun" e "gameplay" como palavras finais da análise; o MDA nasce para substituir essas palavras por uma taxonomia dirigida. [F1, F2]
- Tratar as oito estéticas como lista fechada; os próprios autores não a quiseram exaustiva e usam Competition fora dela. [F1, F3]
- Ler M, D e A como etapas de produção ou linha do tempo. [F5]
- Pôr arte, som e narrativa dentro de "mecânica" sem perceber que o termo foi esticado. [F5]
- Chamar de emergência qualquer coisa que o designer não previu; boa parte é interação de regras derivável. [F4]
- Montar a retenção de um jogo pequeno sobre arcs e cair na esteira de conteúdo. [F13]
- Publicar uma skill chain tirada da cabeça como se fosse observação de jogador. [F12]
- Igualar flow a dificuldade equilibrada e ignorar crescimento e escolha criativa. [F7]
- Implementar DDA passivo que mede desempenho e infere sentimento; morrer não quer dizer falta de habilidade. [F6]
- Oferecer escolha de dificuldade em menu que interrompe o flow em vez de embutir a escolha no gameplay. [F6]
- Confiar em controle intuitivo para segurar o jogador; sem competência e autonomia ele não motiva. [F15]
- Analisar só o sistema fechado e esquecer quem joga, onde e com quem. [F3, F18]
- Deixar consequência estatística apagar a intenção do jogador sem compensação. [F2]

## Fora do alvo

- Regras constitutivas, estado, informação e acaso como sistema formal: I1.
- Desenho concreto e ajuste de core loop, curva de progressão e curva de dificuldade de um jogo específico: J1.
- Modelagem de economia, feedback loops com Machinations e balanceamento numérico: J2 e J3.
- Condução de playtest e ciclo de iteração: I3.
- Métodos de pesquisa com jogador (aplicar PENS, questionário, análise cognitiva de tarefa como procedimento): M2.
- Diário e prática continuada de análise crítica: I6.
- Identificação histórica dos tipos de Bartle e das três camadas do MDA, Caillois e linhagens: N1.
- Ludonarrativa como ofício (estrutura de história, narrativa ambiental): L1 e L2.
- Rational Level Design aplicado à sequência de fases: K1.
- Implementação de DDA e de agentes de IA em código: F1 a F3.

## Livros e materiais para fichar

| Obra | Capítulos ou partes | Unidades | Por que esta |
|---|---|---|---|
| Hunicke, LeBlanc, Zubek, "MDA: A Formal Approach to Game Design and Game Research" (2004) | Artigo inteiro (5 páginas) | 2, 3, 9 | Texto-base lido em MIT CMS.608 e CMS.300; curto, com casos (Monopoly, babysitter) que servem de modelo de análise |
| Church, "Formal Abstract Design Tools" (Game Developer, 1999) | Artigo inteiro | 1, 7 | Lido junto com o MDA no CMS.608; origem de intenção e consequência perceptível |
| Juul, "The Open and the Closed: Games of Emergence and Games of Progression" (2002) | Artigo inteiro | 4 | Leitura da sessão 11 do CMS.608; definição de emergência mais precisa que a dos designers |
| Cook, "Loops and Arcs" (Lost Garden, 2012) | Post inteiro | 4 | Complementa Juul com o custo de produção de cada estrutura, relevante para estúdio pequeno |
| Horn, Cooper, Deterding, artigo sobre análise cognitiva de tarefa para skill chains (CHI PLAY 2017) | Seções de trabalho relacionado e método | 5 | Melhor resumo acessível do skill atom de Cook e de RLD, com crítica de método |
| Chen, *Flow in Games* (tese de mestrado, USC, versão web) | Abstract, Foundation, Design Flow, Implement Flow | 6 | Fonte primária de DDA ativo com caso implementado |
| Koster, *A Theory of Fun for Game Design* (2ª ed., 2013) | Sumário não aberto (só o excerto do site e capítulos confirmados por busca) | 5 | Livro obrigatório do FILM 3710 de Utah (2017) e citado em Cornell |
| Schell, *The Art of Game Design: A Book of Lenses* (3ª ed.) | Caps. 2, 10 a 14, 17 (sumário aberto) | 6, 8, 9 | Recomendado no 53-471 da CMU; curvas de interesse e motivação em capítulos próprios |
| Salen e Zimmerman, *Rules of Play* (2003) | Sumário não aberto; a resenha aponta a definição de meaningful play nas pp. 34 a 37 | 1, 7 | Texto de NYU, USC e Cornell; dono do conceito de meaningful play |
| Ryan, Rigby, Przybylski, "The Motivational Pull of Video Games" (Motivation and Emotion, 2006) | Introdução, estudos 1, 2 e 4 | 8 | Dado empírico com jogos nomeados; contraponto a tipologias |
| Bartle, "Hearts, Clubs, Diamonds, Spades" (1996) | Seções sobre interação entre tipos e configurações estáveis | 8 | Lido no CMS.608 e CMS.300; a parte dinâmica é a que quase ninguém cobra |
| Walk, "From MDA to DDE" (Game Developer, 2015) | Post inteiro | 3 | Crítica mais estruturada ao MDA acessível sem paywall |

## Fontes

F1. Robin Hunicke, Marc LeBlanc, Robert Zubek, "MDA: A Formal Approach to Game Design and Game Research", workshop da GDC 2001 a 2004 (artigo de 2004). https://users.cs.northwestern.edu/~hunicke/MDA.pdf (lida; artigo inteiro, convertido de PDF). De onde saiu: definições, duas perspectivas, oito estéticas, perfis de Charades, Quake, The Sims e Final Fantasy, modelos estéticos e dinâmicos, 2d6, Monopoly, tuning, babysitter em três passes.

F2. Doug Church, "Formal Abstract Design Tools", Game Developer, 1999. https://www.gamedeveloper.com/design/formal-abstract-design-tools (lida; página inteira). De onde saiu: problema do vocabulário, critérios formal e abstrato, intenção, consequência perceptível, história, Mario 64, RPGs, jogos de esporte, Tekken, tensões entre ferramentas.

F3. MIT OpenCourseWare, CMS.608 Game Design, Fall 2010, transcrição da aula 3. https://ocw.mit.edu/courses/cms-608-game-design-fall-2010/_NvBNFDldV4_transcript.pdf (lida; cerca de dois terços da transcrição, convertida de PDF). De onde saiu: por que o MDA pegou, dois graus de distância, oito estéticas não exaustivas, Heroes of Might and Magic 3, crítica ao formalismo, exercício de corrida com dado, efeito American Gladiators.

F4. Jesper Juul, "The Open and the Closed: Games of Emergence and Games of Progression", 2002. https://www.jesperjuul.net/text/openandtheclosed.html (lida; página inteira). De onde saiu: definições, Bedau, Harvey Smith e Deus Ex, três tipos de emergência, Counter-Strike e Monopoly, EverQuest, guia contra walkthrough.

F5. Wolfgang Walk, "From MDA to DDE", Game Developer (blog), 2015. https://www.gamedeveloper.com/design/from-mda-to-dde (lida; página inteira). De onde saiu: críticas ao MDA, leitura de Lantz, modelo DDE, player-subject, ludonarrative disconnect.

F6. Jenova Chen, *Flow in Games*, tese de mestrado, USC, versão web. https://jenovachen.info/abstract, https://www.jenovachen.info/foundation, https://www.jenovachen.info/design-flow, https://www.jenovachen.info/implement-flow (lidas; quatro seções; conclusão e bibliografia não abertas). De onde saiu: oito componentes, três elementos, flow zone, DDA passivo e ativo, escolhas embutidas, flOw (20 níveis, 350.000 downloads, GDC 2006). Números conferidos em 06/12/2026.

F7. Tony Ventrice (autoria conforme resultado de busca), "Gamification dynamics: flow and art", Game Developer. https://gamedeveloper.com/design/gamification-dynamics-flow-and-art (lida; página inteira). De onde saiu: crítica de flow como dificuldade equilibrada, Sims e caça-níquel, modelo de três aspectos.

F8. Raph Koster, *A Theory of Fun for Game Design*, excerto oficial. https://theoryoffun.com/excerpt.shtml (lida; excerto com prefácios, prólogo e capítulo 1). De onde saiu: jogo da velha, 125.168 partidas, tédio por excesso e falta de dificuldade.

F9. Game Developer, "Raph Koster's Theory of Fun, ten years on", relato da palestra de 2012. https://gamedeveloper.com/design/raph-koster-s-theory-of-fun-ten-years-on (lida; página inteira). De onde saiu: aprendizado e dopamina, curiosidade, faz de conta com mais regras, quatro mecânicas de base, cerca de 4.000 exemplares por ano. Conferido em 06/12/2026.

F10. Raph Koster, "An atomic theory of fun game design" (texto de 2004 republicado no blog). https://www.raphkoster.com/?p=4090 (lida; página inteira). De onde saiu: atoms com entradas e saídas, moléculas, nove requisitos, mastery problem, checkers, crafting de MMO.

F11. Raph Koster, "Cooking up Chemistry", 2007. https://www.raphkoster.com/2007/07/23/cooking-up-chemistry/ (lida; página inteira). De onde saiu: cadeia contra aninhamento, escada do pulo ao resgate da princesa.

F12. Britton Horn, Seth Cooper, Sebastian Deterding, artigo sobre análise cognitiva de tarefa para levantar skill chains, CHI PLAY 2017 (DOI 10.1145/3116595.3116640). https://eprints.whiterose.ac.uk/120653/1/Horn_Cooper_Deterding_CTAGAMES.pdf (lida; introdução, trabalho relacionado, método e partes da discussão, convertida de PDF). De onde saiu: quatro famílias de modelos formais, cinco elementos do skill atom, skill chains, RLD, método com stimulated recall, saturação, cadeias achatadas.

F13. Daniel Cook, "Loops and Arcs", Lost Garden, 2012. https://lostgarden.com/2012/04/30/loops-and-arcs/ (lida; página inteira). De onde saiu: loop e arc, esteira de conteúdo, Golden Path, Half-Life, exercício de desemaranhar.

F14. Game Developer, nota sobre "The Chemistry of Game Design" de Daniel Cook, 2007. https://www.gamedeveloper.com/pc/feature-the-chemistry-of-game-design- (lida; só o resumo; o artigo completo não abriu). De onde saiu: a existência de skill atoms, skill chains e burnout como conceitos do artigo.

F15. Richard M. Ryan, C. Scott Rigby, Andrew Przybylski, "The Motivational Pull of Video Games: A Self-Determination Theory Approach", Motivation and Emotion, 2006. https://selfdeterminationtheory.org/SDT/documents/2006_RyanRigbyPrzybylski_MandE.pdf (lida; resumo, introdução, estudos 1 e 2 e discussão do estudo 4, convertida de PDF). De onde saiu: competência, autonomia, relação, controle intuitivo, presença, Mario 64 com 88 participantes, Zelda contra A Bug's Life, comparação com Yee.

F16. Richard A. Bartle, "Hearts, Clubs, Diamonds, Spades: Players Who Suit MUDs", 1996. https://mud.co.uk/richard/hcds.htm (lida; página inteira). De onde saiu: interação entre tipos, configurações estáveis, overbalancing.

F17. Routledge, página de Jesse Schell, *The Art of Game Design: A Book of Lenses*, 3ª ed. https://www.routledge.com/The-Art-of-Game-Design-A-Book-of-Lenses-Third-Edition/Schell/p/book/9781138632059 (lida; sumário e descrição; título do capítulo 6 não aparece). De onde saiu: ordem dos capítulos, curvas de interesse, mais de cem conjuntos de perguntas.

F18. Resenha de *Rules of Play* hospedada em York University (pasta "playces/nicksmetatext"; autor não identificado no texto extraído). https://www.yorku.ca/playces/nicksmetatext/salenzimmermanreview.pdf (lida; texto inteiro, convertido de PDF). De onde saiu: schemas e unidades, objetivo de discurso crítico, definição de meaningful play com páginas, ausência do conceito na unidade Culture.

F19. `pesquisa-curriculos/cursos-abertos.md`: MIT CMS.608 (2010 e 2014), CMS.300 (2011), Cornell CS/INFO 3152 (lida pela cópia do repositório). De onde saiu: sessões 3, 11 e 12 do CMS.608, leituras do CMS.300, livros de Cornell.

F20. `pesquisa-curriculos/nav-nyu-syllabi-publicos.md`: plano semanal de Intro to Game Design da NYU (lida pela cópia do repositório). De onde saiu: semana 7 com flow, metas e degenerate play; leitura de LeBlanc "Dramatic Game Dynamics" na semana 6.

F21. `pesquisa-curriculos/usc.md`: CTIN 541, Fall 2012 (lida pela cópia do repositório). De onde saiu: protótipo de meaningful play com 15 pontos, semanas de meaningful play e agência.

F22. `pesquisa-curriculos/utah-eae.md`: GAMES 3710 Fall 2018 e FILM 3710 Fall 2017 (lida pela cópia do repositório). De onde saiu: semana 13 com curva de dificuldade e flow; Koster obrigatório e Schell sugerido.

F23. `pesquisa-curriculos/cmu-etc.md`: CMU 53-471 (lida pela cópia do repositório). De onde saiu: Schell como único livro recomendado.

Só citadas, sem abrir: Frank Lantz, post "MDA" (2015), citado em F5; Lana Polansky, "On Genre and the Ludic Device" (2015), citado em F5; Walk, Görlich e Barrett, capítulo DDE em *Game Dynamics* (Springer, 2017); Harvey Smith (2001), citado em F4; Csikszentmihalyi, *Flow* (1990), citado em F6 e F19; Arey e Wells (2001), citado em F6; Jenova Chen, "Flow in Games (and Everything Else)", Communications of the ACM 50(4), 2007 (página retornou 403); Sweetser e Wyeth, "GameFlow" (2005), visto só em resultado de busca; Nicole Lazzaro, "Why We Play Games" (certificado do site expirado); Marc LeBlanc, "Dramatic Game Dynamics", citado em F20; Daniel Cook, "The Chemistry of Game Design" (2007), artigo completo não abriu.

## Sem fonte conferida

- **Discernível e integrado.** A formulação de *Rules of Play* em que a relação entre ação e resultado precisa ser discernível (o jogador percebe o efeito) e integrada (o resultado pesa no contexto maior do jogo), e a distinção entre sentido descritivo e avaliativo de meaningful play. Só apareceu em resultados de busca; nenhuma página com o texto abriu.
- **GameFlow.** O modelo de Sweetser e Wyeth com oito elementos (concentração, desafio, habilidades, controle, metas claras, feedback, imersão, interação social) como heurística de avaliação. Só visto em resultado de busca.
- **Quatro chaves de Lazzaro.** Hard fun, easy fun, serious fun e people fun, com fiero como emoção do desafio vencido. Site com certificado expirado.
- **Curva de interesse de Schell.** O conteúdo do capítulo 17 (forma da curva, gancho, picos) não foi lido; só o título.

## Lacunas

- A cota de buscas na web acabou no meio do trabalho; várias rotas ficaram sem segunda tentativa (Game Design Concepts de Schreiber, texto de Lantz, texto original de Harvey Smith, outras ementas com aula de MDA).
- *Rules of Play* (página da MIT Press, 403) e *A Theory of Fun* (capítulos no O'Reilly, 403) não tiveram sumário aberto; o que se sabe de meaningful play vem da resenha da York (F18).
- O artigo de Chen na CACM (403) e o PDF do GameFlow (403 e 404) não abriram. O site de LeBlanc (algorithmancy) e o de Lazzaro têm certificado expirado. A resenha de Järvinen em Game Studies recusou conexão.
- O artigo completo "The Chemistry of Game Design" não abriu (404 no Lost Garden; só resumo no Game Developer). O skill atom foi lido pela descrição de Horn, Cooper e Deterding (F12), que lista cinco elementos; outras fontes secundárias podem listar de outro jeito.
- A autoria de F7 veio de resultado de busca, não da página lida.
- O número de respondentes do estudo 4 do PENS (cerca de 730) foi inferido dos graus de liberdade relatados no texto, não de uma contagem declarada.
- Fontes discordam no sentido de "emergência": Harvey Smith usa o comportamento não previsto pelo designer; Juul exige não derivabilidade e classifica o caso de Smith como interação de regras (F4). O detalhamento segue Juul e registra Smith.
- Fontes discordam sobre flow: Chen o define como equilíbrio dinâmico entre desafio e habilidade (F6); Ventrice diz que essa definição deixa de fora atividades sem dificuldade (F7).
