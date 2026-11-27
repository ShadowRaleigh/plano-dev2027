# NYU Game Center: syllabi em fontes públicas (complemento de nav-nyu-syllabi.md)

Coletado em 2026-11-27. Regra: só consta o que foi visto; o que não foi achado está como "não encontrado" com o motivo. Nomes de arquivos, disciplinas e livros no original.

## 0. Resumo e limites do acesso

- `wikis.nyu.edu` exige login NYU (não foi tentado login). Tentativas de leitura direta dos anexos (WebFetch em wikis.nyu.edu e em devwikis.nyu.edu) falharam ou foram bloqueadas; não foi contornado.
- O Internet Archive (CDX) foi consultado pelo navegador embutido (aba própria, já fechada). O WebFetch não consegue acessar web.archive.org.
- Resultado principal: **um plano semanal antigo de Intro to Game Design (14 semanas, "Intro to GD weekly plan.pdf")** foi capturado pelo Archive e lido por completo. Ele cobre as semanas 8 a 14 e, em especial, o que faltava das "unidades 5 e 6" (Intervention Game, game economies, playtesting, projeto final).
- Para Games 101, Intro to Game Studies, Major Studio, Intro to Game Development, Intermediate Game Design/Development e Intro to Programming for Games: **nenhum syllabus com cronograma foi achado em fonte pública**. Só há uma lista de aulas de Games 101 (Fall 2018) numa página de fã, não oficial.
- Os PDFs de syllabus por semestre da wiki (Eric 2019, Steph 2018 etc.) **não têm captura no Archive** (ver seção 1.4).

## 1. Intro to Game Design (GAMES-UT 150 / GAMES-GT 150)

### 1.1 Plano semanal "Intro to GD weekly plan.pdf" (plano de instrutor, 24 páginas, 14 semanas)

- Fonte: anexo da wiki, página-mãe pageId 82051975. URL original: `https://wikis.nyu.edu/download/attachments/82051975/Intro%20to%20GD%20weekly%20plan.pdf?version=1&modificationDate=1471919599412&api=v2`. Captura do Wayback Machine de **2018-11-24 14:55:15**: `https://web.archive.org/web/20181124145515/<URL original>`.
- Data/autor: o `modificationDate` do anexo corresponde a ago/2016 (1471919599412 ms, conversão minha). O índice da wiki descreve o arquivo como plano semanal antigo de Eric (provavelmente Eric Zimmerman). O próprio documento fala em datas de prazo "5/4" (trabalho) e "5/11" (entrega final), ou seja, semestre de Spring; o ano exato **não aparece** no que li. Tratar como "Spring, ano não identificado (anterior ou igual a 2016)".
- Como foi lido: o PDF foi aberto no visualizador do navegador embutido (acabou indo para a pasta Downloads do usuário, depois movido pelo coordenador para `scratchpad\nyu-pdfs\Intro to GD weekly plan.pdf`) e o texto foi extraído com pdftotext. Nada foi executado.
- Observação: o texto é um roteiro do instrutor (inclui notas como "PROBABLY SHOULDN'T BE SO SPECIFIC ABOUT CRITICS"), não o syllabus entregue aos alunos.

**Semana a semana (conforme o PDF)**

- **Week 1.** Tópicos: introdução; o que é game design; o que torna jogos significativos; regras, play e cultura; processo iterativo. Exercício: Tic-Tac-Toe (modificar as regras). Atribuído: **Game Modification** (grupos recebem um jogo simples e "quebrado"; 1 semana). Jogos para modificar: War, Matching Pennies, Rock-Paper-Scissors, jogo de dados "first to 20", "guess my number", 20 Questions. Vídeo: trecho do documentário Objectified (5:14 a 10:40).
- **Week 2.** Tópicos: jogos como sistemas formais; jogos e regras; elementos de um jogo. Leitura: *Rules of Play* cap. 6 (Interactivity). Exercícios: visualizar as regras de um videogame (Pac-Man) ou regras de Mancala. Entrega: Game Modification. Atribuído: **Abstract Game** (material e estrutura impostos por cartas; 2 semanas). Primeira crítica em aula; vídeo Diner Dash.
- **Week 3.** Tópicos: probabilidade, acaso, aleatoriedade, matemática percebida versus real. Leituras: *Rules of Play* cap. 15 (Games as Systems of Uncertainty) e cap. 18 (Games as Cybernetic Systems). Entrega: protótipo e regras do Abstract Game. Exercícios: probabilidade básica, Monty Hall, dados (exercício de Stone Librande), Invaders, Kingdom (feedback loops), demo de Illustrator no lab.
- **Week 4 (semana de duas aulas).** Aula 1: jogos como jogo social; entrega do Abstract Game; atribuído **Social Game** (critérios sociais e emocionais sorteados; 2 semanas); exemplo de mecânica social com fichas (chip-taking game). Aula 2: teoria dos jogos e psicologia da interação do jogador; leitura *Rules of Play* cap. 19 (Games as Game Theory Systems); jogos em aula: Sheep and Wolves, Mafia, Dungeon Raiders, Mississippi Shipping, Sixteen Tons.
- **Week 5 (semana de dois labs).** Entrega: protótipo e regras do Social Game (os alunos não devem jogar o jogo pela primeira vez nesta semana).
- **Week 6 (duas aulas).** Tópicos: jogos e narrativa; forma e conteúdo. Entrega: Social Game. Atribuído: **Story Game** (a partir de uma narrativa fornecida, jogo solo ou cooperativo que a represente proceduralmente; 3 semanas). Aula 2: jogos e simulação, representação procedural, jogos e drama. Leituras: *Rules of Play* cap. 27 (Games as the Play of Simulation); LeBlanc, "Dramatic Game Dynamics" (*The Game Design Reader*, p. 438-459).
- **Week 7.** Tópicos: metas de curto e longo prazo; justiça; trapaça, exploits e degenerate play; recompensas positivas e negativas; flow. Leituras: *Rules of Play* caps. 20 (Games as Systems of Conflict), 21 (Breaking the Rules), 24 (Games as the Play of Pleasure). Entrega: protótipo e regras do Story Game. Exercício: balanceamento por metas e recompensas com cartas de meta de Stone Librande.
- **Week 8.** Tópicos: comunicar ideias, papel do game designer, documentar o design. Entrega: Story Game. Atribuído: **Digital Game Pitch** (plataforma atual; componente digital forte; ênfase em design original e boa comunicação; pitch de 30 segundos em lab; no máximo 5 slides; tópicos: mecânica central, ambientação, jogos similares, estética, nº de jogadores, plataforma, experiência do jogador). Audição de episódio 533 de This American Life como modelo de pitch.
- **Week 9.** Tópicos: jogos e cultura; jogos e arte; game design como intervenção cultural. Atribuído: **Intervention Game** (jogo que intervém na vida dos jogadores no nível de espaço e ritual, conteúdo ideológico ou estilo de vida; 1 semana; grupos escolhem um contexto social/físico a menos de 5 minutos da sala, observam e criam um jogo que exagera ou inverte um comportamento). Exercício: balancear uma economia de jogo complexa; demo de planilha. Entrega: Digital Game Pitch (apresentações). Exemplos citados: New Games Movement, Yoko Ono (Play it by Trust / White Chess), Universal Square (Uri Tsaig), Situationists (dérive), High Line.
- **Week 10.** Tópicos: economias de jogo, balanceamento, planilhas no design de jogos. Atribuídos: **Final Concept** (pensar o projeto final; 1 semana) e **Digital Game Concept Document** (indivíduos ou duplas transformam o pitch em documento curto, a partir de um modelo; 2 semanas; o roteiro tem a nota "IS THIS STILL IN THE CLASS?"). Sem leitura (nota do instrutor sugere o texto de Sniderman). Exercício: BATTLEBATTLE (balancear personagens como equipe de balanceamento).
- **Week 11.** Tópicos: design de jogos digitais; jogos online multiplayer; tipos de jogador e estilos de jogo. Exercício: balancear um sistema multiplayer; planilhas parte 2. Leitura: *The Game Design Reader*, Farmer e Morningstar, "The Lessons of Lucasfilm's Habitat" (p. 728-753; título completo inferido do texto truncado "The Lessons of..."). Entrega: Intervention Game; conceitos do projeto final apresentados e grupos formados. Atribuído: **Final Project** (grupos desenvolvem um dos conceitos; 5 semanas).
- **Week 12.** Tópicos: contextos culturais de jogar; regras implícitas; política cultural em jogos. Leituras: Sniderman, "Unwritten Rules" (*The Game Design Reader*, p. 476-503); Parlett, "Hoyle on Troubled Waters". Entrega: protótipo e regras do jogo final; resto da aula com exercício do TA e tempo de trabalho.
- **Week 13.** Tópicos: técnicas de playtest e preparação do lab de playtest. Leituras: "A Primer for Playtesting" (Pozzi e Zimmerman); "The Who, What, Where, When and Why of Playtesting" (Woodruff). Entrega: protótipo e regras do jogo final.
- **Week 14.** Tempo de trabalho no projeto final (data "5/4"). **Final** ("5/11"): entrega do projeto final, apresentado a 2 críticos convidados do Game Center.

**Não consta neste PDF:** pesos de nota, política de faltas e atraso (essas estão no texto padrão da wiki, já registrado em nav-nyu-syllabi.md). Este plano é de 14 semanas com sete projetos (Game Modification, Abstract, Social, Story, Digital Game Pitch, Intervention, Final) e dois documentos (Digital Concept Document, Final Concept).

### 1.2 Unidades 5 e 6 (Fall 2019): o que foi possível completar

As páginas da unidade 5 (Cultural Intervention) e 6 (Final Touches) da wiki não têm captura legível no Archive (já registrado). O plano semanal acima, mais antigo, cobre os temas equivalentes (semanas 9 a 14): ver Week 9 (Intervention Game, jogos e cultura), Week 10 e 11 (economias, balanceamento, multiplayer), Week 12 (contextos culturais), Week 13 (playtest) e Week 14 (entrega final). **Não é o plano de Fall 2019**; as listas de leitura da unidade 5 e 6 de 2019 permanecem "não encontradas". Dica de leitura (nomes de arquivos de leitura da wiki, vistos no CDX, sem conteúdo lido): anexos da página 100636977 (unidade 4): `LeBlanc.DramaticGameDynamics.pdf`, `RulesofPlay.Ch26.pdf`, `RulesofPlay.Ch27.pdf`, `Surrealist_Games.pdf`, `TEN ZOMBIES.pdf`, `Characteristics-of-Games.7.2.pdf`, `ChrisCrawford.OnGameDesign.Ch19.pdf`, `GDV.ch7.pdf`, `Grimms stories.pdf`. Páginas das unidades 1 a 3: `FascinationOfTheMiniature.Millhauser.pdf`, `Kobold_Book_Design_Intuitively.pdf`, `RulesofPlay.Ch15.pdf`, `RulesofPlay.Ch18.pdf`, `Kobold_Book_Writing_Precise_Rules.pdf`, `GameDesignWorkshop.Ch9.pdf`, `Five Fingers.pdf`. Isso confirma o que a wiki lista (leituras de 2019) mas só pelo nome de arquivo.

### 1.3 Versão GAMES-UT 150, NYU Los Angeles, Fall 2022 (instrutor com iniciais "GS" no nome do arquivo)

- URL: `https://www.nyu.edu/content/dam/nyu/globalPrgms/documents/LosAngeles/fall-2023/GAMES-UT%20150%20Introduction%20to%20Game%20Design%20(GS)_F2022%20(1).pdf`.
- Estado: o WebFetch devolveu conteúdo vazio (o servidor respondeu 202 com HTML sem corpo, o que parece desafio anti-bot); o curl não foi permitido pelo sistema de permissões. **Existe captura no Internet Archive (CDX, 2024-01-17 00:56:39, HTTP 200)** que não consegui ler (WebFetch bloqueia web.archive.org; abrir PDF no navegador baixa para Downloads). Captura: `https://web.archive.org/web/20240117005639/https://www.nyu.edu/content/dam/nyu/globalPrgms/documents/LosAngeles/fall-2023/GAMES-UT%20150%20Introduction%20to%20Game%20Design%20(GS)_F2022%20(1).pdf` (usar a variante `id_` para o PDF bruto). **PDF pendente.**
- Só de segunda mão (resumo de busca, não verificado por mim): curso de um semestre; objetivos de systems thinking, processo iterativo, playtesting, colaboração e análise crítica; projetos de jogo em grupo (mechanics game, narrative game, jogo final polido); quebra de nota; design statement de 2 a 3 parágrafos; mistura de projetos pass/fail e com nota. Instrutor "GS" não identificado.

### 1.4 Syllabi por semestre da wiki (Eric 2019, Steph 2018, Josh 2016, Jesse, Naomi, Mitu, Eric 2015)

- CDX para `wikis.nyu.edu/download/attachments/82051981/*` (anexos da página do índice) retornou **só** `Generic-IntroGrid.png` (captura de 2022-11-15). Nenhum dos PDFs de syllabus foi arquivado.
- `Erics Intro to Game Design syllabus.pdf` aparece em resultado de busca na URL `https://wikis.nyu.edu/download/attachments/82051981/Erics%20Intro%20to%20Game%20Design%20syllabus.pdf?version=1&modificationDate=1567466160107&api=v2` (o `modificationDate` equivale a 2019-09-02). Conexão recusada (wikis.nyu.edu exige NYU); não lido. Não tentei contornar.
- Também há `devwikis.nyu.edu` (espelho de desenvolvimento) em resultados de busca; o acesso foi bloqueado por política e não foi insistido.

## 2. Games 101 (GAMES-UT 101 / GAMES-GT 101)

- **Syllabus oficial com cronograma, leituras, notas: não encontrado.** Buscas por "GAMES-UT 101 syllabus", GitHub, Notion, sites pessoais: só descrição oficial e listas de seções (ITP Exchange, Coursicle), sem syllabus.
- **Lista de aulas e jogos, Fall 2018 (fonte não oficial).** Página de fã "NYU Game Center 'GAMES 101' Key Games (2018 Fall)", https://bgm.tv/index/26813 (lida em 2026-11-27; a página se declara "em construção" e o mapeamento jogo-aula é por gênero, não confirmado). Aulas e palestrantes:
  1. ROOTS (Charles Pratt): Knucklebones, Senet, Backgammon, Mancala, Go, Chess
  2. SPORTS (Matt Parker): Soccer
  3. ADVENTURE (Clara Fernández-Vara)
  4. ACTION (Bennett Foddy)
  5. FPS (Robert Yang)
  6. STRATEGY (Frank Lantz)
  7. MODERN CARD & BOARD (Jesse Fuchs)
  8. ROLE-PLAY (Eric Zimmerman)
  9. SIMULATION (Mitu Khandaker-Kokoris)
  10. ACTION ADVENTURE (Charles Pratt)
  11. FIGHTING (Charles Pratt)
  12. PUZZLES (Naomi Clark)
  13. CONTEMPORARY (Matt Boch)
  - Jogos por gênero listados na página (59): Adventure: Ace Attorney (Gyakuten Saiban), The Walking Dead, Myst, The Secret of Monkey Island. Action: Super Mario 64, Super Mario Bros. 3, PONG, Space Invaders, Super Hexagon, Kunio-kun. FPS: Counter-Strike (Half-Life), Call of Duty 4: Modern Warfare, Portal, Half-Life, DOOM, GoldenEye 007. Strategy: Civilization V, League of Legends, Fire Emblem (Ankoku Ryu), Hearthstone, StarCraft: Brood War, Populous, X-COM: UFO Defense. Modern card & board: Dominion, Magic: The Gathering, Monopoly, Catan. Role-play: World of Warcraft, Pokemon Red, Final Fantasy, Fallout, Wizardry, NetHack, Dungeons & Dragons, Ultima I. Simulation: Gran Turismo, The Sims, Angelique, Microsoft Flight Simulator X, FIFA 18, SimCity. Action adventure: The Legend of Zelda, Castlevania: Symphony of the Night, Dark Souls, Tomb Raider, Grand Theft Auto, Metal Gear. Fighting: Super Smash Bros. Melee, Street Fighter, Bushido Blade, Tekken. Puzzles: Solitaire, The Witness, Tetris, Bejeweled, Puzzle Bobble, Lemmings. Contemporary: Minecraft, Fortnite: Save the World.
  - Limite: a página não dá leituras, entregas nem notas. Só é útil como indício de estrutura (um gênero por aula, um professor convidado por aula, "critical play").
- Datas de oferta (sem syllabus): ITP Exchange lista seções de Fall 2019 a Fall 2022; Naomi Clark e Jordan Jones-Brewster aparecem como instrutores em seções (resumo de busca). https://itp.nyu.edu/exchange/interchange/course/games-101-games-ut-101/ não carregou conteúdo útil para mim.

## 3. Intro to Game Studies (GAMES-UT 110; MFA: Game Studies I, GAMES-GT 110)

- **Syllabus com semanas, leituras, notas: não encontrado.** Nenhum PDF/wiki/site pessoal público achado.
- Página oficial de Game Studies I (GT 110), https://gamecenter.nyu.edu/courses/game-studies-1/ (lida em 2026-11-27): Fall, 4 créditos, sem pré-requisito; instrutor Clara Fernández-Vara; descrição: abordagens críticas e analíticas de jogos digitais e não digitais, teorias que tratam jogos como atividade e expressão socioculturais; pergunta o que são jogos, quem os define, como moldam atividades sociais, quem joga e por quê. Seis objetivos: discutir jogos teoricamente; avaliar conceitos de jogo e uso em contextos; entender a história dos estudos de jogos; aplicar e avaliar novas teorias; analisar jogos com métodos variados; ligar conceitos teóricos à prática de design. Sem link para syllabus.
- Fora de escopo (não é do Game Center): NYU Abu Dhabi, curso "Games and Play" (Interactive Media), Fall 2018, https://games.nyuadim.com/syllabus/ tem cronograma completo (Play Matters de Sicart, Bogost, Giddings, mini-projetos, análises escritas), mas instrutor e código não aparecem na página; **não é Intro to Game Studies** e não deve ser usado como tal.

## 4. Major Studio Fall / Spring (GAMES-UT 601 / 602)

- **Syllabus: não encontrado.** Só descrição oficial (https://gamecenter.nyu.edu/courses/major-studio-fall/, já registrado em nav-nyu-syllabi.md). Buscas por "GAMES-UT 601 syllabus" retornaram o Bulletin, a página do curso, Coursicle e o índice de syllabi de Intro to Game Design.

## 5. Outras disciplinas (Intro to Game Development, Intermediate Game Design/Development, Intro to Programming for Games)

- Nenhum syllabus público achado para GAMES-UT 120, 121, 151 ou 180. Só descrições (Bulletin, páginas de curso, ITP Exchange).
- Não são do Game Center (NYU Tandon/Brooklyn), apenas para não confundir: CS-UY 4553 Game Design (Spring 2020, Brad MacDonald) https://engineering.nyu.edu/sites/default/files/2020-09/CS-UY%204553%20Game%20Design.pdf e DM-UY 2153 Intro to Game Development (Garcia) https://bpb-us-e1.wpmucdn.com/wp.nyu.edu/dist/b/30610/files/2024/04/DM-UY-2153-A-Intro-to-Game-Development-Garcia.pdf. Não lidos nem registrados em detalhe.
- Um PDF `teaching.nas.sr/2016/game-design/syllabus.pdf` (Game Design Studio, 2016) apareceu em busca; o texto não foi extraível e a instituição não está clara; descartado.

## 6. Capturas do Archive relevantes (para quem quiser repetir)

- CDX de anexos PDF da wiki: `https://web.archive.org/cdx/search/cdx?url=wikis.nyu.edu/download/attachments/*&output=txt&fl=timestamp,original,mimetype&collapse=urlkey&filter=mimetype:application/pdf&limit=400`. Anexos de interesse: `82051975/Intro to GD weekly plan.pdf` (lido), `82051977/*` (leituras de Intermediate / Game Design 2, ex.: `GDV.ch2` a `GDV.Ch7`, `Game Feel.pdf`, `Thinking in Systems.pdf`, `Story - Robert McKee.pdf`; só nomes), `82052840/Kobold_Book_Writing_Precise_Rules.pdf`.
- CDX de PDFs em gamecenter.nyu.edu/wp-content/uploads/: só guias, regras de concurso, `BFA-Curriculum-All-Courses.pdf` (já registrado), `Game-Design-BFA-Curriculum.pdf` (2015-12-26), `NYU_GC_Guidebook_2016.pdf` (2020-05-31) e `GameDesignMinorInfo-1.pdf` (2011/2013); nenhum syllabus.

## 7. PDFs pendentes

1. LA GAMES-UT 150 Fall 2022 (captura de 2024-01-17): URL da seção 1.3.
2. `Erics Intro to Game Design syllabus.pdf` (2019): só acessível com login NYU; sem captura no Archive.
3. Demais syllabi da wiki (Steph F2018, Josh S2016, Jesse 2015-2016, Naomi F2015, Mitu F2015, Eric S2015): sem captura no Archive; só com login NYU.

## 8. Procedimento

- Aba própria do navegador (tab-13) usada para o CDX do Archive e para abrir o PDF do plano semanal; ela será fechada. Abrir o PDF no visualizador fez o arquivo `Intro to GD weekly plan.pdf` ir para Downloads do usuário (movido pelo coordenador). Nenhum outro arquivo foi para Downloads por minha ação.
- Um curl para baixar o PDF do plano pelo Archive foi negado pelas permissões; usei o arquivo movido pelo coordenador. Um curl só de verificação de status (sem salvar arquivo) no PDF de Los Angeles retornou 202 com 0 bytes. Os acessos a devwikis foram negados pelas permissões e não foram insistidos.
