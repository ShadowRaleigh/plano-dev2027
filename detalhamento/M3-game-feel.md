# M3 Game feel

Alvo: Domínio. Precisa antes: D1, D4. Detalhado em 06/12/2026.

## Escopo

M3 cobre a camada que decide como um jogo se sente nas mãos quando as regras já existem: o modelo teórico de game feel (os seis componentes de Swink, os três domínios de Pichlmair e Johansen, a diferença entre polish e simulação), a leitura da resposta ao input como envelope no tempo, a tolerância e a assistência que escondem do jogador a imprecisão dele (coyote time, buffer, correção de quina, magnetismo), o repertório de feedback visual que sinaliza eventos (screenshake, recoil, flash, partículas, squash and stretch, tweening, permanência), a manipulação do tempo (hitstop, freeze frame, câmera lenta), o som e a vibração usados como reforço, a câmera como instrumento de feedback, e o julgamento de quando o "juice" passa do ponto ou não combina com o mundo do jogo. O fio que amarra o nó é o critério de graduação da árvore: pegar um protótipo seco e torná-lo gostoso de controlar só com feedback visual, sonoro e de tempo, sem mexer nas regras.

O nó termina onde começam os vizinhos. D4 implementa o controlador do personagem e o rig de câmera (integração do movimento, colisão do corpo, estados de chão e ar, seguimento de câmera em 2D e 3D); M3 decide a sintonia de sensação que roda sobre ele: que janela de tolerância usar e por quê, que envelope dar à aceleração, quando a câmera deve chutar ou tremer. A derivação do arco de pulo a partir de altura e distância (a palestra de Pittman) é de C5 e D4. D1 entrega o input limpo e o passo fixo; T6 entrega o registro de input, a fila e o caminho de saída da vibração; T1 entrega escalas de tempo e pausa como serviço, que hitstop e câmera lenta consomem. E5 garante que a pose é a pose autorada; o hitstop, a antecipação e o squash ficam aqui. E3 escreve os shaders de pós-efeito (aberração cromática, onda de choque); M3 decide quando dispará-los. O3 escolhe e edita os sons e T5 os mistura; M3 só decide que som acompanha que evento, com que variação. M1 cuida da informação na interface e da compreensão; M3 cuida do movimento e da sensação dos elementos dela (o botão que pula, o medidor que esvazia com atraso). I3 é dono do ciclo de iteração e M2 do playtest formal; aqui o teste é o A/B de efeitos ligados e desligados. O1 julga a coerência visual; a crítica de "juice fora de contexto" entra aqui pelo efeito na sensação.

Domínio, na prática, quer dizer: escrever em C, na engine própria, uma camada de feedback dirigida por dados (cada efeito é uma linha de tabela com intensidade, duração, curva e canal) que se liga a eventos do jogo sem tocar na simulação; aplicar a um protótipo seco um conjunto de pelo menos dez efeitos de canais diferentes, cada um ligável e desligável em tempo de execução; justificar cada número (quadros de hitstop, expoente do trauma, janela de coyote) com caso de jogo real e com a comparação ligado contra desligado; e reconhecer e remover o efeito que atrapalha a leitura ou a acessibilidade. Valores de documentação de engine e de guias de acessibilidade abaixo valem na data da conferência, 06/12/2026.

## Tópicos

### Unidade 1: O que é game feel e como se fala dele

- **Definição de Swink e os seis componentes.** Swink define game feel como controle em tempo real de objetos virtuais num espaço simulado, com interações enfatizadas por polish, e o decompõe em input (como o jogador expressa intenção), response (como o sistema processa e modifica o input em tempo real), context (como restrições dão sentido espacial ao movimento), polish, metaphor e rules. Esse vocabulário é o que permite dizer em que camada um problema de sensação mora. [F2, F6, F9]
- **Polish não muda a simulação.** No livro, polish é qualquer efeito que realça artificialmente a interação sem mudar a simulação de baixo: poeira nos pés ao derrapar, barulho de batida, camera shake num impacto pesado, squash and stretch autorado. A Wikipedia subdivide polish em animação, efeitos visuais, efeitos sonoros, efeitos cinemáticos (screen shake, câmera lenta) e táteis (vibração). Essa fronteira é exatamente o critério de graduação do nó. [F9, F6]
- **Os princípios de Swink têm duas versões.** O artigo de 2006 lista sete princípios de "virtual sensation": resultados previsíveis, novidade, bom feedback, piso baixo e teto alto de habilidade, contexto, impacto e resolução satisfatória, e reação atraente. A lista que a Wikipedia atribui ao livro é outra (resultados previsíveis, resposta instantânea, fácil mas profundo, novidade, resposta atraente, movimento orgânico, harmonia). Quem estuda pelo livro deve saber que a lista mudou entre o artigo e a obra. [F3, F6]
- **Três domínios: tuning, juicing, streamlining.** Pichlmair e Johansen, depois de revisar mais de 200 fontes acadêmicas e de praticantes, organizam o design de feel em physicality (ajustar parâmetros do comportamento dos objetos), amplification (acrescentar feedback para enfatizar) e support (interpretar o input no contexto do jogo para evitar frustração). A tabela deles mapeia cada técnica para um ou mais domínios e serve de checklist de diagnóstico. [F1]
- **Juice é feedback em excesso em relação ao input.** O survey define juice como feedback maior que o input que o causou; ele faz a ação parecer importante, mas pode esconder a importância mecânica real do evento. Um "brinquedo" autotélico é feito quase só de juice. [F1]
- **"Oil" é o oposto complementar do juice.** Doucet, citado nas aulas de Koubek, resume: juice acrescenta prazer, oil tira dor; se só existe uma ação possível, sem ambiguidade e sem arrependimento, o botão de ação deve simplesmente fazê-la. O survey chama o mesmo grupo de técnicas de streamlining e também cita Doucet. [F9, F1]
- **Game Feel com maiúscula e outros nomes.** Doug Wilson separa "Game Feel" (a sensação de controle de Swink) de "game feel" (qualquer sensação que o jogo comunica); Tim Rogers fala em "friction" (o jogador empurrando a inércia do sistema) e Anthropy e Clark em "resistance". O vocabulário importa ao ler fontes que usam o termo em sentidos diferentes. [F1]
- **Feel e flow.** O survey liga game feel a três dos oito elementos de flow de Csikszentmihalyi: metas claras, feedback imediato e sensação de controle. Koubek abre a aula com a citação de que falar do "feel" de um jogo é falar da capacidade dele de levar ao flow. [F1, F9]
- **Feel é neutro em valor.** O survey lembra que "momentos negativos bons" (Sivak) são escolhas estéticas válidas: um jogo pode querer que o controle pareça pesado ou hostil. Domínio inclui projetar sensação desagradável de propósito, não só "gostosa". [F1]
- **Escalas de tempo do jogo.** Swink divide Super Mario 64 em escalas: mais de 20 horas para terminar, um chefe a cada uma ou duas horas, área nova a cada meia hora, objetivo a cada cinco minutos e o movimento momento a momento; como mover Mario é o que se faz mais, isso é a fundação do jogo. É o argumento para gastar tempo de produção no feel. [F2]

### Unidade 2: Input e resposta como envelope no tempo

- **Sensibilidade do input.** Swink mede o input pela faixa expressiva do dispositivo: um botão tem dois estados, o mouse é quase ilimitado. Mapeamento natural (o movimento do dispositivo bate com o movimento na tela) dispensa explicação; Geometry Wars e o analógico de Mario 64 são os exemplos. [F2]
- **A resposta pode acrescentar ou tirar sensibilidade.** Zuma reduz a sensibilidade do mouse fazendo o sapo só girar no lugar; Super Mario Bros. fez os botões liga e desliga do NES parecerem fluidos com aceleração e atrito graduais, altura de pulo pela duração do aperto, combinação de botões e comportamento por estado (chão e ar). [F2]
- **Envelope ADSR na resposta.** A resposta é descrita com o envelope de síntese musical (attack, decay, sustain, release): pouco atraso parece responsivo, atraso parece lento. Dotsenko, citado por Koubek, usa uma curva desse tipo para transformar o aperto digital do teclado num sinal analógico de direção num jogo de corrida, com atraso muito curto por ser arcade. [F6, F9]
- **Verbos e estados de botão.** A aula de Koubek, a partir do vídeo do GMTK sobre o pulo de Mario, lista como variar um verbo: pressionar, segurar e soltar, tempo de recarga, toque múltiplo (pulo duplo), combinação de botões (máquina de estados), um verbo modificar outro e modulação por entrada analógica. É o espaço de desenho da resposta antes de qualquer efeito. [F9]
- **Spring-locked modes.** Modo que só vale enquanto o botão está seguro (o "quasimode" de Raskin): SSX Tricky solta o pulo ao soltar o botão, R-Type carrega o tiro, Dark Souls segura o escudo, Angry Birds estica o estilingue. O survey liga a carga ao equilíbrio entre risco e recompensa. [F1]
- **Gravidade não é a da Terra.** O survey traz as medições de Lefky e Gindin: Terra 9,807 m/s², Super Meat Boy 41 m/s², Super Mario Bros. 91,28 m/s². Velocidade terminal torna a descida previsível e ajuda a precisão. A derivação dos números é de C5 e D4; aqui o ponto é que gravidade alta é escolha de feel. [F1]
- **Parâmetros de movimento 2D.** Fasterholdt e colegas definem 21 parâmetros para movimento 2D, e o survey mostra a interrupção do pulo de Super Meat Boy. O trabalho de Domínio é saber quais desses parâmetros mexem na sensação e expô-los como dado ajustável. [F1, F9]
- **Previsibilidade com novidade.** Swink pede resultados previsíveis e interpretáveis, mas também que o mesmo input produza resultados levemente diferentes, porque movimento idêntico parece artificial; física determinística pode dar essa variação. [F3]
- **Latência de ponta a ponta.** Dan Luu mediu com câmera de 240 e 1000 quadros por segundo o tempo entre a tecla e o pixel: Apple 2e com 30 ms, uma máquina Haswell-E a 165 Hz com 50 ms, um PC de 2017 com 200 ms no Windows na configuração padrão. Teclados varrem a 100 a 200 Hz, um quadro a 144 Hz dura cerca de 7 ms, e a queda de 90 ms ao passar de 24 Hz para 165 Hz sugere cerca de dois quadros de buffering. Feel começa com o atraso que a engine não acrescenta. [F15]
- **Consistência de frame rate.** O survey destaca que manter a taxa de quadros constante é parte do feel e cita os três limiares de tempo de Swink (impressão de movimento, resposta instantânea, continuidade), o laço de Fiedler e a simulação de Rocket League. O laço em si é de D1 e T1; os valores numéricos dos limiares não foram conferidos (ver Lacunas). [F1]

### Unidade 3: Tolerância e assistência (support, oil)

- **Coyote time.** Janela curta em que ainda se pode pular depois de sair da borda; Canabalt é o exemplo principal do survey, e Nijman resume que isso faz parecer que o jogo conhece a intenção do jogador. A implementação mínima de Pulver é um temporizador de graça testado junto com "está no chão" e zerado ao pular. [F1, F9, F28]
- **Buffer de pulo.** Guardar o aperto feito pouco antes de tocar o chão e pular no quadro exato do pouso. O survey compara janelas: Mario guarda 1 a 2 quadros, Braid guarda 0,23 s. A diferença de uma ordem de grandeza mostra que a janela é escolha de design, não constante. [F1, F28]
- **Hitbox letal atrasada.** Disc Room atrasa as hitboxes letais em até 50 ms, o mesmo princípio de tolerância aplicado ao dano em vez do pulo. [F1]
- **O pacote de Celeste.** Thorson lista dez truques: coyote time, buffer de pulo, gravidade pela metade no topo do pulo enquanto o botão está seguro, correção de quina no pulo e no dash, "popping" em plataformas semissólidas, momento herdado de plataforma móvel que persiste alguns quadros, wall jump a 2 pixels da parede (um quarto de tile em 320x180), super wall jump a cerca de 5 pixels, e reembolso de stamina se o jogador apertar para longe da parede logo depois. O survey diz que o controlador de Celeste tem cerca de 5400 linhas, em grande parte código de perdão. [F28, F1]
- **Correção de quina e formas de colisão.** Empurrar o corpo lateralmente para contornar a quina (análises de Zelda e Super Mario Bros. 3) e escolher formas que perdoam (círculo, cápsula) são decisões de feel; Koubek resume como "aumentar as tolerâncias do sistema", com bordas de plataforma graciosas e cantos arredondados. [F1, F9]
- **Invincibility frames.** Quadros de invencibilidade equilibram risco e recompensa; a SmashPedia lista 23 casos em Smash Ultimate, segundo o survey. [F1]
- **Mira assistida e magnetismo.** Gears of War, auxílios de direção de DiRT 3, assistência de mira em console; Zimmerman trata a escolha de alvo como otimização em uma dimensão. Dotsenko descreve magnetismo como fazer certas posições "dominarem" (auto-aim em modo fácil, cursor que gravita para unidades) e avisa que deve ser opção, porque o jogador avançado quer mirar sozinho. [F1, F9]
- **"O jogador não vai suspeitar."** O survey cita a filosofia de Pulver: a assistência funciona quando é invisível. Isso define o teste: se o jogador percebe a ajuda, ela virou regra e deixou de ser feel. [F1]

### Unidade 4: Sinalização de eventos com efeitos visuais

- **O exemplo canônico: Juicy Breakout.** Jonasson e Purho pegaram um Breakout sem graça e o amplificaram ao vivo na GDC Europe 2012, entregando o código (licença zlib). A lista de efeitos, pela aula de Koubek: cor, tweening e easing de posição, rotação e escala, atraso aleatório, paddle que estica com a velocidade, bola que gira e estica, wobble, troca de cor e escala do bloco no impacto, partículas, animação do bloco atingido, estilhaços, rastro da bola, screen shake, antropomorfização (olhos, piscar, sorriso), cor da tela, várias bolas, som e música. Reproduzir essa lista sobre um Breakout próprio em C é o exercício de referência do nó. [F7, F8, F9]
- **Os 30 passos de Nijman.** Em "The Art of Screenshake", Nijman aplica 30 pequenas mudanças a um shooter lateral. A lista de Koubek inclui: animação e som básicos, menos vida nos inimigos, balas maiores e mais rápidas, muzzle flash cujo primeiro quadro é um círculo, menos precisão, efeito de impacto, animação de dano, knockback no inimigo e no jogador, permanência (corpos, cápsulas, fumaça), camera lerp e posição da câmera, screen shake, "sleep" (pausar o jogo no acerto), atraso da arma, mais grave no som, explosões aleatórias, camera kick no sentido oposto ao tiro, câmera lenta e uma tela de game over com sentido. A matéria do Game Developer acrescenta a chance de 33% de o inimigo explodir à toa ao morrer. [F9, F10]
- **Screenshake dirigido, não aleatório.** O survey registra que tremor com easing e direção funciona melhor que tremor aleatório. Nijman puxa a câmera no sentido contrário ao tiro. O exemplo de Koubek com `Random.value` a cada 10 ms durante 0,3 s é o padrão ingênuo que as fontes seguintes substituem. [F1, F10, F9]
- **Modelo de trauma.** O exemplo oficial de screen shake do Bevy segue a palestra de Eiserloh: cada evento soma trauma (0,4 por aperto no exemplo), o trauma fica em [0, 1] e decai 0,5 por segundo, a força é trauma elevado ao expoente 2, e três amostras de Perlin noise 1D, deslocadas em 0, 100 e 200, dão rotação (até 10 graus) e translação (até 20 px) com velocidade de ruído 20. O quadrado faz impactos pequenos quase não aparecerem e os grandes crescerem rápido. [F12, F13]
- **Tremor só na renderização.** No Bevy o tremor é aplicado depois da lógica e desfeito antes do próximo update, então o gameplay sempre vê a câmera sem tremor. Em C, a regra equivalente é guardar o offset de tremor fora do estado do jogo e somá-lo só na matriz de view. [F12]
- **Padrões de tremor numa engine 3D.** O Unreal oferece Perlin Noise (suavizado com smootherstep, para explosões), Wave Oscillator (senoide, para balanço de barco), Sequence (animação de câmera autorada) e Composite (camadas), com amplitude e frequência por eixo, blend in e out lineares, e fontes de tremor no mundo com raio interno de intensidade total, raio externo de corte e queda linear ou quadrática. É o conjunto mínimo de parâmetros que uma tabela de efeitos 3D precisa. [F14]
- **Recoil e camera kick.** O recuo comunica força do lado de quem age: Nijman com a arma, God of War com cinemática inversa no machado. [F1, F9]
- **Flash de cor e marcador de impacto.** Nijman usa flash branco no acerto; o survey cita a semântica de cor de Kao e Harrell, indicadores de dano de FPS e a iluminação de impacto de Song. [F1]
- **Partículas de evento único.** Partículas de disparo único remontam a Reeves (1983); o survey cita o uso em inFAMOUS: Second Son. Berbece, em "Why Your Death Animation Sucks", empilha na morte de Move or Die: animação, som de movimento, morte e ambiente, tinta de morte com profundidade e máscara, partículas, screen shake, aberração cromática, onda de choque, vibração, props, poeira de pouso, olhos e ritmo de fundo. [F1, F9]
- **Squash and stretch, tweening e easing.** Os princípios de animação entram no feel pelo tweening: Koubek lista as curvas de Penner e funções como `1 - cos(t·π/2)`, `sin(t·π/2)` e smoothstep `t²(3 - 2t)`. O survey diz que tweening com easing torna o peso legível. [F9, F1]
- **Permanência e persistência.** Codificar no quadro atual o que aconteceu antes: rastros de TowerFall que ajudam jogador e espectador, decalques de Half-Life, a tinta de Berbece, follow-through, idle animations que dão "ilusão de vida". Nijman acumula cápsulas, corpos e fumaça. [F1, F9]
- **Feedback de recarga.** Escurecer o botão e revelá-lo aos poucos durante o cooldown é técnica listada no survey; na fronteira com M1, M3 cuida do movimento do revelar e M1 da informação. [F1]
- **Juice também é para quem assiste.** O survey cita a "legibilidade de metrô" de Gage, os raptors em ragdoll de Swink e o streaming e e-Sports: parte do feedback existe para o espectador, o que muda o que vale exagerar. [F1]

### Unidade 5: Manipulação do tempo

- **Hitstop como Sakurai define.** Atacante e atingido congelam pelo mesmo tempo para enfatizar o golpe. Mais dano dá mais hitstop, há um teto que nenhum dano ultrapassa, projéteis recebem menos, golpes elétricos recebem mais, e na espada de Marth a ponta recebe mais que o fio. [F16]
- **Hitstop por gênero e por número de jogadores.** Street Fighter e Guilty Gear usam muito, Tekken e Virtua Fighter pouco, Dynasty Warriors pouco porque congelar contra grupos atrasaria o jogo. Sakurai gostaria de alongar o hitstop em Smash, mas um terceiro jogador poderia se aproveitar do par congelado. A duração depende do formato do jogo, não só do peso do golpe. [F16]
- **A vibração durante o congelamento.** Em Smash, quem leva o golpe vibra de lado no chão e na vertical no ar (vertical no chão enterraria os pés), o atacante também vibra um pouco, a amplitude começa grande e diminui ao longo dos quadros, e escala com a distância da câmera para continuar visível com zoom aberto. As hurtboxes não vibram, para não gerar acerto inconsistente. [F16]
- **Hitstop não é parada total.** O atacante se move muito devagar durante o hitstop e volta à posição ao fim, e a transição da primeira pose de dano para a animação de dor leva quatro quadros dentro do congelamento. [F16]
- **Fórmulas reais de hitlag.** SmashWiki: Melee usa `⌊⌊⌊d/3 + 3⌋ × e⌋ × c⌋` com teto de 20 quadros; Brawl e Smash 4 usam `d × 0,3846154 + 5` com teto de 30; Ultimate usa `d × 0,65 + 6` com teto de 30 e multiplicadores de hitbox, escudo e número de jogadores. Um golpe de 15% dá cerca de 8, 10 e 15 quadros nos três jogos; elétrico multiplica por 1,5. Golpe sem dano não tem hitlag, e o defensor pode usar Smash DI durante o congelamento. [F17]
- **Freeze frame, câmera lenta, bullet time.** O survey separa congelar a tela inteira (Song), quase parar no impacto (Holedown) e câmera lenta segurada pelo botão (bullet time), muitas vezes moldada por curvas ADSR; XCOM, V.A.T.S. de Fallout e Bejeweled compartilham a estrutura de planejar e depois receber a recompensa. Acelerar o tempo é raro (SSX Tricky, Bubble Bobble) e sem pesquisa. [F1]
- **"Sleep" e atraso como feedback.** Nijman pausa o jogo por instantes no acerto e põe atraso na arma; Juicy Breakout usa atraso aleatório. Pausa é polish de tempo e exige que o relógio de jogo seja separado do de tempo real (T1). [F9]
- **Pausa como sinal de sucesso.** No modelo do survey, o congelamento no impacto sinaliza sucesso e a câmera lenta dá sensação de poder e marca oportunidade; a carga equilibra recompensa e risco. Escolher a técnica de tempo pelo que ela comunica é a decisão de projeto. [F1]

### Unidade 6: Som e vibração como reforço

- **O som que o jogador ouve sem ouvir.** A Wikipedia registra o relato de Sudnow (1983) de jogar Breakout sem som e "ouvir" o bump na cabeça a cada batida: o som é parte do modelo do impacto, não enfeite. [F6]
- **Mais grave, mais peso.** Um dos passos de Nijman é pôr mais grave nos efeitos sonoros. Juicy Breakout dá som distinto para parede, bloco e paddle, além de música. [F9]
- **Evidência sobre juice sonoro.** Smets e van der Spek (ICEC 2021) compararam duas versões de um jogo, com e sem áudio "juicy" (feedback sonoro exagerado e redundante): o áudio juicy aumentou presença, imersão e fidelidade sensorial, e os autores apontam a falta de um vocabulário comum para descrever sons de jogo. [F19]
- **Vibração juicy.** Singhal, Schneider e colegas (CHI 2021) testaram dez princípios de embelezamento háptico (antecipação, staging, follow-through, exagero; sincronia exata com o visual, energia do objeto, expressividade) e um Breakout em seis versões (háptico nenhum, baixo e alto, cruzado com visual baixo e alto), com 38 participantes: qualquer nível de vibração juicy melhorou as medidas de experiência, sem diferença entre baixo e alto exceto em expressividade. [F18]
- **Harmonia entre canais.** O survey pede coerência entre áudio, háptica, partículas e animação; Swink sugere listar os sinais de uma qualidade desejada (o exemplo é "squishy") em movimento, resposta tátil, visual e som, e construir só os essenciais. [F1, F2]

### Unidade 7: A câmera como feedback

- **Camera lerp e posição.** Nijman suaviza o seguimento e desloca a câmera para onde o jogador mira; Koubek aponta a palestra de Keren sobre câmeras de side-scroller e a análise da câmera de Super Mario World como referência. O rig é de D4; a escolha de quanto a câmera atrasa ou antecipa é de feel. [F9]
- **Suavização independente da taxa de quadros.** `valor = lerp(valor, alvo, k)` por quadro depende do frame rate e é difícil de ajustar (meio caminho em um segundo a 60 fps pede k ≈ 0,0115). Lembcke propõe `valor = lerp(alvo, valor, exp2(-rate × dt))`: 60 passos de 1/60 s dão o mesmo que um passo de 1 s, `rate = 1` cobre metade da distância por segundo, e um slider em `log(rate)` dá ajuste uniforme. [F20]
- **Pontos de interesse, enquadramento e split-screen.** Eiserloh cobre enquadramento, tipos de movimento suavizado, tremor e split-screen dinâmico; o survey cita o olhar dirigido de Insanely Twisted Shadow Planet e o vínculo entre FOV, motion blur e sensação de velocidade em jogos de corrida e voo. [F13, F1]

### Unidade 8: Contexto, metáfora, excesso e acessibilidade

- **Metáfora muda a sensação sem mudar a mecânica.** Swink troca o carro de corrida por um gigante suado correndo: a mecânica é igual e o feel muda, porque o jogador julga se a coisa "se move certo" pelo que ela representa. [F2]
- **Contexto e espaçamento.** Habilidade como wall kick não significa nada sem parede; objetos apertados parecem opressivos e espalhados tornam o movimento trivial. Swink recomenda um "playground" de formas e tamanhos variados para testar o movimento. [F2]
- **Juice fora de contexto.** Folmer Kelly, na GDC Europe 2014, argumenta que juice pode quebrar a imersão: degradês em paleta limitada, poeira onde não há poeira, tween elástico em objeto rígido (a pedra que parece borracha), iluminação dinâmica sobre pixel art. [F11, F9]
- **Os extremos pioram.** Pelo survey, o estudo grande de Kao achou que níveis médio e alto de juice superam tanto nenhum quanto extremo. Hicks e colegas propõem um framework de análise de juiciness. O número de participantes e o desenho dos estudos não foram lidos na fonte primária (ver Lacunas). [F1]
- **Imitar a palestra não basta.** Koubek usa um tutorial que tenta imitar Nijman e Jonasson e Purho (tween de spawn, ruído, shake, partículas, bloom, rastro) como exemplo de como não aplicar os efeitos: a lista sem critério vira ruído. [F9]
- **Acessibilidade de movimento.** A XAG 117 da Microsoft manda evitar camera shake, camera bob, motion blur e mouse blur ou permitir desligá-los, evitar balanço repetitivo que não seja central, oferecer FOV ajustável e desligar movimento automático de câmera; Halo Infinite tem sliders de 0 a 100% para blur radial, screen shake, efeitos de tela cheia e speed lines, e Cyberpunk 2077 ajusta os movimentos aditivos da câmera. Toda tabela de efeitos precisa de um multiplicador global por canal. [F21]

### Unidade 9: Processo, avaliação e implementação

- **Protótipo de movimento num jardim.** Swink conta, citando Giles Goddard, que Miyamoto prototipou o movimento de Mario num pequeno "jardim" de teste. O nó pede o mesmo: um espaço de teste antes do nível. [F2]
- **Sinais de que o feel é bom.** Swink não oferece medida objetiva; os sinais que ele propõe são acidentes felizes, ficar brincando em vez de ajustar, surpreender-se com o que dá para fazer e sentir que está ganhando uma habilidade. Profundidade só se avalia observando muitos jogadores. [F2]
- **Ferramentas de ajuste sem recompilar.** O site do livro de Swink oferece um "playset" organizado pelos seis componentes e uma "play palette" para mexer nas variáveis e sentir cada efeito. Em C, o equivalente é expor cada parâmetro do controlador e de cada efeito numa tabela recarregável ou num painel de depuração. [F4, F5]
- **Efeitos como lista dirigida por dados.** O plugin Feel para Unity se apresenta como sistema modular de game feel sob demanda, com um componente "MMF_Player", uma lista de feedbacks prontos e seções próprias para screen shakes e para "juice com springs"; ou seja, o mercado trata feedback como catálogo de efeitos reutilizáveis disparados por evento. O que o caminho do dono do plano aproveita é esse modelo (evento dispara uma lista de efeitos descritos como dado), não o componente orientado a objetos. [F22]
- **A/B com efeitos ligáveis.** Juicy Breakout liga efeitos um a um diante da plateia, e os estudos de Kao e do grupo de Waterloo comparam versões idênticas que só diferem no nível de juice. O teste de graduação do nó segue esse desenho: mesma build, efeitos ligados e desligados, jogadores que não sabem qual é qual. [F7, F1, F18]
- **Como a DigiPen ensina.** DES 365 Game Feel (Eric Cagle) não tem prova: são três projetos jogáveis num motor comercial, cada um aperfeiçoando uma fatia de um jogo inventado. O primeiro é o menu de abertura (botão que parece bom e transição que faz parte do conceito), o segundo é o HUD com estados forçados por tecla (escudo caindo 10%, a zero e voltando a 100%, medidor que cai um quarto de segundo mais rápido), o terceiro é um "fluxo cinestésico" em primeira pessoa que transmite um movimento e uma emoção sem risco de jogo, como a travessia de Philippe Petit pela corda bamba com batimento, respiração e vento. Há playtest com a turma ao longo do semestre. [F23, F24]
- **Juice dentro do ciclo de produção.** No CTIN 489 da USC, juice aparece como aula na semana 1 ("Juice it or Lose It"), na semana 5 ("Creating Narrative Through Juice"), na 6 ("Juice #2") e na 15 ("Polish and Final Juice"); no CSCI 426 a aula 01 é Game Feel, logo depois da introdução. Juice é revisitado ao longo do projeto, não deixado para o fim. [F25, F26]
- **Taxonomia por módulo da engine.** Koubek organiza juice por subsistema: gráficos (tween, deformação, shader, modelo, VFX, partículas, permanência), câmera (follow, shake), áudio (SFX, música, grave), tempo (pausa, câmera lenta), física (tolerância de colisão, knockback, pulo), IA (comportamento irracional), "ludição" (balanceamento, número de inimigos, variação, aleatoriedade) e controle (ADSR, vibração). Para a engine própria, isso diz em que sistema cada efeito precisa de um gancho. [F9]

## Como aparece na prática

- Juicy Breakout (Jonasson e Purho, 2012) → o mesmo jogo, regras intactas, muda de seco para vivo só com camadas de feedback; o código aberto em zlib é a referência de como separar efeito de regra. [F7, F8, F9]
- Vlambeer, "The Art of Screenshake" (2013) → 30 mudanças pequenas num shooter, várias delas de balanceamento (menos vida, mais inimigos), mostrando que a fronteira entre feel e regra é porosa. [F9, F10]
- Celeste → dez técnicas de perdão com valores em pixels e um controlador de cerca de 5400 linhas, em boa parte tolerância invisível. [F28, F1]
- Super Smash Bros. → hitstop com fórmula, teto e vibração direcional, e uma restrição de design (o terceiro jogador) que limita a duração. [F16, F17]
- Bevy, exemplo `2d_screen_shake` → o modelo de trauma de Eiserloh com constantes explícitas e a separação entre câmera de lógica e câmera de render. [F12]
- Unreal, Camera Shake → os parâmetros mínimos de um tremor 3D e a atenuação por raio interno e externo. [F14]
- Halo Infinite e Cyberpunk 2077 → sliders por canal de efeito de câmera, citados como boa prática pela XAG 117. [F21]
- DigiPen DES 365 → o feel ensinado em menu, HUD e movimento, não só em combate. [F23]

## Armadilhas e erros comuns

- Tremor aleatório a cada quadro em vez de ruído suave com decaimento: o survey diz que o dirigido funciona melhor, e o modelo de trauma existe para resolver isso. [F1, F12]
- Deixar a lógica do jogo ler a câmera já tremida; o Bevy restaura a transformação antes do update justamente para evitar isso. [F12]
- Fazer a hurtbox vibrar junto com o sprite durante o hitstop, o que gera acertos inconsistentes; vibrar na vertical com o personagem no chão, o que enterra os pés. [F16]
- Usar `lerp` com fator fixo por quadro e ver a câmera mudar de comportamento quando o frame rate muda. [F20]
- Juice demais ou de menos: os extremos pioram a experiência, segundo o estudo de Kao citado no survey. [F1]
- Juice que contradiz o material ou o estilo: pedra elástica, poeira no ar, degradê em pixel art. [F11, F9]
- Juice que esconde o que importa: feedback excessivo pode mascarar a importância mecânica de um evento. [F1]
- Hitstop longo num jogo com muitos jogadores ou muitos inimigos, em que o congelamento atrasa o jogo ou abre brecha para terceiros. [F16]
- Assistência que o jogador percebe e passa a explorar; perdão bom é invisível. [F1]
- Gastar a produção inteira em polish: Swink avisa que polish consome tempo e recomenda construir só os sinais essenciais. [F2]
- Esquecer o desligamento: camera shake, bob e blur sem opção de desligar falham a XAG 117. [F21]
- Medir o feel numa build com latência alta de pipeline: o atraso do sistema pode passar de 100 ms antes de qualquer decisão de design. [F15]

## Fora do alvo

- Derivar gravidade e velocidade de pulo a partir de altura e distância (Pittman, "Building a Better Jump"): C5 e D4; aqui só a escolha do valor.
- Implementar o controlador de personagem, a colisão do corpo e o rig de câmera 2D e 3D (Keren, "Scroll Back"): D4.
- Física com "personalidade" via motor físico (Foddy, "Designing with Physics"): D3 e C6.
- Escrever o shader de aberração cromática, bloom e onda de choque: E3.
- Sistema de partículas como subsistema da engine: T3 e E3; aqui só o disparo e o desenho do efeito.
- Mixer, vozes e buses: T5. Escolha e edição dos arquivos de som: O3.
- Caminho de saída da vibração e dos gatilhos adaptativos no driver: T6.
- Pausa, câmera lenta e linhas de tempo como serviço da engine: T1.
- Informação do HUD e legibilidade de texto: M1.
- Protocolo formal de playtest, questionário e telemetria: M2.
- Abordagens acadêmicas de estética da ação, embodiment e teoria queer aplicada ao feel, citadas no survey: úteis como leitura crítica, mas o alvo do nó é construir e defender o feel de um jogo, não teorizar sobre ele.

## Livros e materiais para fichar

| Obra | Partes | Unidades | Por que esta |
|---|---|---|---|
| Swink, *Game Feel: A Game Designer's Guide to Virtual Sensation*, Morgan Kaufmann/Routledge, 2008 | Sumário aberto só até o cap. 4 (Introduction; Parte 1 Deconstruction: 1 Why Feel, Why Now?; 2 The Grand Scheme of Game Design; 3 Games that don't Feature Virtual Sensation; 4 What is Feel?); o resto do sumário não foi visto | 1, 2, 4, 8, 9 | É a obra que deu nome ao campo e o material da árvore para D4 e M3; os seis componentes e o playset organizam o nó inteiro |
| Pichlmair e Johansen, "Designing Game Feel: A Survey", IEEE Transactions on Games (arXiv 2011.09201), 2020 | Seções II a IV inteiras; a tabela I serve de índice de técnicas | 1 a 8 | Reúne mais de 200 fontes de praticantes e acadêmicas com números (gravidade, janelas de buffer, 50 ms de Disc Room) e organiza tudo em três domínios |
| Jonasson e Purho, "Juice It or Lose It", GDC Europe 2012, e o repositório `juicy-breakout` | Palestra inteira e o código | 4, 6, 9 | Demonstração canônica de juice sobre regras fixas, com código aberto para estudar a separação entre efeito e regra |
| Nijman, "The Art of Screenshake", 2013 (palestra) | Palestra inteira; não assistida, conhecida pela lista de Koubek e pela matéria do Game Developer | 4, 5, 7 | O complemento de ação em tempo real de Juicy Breakout, com camera kick, sleep e permanência |
| Koubek, Game Experience Design, aula 10 "Game Feel", Universität Bayreuth, 2017 (slides) | Aula inteira | 1 a 9 | Curso real que organiza o repertório por módulo da engine e junta as palestras principais com a contraindicação |
| Sakurai, coluna da Famitsu vol. 490 sobre hitstop (tradução Source Gaming) e a página Hitlag da SmashWiki | Coluna inteira; página inteira | 5 | O único caso de hitstop com fórmulas, tetos e restrições de design documentados |
| Microsoft, Xbox Accessibility Guideline 117 | Página inteira | 8 | Define o que todo efeito de câmera precisa permitir desligar |
| Thorson, "Celeste & Forgiveness" | Artigo inteiro | 3 | Lista de técnicas de perdão de um jogo de precisão, com valores em pixels |
| Penner, equações de easing | Sumário não aberto | 4 | Citado na aula de Koubek como a referência de tweening |
| Eiserloh, "Math for Game Programmers: Juicing Your Cameras With Math", GDC 2016 | Palestra não assistida; conhecida pela implementação do Bevy | 4, 7 | Origem do modelo de trauma e do tremor com Perlin noise |

## Fontes

F1. Artigo de revisão, Martin Pichlmair e Mads Johansen, "Designing Game Feel: A Survey", IT University of Copenhagen, 2020, https://ar5iv.arxiv.org/html/2011.09201 (lida: cerca de 100 mil dos 116 mil caracteres, ou seja, todo o corpo do texto; as referências do fim não foram lidas). Três domínios, definição de juice, gravidade de Super Meat Boy e Super Mario Bros., janelas de buffer de Mario e Braid, 50 ms de Disc Room, 23 casos de i-frames, spring-locked modes, screenshake dirigido, hitstop, câmera lenta, persistência, 5400 linhas do controlador de Celeste, resultado de Kao, neutralidade de valor. Números conferidos em 06/12/2026.

F2. Artigo, Steve Swink, "Game Feel: The Secret Ingredient", Gamasutra/Game Developer, 23/11/2007, https://www.gamedeveloper.com/design/game-feel-the-secret-ingredient (lida, página inteira). Seis componentes, sensibilidade, Zuma, Super Mario Bros., escalas de tempo de Mario 64, metáfora do gigante, polish como gasto de tempo, sinais qualitativos de feel bom, jardim de Miyamoto.

F3. Artigo, Steve Swink, "Principles of Virtual Sensation", Gamasutra/Game Developer, 14/11/2006, https://www.gamedeveloper.com/design/principles-of-virtual-sensation (lida, página inteira). Sete princípios da versão de 2006; o artigo não traz limiares numéricos.

F4. Página da editora, Routledge, *Game Feel* (Swink), https://www.routledge.com/Game-Feel-A-Game-Designers-Guide-to-Virtual-Sensation/Swink/p/book/9780123743282 (lida; o sumário exibido termina no capítulo 4). Descrição do playset e da play palette.

F5. Registro do livro, Internet Archive, https://archive.org/details/game-feel (lida, só a descrição; sem sumário). Confirma ISBN 978-0123743282 e o site com playset.

F6. Enciclopédia, Wikipedia, "Game feel", https://en.wikipedia.org/wiki/Game_feel (lida, página inteira, em 06/12/2026). Definição de Swink, subtipos de polish, ADSR na resposta, lista de princípios atribuída ao livro, relato de Sudnow.

F7. Página de sessão, GDC Vault, "Juice It or Lose It", Martin Jonasson e Petri Purho, GDC Europe 2012, https://gdcvault.com/play/1016487/Juice-It-or-Lose (lida, descrição).

F8. Código, repositório `grapefrukt/juicy-breakout`, https://github.com/grapefrukt/juicy-breakout (lida, só o README e a árvore de arquivos). Licença zlib, ActionScript 3, referências.

F9. Slides de aula, Jochen Koubek, Game Experience Design, aula 10 "Game Feel", Universität Bayreuth, 04/07/2017, https://medienwissenschaft.uni-bayreuth.de/wp-content/uploads/GxD-10-Game-Feel.pdf (lida inteira, por conversão do PDF em texto). Componentes de Swink, definição de polish do livro (p. 5), listas de Juicy Breakout, Nijman e Berbece, oil de Doucet, taxonomia por módulo, funções de easing, ADSR de Dotsenko, magnetismo, código de Pulver, verbos de Mario, contraindicação de Kelly.

F10. Notícia, Game Developer, "Vlambeer co-founder shares advice on building better action games", https://gamedeveloper.com/design/vlambeer-co-founder-shares-advice-on-building-better-action-games (lida, página inteira). 30 mudanças, tremor oposto ao tiro, 33% de explosões inofensivas.

F11. Página de sessão, GDC Vault, "Don't Juice It or Lose It", Folmer Kelly, GDC Europe 2014, https://gdcvault.com/play/1020861/Don-t-Juice-It-or (lida, descrição).

F12. Código, Bevy, exemplo `2d_screen_shake` (versão 0.17.3), https://docs.rs/bevy/0.17.3/src/2d_screen_shake/2d_screen_shake.rs.html (lida, arquivo inteiro). Constantes do trauma, Perlin noise, restauração da transformação. Conferido em 06/12/2026.

F13. Notícia, Game Developer, "Video: Sprucing up cameras with math" (sobre a palestra de Squirrel Eiserloh, GDC 2016), https://gamedeveloper.com/programming/video-sprucing-up-cameras-with-math (lida, página inteira; só lista os temas da palestra).

F14. Documentação, Epic Games, "Camera Shakes in Unreal Engine", https://dev.epicgames.com/documentation/unreal-engine/camera-shakes-in-unreal-engine (lida, página inteira, em 06/12/2026). Padrões, parâmetros e atenuação.

F15. Artigo com medições, Dan Luu, "Computer latency: 1977-2017", https://danluu.com/input-lag/ (lida, página inteira; medições de 2017).

F28. Artigo, Maddy Thorson, "Celeste & Forgiveness", https://maddymakesgames.com/articles/celeste_and_forgiveness/index.html (lida, página inteira). Dez técnicas; só valores em pixels, sem quadros.

F16. Tradução de coluna, Source Gaming, "Thoughts on Hitstop" (coluna de Masahiro Sakurai na Famitsu, vol. 490), 11/11/2015, https://sourcegaming.info/2015/11/11/thoughts-on-hitstop-sakurais-famitsu-column-vol-490-1/ (lida, página inteira). Sem valores em quadros além dos quatro quadros de transição.

F17. Wiki, SmashWiki, "Hitlag", https://www.ssbwiki.com/Hitlag (lida, página inteira, em 06/12/2026). Fórmulas e tetos de Melee, Brawl, Smash 4 e Ultimate.

F18. Página de projeto, Haptic Experience Lab, University of Waterloo, "Juicy Haptic Design: Vibrotactile Embellishments Can Improve Player Experience in Games", CHI 2021, https://uwaterloo.ca/haptic-experience-lab/projects/juicy-haptic-design-vibrotactile-embellishments-can-improve (lida, página inteira). Desenho com 38 participantes e resultados.

F19. Resumo de artigo, Smets e van der Spek, "That Sounds Juicy! Exploring Juicy Audio Effects in Video Games", ICEC 2021, https://research.tue.nl/en/publications/that-sounds-juicy-exploring-juicy-audio-effects-in-video-games/ (lida, só o resumo; o tamanho da amostra não aparece).

F20. Artigo, Scott Lembcke, "Improved Lerp Smoothing", Game Developer, 04/04/2018, https://gamedeveloper.com/programming/improved-lerp-smoothing- (lida, página inteira).

F21. Documentação, Microsoft, Xbox Accessibility Guideline 117, "Visual distractions and motion settings", https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/117 (lida, página inteira; data da página 13/11/2026, conferida em 06/12/2026; a página avisa que a versão atual migrou para docs.xbox.com).

F22. Documentação, More Mountains, Feel, https://feel-docs.moremountains.com/ (lida, só a página inicial e o índice; a lista de feedbacks deu 404).

F23. Notícia, DigiPen, "Class Select: Perfecting the Ineffable in DigiPen's Game Feel Course", 01/08/2023, https://www.digipen.edu/showcase/news/class-select-perfecting-ineffable-digipens-game-feel-course (lida, página inteira).

F24. `pesquisa-curriculos/digipen.md`, descrição de DES 365 Game Feel (visuais, áudio, programação e design; UI dinâmica, feedback em tempo real, sistemas de controle) (lida pela cópia do repositório).

F25. `pesquisa-curriculos/nav-usc-syllabi-design.md`, cronograma do CTIN 489, Spring 2025 (lida pela cópia do repositório).

F26. `pesquisa-curriculos/nav-usc-syllabi-programacao.md`, CSCI 426 Game Prototyping, Fall 2023 (lida pela cópia do repositório).

F27. `pesquisa-curriculos/nyu-game-center.md` (GAMES-UT 501 Principles of Game Feel, descrição truncada: teoria de game feel e "basic mathematical a…"), `pesquisa-curriculos/sheridan.md` (GAME22243 Game Asset Creation 3: Game Feel and Aesthetics, só o nome) e `pesquisa-curriculos/isart.md` (game feel nos anos 2, 3 e 4 de Programação) (lidas pela cópia do repositório). Só confirmam que o tema é disciplina própria; não sustentam tópico.

Só citadas (apareceram em F1 ou F9 e não foram abertas): Kao, "The effects of juiciness in an action RPG", *Entertainment Computing* 34, 2020; Hicks, Gerling, Dickinson e Vanden Abeele, "Juicy Game Design", CHI PLAY 2019; Doucet, "Oil it or Spoil it", 2016; Keren, "Scroll Back: The Theory and Practice of Cameras in Side-Scrollers", 2015; Pittman, "Building a Better Jump", GDC 2016; Foddy, "Designing with Physics", GDC; Berbece, "Why Your Death Animation Sucks", 2015; Dotsenko, "Designing Game Controls", 2017; Pulver, "Platforming Ledge Forgiveness"; Penner, easing equations; Fasterholdt, "You Say Jump, I Say How High?", 2016; Mark Brown, "Secrets of Game Feel and Juice", GMTK, 2015.

## Sem fonte conferida

- Os limiares numéricos de Swink para impressão de movimento, resposta instantânea e continuidade (os valores de 100 ms e 240 ms circulam em textos secundários, mas não foram lidos numa fonte que os atribua ao livro).
- Variação de pitch e de amostra para evitar repetição de som em acertos seguidos: técnica comum, mas nenhuma fonte aberta a descreve com números.
- Implementação de hitstop numa engine com passo fixo (congelar o relógio de jogo só para as entidades envolvidas ou para o mundo todo) e a interação com o buffer de input durante o congelamento.

## Lacunas

- O sumário completo do livro de Swink não foi visto: a página da Routledge corta no capítulo 4, o Internet Archive só traz descrição e a busca não achou outra cópia do índice.
- O PDF de aula de Rutgers (04_gamefeel) e a página de cursos GAMES-UT da NYU (HTTP 503) não abriram; a descrição completa de GAMES-UT 501 ficou truncada no arquivo do repositório. O outline do Sheridan GAME22243 não foi procurado de novo.
- Os artigos de Kao (2020) e de Hicks e colegas (2019) não foram lidos: core.ac.uk deu 403 e x-mol teve a verificação de segurança limitada. Os achados vêm só do survey F1; o tamanho de amostra de Kao (3018) apareceu apenas num resultado de busca e não entrou nos tópicos.
- As palestras de Nijman, Eiserloh e Sakurai (vídeo das oito técnicas de hitstop) não foram assistidas; o conteúdo veio de F9, F10, F12, F13 e F16.
- A janela de coyote time de Celeste: Thorson não dá número; um resultado de busca atribui "cinco quadros" a um site secundário que não foi aberto. Fica sem valor no arquivo.
- howlingmoonsoftware.com (a versão original do artigo de Lembcke) teve a verificação limitada e easings.net não resolveu DNS; a página de lista de feedbacks do Feel deu 404.
- O orçamento de buscas da sessão acabou antes de procurar fontes para pitch de som, háptica em DualSense e limiares de Swink; um novo turno pode fechar essas lacunas.
- Divergência registrada: a lista de sete princípios de Swink no artigo de 2006 (F3) difere da lista atribuída ao livro (F6). Não há valor numérico em disputa; as duas versões estão no tópico.
- Arquivo baixado: o PDF de Koubek (F9) foi salvo automaticamente pela ferramenta de leitura na pasta de resultados da sessão e convertido com `pdftotext` numa pasta temporária fora do repositório.
