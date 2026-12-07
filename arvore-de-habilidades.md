# Árvore de habilidades

Versão de 27/11/2026. É um mapa para estudo por exploração, sem cronograma: mostra os nós de conhecimento, o que cada um pede antes, como saber que você passou por ele e por onde estudar. Os códigos (A1, J2, T8...) são os mesmos de `lista-de-requisitos.md`, que define o alvo de cada nó, e de `pesquisa-curriculos/00-mapa-de-requisitos.md`, que guarda a evidência.

## Como usar

- **Você decide quando graduou.** A coluna "Graduou quando" dá um sinal observável, quase sempre algo que você fez, e não algo que você leu. É uma sugestão de régua, não uma prova.
- **Você pode desgraduar.** Se um nó posterior mostrar que a base estava fraca, volte e marque de novo como aberto.
- **Pré-requisito não é "termine antes".** "Precisa antes" quer dizer que você vai tropeçar sem o básico daquele nó. A profundidade necessária você descobre olhando para o nó de destino e voltando só até onde ele exige.
- **Quatro profundidades**, as mesmas da lista, definidas pelo nível da taxonomia de Bloom a alcançar: Noção (aplicar), Competência (analisar), Proficiência (avaliar) e Domínio (criar). Nenhum nó fica abaixo de aplicar. O critério de graduação de cada nó foi escrito antes dessa divisão em quatro e pode pedir menos do que o alvo; em caso de dúvida, vale o alvo.
- **Os projetos são os portões.** Os nós só contam de verdade quando aparecem num jogo terminado. Os degraus R1 a R6, no fim, dizem quais nós cada projeto exercita.
- **Material com †** é sugestão minha, de fora da pesquisa de currículos, e não foi conferido nesta pesquisa. O material sem marca aparece em syllabus ou ementa lidos, e a origem está no mapa.

## Ponto de partida

Pelo que você contou, e sem diagnóstico prático ainda, estes nós provavelmente já estão abertos ou avançados: A1 (programação estruturada, com C em andamento pela disciplina de APC), A2 (orientação a objetos, sua primeira forma de programar), C3 e C5 (cálculo e física, com créditos na UnB), H1 em parte (Godot, com alguma Unity), e o tronco de design I1, I3, I4, J1 a J3 e L1 (dois anos e meio projetando e reformulando um sistema de RPG de mesa). Trate isso como hipótese: o primeiro projeto de cada ramo confirma ou desmente.

Atualização de 01/12/2026: a hipótese sobre o tronco de design não se confirmou na avaliação dele. Ao ver os nós com o piso de cada um, ele se declarou abaixo do piso em todos os de design, nível, narrativa e experiência, dizendo que o conhecimento que tem é superficial, com pouca teoria e pouca aplicação em jogos; as exceções são N1 (história, acima do piso) e J4 (monetização, a testar). O estado medido e declarado de cada nó está em `diagnostico/registro.md`.

## Visão geral

```mermaid
graph TD
  BASE[Programação base<br>A1 a A6]
  BAIXO[C e baixo nível<br>B1 a B3, A7]
  MAT[Matemática e física<br>C1 a C6]
  JOGO[Programação de jogos<br>D1 a D7, F, G]
  GFX[Gráficos<br>E1 a E5]
  ENG[Engine própria<br>T1 a T11]
  LING[Linguagens próprias<br>S1 a S10]
  DES[Design de sistemas<br>I1 a I7, J1 a J4]
  EXP[Nível, narrativa, UX e feel<br>K, L, M]
  PROD[Produção<br>P1 a P6]
  NEG[Negócio<br>U1 a U8]
  MKT[Marketing e comunidade<br>V1 a V7]
  R1([R1 jogos analógicos])
  R2([R2 clones de uma semana])
  R3([R3 jogos de 2 a 4 semanas])
  R4([R4 jogo de quatro meses])
  R5([R5 jogo publicado])
  R6([R6 engine e linguagem])

  BASE --> BAIXO
  BASE --> JOGO
  BASE --> LING
  BAIXO --> GFX
  BAIXO --> ENG
  BAIXO --> LING
  MAT --> GFX
  MAT --> JOGO
  JOGO --> ENG
  GFX --> ENG
  LING --> ENG
  DES --> EXP
  DES --> R1
  JOGO --> R2
  R1 --> R3
  R2 --> R3
  EXP --> R3
  R3 --> R4
  PROD --> R4
  R4 --> R5
  NEG --> R5
  MKT --> R5
  ENG --> R6
  LING --> R6
```

Há dois troncos quase independentes. O de programação sobe da base para C, gráficos, engine e linguagens. O de design sobe dos sistemas formais para economia, nível, narrativa e experiência. Eles se encontram nos projetos. Produção, negócio e marketing são ramos laterais que só fazem sentido ao lado de um projeto em andamento.

## 1. Programação base

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| A1 Programação estruturada | Domínio | nada | Escreve do zero, em C, um programa de umas mil linhas com arquivos, strings e recursão, sem copiar estrutura de tutorial | Kernighan & Ritchie, *The C Programming Language* †; Beej's Guide to C † |
| A2 Orientação a objetos e composição | Competência | A1 | Lê e modifica código orientado a objetos de terceiros e explica, num caso concreto, o que a herança custou e como a composição ou os dados resolveriam | Nystrom, *Game Programming Patterns* |
| A3 Estruturas de dados | Domínio | A1, B1 (ponteiros) | Implementou em C array dinâmico, lista, tabela hash, heap, árvore e grafo, e escolhe entre elas justificando por acesso e memória | Skiena, *The Algorithm Design Manual* †; Penton, *Data Structures for Game Programmers* (UnB CIC0191) |
| A4 Algoritmos e complexidade | Proficiência | A3, A5 (contagem e indução) | Estima a ordem de crescimento do próprio código e resolve problemas de busca em grafo, ordenação e programação dinâmica simples | Skiena †; Cormen et al., *Introduction to Algorithms* † |
| A5 Matemática discreta | Noção | nada | Lê uma prova por indução, conta combinações e usa lógica e conjuntos sem travar na notação | MIT 6.042J, *Mathematics for Computer Science* †; Stanford CS103 |
| A6 Práticas de software | Domínio | A1 | Usa Git com branches no dia a dia, depura com depurador em vez de imprimir, e refatora um projeto antigo sem quebrá-lo | Fowler, *Refactoring*; Chacon & Straub, *Pro Git* † |

A2 fica em Competência, e não em Domínio, porque você escolheu trabalhar fora do paradigma. Ele continua na árvore por dois motivos: quase todo material de engine e de programação de jogos pesquisado é escrito em C++ orientado a objetos, e as engines comerciais também.

## 2. C, C++ e baixo nível

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| B1 C | Domínio | A1 | Terminou um projeto em C puro com alocação manual, vários arquivos e sistema de build, sem vazamento apontado por ferramenta | Kernighan & Ritchie †; Gustedt, *Modern C* † |
| B1 C++ sem a parte de objetos | Competência | B1 C | Lê C++ de livro e de biblioteca sem tradutor, e usa templates e a biblioteca padrão quando valem a pena | Madhav, *Game Programming in C++*; Meyers, *Effective C++* |
| A7 Sistemas | Proficiência | B1, A3 | Lê o assembly que o compilador gerou para uma função sua e explica pilha, heap, chamada de função, processo e thread | Bryant & O'Hallaron, *Computer Systems: A Programmer's Perspective*; Arpaci-Dusseau, *Operating Systems: Three Easy Pieces* † |
| B2 Memória e desempenho | Domínio | B1, A7, A3 | Mediu com profiler um trecho lento, mudou o layout dos dados e mostrou o ganho com números; escreveu um alocador de arena e um de pool | Fabian, *Data-Oriented Design* †; Acton, "Data-Oriented Design and C++" (CppCon 2014) †; Gregory, *Game Engine Architecture* |
| B3 Concorrência | Competência | B1, A7 | Dividiu um trabalho em threads com fila de tarefas e achou e corrigiu uma condição de corrida | Williams, *C++ Concurrency in Action*; Gregory |

B2 é o nó onde mora o design orientado a dados, que é a alternativa que você adotou à orientação a objetos. Ele sustenta D2 e T2.

## 3. Matemática e física

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| C1 Álgebra linear e geometria | Domínio | nada | Escreveu a própria biblioteca de vetores e matrizes e monta de cabeça uma transformação de modelo, câmera e projeção | Lengyel, *Mathematics for 3D Game Programming and Computer Graphics*; 3Blue1Brown, "Essence of Linear Algebra" † |
| C2 Quaternions, interpolação e splines | Competência | C1 | Usa quaternions para orientar uma câmera 3D sem travamento de eixo e move um objeto por uma spline | Lengyel |
| C3 Cálculo I | Noção | nada | Lê derivada e integral como taxa e acúmulo e reconhece as duas num passo de simulação | créditos da UnB |
| C4 Probabilidade e estatística | Domínio | A5 (contagem) | Calcula a distribuição de uma mecânica de dados ou cartas, simula quando a conta não fecha e compara com dado de playtest | Brathwaite & Schreiber, *Challenges for Game Designers*; Schreiber & Romero, *Game Balance* † |
| C5 Física | Competência | C3, C1 | Resolve no papel um problema de cinemática, força e rotação e o transforma num passo de integração | créditos da UnB; Lengyel |
| C6 Simulação física e colisão | Proficiência | C5, C1, A3, D1 | Escreveu um motor 2D pequeno com detecção em duas fases, resposta e empilhamento estável | Ericson, *Real-Time Collision Detection*; Millington, *Game Physics Engine Development* †; palestras de Erin Catto na GDC † |

C1 subiu para Domínio e C2 e C5 para Competência porque você quer fazer 2D e 3D, entender o básico de um motor físico e ter base para técnicas que ainda não escolheu, como voxel.

## 4. Programação de jogos

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| D1 Game loop, tempo, input, estado | Domínio | A1 | Escreveu um loop com passo fixo e interpolação sobre uma biblioteca fina, sem engine | Madhav; raylib ou SDL †; Handmade Hero, de Casey Muratori † |
| D2 Arquitetura de gameplay | Domínio | D1, A3, B2, A2 | Estruturou um jogo inteiro com dados em arrays e sistemas que os percorrem, e sabe dizer onde isso ajudou e onde atrapalhou | Nystrom (capítulos de componentes e de localidade de dados); Fabian †; Mertens, "ECS FAQ" † |
| D3 Colisão e física com bibliotecas | Competência | D1, C1 | Integrou uma biblioteca de física num jogo e ajustou os parâmetros até o controle ficar bom | documentação do Box2D e do Jolt † |
| D4 Câmera, controle e personagem | Domínio | D1, C1 | Fez um personagem 2D e um 3D cujo controle outra pessoa descreve como bom sem você explicar | Swink, *Game Feel* † |
| D5 Pipeline de assets e ferramentas | Proficiência | D1, A6 | Tem um passo de build que converte assets para o formato do jogo e recarrega sem reiniciar | CMU 15-466 (lição de asset pipeline) |
| D6 UI, save, cenas, build | Competência | D1, A3 | Um jogo seu tem menu, save que sobrevive a versões e executável que roda na máquina de outra pessoa | Madhav |
| D7 Otimização em jogo | Proficiência | B2, D2 | Achou com profiler o gargalo de um jogo seu e o removeu | Gregory |
| F1 IA: decisão | Proficiência | D1, A3 | Implementou máquina de estados e behavior tree para inimigos de um jogo | Millington & Funge, *Artificial Intelligence for Games*; Buckland, *Programming Game AI by Example* |
| F2 IA: movimento e pathfinding | Proficiência | A3, A4, C1 | Implementou A* numa grade e comportamentos de steering | Buckland; Red Blob Games, de Amit Patel † |
| F3 IA: percepção, planejamento, tática | Noção | F1, F2 | Sabe explicar como funcionam planejamento por objetivos e mapas de influência e quando valem o custo | Millington & Funge |
| G1 Redes | Noção | A7 | Fez dois programas conversarem por socket | Beej's Guide to Network Programming † |
| G2 Multiplayer | Noção | G1, D2 | Sabe explicar predição no cliente, reconciliação e servidor autoritativo | Fiedler, "Gaffer on Games" † |

## 5. Gráficos

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| E1 Gráficos 2D | Proficiência | C1, B1, D1 | Escreveu um rasterizador por software que desenha linhas, triângulos e sprites com transformação | tinyrenderer, de Dmitry Sokolov † |
| E2 Pipeline 3D | Proficiência | E1, C1 | Desenha uma malha 3D com câmera e profundidade numa API de GPU, entendendo cada etapa | Utah CS 6610, de Cem Yuksel; learnopengl.com † |
| E3 GPU e shaders | Proficiência | E2 | Escreveu shaders de iluminação, textura, sombra e um pós-efeito | Utah CS 6610; Akenine-Möller et al., *Real-Time Rendering* |
| E4 Estruturas espaciais e culling | Competência | E2, A3 | Implementou grade ou árvore espacial e culling por frustum, com ganho medido | Ericson; *Real-Time Rendering* |
| E5 Animação | Noção | C2, E2 | Sabe explicar animação por esqueleto e cinemática inversa e integrou uma animação pronta | Gregory; Lengyel |

Este ramo é a base que você pediu para técnicas ainda não escolhidas. Um renderizador em ASCII é um exercício de E1; voxel pede E2, E3 e E4.

## 6. Engine própria

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| T1 Game loop e tempo | Domínio | D1, B1 | A engine roda um jogo com passo fixo, pausa e câmera lenta | Gregory |
| T2 Modelo de objetos | Domínio | D2, B2, A3 | A engine tem um modelo de entidades e dados que você desenhou e consegue defender contra as alternativas | Gregory; Mertens †; flecs † |
| T3 Renderização 2D | Domínio | E1, E3 (básico) | Renderizador 2D com lotes de sprites, camadas e texto | Gregory; *Real-Time Rendering* |
| T3 Renderização 3D | Proficiência | E2, E3, E4 | Renderizador 3D com malhas, luzes e sombras | *Real-Time Rendering* |
| T4 Física e colisão | Competência | C6, D3 | A engine tem colisão própria ou uma biblioteca integrada por uma camada sua | Ericson |
| T5 Áudio | Competência | T1 | Mistura e toca sons e música com controle de volume e canais | CMU 15-466 (lição de som) |
| T6 Input | Domínio | T1 | Teclado, mouse e controle com mapeamento que o jogador pode trocar | Gregory |
| T7 Recursos e serialização | Domínio | D5, A3, A7 | Carrega, recarrega e salva recursos e o estado do jogo num formato versionado | Gregory |
| T8 Scripting embutido | Domínio | S5, T2 | Uma linguagem interpretada controla o jogo e recarrega com ele rodando | Nystrom, *Crafting Interpreters*; Gregory |
| T9 Rede | Noção | G2 | Sabe onde a rede entraria na arquitetura | Gregory |
| T10 Ferramentas e editor | Domínio | T7, D5, M1 | Existe um editor de nível ou de dados que você usa de verdade para fazer o jogo | Gregory; CMU 15-466 |
| T11 Memória, multithreading, jobs | Proficiência | B2, B3 | A engine usa alocadores próprios e um sistema de jobs | Gregory; USC TAC 485 (Lab09_Jobs) |

Nos cursos pesquisados, o curso de engine vem depois de um curso básico de programação de jogos (USC TAC 380 antes de TAC 485; Cornell CS 3152 antes de CS 4152). Na árvore isso aparece como o ramo 4 antes deste.

O material de engine é quase todo em C++ orientado a objetos. Para o caminho em C com dados, o Gregory serve pelos conceitos de cada subsistema, e a forma de organizar o código vem de B2 e D2.

## 7. Linguagens próprias

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| S1 Conceitos de linguagens | Domínio | A1, A2 | Programou algo pequeno em linguagens de famílias diferentes (uma funcional, uma de tipos fortes, uma dinâmica) e compara as decisões de projeto delas | Sebesta, *Concepts of Programming Languages*; Krishnamurthi, *Programming Languages: Application and Interpretation* |
| S2 Linguagens formais | Competência | A5 | Escreve a gramática de uma linguagem pequena e diz se um trecho é regular ou livre de contexto | Sipser, *Introduction to the Theory of Computation* |
| S3 Análise léxica e sintática | Domínio | S2, A3 | Escreveu à mão um lexer e um parser descendente com precedência de operadores e erros legíveis | *Crafting Interpreters*; Aho et al., *Compilers* |
| S4 Semântica e tipos | Proficiência | S3, S1 | A sua linguagem resolve escopo e checa tipos antes de executar | Aho et al.; Ranta, *Implementing Programming Languages* |
| S5 Interpretadores | Domínio | S3 | Terminou um interpretador de árvore e uma máquina virtual de bytecode | *Crafting Interpreters* (a segunda metade é em C) |
| S6 Transpilação para C | Proficiência | S4, B1 | A sua linguagem gera C que compila e roda um programa não trivial | Aho et al. |
| S6 Código de máquina | Noção | S6, A7 | Sabe explicar seleção de instruções e alocação de registradores | Cooper & Torczon, *Engineering a Compiler* |
| S7 Otimização | Noção | S6 | Sabe explicar propagação de constantes e eliminação de código morto | Cooper & Torczon |
| S8 Ambiente de execução e coleta de lixo | Competência | S5, B2 | A máquina virtual tem coletor de lixo funcionando | *Crafting Interpreters* |
| S9 Interoperabilidade com C | Competência | S6, B1, A7 | Um programa na sua linguagem chama uma biblioteca C existente | documentação da ABI da plataforma † |
| S10 Ferramentas da linguagem | Competência | S3, S4 | Mensagens de erro apontam linha e causa, e o editor destaca a sintaxe | *Crafting Interpreters* |

Nos cursos pesquisados, compiladores vem depois de estruturas de dados, organização de computadores e linguagens formais. Os cursos de interpretadores pedem bem menos: programação introdutória basta. Por isso S5 pode ser aberto cedo, e S5 destrava T8.

## 8. Design de sistemas

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| I1 Sistemas formais | Domínio | nada | Descreve qualquer jogo por regras, estado, informação e aleatoriedade, e prevê o efeito de mudar uma regra | Salen & Zimmerman, *Rules of Play*; Fullerton, *Game Design Workshop* |
| I2 Vocabulário teórico | Domínio | I1 | Usa MDA, emergência, progressão e flow para explicar por que um jogo funciona | Hunicke, LeBlanc & Zubek, "MDA"; Schell, *The Art of Game Design*; Koster, *A Theory of Fun* |
| I3 Processo iterativo | Domínio | I1 | Levou um jogo por pelo menos três versões guiadas por playtest, com meta de experiência escrita antes | Fullerton; Zimmerman, *The Rules We Break* |
| I4 Design analógico | Domínio | I1, I3 | Tem jogos de cartas, de tabuleiro e de RPG de mesa terminados e jogados por pessoas de fora | Fullerton; Brathwaite & Schreiber |
| I5 Jogadores | Proficiência | nada | Escreve para quem é o jogo e o que essa pessoa busca, e testa com alguém desse perfil | Schell; Norman, *The Design of Everyday Things* |
| I6 Análise crítica | Domínio | I2 | Mantém um diário de jogos com análises que separam o que o jogo faz de se você gostou | Upton, *Situational Game Design*; MIT CMS.608 |
| I7 Comunicação de design | Domínio | I3 | Escreveu um pitch de uma página e um documento que outra pessoa usou para implementar | Lemarchand, *A Playful Production Process*; Fullerton |
| J1 Core loops, progressão, dificuldade | Domínio | I1, I2 | Desenhou o loop e a curva de progressão de um jogo e ajustou os dois depois de observar jogadores | Schell; Adams & Dormans, *Game Mechanics* † |
| J2 Economia de jogo | Domínio | J1, H4 | Modelou fontes e drenos de um jogo numa planilha ou simulação antes de implementar | Adams & Dormans †; Brathwaite & Schreiber |
| J3 Balanceamento | Domínio | J2, C4, I3 | Balanceou um sistema com planilha e dados de playtest e documentou o porquê de cada número | Schreiber & Romero †; Brathwaite & Schreiber |
| J4 Monetização | Competência | J2, U1 | Sabe comparar modelos de preço para um jogo seu e o efeito de cada um no design | van Dreunen, *One Up* |
| H4 Planilhas e simulação | Domínio | C4 | Simula mil partidas de um sistema seu e lê o resultado | Brathwaite & Schreiber |

Este é o tronco em que você declarou mais paixão e onde o sistema de RPG já deu base. O que a pesquisa sugere que falta é variedade: as escolas fazem o aluno terminar vários jogos analógicos pequenos e diferentes, e não um sistema grande.

## 9. Nível, narrativa, UX e game feel

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| K1 Level design | Domínio | I3, D4 | Construiu níveis que ensinam uma mecânica sem texto e ajustou o ritmo depois de observar jogadores | Totten, *An Architectural Approach to Level Design* † |
| K2 Geração procedural | Noção | A4, C4, K1 | Fez um gerador simples e sabe o que ele tira do controle do designer | Red Blob Games †; Shiffman, *The Nature of Code* |
| L1 Narrativa: personagem, mundo, ritmo | Domínio | nada | Escreveu uma história jogável curta e completa, lida ou jogada por pessoas de fora | Jenkins, "Game Design as Narrative Architecture"; Skolnick, *Video Game Storytelling* † |
| L2 Narrativa não linear e ambiental | Domínio | L1, I1 | Fez uma narrativa ramificada cujos estados você controla por sistema, e um espaço que conta algo sem texto | Jenkins; ferramentas como Twine e ink † |
| M1 UI e UX | Proficiência | I3 | Desenhou o fluxo de telas de um jogo em wireframe, testou e corrigiu o que confundia | Norman; Hodent, *The Gamer's Brain* † |
| M2 Pesquisa com usuários | Proficiência | I3, C4 | Rodou um playtest formal com roteiro, questionário e pelo menos uma métrica coletada pelo jogo | Fullerton; Lemarchand |
| M3 Game feel | Domínio | D1, D4 | Pegou um protótipo sem resposta e o deixou gostoso de controlar só com feedback visual, sonoro e de tempo | Swink †; palestra "Juice it or lose it" † |
| N1 História e vocabulário crítico | Noção | nada | Situa um jogo atual numa linhagem de jogos anteriores | MIT CMS.300; Games 101 da NYU (ementa) |
| H3 Git em equipe | Competência | A6 | Trabalhou com outra pessoa por pull requests | Chacon & Straub † |

L1 e L2 subiram para Domínio porque design narrativo é uma das funções que você mais quer exercer. K1 continua em Domínio porque o estúdio próprio precisa dele, mesmo não sendo a peça de portfólio que você escolheria para um emprego.

## 10. Engine comercial, arte e áudio

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| H1 Uma engine comercial | Competência | A1, A2 | Terminou e publicou um jogo pequeno numa engine comercial, usando os recursos dela como ela espera | documentação da Godot e da Unity |
| H2 Visual scripting | Noção | nada | Leu e alterou um grafo de lógica visual | documentação da Unreal |
| O1 Direção de arte | Proficiência | nada | Definiu o estilo de um jogo com referências e recusou, com motivo, um asset que não combinava | NYU UT 201 (ementa) |
| O2 Integração de assets | Competência | D5 | Recebeu assets de outra pessoa e os colocou no jogo sem perda | CMU 15-466 |
| O2 Produção de assets | Noção | nada | Fez um sprite e um modelo simples para saber quanto custam | sem material da pesquisa |
| O3 Som e música | Noção | nada | Escolheu e editou efeitos e trilha de um jogo | sem material da pesquisa |

H1 desceu de Domínio para Competência por causa da engine própria e da sua rejeição ao paradigma das engines atuais. Há uma tensão que vale deixar escrita: as funções em que você aceitaria trabalhar para outra pessoa (design e programação de gameplay e de sistemas) são, na pesquisa, exercidas em Unity ou Unreal, e as escolas entregam os jogos de portfólio nelas. Você confirmou o alvo em Competência com dois argumentos: habilidade de programação se transfere entre ferramentas, e dentro de uma engine orientada a objetos você já sabe reduzir o atrito (na Godot, concentrando estado e lógica em autoloads e usando poucos nós). Se o caminho do emprego ganhar peso, este nó volta a subir.

## 11. Produção

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| P1 Escopo e planejamento | Domínio | R2 | Estimou um projeto, mediu o erro da estimativa e cortou escopo para entregar na data | Lemarchand |
| P2 Agile e Scrum | Competência | P1 | Manteve backlog e sprints num projeto de mais de um mês | Keith, *Agile Game Development* |
| P3 Marcos de produção | Domínio | P1 | Levou um jogo por protótipo, vertical slice, alpha, beta e versão final, sabendo o que cada marco exige | Lemarchand |
| P4 QA, polimento e postmortem | Domínio | P3 | Escreveu o postmortem de um jogo terminado e mudou algo no projeto seguinte por causa dele | Lemarchand |
| P5 Equipe multidisciplinar | Competência | R3 | Terminou um jogo com pelo menos um artista ou músico de fora | Keith |
| P6 Documentação | Competência | I7 | Outra pessoa conseguiu compilar e mexer no seu projeto só com o que está escrito | Lemarchand |

## 12. Negócio

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| U1 Modelos de negócio e mercado | Proficiência | nada | Estimou o tamanho do mercado de um jogo seu com dados públicos de jogos parecidos | van Dreunen |
| U2 Pitch e plano de negócio | Competência | U1, I7 | Montou um pitch deck completo e o apresentou para alguém de fora | Josef, Van Lepp & Carper, *The Business of Indie Games*; USC CTIN 458 (estrutura do deck) |
| U3 Orçamento, custo e preço | Proficiência | P1 | Tem a planilha de custo de um jogo, com o seu tempo incluído, e um preço justificado | Josef et al. |
| U4 Financiamento | Competência | U2 | Sabe quais editais, publishers e leis de incentivo servem ao seu caso e o que cada um pede | Josef et al. |
| U5 Contratos e propriedade intelectual | Noção | nada | Sabe o que um contrato de freelancer precisa dizer sobre direitos | Lipson & Brain, *Game Development Business and Legal Guide* |
| U6 Empresa e tributação no Brasil | Noção | U3 | Sabe em que regime um estúdio pequeno se enquadra e o que perguntar a um contador | `pesquisa-curriculos/negocio-e-gestao.md` |
| U7 Regras das lojas | Competência | nada | Sabe o custo, o prazo e o caminho do dinheiro de um lançamento na Steam | `pesquisa-curriculos/nav-steamworks.md` |
| U8 Gestão de equipe | Noção | P5 | Coordenou o trabalho de outra pessoa com prazo e retorno claros | Keith |
| Q3 Portfólio | Domínio | R2 em diante | Tem página com jogos jogáveis, vídeo curto de cada um e o que você fez em cada | Sheridan e DigiPen (formato do último ano) |

## 13. Marketing e comunidade

| Nó | Alvo | Precisa antes | Graduou quando | Material |
|---|---|---|---|---|
| V1 Página de loja, wishlists, demo, festivais | Proficiência | U7, O1 | Publicou a página de um jogo e acompanhou as wishlists | documentação do Steamworks |
| V2 Planejamento de lançamento | Competência | V1, P3 | Montou o calendário de um lançamento com os prazos de revisão da loja | documentação do Steamworks |
| V3 Escolha do jogo pelo mercado | Proficiência | U1, I6 | Comparou duas ideias suas pelo desempenho de jogos parecidos antes de escolher | `pesquisa-curriculos/marketing-e-comunidade.md` |
| V4 Criadores de conteúdo e imprensa | Competência | V1 | Enviou um jogo a criadores com material pronto e registrou o retorno | `pesquisa-curriculos/marketing-e-comunidade.md` |
| V5 Gestão de comunidade | Competência | nada | Mantém um servidor com regras, comunicados e notas de atualização | documentação do Discord |
| V6 Conteúdo próprio | Competência | nada | Publicou uma série de vídeos com regularidade e leu a retenção de cada um | documentação do YouTube |
| V7 Métricas | Noção | V1, C4 | Sabe ler conversão de wishlist e retenção de vídeo | documentação do Steamworks e do YouTube |

## 14. Projetos: os portões

| Degrau | O que é | Nós que exercita | Abre |
|---|---|---|---|
| R1 | Jogos analógicos pequenos e diferentes entre si, projetados, testados e iterados | I1, I3, I4, I7, J1, C4 | o tronco de design em jogos digitais |
| R2 | Série de clones e protótipos digitais solo, de uma semana cada | D1, D4, D6, M3, A6 | P1 e os projetos em equipe |
| R3 | Vários jogos de 2 a 4 semanas, de preferência com outras pessoas | D2, K1, M1, H3, P5 | R4 |
| R4 | Um jogo de cerca de quatro meses com marcos, playtest formal, postmortem e trailer | P1 a P4, M2, J1 a J3, O1, O2 | R5 |
| R5 | Um jogo polido e publicado em loja | U3, U7, V1, V2, V4, Q3 | o primeiro jogo comercial |
| R6 | A engine com um jogo terminado nela, e a linguagem | T1 a T8, S3 a S6 | a engine interna do estúdio |

O R2 é o degrau onde as suas duas preferências se cruzam bem: a USC e a CMU fazem essa série em C++ sobre um código base fino, sem engine comercial. Fazê-la em C sobre uma biblioteca como raylib ou SDL exercita D1 e B1 ao mesmo tempo e já produz as primeiras peças da engine 2D.

## Três entradas possíveis

Não é uma ordem obrigatória. São três pontos da árvore que estão ao alcance do que você já tem e que destravam muita coisa.

1. **C com jogos pequenos.** B1, D1 e R2 juntos: os clones de uma semana em C puro. Destrava A3, B2 e D2, que são a porta da engine.
2. **Um interpretador.** S3 e S5 com o *Crafting Interpreters*. Pede pouco antes, a segunda metade do livro é em C, e destrava T8 e o ramo de linguagens.
3. **Jogos analógicos curtos.** R1 com I3 e I4: jogos de cartas e de tabuleiro pequenos, fora do seu sistema de RPG. Exercita o tronco de design com ciclos curtos e gera peças de portfólio de designer.

## O que esta árvore não é

- Não é um diagnóstico. O ponto de partida acima vem do que você contou, não de exercício.
- Não tem prazos. A lista inteira equivale a vários anos de formação.
- As arestas de programação seguem o padrão dos cursos pesquisados (`engines.md` e `compiladores-e-linguagens.md`). As de design, produção, negócio e marketing são, em boa parte, julgamento meu, porque as escolas não publicam cadeia de pré-requisitos para elas.
