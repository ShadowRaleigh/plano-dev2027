# C2 Quaternions, interpolação e splines

Alvo: Competência. Precisa antes: C1. Detalhado em 04/12/2026.

## Escopo

Este nó cobre três coisas ligadas por uma ideia só, a de que um valor que muda no tempo precisa de uma representação e de uma regra de passagem entre amostras. A primeira é a orientação em 3D como quaternion: como se constrói, compõe, converte de e para matriz, e quais armadilhas de convenção e de precisão aparecem em código real. A segunda é a interpolação, tanto de orientação (lerp, nlerp, slerp, spline de rotações) quanto de escalares e vetores com o tempo normalizado e a reparametrização. A terceira são as curvas cúbicas (Hermite, Bézier, Catmull-Rom), a forma de juntá-las em splines com continuidade controlada e a parametrização por comprimento de arco para mover um objeto a velocidade escolhida. Valores numéricos de bibliotecas e de especificações abaixo valem na data da conferência (04/12/2026), porque o código das bibliotecas muda.

Fronteiras. Vetores, matrizes, rotação por matriz, ângulo-eixo e coordenadas homogêneas são de C1; aqui a matriz aparece só como origem e destino de conversões. Controle de câmera (entrada, sensibilidade, estados de câmera, colisão de câmera) é de D4; aqui entra apenas a matemática da orientação da câmera (por que acumular rotações em quaternion dá roll, como separar yaw e pitch, como interpolar). Esqueleto, skinning, blend trees e IK são de E5; aqui entra só a interpolação de poses que eles consomem e o formato de keyframe do glTF. Integração de movimento e dinâmica de corpo rígido são de C6 e de C5; aqui entra só a equação da derivada do quaternion e a renormalização, porque são operações sobre quaternion. Curvas de B-spline, NURBS e superfícies bicúbicas ficam de fora (ver Fora do alvo).

Competência pede analisar. Na prática, a pessoa precisa conseguir: escolher entre matriz, Euler e quaternion justificando por custo e por singularidade; ler e depurar uma biblioteca de quaternions em C (convenção de ordem dos componentes, handedness, ordem de multiplicação, normalização implícita); escolher nlerp ou slerp pelo caso e explicar o que se perde em cada um; montar uma spline de Catmull-Rom ou Hermite a partir de pontos, decidir a parametrização e a continuidade nas juntas; mover um objeto por ela a velocidade constante com uma tabela de comprimento; e reconhecer os sintomas dos erros típicos (long way around, roll acumulado, cúspide, velocidade que oscila).

## Tópicos

### Unidade 1: O quaternion como rotação

- **Representação e ordem dos componentes.** Um quaternion guardado em quatro floats é (x, y, z, w) em cglm desde a versão 0.3.6 (antes era w, x, y, z) e também em raymath, onde a identidade é (0, 0, 0, 1). O arquivo do HandmadeMath usa o mesmo par escalar/vetor de quatro números. Ao trocar de biblioteca ou ler um formato de arquivo é preciso conferir a ordem, porque trocá-la em silêncio produz rotações erradas, não erro de compilação. [F6, F8, F9]
- **Unitário, norma e renormalização.** Só quaternion unitário representa rotação. As bibliotecas abertas tratam isso de modos diferentes: cglm normaliza a entrada em `quat_mat3`, `quat_mat4` e `quat_rotatev` e, ao normalizar, devolve a identidade quando o quadrado da norma não é positivo; raymath assume normalizado em `QuaternionToMatrix` (não normaliza), e o seu `QuaternionNormalize` usa divisor 1 quando a norma é zero, devolvendo o próprio vetor nulo; HandmadeMath normaliza em `QToM4`. A pessoa precisa saber qual contrato a sua biblioteca assume. [F6, F8, F9, F11]
- **Produto de Hamilton e ordem de composição.** O produto não é comutativo. Em cglm, `quat_mul(p, q)` é a rotação q seguida de p; Bobick escreve o mesmo como q2·q1 para aplicar q1 e depois q2. A decisão a analisar é qual convenção (rotação no referencial local ou no global) o código está usando antes de multiplicar um delta por uma orientação armazenada. [F6, F11]
- **Conjugado e inverso.** Para unitário, o inverso é o conjugado. HandmadeMath e raymath calculam o inverso dividindo o conjugado pelo quadrado da norma, portanto funcionam também sem normalização; cglm exige entrada não nula. Cuidado com `QuaternionDivide` do raymath: é divisão componente a componente, não a divisão de quaternions que o nome sugere. [F8, F9, F6, F11]
- **Rotacionar um vetor.** A definição é q v q⁻¹ com v como quaternion de parte escalar zero. Código real evita montar dois produtos de quaternion: HandmadeMath usa t = 2(q.xyz × v) e depois v + w·t + q.xyz × t (atribuída no código a Molecular Matters), e cglm normaliza o quaternion antes de rotacionar. [F9, F6, F11]
- **Dupla cobertura (q e −q).** Os dois quaternions representam a mesma rotação. Isso exige que a comparação trate os dois como iguais (`QuaternionEquals` do raymath faz isso com tolerância relativa) e que toda interpolação decida qual sinal usar (Unidade 3). [F8, F10]
- **Ângulo-eixo e casos degenerados.** A conversão normaliza o eixo e usa metade do ângulo. Eixo de comprimento zero devolve identidade em raymath; na conversão inversa, ângulo zero deixa o eixo indeterminado e raymath escolhe (1, 0, 0), e normaliza antes se |w| > 1 por erro de arredondamento. [F8, F6]
- **Por que quaternion e não matriz ou Euler.** O argumento clássico (Bobick, texto datado): a matriz usa nove números para três graus de liberdade e deriva com o tempo, exigindo reortonormalização; Euler é compacto mas compõe mal, interpola mal e tem gimbal lock; o quaternion compõe com poucas operações (o artigo conta cerca de 8 multiplicações e 4 divisões contra cerca de 27 multiplicações e 18 somas da matriz). Esses números de custo são de uma época anterior a SIMD e devem ser tratados como ordem de grandeza. [F11]

### Unidade 2: Conversões e construções

- **Quaternion para matriz.** Fórmula direta de nove produtos aproximadamente, válida só para unitário. cglm também oferece as versões transpostas (`mat3t`, `mat4t`), o que importa por causa da convenção linha/coluna da matriz de destino. [F6, F8, F11]
- **Matriz para quaternion de forma estável.** Calcular w pela raiz do traço falha perto de rotações de 180 graus. raymath compara os quatro candidatos baseados na diagonal e usa o maior; HandmadeMath usa o método de Mike Day, que ramifica pela diagonal. A pessoa precisa saber explicar por que existe a ramificação. [F8, F9]
- **Rotação mínima entre dois vetores.** Em HandmadeMath, xyz é o produto vetorial e w = 1 + dot, depois normaliza; cglm exige entradas unitárias e devolve identidade para vetores paralelos. O caso antiparalelo é o que quebra a fórmula: raymath e cglm escolhem um eixo perpendicular e fazem 180 graus. [F9, F6, F8]
- **Euler para quaternion e de volta, e gimbal lock.** Euler é entrada e saída, não armazenamento. raymath documenta a ordem ZYX e retorna roll, pitch e yaw em x, y, z (atenção: na ida, `QuaternionFromEuler(pitch, yaw, roll)` usa o primeiro argumento no eixo x, então o mesmo eixo se chama pitch na entrada e roll na saída); limita a entrada do `asin` a [−1, 1] e, quando |sen(pitch)| ≥ 0,9999995, põe a rotação inteira em roll e zera yaw. Bobick descreve o gimbal lock como a perda de um grau de liberdade quando um giro de 90 graus alinha dois eixos. [F8, F11]
- **Look rotation.** cglm tem `quat_for` (direção e vetor up, convenção right-handed, com um comentário de que no left-handed a negação não é necessária), `quat_forp` (a partir de duas posições) e `quat_look` (matriz de view a partir da posição e da orientação). A doc não diz o que acontece quando a direção é paralela ao up; essa é a armadilha clássica. [F6]
- **Handedness e convenção de matriz.** HandmadeMath mantém variantes RH e LH só onde a convenção muda o resultado (`QFromAxisAngle`, `M4ToQ`, `RotateV3AxisAngle`); a variante LH do axis-angle chama a RH com o ângulo negado. A pessoa precisa conseguir dizer quais funções dependem da convenção e quais não. [F9]

### Unidade 3: Interpolação de orientação

- **Lerp, nlerp e slerp.** `QuaternionLerp` do raymath e `glm_quat_lerp` do cglm não normalizam nem escolhem o caminho curto. Nlerp faz lerp e normaliza; slerp usa pesos de seno. Quando o produto escalar é negativo, o `glm_quat_nlerp` do cglm inverte o alvo e o `glm_quat_slerp` inverte a origem (dá a mesma rotação, com o resultado de sinal trocado); `QuaternionNlerp` e `QuaternionSlerp` do raymath invertem o alvo; em HandmadeMath, `NLerp` não inverte, e `SLerp` inverte o alvo. Passar quaternions com dot negativo ao nlerp do HandmadeMath faz o caminho longo. Detalhe do cglm: o fallback do slerp para lerp usa as entradas originais, sem a inversão e sem renormalizar. [F6, F8, F9]
- **Caminho curto e caminho longo.** O teste do sinal do dot escolhe o arco curto da hiperesfera; cglm oferece `slerp_longest` para o oposto de propósito. glTF faz o mesmo no slerp: se d < 0, nega d e todos os componentes do segundo quaternion. [F6, F14]
- **Limiares de fallback do slerp.** Perto de ângulo zero o sen(θ) tende a zero. Cada biblioteca escolhe um limiar diferente: cglm cai para lerp quando o seno é menor que 0,001; raymath cai para nlerp quando cos > 0,95 e faz a média quando sen(θ/2) < EPSILON; HandmadeMath cai para nlerp quando dot > 0,9995; o artigo de Blow recomenda 0,9995 e clamp do dot em [−1, 1] antes do `acos`; a especificação glTF faz clamp do dot em [0, 1] depois da troca de sinal, deixa o ε "definido pela implementação" (com nota de que muitas implementações usam 10⁻⁶) e exige renormalizar o fallback. Os valores divergem e a decisão é de qual erro se tolera. [F6, F8, F9, F10, F14]
- **Propriedades que nenhum método tem juntas.** Pela tabela de Blow (que atribui a popularização do nlerp a Casey Muratori e cita o texto dele com Charles Bloom): slerp tem velocidade constante e torque mínimo mas não é comutativo; nlerp é comutativo e de torque mínimo mas sem velocidade constante; lerp de log-quaternion é comutativo e de velocidade constante mas sem torque mínimo. [F10]
- **Quando usar nlerp.** O argumento de Blow é que a velocidade constante só importa se a animação original foi autorada com quaternions de velocidade constante, o que quase nunca ocorre; a exportação costuma amostrar em taxa fixa (cita 30 Hz) e comprimir por ajuste de spline, então o interpolador em tempo de execução só preenche lacunas. Nlerp também dá o mesmo resultado em qualquer ordem na mistura de mais de duas animações. Bobick, ao contrário, recomenda cautela com slerp em jogos de ação em primeira pessoa por latência. As duas posições são conferidas, e o ponto prático é medir antes de otimizar. [F10, F11]
- **Derivação do slerp sem fórmula de cor.** Blow deriva o slerp ortonormalizando v1 contra v0 e girando no plano das duas entradas: r = v0·cos θ + v2·sin θ com θ = t·θ0. Essa forma explica por que as entradas precisam ser unitárias e linearmente independentes, e o HandmadeMath usa a equivalência: para entradas unitárias, normalizar a soma ponderada por sen((1−t)θ0) e sen(tθ0) dá o mesmo que dividir por sen(θ0). [F10, F9]
- **Spline de rotações: exp, log e Squad.** Squad (Shoemake, 1987) interpola o segmento entre p e q usando dois quaternions internos a e b, com três slerps aninhados; a e b saem de logaritmos das rotações relativas aos vizinhos, calculados no referencial local, de forma análoga aos pontos "quadrangle" do Catmull-Rom uniforme. A doc que li registra duas ressalvas: a prova de continuidade de tangente de Shoemake é considerada falha (provas de Kim et al., 1996, e Dam et al., 1998), e o caso com tempos não uniformes é extensão da própria doc, com variante centrípeta (`alpha=0.5`). [F18]
- **Spline de rotações no formato do glTF e do raymath.** Alternativa sem log: aplicar a fórmula de Hermite componente a componente aos quatro números do quaternion e renormalizar. glTF define o modo CUBICSPLINE assim para rotações; `QuaternionCubicHermiteSpline` do raymath faz o mesmo e cita o glTF. [F14, F8]

### Unidade 4: Tempo normalizado, escalares e reparametrização

- **Parâmetro de keyframe.** Entre dois keyframes k e k+1, t_t = (t_atual − t_k)/(t_{k+1} − t_k). Fora do intervalo, o glTF segura o primeiro ou o último valor; no instante exato de um keyframe usa o valor dele sem interpolar; os tempos precisam ser estritamente crescentes. STEP mantém o valor do keyframe anterior; LINEAR em rotação é slerp. [F14, F13]
- **Utilitários de intervalo sem proteção.** `Lerp`, `Normalize` e `Remap` do raymath não fazem clamp, e `Normalize` e `Remap` dividem por zero se o intervalo é degenerado; `Wrap` usa `floorf`. cglm tem `lerpc` para a versão com clamp. Decidir onde clampar é parte do projeto de uma API de interpolação. [F8, F6]
- **Reparametrização e easing como curva 1D.** Funções de easing são curvas normalizadas (0 em 0, 1 em 1) e trocar a curva é reparametrizar o tempo. A palestra de Eiserloh (GDC 2019) lista ajuste, emenda, reparametrização, continuidade e controle de forma como a base comum de curvas e easing; só vi a descrição da palestra. O caso de código visto é `glm_decasteljau` do cglm, que resolve o parâmetro de uma Bézier cúbica a partir de um valor (com tolerância 1e-9, máximo de 1000 iterações), ou seja, inverte a curva como função de tempo. [F24, F7, F16]

### Unidade 5: Curvas cúbicas

- **Bézier e Hermite como base polinomial.** O cglm define as duas matrizes de base com os vetores internos (−1, 3, −3, 1), (3, −6, 3, 0), (−3, 3, 0, 0), (1, 0, 0, 0) para Bézier e (2, −3, 0, 1), (−2, 3, 0, 0), (1, −2, 1, 0), (1, −1, 0, 0) para Hermite. Como o `mat4` do cglm é coluna-maior, esses vetores são colunas: a Bézier é simétrica e não muda, mas a de Hermite, lida como linhas, sai transposta em relação à forma de livro (linhas (2, −2, 1, 1), (−3, 3, −2, −1), (0, 0, 1, 0), (1, 0, 0, 0)); a ordem do vetor de controle também difere (p0, p1, t0, t1 na Hermite). A forma polinomial de Hermite, 2t³−3t²+1 e companhia, é a que o raymath e o glTF usam; um bom exercício é verificar as duas formas contra a forma de Bézier. [F7, F14, F8]
- **De Casteljau.** Tratar t como razão e repetir o lerp entre os pontos de controle até sobrar um ponto; o mesmo procedimento, guardando os pontos de cada lado, divide a curva em duas do mesmo grau. Serve para avaliar com estabilidade e para dividir uma curva. [F16]
- **Derivada, tangente e velocidade.** A derivada de uma Bézier de grau n é uma Bézier de grau n−1 com pesos n(w_{i+1} − w_i); para cúbica, 3(w1−w0), 3(w2−w1), 3(w3−w2). A tangente é a derivada normalizada, e o módulo da derivada é a velocidade da parametrização, que não é constante. [F16, F17]
- **Hermite, Bézier e Catmull-Rom são a mesma cúbica em coordenadas diferentes.** Dividir as tangentes de Hermite por 3 dá os pontos internos da Bézier; para Catmull-Rom uniforme a tangente em i é (x_{i+1} − x_{i−1})/2 e os pontos internos de Bézier são x_i ± (x_{i+1} − x_{i−1})/6. A matriz do segmento é ½·[[−1,3,−3,1],[2,−5,4,−1],[−1,0,1,0],[0,2,0,0]] aplicada a x_{i−1}…x_{i+2}. [F19, F16]
- **Catmull-Rom: tensão e extremos.** Pomax escala as tangentes por uma tensão τ: (p2 − p0)/(2τ) e (p3 − p1)/(2τ); τ maior dá tangentes menores e curva mais perto de segmentos retos. A curva precisa de pelo menos quatro pontos e o primeiro e o último segmentos não têm vizinho para a tangente; a doc de splines trata isso em página própria de "end conditions". A decisão de projeto é duplicar, refletir ou extrapolar o ponto de borda. [F16, F19]
- **Parametrização do Catmull-Rom.** Yuksel, Schaefer e Keyser (2011) mostram que, entre as parametrizações da família α ∈ [0, 1] (uniforme a chordal), a centrípeta (α = 1/2) é a única que garante ausência de cúspides e autointerseções dentro de um segmento; perto da uniforme aparecem cúspides e autointerseções e, perto da chordal, a curva se afasta mais do polígono de controle e dos keyframes (o exemplo de animação de árvore da página). A página não traz a fórmula dos nós em texto; ela vem de outra fonte, não conferida (ver Lacunas). [F15]
- **Tangentes em Hermite escalonadas pelo intervalo de tempo.** No glTF, as tangentes de entrada e saída são multiplicadas pela duração do segmento t_d, e o formato guarda por keyframe uma tangente de entrada, o valor e uma tangente de saída (a saída tem três vezes o número de entradas, no mínimo dois keyframes). Esquecer o t_d muda a velocidade e é erro comum em importadores. [F14, F13]
- **Divisão e tessellation por tolerância.** Achatar a curva com t uniforme é simples e perde precisão para interseção e curvatura. O Godot subdivide pela metade até o ponto médio cair dentro de uma tolerância angular (padrões `tolerance_degrees` = 4 e `max_stages` = 5, até 32 subdivisões por segmento), de modo que trechos curvos ganham mais pontos. [F16, F20]

### Unidade 6: Splines compostas e continuidade

- **Mapa de t global para segmento e t local.** Uma spline de várias cúbicas recebe t em [0, 1], escolhe o índice do segmento e reescala o t local. É o ponto onde o erro de off-by-one e o tratamento do último ponto aparecem. [F17]
- **Continuidade C0, C1, C2 e G1.** C1 pede derivadas iguais na junta; G1 pede só a mesma direção. Catlike Coding usa os modos de controle Free, Aligned e Mirrored: Mirrored mantém a velocidade igual dos dois lados, Aligned só a direção, Free nenhuma. A fonte de Holmér sobre o tema só foi vista por citação. [F17, F26, F27]
- **Juntas em poly-Bézier.** Pomax mostra que cada junta exige que o ponto final de um segmento seja o inicial do próximo e que a suavidade vem de espelhar o último ponto de controle pelo ponto da junta; conclui que poly-Béziers quadráticas são ruins para edição, porque algumas configurações não têm solução válida, e que cúbicas funcionam bem. [F16]
- **Loop e modos de percurso.** Uma spline fechada junta o primeiro ao último ponto, com casos de borda na avaliação e uma tangente a mais para tratar; o caminhador do Catlike Coding tem os modos Once, Loop e PingPong. Adicionar um segmento a uma spline fechada pode embaraçar a curva sem torná-la inválida. [F17]

### Unidade 7: Mover objetos ao longo da curva

- **t igual não é distância igual.** Passos iguais em t espaçam os pontos de modo desigual; o caminhador do Catlike Coding avança t linearmente com o tempo e, como o próprio tutorial mostra que a velocidade varia ao longo da curva, não anda a velocidade constante (o tutorial não diz isso com essas palavras). O mesmo problema aparece no trabalho de path following do curso CS 460 da DigiPen (versão de um ex-monitor): caminho de Catmull-Rom "parametrizado por comprimento de arco numericamente" para controlar a velocidade. [F16, F17, F3]
- **Tabela de comprimento e sua inversão.** Técnica prática de Pomax para andar a intervalos fixos: amostrar a curva em t regulares, guardar a distância acumulada em cada amostra, escolher o t amostrado cuja distância é a mais próxima da pedida, e refinar por interpolação entre as duas amostras vizinhas quando há poucas amostras. Ele cita Eberly como alternativa e acha a tabela mais simples. [F16, F22]
- **Integração numérica e inversão do comprimento.** A biblioteca Geometric Tools integra a velocidade por Romberg (ordem padrão 8), guarda em cache os comprimentos por segmento e inverte s(t) por bisseção (limite padrão de 1024 iterações), com chute inicial linear pela fração do comprimento total; o comentário no código nota que F' = velocidade ≥ 0, então F é não decrescente, e que um híbrido Newton-bisseção é possível. O documento de Eberly lista Newton e bisseção como as duas soluções numéricas. [F21, F22]
- **Comprimento é aproximado.** No Godot, `bake_interval` (padrão 0,2 m) controla a densidade dos pontos em cache; `sample_baked` interpola linearmente entre os dois pontos mais próximos (a opção cúbica segue melhor a curva e custa mais) e `get_baked_length` depende dessa densidade. O erro de uma tabela esparsa aparece como erro de velocidade, não de posição. [F20]
- **Orientar o objeto ao longo da curva.** Duas decisões: o forward vem da tangente, e o up vem de algum método. Catlike Coding usa `LookAt`, que mantém o objeto em pé pelo up do mundo; Pomax compara o referencial de Frenet, que gira de modo abrupto, com o rotation-minimizing frame calculado por reflexões sucessivas; o Godot assa vetores up no cache por distância (`up_vector_enabled`, usado pelo `PathFollow3D` em `ROTATION_ORIENTED`) e guarda uma inclinação (tilt) por ponto de controle, somada à que o `PathFollow3D` calcula. [F17, F16, F20]
- **Velocidade como variável de animação.** No path following do CS 460 (ten Bosch), a animação parada e a de corrida são misturadas pela velocidade ao longo do caminho; o assunto de mistura é de E5, mas depende de a velocidade ser controlada, isto é, da parametrização por comprimento. [F3]

### Unidade 8: Fronteira com câmera e simulação (só a matemática)

- **Yaw e pitch separados em vez de acumular delta.** O problema recorrente é a câmera que ganha roll ao se multiplicar rotações incrementais num quaternion armazenado. A discussão do fórum da Unreal que li resolve fazendo a conta num referencial local ou alinhado à gravidade, aplicando o yaw ao personagem, o pitch à câmera e limitando o pitch; aplicar deltas direto no espaço do mundo causou saltos, inclusive um flip de 180 graus. O controle em si é de D4. [F23, F11]
- **Interpolação de câmera.** Para suavizar a câmera entre dois estados vale o mesmo critério da Unidade 3 (caminho curto, nlerp contra slerp); `quat_look` e `quat_for` do cglm dão a orientação a partir de posição e alvo. [F6, F10]
- **Derivada do quaternion e renormalização.** Para integrar orientação, converter a velocidade angular em quaternion (0, ω) e usar dq/dt = 0,5·ω·q; o erro de integração faz o quaternion perder o comprimento unitário e é preciso renormalizar depois da integração (Fiedler, "Physics in 3D", em Gaffer on Games). O mesmo texto interpola o estado anterior e o atual da física para renderizar. A dinâmica é de C6. [F12]

## Como aparece na prática

- raymath e HandmadeMath, bibliotecas de uma só header em C, escolhem nlerp como fallback do slerp com limiares diferentes (0,95 e 0,9995) → a divergência é decisão de engenharia e não regra matemática. [F8, F9]
- O glTF 2.0 define LINEAR para rotação como slerp com troca de sinal e fallback para lerp renormalizado, e CUBICSPLINE com tangentes multiplicadas por t_d → o formato de intercâmbio de animação fixa o que o runtime precisa implementar. [F14, F13]
- O raymath implementa `QuaternionCubicHermiteSpline` já para o glTF → exemplo de spline de quaternion sem Squad, em C. [F8]
- `QuaternionFromVector3ToVector3` e `glm_quat_from_vecs` tratam o caso antiparalelo à parte → o caso degenerado precisa de código próprio. [F8, F6]
- Curso CS 460 da DigiPen, segundo a página de um ex-monitor: skeletal animation com slerp, path following com Catmull-Rom parametrizado por comprimento de arco, IK por CCD e dinâmica de corpo rígido → o quarto de um currículo de animação reúne quase tudo deste nó. [F3, F2]
- O Godot guarda curvas 3D já "assadas" por distância, com up vectors e tilt → a engine paga o custo da tabela de comprimento uma vez, na edição. [F20]
- Geometric Tools implementa `SubdivideByLength` com `GetTime` por bisseção → referência aberta em C++ de como inverter o comprimento de arco. [F21]

## Armadilhas e erros comuns

- Interpolar quaternions com produto escalar negativo sem inverter o sinal, indo pelo caminho longo; em HandmadeMath o `NLerp` não inverte e o chamador tem de fazê-lo. [F9, F6]
- Normalizar quaternions de forma inconsistente: umas funções da biblioteca normalizam a entrada e outras assumem unitário. [F6, F8, F9]
- Confundir a ordem de composição e a ordem de armazenamento (xyzw contra wxyz). [F6, F11]
- Usar `acos` sem clamp de [−1, 1] ou dividir por sen(θ) perto de zero. [F10, F6]
- Acumular rotações de câmera incrementais num quaternion e obter roll. [F23, F11]
- Esquecer o antiparalelo na rotação entre vetores e a direção paralela ao up no look rotation. [F8, F6]
- Reparametrizar mal um Catmull-Rom: a parametrização uniforme pode gerar cúspides e autointerseções dentro de um segmento. [F15]
- Mover por t esperando velocidade constante, ou ter tabela de comprimento esparsa demais. [F17, F20]
- Esquecer o fator t_d nas tangentes de Hermite ao ler glTF. [F14]
- Frenet para orientar objeto numa curva 3D com giros abruptos de up. [F16]
- Poly-Bézier quadrática para curva editável. [F16]
- Renormalizar só às vezes depois de integrar orientação; o erro cresce. [F12]

## Fora do alvo

- B-splines uniformes e não uniformes, NURBS, globalização e superfícies bicúbicas (Lengyel, capítulo 11): o alvo Competência pede usar e analisar Catmull-Rom, Hermite e Bézier em animação e caminhos. [F4]
- Curvatura e torsão como teoria, aproximação de curvas por arcos de círculo, offset de curvas, interseção curva-curva e ajuste de curvas a pontos (seções do primer de Pomax): são de gráfico vetorial e CAD. [F16]
- Álgebra geométrica, rotores e álgebra de Grassmann (Lengyel, *Foundations of Game Engine Development*, vol. 1): aprofundamento teórico além do uso de quaternion. [F5]
- Cinemática inversa, skinning, blend trees e retargeting: E5. [F3]
- Dinâmica de corpo rígido, tensor de inércia e integradores: C5 e C6. [F4]
- Entrada e comportamento de câmera (suavização, estados, colisão): D4.
- Complexos e identidades trigonométricas como revisão: C1 e fundamentos. [F1, F4]

## Livros e materiais para fichar

| Obra | Capítulos ou partes que servem | Unidades do nó que cobre | Por que esta e não outra |
|---|---|---|---|
| Lengyel, *Mathematics for 3D Game Programming and Computer Graphics*, 3ª ed., 2011 | Capítulo 4, seção 4.6 Quaternions (4.6.1 a 4.6.3, incluindo interpolação esférica linear); capítulo 11 Curves and Surfaces (11.1 a 11.5 e 11.8); apêndice A (números complexos). Sumário aberto na página do livro | 1, 3, 5, 6 | É a referência principal do INF706 de Sherbrooke, que cobre exatamente quaternion e interpolação/spline; é a mesma obra da árvore |
| Lengyel, *Foundations of Game Engine Development*, vol. 1, Mathematics, 2016 | Seção 2.7 Quaternions (2.7.1, 2.7.2) e 4.4.3 Rotors; sem seção de interpolação | 1 (complemento) | Cobre o quaternion, mas não slerp nem splines; serve só como segunda leitura da Unidade 1 |
| Pomax, *A Primer on Bézier Curves* (online) | Seções de de Casteljau, divisão, derivadas, tangentes e normais, arc length, tracing at fixed distance intervals, Bézier e Catmull-Rom, poly-Bézier. Sumário de 45 seções aberto; corpo lido só em parte | 5, 6, 7 | A melhor fonte aberta de uma só página para curvas cúbicas com código e caveats |
| Documentação do pacote `splines` (Python), páginas sobre Catmull-Rom, Squad, end conditions, re-parameterization | Páginas de Catmull-Rom uniforme e Squad lidas; as demais só no menu | 3, 5, 6 | Deriva as fórmulas com álgebra simbólica e cobre rotações e curvas num só lugar |
| Jonathan Blow, "Understanding Slerp, Then Not Using It" | Artigo inteiro | 3 | Argumento de projeto sobre nlerp contra slerp, com a tabela de propriedades |
| Bobick, "Rotating Objects Using Quaternions" | Artigo inteiro | 1, 2 | Introdução curta e datada, útil como linha de base para o debate de custo |
| Especificação glTF 2.0, seção de animações | Computing Interpolated Values e o campo de interpolação do sampler | 3, 4, 5 | Fórmulas de slerp e Hermite do formato que os pipelines de asset usam |
| Código de cglm, raymath, HandmadeMath e Geometric Tools | `quat.h`, `bezier.h`; `raymath.h`; `HandmadeMath.h`; `ParametricCurve.h` | 1 a 3, 7 | Implementações abertas em C (e em C++ no caso da Geometric Tools) para comparar convenções e limiares |
| Eiserloh, "Math for Game Developers: Curves Revisited" (GDC 2019) | Só a descrição da sessão foi lida | 4, 5 | Palestra a assistir; o conteúdo não foi conferido por mim |
| Van Verth e Bishop, *Essential Mathematics for Games and Interactive Applications* | Sumário não aberto | 1, 3, 5 | Só aparece como resultado de busca de livro de matemática para jogos; não abri o sumário |

## Fontes

Estado de leitura entre parênteses. Todas as páginas da web foram conferidas em 04/12/2026.

- **F1.** Plano de curso INF706, Université de Sherbrooke, Automne 2021, docente Pierre-André Gagnon. https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF706.pdf. Cours 3 e 4: interpolação, parametrização (spline), revisão de números complexos, problemas das rotações matriciais, definição e operações de quaternion; referência principal Lengyel 2011. (lida pela cópia do repositório: `pesquisa-curriculos/sherbrooke.md`, texto do plano inteiro)
- **F2.** Catálogo DigiPen, descrição de CS 460 Advanced Animation and Modeling (pré: CS 300, CG 130, MAT 300): "algoritmos de movimento, técnicas por interpolação (keyframes, paths) e por comportamento". (lida pela cópia do repositório: `pesquisa-curriculos/digipen.md`)
- **F3.** Marc ten Bosch, página "Advanced Animation and Modeling Project" (ex-monitor do CS 460 na DigiPen). https://www.marctenbosch.com/animation/. Quatro projetos: skeletal animation com slerp, path following com Catmull-Rom parametrizado por arco, IK por CCD, corpo rígido. (lida, página inteira)
- **F4.** Sumário de Lengyel, *Mathematics for 3D Game Programming and Computer Graphics*, 3ª ed. https://www.mathfor3dgameprogramming.com. (lida, só o sumário)
- **F5.** Sumário de Lengyel, *Foundations of Game Engine Development*, vol. 1. https://www.foundationsofgameenginedev.com/. (lida, só o sumário)
- **F6.** cglm, `include/cglm/quat.h`. https://raw.githubusercontent.com/recp/cglm/master/include/cglm/quat.h. Funções, ordem xyzw, normalização, caminho curto, fallback do slerp. (lida, arquivo inteiro)
- **F7.** cglm, `include/cglm/bezier.h`. https://raw.githubusercontent.com/recp/cglm/master/include/cglm/bezier.h. Matrizes de Bézier e Hermite, `glm_decasteljau`. (lida, arquivo inteiro)
- **F8.** raymath, `src/raymath.h`, raylib. https://raw.githubusercontent.com/raysan5/raylib/master/src/raymath.h. Funções de quaternion, Hermite, utilitários de intervalo. (lida, arquivo inteiro)
- **F9.** HandmadeMath, `HandmadeMath.h`. https://raw.githubusercontent.com/HandmadeMath/HandmadeMath/master/HandmadeMath.h. Quaternions, NLerp, SLerp, RotateV3Q. (lida, cerca de 100.000 dos 105.855 caracteres)
- **F10.** Jonathan Blow, "Understanding Slerp, Then Not Using It". http://number-none.com/product/Understanding%20Slerp,%20Then%20Not%20Using%20It/. (lida, artigo inteiro, pela leitura resumida da ferramenta)
- **F11.** Nick Bobick, "Rotating Objects Using Quaternions", Game Developer. https://gamedeveloper.com/programming/rotating-objects-using-quaternions. (lida, artigo inteiro, pela leitura resumida da ferramenta)
- **F12.** Glenn Fiedler, "Physics in 3D", Gaffer on Games. https://gafferongames.com/post/physics_in_3d/. (lida, artigo inteiro, pela leitura resumida da ferramenta)
- **F13.** Especificação glTF 2.0, Khronos. https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html. Regras do campo de interpolação do sampler. (lida, só trecho entre 770.000 e o fim; o apêndice com as fórmulas não apareceu nessa leitura)
- **F14.** Especificação glTF 2.0, texto-fonte. https://raw.githubusercontent.com/KhronosGroup/glTF/main/specification/2.0/Specification.adoc. Fórmulas de STEP, LINEAR (slerp) e CUBICSPLINE. (lida, só o trecho a partir do caractere 150.000)
- **F15.** Página do artigo "Parameterization and Applications of Catmull-Rom Curves", Cem Yuksel, Scott Schaefer, John Keyser, CAD 2011. https://cemyuksel.com/research/catmullrom_param/. (lida, página inteira)
- **F16.** Pomax, *A Primer on Bézier Curves*. https://pomax.github.io/bezierinfo/. (lida, sumário de 45 seções e trechos dos caracteres 0 a 100.000 e 140.000 a 240.000 de 264.508; as seções "Arc length" e "Approximated arc length" não apareceram)
- **F17.** Jasper Flick, "Curves and Splines", Catlike Coding. https://catlikecoding.com/unity/tutorials/curves-and-splines/. (lida, tutorial inteiro, pela leitura resumida; é de Unity 4.5.2)
- **F18.** Documentação do pacote `splines`, página Squad. https://splines.readthedocs.io/en/latest/rotation/squad.html. (lida, página inteira)
- **F19.** Documentação do pacote `splines`, Catmull-Rom uniforme. https://splines.readthedocs.io/en/latest/euclidean/catmull-rom-uniform.html. (lida, página inteira, mais o menu da documentação)
- **F20.** Documentação do Godot, classe Curve3D. https://docs.godotengine.org/en/stable/classes/class_curve3d.html. (lida, página inteira)
- **F21.** Geometric Tools Engine, `Mathematics/ParametricCurve.h`. https://www.geometrictools.com/GTE/Mathematics/ParametricCurve.h. (lida, arquivo inteiro, pela leitura resumida)
- **F22.** David Eberly, "Moving Along a Curve with Specified Speed", Geometric Tools. https://www.geometrictools.com/Documentation/MovingAlongCurveSpecifiedSpeed.pdf. (lida só no sumário: Reparameterization by Arclength com bisseção e Newton, Specified Speed, Multiple Contiguous Curves; o corpo do PDF não pôde ser lido)
- **F23.** Fórum da Unreal Engine, "Quaternion solution to mouse look pitch and yaw". https://forums.unrealengine.com/t/quaternion-solution-to-mouse-look-pitch-and-yaw/343732.md. (lida, thread inteiro, pela leitura resumida)
- **F24.** GDC Vault, Squirrel Eiserloh, "Math for Game Developers: Curves Revisited", 2019. https://gdcvault.com/play/1025907/Math-for-Game-Developers-Curves. (lida, só a descrição da sessão)
- **F25.** Yuksel, Schaefer e Keyser, artigo completo no CAD (2011), com a fórmula de α para os nós. (só citada; vi o link do PDF nos resultados de busca, não abri)
- **F26.** KTH, "Bézier Splines: Continuity", https://www.csc.kth.se/~weinkauf/notes/beziersplinecontinuity.html. (só citada, apareceu em busca)
- **F27.** Freya Holmér, thread sobre continuidade de splines, https://threadreaderapp.com/thread/1508515583968661509.html. (só citada, apareceu em busca)
- **F28.** Microsoft, `XMQuaternionSquad` do DirectXMath, https://msdn.microsoft.com/fr-fr/library/ee420179(v=win.10). (só citada, apareceu em busca)
- **F29.** Thread de fórum "Quaternion based camera unwanted roll", https://gamedev.net/forums/topic/703361-quaternion-based-camera-unwanted-roll/5410861/. (só citada; a abertura devolveu HTTP 403)
- **F30.** Eiserloh, "Math for Game Programmers: Fast and Funky 1D Nonlinear Transformations", GDC 2015. https://gdcvault.com/play/1022142/Math-for-Game-Programmers-Fast. (só citada, apareceu em busca)

## Sem fonte conferida

- Receita completa de câmera FPS com quaternion (yaw em torno do eixo do mundo, pitch limitado em torno do eixo local, roll opcional): só vi o resumo em resultados de busca de um fórum de Unity e do F29, sem abrir. É de D4, mas a conta é desta fronteira.
- A fórmula dos nós do Catmull-Rom com expoente α (t_{i+1} = t_i + |P_{i+1} − P_i|^α): é a forma que o artigo F25 e as outras fontes usam, mas a página F15 que abri não traz a fórmula em texto.
- Smoothstep como caso particular de Hermite com tangentes nulas: segue da forma polinomial do F14 e do F8, mas nenhuma das fontes lidas o diz com esse nome.
- Normas e erros de arredondamento do slerp em float (por que o clamp em [−1, 1] e os limiares): as fontes dão os limiares, não a análise numérica.

## Lacunas

- **Syllabus oficial do CS 460 da DigiPen:** não achei. A única fonte de conteúdo é a página de um ex-monitor (F3), que se data de maio a julho de 2004 (conferido na auditoria de 07/12/2026); o conteúdo é antigo e só vale como indício do que um curso de animação cobria. O catálogo (F2) só traz a descrição de duas linhas.
- **Plano INF706:** é de Automne 2021 (F1) e lista os tópicos de quaternion e interpolação em apenas dois encontros (Cours 3 e 4), sem detalhar Catmull-Rom nem slerp; o detalhamento por tópico vem das outras fontes, não do syllabus.
- **Documento de Eberly (F22):** o PDF veio em formato comprimido e li só o sumário; as afirmações sobre integração e inversão vêm do código do GTE (F21).
- **Primer de Pomax (F16):** as seções "Arc length" e "Approximated arc length" caíram fora das duas faixas que a ferramenta devolveu; os números de Legendre-Gauss não foram conferidos.
- **glTF (F13, F14):** a primeira tentativa de abrir o apêndice de interpolação retornou o texto cortado, e o trecho com as fórmulas veio do texto-fonte; o apêndice em si não foi lido em separado.
- **Limiares do slerp:** divergem entre as fontes (cglm 0,001 no seno; raymath 0,95 no cosseno e EPSILON no seno de metade; HandmadeMath 0,9995 no dot; Blow 0,9995 no dot; glTF "definido pela implementação"). O mais conservador, no sentido de cair mais cedo para nlerp, é o do raymath (0,95), mas não medi o erro de cada um.
- **Posição de Blow contra Bobick sobre slerp:** Blow recomenda nlerp como padrão; Bobick desaconselha slerp em jogos de ação em primeira pessoa por latência; não há medição nas fontes lidas.
- **Squad:** a doc lida diz que a prova original é falha (F18); não abri os artigos de Kim et al. e Dam et al.
- **Convenção de produto de quaternion:** a descrição de `glm_quat_mul` ("q seguido de p") vem da leitura resumida do cabeçalho e a de Bobick (q2·q1) é do artigo; as duas batem, mas não testei em código.
- **Livro de Van Verth e Bishop:** sumário não aberto, só citado por busca.
- **Leitura resumida:** as páginas lidas por ferramenta que devolve resumo (F10, F11, F12, F17, F21, F23) podem ter perdido detalhe; nenhum número delas foi copiado de texto bruto.
