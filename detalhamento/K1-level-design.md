# K1 Level design

Alvo: Domínio. Precisa antes: I3, D4. Detalhado em 06/12/2026.

## Escopo

K1 cobre o trabalho de transformar as mecânicas de um jogo em espaço jogável: escrever o objetivo de experiência de um nível, desenhar a planta (parti, bubble diagram, critical path), fixar métricas e escala, montar e testar o blockout, ensinar uma mecânica só com a geometria e a ordem dos desafios, orientar o jogador sem seta nem texto (luz, hierarquia de circulação, recompensas como trilha, linhas de visão), compor encontros (entrada na arena, paleta de inimigos, padrões espaciais de vantagem e combate em massa) e controlar o ritmo do nível (rhythm groups, beats, curva de intensidade, tensão e alívio). Fecha com o ciclo de playtest e ajuste do próprio nível e com o mínimo que o nível precisa ser como dado dentro da engine própria do dono do plano. As fontes tratam 2D (plataforma) e 3D (FPS, ação em terceira pessoa); o nó cobre os dois.

A fronteira com os vizinhos, por código. D4 é dono do controle, da câmera e do personagem; K1 recebe os números que saem dali (altura de pulo, velocidade, largura do personagem) e os transforma em métricas de construção. M3 é dono do game feel; K1 só usa o resultado. I3 é dono do processo iterativo em geral e M2 do playtest formal com roteiro, questionário e telemetria; K1 fica com o que é próprio do nível: o que observar num blockout, onde o jogador se perdeu, onde morreu, onde parou. J1 é dono da curva de progressão e dificuldade do jogo inteiro; K1 é dono do ritmo dentro de um nível e da ordem em que um nível apresenta uma mecânica. K2 automatiza a produção de layouts que K1 julga, e o critério de nível bom fica aqui. L2 é dono do espaço como narrador (environmental storytelling); K1 usa o espaço para ensinar verbos e orientar. F1, F2 e F3 são donos da IA de decisão, do pathfinding e da tática; K1 só usa o navmesh e os pontos de spawn como ferramentas do nível. O1 é dono da direção de arte e E3 da iluminação como técnica de renderização; K1 é dono da luz como sinal de caminho e de leitura do combate. T10 é dono do editor de níveis da engine; K1 diz o que o editor precisa deixar o designer fazer.

O que o alvo Domínio exige na prática: projetar do zero um nível 2D e um 3D a partir de um objetivo de experiência escrito, com métricas tiradas do personagem real, levar cada um por blockout e playtests até uma versão em que jogadores de fora aprendem a mecânica sem texto e não se perdem, e defender com dados do playtest e com o vocabulário das fontes (rhythm group, cell e portal, sniper location, choke point, foothold, prospect e refuge, teach-test-twist) por que cada encontro, cada luz e cada pausa estão onde estão. Os números de métricas de engines e de jogos citados abaixo valem na data da conferência (06/12/2026) e vêm das páginas listadas em Fontes.

## Tópicos

### Unidade 1: Planejar o nível antes de construir

- **Objetivo de experiência como frase completável.** O nível começa por uma frase do tipo "neste nível o jogador deve..." completada com aprender, sentir ou fazer algo específico (aprender o pulo duplo, sentir-se vulnerável e depois aliviado); "divertir-se" é vago demais para orientar decisões. Objetivos secundários de ritmo e de fantasia refinam o principal. [F24]
- **Pilares do projeto acima dos objetivos de nível.** Dois ou três objetivos de experiência para o jogo todo, com nome curto, aos quais cada nível tem de contribuir; God of War (2018) usou Combat, Father/Son e Exploration. [F24]
- **Começar pela emoção e trabalhar para trás.** Taylor manda partir da emoção pretendida e escolher a situação que a produz: IA caçando o jogador gera perseguição, perseguição em alta velocidade gera euforia, prazo curto com objetivo esmagador gera desespero; em Company of Heroes os reforços chegam só quando o esquadrão está quase morto, o que produz tensão e alívio. [F29]
- **O nível como "gameplay delivery system".** A função primeira do nível é exibir as mecânicas; por isso o level designer precisa conhecer as mecânicas cedo e trabalhar perto do time de IA. Os exemplos de Taylor são uma missão de Deus Ex: Human Revolution que usa o arrasto de corpos para forjar um suicídio e os desafios do Riddler em Arkham City, que reusam gadgets de outro jeito. [F29]
- **Forma segue função: o verbo central decide o espaço.** Totten parte do verbo central do jogo (pular em Super Mario Bros., rolar em Katamari) e mostra que a geometria muda de sentido com a habilidade do personagem: em Metal Gear Solid, como Snake encosta na parede e espia a esquina, todo canto de 90 graus vira esconderijo. [F31]
- **Parti, thumbnails e bubble diagrams.** O parti é a ideia estrutural que amarra a planta (os exemplos vêm da arquitetura: "barco de cabeça para baixo", "núcleo que separa público e privado"). O roteiro proposto é parti em 5 a 10 thumbnails de uns 30 segundos, pelo menos 3 bubble diagrams para proporção e relação entre áreas, planta baixa e, por fim, marcação de jogo (fluxo, áreas, objetos). O parti de Badwater Basin, em Totten, seria duas massas de base ligadas por zonas finas de circulação. [F16, F31]
- **Regras práticas da planta.** Pelo menos 90% dos cantos a 90 graus e alinhados à grade, duas ou mais espessuras de linha para tipos de parede, thumbnail em perspectiva quando há mudança de altura, áreas nomeadas e tematizadas cedo; a planta serve para comunicar e não diz se o nível funciona. [F16]
- **Esboço em texto antes do editor.** Steve Lee escreve um roteiro textual do que acontece no nível antes de abrir a ferramenta; Super Mario 64, no outro extremo, foi feito com notas mínimas e construção direta no software. [F24, F16]
- **Critical path como ferramenta de escopo.** O caminho ideal do início à saída, marcado com início, saída e beats numerados. Tudo fora dele só uma parte dos jogadores vê, e a pergunta "vale construir?" vem daí. A crítica registrada é que planejar só pelo critical path produz espaço com cara de "videogame"; Martin Hollis conta que GoldenEye teve níveis feitos sem início, saída ou objetivos planejados, o que deu plantas com muitas rotas. [F21]
- **Escopo do nível em números.** Projetos começam grandes e precisam ser cortados; um escopo detalhado inclui plano semanal e marca o que é "bom ter". Os casos reais mostram o prazo: o Clockwork Mansion de Dishonored 2 teve prova de conceito no início de 2013, 7 meses de pré-produção e blockout final cerca de 18 meses depois. [F24]

### Unidade 2: Métricas, escala e blockout

- **Métricas de jogador e métricas de construção são coisas diferentes.** As de jogador são fatos medidos na engine (largura, altura, altura do olho, alcance do pulo); as de construção são regras que o time escolhe a partir do objetivo (largura mínima de corredor, altura de cobertura, o que conta como "curta distância"). As segundas têm de ser escritas e compartilhadas. [F15]
- **Números de referência por engine.** Unity: jogador de 1,0 × 1,8 m, corredor mínimo de 2,0 m, porta de 1,25 × 2,5 m. Unreal: 60 × 176 cm, corredor de 150 cm, porta de 110 × 220 cm. Quake, Half-Life e Source: 32 × 72 unidades, olho a 64, porta de 56 × 112, degrau de 8 × 12. Na engine própria o dono do plano define a unidade e precisa produzir a mesma tabela para o seu personagem. [F15]
- **Regras de proporção que valem em qualquer engine.** Corredor com pelo menos o dobro da largura do jogador, porta mais estreita que o corredor para caber o batente, parede de 150 a 200% da altura do personagem no blockout, escada com patamar a cada 12 a 16 degraus e inclinação de 30 a 35 graus (arctan de 7/11 dá cerca de 32). [F15, F14]
- **Grade derivada da largura do jogador.** Doom e Quake (jogador de 32) usam grade 32 ou 64; Unity (1 m) usa 1 ou 2; Unreal (60) usa 50/100 ou 64/128; com kit modular, a grade é o módulo. Engines antigas usavam potência de dois. [F14, F15]
- **Métrica como regra de jogo, não só de escala.** Em Super Mario Bros. 8-1 há um vão de 10 blocos, um a mais que o pulo correndo de 9, o que obriga a usar a ilha do meio; nos corredores de Resident Evil cabem dois personagens lado a lado e por isso um só zumbi já é ameaça. [F31]
- **Distâncias de combate como métrica.** Em Team Fortress 2 a referência é curto alcance até 256 unidades, médio até 1024, foguetes e snipers até 2048, queda sem dano até 256; em Badwater Basin a maioria das paredes tem 128 ou 256 e as plataformas sem grade 64 ou 128. Na planilha de "rational level design" citada, um vão de 3 m é dificuldade 0% e um de 10 m é 100%. [F15]
- **Metrics zoo.** Um mapa de teste com salas, corredores, alturas de pulo e degraus construídos com as métricas, jogado e revisado a cada mudança; texturas de grade alinhadas ao mundo e independentes da escala do objeto; ferramentas no editor como a prévia do arco de pulo de Psychonauts 2. Mudar métrica depois do art pass custa caro. [F15]
- **Blockout: o rascunho jogável.** Geometria cinza e simples, barata de mudar, com o único objetivo de prototipar e testar a forma. Documento e croqui não se testam; blockout sim. Na ferramenta, nada de escultura, geradores de erosão ou splines, e nada de modelar em Blender ou Maya, que não deixam ajustar colisão e encontros. [F14]
- **Testar o blockout com o personagem de verdade.** Andar no jogo com gravidade, colisão e velocidade reais, nunca voando pelo editor, e checar massa, métricas e fluxo. Se parece grande demais, apagar salas e comprimir; se pequeno, expandir as paredes de fora e depois o centro. A maioria dos blockouts falha no primeiro teste. [F14]
- **Quando o blockout está pronto para arte.** Totten dá o critério: quando as mudanças passam a ser em detalhes pequenos e não mais nos espaços grandes. O caso de TF2 mostra o motivo de esperar: em Badwater Basin os túneis foram alargados porque o carrinho bloqueava os jogadores. [F31]
- **Números reais de iteração.** Splash Damage mirava 8 a 12 segundos do spawn ao objetivo no mapa Castle de Dirty Bomb; o nível Smackdown de Neon White levou cerca de três anos e mais de 50 mudanças, e o time descartou mais ou menos tantos níveis quanto lançou. Nem todo estúdio faz blockout: Firewatch pulou para vertical slice e Untitled Goose Game partiu de fotos de locação. [F14]
- **Kits modulares (Skyrim).** Um kit é um sistema de peças que encaixam na grade; as pegadas têm de ser múltiplas entre si (sala de 512 com corredor de 256 encaixa, sala de 384 não), o snap fica na metade da pegada, o pivot no chão e no centro, e o personagem tem cerca de 128 unidades. Em Skyrim, oito level designers e dois artistas de kit fizeram mais de 400 células de dungeon com sete kits em uns dois anos e meio; o kit de caverna foi usado mais de 200 vezes. [F9]
- **Fases do kit e fadiga de arte.** Prova de 1 a 3 semanas com peças sem textura, graybox de 1 a 4 semanas, build-out de meses, polimento contínuo. O jogador percebe repetição de detalhe (clutter) antes da de arquitetura; os "warehouse cells" reaproveitados de Oblivion renderam reclamação de dungeons iguais, e misturar kits com peças únicas adiou a fadiga. [F9]
- **Eficiência como princípio de level design.** Taylor defende encontros modulares reutilizáveis com modificadores (os "Battle Moments" de Medal of Honor, de 30 segundos a 5 minutos), espaços jogáveis nos dois sentidos (a volta pelo deserto de tanque em Halo 3) e objetivos implícitos colecionáveis que esticam o jogo com pouca produção. Para um estúdio pequeno este tópico é central. [F29]

### Unidade 3: Ensinar uma mecânica sem texto

- **World 1-1 como tutorial disfarçado.** Miyamoto descreve 1-1 como o nível em que o jogador deve "entender gradual e naturalmente" o que está fazendo, para depois jogar com liberdade. O primeiro Goomba é lento e fácil de pular, e se mata o novato custa pouco progresso; o primeiro bloco dá uma moeda e o segundo um cogumelo, que o jogador tende a evitar por parecer inimigo, mas o corredor de blocos não deixa escapar. [F34, F33]
- **Altura dos obstáculos ensina a física do pulo.** Os canos de alturas diferentes de 1-1 ensinam que segurar o botão faz pular mais alto, e alguns buracos têm fundo para que o jogador possa sair em vez de morrer enquanto aprende a correr para pular mais longe. [F33]
- **Introduzir com segurança, depois somar perigo.** Em Super Mario Bros. 3, World 1, cada elemento aparece primeiro onde é fácil e depois em combinação: Podoboos e Roto-Discs no forte surgem onde se desviam fácil e depois em vários tempos e sobre plataformas obrigatórias; os Jump Blocks aparecem num vale com um Paragoomba, sem risco, antes de virarem escada sobre um buraco. [F32]
- **Espaço plano e seguro para testar um poder novo.** Logo depois da Super Leaf, SMB3 dá uma faixa plana com um Paragoomba para o jogador experimentar o planar e o giro; a reta antes da placa final convida a correr e pular. A mudança de animação, a música urgente e o rastro de moedas sobre o buraco sinalizam que algo importante está acontecendo sem uma palavra. [F32]
- **Ensinar pelo que não funciona.** No forte do World 1 a Fire Flower aparece pela primeira vez, mas não há inimigos que o fogo derrote; no airship, o Fire Flower também não serve, o que reforça a lição de pisar nos projéteis. Negar a ferramenta óbvia é tão didático quanto oferecer a certa. [F32]
- **Teach, test, twist.** Ensinar uma atividade, testar se o jogador a reconhece com algum aviso, depois torcer o enquadramento com menos aviso; em Portal as câmaras 10, 12, 15 e 18 são exemplos, e a torção fica espaçada, não logo depois do teste. [F17]
- **Kishōtenketsu nos Mario 3D.** Hayashida declarou que a estrutura dos níveis de Super Mario 3D Land segue o kishōtenketsu (introdução, desenvolvimento, torção, conclusão): cada fase é a vitrine de uma ideia nova, e na análise de Mark Brown uma mecânica é ensinada, desenvolvida, torcida e descartada em uns cinco minutos. [F35]
- **Todo nível ensina algo novo.** Taylor, apoiado em Koster, pede que cada nível introduza uma mecânica ou dê uma torção numa antiga, com o ritmo espalhado pelo jogo inteiro; cada dungeon de Zelda ensina o item novo e o chefe é a prova final, e o loop Learn, Play, Challenge, Surprise de Todd Howard em Skyrim segue a mesma ideia. [F28]
- **Recompensa como instrutor e como compensação de risco.** Em Super Mario World a moeda grande fica sobre a plataforma que afunda (risco alto, prêmio alto), o arco de moedas marca o pulo ótimo e o bloco garante prêmio a quem falhar; em Donkey Kong Country 2 bananas em forma de seta mostram a entrada de uma área escondida. [F7]
- **Dizer o quê, não o como.** O objetivo tem de ser inequívoco (texto, waypoint ou visual distinto), mas o método é livre e improvisar nunca é punido; as missões da Dark Brotherhood em Skyrim dão o alvo e deixam o como em aberto, e objetivos concorrentes em qualquer ordem, como em Ratchet & Clank, mudam a forma de jogar os outros. [F28]
- **Testar se a lição chegou.** Totten mostra um trecho de SWARM! feito em whiteblock só para ensinar a matar inimigos e testado assim antes da arte; no debriefing, perguntas de compreensão ("você reparou na luz laranja?") checam se o sinal foi lido. [F31, F18]

### Unidade 4: Orientação do jogador e wayfinding

- **Navegação é a interação principal com o nível.** Layout, luz, sinalização e pistas visuais devem dar fluxo natural; Taylor separa progresso intuitivo de diversão, porque espaços desorientadores (a Favela de Modern Warfare 2) podem ser tensos de propósito, e Mirror's Edge guia com a direção de arte até nas proteções de tela dos escritórios. [F28]
- **Luz como sinal de caminho.** Iluminar entradas e saídas do critical path a partir da aproximação desejada, muitas vezes com uma luminária local ao lado da porta; saídas principais mais importantes que espaços secundários, que recebem luz mais fraca e difusa; uma parede escura ao fundo sugere rota secundária. O roteiro prevê quatro passes de luz: global, wayfinding, combate e detalhe. [F23]
- **Luz como leitura do combate.** Luz pode antecipar a chegada de inimigos, marcar linhas de batalha e flancos e destacar elementos de quebra-cabeça; um spot forte destaca a silhueta do inimigo. Na prática de Harley Wilson, duas luminárias visíveis justificam mais de 11 luzes na engine, e o albedo deve ficar entre 50 e 100% de brilho para a sombra não escurecer demais depois do bake. [F23]
- **Hierarquia de circulação.** Passagem larga parece circulação primária e estreita parece secundária, a não ser que o contexto inverta (um portão de garagem); o jogador segue a primária para achar a saída, a vertical para subir e a secundária para explorar ou se esgueirar. Gone Home escolheu uma mansão porque ela se ramifica em alas, o que sustenta o hub-and-spoke. [F22]
- **Desire lines.** Comparar o caminho ideal do jogador até o destino com os caminhos que o nível permite; os atalhos que os jogadores inventam mostram o que parece natural. [F27]
- **O que a pesquisa achou sobre pistas de navegação.** No estudo de Hoeg citado por Hullett, colocação de portas e movimento tiveram correlação forte com a escolha de rota, e outros fatores tiveram correlação fraca ou nenhuma; Nerurkar lista pistas de nível como elementos que chamam atenção, luz e contraste e direções dadas por NPCs. [F8]
- **Chegadas e contraste de escala.** Comprimir a aproximação para que o espaço seguinte pareça maior; o átrio de 22 andares do Hyatt Regency, a vista em três quartos do Partenon e a Câmara do Tempo de Ocarina of Time são os exemplos de Totten. [F31]
- **Verticalidade orienta.** Subir uma montanha ou descer a um vale dá direção; descer é mais fácil que subir, e quedas de mão única empurram para frente e impedem voltar, enquanto subir exige escada, rampa ou elevador com espaço reservado. [F26]
- **Rotas de risco e recompensa legíveis.** O caminho principal serve o jogador mediano; rotas opcionais mais difíceis ou mais fáceis precisam mostrar o risco e o prêmio. Em Burnout Paradise barreiras amarelas marcam atalhos e a pista que estreita sinaliza dificuldade; em Skyrim um baú visível exige grito e gazua. [F29]
- **Escolha de rota e sensação de mundo.** O estudo de Gonzales, citado por Hullett, concluiu que oferecer escolha direcional melhora a imersão, e o de Gee concluiu que becos sem saída não prejudicaram níveis de FPS. [F8]

### Unidade 5: Espaço, sensação e arquitetura

- **Prospect e refuge.** Prospect é espaço aberto e exposto (arenas de chefe), refuge é espaço abrigado de onde se observa o prospect (cobertura, rebaixos, teto baixo e sombra). A sequência refuge, prospect, próximo refuge leva o jogador até a meta e é a base da furtividade em Metal Gear Solid; na praia de Half-Life 2 os destroços puxados pela gravity gun viram pontes entre rochas-refúgio. [F30]
- **Espaço estreito e espaço íntimo.** Corredores de Resident Evil e dutos de Dead Space deixam o jogador vulnerável; espaço íntimo é o que está todo ao alcance e sob controle do jogador, e cresce com as habilidades (Samus em Metroid, os hubs dos Mario 3D, as salas de Arkham Asylum que viram território de predador). [F30]
- **Sombra e penumbra.** Sombra esconde ameaça e cria medo do desconhecido; penumbra cria ambiguidade e curiosidade. Os túneis de Half-Life 2: Episode One e os becos com névoa de Left 4 Dead são os exemplos. [F30]
- **Altura com e sem proteção.** Lugar alto protegido por parede ou parapeito funciona como refuge; sem proteção vira prospect e vertigem. [F30]
- **Figure-ground e form-void.** Espaço positivo e negativo em planta, e a extensão em 3D de somar e subtrair massas, produzem nichos escondidos, passagens secretas, pontos de sniper e metas destacadas. [F31]
- **Genius loci e espaços de circulação.** Cada espaço tem um caráter emocional (pavor no horror, descanso na circulação); corredores entre encontros servem de pausa ou de construção de suspense. [F31]
- **Fluxo suave ou abrupto conforme o gênero.** Jogo arcade rápido pede curvas largas e poucas interrupções; horror pede curvas fechadas, cruzamentos cegos e becos. As portas de Dust em de_dust2 quebram a linha de movimento e forçam curvas lentas, o que dá drama ao combate rápido. [F27]
- **Spatial empathy.** Taylor compara o nível à arquitetura, em que a altura de uma janela muda o que a sala faz sentir; Tomb Raider passa por cavernas claustrofóbicas, selvas épicas e montanhas íngremes para variar a emoção. [F29]

### Unidade 6: Encontros

- **Encontro como sequência de desafios sistêmicos.** Um encontro pode ter vários beats ou ondas, e o ritmo decide o que acontece, quando e como reage ao jogador; ele tem começo (inimigos sem saber, ou a caminho), meio e fim, e o jogador precisa saber quando a luta acabou. [F19]
- **Foothold: dar tempo para ler a arena.** Em jogo de cobertura o jogador precisa estudar a arena, prever posições e planejar a fuga, senão luta da porta sem imaginação. Três métodos: o jogador embosca (inimigos visíveis e desavisados, reforços escondidos), os inimigos emboscam (arena vazia que dispara no meio, emboscadas repetidas parecem injustas) e mirante com entrada de mão única (comum em chefe). [F19]
- **Paleta de inimigos.** Um tipo serve para tutorial ou descanso, dois criam uma relação regular, três já é complexo, quatro vira briga de duas facções e cinco ou mais vira carnificina que o jogador quebra em subconjuntos. [F19]
- **Empurrar o estilo de jogo com o nível.** Ravenholm, em Half-Life 2, corta a munição e espalha objetos físicos para forçar a gravity gun; Zora's Domain, em Breath of the Wild, tem chuva permanente para desencorajar escalar; Cyberpunk 2077 sempre põe algo hackeável para o jogador hacker. [F19]
- **Padrões de vantagem posicional (Hullett).** Sniper location (posição alta e protegida que vigia parte do nível), gallery (área alta paralela a uma passagem estreita) e choke point (área estreita sem rota alternativa que expõe quem passa). Para um inimigo usar a sniper location é preciso script que o mantenha parado, em cobertura, atirando de longe. [F8]
- **Padrões de combate em massa, jogo alternativo e rotas alternativas.** Arena (área aberta ou corredor largo) e stronghold (área confinada com boa cobertura e poucos acessos); turret e trecho de veículo quebram a mecânica estabelecida; split level, hidden area e flanking route dão alternativas de abordagem. Cada padrão tem "affordances", os botões que o designer gira (altura, cobertura, quem ocupa) para mudar o efeito. [F8]
- **O que o experimento de Hullett mediu.** Com 39 participantes jogando 5 níveis cada em Half-Life 2 (depois de piloto com 10), nenhuma sniper location aumentou o ritmo, nem as duas desenhadas para isso, porque os jogadores usaram cobertura; só a maior das três arenas, com pouca resistência e pouca cobertura, aumentou o ritmo, e nenhuma arena teve efeito claro sobre o desafio, o que sugere que arenas não servem para regular dificuldade. [F8]
- **A intenção do designer não garante o efeito.** No mesmo estudo, de três sniper locations pensadas para baixar a tensão só uma confirmou o efeito, e três aumentaram a tensão; o piloto mostrou níveis difíceis demais até para jogadores experientes, porque os designers estavam acostumados com o jogo. [F8]
- **Ler um nível pronto por padrões.** A análise do Medical Pavilion de BioShock: arena com turret amigo (tensão alta, ritmo baixo), stronghold com choke point, arena com turrets que viram aliados, hidden area com itens para aliviar e reabastecer, sequência de arenas pequenas que estabelece um ritmo e depois o quebra com uma arena sem cobertura, e dois chefes no fim com o pico no primeiro. [F8]
- **Cobertura em PvE e PvP.** No PvE, errar para mais cobertura; no PvP, para menos, porque o jogador cria a própria (fumaça). Evitar as "cover boxes" repetidas na altura da cintura, e testar se uma posição vira "camping spot" (fácil de defender, valiosa, sem fraqueza óbvia). [F25]
- **Linhas de visão.** Variar comprimento e quantidade de linhas de visão e oferecer várias para o mesmo marco; cantos arredondados dão linha de visão mais larga, e um T com canto vivo deixa quem foge quebrar a visão mais fácil. [F25]
- **Chokepoints e simetria em mapa multiplayer.** De 3 a 4 chokepoints por mapa PvP, um por lane, sem que um ponto só cubra todos; simetria bilateral (metade espelhada e girada 180 graus) é a mais comum e pede arte para diferenciar os lados, radial serve a mais de dois times, e assimetria é "realista" mas difícil e cara. Meta de taxa de vitória perto de 50%. [F25]
- **Ajuste com passos grandes.** Na primeira rodada de ajuste, dobrar ou cortar pela metade um valor, porque diferenças pequenas não se sentem. [F25]
- **Chefe com antecipação legível.** As nove Valquírias opcionais de God of War (2018) reusam animações e golpes em ordens e condições diferentes; os ataques isolados de Gunnr têm de 2 a 3 segundos de antecipação, e há um que não se apara. [F19]

### Unidade 7: Ritmo e pacing

- **Rhythm groups.** Smith, Cha e Whitehead dividem o nível de plataforma em rhythm groups: conjuntos curtos e sem sobreposição de componentes que encerram uma área de desafio, inspirados no fraseado musical, com início, meio e fim e uma cadência onde o ritmo do movimento muda. A pausa entre grupos é lugar seguro, bom para checkpoint ou recompensa; longos trechos de ação sem pausa aumentam o erro. [F7]
- **O ritmo é o dos botões.** O ritmo de que falam é o ritmo com que o jogador aperta os botões (três pulinhos, subir em ziguezague); a posição de moedas e inimigos pode partir o que parece um padrão único em dois grupos, porque cria ou tira uma pausa. [F7]
- **Cells e portals para não linearidade.** Cell é uma região de jogo linear; portal é onde o jogador pode trocar de caminho (o cano em Super Mario World, as plataformas que sobem e descem em Sonic). A análise de Emerald Hill mostra a "segunda chance": quem não tem velocidade para o twister cai para a célula de baixo e ganha um escudo como compensação. [F7]
- **Cinco componentes do nível de plataforma.** Plataformas (com atrito, tamanho, inclinação, temporárias ou não), obstáculos (tudo que causa dano, incluindo vãos), movement aids (molas, cordas, que agem só enquanto há contato), coletáveis (recompensa e guia) e triggers (mudam o estado do nível, como o P-switch). O mesmo objeto pode ser de duas categorias. [F7]
- **Dificuldade pelo ritmo.** Um trecho curto e arrítmico é difícil de dominar; um trecho longo e rítmico é fácil no começo mas exige concentração por mais tempo e soma pontos de falha. [F7]
- **Beats e a linguagem musical do pacing.** Beat é um pedaço autocontido do nível; os beats se arranjam com pulso, acento, pausa, motivo, variação e síncope. O plano de pacing trata escopo, hierarquia, causalidade, informação e intensidade. [F17]
- **Pile of beats.** Prototipar muitas lutas ou quebra-cabeças isolados, testar e arranjar os melhores; Portal foi feito assim, e os ícones das câmaras são o que sobrou do processo. [F17]
- **Instrumentos de planejamento.** Beat sheet (os "boss flow" de God of War Ragnarök, o beat board de The Last of Us), fluxograma de causa e efeito (o chefe furtivo de Dishonored, de Dana Nightingale) e gráfico de intensidade da Valve, com minutos no eixo X, intensidade de 0 a 100% (ou 0 a 5, 0 a 10) no Y e beats classificados em exploração, combate, coreografia e quebra-cabeça. A intensidade é julgamento informado por playtest. [F17, F19]
- **Pacing planejado contra pacing medido.** Coulianos propõe plotar o pacing esperado como sequência de elementos e usar o playtest para ver quanto a experiência real se afasta; Davies trata o impulso de mover como alavanca, aumentado por prazo ou ameaça por trás e reduzido por obstáculo ou conversa com NPC. Na pesquisa de Wright, a urgência passada por um NPC amigo foi o meio mais eficaz de criar tensão, mais que perseguir ou ser perseguido. [F8]
- **Tensão e alívio.** Começar devagar (o trem de cerca de 6 minutos de Half-Life, as salas quietas de Doom e Quake), alternar altos e baixos porque o jogador anestesia com intensidade prolongada, e não terminar no máximo (o último chefe de Dark Souls e o último nível de Half-Life 2 são menos tensos). Em Dead Space 2 o jogador passa uns quinze minutos sem necromorfo ao voltar à Ishimura, uma mudança de ritmo que nasceu de uma restrição de layout. [F17, F28]
- **Set piece.** Beat elaborado e memorável, caro, inevitável e roteirizado (chefe, grande quebra-cabeça, coreografia); planejar pelo menos um por projeto, e só um que se consiga terminar. [F17]
- **Pacing adaptativo do AI Director.** Left 4 Dead estima a "intensidade emocional" de cada sobrevivente (sobe com dano, incapacitação, queda de borda e inimigo morto perto; decai com o tempo, mas não enquanto há inimigo atacando) e alterna quatro estados: build up até cruzar o pico, sustain peak por 3 a 5 segundos, peak fade até a intensidade baixar e relax de 30 a 45 segundos ou até o grupo avançar o bastante. A inspiração foi o ritmo "espetado" de Counter-Strike. [F10]
- **O nível dá os candidatos, o sistema escolhe.** Em Left 4 Dead o designer de mapa coloca vários caches de armas e grupos de itens possíveis e o Director escolhe quais existem, porque o local designado permite contar história visual e resolver problemas de posicionamento; o "flow distance" (distância de percurso do safe room inicial pelo navmesh) diz se um ponto está à frente ou atrás do grupo, e 75% das hordas vêm de trás. [F11, F10]
- **Antecipação dramática.** A choradeira da Witch anuncia o perigo e muda o comportamento; crescendos e finais começam com uma multidão gritando ao longe; alarmes de carro criam dupla antecipação (de não disparar e da horda que vem se disparar). [F11]
- **Pacing em mundo aberto e multiplayer.** No battle royale o ritmo emerge do loop e da zona que encolhe; em jogo de time depende de tempos de deslocamento, chokepoints e fluxo; Assassin's Creed usou sobreposição de círculos concêntricos em que os segmentos ficam menores e mais densos perto do objetivo. [F17]

### Unidade 8: Tipologias e estrutura do nível

- **Tipologias de sala.** Corredor (progressão reta de mão única, a casa de P.T.), switchback (beco sem saída com a saída visível ao voltar, a caverna de Dear Esther), combat bowl (área pequena com cobertura central que produz fluxo circular) e arena ou ponto de interesse (área aberta com várias lanes e cobertura no meio, ancorada por um marco em mundo aberto). [F20]
- **Tipologias de nível.** Hub-and-spoke (Medical Pavilion de BioShock), loopback (dungeons de Skyrim que voltam ao começo) e o "beaded necklace" (corredor longo com arenas em cada ponto de controle, Warpath de TFC). [F20, F16]
- **Lanes em multiplayer.** A maioria dos mapas usa de 1 a 3 lanes; lanes demais ou sem hierarquia viram labirinto. Payload usa uma lane com meias-lanes e becos para os atacantes; MOBAs e shooters territoriais usam três, cada uma com caráter próprio, ligadas pela "jungle"; rotacionar entre lanes é parte central da tensão em Counter-Strike. [F22, F20]
- **Circulação diegética e formal.** Diegética é como os habitantes usariam o espaço, e pesa no single-player; formal é a função física do layout ignorando o tema, e pesa no multiplayer competitivo. [F22]
- **Limite de planos de piso.** Fundir pequenas variações de altura em pisos únicos; a maioria dos mapas para em três planos por área, e um quarto não acrescenta dinâmica nova. Q3DM17 usa uma dúzia de jump pads e teleportes e se equilibra com uma plataforma distante para snipers. [F26]
- **Gamepad muda o nível.** O analógico gira devagar, então níveis para controle evitam inimigos que aparecem às costas (não dá para girar 180 graus rápido), mantêm inimigos voadores a distância e altura estáveis, e preferem paisagens largas, rampas suaves e pisos quase planos; Counter-Strike é plano porque a sensibilidade baixa do mouse favorece precisão. [F26]
- **Alternativas no caminho e trechos que quebram o padrão.** Split level, hidden area e flanking route dão escolha; turret e veículo quebram o ritmo estabelecido. Uma hidden area com recompensa forte demais derruba o desafio do resto do nível. [F8]
- **Concepção do nível por estilo de plataforma.** Super Mario World amarra recompensa à probabilidade de falha num caminho único com poucas áreas escondidas; Sonic espalha anéis e pede escolher o caminho mais rápido entre vários; Donkey Kong Country 2 esconde o objetivo real em áreas secretas. O mesmo vocabulário de componentes serve aos três, e o nível tem de decidir qual dessas relações quer. [F7]
- **Deathloop: um layout para quatro horários.** No Complex de Deathloop o mesmo mapa é jogado em quatro períodos; três lanes de entrada convergem para duas entradas da arena do chefe, e como o mapa precisa aceitar invasão multiplayer o desenho evita becos e corredores longos. [F21]

### Unidade 9: Playtest e iteração do nível

- **Três formatos de teste do nível.** Autoteste diário (carrega? a porta é estreita demais?), crítica de outro desenvolvedor depois de cada fase (planta, blockout, script, arte) e teste cego com quem não é do time, em que o que importa é o comportamento e não a opinião; blockout é difícil para jogador comum, e às vezes é preciso um art pass antes do teste cego. [F18]
- **Teste como experimento.** Definir escopo (por exemplo, a primeira metade do nível 2, no máximo 15 minutos), foco, dados a coletar e forma de anotar; observar de pouco atrás, não por cima do ombro, e só intervir se o jogador estiver de fato preso ou o nível quebrado. [F18]
- **A Valve trata design como hipótese.** Para a Valve, designs são hipóteses e playtests são experimentos, o objetivo do playtest é diversão (não bug, não balanceamento, nem focus test), e nada supera observar o jogador jogando; o think-aloud dá o porquê mas distorce o jogo, e o Q&A sofre de ancoragem e pressão de grupo. [F12]
- **Estatística e heatmap.** Contagem de mortes, tempos de nível e fogo amigo dão visão agregada e comparável; o heatmap de mortes de Dustbowl (TF2) é o exemplo. Médias escondem casos extremos e podem mostrar padrões ilusórios. Na prática do nível, heatmap revela problemas como jogadores morrendo fora do spawn. [F12, F18]
- **O ciclo semanal e o ajuste por fadiga.** A Valve monta a semana em direção a um playtest na sexta com alguém de fora; em Half-Life 2: Episode Two um momento sem combate foi adicionado porque o playtest mostrou fadiga. [F18]
- **Ler a crítica certa.** A solução que o testador sugere pode ser ruim, mas o problema que ela aponta costuma ser real; priorizar observação direta e frequente com perfis variados sobre formulário, para fugir do "evil data" (dado distraente, ambíguo ou enganoso). [F18]
- **Comparar o padrão com a linha de base do nível.** Hullett comparou o comportamento dentro de cada instância de padrão com o nível inteiro (distância e frequência de movimento, frequência de tiro, mortes, dano) e testou significância com t de Student a p < 0,05. Para um estúdio pequeno, o método serve mesmo sem a estatística: medir dentro do trecho e comparar com o resto. [F8]

### Unidade 10: O nível como dado na engine própria

- **Volumes de trigger como marcadores de medição.** Hullett registrou entrada e saída de cada padrão com triggers do Source SDK que não faziam nada além de ter nome; o mesmo mecanismo que abre portas e faz spawn de inimigos serve para medir o nível. Na engine própria, isso pede que o formato de nível aceite volumes nomeados e que o jogo registre quem entra e sai. [F8]
- **Propriedades e tipos nos objetos do nível.** Num editor como o Tiled, cada objeto, tile, camada ou mapa leva propriedades tipadas (bool, cor, arquivo, float, int, objeto, string), enums (até 31 flags) e classes com valores padrão; propriedades de tile são herdadas pelas instâncias e podem ser sobrescritas, e o JSON exporta números e booleanos sem aspas. É o contrato mínimo para que um nível em 2D carregue encontros, triggers e spawns como dado. [F36]
- **Navmesh e distância de percurso como informação do nível.** O navmesh do Left 4 Dead, feito para os bots de Counter-Strike, serve para raciocínio espacial em geral ("a área A já foi vista?"), e a distância de percurso desde o início dá um gradiente que sempre leva à saída. É informação que o nível em dados oferece a outros sistemas. [F10]
- **Trigger como dependência.** Smith et al. notam que, para triggers funcionarem, cada elemento do nível sabe do que depende e o que depende dele, o que abre a possibilidade de reações em cadeia; no formato de nível isso é uma lista de ligações entre entidades. [F7]
- **Script de nível começa pelo simples.** Portas e plataformas móveis são difíceis de roteirizar; comece por botões e coletáveis. Elevador é raro em nível por causa da complexidade de script. [F13, F26]

## Como aparece na prática

- Super Mario Bros. 1-1 → um nível inteiro como tutorial: Goomba lento, bloco que dá moeda antes do cogumelo, canos em alturas crescentes, buracos com fundo. [F33, F34]
- Super Mario Bros. 3, World 1 → cada elemento novo aparece primeiro sem risco e depois em combinação, e o poder novo ganha uma faixa plana para teste. [F32]
- Super Mario 3D Land e 3D World → kishōtenketsu: uma ideia por fase, ensinada, desenvolvida, torcida e descartada. [F35]
- Portal → pile of beats e teach, test, twist nas câmaras 10, 12, 15 e 18. [F17]
- Skyrim → sete kits, oito level designers e dois artistas de kit para mais de 400 células de dungeon; o kit de caverna usado mais de 200 vezes. [F9]
- Left 4 Dead → o designer coloca candidatos e o AI Director escolhe e modula a população pela intensidade estimada dos jogadores. [F10, F11]
- BioShock, Medical Pavilion → um nível lido como sequência de padrões (arena, stronghold, hidden area, chefe) com arco de ritmo descendente e depois crescente. [F8]
- Sonic 2, Emerald Hill → cells e portals com segunda chance para quem falha no twister. [F7]
- Team Fortress 2, Badwater Basin → túneis alargados depois do playtest porque o carrinho bloqueava; métricas de 128 e 256 unidades nas paredes. [F31, F15]
- Dirty Bomb, Castle → meta de 8 a 12 segundos do spawn ao objetivo guiou o blockout. [F14]
- Neon White, Smackdown → três anos e mais de 50 mudanças num nível, e tantos níveis descartados quanto lançados. [F14]
- Half-Life 2: Episode Two → momento sem combate adicionado por fadiga observada em playtest. [F18]
- Dead Space 2 → quinze minutos sem inimigo como pausa de ritmo nascida de restrição de layout. [F28]
- Hullett, estudo em Half-Life 2 → 39 jogadores mostram que sniper locations sempre baixaram o ritmo, mesmo quando o designer quis o contrário. [F8]

## Armadilhas e erros comuns

- Escala errada é o problema mais comum no blockout, sobretudo de iniciante; testar com figura de escala e jogar com o personagem real, nunca voando pelo editor. [F14]
- Entrar cedo no art pass torna caros os erros de design que um blockout teria pegado; mudar métrica depois da arte custa refazer níveis. [F13, F15]
- Peças "remendo" que corrigem um caso e escondem um problema de pegada do kit; nomes de peça ilegíveis ("UtlBayCorInMidPRTT01L01") travam quem chega ao time. [F9]
- Repetir clutter em vez de arquitetura cansa o jogador mais rápido; as dungeons iguais de Oblivion são o caso. [F9]
- Supor que o padrão produz o efeito pretendido: sniper locations feitas para acelerar o ritmo o desaceleraram, e arenas não regularam desafio. [F8]
- Designer acostumado demais com o próprio jogo calibra difícil demais; no piloto de Hullett os níveis eram difíceis até para jogadores experientes. [F8]
- Encontro sem foothold faz o jogador lutar da porta; emboscadas repetidas parecem injustas. [F19]
- Paleta com cinco ou mais tipos de inimigo ao mesmo tempo vira caos que o jogador não lê. [F19]
- Intensidade constante anestesia; final no máximo de intensidade não é obrigatório nem costuma ser o melhor. [F17, F10]
- Documento de pacing envelhece rápido e não se testa; depois das fases iniciais vale o jogo, não o plano. [F17]
- Trechos longos e rítmicos sem pausa acumulam pontos de falha e aumentam o erro. [F7]
- Recompensa forte demais numa área escondida desequilibra o resto do nível. [F8]
- Nível pensado para mouse fica frustrante no gamepad: inimigos às costas, muita variação pequena de altura. [F26]
- Pedir opinião em vez de observar comportamento; aceitar a solução do testador em vez do problema que ela aponta. [F12, F18]

## Fora do alvo

- Geração procedural de layouts e garantia formal de jogabilidade de gerador: K2.
- Espaço como narrador, objetos que contam uma cadeia de eventos, missões como unidade narrativa: L2.
- Controle, câmera e personagem que dão os números de pulo e velocidade: D4; resposta e polimento do controle: M3.
- Playtest formal com roteiro, questionário, métrica coletada e análise estatística como disciplina: M2 (K1 só usa o resultado no nível).
- Curva de dificuldade e progressão do jogo inteiro: J1.
- IA de combate (comportamento dos inimigos dentro do encontro), pathfinding e construção do navmesh: F1, F2, F3.
- Iluminação como técnica de renderização (lightmap, bake, sombras): E3; estilo visual e paleta do jogo: O1.
- Editor de níveis da engine e seu desenho de ferramenta: T10; formato de arquivo e serialização: T7.
- Medidas fisiológicas de playtest (frequência cardíaca, condutância da pele, EEG, eyetracking) que a Valve apresenta: fora do caminho de um estúdio pequeno e fora de K1. [F12]
- Padrões de modo de jogo multiplayer (capture the flag, demolição) e balanceamento competitivo além do básico de chokepoints e simetria: dependem de G2 e de um jogo multiplayer que não é a prioridade. [F8, F25]

## Livros e materiais para fichar

| Obra | Capítulos ou partes | Unidades | Por que esta |
|---|---|---|---|
| Totten, *An Architectural Approach to Level Design*, 2ª ed., CRC Press, 2019 | sumário não aberto | 1, 2, 4, 5 | É o material da árvore para o nó; o excerto lido (parti, whiteblocking, chegadas, genius loci, métricas como regra) e o artigo de prospect e refuge mostram a linha arquitetônica que nenhuma outra fonte cobre. |
| Yang, Yoder et al., *The Level Design Book* (book.leveldesignbook.com), livro aberto, conferido em 06/12/2026 | Process: preproduction, pacing, layout, critical path, flow, circulation, verticality, typology, blockout, metrics, playtesting, combat/encounter, combat/balance, lighting | 1, 2, 4, 6, 7, 8, 9 | Livro aberto escrito por praticantes, com números por engine e casos de estúdio; citado como livro-texto do CTIN-478 da USC segundo o resultado de busca. Cobre o processo inteiro. |
| Hullett, *The Science of Level Design* (tese, UC Santa Cruz, 2012) | Cap. 2 (pacing, tensão, navegação), cap. 3 (padrões e análise de BioShock), cap. 5 e 7 (método e resultados) | 6, 7, 8, 9 | Única fonte com padrões espaciais de FPS testados com jogadores e com resultados que contrariam a intenção do designer. |
| Smith, Cha e Whitehead, "A Framework for Analysis of 2D Platformer Levels", Sandbox 2008 | Artigo inteiro | 3, 7, 10 | O vocabulário de rhythm group, cell e portal para nível 2D, curto e direto. |
| Burgess e Purkeypile, "Skyrim's Modular Approach to Level Design" (GDC 2013, texto no Game Developer) | Texto inteiro | 2 | Regras concretas de kit modular e números de produção; essencial para estúdio pequeno que reusa arte. |
| Booth, "The AI Systems of Left 4 Dead" e "Replayable Cooperative Game Design: Left 4 Dead" (Valve, GDC 2009) | Seções de pacing adaptativo, flow distance, active area set, antecipação dramática | 7, 10 | Pacing transformado em algoritmo, com estados e durações; mostra a divisão entre o que o designer coloca e o que o sistema escolhe. |
| Taylor, "Ten Principles of Good Level Design", partes 1 e 2 (Game Developer, 2013) | Texto inteiro | 1, 3, 4, 5, 7 | Princípios com exemplos de jogos comerciais, úteis como checklist de crítica de nível. |
| Koncewicz, "Super Mario Bros. 3 Level Design Lessons", parte 1 (Game Developer) | Texto inteiro | 3 | Análise tela a tela de como um nível 2D ensina sem texto. |
| Ambinder, "Valve's Approach to Playtesting" (Valve, GDC 2009) | Métodos tradicionais e estatística | 9 | Base da postura de design como hipótese; o resto da palestra é de M2. |

## Fontes

F1. Repositório, `pesquisa-curriculos/digipen.md`: DES 214 Level Design Methods (geração procedural e editores, encontros, guiar o jogador, telemetria), DES 240 Level Design I (encontros, orientação espacial, ritmo), DES 315, DES 326 Puzzle Design, DES 345 Mission and Quest Design. (lida pela cópia do repositório; só os itens de DES)

F2. Repositório, `pesquisa-curriculos/nyu-game-center.md`: GAMES-UT 162 Level Design Studio (teoria e prática de nível 3D, arquitetura, luz, textura, teoria arquitetônica, projeto longo de nível) e UT 151 (nível dentro de ferramenta limitada). (lida pela cópia do repositório; só as ementas)

F3. Repositório, `pesquisa-curriculos/nav-abertay-modulos.md`: DES205 Level Design and Scripting (terminologia, sistemas de edição, scripting, física, câmeras, design espacial e de luz, playtest e iteração). (lida pela cópia do repositório)

F4. Repositório, `pesquisa-curriculos/sheridan.md`: GAME27900 Level Design 1, GAME29207 Level Design 2, GAME30835 Advanced Topics in Level Design. (lida pela cópia do repositório; só títulos)

F5. Repositório, `pesquisa-curriculos/engines.md`: Cornell CS 5152, Spring 2026, aula 13 Level Design e aula 14 Procedural Content. (lida pela cópia do repositório; a página do curso não respondeu)

F6. Repositório, `pesquisa-curriculos/usc.md` e `nav-usc-syllabi.md`: CTIN 389 (técnicas de pré-produção de level design), CTIN 484L e 489L (level design entre os tópicos). (lida pela cópia do repositório)

F7. Smith, G., Cha, M., Whitehead, J. "A Framework for Analysis of 2D Platformer Levels." Sandbox Symposium, 2008. https://expressiveintelligence.github.io/papers/smith-sandbox-08.pdf. Tirei: os cinco componentes, rhythm groups e cadência, cells e portals, a análise de Emerald Hill, recompensas como guia e como compensação de risco, dependência entre triggers, dificuldade por ritmo. (lida; o PDF inteiro, convertido para texto)

F8. Hullett, K. *The Science of Level Design: Design Patterns and Analysis of Player Behavior in First-person Shooter Levels*. Tese, UC Santa Cruz, 2012. https://escholarship.org/uc/item/1m25b5j5. Tirei: a lista de padrões e as quatro categorias, a noção de affordance como botão do designer, a análise do Medical Pavilion de BioShock, o método (piloto com 10, estudo com 39 participantes em 5 níveis, triggers de registro, t de Student), os resultados de sniper location, arena e choke point, e os trabalhos citados de Coulianos, Davies, Wright, Gee, Gonzales, Nerurkar e Hoeg. (lida; sumário, capítulos 1 a 3 em parte, cap. 5 em parte e a discussão do cap. 7 sobre sniper location e arena; PDF convertido para texto)

F9. Burgess, J., Purkeypile, N. "Skyrim's Modular Approach to Level Design." Game Developer (texto da palestra da GDC 2013). https://gamedeveloper.com/design/skyrim-s-modular-approach-to-level-design. Tirei: definição de kit, regras de pegada, snap e pivot, unidades, números de Skyrim, fases do kit, fadiga de arte, colaboração entre artista e designer. (lida; a página inteira, conferida em 06/12/2026)

F10. Booth, M. "The AI Systems of Left 4 Dead." Valve, 2009. https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf. Tirei: navmesh, flow distance, active area set, 75% das hordas por trás, estimativa de intensidade e os quatro estados com durações. (lida; seções de ambientes povoados e de pacing, PDF convertido para texto)

F11. Booth, M. "Replayable Cooperative Game Design: Left 4 Dead." Valve, GDC 2009. https://cdn.fastly.steamstatic.com/apps/valve/2009/GDC2009_ReplayableCooperativeGameDesign_Left4Dead.pdf. Tirei: exemplos de antecipação dramática e caches de armas e itens colocados pelo designer e escolhidos pelo Director. (lida; trechos achados por busca no texto convertido)

F12. Ambinder, M. "Valve's Approach to Playtesting: The Application of Empiricism." Valve, GDC 2009. https://cdn.fastly.steamstatic.com/apps/valve/2009/GDC2009_ValvesApproachToPlaytesting.pdf. Tirei: design como hipótese e playtest como experimento, prós e contras de observação, think-aloud e Q&A, estatística e heatmap de Dustbowl. (lida; a apresentação inteira, convertida para texto)

F13. *The Level Design Book*, "Process" (visão geral das fases). https://book.leveldesignbook.com/process/overview. (lida; a página inteira, 06/12/2026)

F14. *The Level Design Book*, "Blockout". https://book.leveldesignbook.com/process/blockout. Tirei: propósito, escala, grade por engine, ferramentas a evitar, teste no jogo, casos de Splash Damage, Respawn, Campo Santo, House House e Neon White. (lida; a página inteira, 06/12/2026)

F15. *The Level Design Book*, "Metrics". https://book.leveldesignbook.com/process/blockout/metrics. Tirei: tabelas de jogador e arquitetura por engine, números de TF2, Doom e Skyrim, metrics zoo, conselhos de métrica. (lida; a página inteira, 06/12/2026)

F16. *The Level Design Book*, "Layout". https://book.leveldesignbook.com/process/layout. Tirei: parti, tipologia, processo de thumbnails e bubble diagrams, regras de desenho, casos de Nova Prospekt, Warpath e Super Mario 64. (lida; a página inteira, 06/12/2026)

F17. *The Level Design Book*, "Pacing". https://book.leveldesignbook.com/process/preproduction/pacing. Tirei: beats, set piece, pile of beats, teach-test-twist, beat sheet, fluxograma, gráfico de intensidade da Valve, tensão e alívio, pacing em mundo aberto e multiplayer. (lida; a página inteira, 06/12/2026)

F18. *The Level Design Book*, "Playtesting". https://book.leveldesignbook.com/process/blockout/playtesting. (lida; a página inteira, 06/12/2026)

F19. *The Level Design Book*, "Encounter design". https://book.leveldesignbook.com/process/combat/encounter. (lida; a página inteira, 06/12/2026; a parte de desenho de arena está marcada como incompleta na própria página)

F20. *The Level Design Book*, "Typology". https://book.leveldesignbook.com/process/layout/typology. (lida; a página inteira, 06/12/2026; várias tipologias só têm o nome)

F21. *The Level Design Book*, "Critical path". https://book.leveldesignbook.com/process/layout/criticalpath. (lida; a página inteira, 06/12/2026)

F22. *The Level Design Book*, "Circulation". https://book.leveldesignbook.com/process/layout/flow/circulation. (lida; a página inteira, 06/12/2026)

F23. *The Level Design Book*, "Lighting". https://book.leveldesignbook.com/process/lighting. (lida; a página inteira, 06/12/2026)

F24. *The Level Design Book*, "Pre-production". https://book.leveldesignbook.com/process/preproduction. (lida; a página inteira, 06/12/2026)

F25. *The Level Design Book*, "Balance". https://book.leveldesignbook.com/process/combat/balance. (lida; a página inteira, 06/12/2026)

F26. *The Level Design Book*, "Verticality". https://book.leveldesignbook.com/process/layout/flow/verticality. (lida; a página inteira, 06/12/2026)

F27. *The Level Design Book*, "Flow". https://book.leveldesignbook.com/process/layout/flow. (lida; a página inteira, 06/12/2026)

F28. Taylor, D. "Ten Principles of Good Level Design (Part 1)." Game Developer, 2013. https://gamedeveloper.com/design/ten-principles-of-good-level-design-part-1-. (lida; a página inteira)

F29. Taylor, D. "Ten Principles of Good Level Design (Part 2)." Game Developer, 2013. https://gamedeveloper.com/design/ten-principles-of-good-level-design-part-2-. (lida; a página inteira)

F30. Totten, C. "Designing Better Levels Through Human Survival Instincts." Game Developer, 2011. https://gamedeveloper.com/design/designing-better-levels-through-human-survival-instincts. Tirei: prospect e refuge, sequência de refúgios, espaço estreito e íntimo, sombra e penumbra, altura, exemplos de jogos. (lida; a página inteira; o artigo não cita Appleton pelo nome)

F31. Totten, C. "Excerpts from An Architectural Approach to Level Design." Game Developer, 2014. https://gamedeveloper.com/design/excerpts-from-an-architectural-approach-to-level-design. Tirei: figure-ground, form-void, forma segue função, métricas de SMB 8-1 e Resident Evil, parti, whiteblocking e critério de prontidão, Badwater Basin, chegadas, genius loci. (lida; a página inteira)

F32. Koncewicz, R. "Super Mario Bros. 3 Level Design Lessons, Part 1." Game Developer. https://gamedeveloper.com/design/super-mario-bros-3-level-design-lessons-part-1. (lida; a página inteira)

F33. Wikipedia, "World 1-1". https://en.wikipedia.org/wiki/World_1-1. Fonte secundária, que cita Eurogamer (2015), 1UP.com (Parish, 2012) e Gamasutra (Kerr, 2015). Tirei: Goomba, blocos, cogumelo, canos, buracos com fundo. (lida; a página inteira)

F34. Game Developer, "How Miyamoto built Super Mario Bros.' legendary World 1-1" (2015). https://gamedeveloper.com/design/how-miyamoto-built-i-super-mario-bros-i-legendary-world-1-1. Tirei: 1-1 como tutorial para entender gradual e naturalmente. (lida; a página inteira, curta)

F35. MCV/Develop, sobre o vídeo do Game Maker's Toolkit a respeito do kishōtenketsu nos Mario 3D. https://mcvuk.com/business-news/publishing/video-nintendos-level-design-secrets-in-four-steps/. (lida; a página inteira, curta; sem citação direta de Hayashida)

F36. Tiled, documentação, "Custom Properties". https://doc.mapeditor.org/en/stable/manual/custom-properties/. (lida; a página inteira, versão stable em 06/12/2026)

F37. Yang, R. "Course syllabus: Game Design and Architecture" (rascunho, Parsons, 2011). https://www.blog.radiator.debacle.us/2011/04/course-syllabus-game-design-and.html. Tirei só a ordem didática: níveis analógicos (pega-pega com obstáculos, tabuleiro de damas modificado, blocos de madeira) antes do digital, depois altura, depois equilíbrio entre times. (lida; a página inteira; serviu só para calibrar a sequência, não para tópicos)

F38. Totten, C. *An Architectural Approach to Level Design*, 2ª ed., CRC Press, 2019. https://www.routledge.com/An-Architectural-Approach-to-Level-Design/Totten/p/book/9780815361367. (só citada; a página da editora deu 404, o catálogo do MPDL deu 403, Taylor & Francis e O'Reilly não devolveram o sumário)

F39. USC CTIN-478 Level Design Workshop, syllabus da primavera de 2024. https://web-app.usc.edu/soc/syllabus/20241/18441.pdf. (só citada; o resultado de busca diz que tem cronograma semanal e adota *The Level Design Book*, mas o domínio não resolveu)

F40. Shaver, D., Yang, R. "Invisible Intuition: Blockmesh and Lighting Tips to Guide Players and Set the Mood." GDC 2018. (só citada, por F14)

F41. Hayashida, K., entrevista a Gamasutra sobre Super Mario 3D Land, 2012. (só citada; Kotaku e Nintendo Life deram 403)

## Sem fonte conferida

- Estrutura de lock and key e de backtracking com habilidades (metroidvania, dungeons de Zelda como grafo de chave e porta): considero central para um nível de Domínio em 2D e 3D, mas a única menção lida foi a de Taylor sobre o item de cada dungeon de Zelda e a de "gates" na página de tipologia, sem definição.
- Landmarks e "weenies" (o marco visível de longe que puxa o jogador, no sentido da Disney): não aparecem nas páginas lidas.
- Câmera e enquadramento como ferramenta de nível em 3D de terceira pessoa (onde a câmera olha ao entrar numa sala): fica entre K1 e D4, e nenhuma fonte lida trata.
- Checkpoints e respawn como decisão de ritmo (onde salvar e quanto se perde ao morrer): só aparece de passagem em Smith et al. (pausa entre rhythm groups como lugar de checkpoint).

## Lacunas

- O sumário do Totten, material da árvore para o nó, não foi aberto: a página da Routledge deu 404, o catálogo do MPDL deu 403, Taylor & Francis devolveu só o título e a O'Reilly não respondeu. Um resultado de busca listou capítulos da 2ª edição (história da arquitetura e do level design, desenho, workflows, espaços básicos, arquitetura perigosa, recompensas, nível tutorial, storytelling, mundos, geração procedural, interação social, som), mas isso não foi conferido na página.
- O syllabus do USC CTIN-478 (primavera de 2024) não abriu (o domínio web-app.usc.edu não resolveu). Os syllabi de DigiPen DES 214 e 240, NYU UT 162 e Sheridan Level Design 1 e 2 só existem no repositório como ementa ou título; não achei cronograma semanal de nenhum deles. A página do ITP sobre UT 162 voltou vazia, e a lista de aulas de Cornell CS 5152 não respondeu.
- As entrevistas primárias de Nintendo não abriram: Iwata Asks (erro de certificado), Kotaku e Nintendo Life (403). O que está em F33 a F35 é fonte secundária, e os detalhes de 1-1 vêm da Wikipedia, que cita Eurogamer e 1UP.com.
- O artigo da Hullett e Whitehead em FDG 2010 não abriu (o espelho devolveu página vazia); usei a tese de 2012, que contém e amplia a taxonomia.
- A palestra de Burgess de 2014 sobre iteração em Skyrim e Fallout 3 só tem resumo de um parágrafo na página lida; o processo em passes ficou de fora.
- O orçamento de buscas da sessão acabou durante a pesquisa; por isso não procurei fontes sobre lock and key, landmarks, câmera de nível 3D e postmortems de jogos indie 2D (Celeste, Hollow Knight), que seriam as próximas rotas.
- Divergência leve: Taylor diz que o jogador deve "sempre saber para onde ir" (pelo resumo de busca da parte 1) e ao mesmo tempo defende espaços desorientadores de propósito (texto lido da parte 1); a Level Design Book trata o critical path como ideal que a maioria dos jogadores não segue. Não há número em disputa, só ênfase.
