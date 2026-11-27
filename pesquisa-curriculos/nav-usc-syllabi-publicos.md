# USC: syllabi em cópias públicas (coleta de 2026-11-27)

## Resumo
- Só um syllabus foi lido na íntegra: **TAC 380, Fall 2026**, no site público do curso (itp380.org). O restante não pôde ser lido.
- Os PDFs antigos (web-app.usc.edu/soc/syllabus/<termo>/<seção>.pdf) existem no Wayback Machine, mas: (a) o WebFetch não alcança web.archive.org nem web-app.usc.edu (web-app.usc.edu dá ENOTFOUND); (b) o navegador embutido abre o PDF sem expor o texto; (c) o download com curl para a pasta de scratchpad foi negado pelo classificador de permissões da sessão, e não contornei. Por isso os PDFs abaixo ficam em "PDFs pendentes".
- Simple Syllabus: https://usc.simplesyllabus.com/ só mostra o título "Simple Syllabus" ao WebFetch; os links por disciplina exigem login institucional (já documentado em nav-usc-syllabi.md). Parei aí, sem tentar login.
- Itens marcados "via resumo de busca" vêm de resumos gerados pela ferramenta de busca sobre PDFs que eu não abri; tratar como não verificado.
- Nenhum arquivo meu foi parar na pasta Downloads (conferido). Cheguei a abrir uma URL de PDF do Wayback no navegador embutido (web.archive.org/web/20250524194636if_/https://web-app.usc.edu/soc/syllabus/20251/32062.pdf) antes do aviso; não apareceu arquivo novo em Downloads.

## Como cruzar seção e disciplina
Seções que a busca ligou a cada disciplina (da URL do PDF e das páginas classes.usc.edu/term-<termo>/course/...): CTIN 488 = 18358; CTIN 489 = 18405; CTIN 458 = 18366; CTIN 190 = 18353 (Fall 2022); CSCI 426 = 30242; CSCI 522 = 30375 (Spring 2025, Kovalovs); TAC/ITP 380 = 31872, 31902, 32026, 32011, 31866; ITP 485 = 32062, 31889. A CDX do Wayback respondeu uma vez (lista de 2007, sem utilidade) e depois ficou fora do ar (503/504); consultei a API de disponibilidade (archive.org/wayback/available) para cada URL, com os resultados na seção "PDFs pendentes".

---

## TAC 380 (antes ITP 380 / CSCI 380) Video Game Programming — LIDO NA ÍNTEGRA
Fonte: https://itp380.org (site público do curso), páginas /Syllabus.html, /Weekly.html, /Schedule.html, /Grading.html, lidas em 2026-11-27. Semestre: **Fall 2026** (GitHub da turma: github.com/tac380-20263).

- Professores: Matt Whiting (seção 32011, ter/qui 10:00-11:50, WPH B30) e Sanjay Madhav (seção 31866 na página de syllabus; 31878 na tabela de provas finais; T/Th 14:00-15:50, RTH 105). A discrepância de número da seção está no próprio site.
- Pré-requisito: CSCI 104L ou TAC 365.
- Livro obrigatório: Sanjay Madhav, *Game Programming in C++* (Pearson, 2018, ISBN-10 0134597206); leitura gratuita pela biblioteca da USC. Recomendados: não listados.
- Descrição: introdução às tecnologias e técnicas da indústria; vários jogos em C++, de 2D para 3D. Objetivos: sistemas centrais (renderização, entrada, som, colisão/física), matemática essencial, vários jogos individuais em C++, pensamento crítico.
- Estrutura: em geral 1 h de aula + 1 h de atividade/laboratório; 12 labs (normalmente uma semana cada, entrega na quarta); 25 atividades em aula (CR/NC); 2 provas parciais escritas presenciais (6/10 e 10/11) e prova final por seção (Whiting: 15/12, 8-10h; Madhav: 10/12, 14-16h).
- Projetos (labs): 1 Pong, 2 Asteroids, 3 Frogger, 4 Mario, 5 Pac-Man, 6 Zelda, 7 Star Fox (túnel), 8 Mario Kart, 9-12 Portal (partes 1 a 4). Do Star Fox em diante é 3D.
- Critérios de nota (sem pesos percentuais; precisa cumprir todos os critérios de cada letra): A = 19 de 25 atividades CR, 12 labs B ou mais, 8 labs A, nenhum F, média de provas 85%; A- = 17 / 11 / 6 / 0 / 80%; B+ = 15 / 11 / 4 / 0 / 75%; B = 14 / 10 / 3 / 0 / 72,5%; B- = 13 / 9 / n.a. / até 1 F / 70%; C+ = 12 / 8 / até 2 F / 67,5%; C = 11 / 7 / até 2 F / 65%; C- = 10 / 6 / até 3 F / 60%; D+ = 9 / 6 / até 3 F / 58,5%; D = 9 / 5 / até 4 F / 56,5%; D- = 9 / 5 / até 4 F / 55%. Labs com nota A/B/C/F por especificação; regrade até terça (3 dias após a nota), sobe no máximo uma letra.
- Semana a semana (Schedule.html e Weekly.html):
  - S1: Course Intro; Game Programming Basics (cap. 1); Code Review; Style Guide; Lab 1 Pong.
  - S2: Game Object Model; Intro to Vectors (cap. 2, cap. 3); More Vectors; Trigonometry.
  - S3: Bounding Boxes (cap. 10 parcial); Leading Edges; Level; Dot Product; Lab 2 Asteroids.
  - S4: Platforming; Scrolling; Animations; Sounds; Audio System; Lab 3 Frogger.
  - S5: Basics of AI for Games 1 e 2; Lab 4 Mario.
  - S6: Tile Mapping; Pathfinding Basics; A* Pathfinding; Callbacks (cap. 4); Lab 5 Pac-Man; revisão de prova.
  - S7: Midterm 1; recesso.
  - S8: 3D Graphics Basics; Matrices; Basic Follow Camera (cap. 5); Lab 6 Zelda.
  - S9: Spring Camera; Vehicle Physics; Height Map; Enemy Driving; Cross Product; Lab 7 Star Fox.
  - S10: FPS Cameras; Forces; 3D GetMinOverlap; Unprojection; Input Replay; Quaternions; JSON Levels; SegmentCast; Lab 8 Mario Kart.
  - S11: Portal Views and Teleporting; Planes and Line Segments; Reflection Vector; Lab 9 Portal 1.
  - S12: Midterm 2; Actor Parenting; Turret AI.
  - S13: Atan2; Z-Buffers; 3D Sound; Lab 10 Portal 2.
  - S14: User Interfaces; Thanksgiving; Lab 11 Portal 3.
  - S15: Swept Shapes; Separating Axis Theorem; Getting into the Industry; Final Exam Review; Lab 12 Portal 4.
- Via resumo de busca (não verificado): versões anteriores (2013 em C# com MonoGame, MonoStroids e MonoDefense; 2016 com *Game Programming Algorithms and Techniques* e projeto final no lugar da prova final; 2020 com Pong como Lab 1 e final online). PDFs: web-app.usc.edu/soc/syllabus/20133/31872.pdf, 20163/32026.pdf, 20191/31902.pdf, 20203/31872.pdf, 20253/32011.pdf.

## TAC 485 (antes ITP 485; cross-list CSCI 487) Programming Game Engines — NÃO LIDO
- Site público do curso: não encontrado (itp485.org não resolve).
- Via resumo de busca (não verificado; PDFs de Matt Whiting): Spring 2019 (20193/31889.pdf) com *Game Engine Architecture* (Jason Gregory) obrigatório, nota 30% labs, 30% midterm, 30% final, 10% atividades; Spring 2022 (20221/32062.pdf) com opcional *Real-Time Collision Detection* (Christer Ericson); Spring 2025 (20251/32062.pdf) ensinado só em C++ com DirectX 11 e Visual Studio, nota 40% labs, 18% atividades, 25% final, 15% midterm, 2% relatórios de conclusão de lab. Pré-requisito do catálogo: TAC/ITP 380 (nav-usc-syllabi.md).
- Em Fall 2013 e Spring 2014 o professor era Sanjay Madhav (classes.usc.edu/term-20141/course/itp-485), sem conteúdo de syllabus visto.

## CSCI 522 Game Engine Development — NÃO ENCONTRADO
Motivo: nenhum PDF de syllabus indexado na busca e nenhuma página pessoal de Artjoms Kovalovs achada. Só se sabe (classes.usc.edu/term-20251/course/csci-522, via busca) que ele lecionou de 2019 a 2025, segunda 19:00-22:20, THH210. A seção de Spring 2025 é 30375; a API do Wayback não tem captura de 20251/30375, 20243/30375, 20233/30375 nem 20231/30375. Livro: não encontrado (o resumo da busca citou *Game Engine Architecture* só para ITP 485, sem confirmação para CSCI 522).

## CSCI 426 Game Prototyping — NÃO LIDO
Via resumo de busca (não verificado), Andy Nealen: Fall 2024 (web-app.usc.edu/soc/syllabus/20243/30242.pdf) com design experimental de jogos, protótipos, abstração, sistemas e feedback loops, game feel, programação de jogos, 5 faltas levam a pedido de retirada; Fall 2023 (20233/30242.pdf) com Unity, programação básica exigida, sem pré-requisitos formais, post-mortem de 2 páginas após a apresentação final; Fall 2019 (20193/30242.pdf) com tópicos como estratégia/destreza, incerteza/sorte, controle baseado em física, dificuldade e balanceamento. Wayback tem captura de 20233/30242 (2024-11-04). Pesos de nota, semanas e livros: não vistos.

## CTIN 488 Game Design Workshop — NÃO LIDO
Seção 18358. Via resumo de busca (não verificado): Fall 2025 (20253/18358.pdf), Tracy Fullerton, seg 10:00-12:50 SCA 108, *Game Design Workshop* 5a ed. obrigatório; Spring 2025 (20251/18358.pdf), Richard Lemarchand; Fall 2024 (20243/18358.pdf) usa a 5a ed.; Fall 2015 (Jane Pinckard) e Fall 2007. Wayback: 20251/18358 e 20243/18358 existem; 20253/18358 não tem captura.

## CTIN 489L Intermediate Game Design and Production — NÃO LIDO
Seção 18405. Syllabus de Spring 2025 existe (web-app.usc.edu/soc/syllabus/20251/18405.pdf; captura no Wayback). Conteúdo não visto.

## CTIN 458 Business and Management of Games — NÃO LIDO
Seção 18366. Via resumo de busca (não verificado), Robert Nashak: mercados de todas as plataformas, pitching e financiamento, IP, acordos de desenvolvedor, metodologias de produto, abertura de empresa; semana 11 com P&Ls, licenciamento, contratos e IP; nota antiga: apresentação de meio de curso 30%, projeto final 40%, apresentação final 10%; versão 2023: pitch verbal final 10% e pitch deck final 40%; textos *Playing For Profit* e *Trigger Happy*. PDFs: 20131, 20153, 20211, 20213, 20231, 20233, 20251 (18366). Wayback: 20251 e 20233 existem.

## CTIN 190 — NÃO LIDO
Seção 18353 (Fall 2022). Captura de 20223/18353 existe no Wayback. Conteúdo não visto.

## CTIN 289, CTIN 389, CTIN 491L, CTIN 497 — NÃO ENCONTRADO
Nenhum PDF público identificado: a busca não achou syllabus de 289/389; seções de 491L e 497 só aparecem como links do Simple Syllabus (18370 e 18413, atrás de login). Em 20251/18432 e 20233/18432 (que apareceram na busca por CTIN 289) há capturas no Wayback, mas não confirmei a qual disciplina pertencem.

---

## PDFs pendentes (capturas do Wayback confirmadas pela API de disponibilidade)
Formato para ler: http://web.archive.org/web/<timestamp>if_/https://web-app.usc.edu/soc/syllabus/<termo>/<seção>.pdf
- CTIN 488: 20250526031553 (20251/18358); 20250526131403 (20243/18358)
- CTIN 489: 20250524230241 (20251/18405)
- CTIN 458: 20250512020324 (20251/18366); 20240707230757 (20233/18366)
- CSCI 426: 20241104110712 (20233/30242)
- ITP/TAC 485: 20250524194636 (20251/32062); 20240526170822 (20221/32062)
- ITP/TAC 380: 20240616051122 (20203/31872); 20240726221717 (20163/32026); 20240626121415 (20191/31902)
- CTIN 190: 20240518034021 (20223/18353)
- A identificar: 20250525210825 e 20240707231524 (20251/18432 e 20233/18432); 20250524200407 (20251/18443)
- Sem captura no Wayback: 20253/18358, 20243/30242, 20193/31889, 20251/30375 (CSCI 522).
