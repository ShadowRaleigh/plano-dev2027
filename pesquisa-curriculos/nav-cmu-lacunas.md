# CMU: lacunas de 15-466 (lições) e do ETC / Building Virtual Worlds

Coletado em 2026-11-26/27. Complementa `nav-cmu-15466.md`, `nav-cmu-etc-handbook.md` e `cmu-etc.md` (não alterados). Registro apenas do que foi visto, com URL; capturas do Internet Archive trazem o carimbo de data (AAAAMMDDhhmmss). Nomes de cursos e termos no original.

---

# A. CMU 15-466: conteúdo das lições e dos repositórios base

## A.0 Estado das fontes

- O domínio das lições, https://15466.courses.cs.cmu.edu, recusa conexão de fora (WebFetch: ECONNREFUSED 128.2.40.12:443). As lições exigem login (Shibboleth) e o Archive guarda apenas a versão aberta.
- Lista de capturas do Archive (API CDX, https://web.archive.org/cdx/search/cdx?url=15466.courses.cs.cmu.edu/*): as 13 lições têm captura com status 200. Datas: timing 2022-10-23 02:20:36; assets, meshes, hierarchy, materials, sound, text, collision, walkmesh, network, lighting, shadows todas em 2022-10-23 02:21; framebuffers em 2023-08-27 09:25:26. Para walkmesh há também captura de 2024-10-03 07:53:05 (mesmo conjunto de seções da de 2022). Ou seja: o texto das lições lido aqui é da versão de **outono de 2022 (framebuffers: 2023)**, não necessariamente idêntica à de f24, mas o cronograma de f24 linka as mesmas 13 lições.
- Lições linkadas no cronograma de f24 (https://graphics.cs.cmu.edu/courses/15-466-f24/): timing, assets, meshes, hierarchy, materials, sound, text, collision, walkmesh, network, framebuffers, lighting, shadows. Não há links para slides no cronograma; só para as duas notas e para o repositório OpenXR.
- Limitação: de `timing` e `assets` li o início do texto (primeiros ~7000 caracteres de cada); das demais lições li **apenas a estrutura de títulos (h1 a h4)**, não o corpo. O que está abaixo reflete isso.
- Nenhum arquivo foi baixado. A organização GitHub foi lida pelas páginas web, sem clonar nem executar.

## A.1 Lições (URL no Archive; título original das seções)

URL padrão da captura: `https://web.archive.org/web/<data>/https://15466.courses.cs.cmu.edu/lesson/<nome>`.

### timing (2022-10-23)
https://web.archive.org/web/20221023022036/https://15466.courses.cs.cmu.edu/lesson/timing
Texto lido (início). Todo jogo tem três tarefas: receber entrada, atualizar no tempo, exibir saída. Estrutura em C++ de `Game` com `Game()`, `~Game()`, `handle_input`, `update(float elapsed_time)` e `draw()`. O "main loop" é construído em tentativas didáticas: "The Inferno" (laço que roda o mais rápido possível, ruim para notebook e celular); "The Black Hole" (com `vsync_and_swap()`); explicação de framebuffer, vertical blanking, vsync, double-buffering e tearing; pergunta sobre por que, com vsync em 60 Hz, só se veem 60, 30, 20, 15 fps. O texto avisa que vsync nem sempre está disponível (o restante, sobre passo de tempo, não foi lido). O texto tem perguntas e exercícios de programação em destaque amarelo discutidos em aula; o aluno lê antes ("Please read and seek to understand...").

### assets, partes 1 e 2 (2022-10-23)
https://web.archive.org/web/20221023022110/https://15466.courses.cs.cmu.edu/lesson/assets
Texto lido (início). Define "asset" (qualquer dado usado no jogo: imagens, sons, modelos 3D, shaders, níveis, diálogo, scripts) e "asset pipeline" (o código que constrói os assets distribuídos). Ideia central: separação de preocupações entre autoria/processamento (pode ser "hack-y, slow, computer-specific") e uso em runtime (formato e código rápidos, simples e multiplataforma); quatro cenários de exemplo (conversor de aseprite, rotação de tiles para fliperama, densidade em modelo 3D, lightmaps). Perguntas sobre endianness, formatos de áudio em Android/iOS e formatos de textura comprimida; observa que o curso usa OpenGL 3.3. Filosofia "stupid code" ("Don't make it harder to fix by over-designing"). Receita de projeto de pipeline "de fora para dentro": Runtime Code, Authoring Tool(s), Runtime Format, Loading Code, Processing Scripts. Seções de funções úteis: Locating Assets with data_path; Reading Assets with `read_chunk<T>` (Thinking in Chunks; More vectors, Fewer Problems); Loading Assets Early with `Load<T>` (aside sobre ordem de inicialização de globais); conclusão "Save your [asset pipeline's] work" e "Check Out the Sprite Pipeline in base1".

### meshes (2022-10-23)
https://web.archive.org/web/20221023022110/https://15466.courses.cs.cmu.edu/lesson/meshes
Só títulos: A Note About OpenGL "Objects"; On-GPU Mesh Representation (Vertex Fetch; Shader Types vs Attribute Stream Types; Drawing Out-Of-Order); Primitive Assembly (Disconnected Triangles; Triangles with a Common Point; Triangles with Two Common Points); Our Mesh Data Format; Conclusion.

### hierarchy (2022-10-23)
https://web.archive.org/web/20221023022110/https://15466.courses.cs.cmu.edu/lesson/hierarchy
Só títulos: A Transformation Hierarchy (Transforms and Parents; Everyone Gets A Transform; Concern: DAG Cycles; Concern: Inefficiency; A Note on Memory; Drawables Represent Pipelines). Corresponde ao cronograma "Scene Graphs".

### materials (2022-10-23)
https://web.archive.org/web/20221023022110/https://15466.courses.cs.cmu.edu/lesson/materials
Só títulos: Experimentation (The Most Beautiful Shader; The Weirdest Shader); Conclusion.

### sound (2022-10-23)
https://web.archive.org/web/20221023022110/https://15466.courses.cs.cmu.edu/lesson/sound
Só títulos: Sound + Music; Learn About Sound; Learn About Music (duas partes, vistas em dois dias de aula segundo o cronograma f24).

### text (2022-10-23)
https://web.archive.org/web/20221023022110/https://15466.courses.cs.cmu.edu/lesson/text
Só títulos: Text Encodings (UTF-32, UTF-16, UTF-8); Shaping and Rendering (Code Points to Glyphs: ligatures, kerning; Glyphs to Pixels: anti-aliasing, hinting, sub-pixel anti-aliasing, cor); Text In Games (Pre-Rendered Text: Move Complexity to the Asset Pipeline; Bitmap Fonts: Pre-Rendered Glyphs; Implicit-Function Text); Conclusion.

### collision (2022-10-23)
https://web.archive.org/web/20221023022109/https://15466.courses.cs.cmu.edu/lesson/collision
Só títulos: Early Out (Simple Checks First; The Broad Phase; A Shout-Out to Grids); Temporal Broad Phase; Mathematical Ideas (Convexity; Minkowski Sum; Separating Axis; Continuous Collision Detection; Voronoi Regions; Signed Distance Fields); Valid Spaces. Figuras SVG no Archive: boxes-world, continuous-collision, convex, minkowski, separating-axis.

### walkmesh (2022-10-23 e 2024-10-03)
https://web.archive.org/web/20241003075305/https://15466.courses.cs.cmu.edu/lesson/walkmesh
Só títulos (idênticos nos dois anos): Walk Meshes; The Mesh; Points on the Mesh; Starting Out; Walking on a Triangle; Walking over an Edge; Putting It All Together; Bonus Idea: Navigation Meshes.

### network (2022-10-23)
https://web.archive.org/web/20221023022110/https://15466.courses.cs.cmu.edu/lesson/network
Só títulos: Networking; But First, Why?; From Single-Process to Client-Server; What Might Go Wrong? (The Server is running a Tight Loop; Lag; Stutter, com nota sobre LANs); Revised Code.

### framebuffers (2023-08-27)
https://web.archive.org/web/20230827092526/https://15466.courses.cs.cmu.edu/lesson/framebuffers
Só títulos: Framebuffers, Offscreen Rendering, and Post-Processing; Framebuffer Objects (Small Notes); An Example: HDR Rendering; Final Remarks. Casa com o repositório de exemplo 15-466-framebuffer (A.3).

### lighting (2022-10-23)
https://web.archive.org/web/20221023022110/https://15466.courses.cs.cmu.edu/lesson/lighting
Só títulos: Light is Additive; Multi-pass: slow and old; Forward Rendering; Deferred Rendering; Going Further; Conclusion. Casa com 15-466-lighting (A.3).

### shadows (2022-10-23)
https://web.archive.org/web/20221023022110/https://15466.courses.cs.cmu.edu/lesson/shadows
Só títulos: Blob Shadows; Contact Shadows; Cast Shadows (Stencil-Buffer Shadows; Shadow-Map Shadows); Conclusion. Casa com 15-466-shadows (A.3).

## A.2 Notas de aula linkadas no cronograma f24 (lidas direto, abrem no navegador)

- "Writing Stupid Code", https://graphics.cs.cmu.edu/courses/15-466-f24/notes/stupid-code.html (aula de 29/8, C++ warm-up). Princípios: Locality (tudo num lugar), Paranoia (checar tudo; `assert()` vale mais que comentário), Laziness (só o necessário; reescrever depois), minimizar dependências de bibliotecas e de ferramentas de build. Técnicas de C++ mostradas: escopos `{ }` como unidade de funcionalidade e com RAII (exemplo de wrappers de OpenGL, como `UseProgram` e `BindTexture`, e `GLTexture` com destrutor), lambdas locais (exemplo de fade e de `std::sort` com comparador), structs anônimas e inicializadores, variáveis `static` com lambda de inicialização, tipos (inteiros sem sinal e de tamanho fixo `uint32_t`, `const`, `constexpr`, uso moderado de `auto`, smart pointers, parâmetros de saída por ponteiro), e a regra "nunca escreva um assert que deva falhar" (assert para erro de programação; erro de dados lança `std::runtime_error`). O texto lido foi cortado em 9000 caracteres; o fim da nota (além do tópico assert) não foi lido.
- "Choices" (notas de aula de 19/9, "Linear logic"), https://graphics.cs.cmu.edu/courses/15-466-f24/notes/choices.txt. Mostra que uma máquina de estados explode para jogos de escolha (exemplo de 2 chaves e 3 salas: 4 x 2 x 2 = 16 estados) e propõe lógica linear como formalismo: recursos (in-start, have-red-key...) e regras que consomem e produzem recursos (exemplo de regras `walk-west-1`, `take-key-1`, `exit`), mais poderosa que máquina de estados por poder representar espaços de estado infinitos. Indica a tese de Chris Martens como leitura. Ideias de projeto: manter uma máquina de estados geral junto, associar palavras às transições, pensar no laço principal que descreve o estado. Relaciona-se ao game4 (Choice-Based Game).

## A.3 Repositórios públicos da organização github.com/15-466

Fonte: https://github.com/15-466 (63 repositórios; lidos os 10 mais recentes mostrados e os 6 populares).

Repositórios listados: nest-libs; 15-466-f26-intro ("Intro screen for GP'26 games"); 15-466-shadows; 15-466-lighting; 15-466-framebuffer; 15-466-f26-base1 a base6; arquivados f23-base1, f19-base6 ("Post-Skeletal"), f20-base0 e f21-base0 e f19-base0 ("Not Pong"). Existem bases de anos anteriores; não abri f19 a f23 além dos nomes.

### Bases do f24 (base1 a base6)
URLs: https://github.com/15-466/15-466-f24-base1 até https://github.com/15-466/15-466-f24-base6. Todos arquivados em 2025-08-22 (somente leitura); commits: base1 67, base2 70, base3 64, base4 64, base5 68, base6 78; forks 18 a 21.
**Os README de todas as bases são modelos em branco** ("TODO: your game's title", "TODO: your name", seções Design, How To Play, Sources etc., mais "built with NEST" apontando para NEST.md). Não ensinam nada por si; o que cada base traz vem dos nomes de arquivo e do NEST.md. Por base (arquivos novos em relação à anterior; interpretação baseada em nome de arquivo, marcada como inferência):
- base1 (Sprite-Based): `PPU466.cpp/hpp`, `PlayMode`, `Mode`, `Load`, `load_save_png`, `read_write_chunk.hpp`, `data_path`, `GL`, `gl_compile_program`, `gl_errors.hpp`, `glcorearb.h`, `make-GL.py`, `Maekfile.js`, `NEST.md`, workflow do GitHub Actions. O NEST.md descreve `PlayMode` como "A basic PPU demonstration".
- base2 (Virtual World): acrescenta `Scene`, `Mesh`, programas de shader `ColorProgram`, `ColorTextureProgram`, `LitColorTextureProgram`, `ShowMeshesProgram`, `ShowSceneProgram`, modos de visualização `ShowMeshesMode` e `ShowSceneMode` com executáveis `show-meshes` e `show-scene`, `DrawLines`, `PathFont` (fonte vetorial gerada de SVG por `make-PathFont-font.py`), pastas `scenes/` e `dist/`.
- base3 (Sound): acrescenta `Sound.cpp/hpp`, `load_wav`, `load_opus`.
- base4 (Choice-Based): acrescenta `freetype-test.cpp` (exemplo de uso do FreeType; HarfBuzz é citado no enunciado do game4 e empacotado em nest-libs).
- base5 (WalkMesh): acrescenta `WalkMesh.cpp/hpp`.
- base6 (Multiplayer): acrescenta `Connection.cpp/hpp`, `client.cpp`, `server.cpp`, `Game.cpp/hpp`, `hex_dump.cpp/hpp`.

### NEST.md (framework do código base)
https://raw.githubusercontent.com/15-466/15-466-f24-base1/main/NEST.md
- Biblioteca de suporte do código base; objetivo: componentes fáceis de reconfigurar ou remover.
- Gráficos: OpenGL 3.3, com protótipos próprios em `GL.hpp/.cpp` (gerados por `make-GL.py` a partir de `glcorearb.h`) para evitar a poluição de namespace do header do SDL; no Windows tratam o carregamento de ponteiros de função. SDL é implícito (a página cita o header de OpenGL do SDL como o que se evita); o nest-libs confirma SDL3.
- Build: **Maek**, um único `Maekfile.js` executado com Node.js (`node Maekfile.js`; flags `-j1`, `-q`, `-v`); compiladores: g++ no Linux, clang++ no macOS, Visual Studio Community 2022 (x64 Native Tools) no Windows. Dependências pré-compiladas vêm de releases de `nest-libs` (v0.13 linkada), extraídas numa pasta irmã do jogo.
- Código "editável": `main.cpp` (janela, laço principal, Mode inicial), `PlayMode`, `Maekfile.js`. Código "útil": `PPU466`, `read_write_chunk.hpp` (leitura de formatos binários em chunks), `Load<T>` (declarar assets em escopo global e adiar o carregamento até existir contexto OpenGL), `Mode` (classe base que recebe eventos e desenha), `gl_compile_program`, `load_save_png`, `GL_ERRORS()`. Workflow `.github/workflows/build-workflow.yml` compila a cada push e empacota binários em releases; o texto recomenda usar o Actions só como verificação multiplataforma.

### nest-libs
https://github.com/15-466/nest-libs ("Pre-compiled library package for game development"). Pacotes: SDL3, glm, libpng (estática), zlib, libogg, libopus, opusfile, libopusenc, opus-tools (só referência), freetype, harfbuzz; alvos Linux, Windows (Visual Studio 2026) e macOS; libjpeg-turbo aparece como possibilidade futura. Esta é a lista de bibliotecas de fato (versão atual do README, que menciona 2026; o f24 usava a v0.13 do NEST.md).

### Exemplos de aula (repositórios separados)
- 15-466-shadows, https://github.com/15-466/15-466-shadows (88 commits): shadow map de um spotlight em duas passadas (`ShadowMapDemoMode.draw`: primeiro profundidade do ponto de vista da luz, depois render principal), filtragem PCF de 4 amostras, parâmetros de resolução e bias; limites declarados: um mapa e só spot lights (sugere atlas, cube maps, cascaded shadow maps). Arquivos: `DepthOnlyProgram`, `ShadowedColorTextureProgram`, `gl_check_fb.hpp`.
- 15-466-lighting, https://github.com/15-466/15-466-lighting (15 commits): "Lighting Demo" que compara multi-pass (uma passada por luz, somadas), forward (uma passada com laço sobre luzes) e deferred (buffers fora da tela e uma passada por luz lendo-os), em `DemoLightingMultipassMode`, `DemoLightingForwardMode`, `DemoLightingDeferredMode`; também `MenuMode`, `DrawSprites`, `pack-sprites.cpp`, `LightMeshes`.
- 15-466-framebuffer, https://github.com/15-466/15-466-framebuffer (90 commits): "Offscreen Rendering / Framebuffer Example": render HDR linear em buffer de ponto flutuante de 16 bits por canal, blur separável (bloom, `BlurXProgram`/`BlurYProgram`, `bloom_kernel`, `KERNEL_RADIUS`) simulando espalhamento no olho, e tone mapping (`ToneMapProgram`); shader `LitGlowColorTextureProgram` para faróis e lanternas; `Framebuffers.cpp` com `realloc`; triângulo em tela cheia sem atributos; sugestões de exercício (curva de tone mapping, bloom em meia resolução, `TEXTURE_RECTANGLE`).
- Exemplo OpenXR + Android do cronograma f24: https://github.com/15-466/15-466-f23-ndk-openxr (só o nome; não aberto).

## A.4 Ligação entre lição, jogo pequeno e tema técnico (f24, por união do cronograma e das fontes acima)

| Jogo | Lição(ões) | Técnica e biblioteca |
|---|---|---|
| game1 sprites | timing, assets | laço principal com vsync, asset pipeline, PPU466, PNG, chunks binários |
| game2 mundo virtual | meshes, hierarchy, materials | malhas e atributos na GPU, grafo de transformações, Scene, shaders, Blender |
| game3 som | sound | `Sound`, WAV e Opus (opusfile) |
| game4 escolhas | text, notas choices | FreeType, HarfBuzz, pipeline de texto, lógica linear |
| game5 walk mesh | collision, walkmesh | colisão, `WalkMesh`, triângulos e arestas |
| game6 multiplayer | network | cliente-servidor, `Connection`, lag e stutter |
| projeto final | framebuffers, lighting, shadows | FBO e HDR, forward vs deferred, shadow maps |

## A.5 Não encontrado (seção A)

- Corpo de 11 das 13 lições (só títulos): o Archive abriu, mas não li o texto completo por restrição de tempo, não por indisponibilidade. A leitura completa é possível nas URLs acima.
- Slides de aula: o cronograma de f24 não linka nenhum. Não encontrados.
- Capturas do Archive para anos além de 2022/2023/2024 do domínio das lições: a CDX só mostra as listadas.
- README com conteúdo de jogo: os das bases são modelos vazios; as bases anteriores f19 a f23 não foram abertas.
- Arquivos-fonte (`.cpp`) das bases: não lidos (a leitura via web trouxe só a lista de arquivos).

---

# B. CMU ETC: Building Virtual Worlds (53-831) e o semestre de imersão

## B.0 Estado das fontes

- www7.etc.cmu.edu continua retornando HTTP 500 (confirmado de novo: /learn/curriculum/improvisational-acting, /blog/visual-story e visualstory.etc.cmu.edu/?p=11).
- wiki.etc.cmu.edu recusou conexão (ECONNREFUSED); a versão do Archive existe (abaixo) mas só tem um stub.
- O Archive (CDX) ficou "Temporarily Offline" (503) por um período na sessão, depois voltou; as capturas abaixo foram lidas na volta.
- Busca por syllabus de BVW e de ETC Fundamentals em fonte oficial pública: **não encontrado** (ver B.6). Não há syllabus público de BVW; a wiki pública não tem conteúdo e o resto é restrito (Canvas e wiki interna).

## B.1 Fontes oficiais ou institucionais (CMU/ETC) sobre BVW

1. **Artigo de Randy Pausch e Don Marinelli, "Carnegie Mellon's Entertainment Technology Center: Combining the Left and Right Brain", Communications of the ACM, v. 50, n. 7, julho de 2007, p. 50-57.** Lido em PDF (cópia espelhada em https://math.vu.nl/~eliens/create/local/science/p50-pausch.pdf; o PDF foi trazido pela ferramenta WebFetch e o texto extraído com pdftotext; conteúdo tratado como dado). É a melhor fonte primária: os autores são os fundadores. Dados sobre BVW:
   - Primeira oferta na primavera de 1998, quando Pausch voltou da licença no Disney Imagineering Virtual Reality Studio e quis reproduzir aquela cultura no meio acadêmico. Curso de ~40 horas por semana no primeiro semestre.
   - Equipes de **4 alunos**, cada um com uma habilidade específica (texture map painter, 3D modeler, programmer, sound expert). A equipe tem **14 dias** para criar um mundo interativo de realidade virtual com capacete (head-mounted display). Em seguida as equipes são **reembaralhadas** e o processo se repete, num total de **5 rodadas**. Os melhores trabalhos são apresentados ao vivo no fim do semestre para ~500 pessoas.
   - Justificativa: com cinco projetos o aluno "está livre para falhar"; um projeto fracassado custa duas semanas, não um semestre; equipes que se desfazem antes de cansarem umas das outras. BVW (ou outro mecanismo de projetos curtos no primeiro semestre) deve preceder as equipes de semestre inteiro.
   - Críticas: dos professores ao fim da primeira semana (meio) e de novo após o término; uma ou duas pessoas na crítica, não painel grande. Crítica inicial no curso de projetos: apresentação curta sem perguntas, depois docentes visitam as equipes individualmente na sala de projeto, sem combinar entre si. O feedback é informal e não afeta nota, mas o producer da equipe precisa tomar notas extensas.
   - Ferramentas: de 1997 a 2003 o sistema Alice (programação em Python, objetos 3D em 3D Studio Max e/ou Maya); em 2003 mudou para o toolkit Panda3D (Python/C++, projeto do ETC com o Walt Disney Virtual Reality Studio). O curso era todo em HMD e depois se expandiu para Jam-O-Drum, o robô Quasi, o sistema Playmotion (parede projetada que detecta sombras), o cão robô Sony AIBO e o DiamondTouch (Mitsubishi Electric Research Laboratories, toque para quatro usuários). Plataformas incomuns forçam o aluno a pensar como designer.
   - Regras: única restrição de conteúdo, "no shooting, violence, or pornography". Poucas aulas expositivas; o tempo vai para reuniões de grupo, revisão de trabalho e crítica. **Sem livro**; o material de apoio é o handout "Tips for Working in Groups" de Pausch.
   - Soft Opening: duas semanas antes das entregas finais dos projetos (esse trecho se refere ao curso de projeto de semestre; o artigo fala do "final projects"), docentes visitam cada projeto, jogam o artefato e mandam por e-mail um "se eu tivesse que dar nota hoje" com lista de melhorias.
   - Nota dos cursos de projeto (não do BVW): produto 50% e processo 50%; produto avaliado pelo corpo docente após revisão de meio e de fim de semestre; processo individual por reuniões com o docente em 1/3, 2/3 e fim. Todos os membros da equipe têm a mesma nota de produto. O artigo **não** dá a divisão de nota do BVW em si.
   - Semestre 1 do ETC (2007): BVW; Improvisational Acting ("Improv"); The Visual Story; Fundamentals of Entertainment Technology. Improv, dada por Brenda Harger, é "provavelmente o curso mais importante" para trabalho em equipe; é avaliado **somente por presença**; foco em servir a narrativa e a dupla ("yes, and") em vez de si. The Visual Story, de Ralph Vituccio, é um "film school" destilado, com ênfase em montar planos em mídia linear e interativa, avaliado por projetos de áudio/vídeo lineares e não lineares em equipe. Fundamentals of Entertainment Technology é "um curso de visão geral bastante tradicional". Viagens de uma semana e passeios de imersão (nota: ungraded response). Turma de 50 alunos.
   - Curso de design de jogos como eletiva do semestre 2, então dado por Jesse Schell (jogos de cartas e tabuleiro).
2. **Página do ETC sobre BVW**, Archive 2024-03-31 11:45:09: https://web.archive.org/web/20240331114509id_/https://www.etc.cmu.edu/learn/curriculum/building-virtual-worlds/. Texto: "Create a new world in just two weeks"; pioneirado por Randy Pausch; parte do semestre de imersão; pequenas equipes têm duas semanas para criar um mundo virtual, com grupos e metas novos a cada rodada; termina num festival público para centenas de espectadores. Sem syllabus.
3. **Wiki pública do ETC**, Archive 2024-03-02 06:35:33: https://web.archive.org/web/20240302063533/https://wiki.etc.cmu.edu/index.php/BVW. Contém só: curso 53-831; links para as matérias da CMU de 2007 e 2011, a página do ETC, a página CMUCourseFind e uma FAQ (a FAQ não foi aberta).
4. **Página de Dave Culyba**, https://etc.cmu.edu/index.php/about/our-people/faculty-staff/dave-culyba (acessada em 2026-11-26): Associate Teaching Professor e Director of Curriculum, no ETC desde 2013; descreve BVW como curso de projeto em que equipes interdisciplinares prototipam rapidamente mundos virtuais imersivos, obrigatório no primeiro semestre do mestrado. Sem rodadas nem temas.
5. **Notícia da CMU de 2020** sobre BVW como "signature course" (Culyba, Eberly Center, CollaborativeU, ConflictU), https://www.cmu.edu/news/stories/archives/2020/august/signature-course-building-virtual-worlds.html (já resumida em `nav-cmu-etc-handbook.md`; a versão do site do ETC está arquivada em 2025-06-16).
6. **Matérias da CMU de 2007 e 2011** (Pausch/Schell; Schell e Mk Haley), já resumidas em `nav-cmu-etc-handbook.md`.
7. **Palestra de Jesse Schell, "Lessons Learned from a Thousand Virtual Worlds", GDC VRDC 2017**, https://gdcvault.com/play/1024533/Lessons-Learned-from-a-Thousand (só a descrição da página lida): lições de observar, orientar e experimentar mundos de VR experimentais criados por alunos, cobrindo prototipagem, neurologia e showmanship; diz que Schell leciona BVW há mais de uma década e que os alunos criaram mais de 1.000 mundos. O corpo da palestra não é público na página.
8. **Schell e Klug, "Building Virtual Worlds: Carrying on the Legacy of Randy Pausch's 'Head Fake'", IEEE Computer Graphics and Applications, v. 33, n. 3, 2013, p. 12-15 (DOI 10.1109/MCG.2013.42)**: o resumo (via https://ris.uni-paderborn.de/record/21807 e resultado de busca) fala em colaboração interdisciplinar e em avaliação por pares cuidadosa. **Texto integral não lido** (sem acesso ao IEEE Xplore); isto é o material mais provável para a mecânica da avaliação por pares.
9. **Handout "Tips for Working in a Group", Randy Pausch (BVW, primavera de 1998)**, https://www.cs.cmu.edu/~pausch/Randy/tipoForGroups.html: dicas (apresentações, terreno comum, reunião em sala quieta e com comida, deixar todos falarem, "praise first", registrar por escrito responsáveis e prazos, resolver conflito com pausa, formular sugestões como pergunta). Regra de e-mail: sempre copiar todo o grupo e o instrutor ("should never be violated"). Não traz tamanho de equipe, papéis nem nota.
10. **Projeto ETC "BVW Infrastructure", outono de 2005**, https://etc.cmu.edu/our-work/projects/finder/bvw-infrastructure: projeto de equipe para melhorar a infraestrutura de BVW da turma seguinte; não lista plataformas nem rodadas.
11. Imagem com legenda "Jesse Schell closes out a 2008 BVW showcase" numa matéria do ETC (https://www.etc.cmu.edu/blog/fall-festival-2018, legenda de um item de 2026-05-05 sobre Jesse Schell; o corpo dessa matéria não foi lido).

## B.2 Resumo oficial de formato do BVW (o que as fontes oficiais afirmam)

| Item | Valor | Fonte |
|---|---|---|
| Número | 53-831 | wiki do ETC (Archive 2024-03-02) |
| Rodadas | 5 (2007), cada uma com 14 dias; "new groups and goals for each round" | CACM 2007; página do ETC 2024 |
| Equipe | 4 alunos, cada um com uma habilidade (pintor de texturas, modelador 3D, programador, som); reembaralhadas a cada rodada | CACM 2007 |
| Plataformas | HMD no início; depois Jam-O-Drum, Quasi, Playmotion, AIBO, DiamondTouch | CACM 2007 |
| Regras | sem tiro, violência e pornografia; sem livro; poucas aulas | CACM 2007 |
| Crítica | meio da rodada e após término; 1 a 2 docentes | CACM 2007 |
| Ferramentas | Alice (até 2003), Panda3D (2003 em diante) | CACM 2007 |
| Encerramento | show/festival público; ~500 pessoas (2006); hoje chamado "Fall Festival" | CACM 2007; CMU 2007; ETC 2024 |
| Peer evaluation | existe; mecânica não vista em fonte aberta (Schell e Klug 2013 é o artigo que a descreve) | resumo do artigo |
| Temas por rodada | **não encontrado** | |
| Peso da nota de BVW | **não encontrado** | |

Observação: esses dados são de 2007 (CACM) e mudaram com os anos; as páginas atuais só confirmam "duas semanas" e "novos grupos e metas a cada rodada".

## B.3 Relatos de alunos e fontes secundárias (NÃO oficiais)

- Relatório da disciplina CS3216 da NUS, https://www.comp.nus.edu.sg/~bleong/teaching/cs3216-report.pdf (lido em PDF): descreve, de segunda mão e a partir da Last Lecture, que BVW tinha cinco projetos de duas semanas, equipes de quatro embaralhadas, regra de conteúdo sem violência nem pornografia, e que os 50 alunos do primeiro curso vieram de todos os departamentos. Também diz que BVW ensinava "short computer animation clips", o que contradiz o CACM (mundos de VR); tratar com cautela.
- Última aula de Pausch (transcrição), https://www.cs.cmu.edu/~pausch/Randy/pauschlastlecturetranscript.pdf: já citada em `cmu-etc.md`; avaliação por pares (3 colegas por projeto x 5 projetos).
- Portfólios de ex-alunos (já em `nav-cmu-etc-handbook.md`): https://arseniyklishin.com/building-virtual-worlds-bvw/ e https://www.brendanvalley.com/bvw.
- Resultado de busca (Archive/ETC): uma página do ETC mencionou "Round 4" do BVW do outono de 2018, o que confirma que as rodadas são numeradas (não aberta).

## B.4 Syllabus de Visual Story (53-608), fonte oficial hospedada pelo ETC

**Fall 2014**, PDF "Fall14_VS-Syllabus_2014.pdf", linkado na página https://web.archive.org/web/20150220045055/http://visualstory.etc.cmu.edu:80/?page_id=11 (captura de 2015-02-20; página "Syllabus | The Visual Story"). O PDF de origem foi lido por WebFetch em http://visualstory.etc.cmu.edu/wp-content/uploads/2010/09/Fall14_VS-Syllabus_2014.pdf (arquivo trazido pela ferramenta e texto extraído com pdftotext; metadados do PDF: "The Visual Story, Fall 2009" criado em 2014-09-02 com Word 2010). Um pedido para baixar com curl a captura do Archive foi negado pelo sistema de permissões e não foi repetido por outra via.

- Aulas: quartas e sextas, 9:30 a 11:30; título "The Art and Science of Filmmaking"; docentes Ralph Vituccio e John Dessler; código 53-608.
- Objetivo: controlar a estrutura visual para que as imagens digam o que se quer; "não é sobre tirar fotos, fazer filmes nem jogos". Conduzido por aulas, leituras, exibições, discussões, escrita e produção.
- Equipes: escrevem, produzem, filmam e editam; equipes atribuídas na primeira semana e fixas durante o semestre.
- Avaliação de processo: processo da equipe e do indivíduo, autoavaliação e avaliação dos colegas (esforço, participação, cooperação, acessibilidade, comunicação) contra o "free-rider".
- Cronograma (quartas e sextas, de 27/8 a 5/12): composição, câmera, estrutura visual I e II, espaço, edição, módulo "Adventure", Retrofit com logo animado, diretores e paperwork, oficinas (câmera, edição, green screen, direção de atores, iluminação, After Effects, som), análise de jogo, "Non-Linear Interactive Story" (NLIS), curva de interesse e história, "Performing Illusions", vídeo final, quiz em 5/12. Há aulas marcadas "BVW" na semana de Thanksgiving.
- Trabalhos: #1 individual, exercício de composição (regra dos terços, linhas, padrões, formas, preenchimento do quadro, quadro dentro do quadro); #2 individual, espaço visual (profundo, plano, limitado, ambíguo); #3 equipe, Retrofit (refazer uma cena plano a plano, sem áudio original, com script/shot list, storyboards e planta baixa); #4 individual, PPT de 10 slides analisando as componentes visuais de um jogo ou filme de animação (contraste e afinidade, espaço, linha, forma, movimento); #5 equipe, Nonlinear Interactive Storytelling (história completa entregue em pelo menos duas plataformas ou métodos, uma delas vídeo ou animação de 30 segundos ou mais; entregas: pitch de duas ideias em 8/10, storyboard em 15/10, rough em 24/10, final em 31/10; testes na sala RPIS "como no BVW"); #6 equipe, vídeo final de 3 a 4 minutos sem diálogo, a partir de uma de nove tramas (Trickster, Rivalry, Love, Quest, Rescue, Contest, Change, Adultery, The Riddle).
- Leituras sugeridas: The Filmmaker's Eye (Gustavo Mercado); Cinematic Storytelling (Jennifer Van Sijll, grafado "Sijill" no documento); The Visual Story (Bruce Block); The Art of Watching Film (Joseph M. Boggs e Dennis W. Petrie).
- Nota: presença e atenção 10%; a lista de pesos de trabalhos no PDF soma 5% composição, 15% retrofit, 20% 24 hour film festival, 20% non-linear interactive, 20% animation, 20% music video (esta lista de pesos parece de outra versão do curso, pois os trabalhos descritos acima são diferentes; os dois blocos coexistem no PDF e **não se reconciliam**). Escala: A+ 98 a 100; A 92 a 97; A- 90 a 91; B+ 87 a 89; B 82 a 86; B- 80 a 81; C+ 77 a 79; C 72 a 76; R 0 a 71.
- Pré-requisitos: não listados.

Outras páginas oficiais sobre Visual Story:
- https://web.archive.org/web/20250101223402/https://www.etc.cmu.edu/learn/curriculum/a-filmmaking-class-for-non-filmmakers/ (captura de 2025-01-01): "a film making class for non-film makers"; curso semestral dado ao mesmo tempo que BVW; equipes escrevem, produzem, filmam e editam vários trabalhos; ensina pensar visual e auditivamente, mise-en-scène, cobertura de continuidade clássica, transmedia e teoria de montagem temporal e espacial.
- https://etc.cmu.edu/about/news-events/visual-story (publicada em 2024-11-20): abertura com história e técnica do cinema; depois exercícios; mais tarde equipes de projetos narrativos (animações imersivas, jogos com filmagem); autorretrato inicial; sessões de crítica com equipes de crítica e docentes; ênfase em pré-produção. Vituccio (~25 anos no curso) segue para o programa Film & Visual Media da CMU; John Dessler passa a conduzir sozinho no ano seguinte.

(Lista de nomes de alunos e de TAs que existe em páginas arquivadas de visualstory.etc.cmu.edu não foi registrada.)

## B.5 Improvisational Acting (53-711) e ETC Fundamentals (53-700)

- **Improvisational Acting**, página oficial do ETC, Archive 2025-05-20 23:42:07: https://web.archive.org/web/20250520234207/https://www.etc.cmu.edu/learn/curriculum/improvisational-acting/. "Think fast!": a "special sauce" do ETC; dada em paralelo ao BVW; promove formação de equipe, espontaneidade, foco e escuta; resolver problemas na hora, construir do nada, vencer inibições ao se comunicar em público. Docente: Brenda (Bakker) Harger (indicada também pelo CACM 2007: avaliação só por presença; essa regra de 2007 não é confirmada para hoje). Syllabus: **não encontrado**.
- **ETC Fundamentals / Fundamentals of the ETC (53-700)**: descrição curta do site atual (já em `nav-cmu-etc-handbook.md`); uma página do handbook 2025 (www7, fora do ar; vista só como snippet de busca) atribui o curso aos professores Drew Davidson e Mike Christel e diz que gira em torno de liderança, trabalho em equipe, inovação e impacto social positivo; **snippet não verificado, página não aberta**. CACM 2007 o chama de "overview course" tradicional. Syllabus: **não encontrado**. Os sites de curso do ETC dizem que syllabus e semanas ficam no Canvas (restrito).

## B.6 Não encontrado (seção B)

- Syllabus de BVW (53-831): cronograma, temas por rodada, divisão de nota, pesos. Motivo: o ETC não publica; wiki pública é só um stub; material restrito a Canvas e à wiki interna (https://help.etc.cmu.edu/).
- Mecânica da avaliação por pares do BVW (Schell e Klug 2013): texto integral não acessado.
- Tamanho de equipe e papéis do BVW atual: só o dado de 2007 (4 alunos, papéis de textura, modelagem 3D, programação, som). Páginas atuais falam em "small teams".
- Temas de cada rodada: nenhuma fonte oficial; só relatos de aluno (plataforma e restrição).
- Syllabus de ETC Fundamentals (53-700) e de Improvisational Acting (53-711).
- Visual Story: syllabus do Fall 2014 é o único achado; syllabi mais recentes (o resultado de busca cita um de 2021) não abriram.
- Handbook 2025/2026 e www7.etc.cmu.edu: fora do ar (HTTP 500).

## B.7 PDFs pendentes

Nenhum PDF ficou impossível de ler. PDFs lidos nesta sessão, todos extraídos como texto numa pasta temporária local da sessão de coleta (fora do repositório):
- https://math.vu.nl/~eliens/create/local/science/p50-pausch.pdf (CACM 2007)
- https://www.comp.nus.edu.sg/~bleong/teaching/cs3216-report.pdf (NUS, secundário)
- http://visualstory.etc.cmu.edu/wp-content/uploads/2010/09/Fall14_VS-Syllabus_2014.pdf (Visual Story 2014)
- https://www.ics.uci.edu/~wscacchi/GameLab/BuildingVW-SoCalVR-12July15.pdf (UCI, sobre mundos virtuais na UCI; irrelevante para o curso do ETC, descartado)
Pendente de leitura (sem acesso): artigo IEEE de Schell e Klug, 2013 (DOI 10.1109/MCG.2013.42), pago.
