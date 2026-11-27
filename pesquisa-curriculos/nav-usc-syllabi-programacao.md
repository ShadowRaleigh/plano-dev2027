# USC: syllabi de programação de jogos (PDFs do Wayback, lidos na íntegra)

Fonte de todos os PDFs: capturas do Internet Archive de web-app.usc.edu/soc/syllabus. Formato da URL: `http://web.archive.org/web/<timestamp>if_/https://web-app.usc.edu/soc/syllabus/<termo>/<seção>.pdf`. O texto foi extraído do PDF, então a ordem das colunas das tabelas de cronograma às vezes sai embaralhada; onde isso afeta a leitura, está dito. Tudo abaixo vem do texto dos syllabi. Quando algo não aparece, está escrito "não consta no syllabus". O plano de Fall 2026 de TAC 380 está em `nav-usc-syllabi-publicos.md` e não é repetido aqui; as comparações com ele aparecem só como diferenças.

Conferência rótulo x conteúdo: os seis rótulos de semestre dos nomes de arquivo batem com o que o texto declara (Fall 2016, Spring 2019, Fall 2020, Spring 2022, Spring 2025, Fall 2023). Incoerências internas estão anotadas em cada syllabus.

---

## ITP 380 / TAC 380 Video Game Programming (4 unidades)

### Evolução 2016 a 2026

| Item | Fall 2016 | Spring 2019 | Fall 2020 | Fall 2026 (já registrado) |
|---|---|---|---|---|
| Professor | Sanjay Madhav | Clark Kromenaker | Madhav, Kromenaker, Matt Whiting (3 seções) | Whiting e Madhav |
| Formato | presencial, M/W 2-3:50PM, OHE 540 | presencial, T/Th 7-8:50PM, OHE 540 | online | presencial |
| Pré-requisito | CSCI 104 ou ITP 365x | CSCI 104 ou ITP 365x | CSCI 104L ou ITP 365 | CSCI 104L ou TAC 365 |
| Livro | *Game Programming Algorithms and Techniques* (Madhav), ISBN-10 0321940156 | *Game Programming in C++* (Madhav), sem editora/ISBN no syllabus | *Game Programming in C++*, Pearson, 2018, ISBN-10 0134597206 | o mesmo livro de 2020 |
| Linguagem/engine | C++ com framework simples do curso na 1ª metade; Unreal 4 na 2ª | C++ com framework do curso; Visual Studio ou Xcode | C++ (framework não nomeado); entrega por GitHub | C++ (ver arquivo de 2026) |
| Labs | 5 labs de 2 semanas, individuais (nomes não constam) | 12 labs: Pong, Asteroids, Blocks, Mario, Zelda, Pac-Man, Space Tunnel, Mario Kart, Parkour's Edge partes 1 a 4 | 11 labs: mesma lista de 2019, mas Parkour's Edge só partes 1 a 3 | 12 labs: Pong, Asteroids, Frogger, Mario, Pac-Man, Zelda, Star Fox, Mario Kart, Portal partes 1 a 4 |
| Projeto final | grupo de 3, ~5 semanas, 3D, Agile/Scrum com Trello | não há | não há | não há |
| Provas | 1 midterm | 2 midterms + final cumulativo | 1 midterm + final cumulativo, ambos online | 2 midterms + final |
| Nota | pesos percentuais: labs 40, projeto 35, midterm 25 | pesos percentuais: labs 60, midterms 12.5 + 12.5, final 15 | critérios combinados por letra, sem pesos percentuais | critérios combinados por letra |
| Atraso | 15% por dia, até 3 dias | labs não aceitos atrasados sem motivo documentado | sem penalidade por dia; regrade sobe no máximo uma letra | regrade até terça, sobe no máximo uma letra |

Mudanças principais: o livro trocou de *Game Programming Algorithms and Techniques* para *Game Programming in C++* em 2019, e o framework do curso é mencionado em 2016 e 2019. O Unreal 4 e o projeto em grupo saíram depois de 2016. A nota por pesos percentuais virou nota por especificação (labs A/B/C/F e labs de aula CR/NC) em 2020. Blocks e Parkour's Edge desapareceram; Frogger e Portal entraram. Space Tunnel virou Star Fox. Esta tabela só compara os pontos que o arquivo de 2026 já lista.

### Syllabus Fall 2016

- URL: http://web.archive.org/web/20240726221717if_/https://web-app.usc.edu/soc/syllabus/20163/32026.pdf
- Semestre e professor: Fall 2016; Sanjay Madhav. Dúvidas na Piazza; email para assuntos fora do curso. Plantão M/W 4:30-7PM, OHE 530H. Aula M/W 2-3:50PM, OHE 540. Lab assistants: TBD.
- Descrição e objetivos: introdução às tecnologias e técnicas usadas hoje na indústria. Ao final, o aluno terá: entendimento dos sistemas centrais (renderização, entrada, som, colisão/física); matemática essencial para jogos; vários jogos funcionais em C++, individualmente e em equipe; raciocínio crítico para seguir estudando. Conceitos: matemática 3D, C++, gráficos 3D, detecção de colisão, introdução a IA, implementação de gameplay, Unreal 4, conseguir emprego na indústria.
- Pré-requisito: CSCI 104 ou ITP 365x.
- Livro obrigatório: *Game Programming Algorithms and Techniques*, Sanjay Madhav, ISBN-10 0321940156. Recomendados: não consta no syllabus.
- Linguagem e ferramentas: C++ com um framework simples do curso na primeira metade; Unreal 4 (gratuito) na segunda; PCs/Macs próprios; Trello e Agile/Scrum no projeto; laboratório aberto do ITP. Bibliotecas específicas: não consta no syllabus.
- Estrutura: as ~10 primeiras semanas em segmentos de duas semanas, em geral três aulas por segmento, cada um com um lab de duas semanas, todos individuais. Após o 5º lab, grupos de 3 fazem um projeto de ~5 semanas.
- Cronograma (datas como no texto):
  - S1 (22/8, 24/8): Course Intro e Game Programming Basics (Cap. 1); Graphics Basics (Cap. 2 pp. 19-22; Cap. 3 pp. 58-61; Cap. 4 pp. 65-75).
  - S2 (29/8, 31/8): Vector Math and Physics Basics (Cap. 3; Cap. 7 pp. 148-151); sessão de lab para terminar o Lab 1, entrega 2/9 às 23:59.
  - S3 (5/9, 7/9): sem aula em 5/9 (Labor Day); Input and Sound (Cap. 5, Cap. 6).
  - S4 (12/9, 14/9): More Vector Math (Cap. 3 pp. 50-57; Cap. 4 pp. 88-91); sessão de lab, Lab 2 entrega 16/9.
  - S5 (19/9, 21/9): Artificial Intelligence (Cap. 9); More Graphics (Cap. 4 pp. 76-88).
  - S6 (26/9, 28/9): Camera Systems (Cap. 8); sessão de lab, Lab 3 entrega 30/9.
  - S7 (3/10, 5/10): Industry Jobs e revisão; Midterm Exam em 5/10.
  - S8 (10/10, 12/10): Collision and Game Physics, Part 2 (Cap. 7 pp. 127-148); sessão de lab, Lab 4 entrega 14/10.
  - S9 (17/10, 19/10): Unreal 4 Demo (Cap. 12); Multiplayer Fundamentals.
  - S10 (24/10, 26/10): introdução ao projeto final e formação de grupos; sessão de lab, Lab 5 entrega 28/10.
  - S11 a S15 (31/10 a 30/11): Sprint 1 (S11 a S13, apresentações em 16/11) e Sprint 2 (de 16/11 em diante), "work on sprint tasks"; sem aula em 23/11 (Thanksgiving).
  - Apresentações finais: sexta 9/12, 14-16h.
- Labs e projeto: os cinco labs implementam partes de jogos diferentes; os nomes não constam no syllabus (detalhes ficam no lab guide no Blackboard, segundo o texto). Projeto: jogo 3D de design próprio, grupos de 3, a proposta precisa ser aprovada pelo instrutor antes de começar; objetivos: aplicar gameplay programming e aprender a gerir um projeto longo em grupo com Agile/Scrum e Trello.
- Provas: 1 midterm (5/10); no lugar de final há o projeto final.
- Nota (pesos exatos): Lab Assignments (5 x 8%) 40%; Final Project 35%; Midterm Exam 25%; total 100%. Escala: 93%+ A; 90-92% A-; 87-89% B+; 83-86% B; 80-82% B-; 77-79% C+; 73-76% C; 70-72% C-; 69 D+; 67-68 D; 66 D-; 65 e abaixo F. Meio ponto arredonda para cima (89,5% é A-). Sem curva; extra credit em geral não é oferecido.
- Regras: labs atrasados aceitos com 15% de penalidade por dia, até 3 dias; depois disso não são aceitos. O projeto final não é aceito atrasado, vale o que estiver entregue na hora da apresentação. Prova perdida só com motivo satisfatório e documentação, em circunstâncias extraordinárias. Colaboração: todas as entregas passam pelo MOSS; código muito parecido vai para o SJACS com penalidade recomendada de F no curso; pode discutir soluções de problemas específicos, mas não olhar código de outro aluno nem compartilhar o seu.
- Incoerências do texto: "pp. 41-29" no Cap. 3 da S2 (provável erro do original); "Collision and Game Physics, Part 2" aparece sem uma Parte 1 listada; o bloco inicial do PDF tem rótulos laterais misturados com valores (a associação de Lab Assistants, plantão e horário foi feita pela ordem).

### Syllabus Spring 2019

- URL: http://web.archive.org/web/20240626121415if_/https://web-app.usc.edu/soc/syllabus/20191/31902.pdf
- Semestre e professor: Spring 2019; Clark Kromenaker. Piazza para dúvidas. Plantão: terças 21-22h, OHE 540 (como extraído). Aula: terça e quinta 19-20:50, OHE 540.
- Descrição e objetivos: o mesmo texto de 2016, com o item 3 reduzido a "vários jogos funcionais em C++" (sem a menção a equipe) e sem Unreal 4 nos conceitos.
- Pré-requisito: CSCI 104 ou ITP 365x.
- Livro: Madhav, Sanjay. *Game Programming in C++* (sem editora, ano ou ISBN no syllabus); leitura gratuita pela biblioteca da USC, ou compra na Amazon/livraria da USC. Recomendados: não consta no syllabus.
- Ferramentas: C++ com framework simples do curso; Visual Studio ou Xcode; PCs/Macs próprios; laboratório aberto do ITP. Engine: não consta no syllabus.
- Estrutura: em geral aula na terça e lab passado em aula na quinta; a primeira parte do lab vence no fim da aula de quinta e a entrega final na quarta seguinte. Duas provas parciais e uma final, todas cumulativas.
- Cronograma, na ordem do texto (as datas de entrega abaixo são da coluna "Due", que no PDF vem deslocada em relação à linha do lab; aqui assumi o padrão quinta atribui, quarta seguinte entrega):
  - S1 (8/1, 10/1): Course Intro; Game Programming Basics (Cap. 1 pp. 1-14, 23-31); Lab 1 Pong, entrega 16/1.
  - S2 (15/1, 17/1): Game Object Models; Vector Basics (Cap. 1 pp. 14-23; Cap. 3 sem dot/cross); Lab 2 Asteroids, entrega 23/1.
  - S3 (22/1, 24/1): sem tópico próprio legível além do Lab 2.
  - S4 (29/1, 31/1): More Vector Math; AABBs; Levels (Cap. 3); Lab 3 Blocks, entrega 30/1.
  - S5 (5/2, 7/2): Platforming e Basic Sounds.
  - S6 (12/2, 14/2): Lab 4 Mario (entrega 6/2 conforme o texto); Graphics Basics e 2D Techniques (Cap. 2).
  - S7 (19/2, 21/2): Lab 5 Zelda, entrega 20/2.
  - S8 (26/2, 28/2): Midterm Practice/Review; Midterm Exam I.
  - S9 (5/3, 7/3): Artificial Intelligence (Cap. 4 pp. 91-116).
  - S10 (19/3, 21/3): Lab 6 Pac-Man, entrega 27/2 conforme o texto (inconsistente); 3D Graphics and Transforms (Cap. 5 pp. 148-161).
  - S11 (26/3, 28/3): Lab 7 Space Tunnel, entrega 6/3 conforme o texto.
  - S12 (2/4, 4/4): More 3D Graphics, Cameras (Cap. 9 pp. 275-283); Lab 8 Mario Kart, entrega 20/3 conforme o texto.
  - S13 (9/4, 11/4): Spring Break (como extraído).
  - S14 (16/4, 18/4): Physics and Collisions (Cap. 10, seções correspondentes aos slides).
  - S15 (23/4, 25/4): Lab 9 Parkour's Edge Part 1; Midterm Practice/Review; Midterm Exam II.
  - Sem número de semana nem data no texto, em sequência: Miscellaneous Topics (Cap. 6 pp. 183-190; Cap. 9 pp. 292-295; Cap. 11); Lab 10 Parkour's Edge Part 2 (entrega 10/4 pela coluna Due); Networked Multiplayer Games Basics; Lab 11 Parkour's Edge Part 3 (entrega 17/4); TBD; Lab 12 Parkour's Edge Part 4 (entrega 26/4); TBD; Tricks and Industry Advice. Lab 9 tem entrega 3/4 pela coluna Due.
  - Final: pelo calendário oficial; seção T/Th 19-21h: quinta 2 de maio, 19-21h.
- Labs e projetos: 12 labs, o que cada um constrói não é descrito além do nome: 1 Pong, 2 Asteroids, 3 Blocks, 4 Mario, 5 Zelda, 6 Pac-Man, 7 Space Tunnel, 8 Mario Kart, 9 a 12 Parkour's Edge partes 1 a 4.
- Provas: Midterm I, Midterm II e Final, todas cumulativas.
- Nota (pesos exatos): Lab Assignments (12 x 5%) 60%; Midterm Exam I 12.5%; Midterm Exam II 12.5%; Final Exam 15%; total 100%. Escala idêntica à de 2016 (93%+ A, ..., 65 e abaixo F; meio ponto arredonda para cima). Sem curva; sem extra credit.
- Regras: presença nas sessões de lab de quinta entra na nota, sem peso informado, com isenção mediante motivo documentado; faltas frequentes não são aceitas. Labs atrasados não são aceitos sem motivo satisfatório documentado. Prova perdida: só em circunstâncias extraordinárias. Colaboração e MOSS: iguais a 2016.
- Incoerências do texto: as datas de entrega não casam com as linhas dos labs (por exemplo Lab 8 "DUE 3/20" ao lado de uma semana de abril); "Spring Break" aparece em 9-11/4 quando o calendário salta de 7/3 para 19/3; da S15 em diante o texto perde datas e numeração.

### Syllabus Fall 2020

- URL: http://web.archive.org/web/20240616051122if_/https://web-app.usc.edu/soc/syllabus/20203/31872.pdf
- Semestre e professores: Fall 2020; três seções, todas online, T/Th: 17-18:50 Sanjay Madhav, 19-20:50 Clark Kromenaker, 10-11:50 Matt Whiting. Piazza para dúvidas; plantão e assistentes: "See Piazza" / TBD. (Seção 31872 pelo termo 20203; o syllabus não declara número de seção.)
- Descrição e objetivos: introdução às tecnologias e técnicas da indústria; programar vários jogos em C++, de 2D para 3D, com foco prático. Objetivos: sistemas centrais (renderização, entrada, som, colisão/física); matemática essencial; vários jogos em C++ individualmente; raciocínio crítico.
- Pré-requisito: CSCI 104L ou ITP 365.
- Livro obrigatório: Madhav, Sanjay. *Game Programming in C++*. Pearson. 2018. ISBN-10: 0134597206; leitura gratuita pela biblioteca da USC. Recomendados: não consta no syllabus.
- Ferramentas: slides e tarefas no Blackboard, aulas gravadas, discussão no Piazza, entrega em GitHub (o texto cita Bitbucket na seção "Course Notes" e GitHub na política de entrega: incoerência). Computador Windows ou macOS; empréstimo semanal no escritório do ITP (OHE 412); Linux sem suporte oficial. Linguagem C++; engine e bibliotecas: não consta no syllabus.
- Estrutura: aula na terça e lab passado na quinta; parte do lab vence no fim da quinta e a entrega final na quarta seguinte. Labs em aula têm CR/NC.
- Cronograma, na ordem do texto (as datas de aula saíram embaralhadas; só as entregas têm data confiável): Course Intro e Game Programming Basics (Cap. 1 pp. 1-14, 23-31) com Lab 1 Pong; Game Object Models e Vector Basics (Cap. 1 pp. 14-23; Cap. 3 sem dot/cross); Lab 2 Asteroids; More Vector Math, AABBs, Levels (Cap. 3); Lab 3 Blocks; Platforming e Basic Sounds; Lab 4 Mario; Graphics Basics e 2D Techniques (Cap. 2); Lab 5 Zelda; Artificial Intelligence (Cap. 4 pp. 91-116); Lab 6 Pac-Man; 3D Graphics and Transforms (Cap. 5 pp. 148-161); Lab 7 Space Tunnel; Midterm Practice/Review e Midterm online; More 3D Graphics, Cameras (Cap. 9 pp. 275-283); Lab 8 Mario Kart; Topics for Lab 9/10 (Cap. 10); Lab 9 Parkour's Edge Part 1; Graphics Topics, Collisions (Cap. 10); Lab 10 Parkour's Edge Part 2; Election Day sem aula; Lab 11 Parkour's Edge Part 3; Miscellaneous Topics, Getting Hired in the Game Industry (Cap. 6 pp. 183-190; Cap. 9 pp. 292-295; Cap. 11); Final Exam Practice/Review; Final Exam online.
- Entregas: Lab 1 26/8; Lab 2 2/9; Lab 3 9/9; Lab 4 16/9; Lab 5 23/9; Lab 6 30/9; Lab 7 14/10; Lab 8 21/10; Lab 9 28/10; Lab 10 4/11; Lab 11 13/11, todas às 23:59.
- Provas: um midterm e um final cumulativo, ambos online, em escala de 0 a 100. Data do final: não consta no syllabus (aparece só "FINAL").
- Nota: sem pesos percentuais. Labs em aula CR/NC; labs de casa avaliados por especificação, nota A, B, C ou F, corrigidos pelos TAs; nota inicial três dias após a entrega, com reentrega até a terça seguinte e aumento de no máximo uma letra (exceções caso a caso com motivo documentado). Nota final por critérios combinados; letras possíveis: A, A-, B+, B, B-, C+, C, C-, D e F. Exemplo de A: CR em pelo menos 9 de 11 labs em aula; B ou mais em todos os 11 labs; A em pelo menos 7 de 11 labs; média de provas de pelo menos 85%. A lista completa por letra ficaria no Blackboard (não consta no syllabus).
- Regras: entrega só vale pelo GitHub. Prova perdida: só em circunstâncias extraordinárias, com documentação. Colaboração: trabalho individual, MOSS, código parecido vai ao SJACS com F recomendado; discutir problemas específicos pode, olhar código alheio não. Não publicar material do curso (por exemplo em CourseHero).
- Incoerências do texto: caracteres de marcador de lista ilegíveis; a coluna de datas de aula não pôde ser reconstruída; a "Late Policy" só trata da regra de regrade, não de atraso em si.

---

## ITP 485 / TAC 485 Programming Game Engines (4 unidades)

### Syllabus mais recente: Spring 2025 (por completo)

- URL: http://web.archive.org/web/20250524194636if_/https://web-app.usc.edu/soc/syllabus/20251/32062.pdf
- Semestre e professor: Spring 2025; Matt Whiting; segunda e quarta 10:00-11:50, OHE 540; sala do professor RRB 221; plantão "TBA" (ver Piazza); email e Discord informados; dois Learning Assistants, ambos "TBD". O título no PDF ainda é "ITP 485".
- Descrição: exploração aprofundada da arquitetura de engines 3D: princípios de arquitetura de software no contexto de design de engine, subsistemas de uma engine real, arquiteturas de jogos lançados, e como o gênero afeta o design. Labs individuais.
- Catálogo: subsistemas de engine (renderização, áudio, colisão, física, modelos de mundo de jogo), arquitetura C++ em larga escala em contexto de jogos, pipelines de ferramentas.
- Objetivos: entender os componentes de engine; ser melhor engenheiro de jogos (engine, gameplay, ferramentas, UI); aumentar a chance de emprego como engenheiro de jogos. Ao final: conhecer os principais componentes de uma engine moderna; confiança em C++ e HLSL; avaliar desempenho de código do ponto de vista da máquina; aplicar shaders para efeitos específicos; depurar C++ de forma eficiente e independente; pesquisar a documentação online da API (DirectX11).
- Pré-requisito: ITP-380. Co-requisitos, matrícula concorrente e preparação recomendada: vazios.
- Livros: obrigatório *Game Engine Architecture, Third Edition*, Jason Gregory, ISBN-13 978-1138035454. Opcionais: *Real-Time Collision Detection*, Christer Ericson, ISBN-13 978-1-55860-732-3; *Effective C++ (3rd Edition)*, Scott Meyers, ISBN-13 978-0321334879.
- Tecnologia: ensinado exclusivamente em C++ com DirectX 11 no Windows e Visual Studio; HLSL para shaders; GitHub Classroom para labs; Gradescope ou Brightspace para provas e atividades em aula; Piazza. Precisa de máquina Windows; computadores na sala, laptops emprestados pelos departamentos CS ou ITP, e possivelmente um PC virtual online.
- Estrutura: os alunos constroem funcionalidades em uma engine simplificada, individualmente. Atividades em aula individuais, "open-book" (qualquer material, sem colaboração). Aulas "flipped" aparecem em verde no original, mas a cor não sobrevive na extração, então não dá para saber quais são.
- Labs: 11 labs individuais, cerca de 8 horas por semana fora da aula. Nomes (do cronograma): Lab01_MathLibrary, Lab02_Triangle, Lab03_Cube, Lab04_Texture, Lab05_Lighting, Lab06_Models, Lab07_Animation, Lab08_Collision, Lab09_Jobs, Lab10_NormalMap, Lab11_Bloom. O que cada um constrói além do nome: não consta no syllabus. Há também atividades In-Class numeradas (git repo, matrices, assembly1, assembly2, cache, pool, race conditions, GJK, Lab09 Profile, Toon) e At-Home em forma de quizzes (numeração par: 02, 04, 06, 08, 10, 12, 18, 20, 22, 24, 26).
- Cronograma (ordem e datas conforme o texto; a coluna lateral das semanas 10 a 16 saiu sem tópicos; ver incoerências):
  - Classe 1 (13/1): Introduction; In-Class 01 (git repo).
  - Classe 2 (15/1): Math Review; Assembly & SIMD; Lab01_MathLibrary; leituras §5.1-§5.5, 02_MathReview.pdf, §3.4, §4.10; In-Class 02 (matrices); At-Home 02.
  - 20/1: sem aula (Martin Luther King Day).
  - Classe 3 (22/1): Rendering 1; The C++ Compiler; Lab02_Triangle; In-Class 03 (assembly1); entrega Lab01_MathLibrary às 10h; At-Home 04; leitura §11.1.0-§11.1.2.4, 04_Rendering1.pdf.
  - Classe 4 (27/1): Rendering 2; Cache; Lab03_Cube; In-Class 05 (assembly2); leitura §2.2, §11.2.2, §11.2.4, 06_Rendering2.pdf; entrega Lab02_Triangle; At-Home 06.
  - Classe 5 (29/1): Texture Mapping; Lab04_Texture; Graphics Debugger; In-Class 07 (cache); leitura §3.3; entrega Lab03_Cube; At-Home 08.
  - Classe 6 (3/2): Lighting; Lab05_Lighting; leitura §11.2.5, 08_Texture.pdf.
  - Classe 7 (5/2): Serialization; Game Object Models; Lab06_Models; leitura §11.1.3, 10_Lighting.pdf, §7.2; entrega Lab04_Texture.
  - Classe 8 (10/2): Memory Allocators; leitura §16.1-§16.4, 12_GameObjects.pdf; entrega Lab05_Lighting; At-Home 10.
  - Classe 9 (12/2): Hardware & 3D Math; leitura §6.2, §3.3, §5.4, §5.7; At-Home 12.
  - Midterm Review com In-Class 13 (pool) e Midterm Exam; entrega Lab06_Models; 17/2 sem aula (President's Day). Classes 10 a 16 (19/2 a 12/3) aparecem só com número e data, sem tópico no texto extraído.
  - 17/3 a 19/3: Spring Recess.
  - Classe 17 (24/3): Animation 1 e 2 (leituras §12.1-§12.3, §12.4-§12.6, 18_Animmation2.pdf); Lab07_Animation; Scripting & Audio (§16.8-§16.9, §14.1-§14.4); In-Class 21 (race conditions); entrega Lab07_Animation; At-Home 18 e 20.
  - Classe 18 (26/3): Collision Detection; Lab08_Collision (leituras §13.3, §13.5, 20_Collision.pdf); Multithreading (§4.5-§4.9, §16.6-§16.7); In-Class 23 (GJK); entrega Lab08_Collision; At-Home 22.
  - Classe 19 (31/3): Profiling (§2.3, §10.8, 22_Profiling.pdf); Lab09_Jobs; entrega Lab09_Jobs; At-Home 24.
  - Classe 20 (2/4): GJK (§13.3.5.5); In-Class 24 (Lab09 Profile).
  - Classe 21 (7/4): Normal Maps (§11.3.1, 24_NormalMap.pdf); Lab10_NormalMap. Classes 22 a 24 (9/4 a 16/4) sem tópico legível.
  - Classe 25 (21/4): Networking; Post Effects (§11.2.7, §11.3.2-§11.3.4, 26_PostEffects.pdf); entrega Lab10_NormalMap; At-Home 26.
  - Classe 26 (23/4): Instances & Compute; Lab11_Bloom; In-Class 27 (Toon); entrega Lab11_Bloom.
  - Classe 27 (28/4): Final Review. Classe 28 (30/4): Final Exam; o texto diz que será em aula, na data atribuída, segunda 12 de maio, 8h.
- Provas: Midterm (no texto, após Midterm Review, perto de 17/2) e Final Exam; formato "closed-book" e abrangência: não consta no syllabus de 2025 (em 2022 constava).
- Nota (pesos exatos): In-Class & At-Home 18; Lab Assignments 40; Lab Conclusion Reports 2; Midterm 15; Final Exam 25; total 100. Escala: A 93-100; A- 90-92; B+ 87-89; B 83-86; B- 80-82; C+ 77-79; C 73-76; C- 70-72; D+ 67-69; D 63-66; D- 60-62; F 59 e abaixo. Meio ponto arredonda para cima (89,50% é A-; 89,49% é B+).
- Correção dos labs: pelos LAs; primeiro checam se funciona; não entregue no prazo ou não funcional = F (Zero, 0%); parcial = C (Revision Needed, 60%); se funciona razoavelmente, fazem code review de eficiência e legibilidade e dão C, B (Meets expectations, 80%) ou A (Exemplary, 100%). Em C ou B, o corretor dá notas de revisão; reentrega até 1 semana após o prazo original, e a última revisão vale.
- Regras: lab atrasado pode ser enviado até o prazo de 1 semana do regrade, com 20% de penalidade, sem estender o prazo de regrade; a penalidade de 20% vale para qualquer lab com nota inicial F. Na seção de política: 20% de redução para labs fora do prazo, e nenhum lab é aceito para regrade com mais de 2 semanas do prazo original. Tudo deve ser corrigido em até 1 semana do prazo. Em geral sem curva; "do-over" em casa para algumas atividades e provas, com peso igual ao original; extra credit em geral não oferecido. Prova perdida: só em circunstâncias extraordinárias e emergenciais, com documentação. Colaboração: labs individuais, nas atividades em aula qualquer referência vale mas colaboração não.
- Incoerências e trechos ilegíveis: classes 10 a 16 e 22 a 24 sem tópicos; o par aula/atividade das semanas 17 a 20 está desalinhado; "Page 6 of 5" e "7 of 5" nos rodapés; "Animmation2" no nome de arquivo de leitura é do original; "Discord: Matt Whiting#2805" no cabeçalho.

### Diferenças do Spring 2022

- URL: http://web.archive.org/web/20240526170822if_/https://web-app.usc.edu/soc/syllabus/20221/32062.pdf
- Semestre e professor: Spring 2022; Matt Whiting; MW 10:00-11:50, KAP 158; TA Yaorong Xie (contato por email); rodapé "Revised July 2016".
- Pré-requisito: ITP-380 (igual). Livros: igual, mesmos três títulos e ISBNs.
- Tecnologia: C++ com DirectX 11 e Visual Studio; no Mac só via Bootcamp (Parallels e VMware Fusion não funcionam), Windows via Dreamspark. Provas e quizzes em Gradescope ou Blackboard.

Tabela de evolução 2022 para 2025

| Item | Spring 2022 | Spring 2025 |
|---|---|---|
| Pesos | In-Class & At-Home 10; Labs 40; Midterm 20; Final 30 | In-Class & At-Home 18; Labs 40; Lab Conclusion Reports 2; Midterm 15; Final 25 |
| Escala de nota dos labs | Z 0%, R 60%, M 80%, E 100% | F 0%, C 60%, B 80%, A 100% |
| Objetivos | só a descrição do catálogo | objetivos explícitos, incluindo HLSL e DirectX11 |
| Provas | 2 provas abrangentes "closed-book" (midterm 2/3 e final) | midterm e final; sem a menção a "closed-book" |
| Regra de labs | "assignments build on previous one, late assignments cannot be accepted" (conflita com penalidade de 20%) | frase removida; penalidade de 20% explícita |
| Plataforma | Blackboard | Brightspace; possível PC virtual online |
| Labs e livro | 11 labs, mesmos nomes | igual |
| Cronograma | In-Class: git repo, matrices, assembly (2x); Multiplayer em 18/4 | In-Class: git repo, matrices, assembly1/2, cache, pool, race conditions, GJK, Lab09 Profile, Toon; Networking em lugar de Multiplayer |
| Final | texto diz "Monday Dec 13 8am" (data de outro semestre) | segunda 12 de maio, 8h |

Cronograma de 2022 nos tópicos (ordem do texto; as datas de entrega aproximadas são quintas): Introduction; Math Review; Assembly & SIMD; Rendering 1; The C++ Compiler; Rendering 2; Texture Mapping; Cache; Graphics Debugging; Lighting; Memory Allocators; Serialization; Game Object Models; Animation 1; Midterm Review; Midterm Exam (2/3); Animation 2; Hardware & 3D Math; Collision Detection; Multithreading; Profiling; Scripting & Audio; Normal Maps; GJK; Post Effects; Multiplayer; Instances & Compute; Final Review; Final Exam (27/4 pelo cronograma, mas o texto diz "Monday Dec 13 8am"). Labs Lab01_MathLibrary a Lab11_Bloom na mesma ordem de 2025, entrega a cada ~1 semana após o início do lab a partir de 26/1. O mapeamento exato tópico-data de 2022 saiu embaralhado no texto extraído.

---

## CSCI 426 Game Prototyping (único syllabus: Fall 2023)

- URL: http://web.archive.org/web/20241104110712if_/https://web-app.usc.edu/soc/syllabus/20233/30242.pdf
- Semestre e professor: Fall 2023; Andy Nealen; quartas 13:00-16:20, SCI 108; plantão TBD (Zoom informado); SA Amari King, plantão TBD. Dúvidas via Slack/Discord.
- Descrição e objetivos: projetar, programar e testar ideias de jogo rápido e com pouco esforço, aprendendo o que funciona; design experimental de jogos cobrindo sistema, controle, visuais, áudio e tema. Muitos protótipos focados em Unity. Combina tecnologia, design e filosofia da criação de jogos contemporâneos.
- Público: quem quer aprender práticas e princípios de design em um semestre. Protótipos semanais em duplas e um projeto final em equipe.
- Pré-requisitos: nenhum formal; precisa saber programar o básico; habilidade artística e familiaridade com Unity são pontos a favor.
- Livros: não há livro; leituras de artigos sobre design experimental, game feel, teoria de jogos e de sistemas, e análises de jogos como Getting Over It, Desert Golfing, Spelltower, Super Hexagon, Spelunky, Osmos, Canabalt, Flappy Bird e Tetris. Lista de jogar e ler "será fornecida e expandida". Recomendados: não consta no syllabus.
- Engine e ferramentas: Unity (demos e código de demo fornecidos). Linguagem: não consta no syllabus (implícito C# do Unity, mas o texto não diz). Bibliotecas: não consta no syllabus. Comunicação: Slack/Discord.
- Estrutura: cada aula tem palestra curta, apresentações dos alunos, crítica e discussão, e termina com o prompt da semana seguinte. 8 protótipos nas primeiras 10 semanas, em duplas rotativas (fase de protótipo); depois equipes de ~4 alunos em torno dos melhores protótipos, com ciclo final de polimento de 4 semanas (fase de produção). Expectativa de 10 horas por semana fora da aula.
- Cronograma:
  - S1 (23/8): 00 Introduction; Prototype 0 atribuído (primeiros passos no Unity e exploração).
  - S2 (30/8): 01 Game Feel; Prototype 0 apresentado (opcional), Prototype 1 atribuído. Bloco BASICS.
  - S3 (6/9): 02 Mechanics + Characteristics; Prototype 1 apresentado, Prototype 2 atribuído.
  - S4 (13/9): 03 Input + Control; Prototype 2 apresentado, Prototype 3 atribuído.
  - S5 (20/9): 04 Systems + Balance (bloco ADVANCED); Prototype 3 apresentado, Prototype 4 atribuído.
  - S6 (27/9): 05 Discretization; Prototype 4 apresentado, Prototype 5 atribuído.
  - S7 (4/10): 06 Procedurality + Randomness; Prototype 5 apresentado, Prototype 6 atribuído.
  - S8 (11/10): 07 Accessibility + Semiology (bloco APPLIED); Prototype 6 apresentado, Prototype 7 atribuído.
  - S9 (18/10): 08 Difficulty + Obfuscation; Prototype 7 apresentado, Prototype 8 atribuído.
  - S10 (25/10): 09 Pitching + Other (bloco PITCH + POLISH); Prototype 8 apresentado, pitch de protótipo atribuído.
  - S11 (1/11): pitches, votação e formação de equipes.
  - S12 (8/11): Team presentation 1; Team presentation 2 atribuída.
  - S13 (15/11): Team presentation 2; apresentação final atribuída.
  - 22/11: Thanksgiving Break.
  - S14 (29/11): Final presentation.
  - Tópicos citados como possíveis: prototipagem, abstração visual, game feel, design de sistemas, feedback loops, estratégia e destreza, incerteza e sorte, controle e animação baseados em física, complexidade, padrões de design, acessibilidade e percepção, semiologia dos gráficos, dificuldade e balanceamento, fontes de criatividade, métodos de IA e PCG, características dos jogos, design de interação. Leitura por semana: não consta no syllabus além da lista geral.
- Projetos: 8 protótipos de jogo (o conteúdo é o design prompt de cada semana, que não consta no texto); projeto final em equipe de 4 a 6, polimento de um dos protótipos; apresentação final de cada equipe e de cada membro; post-mortem de 2 páginas na semana seguinte à apresentação (finals week).
- Provas: não há prova escrita; só a apresentação final e o post-mortem.
- Nota (pesos exatos): Prototypes 70% (dos 8 entregues, contam os 6 melhores); Final Project/Polish 20%; Class Participation 10%. O professor reserva o direito de ajustar a escala; contestação de nota em até 7 dias após a publicação. Escala de letras: não consta no syllabus.
- Regras: política de presença do IMGD: chegar mais de 5 minutos atrasado a três aulas, mais de 10 minutos a uma só, ou sair mais cedo, conta falta (sem permissão prévia); três ou mais faltas baixam a nota em um ponto inteiro (por exemplo A para B); cinco ou mais, o professor pedirá que o aluno abandone o curso. Atraso de entrega: não consta no syllabus. Colaboração: trabalho individual salvo permissão; suspeita de desonestidade vai ao Office of Academic Integrity, com F no curso como penalidade que costumam sugerir.
- Incoerências: o texto diz "weekly rotating teams of two" nas primeiras 10 semanas mas o cronograma tem 9 prompts numerados e Prototype 0 opcional (a conta de 8 protótipos vale com Prototype 1 a 8); "Exams" descreve apresentação final, não prova.
