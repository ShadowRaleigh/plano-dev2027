# Mapa de requisitos de um desenvolvedor de jogos

Consolidado em 27/11/2026 a partir dos currículos de 15 escolas e 6 cursos abertos. Os dados brutos estão nos outros arquivos desta pasta, um por escola, com as URLs de origem.

Atualizado em 27/11/2026 com uma segunda coleta, feita em navegador local e em cópias do Internet Archive. Ela está nos arquivos com prefixo `nav-` (lista na seção 6) e trouxe syllabi reais da USC e da NYU, o curso 15-466 da CMU, os módulos da Abertay e as ementas da UnB.

## Como ler

- Cada item cita entre parênteses onde ele aparece. Item citado por muitas escolas é consenso; item citado por uma só é opcional.
- Trilha: **[T]** aparece nas trilhas de design e de programação; **[P]** só na de programação; **[D]** só na de design.
- Cada item tem um código (A1, B2...) para usarmos no diagnóstico.
- Limite importante: grade e ementa são públicas em quase todas; syllabus com bibliografia, em poucas. Os livros de design vêm de MIT, USC, NYU, Utah, CMU e Cornell. Os livros de programação vêm de Sherbrooke, UQAC e, desde a segunda coleta, da USC (TAC 380 e TAC 485); o DigiPen não publica os seus.
- Os syllabi da USC e da NYU usados aqui são de 2016 a 2025 e vieram de cópias arquivadas; os atuais ficam atrás de login institucional.

## 1. O que as escolas têm em comum

1. **O currículo é uma escada de projetos, e as disciplinas existem para alimentá-la.** Todas as escolas fazem o aluno terminar vários jogos pequenos antes de um grande. Detalhes na seção R.
2. **Design começa no analógico.** USC (CTIN 488), NYU (Intro to Game Design), MIT (CMS.608), Cornell (protótipo não digital obrigatório) e DigiPen (DES 115) ensinam design primeiro com cartas, tabuleiro e papel. RPG de mesa é disciplina própria em USC (CTIN 420), NYU (UT 154), DigiPen (DES 335) e CMU (53-322).
3. **Existem duas trilhas bem diferentes.**
   - Programação (DigiPen RTIS, UQAC, Sherbrooke, ISART engenheiro, USC CS Games, Utah CS): C e C++, estruturas de dados, algoritmos, álgebra linear, cálculo, física, gráficos, IA, redes.
   - Design (NYU, USC BFA, DigiPen BA, Sheridan, Utah BSG): programação em nível de script (C# na Unity, Blueprint), quase nenhuma matemática formal além de probabilidade, e muito mais design, narrativa, UX, arte e crítica.
   - Híbrido: DigiPen BS CS and Game Design e ISART Game Design & Programming.
4. **Unity e Unreal dominam.** Aparecem em NYU, Utah, CMU, UQAC, Sherbrooke, ISART e Rubika. Godot aparece só como eletiva na NYU. Para iniciantes usam Processing, GameMaker ou LÖVE.
5. **Produção é matéria, não detalhe.** Agile/Scrum, controle de versão, marcos (protótipo, vertical slice, alpha, beta, gold), playtest e postmortem aparecem em MIT, Utah, CMU, Cornell, UQAC, Sherbrooke, ENJMIN e Rubika.
6. **O último ano é portfólio.** DigiPen (GAM 400/450), Sheridan (Professional Profile 1 e 2), NYU (Capstone), USC (Advanced Game Project) e ENJMIN (vídeo de portfólio) terminam com um jogo polido e material de apresentação.

## 2. O mapa

### A. Fundamentos de programação [T; a trilha de design para em A2 ou A3]

- **A1. Programação estruturada:** variáveis, tipos, controle de fluxo, funções, arrays, strings, recursão, arquivos. (DigiPen CS 120; USC CSCI 103L; UQAC 8PRO107; NYU UT 180; Sheridan Programming 1)
- **A2. Orientação a objetos:** classes, composição, herança, genéricos. (DigiPen CS 170; UQAC 8PRO128; USC CSCI 103L/201; ISART)
- **A3. Estruturas de dados:** listas, pilhas, filas, árvores, tabelas hash, grafos. (DigiPen CS 280; USC CSCI 104L; UQAC 8INF259; Utah CS 2420)
- **A4. Algoritmos e complexidade:** divisão e conquista, programação dinâmica, gulosos, grafos. [P] (DigiPen CS 330; USC CSCI 270; UQAC 8INF435; Utah CS 4150)
- **A5. Matemática discreta:** lógica, conjuntos, contagem, indução. [P] (DigiPen MAT 258; USC CSCI 170; UQAC 8MAT122; Utah CS 2100)
- **A6. Práticas de software:** Git, debugging, refatoração, revisão de código, design patterns. (NYU UT 121; MIT CMS.611J; UQAC 8PRO135 e 8DJV103; ISART; Sherbrooke INF737; Utah CS 3500)
- **A7. Sistemas:** arquitetura de computadores, sistemas operacionais, processos e threads. [P] (DigiPen CS 100/180; UQAC 6GEI186 e 8INF342; Utah CS 3810/4400)

### B. C++ e baixo nível [P]

- **B1. C e depois C++:** ponteiros, alocação dinâmica, templates, STL. (DigiPen CS 120, 170, 225; USC; ENJMIN USMU0B; Sherbrooke)
- **B2. Memória e desempenho:** cache, layout de dados, pooling, profiling, leitura de assembly. (DigiPen CS 315 e 391; Sherbrooke INF709; ISART; Cornell)
- **B3. Concorrência:** threads, sincronização. (DigiPen CS 355; Sherbrooke INF709)
- **B4. Compiladores e interpretadores:** entre as escolas de jogos, aparece só como eletiva no DigiPen (CS 375). Na UnB é obrigatória no bacharelado em Ciência da Computação (CIC0204, que exige Linguagens de Programação, Software Básico e Autômatos e Computabilidade); ementas e bibliografia em `nav-unb.md` e `nav-unb-planos-publicos.md`.

### C. Matemática e física

- **C1. Álgebra linear e geometria:** vetores, produto escalar e vetorial, matrizes, transformações, projeções. [P; noções para D] (DigiPen MAT 140; UQAC 8DJV102; Sherbrooke INF706; USC TAC 380; Utah MATH 2270)
- **C2. Quaternions, interpolação e splines.** [P] (Sherbrooke INF706; DigiPen CS 460)
- **C3. Cálculo I e II.** [P] (DigiPen; USC; Utah)
- **C4. Probabilidade e estatística.** [T] (DigiPen MAT 105 no curso de design; USC CTIN 110; MIT CMS.608; Utah CS 3130; NYU Math for Game Designers)
- **C5. Física:** cinemática, forças, energia, momento, rotação. [P] (DigiPen PHY 200; Sherbrooke INF706; USC)
- **C6. Simulação física e colisão:** detecção em fases, resposta, empilhamento. [P] (ISART; Sherbrooke INF706; DigiPen CS 550; Cornell)

### D. Programação de jogos e arquitetura de engine

- **D1. Game loop, tempo, input, estado de jogo.** [T] (Cornell; CMU 15-466 e 53-353; DigiPen CS 230)
- **D2. Arquitetura de gameplay:** componentes, design orientado a dados, eventos, patterns. (Cornell; Sherbrooke INF708 e INF712; Utah 3710)
- **D3. Colisão e física de jogo com bibliotecas** (box2d, PhysX). (Cornell; Sherbrooke; CMU 53-353)
- **D4. Câmera, controle e personagem (3C).** [T] (DigiPen DES 250; ISART; Rubika)
- **D5. Pipeline de assets e ferramentas.** (CMU 15-466; Sherbrooke INF708; Utah GAMES 3010)
- **D6. UI de jogo, save, múltiplas cenas, build.** (CMU 53-353; DigiPen GAM 120)
- **D7. Otimização e profiling em engine.** (UQAC 8DJV103; ISART; Cornell)
- **D8. Construir uma engine:** engine 2D feita em equipe no 1º e 2º ano (DigiPen GAM 150 a 250 e CS 230); componentes de engine em C++ com DirectX 11 e HLSL, em 11 laboratórios individuais que vão de biblioteca de matemática a animação, colisão, sistema de jobs e pós-efeitos (USC TAC 485); motor de física (ISART); jogo sem engine comercial (Cornell, com LibGDX; CMU 15-466, com C++ e OpenGL). [P]

### E. Gráficos [P]

- **E1. Gráficos 2D:** rasterização, transformações, clipping, sprites. (DigiPen CS 200; Cornell)
- **E2. Pipeline 3D:** transformações, câmera, rasterização. (DigiPen CS 250; Sherbrooke INF707; UQAC 6GEN719; USC CSCI 420)
- **E3. GPU e shaders:** iluminação, texturas, sombras, com OpenGL, DirectX ou Vulkan. (DigiPen CS 300; Sherbrooke INF707; ISART; NYU Shader Lab, eletiva de design)
- **E4. Estruturas espaciais e culling.** (DigiPen CS 350)
- **E5. Animação:** keyframes, cinemática inversa. (DigiPen CS 460; ISART; UQAC 8TRD150)

### F. IA de jogos [T nas trilhas com programação]

- **F1. Tomada de decisão:** máquinas de estado, behavior trees, sistemas de regras. (DigiPen CS 380; UQAC 8IAR125; Sherbrooke INF781; Sheridan Programming 4)
- **F2. Movimento e pathfinding.** (os mesmos; Cornell; ISART)
- **F3. Percepção, planejamento, IA tática.** [P] (DigiPen CS 380; ISART; Sherbrooke INF781)

### G. Redes e multiplayer [P]

- **G1. TCP/IP e sockets.** (DigiPen CS 260; UQAC 6GEN723; ISART)
- **G2. Replicação de estado, serialização, servidor dedicado, back-end.** (UQAC 8DJV104; Sherbrooke INF714; USC TAC 438; ISART)

### H. Engines comerciais e ferramentas [T]

- **H1. Uma engine a fundo, com sua linguagem** (Unity com C# ou Unreal com C++). (NYU; Utah; CMU; UQAC; Sherbrooke; ISART; Rubika)
- **H2. Visual scripting para prototipar** (Blueprint). (UQAC 8DJV107; ISART; Rubika)
- **H3. Git em equipe:** branches, pull requests. (NYU UT 121; Utah; MIT; UQAC)
- **H4. Planilhas e simulação de sistemas.** [D] (NYU Spreadsheets for Game Designers; Utah GAMES 6050, com Machinations; ISART)

### I. Fundamentos de game design [T]

- **I1. Sistemas formais:** regras, mecânicas, objetivos, estado, informação oculta, aleatoriedade. (DigiPen DES 115; USC CTIN 541; MIT CMS.608; NYU UT 150; UQAC 8GIF150; ENJMIN US332R)
- **I2. Vocabulário teórico:** MDA, dinâmicas centrais, emergência e progressão, meaningful play, flow. (MIT CMS.608; USC; Utah 3710)
- **I3. Processo iterativo:** ideação, metas de experiência, protótipo em papel, playtest, iteração. (todas as que publicam ementa de design)
- **I4. Design analógico:** jogos de cartas, de tabuleiro e RPG de mesa. (USC; NYU; MIT; Cornell; CMU; DigiPen DES 325 e 335)
- **I5. Jogadores:** tipos, motivação, psicologia cognitiva. (MIT CMS.608; DigiPen PSY 101 e 211; ENJMIN US335T)
- **I6. Análise crítica:** jogar como designer, desconstruir jogos, diário de jogo. (Utah; USC; NYU Games 101; ISART)
- **I7. Comunicação de design:** pitch, declaração de visão, documento de design. (MIT CMS.611J; Utah; Cornell; ISART; Rubika)

### J. Sistemas, economia e balanceamento [T; mais fundo em D]

- **J1. Core loops, progressão, recompensas, curvas de dificuldade.** (ISART; Rubika; Utah GAMES 6050; UQAC 8DJV105)
- **J2. Economia de jogo:** recursos, fontes e drenos, simulação. (UQAC 8DJV106; DigiPen DES 212 e 220; NYU UT 151 e 244; Sheridan Game Design 5)
- **J3. Balanceamento:** combate, planilhas, telemetria, dados de playtest. (DigiPen DES 212; Sheridan Game Design 6; Cornell; Rubika)
- **J4. Monetização.** (UQAC 8DJV106; ISART)

### K. Level design [T; mais fundo em D]

- **K1. Encontros, orientação do jogador, ritmo.** (DigiPen DES 214 e 240; USC CTIN 478; NYU UT 162; Sheridan Level Design 1 e 2; ISART; ENJMIN US332Q)
- **K2. Geração procedural.** (DigiPen DES 214; NYU UT 126; ISART; ENJMIN US332R)

### L. Narrativa [D]

- **L1. Personagem, mundo, ritmo.** (USC CTWR 410L; DigiPen DES 230 e 337; Sheridan Narrative Skills)
- **L2. Narrativa não linear e ambiental, missões.** (Sheridan Non-Linear Storytelling; NYU UT 161; CMU 60-419; DigiPen DES 345)

### M. UX, pesquisa com usuários e game feel [T; mais fundo em D]

- **M1. UI e UX:** arquitetura de informação, wireframe, usabilidade, acessibilidade. (USC CTIN 401L; DigiPen DES 260; UQAC 8INF242; NYU UT 241; ISART; MIT CMS.611J)
- **M2. Pesquisa com usuários:** playtest formal, métodos qualitativos e quantitativos. (USC CTIN 391 e 404L; USC CTIN 489, com dois playtests formais, roteiro, questionário e telemetria; DigiPen DES 270; ENJMIN; ISART)
- **M3. Game feel:** feedback visual e sonoro, resposta do controle, polimento. (DigiPen DES 365; NYU UT 501; Sheridan Game Asset Creation 3; ISART)

### N. Estudos de jogos [D]

- **N1. História e vocabulário crítico.** (USC CTIN 190; NYU Games 101 e UT 110; MIT CMS.300; Utah; Sheridan; DigiPen DES 205)
- **N2. Ética.** (Utah GAMES 3020; MIT CMS.608)

### O. Arte e áudio em nível funcional [D]

- **O1. Comunicação visual:** linha, cor, composição, tipografia. (NYU UT 201; DigiPen CG 102; Utah GAMES 1050)
- **O2. Assets 2D e 3D, animação, integração na engine.** (Sheridan Game Asset Creation 1 e 2; Utah GAMES 3010; USC CTAN 452; DigiPen CG 125)
- **O3. Som e música.** (USC CTIN 406L e 444; DigiPen MUS 115; NYU UT 212; Cornell; Sherbrooke INF713)

### P. Produção e trabalho em equipe [T]

- **P1. Escopo e planejamento.** (NYU UT 180; MIT CMS.611J; Utah 3710)
- **P2. Agile e Scrum:** backlog, sprints, estimativa, riscos. (MIT CMS.611J; UQAC 8IFG147; Sherbrooke INF704; Utah capstone)
- **P3. Marcos de produção:** conceito, protótipo, vertical slice, alpha, beta, gold. (Utah 3710; Cornell; CMU 53-472 e 15-466; USC CTIN 489; ENJMIN; Rubika; DigiPen GAM 300 a 375)
- **P4. QA, polimento e postmortem.** (Utah; MIT CMS.611J; CMU 53-472)
- **P5. Trabalho em equipe multidisciplinar:** papéis, feedback, conflito. (CMU BVW e 53-471; MIT; ENJMIN; Rubika; DigiPen)
- **P6. Documentação técnica e de design.** (Cornell; ISART; Rubika)

### Q. Negócio e carreira [T]

- **Q1. Modelos de negócio, pitch, financiamento, propriedade intelectual.** (USC CTIN 458 e 497; NYU UT 503; MIT CMS.608; ISART; ENJMIN US3333)
- **Q2. Publicação e marketing:** trailer, materiais de loja, lançamento. (Utah 3710; DigiPen GAM 375; MIT CMS.611J; CMU 53-472)
- **Q3. Portfólio e perfil profissional.** (DigiPen GAM 400/450; Sheridan; NYU Survival Skills; ENJMIN)
- Na USC, CTIN 458 é inteira a construção de um pitch deck ao longo do semestre: mercado, cliente, visão, monetização, marketing, custo e cronograma (`nav-usc-syllabi-design.md`).
- Para publicar na Steam, as regras oficiais de taxa por app, pagamento e retenção de imposto estão em `nav-steamworks.md`. É registro de fonte, não orientação fiscal.
- Criação de conteúdo e construção de comunidade não aparecem como requisito em nenhuma escola de jogos pesquisada. O que existe fora delas está na área V.

### R. A escada de projetos [T]

| Degrau | O que é | Exemplos |
|---|---|---|
| R1 | Jogos analógicos em equipe pequena | USC CTIN 488 (variação de um jogo de cartas, projeto de mecânicas e projeto final, cada um iterado em 2 a 4 versões com playtest); NYU UT 150 (cerca de 8 projetos por semestre); MIT CMS.608 (3 jogos: cartas, tabuleiro, cliente) |
| R2 | Clones e protótipos digitais solo ou em dupla, de 1 semana cada | NYU UT 120 (3 clones) e Major Studio (5 protótipos de 1 semana); USC TAC 380 (12 laboratórios semanais em C++ que recriam clássicos, de Pong a Mario Kart); USC CSCI 426 (8 protótipos semanais em Unity, em duplas rotativas); CMU 15-466 (6 jogos pequenos sobre um código base em C++ e OpenGL); Harvard GD50 (12 clássicos); Utah 3710 (protótipo individual) |
| R3 | Vários jogos pequenos em equipe, de 2 a 4 semanas | CMU 53-471 (4 jogos num semestre); CMU BVW (cerca de 5, em rodadas de 2 semanas); MIT CMS.611J (4 jogos); Rubika (2 por semestre) |
| R4 | Um jogo de um semestre com marcos formais | Utah 3710; Cornell CS 3152; CMU 53-472; USC CTIN 489L (em dupla, em Unity: ideação, vertical slice, alpha, beta, release candidate, postmortem e trailer); CMU 15-466 (jogo final em grupos de 3 a 4, na segunda metade do semestre) |
| R5 | Projeto final de 2 semestres, polido e publicável | USC CTIN 491L e 493L; Utah capstone; NYU Capstone; DigiPen GAM 300 a 375; Rubika (10 meses); ENJMIN (vertical slice) |
| R6 | Peça de portfólio individual | DigiPen GAM 400/450; NYU Capstone (pode ser solo) |

### S. Linguagens de programação e compiladores [P; fora das escolas de jogos]

Fonte: `compiladores-e-linguagens.md` e `nav-unb.md`. Nas escolas de jogos só aparece como eletiva (B4); em ciência da computação é disciplina padrão.

- **S1. Conceitos de linguagens:** variáveis, escopo, tipagem, abstração, paradigmas. (UnB CIC0093; USP MAC0316; UW CSE 341; Brown CSCI 1730)
- **S2. Linguagens formais e autômatos:** linguagens regulares e livres de contexto, gramáticas, autômatos finitos e com pilha. (UnB CIC0161; USP SCC0205 e MAC0414; Stanford CS103)
- **S3. Análise léxica e sintática:** descendente e ascendente. (Stanford CS143; MIT 6.110; CMU 15-411; Cornell CS 4120; UnB CIC0204; USP SCC0217)
- **S4. Análise semântica e sistemas de tipos.** (os mesmos; CMU 15-312)
- **S5. Interpretadores.** (Brown CSCI 1730; USP MAC0316; MIT 6.110, que recomenda *Crafting Interpreters*)
- **S6. Representação intermediária e geração de código.** (Stanford; MIT; CMU, para x86-64; Cornell; UnB CIC0204)
- **S7. Otimização e alocação de registradores.** (MIT; CMU; Cornell)
- **S8. Ambiente de execução e coleta de lixo.** (Stanford; Cornell; CMU)
- **Pré-requisitos típicos:** estruturas de dados e algoritmos (A3, A4), organização de computadores com assembly (A7) e linguagens formais (S2). Na UnB, Compiladores é obrigatória no 7º período e exige Linguagens de Programação, Software Básico e Autômatos e Computabilidade.
- **Formato dos projetos:** um compilador completo para uma linguagem didática, em 4 a 6 etapas (Stanford, MIT, CMU, Cornell). Na USP São Carlos (SCC0217) o aluno define a própria linguagem.

### T. Arquitetura de engine [P]

Fonte: `engines.md`, `nav-usc-syllabi-programacao.md` e `nav-cmu-15466.md`. Detalha o item D8.

- **T1. Game loop e tempo.** (Chalmers TDA572; NC State CSC 481; USP MAC0346; UFMG DCC192)
- **T2. Modelo de objetos:** componentes, ECS, grafo de cena. (Cornell CS 4152; USC TAC 485; Chalmers; NC State; USP; UFMG)
- **T3. Renderização 2D e 3D sobre OpenGL ou DirectX.** (CMU 15-466; Cornell; USC TAC 485; Pomona CSCI 181G; USP; UFMG)
- **T4. Física e colisão.** (CMU; USC TAC 485; Chalmers; USP; UFMG)
- **T5. Áudio.** (CMU; Cornell; USP; UFMG)
- **T6. Input.** (USC; NC State; USP)
- **T7. Gerência de recursos, pipeline de assets e serialização.** (CMU; NC State; USP; UnB CIC0191)
- **T8. Scripting embutido.** (NC State; USP)
- **T9. Rede.** (CMU; Cornell; NC State; USP)
- **T10. Ferramentas e editor.** (CMU; Pomona; USP)
- **T11. Memória, multithreading e sistema de jobs.** (NC State; Cornell; USC TAC 485)
- **Pré-requisitos típicos:** programação orientada a objetos em C++ (B1), computação gráfica (E2) e um curso básico de programação de jogos antes do de engine (USC TAC 380 antes de TAC 485; Cornell CS 3152 antes de CS 4152).
- **Formato dos projetos:** recriar clássicos individualmente e depois um jogo em grupo (UFMG; USC TAC 380); engine própria seguida de um jogo (NC State; Pomona; UnB CIC0191, com C++ e SDL, segundo fontes não oficiais); estender uma engine didática (Chalmers; Cornell).

### U. Negócio e gestão de estúdio

Fonte: `negocio-e-gestao.md`, `nav-steamworks.md` e `nav-usc-syllabi-design.md`. Detalha Q1.

- **U1. Modelos de negócio e análise de mercado.** (NYU UT 503; USC CTIN 458; Cologne Game Lab)
- **U2. Pitch e plano de negócio.** (USC CTIN 458 e 497; NYU UT 503; Cologne; Glyndŵr GME704)
- **U3. Orçamento e cálculo de custo de projeto.** (USC CTIN 458; Cologne; UQAC 8IFG147) Fluxo de caixa e precificação não aparecem como tópico em nenhuma ementa lida.
- **U4. Financiamento:** investidores, editais, crowdfunding, publishers. (NYU; USC; Cologne; Glyndŵr)
- **U5. Contratos e propriedade intelectual.** (USC CTIN 458; Cologne) Gestão de freelancers não aparece em nenhuma ementa lida.
- **U6. Abrir empresa e tributação.** (USC CTIN 497) No Brasil: o MEI não cobre desenvolvimento de jogos; o Simples Nacional enquadra a atividade pelo fator r; a Lei 14.852/2024 abre leis de incentivo para jogos.
- **U7. Regras comerciais das plataformas.** Steam: taxa de US$ 100 por jogo, pagamento mensal em dólar por transferência internacional, retenção de até 30% sobre a parcela de vendas nos EUA para países sem tratado tributário; o Brasil não consta na lista de tratados da Receita americana.
- **U8. Gestão de equipe e liderança.** (Sherbrooke INF704; UQAC 8IFG147; SMU Guildhall)

### V. Marketing e comunidade

Fonte: `marketing-e-comunidade.md`. Detalha Q2. Quase não há ensino formal; a base é documentação oficial das plataformas e dados de praticantes.

- **V1. Página de loja, wishlists, demo e festivais.** (documentação do Steamworks; Cologne Game Lab) Evidência forte para as regras, média para o efeito.
- **V2. Planejamento de lançamento:** prazos de revisão, página "em breve", calendário de festivais. (Steamworks)
- **V3. Escolha do jogo como decisão de marketing:** gênero e apelo visual. (dados de praticantes; palestra da GDC 2026, lida só pela descrição)
- **V4. Contato com criadores de conteúdo e imprensa.** (dados de praticantes; evidência média, de correlação)
- **V5. Gestão de comunidade:** Discord, moderação, comunicados e notas de atualização. (documentação do Discord; descrições do cargo de community manager)
- **V6. Criação de conteúdo próprio:** vídeo, devlog, streaming. (Full Sail; eletivas da USC e da NYU) Evidência fraca de efeito em vendas: sem estudo sistemático, e os casos publicados apontam efeito pequeno e lento.
- **V7. Métricas:** conversão de wishlist, retenção de vídeo, indicadores de comunidade. (Steamworks; YouTube; descrições de cargo)

## 3. Bibliografia

### Design

| Livro | Onde aparece |
|---|---|
| Fullerton, *Game Design Workshop* | USC (CTIN 488, obrigatório na 5ª edição em 2024-25, lido quase inteiro ao longo do semestre; CTIN 541); MIT CMS.608, 611J e 301; Cornell (texto principal) |
| Brathwaite & Schreiber, *Challenges for Game Designers* | MIT CMS.608 (livro-texto), 611J e 301; Cornell |
| Salen & Zimmerman, *Rules of Play* | NYU UT 150 (2016, 2019 e 2022); USC CTIN 541; MIT CMS.608; Cornell; Utah (opcional) |
| Salen & Zimmerman (eds.), *The Game Design Reader* | NYU UT 150 (2016, 2019 e 2022) |
| Lemarchand, *A Playful Production Process* | USC CTIN 489 (obrigatório, 2025; guia o semestre do protótipo ao postmortem) |
| Zimmerman, *The Rules We Break* | USC CTIN 488 (obrigatório, 2024-25) |
| Upton, *Situational Game Design* | USC CTIN 488 (obrigatório, 2024-25) |
| Schell, *The Art of Game Design* | CMU 53-471; Sherbrooke INF712; Cornell; Utah (sugerido) |
| Koster, *A Theory of Fun for Game Design* | Utah 3710 (2017); Cornell |
| Bond, *Introduction to Game Design, Prototyping, and Development* | Utah 3710 (obrigatório) |
| Norman, *The Design of Everyday Things* | MIT CMS.608 e 611J |
| Adams, *Fundamentals of Game Design* | Sherbrooke INF712 |
| Hunicke, LeBlanc, Zubek, "MDA" (artigo) | MIT CMS.608 e CMS.300 |
| Keith, *Agile Game Development with Scrum* | MIT CMS.611J |

### Programação

| Livro | Onde aparece |
|---|---|
| Nystrom, *Game Programming Patterns* | Sherbrooke INF708 (obrigatório) e INF712 |
| Madhav, *Game Programming in C++* | USC TAC 380 (obrigatório desde 2019; em 2016 era *Game Programming Algorithms and Techniques*, do mesmo autor) |
| Gregory, *Game Engine Architecture* | USC TAC 485 (obrigatório, 3ª edição, 2022 e 2025); Sherbrooke INF700 e INF708 |
| Ericson, *Real-Time Collision Detection* | USC TAC 485 (opcional) |
| Millington & Funge, *Artificial Intelligence for Games* | Sherbrooke INF781; UQAC 8IAR125 |
| Buckland, *Programming Game AI by Example* | UQAC 8IAR125; UnB CIC0191 |
| Rabin, *Introduction to Game Development* | UnB CIC0191 |
| Akenine-Möller et al., *Real-Time Rendering* | Sherbrooke INF707 e INF713 |
| Lengyel, *Mathematics for 3D Game Programming and Computer Graphics* | Sherbrooke INF706 |
| Meyers (*Effective C++*), Stroustrup, Josuttis, Sutter, Williams | Sherbrooke INF709 e INF737; USC TAC 485 (Meyers, opcional) |
| Fowler, *Refactoring* | MIT CMS.611J; Sherbrooke INF704 |

### Linguagens e compiladores

| Livro | Onde aparece |
|---|---|
| Aho et al., *Compilers: Principles, Techniques, and Tools* | UnB CIC0204 (básica); Cornell CS 4120; MIT 6.110; USP ACH2087, SCC0217 e SCC0605 |
| Louden, *Compiladores: princípios e práticas* | USP ACH2087 (livro-texto), SCC0217 e SCC0605; UnB CIC0204 (complementar) |
| Cooper & Torczon, *Engineering a Compiler* | Cornell CS 4120; MIT 6.110 |
| Appel, *Modern Compiler Implementation* | Cornell CS 4120; MIT 6.035 e 6.110 |
| Nystrom, *Crafting Interpreters* | MIT 6.110 (recomendação padrão) |
| Sipser, *Introduction to the Theory of Computation* | UnB CIC0161; USP MAC0414, SCC0205 e SCC0605 |
| Krishnamurthi, *Programming Languages: Application and Interpretation* | Brown CSCI 1730 |

### Negócio e produção

| Livro | Onde aparece |
|---|---|
| van Dreunen, *One Up* | NYU UT 503 (obrigatório, 2024) |
| Josef, Van Lepp & Carper, *The Business of Indie Games* | Glyndŵr GME704 (leitura essencial) |
| Lipson & Brain, *Game Development Business and Legal Guide* | Cologne Game Lab (recomendado) |
| Keith, *Agile Game Development* | MIT CMS.611J; CCSU CS 415 (obrigatório); UMBC; Cologne |
| Osterwalder & Pigneur, *Business Model Generation*; Fitzpatrick, *The Mom Test* | Cologne Game Lab (recomendados) |

## 4. Ordem em que as escolas ensinam

**Trilha de design (NYU BFA, plano de exemplo):**
1. Semestre 1: Games 101, Intro to Game Design (analógico), Intro to Programming for Games.
2. Semestre 2: Intro to Game Development (Unity, 3 clones solo), Intermediate Game Design, Visual Communication.
3. Ano 2: Game Studies, Intermediate Game Development (C#, Git, equipe).
4. Ano 3: Major Studio (protótipos rápidos, depois equipes).
5. Ano 4: Capstone de dois semestres.

**Trilha de programação (DigiPen RTIS):**
1. Semestre 1: C, álgebra linear e geometria, primeiro jogo 2D em equipe.
2. Semestre 2: C++, técnicas de implementação de jogos, cálculo, engine 2D em equipe.
3. Ano 2: C++ avançado, estruturas de dados, gráficos 2D e 3D, sistemas operacionais, física, matemática discreta, jogo 2D em engine própria (dois semestres).
4. Ano 3: algoritmos, gráficos avançados, redes, baixo nível, jogo 3D (dois semestres).
5. Ano 4: eletivas (IA, física, compiladores) e projeto de portfólio.

## 5. Tamanho da carga

- Nos bacharelados de design, a parte específica de jogos é menos da metade do curso: 50 de 128 créditos na NYU e 56 de 128 na USC. Isso equivale a cerca de três semestres em tempo integral.
- No DigiPen RTIS, quase tudo é técnico: dos 142 créditos, só cerca de 20 são de formação geral.
- Um ano em tempo integral cobre a parte específica de uma trilha de design, ou cerca de um quarto de uma trilha de programação como a do DigiPen. Não cobre as duas.

## 6. O que a pesquisa não cobre

Situação depois da segunda coleta (27/11/2026):

- **USC.** Os syllabi atuais ficam em um sistema com login institucional e o endereço antigo dos PDFs foi desativado. Foram lidos syllabi arquivados de CTIN 190, 458, 488 e 489, ITP/TAC 380 e 485 e CSCI 426 (2016 a 2025), mais o site público de TAC 380 de 2026. Não há nada público de CSCI 522 nem de CTIN 289, 389, 491L e 497.
- **NYU.** A wiki exige login da NYU. Intro to Game Design está coberta em três versões (2016, 2019 e 2022). De Games 101, Intro to Game Studies e Major Studio só existem as descrições oficiais.
- **CMU.** O handbook do ETC (ano 2024-25) foi obtido pelo Internet Archive. O syllabus atual de Building Virtual Worlds não é público; o formato do curso vem de um artigo de 2007. Do 15-466, o cronograma e os jogos estão completos, mas o texto de 11 das 13 lições não foi lido.
- **UnB.** Ementa, pré-requisitos e bibliografia das quatro disciplinas estão coletados, com a bibliografia atualizada do projeto pedagógico de 2026. O plano de ensino de cada turma (cronograma, avaliações, trabalhos) só abre para matriculados; os trabalhos conhecidos vêm de repositórios de alunos, fonte não oficial.
- **Abertay.** Os módulos dos dois cursos têm descrição e conteúdo, mas o site não mostra créditos, avaliação nem bibliografia.
- **Rubika.** Não publica lista de disciplinas; a versão em inglês do site não abriu.
- DigiPen, Sheridan, Abertay, Rubika e ISART não publicam bibliografia.
- Os planos de curso de Sherbrooke e UQAC são de 2019 a 2024.
- Em vários syllabi extraídos de PDF a tabela do cronograma saiu com colunas embaralhadas. Livros, projetos e pesos de nota são confiáveis; a semana exata de cada tópico, nem sempre. Cada arquivo `nav-` marca esses trechos.
- Cada arquivo de escola tem uma seção "Lacunas" com o que ficou marcado como não encontrado ou não verificado.

Arquivos da segunda coleta:

| Arquivo | Conteúdo |
|---|---|
| `nav-usc-syllabi.md` | Descrições e pré-requisitos do catálogo 2026-27 |
| `nav-usc-syllabi-publicos.md` | TAC 380 de 2026 e a lista de capturas arquivadas |
| `nav-usc-syllabi-design.md` | Syllabi de CTIN 190, 458, 488 e 489 |
| `nav-usc-syllabi-programacao.md` | Syllabi de ITP/TAC 380 e 485 e CSCI 426 |
| `nav-nyu-syllabi.md`, `nav-nyu-syllabi-publicos.md`, `nav-nyu-ut150-la-2022.md` | Intro to Game Design em 2019, 2016 e 2022 |
| `nav-cmu-15466.md`, `nav-cmu-lacunas.md` | Cronograma, jogos e código base do 15-466; Building Virtual Worlds e Visual Story |
| `nav-cmu-etc-handbook.md` | Handbook e estrutura do mestrado do ETC |
| `nav-abertay-modulos.md` | Módulos dos dois cursos |
| `nav-rubika.md` | Estrutura dos cursos e admissão |
| `nav-unb.md`, `nav-unb-planos.md`, `nav-unb-planos-publicos.md` | Ementas, docentes, bibliografia atual e trabalhos conhecidos |
| `nav-steamworks.md` | Regras oficiais de receita, pagamento e imposto |
