# Diagnóstico: programação de jogos e gráficos

Regras em `00-como-funciona.md`.

## D1 Game loop, tempo, input, estado · alvo Domínio

- **Lembrar.** Quais são as etapas de um quadro num game loop típico?
- **Entender.** Explique a diferença entre passo de tempo variável e passo fixo e que problema cada um causa.
- **Aplicar.** Escreva um loop com passo fixo de simulação, acumulador de tempo e interpolação na hora de desenhar.
- **Analisar.** Num jogo, o personagem pula mais alto em monitores de 144 Hz do que nos de 60 Hz. Onde está o erro?
- **Avaliar.** Compare ler o estado do teclado a cada quadro com processar uma fila de eventos de entrada. Qual você usa para movimento, qual para digitar texto e o que fazer com um toque que começa e termina dentro do mesmo quadro?
- **Criar.** Escreva, sobre uma biblioteca fina como raylib ou SDL, um esqueleto de jogo com passo fixo, pausa, câmera lenta, troca de telas e remapeamento de teclas.

## D2 Arquitetura de gameplay · alvo Domínio

- **Lembrar.** O que é um ECS: o que são entidade, componente e sistema?
- **Entender.** Explique a diferença entre um modelo de objetos centrado em objetos e um centrado em propriedades.
- **Aplicar.** Modele como dados e sistemas um jogo com jogador, inimigos que perseguem, projéteis e itens coletáveis: quais arrays existem e quais funções os percorrem.
- **Analisar.** Num jogo orientado a dados, a ordem em que os sistemas rodam mudou e os projéteis passaram a atravessar inimigos. Explique que tipo de dependência escondida causa isso.
- **Avaliar.** Para um RPG tático por turnos com cem unidades e muitas regras de exceção, compare ECS, structs simples com um `switch` por tipo e objetos com métodos virtuais. Onde o estilo orientado a dados ajuda e onde só atrapalha?
- **Criar.** Implemente um jogo pequeno e completo em que todo o estado mora em arrays simples e pode ser salvo e recarregado com uma única escrita de memória.

## D3 Colisão e física com bibliotecas · alvo Competência

- **Lembrar.** O que são corpo estático, dinâmico e cinemático numa biblioteca de física?
- **Entender.** Explique por que um objeto muito rápido atravessa uma parede fina e como as bibliotecas tratam isso.
- **Aplicar.** Descreva como montar um personagem de plataforma numa biblioteca de física: que forma, que tipo de corpo e como detectar que está no chão.
- **Analisar.** Um personagem controlado por forças parece escorregadio e demora a responder. Que parâmetros e que escolha de modelo estão por trás disso?

## D4 Câmera, controle e personagem · alvo Domínio

- **Lembrar.** O que são "coyote time" e buffer de entrada?
- **Entender.** Explique por que uma câmera que segue o jogador de forma rígida incomoda e que técnicas a suavizam.
- **Aplicar.** Especifique o pulo de um personagem de plataforma a partir de altura máxima e tempo até o topo, deduzindo gravidade e velocidade inicial.
- **Analisar.** Escolha um jogo de ação que você conhece bem e decomponha o controle do personagem: aceleração, desaceleração, controle no ar, tolerâncias e o que a câmera faz em cada situação.
- **Avaliar.** Para um jogo de ação visto de cima, compare mira presa à direção do movimento, mira independente e mira assistida. Qual serve a que tipo de jogador e de controle?
- **Criar.** Faça um protótipo jogável de um personagem com movimento, pulo e uma ação, e ajuste até alguém de fora dizer que é bom de controlar.

## D5 Pipeline de assets e ferramentas · alvo Proficiência

- **Lembrar.** O que é um atlas de texturas?
- **Entender.** Explique por que jogos convertem assets para um formato próprio em vez de carregar o PNG e o JSON originais.
- **Aplicar.** Descreva um passo de build que transforma uma pasta de imagens num atlas mais um arquivo de índices e como o jogo lê o resultado.
- **Analisar.** O jogo demora 40 segundos para abrir. Como você descobre quanto disso é leitura de disco, decodificação e envio para a GPU?
- **Avaliar.** Compare assets convertidos no build, convertidos na primeira execução e carregados crus. Qual fluxo você adota para uma pessoa só que itera muito?

## D6 UI, save, cenas, build · alvo Competência

- **Lembrar.** Qual é a diferença entre interface de modo imediato e de modo retido?
- **Entender.** Explique por que salvar o jogo despejando a memória é rápido e por que isso quebra entre versões.
- **Aplicar.** Defina o formato de save de um jogo com inventário e progresso, incluindo o que acontece quando uma versão nova adiciona um campo.
- **Analisar.** O jogo roda na sua máquina e não abre na de um amigo. Liste as causas mais comuns e como você as elimina uma a uma.

## D7 Otimização em jogo · alvo Proficiência

- **Lembrar.** Qual é o orçamento de tempo de um quadro a 60 quadros por segundo?
- **Entender.** Explique a diferença entre um profiler por amostragem e um por instrumentação.
- **Aplicar.** Descreva como você instrumentaria um quadro para saber quanto tempo vai para simulação, IA e renderização.
- **Analisar.** O jogo cai de 60 para 20 quadros por segundo quando há muitos inimigos, mas o uso de CPU é baixo. O que isso sugere e como confirmar?
- **Avaliar.** Você tem uma semana para otimizar um jogo que roda a 40 quadros por segundo. Como decide onde gastar o tempo e quando parar?

## F1 IA: decisão · alvo Proficiência

- **Lembrar.** O que é uma máquina de estados finita?
- **Entender.** Explique o que uma behavior tree resolve que uma máquina de estados grande não resolve bem.
- **Aplicar.** Desenhe a máquina de estados de um guarda que patrulha, investiga um barulho, persegue e volta ao posto.
- **Analisar.** Um inimigo fica alternando entre perseguir e fugir a cada quadro. Qual é a causa típica e duas formas de corrigir?
- **Avaliar.** Compare máquina de estados, behavior tree e IA por utilidade para um jogo de ação com dez tipos de inimigo. Qual você escolhe e o que o faria trocar?

## F2 IA: movimento e pathfinding · alvo Proficiência

- **Lembrar.** O que é a heurística no algoritmo A*?
- **Entender.** Explique o que acontece com o A* se a heurística superestimar o custo real.
- **Aplicar.** Escreva o comportamento de steering "buscar" e "chegar" para um agente com velocidade máxima.
- **Analisar.** Cinquenta unidades pedem caminho no mesmo quadro e o jogo engasga. Que alternativas existem ao A* individual por unidade?
- **Avaliar.** Compare grade, grafo de pontos de passagem e malha de navegação para um jogo 2D visto de cima com obstáculos destrutíveis.

## F3 IA: percepção, planejamento, tática · alvo Noção

- **Lembrar.** O que é um mapa de influência?
- **Entender.** Explique a ideia de planejamento por objetivos e em que tipo de jogo ele compensa o custo.
- **Aplicar.** Para um jogo tático em grade, descreva como montaria um mapa de influência e que decisão de uma unidade ele alimentaria.

## G1 Redes · alvo Noção

- **Lembrar.** Qual é a diferença entre TCP e UDP?
- **Entender.** Explique por que jogos de ação costumam preferir UDP.
- **Aplicar.** Descreva, chamada por chamada, um cliente e um servidor UDP mínimos que trocam uma mensagem.

## G2 Multiplayer · alvo Noção

- **Lembrar.** O que é um servidor autoritativo?
- **Entender.** Explique o que são predição no cliente e reconciliação e que problema elas resolvem.
- **Aplicar.** Num jogo de luta online simples, diga o que o cliente envia, o que o servidor decide e o que aparece na tela quando a resposta chega atrasada.

## E1 Gráficos 2D · alvo Proficiência

- **Lembrar.** O que é rasterização?
- **Entender.** Explique como se decide se um pixel está dentro de um triângulo.
- **Aplicar.** Escreva a função que desenha um sprite num buffer de pixels com posição, recorte nas bordas e transparência.
- **Analisar.** Um jogo em pixel art treme e mostra linhas entre os tiles quando a câmera se move. Quais são as causas e as correções?
- **Avaliar.** Para um jogo em pixel art, compare renderizar na resolução nativa e ampliar com renderizar direto na resolução da tela. O que cada escolha custa em nitidez, rotação e interface?

## E2 Pipeline 3D · alvo Proficiência

- **Lembrar.** Quais são os espaços de coordenadas entre o modelo e a tela?
- **Entender.** Explique para que serve o buffer de profundidade e o que é "z-fighting".
- **Aplicar.** Dado um vértice em espaço de modelo e as matrizes de modelo, câmera e projeção, descreva cada passo até a coordenada de pixel.
- **Analisar.** Uma malha aparece do avesso, com as faces de trás visíveis e as da frente sumidas. Que duas configurações você verifica?
- **Avaliar.** Compare OpenGL, Vulkan e uma camada fina de abstração de GPU para a sua engine, pesando o que você quer aprender e o que quer entregar.

## E3 GPU e shaders · alvo Proficiência

- **Lembrar.** Qual é a diferença entre vertex shader e fragment shader?
- **Entender.** Explique por que muitas chamadas de desenho pequenas são mais lentas do que poucas grandes.
- **Aplicar.** Escreva um fragment shader de iluminação difusa com uma luz direcional e uma textura.
- **Analisar.** As sombras de um shadow map aparecem com listras sobre superfícies iluminadas. O que causa isso e quais são os ajustes usuais?
- **Avaliar.** Para iluminação num jogo 2D, compare luzes por shader com mapa de normais, luzes desenhadas como sprites aditivos e iluminação pintada à mão. Qual serve a que estilo?

## E4 Estruturas espaciais e culling · alvo Competência

- **Lembrar.** O que é culling por frustum?
- **Entender.** Compare uma grade uniforme com uma quadtree: quando cada uma é melhor?
- **Aplicar.** Escreva o teste que diz se uma esfera está fora de um frustum definido por seis planos.
- **Analisar.** Num mundo de voxels, desenhar um cubo por bloco é inviável. Decomponha o problema: o que precisa ser desenhado de fato e que estrutura permite descobrir isso rápido?

## E5 Animação · alvo Noção

- **Lembrar.** O que é animação por esqueleto?
- **Entender.** Explique a diferença entre cinemática direta e inversa com o exemplo de um braço alcançando um objeto.
- **Aplicar.** Dado um braço de dois ossos em 2D e um alvo ao alcance, calcule os dois ângulos.
