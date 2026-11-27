# Disciplinas de engine e de programação de jogos em baixo nível: syllabi públicos

Pesquisa feita em 2026-11-27 (WebSearch + WebFetch). Só consta o que foi visto em fonte; o que não foi achado ou estava bloqueado está marcado "não encontrado" ou "não verificado". Fontes não oficiais estão marcadas "[não oficial]". Nomes de disciplinas e livros no idioma original.

Complementa (não repete) cmu-etc.md, usc.md, utah-eae.md, abertay.md, cursos-abertos.md. Os cursos de grade (DigiPen, UQAC, Sherbrooke, ISART, Cornell CS 3152) ficaram nesses arquivos.

Resumo de acesso (importante para saber o que ficou de fora):
- graphics.cs.cmu.edu (15-466) e 15462.courses.cs.cmu.edu (15-462) retornaram HTTP 503 em todas as tentativas (f17 a f26, http e https). Cronograma semanal do 15-466 NÃO verificado em fonte oficial.
- web-app.usc.edu (syllabi PDF do USC), www.matriculaweb.unb.br e www.gameprogcpp.com não resolvem nesta sessão (domínio fora da lista de rede permitida). classes.usc.edu e catalogue.usc.edu devolveram página vazia/403.
- web.archive.org é bloqueado pelo WebFetch.

---

## 1. CMU 15-466 Computer Game Programming (Carnegie Mellon, SCS) e 15-666 (versão de pós)

**Dados oficiais verificados**
- Página de catálogo do CSD (versão pós, 15-666, Fall 2025): https://csd.cmu.edu/course/15666/f25 . Descrição: "code and asset pipelines needed to turn game ideas into playable games. Topics include runtime systems such as AI, sound, physics, rendering, and networking, plus the creative tools used to author content. Students build small games focused on specific systems, then work in groups on a larger final game." Unidades: não listadas. Pré-requisito formal: Computer Graphics; espera-se familiaridade com C++ e noção básica da API OpenGL. Instrutor: James McCann. Notas: Small Games 40%, Participation 15%, Final Game 45%. Graduação usa 15-466, pós usa 15-666. (A página f24 do 15-466, https://csd.cmu.edu/course/15466/f24, já estava em cmu-etc.md.)
- Cronograma semanal e página do curso (graphics.cs.cmu.edu/courses/15-466-f2x/): **não verificado** (503). Uma busca devolveu espelhos de terceiros [não oficial] com nomes de jogos por ano; usei só como pista e não os considero verificados: f17 "Tennis For One / Text-Tiles / The Object Show / Sports"; f18 "Object Show, Walking Simulator, Sports, Shady Business"; f21 com game0 a game5, grupos de até 3 a partir do game1.

**Código-base (oficial, organização GitHub 15-466: https://github.com/15-466)**
- 63 repositórios, um "baseN" por jogo por semestre (ex.: https://github.com/15-466/15-466-f26-base1 a base6; f19-base6 chamado "Post-Skeletal"; f19/f20/f21-base0 "Not Pong"). Há também repositórios de exemplos: 15-466-shadows, 15-466-lighting, 15-466-framebuffer, 15-466-f26-intro (tela de abertura).
- base1 (Fall 2026, https://github.com/15-466/15-466-f26-base1): `PPU466` (unidade de gráficos tile-based emulada), `Mode`/`PlayMode`, `Load`, `data_path`, `load_save_png`, `read_write_chunk.hpp`, wrappers de OpenGL (`GL.cpp`, `gl_compile_program`, `gl_errors`), build com `Maekfile.js`, CI em `.github/workflows`, `NEST.md`.
- base3 e base4 (https://github.com/15-466/15-466-f26-base3, base4): acrescentam `Scene`, `Mesh`, shader programs (Color, ColorTexture, LitColorTexture, ShowScene, ShowMeshes), viewers `show-scene`/`show-meshes`, `DrawLines`, `PathFont` (texto a partir de fonte SVG via FreeType), `Sound` com `load_wav` e `load_opus`.
- base6 (https://github.com/15-466/15-466-f26-base6): mesma estrutura de cena/mesh/áudio/fonte; README só cita questão extra sobre física determinística e "rewindable". Não há arquivos de rede ou física visíveis nas listagens parciais (listagem não exaustiva).
- Bibliotecas empacotadas em https://github.com/15-466/nest-libs ("Pre-compiled library package for game development"): SDL3, glm, libpng, zlib, libogg, libopus, opusfile, libopusenc, opus-tools, freetype, harfbuzz; Linux, Windows e macOS. Linguagem dos repositórios: C/C++. Build: Maek (Maekfile.js).
- Projetos: jogos pequenos sucessivos (game0 a game6 conforme o semestre; f26 tem base1 a base6) e jogo final em grupo (catálogo CSD). Solo ou grupo por jogo: **não verificado** em fonte oficial. Livro: nenhum (catálogo f24, em cmu-etc.md).

---

## 2. USC: CSCI 522, TAC/ITP 485 (ex-CSCI 487), ITP/TAC 380

**CSCI 522 Game Engine Development (4 unidades)**
- Catálogo (classes.usc.edu, via busca): "principles of developing game engines targeted at modern PC and game console hardware". Seção Spring 2025: segunda 19:00-22:20, instrutor Artjoms Kovalovs. Páginas: https://classes.usc.edu/term-20253/course/csci-522 e term-20251. Syllabus, pré-requisito, bibliografia: **não encontrado** (sem acesso a web-app.usc.edu). Uma busca sugeriu que CSCI 426 pede CSCI 522 ou TAC 380; não confirmado em página oficial (já em usc.md).

**ITP/TAC 485 Programming Game Engines**
- Descrição de catálogo (usc.md): "core components of a game engine; 2-D/3-D graphics, collision detection, artificial intelligence algorithms, shading, programming input devices".
- Resultado de busca (conteúdo dos PDFs não aberto por mim, só trechos): syllabus Spring 2025 (https://web-app.usc.edu/soc/syllabus/20251/32062.pdf), instrutor Matt Whiting: "taught exclusively in C++ using Windows DirectX 11 and Visual Studio"; pré-requisito ITP-380; notas 40% labs, 25% final, 15% midterm, 18% atividades em aula/casa; Mon/Wed 10:00-11:50. Syllabus Spring 2022 (…/20221/32062.pdf): tabela "Course Schedule: A Weekly Breakdown", livro obrigatório Jason Gregory, Game Engine Architecture, 3rd ed.; opcional Christer Ericson, Real-Time Collision Detection; nota para Mac: DirectX 11 exige Boot Camp. Syllabus Spring 2019 (…/20193/31889.pdf): cronograma datado com Rendering e Game Object Models, GJK. **Tudo isso é de segunda mão (resumo de busca); não verifiquei os PDFs.**
- Sanjay Madhav como instrutor do ITP 485 em 2013, 2014 e 2016 (listagens classes.usc.edu term-20131, term-20141, term-20161), conteúdo dos syllabi não obtido.
- Livro escrito por Madhav, usado como material do ITP 380 segundo a página UFMG (§9): ver §11 e tabela de livros.

**ITP/TAC 380 Video Game Programming:** descrição, pré-requisitos, syllabus: **não encontrado** (só aparece como material de referência no site da UFMG e como pré-requisito do ITP 485).

**Livros de Madhav (verificados em páginas do editor)**
- *Game Programming in C++: Creating 3D Games* (Addison-Wesley, 2018), https://www.informit.com/store/game-programming-in-c-plus-plus-creating-3d-games-9780134597317 . 14 capítulos: 1 Game Programming Overview; 2 Game Objects and 2D Graphics; 3 Vectors and Basic Physics; 4 Artificial Intelligence; 5 OpenGL; 6 3D Graphics; 7 Audio; 8 Input Systems; 9 Cameras; 10 Collision Detection; 11 User Interfaces; 12 Skeletal Animation; 13 Intermediate Graphics; 14 Level Files and Binary Data; Apêndice A Intermediate C++ Review. Código: https://github.com/gameprogcpp/code (Chapter01 a Chapter14; Visual Studio ou Xcode; FMOD a partir do cap. 7; SDL em `External` não confirmado na página).
- *Game Programming Algorithms and Techniques: A Platform-agnostic Approach* (Addison-Wesley, 2014), https://www.informit.com/store/game-programming-algorithms-and-techniques-a-platform-9780321940155 . 14 capítulos: Game Programming Overview; 2D Graphics; Linear Algebra for Games; 3D Graphics; Input; Sound; Physics; Cameras; Artificial Intelligence; User Interfaces; Scripting Languages and Data Formats; Networked Games; Sample Game: Side-Scroller for iOS; Sample Game: Tower Defense for PC/Mac.

---

## 3. Cornell CS/INFO 4152 e 5152: Advanced Topics in Computer Game Development

- Nome oficial no site (spring 2024 e 2026): **CS 5152/4152 "Advanced Topics in Computer Game Architecture"** e **INFO 5152/4152 "Advanced Topics in Computer Game Design"** (o nome "Advanced Game Architecture" da sua lista é aproximado; a numeração 5152 existe desde pelo menos 2022). Só em Spring. https://www.cs.cornell.edu/courses/cs5152/2026sp/ e https://www.cs.cornell.edu/courses/cs5152/2024sp/ ; página antiga https://www.cs.cornell.edu/courses/cs4152/2019sp/
- Créditos: "4/3" (4 para graduação, 5152 de pós recebe um crédito extra no lugar do ENGRC). Pré-requisitos: programadores precisam de um entre CS 3300, 4620, 4700, 4758 ou 5414; designers INFO 3450; dispensável com permissão para quem fez CS/INFO 3152 ou é mestrando. Companion obrigatório: curso ENGRC (para 4152). Admissão por aplicação e permissão do instrutor (resultado de busca citando slides de 2025: 95 candidaturas para 72 vagas, não verificado em página).
- Formato: times multidisciplinares constroem um jogo em ciclos de "Two-Week Sprint" com marcos Technical Prototype, Alpha Release, Closed Beta, Open Beta (página 2024). Pós-graduandos (5152) fazem projetos individuais e liderança. Grupos via CATME.
- Engine: **CUGL** (Cornell University Game Library), engine C++ própria sobre **SDL**, cobrindo input, gráficos e áudio (busca/página 2025); 2026 adiciona suporte a SDL3. Página de grading, reading e requisitos: links existem, conteúdo não obtido. Livros: nenhum listado nas páginas lidas.
- Tópicos de palestra, Spring 2026 (https://www.cs.cornell.edu/courses/cs5152/2026sp/lectures/archive, 17 aulas): 1 Course Overview; 2 Mobile Gameplay; 3 Monetization; 4 CUGL Architecture; 5 Scene Graphs; 6 Gameplay Modeling; 7 2D Animation; 8 Networking; 9 Game Audio; 10 Multithreading; 11 Graphics Pipeline; 12 Custom Pipelines; 13 Level Design; 14 Procedural Content; 15 Deck Builders; 16 Marketing and Promotion; 17 Game Analytics.
- Observação: a descrição fala de 3D, mobile, multiplayer e dispositivos de entrada não tradicionais. O aluno usa a engine (CUGL) e a estende; não constrói do zero. CS 3152 (pré-requisito natural) já está em cursos-abertos.md.

---

## 4. Chalmers / Göteborgs universitet TDA572 = DIT572 Game Engine Architecture (Spelmotorarkitektur)

- Oficial: https://www.chalmers.se/en/education/your-studies/find-course-and-programme-syllabi/course-syllabus/TDA572/?acYear=2025%2F2026 e PDF GU https://kursplaner.gu.se/pdf/kurs/en/DIT572 (só índice legível: 7,5 högskolepoäng). Página Canvas VT26: https://canvas.chalmers.se/courses/38101/assignments/syllabus
- 7,5 créditos, mestrado (second cycle), programa MPIDE; 45 vagas; período Sp3; inglês. Examinador Michael Heron (professora responsável 2026: Natasha Mangan).
- Pré-requisitos: Computer Graphics (7,5 cr.) ou equivalente, ou 15 cr. de programação com 7,5 em contexto orientado a objetos.
- Conteúdo (oficial): componentes centrais de engine, principalmente 2D, 3D opcional; "timing regulation, game object architecture, collision detection and responses, simple physics, design decisions, and design patterns". Não visa competir com engines comerciais: "build understanding for developers working in larger engines".
- Projeto: os alunos estendem uma engine didática chamada **Shard**, em **C#** (Canvas 2022 e 2026), e criam um jogo de exemplo; "technical teardowns" de Shard às quartas; grupos supervisionados ou individual. Avaliação: engine modificada, jogo, apresentação pública, screencast, relatório técnico; notas U/3/4/5 (Canvas contradiz-se sobre ponderação).
- Bibliografia: nenhuma obrigatória (Canvas). Cronograma semanal: não publicado na página.

---

## 5. NC State CSC 481 Game Engine Foundations

- https://csc.ncsu.edu/academics/ugrad-courses/csc-481-game-engine-foundations/ . Créditos: não listados (3 h de aula). Pré-requisito: CSC316 ou ECE309; restrito a CSC. Coordenador: David Roberts.
- Tópicos listados (ordem da página): engine architecture; gameplay foundations e low-level engine systems; game loop architectures; networking e networked game loop; measuring time and timelines; runtime object models (object-centric e property-centric); event management e synchronization; memory management; scripting; HIDs; resource management; I/O e configuration management.
- Livro: *Game Engine Architecture*. Projeto: sequência de trabalhos de programação em que o aluno constrói a própria engine e depois um jogo com ela. Linguagem: não especificada. Cronograma semanal: não encontrado.

---

## 6. Pomona/HMC CSCI 181G PO Game Engine Development

- https://cs.pomona.edu/classes/cs181g/syllabus.html . Créditos não listados. Pré-requisito: currículo introdutório e intermediário de CS de Pomona/HMC; Rust útil, não exigido.
- Tópicos: arquitetura de engine (foco 2D), desenvolvimento de ferramentas, fundamentos de renderização 3D, avaliação de engines (desempenho, facilidade, flexibilidade), construir engines do zero, analisar jogos e medir desempenho versus hardware; tech talks sobre outras engines, Rust, UI, renderização, acessibilidade, som.
- Formato: primeira metade com labs semanais; segunda metade com **times construindo três jogos sobre a mesma engine**; entregas: plano de features, playtest, código final, trailer de 1 a 2 min e postmortem; opcionais: IA, geração procedural, rede, física, save/load, áudio. Linguagem: **Rust** (áudio com kira ou CPAL). Sem livro; as notas de aula são o texto. Notas: talks 10%, labs 40%, projetos 50%. Sem calendário datado.

---

## 7. Utrecht INFOMGEP Game Engine Programming (versão 2012; descontinuada)

- Fonte: página pessoal do ex-docente Nicolas Pronost, hospedada em perso.liris.cnrs.fr **[não oficial]**: https://perso.liris.cnrs.fr/nicolas.pronost/UUCourses/GameEngineProgramming e cronograma PDF https://perso.liris.cnrs.fr/npronost/UUCourses/GameEngineProgramming/INFOMGEP_Schedule.pdf . O próprio site diz que o curso saiu do MSc GMT em setembro de 2013; não achei entrada oficial da Utrecht. Incluo porque é o único syllabus semanal completo de engine encontrado, mas está **datado**.
- Pré-requisito: conhecimento de linguagem OO (Java, C++ ou C#). Duplas ou trios; 4 assignments + prova final (nota = (A1 + 2·A2 + 2·A3 + 2·A4 + 13·E)/20). Idioma inglês; ECTS não informado.
- Aulas (16): 1 Introduction, C++ basics; 2 Advanced C++, OO basics; 3 Advanced OO, STL; 4 Game engine architecture; 5 Game loop; 6 Design patterns; 7 HID, Error handling; 8 Templates, Serialization; 9 Interfacing; 10 Resource manager; 11 Optimization, Advanced STL; 12 Game performance tuning; 13 Game network programming; 14 Scripting; 15 Object sharing; 16 Conclusion. Assignments: 0 VS e C++; 1 OO para jogos; 2 game engine basics; 3 game engine components; 4 desenvolvimento de um jogo com a engine própria + demo.
- Literatura: recomendado *C++ for Game Programmers*, 2nd ed., Dickheiser (2007); referências *Core Techniques and Algorithms in Game Programming* (Sanchez-Crespo, 2003) e *Game Engine Architecture* (Gregory, 2009).

---

## 8. Outros pontos de comparação (não aprofundados)

- **UT Austin CS 354P Game Programming Paradigms** (https://www.cs.utexas.edu/~theshark/courses/cs354p/syllabus.html): usa **Unreal Engine 5** (não constrói engine); times de 3; subsistemas de física, gráficos, IA, rede, animação, build/source control; livro recomendado Gregory. Pré-requisito CS429. Útil como contraste: curso sobre usar e entender uma engine.
- **UNC Comp 790-058 3D Game Engines (Spring 2011)** (https://gamma.cs.unc.edu/courses/engines-s11/syllabus/): tópicos anatomy of a game engine, UDK, Source SDK, PhysX; colisão, partículas, corpo rígido, keyframe, IK, skinning, rasterização, scene graphs, LOD, shaders, síntese de som, pathfinding, scripting. Datado; cronograma e bibliografia não obtidos.
- **TU Wien 193.019 Programmiertechniken für Visual Computing (SS2025)** (https://www.cg.tuwien.ac.at/node/9668): Praktikum em duplas, jogo 3D em **C++ com OpenGL ou Vulkan**, submissões 0 (conceito), 1 (protótipo), 2 (jogo final), 186 pontos; tópicos: texture mapping, visibilidade, iluminação/sombreamento, transparência, animação, bump mapping, sombras, partículas. Não é curso de engine; ECTS e literatura não listados.
- **Helsinki 582662 Game Engine Architecture (2011)**, **JHU 605.668 Computer Gaming Engines**, **Staffordshire COSE40638**: aparecem em busca, mas a página retornou 404/403/401; **não verificado**.

---

## 9. Brasil

### 9.1 UnB: CIC0191 Introdução ao Desenvolvimento de Jogos (IDJ), Departamento de Ciência da Computação
- Oficial: SIGAA lista **CIC0191 INTRODUÇÃO AO DESENVOLVIMENTO DE JOGOS, 60 h** (https://sigaa.unb.br/sigaa/public/docente/disciplinas.jsf?siape=2497584). Ementa, pré-requisitos, bibliografia: **não encontrado** (a página de componente redireciona em laço; matriculaweb.unb.br bloqueado). Uma busca citou uma ementa antiga do Matrícula Web (cód. 117552, vigência 2009/1) com história dos jogos, game design, arquitetura e linguagens, fundamentos de programação, colisão e IA; **não verificado diretamente**.
- Matéria oficial UnB Ciência (jul/2018, https://unbciencia.unb.br/exatas/79-ciencia-da-computacao/581-o-futuro-esta-nos-games): disciplina criada há cerca de dez anos pela profa. Carla Castanho (CIC); turma conjunta com Design (interface, ilustração, animação), Música (trilha e efeitos) e Engenharia de Software (FGA); alunos de CC e ES aprendem a construir uma **game engine**; turma conjunta pode passar de 100 alunos; mostra de 2018 apresentou 13 jogos; equipe de 9 no jogo vencedor. Linguagem e ferramentas: não especificadas na matéria.
- Evidência de repositórios de alunos **[não oficial]**: https://github.com/bananahell/idj ("Trabalhos da aula de Introdução ao Desenvolvimento de Jogos - UnB 2018/1"; C++, tópico sdl2). Um segundo repositório de aluno (yantavares/idj2023-2) aparece em busca como "game engine feita em SDL2 e o Penguin Game", dependências SDL2, SDL2_mixer, SDL2_image; **não consegui abrir** (404/403), então é só o resumo da busca. Conclusão cautelosa: o IDJ parece pedir engine própria em C++ sobre SDL2, mas a confirmação em fonte oficial é **não verificada**. O código das listas de tarefas do professor (State, GameObject, Component etc.) não foi visto.
- UnB Gama (FGA), outra disciplina: **Introdução aos Jogos Eletrônicos (IJE)**, repositório https://github.com/fgagamedev/IJE [não oficial, de professores]: professores Edson Alves da Costa Junior e Matheus de Sousa Faria; 20 jogos entre 2/2012 e 1/2016; pastas `docs`, `engine`, `maps`, `tasks`; linguagem não confirmada.

### 9.2 USP IME: MAC0346 Programação para Jogos Digitais
- Oficial (JúpiterWeb): https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=MAC0346&codcur=45052&codhab=0 . **4 créditos-aula + 2 de trabalho, 120 h**, semestral. Docentes: Fabio Kon, Flavio Soares Correa da Silva. Pré-requisitos: não constam no que obtive.
- Objetivos: reconhecer a estrutura básica de um jogo, implementar o essencial de cada subsistema, escolher soluções conforme o projeto de gameplay, conhecer técnicas e tecnologias da área.
- Programa resumido: **Fundamentos** (arquitetura de jogos, motores de jogos, linha de produção); **Estrutura básica** (game loop, subsistemas, máquina de estados, gerenciamento de recursos, design orientado a dados); **Interação** (renderização gráfica, animação, áudio, dispositivos de interface); **Simulação do mundo virtual** (modelo de objetos, simulação de física, outras regras, scripting); **Sistemas avançados** (rede, ferramentas de desenvolvimento e depuração, programação assíncrona, IA).
- Bibliografia básica: Gregory, *Game Engine Architecture* (2ª ed., 2014); Nystrom, *Game Programming Patterns* (2014); Rabin, *Introduction to Game Development* (2009). Complementar: DeLoura et al., *Game Programming Gems* vols. 1-8; Schell, *The Art of Game Design* (3ª ed., 2019). Projetos, linguagem e cronograma: **não encontrado** (e-Disciplinas exige login).
- ICMC-USP (São Carlos): SSC0770 Introdução ao Desenvolvimento de Jogos Eletrônicos; só encontrei slides no e-Disciplinas via busca, não abertos (login). Material do grupo de extensão do ICMC "Motor de Jogos e Arquitetura" cita Gregory (resumo de busca, **não verificado**). Bibliografia SSC0770: não encontrado.

### 9.3 UFMG DCC192 Desenvolvimento de Jogos Digitais (2025/2), prof. Lucas N. Ferreira
- Escolhida por ser a melhor documentada no Brasil. Site: https://lucasnfe.github.io/dcc192-2025-2/ ; calendário https://lucasnfe.github.io/dcc192-2025-2/calendario ; avaliações https://lucasnfe.github.io/dcc192-2025-2/avaliacoes ; referências https://lucasnfe.github.io/dcc192-2025-2/referencias . Pré-requisitos e créditos: não constam nas páginas. Ferramentas segundo busca: CLion, GitHub (não verificado em página direta).
- Calendário 2025/2 (19 semanas): 1 Introdução; SDL (TP0 Setup); 2 Intro à Computação Gráfica; 3 OpenGL + Transformações; Game Loop; 4 Game Objects; Objetos Rígidos (TP1 Pong); 5 Detecção de Colisão; Otimizações de Colisões; 6 Sistemas de Partículas; Gráficos 2D (TP2 Asteroids); 7 Câmeras 2D; 8 Game Design; Level Design; 9 Interface com o Usuário; Síntese de Áudio (TP3 Super Mario Bros); 10 Reprodução de Áudio; Câmeras 3D I; 11 Câmeras 3D II; Iluminação 3D (TP4 Star Fox); 12 IA: Máquinas de Estados Finitos; 13 IA: Pathfinding; Steering Behaviors; 14 PCG I e II; 15 Narrativas: Cutscenes e Missões; Pós-Processamento; 16 palestras convidadas; 17 Entrando na Indústria; Playtest; 18-19 apresentações finais.
- Avaliação: TPs 50% (TP0 5%, TP1 10%, TP2 10%, TP3 10%, TP4 15%), individuais, em C++, 1 a 2 semanas cada. Projeto final 50% (PF1 GDD 5%, PF2 protótipo e playtest 15%, PF3 lançamento 30%), grupos de 2 a 4, cerca de 7,5 semanas.
- Livros: *Game Programming Algorithms and Techniques*; *Game Programming in C++* (Madhav); *Game Engine Architecture* (Gregory); *Beginning Game Programming v2.0* (Lazy Foo' Productions); *Game Programming Patterns* (Nystrom); *The Nature of Code* (Shiffman). Cursos externos indicados: USC ITP 380, Memorial COMP4300, UCSC CMPM164 Game Engines, Drexel CS480 Game Engine Programming, Harvard CS50 Introduction to Game Development.
- Do site em si, o curso mistura SDL e OpenGL, mas se os TPs usam engine própria de aula ou código-base fornecido: **não verificado**.

### 9.4 PUC-Rio e Unicamp
- PUC-Rio: não encontrei disciplina regular de engine/jogos no Departamento de Informática com ementa pública. Só um curso de extensão de 10 h em Unity (https://cdem.fil.puc-rio.br/wp-content/uploads/2026/01/Curso_Introducao_Desenvolvimento_de_Jogos_CIEP.pdf). **Não encontrado.**
- Unicamp: CS205A "Jogos Digitais – Teoria e Prática" (2023-2, docentes De Martino e Suppia; constrói um jogo 3D; plano hospedado no site do IFCH, https://velho.ifch.unicamp.br/pf-ifch/public-files/graduacao/ementas/68710/cs205a.pdf, lido só por resumo de busca) e DE625 (pós em Artes, Unity3D). Nenhuma de engine em baixo nível do IC. **Não verificado.**
- UTFPR PPGCC CC41Y Jogos de Computador (pós) (https://www.utfpr.edu.br/cursos/coordenacoes/stricto-sensu/ppgcc-pg/area-academica/disciplinas/cc41y-jogos-de-computador): ementa de visão geral (histórico, mercado, física, gráficos, IA, rede, engenharia de software, algoritmos); bibliografia: Gregory (2009), Koscianski *Game Programming with Irrlicht* (2011), Buckland *Programming Game AI by Example* (2004), Rhodes (Flash 8), Koster *A Theory of Fun*, Wright.

---

## 10. Base de computação gráfica em tempo real

- **UPenn CIS 5650 GPU Programming and Architecture (Fall 2025)**, https://cis5650-fall-2025.github.io : pré-requisito CIS 4600/5600 (Introduction to Computer Graphics) ou CIS 4610/5610, C/C++ forte; tópicos: arquitetura de GPU, programação massivamente paralela, rasterização, path tracing, deferred shading, forward+, VR; APIs CUDA, WebGPU, Vulkan; projetos 50%, final 45%, participação 5%. Livros recomendados: *Programming Massively Parallel Processors* 3rd ed.; *Real-Time Rendering* 4th ed.; *Ray Tracing Gems*; *Ray Tracing in One Weekend* (gratuito). O CIS 4600/5600 em si: **não encontrado** (a lista cg.cis.upenn.edu mostra CIS 460/560 "Interactive Computer Graphics" e CIS 564 Game Design and Development, sem link de syllabus; página current retornou 404).
- **Utah CS 5610/6610 Interactive Computer Graphics (Spring 2022, Cem Yuksel)**, https://graphics.cs.utah.edu/courses/cs6610/spring2022/ : OpenGL moderno + GLSL em C++; semanas: 1 Intro/Images and Transformations; 2 Rendering Algorithms/Windowing APIs; 3 Modern OpenGL/GLSL; 4 Triangular Meshes/Lights and Shading; 5 Textures; 6 Render to Texture/Rendering Equation; 7 Environment Mapping; 8 Shadow Mapping; 10 Geometry Shaders; 11 Tessellation, bump/normal/parallax; 12 Compute/Mesh Shaders, Deferred; 13 GI, AO; 14 Transparency, Volume Rendering; 15 GPU Ray Tracing. Projetos: Hello World, Transformations, Shading, Textures, Render Buffers, Environment Mapping, Shadow Mapping, Tessellation, Final. Sem livro (recomenda o de CS 4600). Pode usar Direct3D ou Vulkan.
- **CMU 15-462 Computer Graphics:** página oficial 503; **não encontrado**.
- Observação sobre o pedido: o catálogo CSD do 15-466/15-666 exige Computer Graphics como pré-requisito formal.

---

## 11. Cadeia de pré-requisitos (o que cada curso exige antes)

| Curso | Antes dele |
|---|---|
| CMU 15-466/15-666 | Computer Graphics (formal; exceção por contato com instrutor), C++, noção de OpenGL |
| Cornell CS/INFO 4152/5152 | Um entre CS 3300, 4620, 4700, 4758, 5414 (INFO 3450 para designers); CS/INFO 3152 dispensa |
| USC TAC/ITP 485 | ITP/TAC 380 (Video Game Programming) |
| USC CSCI 522 | não encontrado |
| Chalmers/GU TDA572/DIT572 | Computer Graphics (7,5 cr.) ou 15 cr. de programação com 7,5 OO |
| NC State CSC 481 | CSC316 ou ECE309 |
| Pomona CSCI 181G | CS introdutório e intermediário; Rust útil |
| Utrecht INFOMGEP (2012) | Uma linguagem OO |
| UT Austin CS 354P | CS429 |
| UnB CIC0191 | não encontrado |
| USP MAC0346 | não encontrado |
| UFMG DCC192 | não consta no site |
| UPenn CIS 5650 | CIS 4600/5600 ou 4610/5610, C/C++ forte (OS e Arquitetura úteis) |

Padrão: (1) programação OO/estrutura de dados (C++ típico), (2) computação gráfica em 7 dos 12 casos com pré-requisito explícito ou implícito, (3) um curso de programação de jogos básico antes do de engine (USC 380 então 485; Cornell 3152 então 4152).

## 12. Subsistemas de engine que os cursos cobrem (só o que está no texto das fontes)

Legenda: X = aparece explicitamente na fonte; vazio = não aparece (não prova que não é coberto).

| Subsistema | CMU 15-466 | Cornell 4152/5152 | USC 485/522 | Chalmers TDA572 | NCSU 481 | Pomona 181G | USP MAC0346 | UFMG DCC192 | Utrecht (2012) |
|---|---|---|---|---|---|---|---|---|---|
| Game loop, tempo | | | | X (timing) | X | | X | X | X |
| Memória | | | | | X | | | | |
| Modelo de objetos / ECS / scene graph | | X (scene graphs) | X (game object models, busca) | X (game object architecture) | X (object-centric e property-centric) | | X (modelo de objetos) | X (Game Objects) | X (design patterns) |
| Renderização | X (OpenGL) | X (graphics pipeline, custom pipelines) | X (DirectX 11, shading) | | | X (2D e 3D básico) | X | X (OpenGL, 3D) | |
| Física e colisão | X | | X (colisão, GJK por busca) | X | | opcional | X | X (rígidos, colisão) | |
| Áudio | X | X | | | | opcional | X | X (síntese e reprodução) | |
| Input / HID | | | X (input devices) | | X | | X | | X |
| Pipeline de assets e recursos | X (asset pipeline) | | | | X (resource management) | | X | | X (resource manager) |
| Scripting | | | | | X | | X | | X |
| IA | X | | X | | | opcional | X | X (FSM, pathfinding, steering, PCG) | |
| Rede | X | X | | | X | opcional | X | | X |
| Multithreading / assíncrono | | X | | | | | X (assíncrono) | | |
| Ferramentas e editor | X (authoring tools) | | | | | X (tool development) | X (ferramentas e debug) | | |
| Serialização / I/O | | | | | X | | | | X |
| Câmeras, UI, animação | X (skeletal em f19) | X (2D animation) | | | | | X (animação) | X (câmeras, UI) | |

Fontes de cada coluna nas seções 1 a 9. CMU: catálogo CSD (AI, som, física, renderização, rede, ferramentas) e conteúdo dos repositórios de base (cena, mesh, áudio, fonte). Cronograma semanal do CMU não verificado, então a coluna é apenas o catálogo.

## 13. Formatos de projeto observados

- Jogos pequenos em sequência sobre código-base fornecido, e jogo final em grupo: CMU 15-466 (base em C++ com SDL3 e OpenGL; engine **não** construída do zero pelo aluno).
- Trabalhos individuais em jogos clássicos mais projeto final em grupo: UFMG DCC192 (Pong, Asteroids, Mario, Star Fox; C++).
- Construir engine própria e depois um jogo: NCSU CSC 481, Utrecht INFOMGEP (2012), UnB IDJ (pelo que se lê na matéria de 2018 e nos repos de alunos, não verificado), Pomona 181G (engine em Rust, três jogos).
- Estender engine didática fornecida: Chalmers (Shard, C#), Cornell 4152 (CUGL sobre SDL, equipes multidisciplinares, sprints).
- Labs com DirectX 11 e entrega de módulos de engine: USC 485 (segundo resumo de busca).
- Usar engine comercial para estudar arquitetura: UT Austin CS 354P (Unreal Engine 5).
- Linguagens: C++ (maioria), C# (Chalmers), Rust (Pomona).

## 14. Livros e onde aparecem

| Livro | Onde aparece |
|---|---|
| Gregory, *Game Engine Architecture* (3ª ed., 2018 no USC; 2ª ed. 2014 no USP; 2009 em Utrecht/UTFPR) | USC ITP 485 (obrigatório, 2019 e 2022 por busca), USP MAC0346 (básica), NC State CSC 481, UT Austin CS 354P (recomendado), UFMG DCC192, Utrecht (referência), UTFPR CC41Y, Helsinki e George Mason (só por busca) |
| Nystrom, *Game Programming Patterns* | USP MAC0346 (básica), UFMG DCC192 |
| Madhav, *Game Programming in C++* (2018) | UFMG DCC192 (referência); código em github.com/gameprogcpp/code; adoção no USC ITP 380 não verificada |
| Madhav, *Game Programming Algorithms and Techniques* (2014) | UFMG DCC192 |
| Ericson, *Real-Time Collision Detection* | USC ITP 485 (opcional, syllabus 2022 por busca) |
| Rabin, *Introduction to Game Development* (2009) | USP MAC0346 (básica) |
| DeLoura, *Game Programming Gems* 1-8 | USP MAC0346 (complementar) |
| Schell, *The Art of Game Design* | USP MAC0346 (complementar) |
| Dickheiser, *C++ for Game Programmers* (2007); Sanchez-Crespo, *Core Techniques and Algorithms in Game Programming* (2003) | Utrecht INFOMGEP (2012) |
| Buckland, *Programming Game AI by Example* | UTFPR CC41Y |
| Akenine-Möller et al., *Real-Time Rendering* 4th ed.; Kirk e Hwu, *Programming Massively Parallel Processors*; *Ray Tracing Gems*; *Ray Tracing in One Weekend* | UPenn CIS 5650 (recomendados) |
| Lazy Foo' *Beginning Game Programming v2.0*; Shiffman *The Nature of Code* | UFMG DCC192 |
| Sem livro | CMU 15-466/666, Chalmers TDA572, Pomona 181G (notas do curso), Utah CS 6610, Cornell 5152 (nenhum listado) |

Registro de bibliografia: Gregory é o único livro que aparece em pelo menos 7 cursos distintos nas fontes lidas. Material de curso aberto de ITP 380 (USC), Harvard CS50 Games, Memorial COMP4300, UCSC CMPM164 e Drexel CS480 foi **indicado** pela UFMG mas **não foi aberto por mim**.

## 15. Fontes (resumo)

Oficiais/institucionais: csd.cmu.edu/course/15666/f25; github.com/15-466 (e repos base, nest-libs); cs.cornell.edu/courses/cs5152/2024sp e 2026sp; chalmers.se TDA572; canvas.chalmers.se/courses/38101 e 17265; kursplaner.gu.se DIT572; csc.ncsu.edu CSC 481; cs.pomona.edu/classes/cs181g; cs.utexas.edu/~theshark/courses/cs354p; cg.tuwien.ac.at/node/9668; gamma.cs.unc.edu engines-s11; cis5650-fall-2025.github.io; graphics.cs.utah.edu cs6610 spring2022; informit.com (dois livros de Madhav); github.com/gameprogcpp/code; uspdigital.usp.br MAC0346; utfpr.edu.br CC41Y; unbciencia.unb.br; sigaa.unb.br (CIC0191); lucasnfe.github.io/dcc192-2025-2 (UFMG, página pessoal do docente em GitHub Pages, tratada como oficial da disciplina). Não oficiais: perso.liris.cnrs.fr (Utrecht); github.com/bananahell/idj, fgagamedev/IJE; resultados de busca sobre syllabi do USC (PDFs não abertos).

## 16. Lacunas

- CMU 15-466/15-462: cronograma semanal, jogos pedidos por nome e livros; site fora do ar em todas as tentativas. Sugestão: reabrir depois ou usar o código dos repositórios `15-466-fNN-baseN` do GitHub.
- USC: syllabi de CSCI 522, TAC/ITP 485 e ITP 380 (web-app.usc.edu precisa ser liberado na rede). O dado de DirectX 11, notas e livros do 485 vem só de resumos de busca.
- Cornell: páginas Grading, Reading e Requirements; livros; tópicos fora da lista de aulas de 2026.
- UnB IDJ: ementa, pré-requisitos, bibliografia, linguagem e entregas (precisa matriculaweb.unb.br liberado ou SIGAA). Evidência de SDL2 e engine vem de repositórios de alunos e de resumo de busca.
- USP: pré-requisitos, projetos e linguagem do MAC0346; e-Disciplinas exige login.
- PUC-Rio e Unicamp (IC): nenhuma disciplina de engine com material público encontrada.
- Utah EAE (Game Engineering I/II do mestrado), UPenn CIS 4600/4610, RPI, KTH, DTU, Breda: sem syllabus de engine localizado (utah.instructure.com mostrou só cursos de design). Não escolhi Breda/DTU/KTH por falta de página encontrada.
- Chalmers: cronograma semanal não publicado; literatura "separada" não listada.
- UWO CS 4482A (2025-26, game engine, PDF em imagem) foi baixado mas não lido (sem OCR); não verificado.
