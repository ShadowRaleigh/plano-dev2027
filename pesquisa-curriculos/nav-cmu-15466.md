# CMU 15-466/666 Computer Game Programming

Coletado em 2026-11-26 pelo navegador local. Ano-base: Fall 2024 (completo, com todos os enunciados). Também lidos Fall 2025 e Fall 2026 (este ainda em andamento), para anotar diferenças. Todas as informações vêm das páginas citadas.

URLs-base:
- f24: https://graphics.cs.cmu.edu/courses/15-466-f24/
- f25: https://graphics.cs.cmu.edu/courses/15-466-f25/
- f26: https://graphics.cs.cmu.edu/courses/15-466-f26/
- Anos anteriores linkados na página: f23, f22, f21, f20, f19, f18, f17, f09 (mesmo padrão de URL, não abertos).

## Visão geral (f24)
Fonte: https://graphics.cs.cmu.edu/courses/15-466-f24/

- Aulas TR 15:00-16:50, Porter Hall 125B. Professor Jim McCann; TA Matei Budiu.
- Objetivo declarado: construir as habilidades de programação para transformar ideias em jogos, cobrindo sistemas de runtime e asset pipelines, com alguns exercícios de game design "com um olho em código econômico".
- Filosofia: aprender construindo jogos "do (quase) zero": muito C++ e OpenGL, um pouco de scripting (shell, python, javascript) e muita leitura de documentação.
- Pré-requisitos: a página não lista pré-requisitos formais ("não encontrado" como lista de disciplinas). Diz apenas que não é preciso ser especialista, mas "ajudaria" conhecer C++ e a API OpenGL moderna (3.3+).
- Sem livro-texto ("The course does not have a textbook").
- Regras: não olhar código de edições anteriores do curso; seguir regras específicas de cada jogo (alguns exigem criar todos os assets); creditar todo código e dado usado (plágio leva a reprovação); nota sobre IA generativa: tratar a saída como resultado de busca, citar e considerar licenças.
- Colaboração: nos jogos pequenos pode-se compartilhar código com crédito, mas cada um faz jogo diferente. Em game4 a game6 pode-se trabalhar em grupo de até 3 (esperado "uma coisa extra e sofisticada" por pessoa adicional; entrevista do grupo para verificar contribuição).

## Critérios de nota (f24, igual em f25 e f26)
Fonte: https://graphics.cs.cmu.edu/courses/15-466-f24/

Nota máxima de 20 + 3N + 6 pontos (N = número de jogos pequenos):
- 6 pontos: participação em aula (leitura assíncrona das lições e discussão em aula).
- 3N: jogos pequenos ("roughly weekly").
- 20: jogo final, em grupos de 3-4.
- Sem dias de atraso; se a menor nota de jogo pequeno for menor que 3, ela é trocada por 3.
- Crédito extra: +1 ponto por participar do jogo jam Ludum Dare #56 no fim de semana de 3 de outubro (f24).

Pontuação de cada jogo pequeno (3 pontos), em https://graphics.cs.cmu.edu/courses/15-466-f24/game-scoring.html:
- "What You Are Making" (1 ponto, grátis): enviar algumas frases sobre o design; 0 se não enviar.
- "What You Made" (2 pontos): 2 = atende os requisitos, compila sem muito trabalho e roda sem travar; 1 = código que parece tentar o certo mas não compila/roda; 0 = nada ou só o código base.
- README.md + screenshot.png valem 0,5 pt (sem eles, um jogo perfeito vale 1,5).
- Bônus ocasional de até 0,5 pt para jogos excepcionais.
- "New game" (https://graphics.cs.cmu.edu/courses/15-466-f24/new-game.html): o jogo precisa ser "novo" no sentido de experiência novidadeira; esforço de boa-fé, como mudar "uma coisa crucial" de uma ideia conhecida (exemplos citados: Ikaruga, Gish, Stephen's Sausage Roll, Analogue: A Hate Story, Counterfeit Monkey).

## Cronograma semanal (f24)
Fonte: https://graphics.cs.cmu.edu/courses/15-466-f24/ (a página lista as lições como leitura "Before Class: finish ...", e o tópico da aula em seguida)

Agosto
- Ter 27/8: Course intro; Timing + Main Loop; compilar o código base e começar game1.
- Qui 29/8: leitura prévia Asset Pipelines (pt 1); C++ warm-up ("stupid code", https://graphics.cs.cmu.edu/courses/15-466-f24/notes/stupid-code.html).

Setembro
- Ter 3/9: leitura Asset Pipelines (pt 2); PPU466 sprite pipeline; aside: Benchmarking.
- Qui 5/9: leitura Meshes; "From Blender to your game"; Scene efficiency.
- Ter 10/9: leitura Scene Graphs and Materials; Game1 Showcase; Better material handling.
- Qui 12/9: leitura Sound (parte "Sound"); Design a sound API.
- Ter 17/9: leitura Sound (parte "Music"); Game2 Showcase; Music Theory by and for beginners.
- Qui 19/9: leitura Text + Fonts; Font and text layout pipelines; Linear logic (notes: https://graphics.cs.cmu.edu/courses/15-466-f24/notes/choices.txt).
- Ter 24/9: Game3 Showcase; Dialog and choice pipelines.
- Qui 26/9: leitura Collision; Build fast collision checks.

Outubro
- Ter 1/10: leitura WalkMesh; Game4 Showcase; WalkMesh code share.
- Qui 3/10: leitura Networking; sockets warm-up; participar do Ludum Dare #56 no fim de semana (+1 pt extra).
- Ter 8/10: Game5 Showcase; HTTP; geração de ideias para o jogo final; mostrar jogos do Ludum Dare.
- Qui 10/10: seleção de tema; montar infraestrutura do grupo; escrever documentos de planejamento.
- 15 e 17/10: sem aula (Fall Break).
- Ter 22/10: Game6 Showcase; The ECS Paradigm; check-ins das equipes; tempo de protótipo.
- Qui 24/10: leitura Framebuffers; exemplo de código Linear Blend Skinning; tempo de protótipo.
- Ter 29/10: How to playtest; playtest do protótipo; planejamento do vertical slice e tempo de trabalho.
- Qui 31/10: leitura Lighting; exemplo de código Light Loops; tempo de vertical slice.

Novembro
- Ter 5/11: sem aula (Democracy Day).
- Qui 7/11: demos "Keynote" + playtest "show floor"; planejamento do build out.
- Ter 12/11: sem aula (professor fora; grupos se reúnem).
- Qui 14/11: leitura Shadows; exemplo Shadow Maps; Game Theory, Planning, and Value Functions; build out.
- Ter 19/11: escrever shaders interessantes (água, ambient occlusion, edge detection, GPU particles); OpenXR; Android; código de exemplo OpenXR + Android (https://github.com/15-466/15-466-f23-ndk-openxr); build out.
- Qui 21/11: The confusing state of cross-platform graphics APIs; configurar distribuição (itch.io?); build out.
- Ter 26/11: Bug hunting; Retrospective; planejamento de polish + presskit.
- Qui 28/11: sem aula (Thanksgiving).

Dezembro
- 3 e 5/12: sem aula (professor na SA2024; grupos trabalham em polish + presskit).
- Sex 6/12: Final Games Launch Party (UC Connan; setup 15-16h, convidados especiais 16-17h, público 17-20h).

As lições (materiais de leitura) ficam em https://15466.courses.cs.cmu.edu/lesson/<nome>, com nomes: timing, assets, meshes, hierarchy, materials, sound, text, collision, walkmesh, network, framebuffers, lighting, shadows. Esse domínio NÃO pôde ser aberto (a navegação foi negada/falhou), então o conteúdo das lições não foi coletado.

## Jogos pequenos (f24), com enunciado, tema técnico e prazos
Fonte de cada um: https://graphics.cs.cmu.edu/courses/15-466-f24/gameN.html. Cada jogo vale 3 pontos: 1 (plano, formulário Google) + 2 (entrega, formulário Google). Cada um parte de um fork de repositório base em https://github.com/15-466/15-466-f24-baseN.

| Jogo | Tema | Plano | Entrega |
|---|---|---|---|
| game1 | Sprite-Based Game | qui 29/8 | qui 5/9 |
| game2 | The Virtual World | sex 6/9 22h | qui 12/9 |
| game3 | Require Sound | sex 13/9 22h | qui 19/9 |
| game4 | Choice-Based Game | sex 20/9 22h | qui 26/9 |
| game5 | Walking Simulator (Walkmesh) | sex 27/9 22h | qui 3/10 |
| game6 | Multiplayer | sex 4/10 22h | qui 10/10 |

- game1, Sprite-Based Game (https://graphics.cs.cmu.edu/courses/15-466-f24/game1.html). Jogo novo sobre um sistema de display restrito, "PPU466", aproximadamente baseado na PPU do Nintendo Entertainment System. O desafio é projetar um asset pipeline que produza sprites e tilemaps compatíveis com as restrições do PPU466 (formato binário próprio ou helpers load_store_png.hpp; backgrounds são feitos de tiles). Proibido alterar o PPU ou usar outro método de desenho. Todos os tiles devem ser desenhados pelo aluno e processados com código próprio (não pode usar sequer os sprites do código base; violação dá 0 no código). Base: https://github.com/15-466/15-466-f24-base1 (NEST.md explica o código). Pede README.md preenchido e screenshot.png.
- game2, The Virtual World (https://graphics.cs.cmu.edu/courses/15-466-f24/game2.html). Primeiro jogo 3D; aquecimento no uso de Scene para carregar e gerir objetos 3D. Deve usar uma Scene com transformações animadas (automáticas ou controladas pelo jogador; hierarquia, como braço de robô, ou só a câmera). "Um globo de neve não é um jogo": precisa de objetivo. Não há física nem colisão fornecidas. Todos os assets devem ser criados pelo aluno; haverá tempo dentro e fora de aula para aprender modelagem em Blender. Base: https://github.com/15-466/15-466-f24-base2 (arquivos blender de exemplo fornecidos, mas não podem ir no jogo entregue).
- game3, Require Sound (https://graphics.cs.cmu.edu/courses/15-466-f24/game3.html). O código base adiciona um runtime de som ao do game2; o jogo deve "exigir som para ser jogado bem" (jogos de ritmo servem). Sem crédito para jogos do tipo "voe para achar a localização do som". Sons e demais assets feitos pelo aluno (gravar com app de memos de voz ou sintetizar com código). Base: https://github.com/15-466/15-466-f24-base3.
- game4, Choice-Based Game (https://graphics.cs.cmu.edu/courses/15-466-f24/game4.html). "Maior desafio até agora: usar bibliotecas sem código inicial". Jogo de escolhas (visual novel, choose-your-own-adventure ou ficção interativa) que molda texto com harfbuzz, renderiza glifos com freetype e desenha com OpenGL. Dura 2-5 minutos, mas o sistema de texto deve escalar para centenas ou milhares de linhas (renderizar cada linha em uma textura própria não serve; sugestões: runtime que gera linhas ao vivo ou pré-renderização de arquivos com posições de glifos e texturas). Se aparecer parsing de texto no engine, falta um asset pipeline. Haverá tempo de aula dedicado. Referências citadas: exemplo hello-harfbuzz-freetype do harfbuzz-tutorial e o tutorial do FreeType. Base: https://github.com/15-466/15-466-f24-base4 (inclui freetype-test.cpp).
- game5, Walking Simulator (https://graphics.cs.cmu.edu/courses/15-466-f24/game5.html). Jogo que navega uma Scene usando um WalkMesh (o avatar pode deslizar, flutuar, rolar etc., desde que restrito a uma variedade 2D de posições válidas). O desafio é terminar a implementação da classe WalkMesh e construir o jogo. Deve criar nova cena e novo walkmesh (ou modificar bastante phone-bank.blend, cujos assets não podem ser usados no jogo entregue). Base: https://github.com/15-466/15-466-f24-base5.
- game6, Multiplayer (https://graphics.cs.cmu.edu/courses/15-466-f24/game6.html). Jogo multiplayer com arquitetura cliente-servidor. O desafio é decidir que estado o servidor mantém e atualiza e como clientes e servidor se comunicam. Base com server.cpp, PlayMode.cpp e Connection.hpp/.cpp (pode reescrever, mantendo compatibilidade entre sistemas operacionais): https://github.com/15-466/15-466-f24-base6.

## Projeto final (f24)
Fonte: https://graphics.cs.cmu.edu/courses/15-466-f24/final.html

Equipes de 3-4 pessoas fazem um jogo a partir de uma ideia escolhida na "suggestion box" (formulário), partindo de um fork do base do game6 (ou qualquer outro base), para lançamento público no Launch Party de 6/12. Vale 20 pontos (5+5+5+5, mais 0 do lançamento).
- Seleção de ideias e formação de times (em aula, 10/10): rodada de eliminação (uma carta fica se qualquer pessoa votar "keep") e rodada de seleção (ideia com 3 ou 4 votos é feita por quem votou; mais votos vai para o fim da pilha; menos é eliminada). VR/AR: com pelo menos duas pessoas interessadas, o curso fornece hardware e ajuda extra.
- Planejamento (10/10): copiar um Google Docs de planejamento, preencher e compartilhar com a equipe docente; é revisado a cada checkpoint.
- Prototype (5 pts, até 29/10, antes da aula): demonstra a mecânica central; assets podem ser placeholders; precisa ser jogável porque há playtest em aula.
- Vertical Slice (5 pts, até 7/11): uma fase ou área inteira com assets quase finais. Em aula, "trade show": cada equipe faz um "keynote" roteirizado de 5 min com demo (sem slides, sem vídeo, um jogador e um narrador; página https://graphics.cs.cmu.edu/courses/15-466-f24/keynote.html), seguido de "show floor" de playtest; possível prêmio "Best of Show".
- Build Out (5 pts, até 26/11): terminar níveis e assets; quase só produção de assets; resultado é um jogo completo de ponta a ponta com assets, jogabilidade e som; as equipes trocam builds para caçar bugs.
- Polishing and Presskit (5 pts, até fim do dia 5/12): página web com screenshots, descrição e possivelmente vídeo; builds atualizados para MacOS, Windows e Linux; correção dos bugs achados pelos colegas.
- Launch Party (0 pt, 6/12): evento presencial no UC Connan.
- Jogos finais f24 (itch.io/github pages linkados na página inicial): Caught Red Panded, Seen, Bait, Potionality, Grandpa's Intergalactic Rest Stop, Hookline.

## Leituras, ferramentas e código base
Fonte: https://graphics.cs.cmu.edu/courses/15-466-f24/

- Sem livro-texto. Documentação listada: OpenGL Specifications (OpenGL 3.3 e GLSL 3.30), docs.GL, SDL Documentation, cppreference.com, "Advances In Real-Time Rendering" (notas de curso SIGGRAPH), Blender API Documentation.
- Ferramentas do asset pipeline: GIMP, Inkscape, Blender, Audacity, BeepBox, JFXR.
- Assets gratuitos: Kenney.nl, Poly Haven, FreePD, Incompetech, freesound, gameaudiogdc, Google Fonts.
- Bibliotecas citadas nos enunciados: SDL, OpenGL, harfbuzz, freetype. (Que SDL é usada vem da lista de documentação; não abri os repositórios base para confirmar o build system.)
- Repositórios base: https://github.com/15-466/15-466-f24-base1 até base6 (organização GitHub 15-466). Exemplo extra: https://github.com/15-466/15-466-f23-ndk-openxr.

## Diferenças em f25
Fonte: https://graphics.cs.cmu.edu/courses/15-466-f25/ (TR 14:00-15:50, Porter Hall 125B; TA Derek Wong; quatro jogos finais)
- Apenas cinco jogos pequenos: game1 Sprite-Based Game (entrega 2/9), game2 The Virtual World (9/9), game3 Require Sound (16/9), game4 Choice-Based Game (23/9), game5 Multiplayer (7/10; plano 25/9 às 14h). O game5 f25 acrescenta a restrição de não usar DrawLines para o gráfico (usar fonte e cena/malhas dos jogos anteriores); game6 não existe (404).
- Walk Mesh deixou de ser jogo pequeno: é só uma lição lida antes da aula de 25/11.
- Cronograma final: Prototype 28/10, Vertical Slice 6/11, Build Out 25/11, Polish + Presskit 4/12, Launch Party 5/12 (Tepper Simmons A, 1101A). Aulas de 25/9 a 2/10 canceladas (professor no Japão); inclui Ludum Dare #58 (+1 pt).
- Nota final igual (20 + 3N + 6). Mesmo texto de metas e pré-requisitos informais.
- URLs: https://graphics.cs.cmu.edu/courses/15-466-f25/game5.html e https://graphics.cs.cmu.edu/courses/15-466-f25/final.html.

## Diferenças em f26 (curso em andamento em 2026-11-26)
Fonte: https://graphics.cs.cmu.edu/courses/15-466-f26/ (TR 14:00-15:50, Wean Hall 6403; TA Johnny Zhang)
- Seis jogos pequenos: game1 Sprite-Based, game2 The Virtual World, game3 Require Sound, game4 Choice-Based, game5 Multiplayer, game6 Physics (entrega 6/10).
- game6 Physics (https://graphics.cs.cmu.edu/courses/15-466-f26/game6.html): jogo com múltiplos objetos dinâmicos em espaço contínuo, movendo-se em trajetórias não cinemáticas e interagindo para criar complexidade emergente; desafios: ajustar parâmetros indiretos e sensibilidade a perturbações (usar passo de atualização fixo). Crédito extra: +0,5 se determinístico entre plataformas e +0,5 se "rebobinável" (documentar no README como verificar).
- Cronograma inclui tópicos novos: Learning Synths e Learning Music (leitura prévia), Kinematics vs dynamics, "Floating point is deterministic", "looking back at final games"; WalkMesh vira lição de 24/11. Ludum Dare #60 (+1 pt). Final: Prototype 27/10, Vertical Slice 5/11, Build Out 24/11, Polish + Presskit 3/12, Launch Party 4/12 (hora e local a definir).
- Mesmo critério de nota.

## Não encontrado
- Lista formal de pré-requisitos (código de disciplina): a página do curso não traz; só o aviso de familiaridade com C++ e OpenGL 3.3+.
- Conteúdo das lições (15466.courses.cs.cmu.edu): domínio não abriu no navegador (navegação negada/falhou).
- Conteúdo dos repositórios base no GitHub (não abertos), formulários Google e documento de planejamento do projeto final.
- Syllabus no site do registrar da CMU (não consultado).
