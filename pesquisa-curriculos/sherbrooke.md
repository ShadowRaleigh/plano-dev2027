# Université de Sherbrooke - DESS (2e cycle) en développement du jeu vidéo (CeFTI, Campus de Longueuil)

Data da coleta: 2026-11-27. Programa de PÓS-GRADUAÇÃO profissional (30 cr.), não graduação; escolhido como contraponto técnico/engenharia porque publica planos de curso completos (semana a semana, bibliografia). Fontes oficiais.

## 1. Visão geral
- 30 créditos, 2º ciclo, tempo integral, ingresso no outono, Campus de Longueuil. Admissão: diploma de 1º ciclo em informática/afim, média >= 2,7/4,3 e entrevista. Todos os 13 cursos são obrigatórios. Fonte: https://www.usherbrooke.ca/admission/programme/553/diplome-detudes-superieures-specialisees-de-2e-cycle-en-developpement-du-jeu-video/
- Objetivos (resumo da página): métodos e ferramentas para especificar, projetar e implementar jogos; aprofundamento em infografia, processamento de imagem/áudio, animação 3D, IA, jogabilidade, programação distribuída; prática da indústria; gestão de projeto; trabalho em equipe e comunicação.
- Pressupõe C++ forte (INF706, INF709 exigem). Engine: Unreal Engine (UE4 em 2019; UE5 em 2023); áudio Wwise; Visual Studio 2022; GitLab da universidade; serviço back-end em .NET Core (INF714).
- Distribuição por sessão (outono / inverno): sessão não listada pela página do programa; o plano INF710 (Hiver 2023) indica as matérias do inverno: INF708, INF709, INF711, INF712, INF713, INF714 (cursando com o projeto); as do outono incluem INF700, INF704, INF706, INF707 (planos datados Automne), INF737 e INF781 (Automne). Pré-requisito do INF710: 12 créditos do diploma.

## 2. Grade (todos obrigatórios)
| Código | Título | Créditos |
|---|---|---|
| INF700 | Introduction à l'industrie du jeu vidéo | 2 |
| INF704 | Gestion de projets en jeu vidéo | 2 |
| INF706 | Concepts mathématiques et physiques appliqués en jeu vidéo | 2 |
| INF707 | Éléments fondamentaux d'infographie en jeu vidéo | 2 |
| INF708 | Processus de production d'un jeu vidéo | 2 |
| INF709 | Concepts spécialisés de programmation en jeu vidéo | 2 |
| INF710 | Projet intégrateur en jeu vidéo | 6 |
| INF711 | Veille technologique en jeu vidéo | 1 |
| INF712 | Jouabilité en jeu vidéo | 1 |
| INF713 | Intégration des médias numériques en jeu vidéo | 2 |
| INF714 | Programmation distribuée | 2 |
| INF737 | Conception orientée objet avancée | 3 |
| INF781 | Intelligence artificielle appliquée | 3 |

## 3. Ementas
Descrições oficiais curtas: a página do programa não traz; as fichas individuais https://www.usherbrooke.ca/admission/fiches-cours/INFxxx não foram lidas. Os planos de curso do anexo (seção 7) contêm descritores/objetivos oficiais de cada curso. Resumo:
- INF700: introdução à indústria (conferências de profissionais) + primeiro protótipo de jogo (C/ elementos infográficos, matemáticos, físicos); aprovado/reprovado.
- INF704: gestão de projeto, ciclo de vida, Agile/Scrum/Lean-Kanban, equipe, risco, comunicação, liderança; atividades de team charter e retrospectivas.
- INF706: vetores, matrizes, quaternions, geometria 3D, interpolação/splines, aritmética binária/float, física (movimento, forças, energia, momento angular), simulação discreta, resposta a colisões; PhysX.
- INF707: pipeline gráfico 3D interativo: visualização, parâmetros 3D, objetos, GPU e remoção de superfícies ocultas, iluminação, texturas, importação de meshes, pós-processamento 2D.
- INF708: arquitetura de software para jogos, estrutura de engines, pipeline de assets, controle de versão; game jam de 1 semana em Unreal.
- INF709: C++ avançado: concorrência, otimização, cache, layout de dados (AoS vs SoA), type erasure, tipos soma/produto, smart pointers, estruturas híbridas, pooling.
- INF710: projeto integrador em equipe (6 cr.).
- INF711, INF712 (jogabilidade: game design, UI/UX, arquitetura de gameplay, data-driven, aleatoriedade), INF713 (áudio/imagem digital, compressão, Wwise), INF714 (serviços online distribuídos, back-end, bancos distribuídos, dedicated server, analytics), INF737 (OO avançado), INF781 (IA: FSM, HFSM, behavior trees, pathfinding, planejamento).

## 4. Livros e bibliografia (extraídos dos planos)
- INF700: Jason Gregory, Game Engine Architecture, 3e éd., CRC Press, 2018 (sugerido).
- INF704: Peopleware (DeMarco e Lister); Test Driven Development By Example e Extreme Programming Explained (Kent Beck); Balancing Agility and Discipline (Boehm e Turner); The Mythical Man-Month (Brooks); Agile Software Development (Cockburn); Refactoring (Martin Fowler); Facts and Fallacies of Software Engineering (Glass); Agile Project Management (Highsmith); Lean Software Development (Poppendieck); Agile Software Development with Scrum e Agile Project Management with Scrum (Schwaber); Harvard Business Essentials (Giving Feedback, Giving Presentations, Managing Time).
- INF706: Eric Lengyel, Mathematics for 3D Game Programming and Computer Graphics, 3rd ed., 2011 (referência principal).
- INF707: Akenine-Möller, Haines, Real-Time Rendering (4th ed.); Frank Luna, Introduction to 3D Game Programming with DirectX 12.0.
- INF708: Robert Nystrom, Game Programming Patterns (obrigatório); Gregory, Game Engine Architecture (sugerido).
- INF712: Jesse Schell, The Art of Game Design: A Book of Lenses; Nystrom, Game Programming Patterns; Ernest Adams, Fundamentals of Game Design.
- INF713: Real-Time Rendering (4th ed.); Eric Lengyel, Foundations of Game Engine Development Vol. 2: Rendering (ver anexo para a lista completa).
- INF781: Ian Millington e John Funge, Artificial Intelligence for Games (3e éd., CRC Press, 2019); Howard Selina e Henry Brighton, L'intelligence artificielle en image (EDP Sciences, 2015).
- INF709 e INF737 (C++ avançado; INF737 usa C++20): Nicolai Josuttis, C++17 - The Complete Guide e The C++ Standard Library 2nd ed.; Vandevoorde/Josuttis, C++17 Templates - The Complete Guide (INF709); Scott Meyers, Effective C++ / Effective Modern C++ / Effective STL; Herb Sutter, Exceptional C++; Alexandrescu, Modern C++ Design; Sutter e Alexandrescu, C++ Coding Standards; Anthony Williams, C++ Concurrency in Action (INF709); Bjarne Stroustrup, The C++ Programming Language; Klaus Iglberger, C++ Software Design (INF737).
- INF714: sem livros; usa .NET Core/ASP.NET Core, nuvem e UE4 (ver anexo).

## 5. Estrutura de projetos
- INF700 (outono): primeiro jogo/protótipo em equipe, orientado por INF706/INF707, apresentação final (aprovado/reprovado, avaliação individual).
- INF708: game jam individual/equipe de uma semana em Unreal (mecânicas de gameplay).
- INF710 Projet intégrateur (inverno, 6 cr., 6 h/semana de reunião + 18 h de trabalho pessoal): UM jogo em equipe, integrando os cursos das duas sessões; avaliação: o plano lista entre outros 'Intelligence artificielle 20%' e 'Suivi et gestion de projet 30%' (restante por professor de cada curso; ver anexo), UE5, Wwise, GitLab; música composta por estudantes da escola de música. Apresentação a representantes da indústria.
- Total: 1 projeto integrador principal + protótipo de outono + game jam.

## 6. Fontes
- https://www.usherbrooke.ca/admission/programme/553/diplome-detudes-superieures-specialisees-de-2e-cycle-en-developpement-du-jeu-video/ (oficial)
- https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF700.pdf ... PDC_INF781.pdf (oficial, 13 planos)
- https://www.usherbrooke.ca/cefti/programmes-etudes/jeu-video (oficial, não detalhado)

## 7. Anexo - texto dos planos de curso (extraído dos PDFs; texto de plágio/contatos removido)

### INF700 - Introduction à l'industrie du jeu vidéo (2 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF700.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Faculté des sciences
Centre de formation en technologies de l’information
Plan de cours
Cours : INF700 – Introduction à l'industrie du jeu vidéo
Trimestre : Automne 2021
Enseignant : Vincent Echelard
1. Mise en contexte
Bien que faisant partie du secteur du développement logiciel, l’industrie du jeu vidéo
possède ses propres règles, conventions et façons de fonctionner. Les informaticiennes
et les informaticiens issus des programmes universitaires de premier cycle doivent
acquérir un important complément de formation avant de pouvoir intégrer efficacement
les équipes de développement du jeu vidéo. Le diplôme d'études supérieures spécialisées
de 2e cycle en développement du jeu vidéo a pour fonction de compléter la formation de
ces informaticiens pour faciliter leur intégration dans l’industrie.
2. Place du cours dans le programme
Ce cours s’inscrit dans le programme du diplôme d'études supérieures spécialisées de 2e
cycle en développement du jeu vidéo. Il a pour but de développer chez les étudiants et
les étudiantes une connaissance générale de l’industrie du jeu vidéo par l’intermédiaire
de rencontres organisées avec des professionnels de l’industrie et par la réalisation d’un
premier projet de développement de jeu.
3. Descripteur du cours
Ce cours initie l’étudiante et l’étudiant aux particularités et au fonctionnement de
l’industrie du jeu. L’étudiant sera mis en contact avec des professionnels de l’industrie du
jeu vidéo, principalement par l’intermédiaire de conférences. De plus l’étudiant sera
amené à participer à la conception et à la réalisation d’un jeu vidéo.
4. Objectifs spécifiques
À la fin de cette activité pédagogique, l’étudiant sera capable de :
• d’identifier les principaux protagonistes de cette industrie ;
• d’entrevoir les principaux métiers de ce milieu ;
• de connaître le processus de conception et de réalisation d’un jeu ;
• de reconnaître l’importance de la veille technologique dans le monde du jeu.
INF700 Page 1
Vincent Echelard version 2021-09-03
5. Contenu
Contenu théorique
• Fondement de l’industrie du jeu vidéo
• Métiers du jeu vidéo
• Processus de conception et de réalisation d’un jeu
Contenu pratique
• Établir des liens avec des professionnels de l’industrie du jeu vidéo
• Développer un prototype de jeu vidéo de base incluant des éléments
infographiques, mathématiques et physiques
• Développer ses aptitudes pour le travail d’équipe ainsi que la communication orale
et écrite
6. Approche pédagogique préconisée
Le cours se divisera en deux groupes d’activités. Celles liées à la découverte de
l’industrie et celles liées à la conception et à la réalisation d’un jeu vidéo.
Pour ce qui est de la portion du cours liée à la découverte de l’industrie, il y aura un
total de quatre à six activités. Celles-ci permettront aux étudiantes et aux étudiants
de développer leur connaissance de l’industrie. La plupart du temps, ces activités
seront des conférences présentées par des professionnels de l’industrie, mais elles
pourraient également prendre la forme de visite de studio ou autre. Les conférenciers
offriront, par leur prestation, un transfert de connaissances unique du milieu.
Habituellement, une période de questions suivra la présentation du conférencier.
Pour ce qui est de la portion du cours liée à la conception et à la réalisation d’un jeu
vidéo, elle se fera en lien avec les cours INF 706 (Concepts mathématiques et
physiques appliqués en jeu vidéo) et INF 707 (Éléments fondamentaux d'infographie
en jeu vidéo). Il y aura un total de cinq séances qui seront réservées dans le calendrier
de la session. Les quatre premières viseront à définir le projet et à compléter la
formation des étudiants sur certains aspects techniques, tandis que la dernière sera
réservée à la présentation finale du projet.
INF700 Page 2
Vincent Echelard version 2021-09-03
7. Calendrier des conférences
Date (*) Thématique / animateur
2021-09-30 Programmation Gameplay / Steve Lalancette
2021-10-07 Studio Indépendant / Kim Berthiaume
2021-10-14 Musique du jeu vidéo / Maxime Goulet
2021-10-22 Direction Technique Level Design / Mateo Lopez
2021-10-28 CTO / Andréane Meunier
(*) Ces dates pourraient changer.
8. Calendrier des séances liées au projet d’automne
Date (*) Thématique / animateur
Présentation du projet et aspects techniques
2021-10-27
Pierre-André Gagnon ou Mykel Leclerc Brisson
Aspects techniques
2021-11-16
Pierre-André Gagnon ou Mykel Leclerc Brisson
Aspects techniques
2021-11-30
Pierre-André Gagnon ou Mykel Leclerc Brisson
Présentation finale
2021-12-17
P.-A. Gagnon, M. Leclerc Brisson et V. Echelard
(*) Ces dates pourraient changer.
INF700 Page 3
Vincent Echelard version 2021-09-03
9. Évaluation de l’apprentissage
Modalités d’évaluation
Ce cours est de type « Réussite ou échec ». Pour obtenir la mention « Réussite »,
les étudiantes et les étudiants devront satisfaire aux critères énoncés ci-dessous :
• Être présent de façon active à toutes les conférences (les absences pour
cause de force majeure seront évaluées par la direction du CeFTI).
• Remplir les grilles d’autoévaluation demandées concernant la gestion du
projet et la réalisation technique.
• Participer de façon active aux différentes phases du projet d’automne
(les étudiants devront effectuer leur juste part du travail)
• Remettre un projet fonctionnel qui correspond aux critères techniques
énoncés par les enseignants.
Bien qu’il s’agisse d’un projet en équipe, l’évaluation reste individuelle.
Un document dont le texte et la structure se rapportent à des textes intégraux tirés d’un livre,
d’une publication scientifique ou même d’un site Internet doit être référencé adéquatement. Lors
de la correction de tout travail, individuel ou de groupe, une attention spéciale sera portée au
activité pédagogique et b) l’attribution de la note E ou de la note 0 pour un travail, un examen ou
l’enseignement de la Faculté des sciences.
11. Contact électronique
12. Bibliographie (lecture suggérée)
J. Gregory, Game Engine Architecture, 3e édition éd., CRC Press, 2018.
INF700 Page 4
Vincent Echelard version 2021-09-03
```

### INF704 - Gestion de projets en jeu vidéo (2 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF704.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Plan de cours INF 704 – Gestion de projets en jeu vidéo Automne 2023
Département d’informatique
INF 704 — Gestion de projets en jeu vidéo (2-0-4)
Plan de cours
Automne 2023
Enseignants :
Michel Céré Jean-Pierre Parra
Site du cours : https://moodle.usherbrooke.ca/
Disponibilité : Information disponible sur Moodle
Responsable(s) : Vincent Échelard
Horaire : Groupe 1 : Exposé magistral : les lundis de 16h30 à 19h20
Ou les vendredis de 9h à 11h50
Ateliers : un samedi aux 3 sem. de 9h à 13h à déterminer
Description officielle de l’activité pédagogique1
Cibles de formation : Connaître les principes de base du travail en équipe et de la gestion de projets.
Contenu : Processus de développement de logiciel. Cycle de vie du logiciel. Développement en mode
projet. Gestion d'équipe. Techniques de planification personnelle. Gestion du stress.
Communication orale et écrite. Mandat de gestion de projet de l’activité synthèse dans le
cadre de l'activité pédagogique INF 704.
Crédits 2
Organisation 3 à 6 heures d’exposé magistral par semaine
3 à 4 heures d’atelier pratique sous forme de coaching / rétrospective aux 3 à 4 semaines
1 à 2 heures de préparation pour les ateliers de coaching / rétrospective aux 3 à 4 semaines
Particularités Aucune
1
https://www.usherbrooke.ca/admission/fiches-cours/INF704
1
Plan de cours INF 704 – Gestion de projets en jeu vidéo Automne 2023
1 Présentation
1.1 Mise en contexte
Ce cours est une introduction à des outils de gestion et technique utile dans le cadre d‘activités de l’industrie du
développement du jeu vidéo. Ce cours présume chez l’étudiante ou l’étudiant une connaissance minimale des
technologies de l’information. Il s’agit d’un cours obligatoire de trois (3) crédits, destiné aux personnes inscrites au
Diplôme en développement du jeu vidéo.
La gestion de projets sert à encadrer les activités liées au développement logiciel. Dans le domaine du jeu vidéo, cela
sert également à structurer les interactions entre les différents corps de métier que ce soit de la programmation à la
conception de jeux en passant par la production d’images animées.
1.2 Place du cours dans le programme
Il n’y a aucun préalable formel pour ce cours.
Les notions introduites dans ce cours serviront directement lors de l’activité d’intégration « INF 793 - Activité
d’intégration en jeu vidéo ».
La formation sur le fonctionnement et la gestion de projets reçue dans le cours constitue l’un des éléments essentiels
à la compréhension de l’interdépendance des autres cours du programme entre eux. Il vise également à donner un
aperçu des projets de développement tels qu’ils sont vécus et gérés dans l’industrie du jeu vidéo.
1.3 Objectifs généraux
Ce cours est une introduction aux différents concepts associés à la gestion de projets appliquée aux technologies de
l’information. Un parallèle est réalisé avec l’industrie du jeu vidéo.
Ce cours introduit le génie logiciel en présentant les principes directeurs de plusieurs normes de l’industrie.
De plus, ce cours propose de donner à l’étudiante ou l’étudiant la connaissance des principes de base du travail en
équipe et de la gestion de projet.
1.4 Objectifs spécifiques
Énumération d’une liste d’objectifs qui devront être atteints à la fin du cours. Un lien devra être établi entre ces
objectifs et le contenu du cours.
À la fin de cette activité pédagogique, l’étudiante ou l’étudiant sera capable :
1. connaîtra la définition d’un projet, les caractéristiques propres à un projet et le rôle joué par les projets dans
la gestion des organisations.
2. connaîtra les concepts reliés à la gestion de projets et les phases du cycle de vie de gestion de projet.
3. aura pris conscience de la nécessité de suivre et de contrôler un projet pendant son exécution et connaîtra les
principes devant guider l’élaboration d’un système de suivi et de contrôle d’un projet.
4. connaîtra les grands principes appliqués du génie logiciel à partir de méthodes découlant de modèle tel que
le SEI.
5. connaîtra l’approche pratique « Agile » et les principaux outils proposés par les méthodes de développement
tel que « SCRUM » et « Lean/Kanban ».
6. aura développé une familiarité avec le contexte du jeu vidéo dans ses dimensions technologiques et
administratives.
7. aura approfondi ses connaissances sur les modes de gestion des projets de jeux vidéo.
2
Plan de cours INF 704 – Gestion de projets en jeu vidéo Automne 2023
8. sera capable de développer sa capacité de travail en équipe, de même que son expression orale et écrite, de
façon à assurer une communication efficace.
2 Organisation
2.1 Méthode pédagogique
Leçons magistrales, conférence et exercices en classe (participation active) 30h (approx.)
Activités de Charte d’équipe et de rétrospective 15h (approx.)
Examens, quizz et préparation des activités 10h (approx.)
2.2 Calendrier du cours approximatif et contenu détaillé
Prendre note que l’ordre des séances et les thèmes abordées peuvent être sujet à changement selon la disponibilité
des enseignants
Séances Date Thèmes Enseignant
1 2023-08-28 (L) Introduction à la gestion de projet Michel Céré / Jean-Pierre Parra
2 2023-09-08 (V) Concepts généraux de l’agilité Michel Céré
3 2023-09-15 (L) Cycle de vie Jean-Pierre Parra
4 2023-09-22 (V) La gestion de projet dite agile Michel Céré
5 2023-09-29 (L) Gestion de la portée Jean-Pierre Parra
6 2023-10-06 (V) Gestion d’équipe Michel Céré
7 2023-10-13 (V) Gestion de la communication Michel Céré
8 2023-10-20 (L) Dimensionnement / Gestion de risque Jean-Pierre Parra
2023-10-27 (L) Gestion de produit | Intégration continue |
9 Amélioration continue | Spotify (Usine à billes)
Jean-Pierre Parra
10 2023-11-03 (V) Leadership Michel Céré
Sept. 2023 Activité : Charte d’équipe Michel Céré / Jean-Pierre Parra
Oct. 2023 Activité : Rétrospective Michel Céré / Jean-Pierre Parra
Nov. 2023 Activité : Rétrospective Michel Céré / Jean-Pierre Parra
Activité : Rétrospective ou
Déc. 2023 Michel Céré / Jean-Pierre Parra
Rencontres de coaching individuelles
(V) Les cours sont données les vendredis matin de 9h à 11h50
(L) Les cours sont données les lundis soir de 16h30 à 19h20
2.3 Évaluation
Préparation aux activités: 20 %
Participation aux activités 2: 20 %
Examen final et/ou quiz : 60 %
2
La participation de l’étudiante ou de l’étudiant lors des rétrospectives sera évaluée notamment par la pertinence de
ses interventions, de l’écoute et du respect portés à l’égard des autres et de l’authenticité de ses propos.
3
Plan de cours INF 704 – Gestion de projets en jeu vidéo Automne 2023
Conformément aux articles 36, 37 et 38 du règlement facultaire d’évaluation des apprentissages, l’enseignant peut
3
retourner à l’étudiante ou à l’étudiant tout travail non conforme aux exigences quant à la qualité de la langue et aux
normes de présentation.
L’examen final est une évaluation de type individuelle d’une durée de 3 heures environ à la 13e semaine qui
comptera pour soixante pour cent (60 %) de la note individuelle de l’étudiante ou de l’étudiant. Les questions seront
de type : choix multiple, développement court et long.
La formule quiz sera administrée en ligne et en début de cours suivant la matière présentée la ou les semaines
précédentes.
Lors d’une évaluation, plusieurs réponses sont parfois possibles selon le contexte, toutefois vous devez sélectionner
la meilleure réponse possible.
L’évaluation de l’ensemble des travaux et de l’examen est réalisée par les enseignants : Michel Céré et Jean-Pierre
Parra. La correction des travaux et des examens est, entre autres, basée sur le fait que chacune de vos réponses est :
- claire, c.-à-d. lisible et compréhensible pour le correcteur;
- précise, c.-à-d. la méthodologie utilisée est expliquée;
- exacte ou sans erreur;
- complète, c.-à-d. toutes les étapes sont présentes;
- concise, c.-à-d. la méthode de résolution est la plus simple.
Toute modification reliée à une date de remise doit avoir été acceptée par le groupe et la direction du CeFTI dans un
délai plus grand qu’une semaine avant l’échéance de la remise.
à de graves sanctions dont automatiquement un zéro (0) au devoir ou à l’examen en question.
Ceci n’indique pas que vous n’ayez pas le droit de coopérer entre deux équipes tant que la rédaction finale des
demander à l’équipe d’expliquer les notions ou le fonctionnement du code qu’il considère comme étant plagié. En
cas de doute, ne pas hésiter à demander conseil et assistance à l’enseignant afin d’éviter toute situation délicate par
la suite.
2.4 Échéancier des travaux
TP Pondération Remise
1 5% La veille de la rencontre en septembre
2 5% La veille de la rencontre en octobre
3 5% La veille de la rencontre en novembre
4 5% La veille de la rencontre en décembre
Directives particulières
Afin de se préparer aux activités, l’étudiante ou l’étudiant doit, directement sur Moodle, indiquer en ses propres mots :
o Quelles actions devaient être réalisées au cours des semaines précédentes (s’il y a lieu) en indiquant
l’échéancier, les étapes réalisées ou à réaliser, l’état d’avancement, etc.?
o Quels éléments ont permis à l’équipe de progresser dans l’atteinte des objectifs?
3
http://www.usherbrooke.ca/sciences/intranet/informations-academiques/reglement-devaluation/
4 http://www.usherbrooke.ca/programmes/references/reglement/
4
Plan de cours INF 704 – Gestion de projets en jeu vidéo Automne 2023
o Quels éléments ont favorisé la coopération et la collaboration au sein de l’équipe?
o Comment sa participation a aidé l’équipe concernant les deux questions précédentes?
o Qu’est qui doit être amélioré par l’étudiante ou l’étudiant? La participation de l’étudiante ou de
l’étudiant lors des rétrospectives sera évaluée notamment par la pertinence de ses interventions, de
l’écoute et du respect portés à l’égard des autres et de l’authenticité de ses propos.
Selon le règlement complémentaire des études, section 4.2.35, l'utilisation d'ordinateurs, de cellulaires ou de tablettes
pendant une prestation est interdite à condition que leur usage soit explicitement permis dans le plan de cours.
Dans ce cours le règlement 4.2.3 s'applique à moins d'avoir obtenu personnellement l'autorisation du professeur. Cette
permission peut être retirée en tout temps, si l'appareil n'est pas utilisé uniquement à des fins d'apprentissage ou si
l’usage entraîne des abus.
Tel qu'indiqué dans le règlement universitaire des études, section 4.2.3 6, toute utilisation d'appareils de captation de
la voix ou de l'image exige la permission du professeur.
Note : L'utilisation du courrier électronique est recommandée pour poser vos questions.
3 Matériel pour le cours
Le livre de Clinton Keith, Agile Game Development [13], servira principalement de référence pour le cours.
5 http://www.usherbrooke.ca/sciences/intranet/informations-academiques/reglement-devaluation/
6 http://www.usherbrooke.ca/programmes/references/reglement/
5
Plan de cours INF 704 – Gestion de projets en jeu vidéo Automne 2023
4 Documentation et références
[1] Demarco, Tom et Lister, Timothy. Peopleware: Productive Projects and Teams. New York, Dorset House, 2e édition,
1999, 248 pages.
[2] Project Management Institute (PMI) Guide du référentiel des connaissances en gestion de projet, 2003, 219 pages
[3] Basque, Richard. CMMI Un itinéraire fléché vers la Capability Maturity Model Integration, Paris, Dunod, 2004, 198
pages.
[4] Beck, Kent. Test Driven Development By Example. Boston, Addison-Wesley, 2003, 220 pages.
[5] Beck, Kent. Extreme Programming Explained. Embrace Change. Boston, Addison-Wesley, Deuxième édition, 2004,
189 pages.
[6] Boehm, Barry et TURNER, Richard. Balancing Agility and Discipline, Boston, Addison-Wesley, 2004, p. 56.
[7] Brooks, Frederick P. JR. The Mythical Man-Month, Boston, Addison-Wesley, Anniversary Edition, 1995, 322 pages.
[8] Cockburn, Alister. Agile Software Development. Boston, Addison-Wesley, 2002, 278 pages.
[9] Fowler, Martin. Refactoring. Improvint The Design Of Existing Code. Reading, Massachusetts, Addison-Wesley, 1999,
431 pages.
[10] Glass, Robert L. Facts and Fallacies of Software Engineering. Boston, Addison-Wesley, 2003, 195 pages.
[11] Gray, Clifford F., Larson Erik W., Project Management The managerial process, New York, McGraw-Hill Irwin, 3e
édition, 574 pages.
[12] Highsmith, Jim. Agile Project Management. Boston, Addison-Wesley, 2004, 277 pages.
[13] Keith, Clinton. (2020). Agile game development: iterative, lean, and scaled practices for game development (2e éd.).
Hoboken : Pearson Education, Inc.
[14] Larman, Craig. Agile & Iterative Development: A Manager’s Guide. Giving Presentations, Harvard Business School
Press, Mcgraw-Hill, 2007, 96 pages
[15] Poppendieck, Mary et Poppendieck, Tom. Lean Software Development: An Agile Toolkit. Boston, Addison-Wesley,
2003, 203 pages, ISBN : 0-321-15078-3.
[16] Schwaber, Ken et Beedle, Mike. Agile Software Development With Scrum. Upper Saddle River, Prentice-Hall, 2001,
158 pages.
[17] Schwaber, Ken. Agile Project Management With Scrum. Redmond, Microsoft Press, 2003, 165 pages.
[18] Turner, Richard. Using CMMI to Balance Agile and Plan-driven Methods, Defense Technical Information Center
Code, http://www.dtic.mil/ndia/2003CMMI/Turner.ppt, 18 juillet 2005.
[19] Luecke, Richard, Manager’s Toolkit. Boston, Harvard Business Essentials, 2004, 325 pages.
[20] Giving Feedback, Harvard Business School Press, Mcgraw-Hill, 2006, 75 pages
[21] Giving Presentations, Harvard Business School Press, Mcgraw-Hill, 2007, 96 pages
[22] Managing Time, Harvard Business School Press, Mcgraw-Hill, 2006, 94 pages
6
Plan de cours INF 704 – Gestion de projets en jeu vidéo Automne 2023
7
Plan de cours INF 704 – Gestion de projets en jeu vidéo Automne 2023
8
```

### INF706 - Concepts mathématiques et physiques appliqués en jeu vidéo (2 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF706.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Faculté des sciences
Centre de formation en technologies de l’information
Plan de cours
Cours : INF 706 – Concepts mathématiques et physiques appliqués en jeu vidéo
Trimestre : Automne 2021
Enseignant : Pierre-André Gagnon
Mise en contexte
Même si les jeux vidéo créent des univers parfois très différents de notre réalité, leurs
participants s'attendent à ce qu'un ensemble de règles fondamentales soient respectées. Par
exemple, on s'attend à ce que les objets qui se touchent entrent en collision, que les
projectiles suivent une trajectoire physiquement plausible, qu'un personnage doive être dans
le champ de vision d'un autre pour être vu. Par ailleurs, la physique et les mathématiques ne
sont pas seulement des éléments clefs du comportement d'un jeu. Ce sont également des
outils fondamentaux dans la résolution de problèmes qui englobent la réalisation d'un jeu. Ce
cours se veut un apport dans les domaines de la physique et des mathématiques inhérents au
développement d'un jeu vidéo.
Place du cours dans le programme
Ce cours s’inscrit dans le programme du Diplôme d’études supérieures spécialisées de 2e cycle
en développement du jeu vidéo. Cette activité pédagogique vise à mieux outiller l’étudiant.e
pour la suite de son programme. L’étudiant.e devra mettre certains exercices en pratique et
être familier.ère avec le langage de programmation C++.
Descripteur du cours
Crédits : 2
Cours : 30 heures
Travail personnel : 60 heures (max)
Objectifs spécifiques
Au terme du cours, l’étudiant.e sera capable de :
● Se familiariser avec les outils de base en mathématiques et en physique;
● Résoudre les problèmes mathématiques typiques rencontrés dans la conception d'un jeu
vidéo;
● Mettre en pratique certaines solutions mathématiques dans un langage de programmation;
● S'initier aux composants d'un moteur physique;
INF 706 – A2021 Page 1
Gagnon, Pierre-André (chargé de cours)
Planification
Cours 1 – 2 Outils Mathématiques
● Présentation du cours; introduction au moteur physique; rôle
des mathématiques et de la physique dans le domaine du jeu;
● Définition des vecteurs (direction/norme); espace vectoriel;
opérations sur les vecteurs (produit scalaire/vectoriel);
● Définition des matrices; opérations sur les matrices
(déterminant/inverse); systèmes d’équations et contraintes;
méthodes de résolutions; les matrices particulières;
● Représentation 3D; vecteur (position/direction); matrice
(rotation/homothétie/translation); notion de
base/changement de base;
● Introduction a PhysX;
Cours 3 – 4 Espace 3D complexe
● Éléments de géométrie (point/droite/segment/plan);
intersections entres les éléments; formes et collisions;
● Interpolation; paramétrage (spline); applications;
● Rappel : nombres complexes; retours sur les rotations
matricielles (problématiques); définition du quaternion;
opérations sur les quaternions; opérations sur les vecteurs;
Cours 5 Mathématiques discrètes
● Opérations binaires; représentation binaire d’un nombre
entier; signe et complément à deux; représentation binaire
d’un nombre flottant; limitations; opérations complexes (sqrt,
sin/cos/tan);
Cours 6 – 7 – 8 Physique
● Notions de limite et continuité; retour sur le calcul différentiel
(dérivés/intégrales);
● Équation du mouvement (vitesse/accélération); forces
constantes (gravité); forces dynamiques (ressorts);
conservation de l’énergie;
● Notion de vitesse angulaire; moment angulaire; moment de
force;
● Simulation discrète; réponses aux collisions;
Cours 9 Cours flottant
INF 706 – A2021 Page 2
Gagnon, Pierre-André (chargé de cours)
Évaluation des apprentissages
Le cours se donne sous la forme d'exposés magistraux. L'évaluation se fera à travers
l’intégration des concepts au projet de la première session, de devoirs (3) ainsi que d’un
examen final (à déterminer). Des exercices non-évalués portant sur la matière de chaque
groupe de cours seront distribués à la fin de ceux-ci.
L’intégration des concepts sera évaluée dans un court document de quelques pages produit par
l’étudiant.e. Devront être inclus: les concepts intégrés, les problématiques encourues et des
solutions apportées. Les devoirs porteront sur le moteur physique PhysX, des éléments de
gameplay et la programmation bas niveau. L’examen sera composé d’un choix aléatoire de
questions tirées directement de la banque d’exercices non-évalués.
Type Pondération
Document d’intégration des
25%
concepts au projet
Devoirs 45% (3 x 15%)
Examen 30%
Un document dont le texte et la structure se rapportent à des textes intégraux tirés d'un livre,
d'une publication scientifique ou même d'un site Internet, doit être référencé adéquatement.
Lors de la correction de tout travail individuel ou de groupe une attention spéciale sera portée
scolaire ou quant à la réussite d'une exigence relative à une activité pédagogique. ». À titre de
ou de la note 0 pour un travail, un examen ou une activité évaluée. Tout travail suspecté de
Coordonnées
● Pierre-André Gagnon
Bibliographie
● [LENGYEL11] (Référence principale) Eric Langyel, Mathematics for 3D Game
Programming and Computer Graphics, Third Edition , Course Technology PTR, 624p.,
2011, ISBN: 1435458869
INF 706 – A2021 Page 3
Gagnon, Pierre-André (chargé de cours)
```

### INF707 - Éléments fondamentaux d'infographie en jeu vidéo (2 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF707.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Faculté des sciences
Département d’informatique
Cours : INF 707 Fondements d’infographie appliquée
Trimestre : Automne 2022
Enseignant : Mykel Leclerc Brisson
1. Mise en contexte
L’industrie du jeu vidéo a toujours placé les aspects infographiques au premier plan lors du
développement d’applications. Même si, aujourd’hui, d’autres aspects tels l’intelligence
artificielle, l’animation ou la physique sont tout aussi importants, les techniques infographiques
sont centrales au développement d’un jeu vidéo. En plus d’avoir un impact direct sur la qualité
visuelle et le niveau d’immersion, elles déterminent les techniques de production du contenu
(textures, modèles, effets spéciaux, etc.).
L’un des plus importants défis de l’industrie est d’ailleurs de conserver un certain leadership quant
à la maîtrise de technologies telles que le 3D accéléré, les langages intégrés sur les cartes
graphiques et les effets graphiques toujours plus avancés. Parallèlement à toutes ces innovations,
les développeurs doivent aussi conserver une certaine forme de compatibilité et de standardisation
pour leurs solutions. L’utilisation de bibliothèques spécialisées telles DirectX et OpenGL est très
répandue, et est devenue l’élément clé de l’infographie moderne.
2. Place du cours dans le programme
Le cours présume chez l’étudiant (étudiante) une connaissance de la programmation, et du langage
C++ en particulier.
Concomitante : le cours Concepts mathématiques et physiques appliqués en jeu vidéo
(INF 706).
Les notions mathématiques et physiques du 3D étant essentielles pour INF 707, le cours INF 706
est un complément tout aussi essentiel. Notez toutefois que certaines notions mathématiques et
physiques seront reprises (souvent de façon simplifiée) de façon à couvrir les spécificités des
implantations en environnement de développement.
Concomitante : le cours de Conception orientée objet avancée (INF 737).
Même si l’approche orientée objet n’est pas une priorité pour INF 707, elle sera fortement
recommandée et prendra une importance croissante au cours des apprentissages. Plusieurs des
techniques OO introduites dans le cours ci-haut mentionné seront intégrées dans les activités de
développement.
INF 707- automne 2022 Page 1
Leclerc Brisson, Mykel
Le cours INF 707 met en place les concepts et éléments pratiques qui permettront à l’étudiant
(étudiante) de poursuivre de façon plus approfondie sa formation en infographie dans le cadre du
cours INF 776 Synthèse d’image et animation 3D.
3. Objectifs généraux
Ce cours permettra aux étudiants (étudiantes) du programme de « Diplôme de développement du
jeu vidéo » d’acquérir les bases conceptuelles et pratiques permettant l’intégration de l’infographie
tridimensionnelle dans les applications informatiques.
À travers le développement d’un jeu vidéo en 3D, les étudiants (étudiantes) seront amenés à
résoudre des problèmes spécifiques à l’infographique 3D. L’application devra être interactive et
fluide, la qualité de l’image satisfaisante et les différentes tâches correctement synchronisées.
4. Objectifs spécifiques
À la fin de ce cours, l’étudiante ou l’étudiant sera capable de :
• Comprendre comment une trame est rendue dans un jeu vidéo.
o Comprendre le pipeline de rendu et ses différentes étapes.
o Comprendre comment une liste de sommets est transformée en pixels à
l’écran.
o Comprendre comment le pipeline de rendu est manipulé avec DirectX 12.
• Appliquer les concepts de bases en algèbre linéaire.
o Afficher les objets au bon endroit et les animer.
o Manipuler une caméra virtuelle.
• Programmer des shaders de complexité simple à intermédiaire.
o Vertex shader et pixel shader.
• Comprendre comment les données sont structurées pour afficher un objet dans une
scène 3D.
o Textures
o Maillages. (Vertex buffer et index buffer)
• Appliquer des techniques de base de gestion de scènes comme le frustum culling.
• Comprendre les bases de l’éclairage d’une scène virtuelle et appliquer un modèle
simple d’éclairage. (Phong)
• Comprendre et appliquer des techniques de blending.
• Affichage des sprites — technique de billboard.
• Utiliser un débogueur graphique pour mieux comprendre le rendu et déboguer les
shaders.
• Appliquer les concepts d’infographie 3D dans une application interactive.
INF 707- automne 2022 Page 2
Leclerc Brisson, Mykel
5. Planification hebdomadaire
Note : l’organisation hebdomadaire est donnée à titre indicatif. Les deux ou trois premières
séances devraient respecter la planification, mais par la, suite certains sujets pourront être
écourtés ou étirés et occasionnellement changés d’ordre, selon les besoins du cours et des
projets.
Séance 1 Introduction
Introduction au pipeline de visualisation. Applications interactives temps réel.
Survol des technologies matérielles. Terminologie 3D. Survol des
technologies logicielles. Design d’une application 3D. Présentation de
DirectX. Présentation du squelette de PetitMoteur3D.
Références : [RTR] Chapter 2
[ADX] Introduction et chapitre 1
Séance 2 Techniques de visualisation dans une application interactive
Modèles d’applications. Outils de développement. Scène et mise en scène.
Transformations géométriques de base. Introduction à l’animation.
Présentation de la bibliothèque Direct3D.
Atelier : Un modèle de base d’animation 3D [ADX] Chap. 2
Références : [RTR] Chapter 4
[DXD] Programming Guide - Direct3D Architecture
[ADX] Chapitres 2 et 3
Séance 3 Paramètres 3D
Caméra et matrice de vision. Projection et matrice de projection. Volume de
vision. Attributs de vision. Dispositif de rendu. Dispositifs sous DirectX.
Atelier : Premiers pas avec Direct 3D. [ADX] Chap. 3
Références : [RTR] Chapter 4
[DXD] Programming Guide - Direct3D Devices
[ADX] Chapitre 3 et chapitre 4
[CG] Chapter 6
INF 707- automne 2022 Page 3
Leclerc Brisson, Mykel
Séance 4 Affichage d’objets 3D
Composition des objets. Points, vecteurs, sommets, normales et autres
attributs. Matrice de transformation dans le monde. Construction d’une
primitive. Introduction au retrait des surfaces cachées (backface culling).
Introduction aux shaders. Premiers shaders.
Références : [RTR] Chapter 12
[DXD] Programming Guide - Direct3D Resources-Vertex and Index Buffers
[ADX] Chapitre 4
Séance 5 Cartes graphiques et retrait des surfaces cachées
Énumération et sélection spécialisée d’un dispositif. Sélection des
paramètres. Caractéristiques des cartes graphiques. Gestion des dispositifs.
Introduction aux états de rendu (render states).
Configuration et sélection d’un tri de profondeur. Algorithme du peintre. Z-
Buffers et W-Buffers. Autres algorithmes et impacts sur le design de
l’application.
Atelier : Contrôle de l’affichage. [ADX] Chap. 5
Références : [RTR] Chapter 3
[DXD] Programming Guide — Direct3D Devices — States
[ADX] Chapitres 4 et 5
Séance 6 Éclairage
Sources d’éclairage. Matériaux. Éclairage vs lissage. Algorithmes de lissage
(plat, Gouraud, Phong). Aliasing et anti-aliasing. Transparence. Brume.
Atelier : Éclairage. [ADX] Chap. 6
Test #1 : Chapitres 1-5 (45 minutes)
Références : [RTR] Chapter 5
[DXD] Programming Guide – Lights and materials
[DXD] Programming Guide – Fog types
[ADX] Chapitre 6
INF 707- automne 2022 Page 4
Leclerc Brisson, Mykel
Séance 7 Textures et dispositifs d’entrées
Application des textures. Format des textures. Transparence. Paramètres de
rendu des textures. Mipmaps. Dispositifs d’entrée.
Atelier : Textures. [ADX] Chap. 7
Références : [RTR] Chapter 7
[DXD] Programming Guide – Lights and materials
[ADX] Chapitre 7 et 10
Séance 8 Importation d’objets (maillages ou meshes)
Formats d’objets. Volume d’un objet (bounding box et bounding sphere).
Introduction aux hiérarchies d’objets.
Atelier : Maillages et objets 3D. [ADX] Chap. 8
Test #2 : Chapitres 1-7 (45 minutes)
Références : [DXD] Programming Guide – D3DX
[ADX] Chapitre 8
Séances 9 Rendu d’images 2D
Surfaces de rendu avancées. Panneaux. Affichage du texte. Sprites. Particules
(point sprite). Ciels et autres effets. Orientation des panneaux.
Atelier : Affichage 2D. [ADX] Chapitre 9
Références : [RTR] Chapter 10
[DXD] Programming Guide – D3DX
[ADX] Chapitre 9
Séance 10 Examen Finale
INF 707- automne 2022 Page 5
Leclerc Brisson, Mykel
En cours de session — Utilisation des langages de lissage (shaders) — Débogage graphique
Introduction aux langages de lissage (shading langages). Types de lissage
avancés. Support pour les shaders sur le matériel. Introduction au HLSL.
Différentes façons d’intégrer des shaders dans les applications.
Références : [RTR] Chapter 3
[DXD] Programming Guide – HLSL Shaders
6. Approche pédagogique préconisée
L’objectif principal de ce cours étant l’intégration des concepts d’infographie dans une
application interactive de type jeu vidéo, les séances s’organiseront autour de trois pôles
d’activité :
• Présentation des concepts théoriques en classe avec liens avec les ateliers.
• Présentation de certains éléments clés de la bibliothèque DirectX.
• Présentation et révision des ateliers pratiques. Ceux-ci sont habituellement donnés
à l’étudiante (l’étudiant) sous forme de travail pratique formatif. Les ateliers
pratiques se présentent sous deux formes : les tutoriels d’apprentissage et les
travaux complémentaires permettant de raffiner certaines techniques. L’étudiant
(étudiante) doit normalement réaliser le tutoriel dans la semaine précédant le cours,
et le travail complémentaire dans la semaine suivante.
De plus, un travail pratique plus avancé, comptant au niveau de l’évaluation, sera effectué
par l’étudiante (étudiant). Ce travail sera effectué en trois volets et permettra à l’étudiant
(étudiante) de réaliser une application complète, de dimension modeste mais possédant tous
les concepts de base d’un jeu 3D (au niveau de l’infographie).
7. Évaluation de l’apprentissage
Les méthodes d’évaluations sont les suivantes :
a) Un examen individuel de 15 %. L’objectif est de réviser tout particulièrement les
matières acquises dans les trois cours précédents, mais l’examen peut référer à
l’ensemble de la matière couverte. Il s’agira de quelques questions (de 3 à 5) à
développement. Une ou plusieurs courtes sections de code (programmation)
peuvent y être demandées. Le temps alloué pour cet examen est d’environ
quarante-cinq minutes.
b) Un examen individuel de récapitulation de 10 %. Cet examen a pour but de
réviser la matière avant l’examen final et de préparer l’étudiant à certains types de
problèmes pratiques.
INF 707- automne 2022 Page 6
Leclerc Brisson, Mykel
c) Un travail pratique (55 % de la note finale) sera réalisé en trois volets plus un
certain nombre d’éléments (« rushes ») implantés en cours de session à partir des
ateliers. Chaque volet est corrigé aux dates de livraison. Le travail d’équipe est
fortement recommandé pour ce travail. Les modalités complètes du travail
pratique ainsi que la grille d’évaluation seront données dans le devis du travail
IMPORTANT : la note allouée pour ce travail demeure une note individuelle.
d) Un examen final récapitulatif et individuel (20 % de la note finale) se tiendra à la
dernière séance.
Donc :
Examens Pondération Références Notes et détails
Test #1 15 % Séance 6 (1-5)
Test #2 10 % Séance 8 (1-7) Individuels, documentation1
Examen final 20 % Récapitulatif (de 1 à 10)
Travail Pondération Références Type d’évaluation
Volet 1 (15 %) Design et prototypage
Travail en équipe, objectifs,
Volet 2 (30 %) Modélisation
qualité et délais2
Volet 3 (40 %) Rendu et effets
« Rushes » (15 %) Activités d’intégration au Activités individuelles ou en
projet. équipe en cours de projet,
objectifs, qualité et délais2
Note 1 : À cause de la nature de la matière, et parce que les questions sont construites
en conséquence, la documentation de DirectX 12 est permise.
Note 2 : Pour les travaux pratique, les pénalités relatives aux retards s’appliqueront de
la façon suivante : -12 points (/100) par jour (lundi au dimanche) pour un
retard non-signalé, -5 points (/100) par jour (lundi au dimanche) pour un
retard justifié et négocié à l’avance.
Toute modification reliée à une date de remise doit avoir été acceptée par le groupe et la
direction du CeFTI dans un délai plus grand qu’une semaine avant l’échéance de la remise.
INF 707- automne 2022 Page 7
Leclerc Brisson, Mykel
Un document dont le texte et la structure se rapportent à des textes intégraux tirés d’un
livre, d’une publication scientifique ou même d’un site Internet, doit être référencé
adéquatement. Lors de la correction de tout travail individuel ou de groupe une attention
rendement scolaire ou quant à la réussite d’une exigence relative à une activité
et b) l’attribution de la note E ou de la note 0 pour un travail, un examen ou une activité
la Faculté des sciences.
9. Adresse électronique
10. Bibliographie
Références
[RTR] Möller, Haines, Real time rendering (fourth edition), A K Peters/CRC Press, 2008,
ISBN-13 : 978-1138627000
Référence théorique sur les concepts actuels de l’infographie, la notion de rendu en
temps réel en rend aussi l’approche comparable à celle que nous vivons au niveau
du jeu vidéo. Le site Web du livre (www.realtimerendering.com) est très dynamique
et aussi une excellente source de liens sur l’actualité de l’infographie.
[ADX] Jean, François, Ateliers Infographie avec DirectX 12
Ce document contient les tutoriels nécessaires aux travaux pratiques formatifs ainsi
que la correspondance entre les notions théoriques et la bibliothèque graphique
(Direct3D).
[DXD] Documentation en ligne DirectX 12 ++ Documentation
Il s’agit d’une référence indispensable, incluse avec le SDK de DirectX (SDK
Windows Platform). L’étudiant se doit d’être familier avec cette documentation.
[1] Luna, Frank D., Introduction to 3D Game Programming with DirectX 12.0,
Mercury Learning, ISBN 978-1942270065
INF 707- automne 2022 Page 8
Leclerc Brisson, Mykel
```

### INF708 - Processus de production d'un jeu vidéo (2 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF708.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Faculté des sciences
Centre de formation en technologies de l’information
Plan de cours
Cours : INF708 – Processus de production d'un jeu vidéo
Trimestres : Automne 2022 - Hiver 2023
Enseignants : Mathieu Charron et Vincent Echelard
Conférencier : Samuel Proulx
1. Mise en contexte
Bien que faisant partie du grand secteur du développement logiciel, l’industrie du jeu
vidéo possède des caractéristiques et fait face à des enjeux qui lui sont propres. Les
informaticiennes et les informaticiens issus des programmes universitaires de premier
cycle doivent acquérir un important complément de formation technique avant de
pouvoir intégrer efficacement les équipes de développement du jeu vidéo. Le diplôme
d'études supérieures spécialisées de 2e cycle en développement du jeu vidéo a pour
fonction de compléter la formation de ces informaticiens pour faciliter leur intégration
dans l’industrie.
2. Place du cours dans le programme
Ce cours s’inscrit dans le programme du diplôme d'études supérieures spécialisées de
2e cycle en développement du jeu vidéo. Il a pour but d’initier les étudiants et les
étudiantes à des concepts techniques importants liés au processus de production d’un jeu
vidéo.
3. Descripteur du cours
Ce cours initie l’étudiante et l’étudiant à certaines particularités technologiques du
processus de production d’un jeu vidéo. L’étudiant sera initié à l’utilisation des outils
techniques tels que les moteurs de jeu et les logiciels de gestion de versions par
l’intermédiaire de conférences, d’ateliers, de classes de maître.
INF708 Page 1
Mathieu Charron et Vincent Echelard version 2022-06-24
4. Objectifs spécifiques
À la fin de cette activité pédagogique, l’étudiant :
• aura été initié aux concepts d’architecture logicielle appliqués en jeu vidéo ;
• aura développé une connaissance de base de la structure et du fonctionnement
d’un ou plusieurs moteurs de jeu ;
• aura développé une connaissance appropriée du pipeline de traitement des
ressources artistiques d’un jeu vidéo ; et,
• aura été initié aux outils de gestion de versions standard de l’industrie du jeu
vidéo.
5. Contenu
Contenu théorique
• Conférences techniques
• Ateliers
• Classes de maître
Contenu pratique
• Étudier le fonctionnement de différents moteurs de jeu et des divers logiciels
utilisés dans le processus de développement d’un jeu vidéo.
• Développer des mécaniques de gameplay à l’aide d’un moteur de jeu (Unreal) lors
d’un Game Jam d’une durée d’une semaine.
6. Approche pédagogique préconisée
Le cours comprendra :
• des ateliers portant sur les moteurs de jeu, en particulier sur celui utilisé lors
du projet d’intégration. Cette année, ce moteur est le Unreal Engine de la
compagnie Epic Games ;
• des conférences techniques touchant des enjeux techniques liés à la
conception et à la sélection d’un moteur de jeu. Par exemple, comment faire
le choix entre développer un moteur « maison » ou utiliser un moteur
« commercial » ; et,
• un Game Jam
INF708 Page 2
Mathieu Charron et Vincent Echelard version 2022-06-24
7. Évaluation de l’apprentissage
Modalités d’évaluation
Ce cours est de type « Réussite ou échec ». Pour obtenir la mention « Réussite »,
les étudiantes et les étudiants devront satisfaire aux critères énoncés ci-dessous :
• Être présent de façon active aux ateliers et aux conférences (les absences
pour cause de force majeure seront évaluées par la direction du CeFTI).
• Réaliser les exercices liés aux différentes sections du cours.
• Participer de façon active au Game Jam en y explorant et en développant
des mécaniques de jeu liées au projet d’intégration de la session d’hiver.
• Participer de façon active à la présentation des résultats du Game Jam.
8. Contact électronique
9. Bibliographie
• Livre obligatoire
o Robert Nystrom, Game Programming Patterns,
Genever Benning, 2014
ISBN-10 : 0990582906
ISBN-13 : 978-0990582908
• Lecture suggérée
o Jason Gregory, Game Engine Architecture, 3e édition, CRC Press, 2018
ISBN-10 : 1138035459
ISBN-13 : 978-1138035454
INF708 Page 3
Mathieu Charron et Vincent Echelard version 2022-06-24
```

### INF709 - Concepts spécialisés de programmation en jeu vidéo (2 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF709.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Faculté des sciences
Centre de formation en technologies de l’information
Plan de cours
Cours : INF709 – Concepts spécialisés de programmation
Trimestre : Hiver 2024
Enseignant : Patrice Roy
1. Mise en contexte
La compétitivité du marché dans lequel se trouve plongée l’industrie du développement
du jeu vidéo est clairement un facteur par lequel cette industrie peut se définir. Les
produits sont mis sur le marché à un rythme effréné, la compétition est féroce, et le
caractère grand public de chaque produit le place face à une horde de critiques
potentielles. Il y a, dans de marché, peu de place pour l’erreur.
Le cours INF709 – Concepts spécialisés de programmation, malgré toute la bonne volonté
de son professeur, ne peut assurer à lui seul la réussite d’un projet de développement de
jeu vidéo. Une telle activité dépend d’une multitude de facteurs, et l’expertise technique
n’est que l’un d’entre eux. Cela dit, nous travaillerons tous de concert dans ce cours afin
que les techniques de programmation qui y seront enseignées et mises en pratique
profitent à chaque individu assistant au cours.
Un ensemble de stratégies y seront couvertes :
• Multiprogrammation
• Écriture de code résilient
• Techniques de métaprogrammation
• Écriture de code et de structures de données compactes
• Gestion efficiente des erreurs
• Identification et mesure des lieux stratégiques dans un programme
• Calibration des programmes
• Techniques d’optimisation diverses
• Diverses techniques de programmation sophistiquées
INF709 Page 1
Patrice Roy version 18 décembre 2023
2. Place du cours dans le programme
L’étudiant(e) doit rencontrer les préalables d’inscription au Diplôme de développement
du jeu vidéo (DDJV).
Il est présumé que l’étudiant(e) a au moins réussi le cours INF737 – Conception orientée
objets avancée, du fait que le contenu du cours INF709 construit en partie sur les
fondations mises en place dans le cours INF737.
Les cours INF737 et INF709 ont d’ailleurs en commun l’objectif spécifique suivant du
DDJV : acquérir des connaissances sur les méthodes et outils utilisés pour spécifier,
concevoir et implanter des jeux vidéo.
Il est probable que certaines applications du cours INF709 se fassent directement dans
d’autres cours de la même session, par exemple pour faciliter la réalisation de certaines
tâches numériques coûteuses en arrière-plan, de manière prédictive, pendant que la
dynamique de jeu se poursuit normalement, ou pour simplifier l’application de certains
algorithmes spécialisés sur des séquences.
De manière plus générale, il est attendu que l’étudiant(e) est a priori habile avec le
langage C++, incluant quelques éléments-clés du standard le plus récent de ce langage.
3. Descripteur du cours
Le cours INF709 a pour objectif d’amener l’étudiant(e) à développer des techniques de
programmation qui lui permettront de produire plus rapidement des programmes plus
simples et de meilleure qualité. La visée est donc une connaissance appliquée et
applicable à des problèmes réels.
Les jeux vidéo sont des systèmes dont la dynamique doit être particulièrement fluide. Ce
cours abordera donc des techniques qui permettront à un système de tirer profit de
stratégies de multiprogrammation pour réaliser des tâches en arrière-plan sans
interrompre l’action en avant-plan.
L’optimisation et l’équilibre systémique peuvent être des objectifs antagonistes. Nous
chercherons à définir un point de vue architectural, holiste, plutôt que de nous limiter à
une approche d’optimisation locale (sans toutefois exclure cette dernière).
INF709 Page 2
Patrice Roy version 18 décembre 2023
4. Objectifs spécifiques
À la fin de cette activité pédagogique, l’étudiant sera capable de :
• Rédiger une solution logicielle à la fois simple et rapide applicable à un large
éventail de problèmes informatiques susceptibles d’apparaître dans un contexte
de développement du jeu vidéo.
• Concevoir et implémenter un système réactif.
• Identifier les optimisations locales ou systémiques désirables.
• Procéder à des optimisations locales et systémiques.
• Respecter des contraintes de type temps réel en situation monolithique.
• Respecter des contraintes de type temps réel en situation multiprogrammée.
5. Contenu
Le contenu prévu pour le cours inclut :
• Considérations d’optimisation en temps et en espace
• Bases de programmation parallèle et concurrente
• Techniques d’organisation des données
• Accès efficace à la Cache
• Considérations d’effacement de types
• Exploration de l’implémentation de types sommes et de types produits
• Exploration de l’implémentation de types de pointeurs intelligents
• Exploration de structures de données hybrides mais utiles dans des systèmes
complexes comme le sont les moteurs de jeux vidéo
Nous prendrons soin de voir en détail comment utiliser ces outils, mais aussi comment
les implémenter, dans le but de mieux comprendre les enjeux dans chaque cas.
INF709 Page 3
Patrice Roy version 18 décembre 2023
6. Approche pédagogique préconisée
Pour favoriser l’intégration des nombreux concepts au menu, ce cours respectera
essentiellement le modèle suivant :
• Exposés magistraux en classe, où les étudiant(e)s sont fortement encouragés à
contribuer par leurs questions et commentaires
• Travaux pratiques et exercices à teneur formative, qui permettront aux étudiant(e)s
de mesurer concrètement leur compréhension de la matière explorée, et qui pourront
être corrigés par le professeur ou autocorrigés à l’aide d’une grille de vérification,
selon le cas
• Travaux pratiques à teneur sommative, évalués par le professeur en fonction des
mêmes critères que ceux appliqués dans le cadre des activités formatives. Ces travaux
seront soumis à un échéancier de livrables et feront partie de votre projet intégrateur
• Des questions de réflexion (et parfois à saveur technique) sur une base quasi
hebdomadaire, et
• Un contrôle théorique récapitulatif, en toute fin de parcours, vérifiant formellement
l’atteinte des objectifs
Les questions et contrôles présumeront que chaque membre d’une équipe a contribué
activement à la réalisation de chacun des travaux pratiques, et a bien compris les
implications philosophiques et techniques de ces travaux.
INF709 Page 4
Patrice Roy version 18 décembre 2023
7. Planification
Notez que la planification qui suit est illustrative, et veut donner un aperçu du contenu
prévu du cours. Le tout sera ajusté en fonction des événements.
Fils d exécution concurrents
2
Multiprog. Enjeux de synchronisation
séances
Approches asynchrones
Organisation, taille et alignement
AoS vs SoA SOO et SSO
2
Optimisation Cache Cache-Oblivious
séances
Data-Invariant
Bit à bit Bitfields
1 Effacement de
whatever any_ptr<T>
séance types
maybe<T> expected<T,E>
1 Types sommes et
séance types produits
one_of<T0,T1, ,Tn>
observer_ptr<T>
non_null_ptr<T>
1 Pointeurs
ptr_partage<T>
séance intelligents
dup_ptr<T,D>
Pointeurs intrusifs
skip_list<T>
2 Techniques
Facettes
séances hybrides
Regroupement (Pooling)
INF709 Page 5
Patrice Roy version 18 décembre 2023
8. Évaluation de l’apprentissage
De petits tests, souvent d’une seule question, auront lieu sur une base Minitests
(40%)
relativement régulière, soit une par semaine, la plupart des semaines.
Chaque question portera sur le thème de la semaine précédente ou
des deux semaines précédentes. Les questions seront surtout
orientées sur la réflexion, mais la technique à proprement dit s’y
glissera à l’occasion.
Le poids de chacun de ces petits tests sera une fraction de la note
finale. En général, le temps alloué pour y répondre sera d’environ 15
minutes, au début du cours.
Les travaux pratiques de ce cours seront directement intégrés au Travaux (30%)
projet de session, activité transversale qui vous occupera toutes et
tous jusqu’à la toute fin. Vous devrez toutefois livrer deux « travaux
pratiques » faisant état de votre progression. Les exigences techniques
de ces travaux sont indiquées à même le document décrivant les
consignes pour ce projet, et les règles de remise seront indiquées sur
le site du cours.
Un examen final récapitulatif valant 30% de la note finale aura lieu lors Examen (30%)
de la dernière séance de la session.
Aucun retard ne sera toléré dans la remise des travaux pratiques.
Tout travail devra être produit dans un français jugé de bonne qualité. Une pénalité
allant jusqu’à 5% des points pourra être appliquée à un travail produit dans un français
ne rencontrant pas les standards de qualité de la faculté des sciences.
Les règles de qualité des programmes qui seront distribuées en cours de session seront
applicables aux travaux pratiques et au code rédigé dans le cadre des contrôles.
Un pourcentage de chaque extrant sera consacré à la qualité du français et au format
(présentation).
Toute modification reliée à une date de remise doit avoir été acceptée par le groupe et
la direction du CeFTI dans un délai plus grand qu’une semaine avant l’échéance de la
remise.
INF709 Page 6
Patrice Roy version 18 décembre 2023
Un document dont le texte et la structure se rapportent à des textes intégraux tirés d’un
livre, d’une publication scientifique ou même d’un site Internet doit être référencé
adéquatement. Lors de la correction de tout travail, individuel ou de groupe, une
tromper quant au rendement scolaire ou quant à la réussite d’une exigence relative à une
pédagogique et b) l’attribution de la note E ou de la note 0 pour un travail, un examen ou
l’enseignement de la Faculté des sciences.
10. Contact électronique
INF709 Page 7
Patrice Roy version 18 décembre 2023
11. Médiagraphie suggérée
Les notes de cours qui vous seront distribuées constitueront votre référence principale
pour la session qui s’annonce. D’autres références vous sont proposées sous la forme
d’une médiagraphie commentée sur le site suivant :
http://h-deb.clg.qc.ca/Liens/Suggestions-lecture.html
Parmi les quelques suggestions que vous trouverez sur ce site, portez particulièrement
attention aux volumes suivants :
• C++ 17 The Complete Guide, de Nicolai Josuttis
• C++ 17 Templates, The Complete Guide, de Daveed Vandevoorde, Nicolai Josuttis et
Douglas Gregor
• Effective C++, Effective Modern C++ et Effective STL, de Scott Meyers
• Exceptional C++, de Herb Sutter
• Modern C++ Design, par Andrei Alexandrescu
• C++ Coding Standards, par Herb Sutter et Andrei Alexandrescu
• C++ Concurrency in Action, Practical Multithreading, par Anthony Williams
• The C++ Programming Language, par Bjarne Stroustrup
• The C++ Standard Library 2nd Edition, par Nicolai M. Josuttis
Site Web du cours et autres références
Le site Web du cours devrait être, avec les notes de cours en tant que telles, votre
référence principale :
http://h-deb.clg.qc.ca/UdeS/CSP
Je déposerai entre autres sur ce site des références électroniques me semblant
pertinentes. Je vous invite donc fortement à le consulter sur une base régulière.
Mon site principal est :
http://h-deb.clg.qc.ca/
Dans tous les cas, faites attention aux majuscules et aux minuscules puisque l’adresse est
sensible à la casse.
INF709 Page 8
Patrice Roy version 18 décembre 2023
```

### INF710 - Projet intégrateur en jeu vidéo (6 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF710.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Plan de cours – INF 710 – Projet intégrateur en jeu vidéo Hiver 2023
Faculté des sciences
Centre de formation en technologies de l’information
CeFTI
INF 710 – Projet intégrateur en jeu vidéo
Plan de cours
Hiver 2023
Enseignant
Vincent Echelard
Local : L1-15742
Disponibilités : Sur rendez-vous
Chargés d’exercices
o Intelligence artificielle : Carle Côté
o Gestion de projet : Constant Brunel
Site Web du cours : https://moodle.usherbrooke.ca
Description officielle de l’activité pédagogique
Cibles de formation : Démontrer sa capacité de réaliser un projet d’envergure en
développement de jeu vidéo ; développer ses aptitudes pour le travail
d’équipe ainsi que la communication orale et écrite ; parfaire son
autonomie d’apprentissage ; intégrer les connaissances acquises à de
nouvelles connaissances.
Contenu : Projet choisi en fonction des objectifs précités et réalisé sous la
direction d’une enseignante ou d’un enseignant. Mandat de
développement suivi de présentations de la réalisation aux
représentantes et représentants de l’industrie du jeu. Mise en contexte
du rôle d’un concepteur de l’industrie.
Crédits : 6 crédits
Organisation : En présentiel
6 heures de réunion, de rencontre et d’atelier
18 heures de travail personnel par semaine
Particularités : Aucune
INF 710 Page 1
Echelard, Vincent
Plan de cours – INF 710 – Projet intégrateur en jeu vidéo Hiver 2023
1. Présentation
1.1. Mise en contexte
Dans une formation telle que celle reçue dans le cadre du diplôme de développement
du jeu vidéo, les connaissances acquises et les compétences développées au sein des
différents cours se doivent d’être intégrées dans un projet plus important pour
permettre aux étudiants d’établir des liens entre les différents cours.
Le cours INF 710, Projet intégrateur en jeu vidéo, a donc pour mandat d’établir un
contexte qui favorisera l’intégration des compétences et des connaissances. De plus,
nous chercherons, dans le cadre de ce cours, à simuler des situations qui tendront à
se rapprocher de celles vécues en entreprise lors du développement d’un jeu vidéo.
Nous n’avons évidemment pas la prétention de reproduire fidèlement ce qui peut se
passer dans de grands projets de développement, nous n’avons ni le temps ni le
nombre en notre faveur, toutefois nous essayerons de reproduire des situations lors
desquelles les étudiants seront emmenés à gérer le temps et les ressources.
1.2. Préalable
Avoir obtenu 12 crédits dans le diplôme.
1.3. Objectifs spécifiques
Le cours INF 710, Projet intégrateur en jeu vidéo, poursuit cinq objectifs spécifiques
qui sont :
• l’intégration des contenus des cours de la session d’automne ;
• l’intégration des contenus des cours de la session d’hiver ;
• l’initiation des étudiants au mode projet ;
• l’apprentissage d’outils de développement « commerciaux » ; et
• l’interaction des étudiants avec d’autres spécialistes du jeu vidéo.
Les cours de la session courante sont :
• INF 708, Processus de production d’un jeu vidéo ;
• INF 709, Concepts spécialisés de programmation en jeu vidéo ;
• INF 711, Veille technologique en jeu vidéo ;
• INF 712, Jouabilité en jeu vidéo ;
• INF 713, Intégration des médias numériques en jeu vidéo ; et
• INF 714, Programmation distribuée.
INF 710 Page 2
Echelard, Vincent
Plan de cours – INF 710 – Projet intégrateur en jeu vidéo Hiver 2023
1.4. Planification
Contenu théorique
• Rencontres de projet
• Rétrospectives
• Ateliers thématiques
o Gameplay
o UI/UX
o IA
o Gestion de projet
Contenu pratique
• Gestion de projet
• Analyse et conception
• Intégration des éléments techniques liés aux différentes thématiques
techniques explorées dans le cursus de formation :
o IA
o Programmation distribuée
o Jouabilité
o UI
o Médias numériques
o Programmation outil
o Programmation générale
• Développement et mise au point
INF 710 Page 3
Echelard, Vincent
Plan de cours – INF 710 – Projet intégrateur en jeu vidéo Hiver 2023
2. Organisation
2.1. Approche pédagogique préconisée
Toute la pédagogie de ce cours est orientée vers la réalisation d’un projet effectué en
équipe. La composition de l’équipe devra respecter les critères imposés par l’enseignant.
Ce projet, qui sera connu sous le vocable « Projet DDJV », nous permettra d’atteindre
pleinement les cinq objectifs principaux, soit :
• l’intégration des contenus des cours de la session d’automne ;
• l’intégration des contenus des cours de la session d’hiver ;
• l’initiation des étudiants au mode projet ;
• l’apprentissage d’outils de développement « commerciaux » ; et
• l’interaction des étudiants avec d’autres spécialistes du jeu vidéo.
Pour ce qui est de l’intégration des contenus de la session d’automne, vous devez
naturellement mettre à profit les connaissances acquises dans les différents cours de la
session. De plus, deux thématiques de cette session d’automne feront l’objet d’une
attention particulière. Ces thématiques sont l’intelligence artificielle et la gestion de
projet.
Pour ce qui est de l’intégration des contenus de la session courante, vous devez vous
attendre à ce que les enseignants vous demandent d’intégrer certaines notions
directement reliées à leur cours dans votre projet. Ceux-ci devraient vous éclairer sous
peu à cet égard. Les enseignants seront responsables de vous évaluer du côté technique.
En ce qui concerne le quatrième objectif, il convient de faire certaines distinctions entre
les outils de développement et les logiciels spécifiques au domaine.
En ce qui concerne les outils de développement généraux, vous devrez évidemment
utiliser :
• un système de développement tel que Visual Studio 2022 ou un autre système
de développement compatible (fonctionnant sous Windows);
• le système de gestion de versions du programme d’études, soit le serveur GitLab
de l’Université ; et,
• tout autre outil dont vous jugerez l’utilisation pertinente.
Pour ce qui est des logiciels spécifiques au domaine vous devez utiliser :
• le moteur de jeu Unreal Engine 5 d’Epic Games; et,
• le moteur audio WWise d’Audiokinetic.
INF 710 Page 4
Echelard, Vincent
Plan de cours – INF 710 – Projet intégrateur en jeu vidéo Hiver 2023
Lorsque cela sera possible et que cela présentera un avantage dans le développement
de votre jeu, vous pouvez intégrer l’utilisation d’éléments spécifiques au domaine tel
qu’un moteur physique particulier.
Vous allez vous apercevoir que le fait d’utiliser un moteur commercial représente son
lot d’embuches dans la mesure où vous devrez intégrer votre propre code dans un
moteur qui possède sa propre « philosophie » (que de plaisir en perspective !).
Pour ce qui est du cinquième objectif consistant à interagir avec d’autres spécialistes du
jeu vidéo, nous avons négocié une entente avec l’École de musique de l’Université de
Sherbrooke pour que des étudiantes et étudiants vous composent des musiques
adaptées à vos jeux que vous pourrez intégrer dans vos projets.
Finalement, il faudra garder en tête que notre but ultime est de développer un jeu vidéo.
Vous devrez donc vous assurer que ce que vous développerez sera plus qu’un simple
amalgame de concepts techniques.
2.2. Stratégie d’évaluation
L’évaluation de cours doit nous permettre de valider l’atteinte des objectifs en fonction
de la structure du cours. Nous allons donc devoir non seulement évaluer votre
performance technique, comme il est habituel dans un cours universitaire en
informatique, mais nous allons également devoir évaluer la qualité de votre implication
dans les différentes activités ainsi que votre capacité à interagir avec l’ensemble des
intervenants. Bien qu’il s’agisse d’une activité qui se réalise en équipe, une partie
importante des évaluations resteront individuelles et fortement liées à votre implication
dans les différentes phases du projet.
Ces évaluations se feront sur la base des différentes tâches qui vous seront assignées :
• Déroulement général (gestion du projet, intégration continue).
• Préparation et participation aux différentes présentations.
• Participation aux activités de formation non créditées qui vous seront
proposées.
• Rédaction des rapports individuels et d’équipe portant sur le déroulement du
projet.
• Intégration des éléments techniques liés aux différentes thématiques
techniques explorées dans le cursus de formation :
o IA
o Programmation distribuée
o Jouabilité
o UI
o Médias numériques
o Programmation outil
o Programmation générale
INF 710 Page 5
Echelard, Vincent
Plan de cours – INF 710 – Projet intégrateur en jeu vidéo Hiver 2023
2.3. Répartition du poids de l’évaluation par thématique
Thématique Pondération
Concepts spécialisés de programmation
Gameplay &UI
50 %
Médias numériques
Programmation distribuée
Intelligence artificielle 20 %
Suivi et gestion de projet 30 %
Chaque enseignant impliqué dans le projet vous précisera les dates des livrables liés à
chacune des thématiques.
2.4. Composition des équipes
Il y aura cette année, 3 équipes qui seront chacune composée de 6 personnes.
2.5. Calendrier des activités
Semaine Points d’intérêt
• Bloc projet #1 - Game jam
1
• Présentation des résultats (vendredi 13 janvier 2023)
• Rencontres de suivi hebdomadaires (les jeudis après-midi)
2à4 • Première rencontre de conception avec Carle Côté
• Rencontre de gestion de projet – Conception (vendredi 3 février 2023)
• Bloc projet #2 – Conception et démarrage du projet
5à7 o Rencontres de suivi hebdomadaires (les jeudis après-midi)
o Présentation – Conception (vendredi 10 février 2023)
• Rencontres de suivi hebdomadaires (les jeudis après-midi)
8 à 11 • Rétroaction #1 (vendredi 3 mars 2023)
• Rencontre de gestion de projet – Alpha (vendredi 24 mars 2023)
• Bloc projet #3 – Alpha
o Rencontre avec Maxime Goulet (fin mars 2023)
o Rencontres de suivi hebdomadaires (les jeudis après-midi)
12 à 14
o Première rencontre avec les musiciens (mercredi 5 avril 2023 à 13 h)
o Présentation – Alpha (jeudi 13 avril 2023)
o Rétroaction #2 (vendredi 14 avril 2023)
15 à 16 • Rencontres de suivi hebdomadaires (les jeudis après-midi)
• Bloc projet #4 – Finalisation du projet
o Rencontres de suivi hebdomadaires (jeudi 4 mai 2023)
17 à 18
o Pratique de la présentation finale (jeudi 11 mai 2023)
o Présentation finale (vendredi 12 mai 2023)
INF 710 Page 6
Echelard, Vincent
Plan de cours – INF 710 – Projet intégrateur en jeu vidéo Hiver 2023
2.6. Rencontres hebdomadaires
Vous devrez prévoir une rencontre hebdomadaire avec l’enseignant responsable de
l’activité d’intégration. Lors de ces rencontres d’une durée normale de 30 minutes,
nous ferons le bilan de la semaine, validerons si les objectifs prévus ont été atteints et
préciserons les objectifs à atteindre pour la semaine suivante. Nous en profiterons
également pour régler les détails administratifs ou de gestion courante de l’activité.
Lors de ces rencontres, tous les membres de l’équipe doivent être présents (sauf
empêchement majeur). À tour de rôle, un membre de l’équipe fera office de chef
d’équipe (Team Leader) et sera chargé de la présentation et des aspects plus
administratifs de la gestion de l’équipe.
Chaque équipe aura la responsabilité d’utiliser un outil de gestion qui permettra à
l’enseignant de suivre l’évolution du projet au jour le jour.
2.7. Règles régissant l’évaluation des apprentissages
Conformément à l’article 17 du règlement facultaire d’évaluation des apprentissages1
l’enseignante ou l’enseignant peut retourner à l’étudiante ou à l’étudiant tout travail
non conforme aux exigences quant à la qualité de la langue et aux normes de
présentation.
travail d’autrui, est un délit académique qui peut être sanctionné par les autorités
disciplinaires compétentes. Peuvent être imposées à titre de sanctions, l’une ou
plusieurs des mesures suivantes :
a) la réprimande simple ou sévère consignée au dossier étudiant pour la période fixée
par l’autorité disciplinaire ou, à défaut, définitivement. En cas de réprimande fixée
pour une période déterminée, la décision rendue demeure au dossier de la personne
aux seules fins d’attester de l’existence du délit en cas de récidive ;
1 https://www.usherbrooke.ca/sciences/fileadmin/sites/sciences/Etudiants_actuels/Informations_academiques_et_reglements/2017-10-27_Reglement_facultaire_-
_evaluation_des_apprentissages.pdf
INF 710 Page 7
Echelard, Vincent
Plan de cours – INF 710 – Projet intégrateur en jeu vidéo Hiver 2023
b) l’obligation de reprendre une production ou une activité pédagogique, dont la note
pourra être établie en tenant compte du délit survenu antérieurement ;
c) la diminution de la note ou l’attribution de la note E ou 0 ;
d) le renvoi du dossier à la personne responsable de l’évaluation d’une production ou
d’une activité pédagogique pour qu’elle attribue une nouvelle note en tenant
compte du délit.
• copier intégralement une phrase ou un passage d’un livre, d’un article de
journal ou de revue, d’une page Web ou de tout autre document en omettant
d’en mentionner la source ou de le mettre entre guillemets ;
• reproduire des présentations, des dessins, des photographies, des graphiques,
des données sans en préciser la provenance et, dans certains cas, sans en avoir
obtenu la permission de reproduire ;
• utiliser, en tout ou en partie, du matériel sonore, graphique ou visuel, des
pages Internet, du code de programme informatique ou des éléments de
logiciel, des données ou résultats d’expérimentation ou toute autre information
en provenance d’autrui en le faisant passer pour sien ou sans en citer les
sources ;
• résumer ou paraphraser l’idée d’un auteur sans en indiquer la source ;
• traduire en partie ou en totalité́ un texte en omettant d’en mentionner la
source ou de le mettre entre guillemets ;
• utiliser le travail d’un autre et le présenter comme sien (et ce, même si cette
personne a donné son accord) ;
• acheter un travail sur le Web ou ailleurs et le faire passer pour sien ;
• utiliser sans autorisation le même travail pour deux activités différentes
3. Matériel nécessaire pour l’activité pédagogique
• Site Moodle du cours
• Moteur de jeu Unreal 5.x d’Epic Games disponible en ligne.
• Moteur audio Wwise 2022.x d’Audiokinetic disponible en ligne.
• Banque d’assets
4. Références
• www.usherbrooke.ca/moodle
o Description du projet intégrateur
o Description du rapport individuel
o Description du rapport d’équipe
• https://www.unrealengine.com/fr/
• https://www.audiokinetic.com/fr/
INF 710 Page 8
Echelard, Vincent
```

### INF711 - Veille technologique en jeu vidéo (1 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF711.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Plan de cours – INF 711 – Veille technologique Hiver 2023
Faculté des sciences
Centre de formation en technologies de l’information
CeFTI
INF 711 – Veille technologique en jeu vidéo
Plan de cours
Hiver 2023
Enseignant
Vincent Echelard
Local : L1-15742
Disponibilités : Sur rendez-vous
Site Web du cours : https://moodle.usherbrooke.ca
Description officielle de l’activité pédagogique
Cibles de formation : Acquérir une vision de l’avenir technique du domaine du jeu vidéo et
de l’industrie québécoise en particulier par l’intermédiaire de
conférences, d’ateliers et de classes de maître, portant sur des sujets à
la fine pointe de l’actualité du domaine.
Contenu : Veille technologique; conférences techniques; ateliers; classes de
maître; visites industrielles. Collaboration étroite avec l’industrie du jeu
québécoise.
Crédits : 1 crédit
Organisation : 45 heures de travail incluant 15 heures d’ateliers et de conférence, ainsi
que 30 heures de veille technologique sur des sujets de pointes. Une
partie des heures de veille technologiques sont associées au projet
intégrateur.
Particularités : Aucune
INF 711 Page 1
Echelard, Vincent
Plan de cours – INF 711 – Veille technologique Hiver 2023
1. Présentation
1.1. Mise en contexte
Bien que faisant partie du grand secteur du développement logiciel, l’industrie du jeu
vidéo possède des caractéristiques et fait face à des enjeux qui lui sont propres. Les
informaticiennes et les informaticiens issus des programmes universitaires de
premier cycle doivent acquérir un important complément de formation technique
avant de pouvoir intégrer efficacement les équipes de développement du jeu vidéo.
Le diplôme d'études supérieures spécialisées de 2e cycle en développement du jeu
vidéo a pour fonction de compléter la formation de ces informaticiens pour faciliter
leur intégration dans l’industrie.
1.2. Place du cours dans le programme
Ce cours s’inscrit dans le programme du diplôme d'études supérieures spécialisées
de 2e cycle en développement du jeu vidéo, ainsi que dans la maîtrise en
informatique cheminement jeu vidéo. Il a pour but d’initier les étudiants et les
étudiantes à des concepts techniques de pointe importants pour l’industrie du jeu
vidéo par l’intermédiaire de rencontres organisées avec des professionnelles et des
professionnels de l’industrie.
1.3. Objectifs généraux
Parmi l’ensemble des objectifs des programmes d’études auxquels ce cours est
associé, il participe à l’atteinte des objectifs suivants :
• acquérir des connaissances sur les méthodes et outils utilisés pour
spécifier, concevoir et implanter des jeux vidéo, notamment en
infographie et en simulation ;
• approfondir ses connaissances dans les technologies et les domaines
impliqués dans le jeu vidéo dont l’infographie, le traitement d’images et
de l’audionumérique, la synthèse d’images, l’animation 3D et l’intelligence
artificielle ; et,
• se familiariser avec le contexte du jeu vidéo dans ses dimensions
technologique et administrative.
INF 711 Page 2
Echelard, Vincent
Plan de cours – INF 711 – Veille technologique Hiver 2023
1.4. Objectifs spécifiques
Après avoir complété ce cours, les étudiantes et les étudiants seront capables :
• aura été initié à différentes particularités technologiques de
l’industrie du jeu vidéo et des industries connexes (p. ex, l’industrie
de la simulation) ;
• sera capable de reconnaître l’importance de la veille technologique
dans le monde du jeu
2. Organisation
2.1. Approche pédagogique préconisée
L’atteinte des objectifs d’apprentissage se fera par le biais :
• de la lecture de documents exposant des aspects théoriques et pratiques ;
• de la lecture de document présentant des études de cas ;
• de conférences techniques ;
• d’ateliers ;
• de classes de maître ; et,
• de visites industrielles.
2.2. Calendrier des activités
Le calendrier des conférences, des ateliers et des visites industrielles sera mis à jour sur
le site Moodle du cours. Les autres activités liées à la veille technologique se feront
dans le cadre du projet intégrateur.
2.3. Évaluation des apprentissages
Il s’agit d’un cours réussite ou échec dans lequel les étudiantes et les étudiants seront
évalués en fonction de leur participation aux différentes activités d’apprentissage.
3. Matériel nécessaire pour l’activité pédagogique
Les étudiantes et les étudiants devront rechercher les documents nécessaires sur le Web et à
travers les services de la bibliothèque.
4. Références
Ce cours ne comporte pas de source de référence spécifique.
INF 711 Page 3
Echelard, Vincent
```

### INF712 - Jouabilité en jeu vidéo (1 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF712.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Faculté des sciences
Centre de formation en technologies de l’information
Plan de cours
Cours : INF712 – Jouabilité en jeu vidéo
Nombre de crédits : 1
Trimestre : Hiver 2023
Enseignant : Mathieu Charron
1. Mise en contexte
La jouabilité est un des aspects cœur du jeu vidéo en couvant le gameplay, les interfaces
et l’expérience utilisateur. Plusieurs considèrent la jouabilité comme la « raison d’être »
du jeu, soit la raison pour laquelle le jeu a été développé et pour laquelle les joueurs y
jouent.
Les équipes de développement de jeu s’intéressent particulièrement à la jouabilité, et
consacrent une quantité significative de ressources à son élaboration. Les
programmeurs jouent un rôle clef à cette tâche puisqu’ils implémentent et développent
les outils permettant de mettre en place la jouabilité.
2. Place du cours dans le programme
Ce cours s’inscrit dans le programme du diplôme d'études supérieures spécialisées de
2e cycle en développement du jeu vidéo. Il vise à développer chez l’étudiant une
connaissance et une expérience du développement de la jouabilité en jeu vidéo. Une
fois en industrie, l’étudiant devrait être en mesure de rapidement se repérer et
contribuer au projet.
Prérequis :
• INF737 — Conception orientée objet avancée
Le cours présume une maîtrise de la programmation générale et de la
programmation orienté objet
Concomitants :
• INF708 — Processus de production d’un jeu vidéo
Le cours requiert la mise en place et l’implémentation de la jouabilité dans le
contexte d’un développement avec l’engin Unreal. Le cours suppose que
l’étudiant possède certaines notions d’Unreal et se concentre sur les
fonctionnalités pertinentes à la jouabilité.
• INF710 — Projet intégrateur en jeu vidéo
Le cours appuie et s’intègre au projet intégrateur réalisé dans le cours INF710.
INF712 — H2023 Page 1
Mathieu Charron
3. Descripteur du cours
1 crédit — 15 heures de cours — 3 heures d’atelier — 27 heures de travail et remises
Ce cours vise à donner à l’étudiant une connaissance large de la jouabilité en jeu vidéo.
Les principes abordés durant le cours toucheront tant aux principes théoriques de
design qu’aux principes pratiques permettant d’implémenter la jouabilité. Les étudiants
seront exposés à différents composants de la jouabilité, notamment le design de jeu,
l’architecture et autres « patterns », objectifs et challenges, les mécaniques de jeu et les
interfaces et expériences utilisateur (UI/UX).
Le cours sert aussi d’appuis au projet intégrateur réalisé dans le cadre du cours INF710.
À cet égard, les étudiants seront amenés à considérer leur projet intégrateur sur l’axe de
la jouabilité.
4. Objectifs spécifiques
Au terme du cours, l'étudiant sera en mesure de :
• Identifier les différentes composantes de jouabilité d’un jeu
• Comprendre l’intention de design derrière les composantes de jouabilité
• Juger l’efficacité des moyens utilisés pour atteindre les objectifs de jouabilité
• Analyser un design dans le but de proposer des implémentations de jouabilité
• Reconnaître les principes d’UI/UX et qualifier leur impact sur la jouabilité
• Reconnaître et utiliser les architectures gameplay fréquemment employées
• Produire du code gameplay structuré, flexible et extensible
• Être familier avec les fonctionnalités de jouabilité sous Unreal Engine
5. Approche pédagogique préconisée
La matière sera transmise au moyen d’exposés magistraux auxquels les étudiants sont
fortement encouragés à contribuer au moyen de questions et commentaires.
Des rétroactions sur le projet intégrateur prenant la forme de discussions informelles
avec les équipes auront aussi lieu. Ces discussions visent à éclaircir, répondre aux
questions et confirmer l’approche de jouabilité prise par les équipes dans le projet.
Les étudiants sont d’ailleurs encouragés à proposer des sujets de jouabilité pertinents à
leur projet intégrateur pour que ceux-ci soient abordés en classe.
Le cours fait appel à Martin Dozois en tant qu’enseignant-conférencier pour couvrir les
aspects UI/UX inhérents aux interfaces. Martin Dozois animera deux séances durant la
session.
INF712 — H2023 Page 2
Mathieu Charron
6. Calendrier des séances
Séance Durée Date Contenu prévu
Séance 1 3 h À déterminer • Introduction à la jouabilité
• Introduction au design de jeu
Séance 2 3 h À déterminer • Principes UI/UX
(Martin Dozois)
Séance 3 3 h À déterminer • Introduction au design de jeu (suite)
• Approche « Data Driven »
Séance 4 3 h À déterminer • Architecture de jouabilité
Séance 5 3 h À déterminer • Jouabilité numérique
• Domaines numériques
• Génération et sélection aléatoire
Séance 6 3 h À déterminer • Atelier UI/UX
(Martin Dozois)
7. Évaluation de l’apprentissage
L’évaluation du cours se fait directement en lien avec le projet intégrateur INF710.
Description Pondération
Livrable 1 — Design de jeu initial 25 %
• Définition du design de jeu projeté dans le projet intégrateur
Livrable 2 — Design de jeu final 25 %
• Définition du design de jeu tel qu’implémenté dans le projet
intégrateur
• Analyse des modifications effectuées depuis le design initial
• Analyse des améliorations potentielles projetées
Livrable 3 — Rétrospective de jouabilité 50 %
• Description et analyse des requis d’implémentation dans le
projet intégrateur
Se référer aux énoncés pour tous les détails et dates de remises.
INF712 — H2023 Page 3
Mathieu Charron
8. Références
• The Art of Game Design: A Book of Lenses par Jesse Schell
o ISBN-10: 1138632058
o ISBN-13: 978-1138632059
• Game Programming Patterns par Robert Nystrom
o ISBN-10 : 0990582906
o ISBN-13 : 978-0990582908
• Fundamentals of Game Design par Ernest Adams
o ISBN-10: 0321929675
o ISBN-13: 978-0321929679
Un document dont le texte et la structure se rapportent à des textes intégraux tirés d'un
livre, d'une publication scientifique ou même d'un site Internet doit être référencé
adéquatement. Lors de la correction de tout travail, individuel ou de groupe, une
une activité pédagogique et b) l'attribution de la note E ou de la note 0 pour un travail,
10. Retard
Tout étudiant, toute étudiante, qui omet de remettre un extrant au moment prescrit par
l'échéancier, doit rencontrer l’enseignant afin de déterminer une nouvelle date de
remise. Dans tous les cas, une pénalité de 10 % par jour de retard est imposée.
11. Contact
Mathieu Charron — Enseignant
Martin Dozois — Enseignant-conférencier
INF712 — H2023 Page 4
Mathieu Charron
```

### INF713 - Intégration des médias numériques en jeu vidéo (2 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF713.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Faculté des
sciences
Département
d’informatique
Cours : INF 713 Intégration des médias numériques en jeu vidéo
Trimestre : Hiver 2024
Enseignant : Brian McWilliams
⦁ Mise en contexte
Les médias numériques sont omniprésents aujourd’hui dans nos vies. La plus grande
partie du contenu que nous consommons est maintenant numérique : images (JPEG,
PNG), audio (MP3, Vorbis), vidéo (H.264, VP9). Nous pouvons aussi penser aux
plateformes de vidéos diffusés en flux continu (streaming) et aux nouvelles
plateformes de jeux vidéo diffusés en flux continu. Les médias numériques sont aussi
au cœur de la production de jeux vidéo. Fichiers de son, textures compressées et effets
spéciaux. Ce cours se verra une introduction aux médias numériques et à leurs
utilisations dans le contexte d’un jeu vidéo.
⦁ Place du cours dans le programme
Le cours présume chez l’étudiant (étudiante) une connaissance de la programmation, et
du langage C++ en particulier.
Concomitante : Projet intégrateur en jeu vidéo (INF 710).
Les notions vues dans ce cours devront être appliquées dans le projet intégrateur.
L’évaluation des acquis de INF 713 se fera à l’intérieur du projet intégrateur.
Préalable : le cours d’Éléments fondamentaux d’infographie en jeu vidéo (INF 707).
Une compréhension des concepts de base de l’infographie 3D sera nécessaire pour ce
cours. En particulier, INF 713 approfondira l’utilisation des shaders.
⦁ Objectifs généraux
Ce cours permettra aux étudiantes et étudiants du programme de « Diplôme de
développement du jeu vidéo » de maîtriser les outils fondamentaux du traitement et de
l’analyse des images ainsi que l’audionumérique par programmation et implémenter
ces connaissances dans la création d’outils de développement en jeu vidéo.
Les étudiants et étudiantes seront amenés à appliquer les concepts vus dans le cours à
1
travers le développement d’un jeu vidéo en 3D.
⦁ Objectifs spécifiques
À la fin de ce cours, l’étudiante ou l’étudiant sera capable de :
⦁ Utiliser les concepts de colorimétrie dans le traitement d’images.
⦁ Comprendre différentes techniques de compression d’image numérique. En
particulier, les différents formats supportés par le GPU.
⦁ Appliquer des transformés, filtres, convolutions et restaurations sur des
images en c++.
⦁ Comprendre les fondements de l’encodage et du décodage de signal audio et
vidéo.
⦁ Planification hebdomadaire
Note : L’organisation hebdomadaire est donnée à titre indicatif. Des ajustements en
cours de session seront faits en fonction des besoins des étudiants dans leur
projet intégrateur.
Séance Contenu prévu
Séance 1 Encodage — décodage et manipulation de fichier audio.
Séance 2 Colorimétrie — Compression d’images numériques
Séance 3 Traitement d’images – Opérations ponctuelles
Séance 4 Traitement d’images – Opérations locales
Séance 5 Encodage — décodage et manipulation de fichier vidéo.
⦁ Approche pédagogique préconisée
L’objectif principal de ce cours étant l’intégration des concepts d’infographie
dans une application interactive de type jeu vidéo, les séances s’organiseront
autour de trois pôles d’activité :
⦁ Présentation des concepts théoriques en classe.
⦁ Ateliers où l’étudiant est amené à appliquer les concepts vus en classes.
⦁ Présentation et révision des ateliers pratiques. Ceux-ci sont
habituellement donnés à l’étudiante (l’étudiant) sous forme de travail
pratique formatif.
2
⦁ Évaluation de l’apprentissage
Description Pondération
Travail pratique individuel 30 %
Intégration de l’engin audio Wwise dans le projet. 10 %
⦁ Gestion intelligente du son.
⦁ Options de configuration.
Médias numériques dans le projet intégrateur 60 %
⦁ L’enseignant va définir une tâche de médias numérique à
implémenter dans le projet d’intégration.
⦁ L’enseignant va communiquer les critères sur lesquels il va
porter attention aux étudiants au courant de la session.
Un document dont le texte et la structure se rapportent à des textes intégraux
tirés d’un livre, d’une publication scientifique ou même d’un site Internet doit
être référencé adéquatement. Lors de la correction de tout travail individuel ou
rendement scolaire ou quant à la réussite d’une exigence relative à une activité
activité pédagogique et b) l’attribution de la note E ou de la note 0 pour un
⦁ Adresse électronique
⦁ Bibliographie
Références
⦁ Steve Marschner and Peter Shirley, Fundamentals of Computer Graphics
(Fourth Edition), A K Peters/CRC Press, 2016, ISBN-13
978-1482229394
⦁ Tomas Akenine-Mller, Eric Haines, and Naty Hoffman, Real time
3
rendering (fourth edition), A K Peters/CRC Press, 2018, ISBN :
978-1138627000
⦁ Erik Reinhard, Wolfgang Heidrich, Paul Debevec, Sumanta Pattanaik,
Greg Ward, Karol Myszkowski.. High Dynamic Range Imaging:
Acquisition, Display, and Image-Based Lighting (The Morgan
Kaufmann Series in Computer Graphics). Morgan Kaufmann Publishers
Inc, 2010, ISBN 978-0123749147.
⦁ Eric Lengyel, Foundations of Game Engine Development, Volume 2:
Rendering, Terathon Software LLC, 2019, ISBN: 978-0985811754
4
```

### INF714 - Programmation distribuée (2 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF714.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Faculté des sciences
Centre de formation en technologies de l’information
Plan de cours
Cours : INF714 – Programmation distribuée
Trimestre : Hiver 2019
Enseignant : Jean-Philip Desjardins
1. Mise en contexte
Les applications d’aujourd’hui dépendent de plus en plus de l’interaction de plusieurs
machines pour offrir des expériences utilisateurs plus évoluées et connectées. L’industrie
du jeu vidéo n’échappe pas à cette mouvance, se transformant petit à petit pour ajouter
des nouvelles fonctionnalités dépendant d’une panoplie de serveurs qui doivent travailler
ensemble. Le « Game as a Service » deviendra un incontournable dans les années à venir
et les développeurs de jeu vidéo de demain devront être au fait des concepts des
systèmes distribués pour être plus efficaces dans leur travail.
2. Place du cours dans le programme
Ce cours s’inscrit dans le programme du diplôme d'études supérieures spécialisées de 2e
cycle en développement du jeu vidéo. Il a pour but d’initier les étudiants et étudiantes
aux différentes problématiques de la création de services en ligne distribués pour les jeux
vidéo. À travers des présentations théoriques et la réalisation d’applications distribuées,
l’étudiant se familiarisera avec les diverses approches pour résoudre les problématiques
typiques.
3. Descripteur du cours
Ce cours amènera l’étudiante et l’étudiant à maîtriser l’implantation des concepts multi-
joueurs au sein d’un jeu vidéo. Il pourra repérer et évaluer les problèmes qu’entraîne leur
implantation. L’étudiant comprendra et maîtrisera diverses implantations de systèmes
dits distribués.
4. Objectifs spécifiques
À la fin de cette activité pédagogique, l’étudiant sera capable de :
• Concevoir une architecture logicielle qui soutient les services en ligne d’un jeu;
• Implémenter des fonctionnalités au sein d’un service en ligne d’un jeu;
• Comprendre les différents enjeux de mise en œuvre de ces services.
INF714 Page 1
Jean-Philip Desjardins version 2019-01-22
5. Contenu
Contenu théorique
• Architecture de systèmes distribués;
• Utilisation au sein des jeux vidéo;
• Difficultés et enjeux de conception;
• Concepts d’analytique en jeu vidéo.
Contenu pratique
• Création d’un service back-end et déploiement;
• Utilisation de bases de données distribuées;
• Création d’un serveur dédié et scaling;
• Création d’un élément de gameplay distribué;
• Suivi de l’infrastructure et analyses sur un système de jeu.
6. Approche pédagogique préconisée
Le cours aura un fort penchant sur l’aspect pratique pour donner aux étudiants une
mainmise sur les sujets qui seront abordés dans les présentations théoriques. Les
concepts du cours seront appliqués au projet intégrateur INF710.
Les technologies infonuagiques ainsi que la plateforme .NET Core (langage C# et
ASP.NET Core) supporteront le développement des travaux. Puisqu’il est présumé que
les étudiants ne sont pas initiés à ces technologies, des squelettes d’application seront
fournis pour permettre aux étudiants de garder le focus sur les problématiques de la
programmation distribuée.
Le cours abordera aussi l’aspect de l’utilisation des services développés au sein du
projet intégrateur en utilisant le langage C++ et les fonctionnalités présentes dans
Unreal Engine 4.
INF714 Page 2
Jean-Philip Desjardins version 2019-01-22
7. Calendrier des séances de cours
Date Activité
Cours 1 Présentation théorique (3 heures)
(2019-01-23) - Introduction aux systèmes distribués
- Utilisation dans le domaine du jeu vidéo
- Architectures typiques
- Introduction aux technologies infonuagiques
Cours 2 Présentation théorique (2 heures)
(2019-01-30) - Concepts de programmation back-end distribuées
- Introduction à .NET Core et ASP.NET Core
Pratique (1 heures)
- Création d’un service back-end de base
Cours 3 Présentation théorique (2 heures)
(2019-02-04) - Concepts de bases de données distribuées
Pratique (1 heure)
- Utilisation de base de données dans un service
back-end
Cours 4 Examen (2 heures)
(2019-03-04) Présentation théorique (1 heure)
- Utilisation d’un service back-end au sein d’Unreal
Engine 4
Cours 5 Pratique (3 heures)
(2019-03-11) - Utilisation d’un service back-end dans un projet
Unreal Engine 4.
Cours 6 Présentation théorique (2 heures)
(2019-03-13) - Concepts de suivi et d’analytique appliqués au jeu
vidéo
Pratique (1 heure)
- Gestion de suivi et création de rapports d’analyse
Cours 7 Présentation théorique (2 heures)
(2019-03-20) - Hébergement de serveurs dédiés et orchestration
Pratique (1 heure)
- Création de service de matchmaking et de création
de serveur
Cours 8 Présentation théorique (2 heures)
(2019-03-25) - Synchronisation distribuée
Pratique (1 heure)
- Création d’un leaderboard
Cours 9 Pratique (3 heures)
(2019-04-22) - Utilisation des nouvelles fonctionnalités dans un
projet Unreal Engine 4.
Cours 10 Examen final
(2019-05-01)
INF714 Page 3
Jean-Philip Desjardins version 2019-01-22
8. Évaluation de l’apprentissage
Modalités d’évaluation
Les étudiantes et étudiants seront évalués de cette manière dans ce cours :
- Examen : 15%
- Examen final : 35%
- Travaux pratiques : 50%
Un document dont le texte et la structure se rapportent à des textes intégraux tirés d’un
livre, d’une publication scientifique ou même d’un site Internet doit être référencé
adéquatement. Lors de la correction de tout travail, individuel ou de groupe, une
tromper quant au rendement scolaire ou quant à la réussite d’une exigence relative à une
pédagogique et b) l’attribution de la note E ou de la note 0 pour un travail, un examen ou
l’enseignement de la Faculté des sciences.
10. Contact électronique
Tout le contenu du cours et des liens vers des articles reliés aux sujets couverts seront
présents sur le site Moodle du cours.
INF714 Page 4
Jean-Philip Desjardins version 2019-01-22
```

### INF737 - Conception orientée objet avancée (3 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF737.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
Faculté des sciences
Centre de formation en technologies de l’information
Cours : INF 737 – Conception orientée objets avancée
Trimestre : Automne 2023
Enseignant : Patrice Roy
1. Mise en contexte
Ce cours présume qu’a priori, l’étudiant(e) aura un bagage de connaissances sur :
• La programmation traditionnelle procédurale : découpage, procédures et fonctions, les
diverses déclinaisons du passage de paramètres, etc.
• Les idées fondamentales de la programmation orientée objet (POO) que sont la classe et
l’instance, les attributs, les méthodes, etc.
• Les idées de base associées à la gestion de la mémoire allouée dynamiquement et à la
gestion des ressources de manière générale.
• Certaines des structures de données parmi les plus connues, dont le tableau, la liste
chaînée, la pile et la file.
L’étudiant(e) devrait aussi avoir une connaissance suffisante de la syntaxe de C++ afin de
pouvoir comprendre les exemples écrits dans ce langage qui seront présentés durant les
cours et effectuer les travaux demandés. Notez que C++, comme Java, C#, JavaScript et
plusieurs autres langages, tire en partie sa syntaxe de celle du langage C.
L’approche OO étant le modèle dominant à plusieurs égards dans l’industrie du
développement logiciel, et plus spécifiquement dans le développement de logiciels de jeux
vidéo, ce cours visera à assurer l’acquisition par l’étudiant(e) d’un bagage préalable à
l’ensemble des cours du programme impliquant ce type de développement logiciel
spécialisé. D’autres approches (programmation fonctionnelle, programmation générique)
s’ajouteront à l’approche OO dans ce cours pour nous permettre de réaliser du code à la
fois plus élégant et plus efficace.
INF 737 – A2023 Page 1
Roy, Patrice (chargé de cours à forfait)
2. Place du cours dans le programme
Le modèle objet est un incontournable de presque tout développement informatique en
industrie aujourd’hui. La pensée OO telle que nous l’appliquons en informatique sauve
du temps, de l’argent, et a amélioré de manière significative la qualité des outils logiciels.
Comme pour la plupart des modes de pensée, bien comprendre le modèle objet implique
l’avoir appliqué au préalable pour en saisir les nuances et les enjeux. Se limiter à une
couverture abstraite ne suffit pas à développer une compétence opérationnelle. C’est
pourquoi nous allons apprendre ici comment programmer selon le modèle OO, avec le
langage le plus largement répandu dans le domaine des jeux vidéo.
Le cours s’intégrera conceptuellement aux cours de la même session à titre de fournisseur
de stratégies de programmation, et servira aussi de fondation au cours INF709 –
Concepts spécialisés de programmation en jeu vidéo de la session suivante.
3. Objectifs généraux
Ce cours se propose de donner à l’étudiant(e) une connaissance appliquée de la
programmation et de la philosophie OO, ainsi que de certains éléments de conception
logicielle avancée.
Le terme « connaissance appliquée » signifiera à la fois le savoir permettant de
comprendre les systèmes développés selon les principes sous-jacents au modèle OO qui
seront couverts, et le savoir-faire requis pour en tirer soi-même profit dans un contexte de
développement.
Exprimé en termes généraux, nous présumerons de l’étudiante ou de l’étudiant une
connaissance des bases de la POO, et nous viserons à raffiner l’application de ces
connaissances face à des problèmes concrets et à l’aide de stratégies éprouvées ou
novatrices.
Afin d’atteindre cet objectif, nous développerons une compréhension opérationnelle du
langage de programmation C++, qui est le plus répandu dans l’industrie du jeu. Ceci sera
un atout pour vous dans votre carrière.
INF 737 – A2023 Page 2
Roy, Patrice (chargé de cours à forfait)
4. Objectifs spécifiques
Au terme du cours, l’étudiante ou l’étudiant sera capable :
➢ D’identifier quel type de problème se prête le mieux à une solution OO.
➢ D’expliquer les avantages d’une solution OO.
➢ D’analyser un problème pour y offrir une solution OO.
➢ De rédiger un programme OO afin de résoudre un problème concret.
➢ De respecter des standards de programmation.
➢ De tirer profit des divers principes de la programmation OO.
➢ De développer à l’aide d’une hiérarchie de classes existante.
➢ De produire une hiérarchie de classes.
➢ De généraliser les comportements par polymorphisme.
➢ De reconnaître les limites de l’héritage et d’en comprendre les alternatives.
➢ D’utiliser des conteneurs standards.
➢ D’utiliser des algorithmes.
➢ D’appliquer un schéma de conception (Design Pattern) et, de manière générale, le
modèle OO à un problème de développement logiciel.
➢ De reconnaître une opportunité d’application judicieuse d’un schéma de conception.
5. Planification hebdomadaire
Le cours suivra une philosophie appliquée. Nous commencerons par un volet révision
mêlant concepts et exercices, puis nous plongerons dans des stratégies pour appliquer
efficacement l’approche OO et pour montrer qu’il est possible d’écrire du code à la fois
propre et efficace. C’est dans cette optique d’application efficace que nous examinerons
quelques schémas de conception et quelques idiomes de C++.
INF 737 – A2023 Page 3
Roy, Patrice (chargé de cours à forfait)
La structure prévue pour la session suivra le schéma ci-dessous, avec ajustements au
besoin (et il y en aura). Ce schéma se veut plus illustratif que directif, et nous prendrons
des libertés en fonction du rythme de la classe. Notez que les minitests apparaîtront sans
prévenir et ne sont donc pas identifiés dans le schéma.
Idiomes et schémas de
Thèmes
conception
S00 Introduction. Présentation du
TP00 et TP01 cours, du professeur, de la
présentés par le démarche pédagogique.
professeur aux
étudiant(e)s
Révision appliquée quant à
l écriture de programmes
avec C++.
Minitests quasi-
hebdomadaires
Retour appliqué et Singletons (quelques
philosophique sur les bases variantes)
de l approche OO:
• vocabulaire Fabriques (bases)
• encapsulation
• cycle de vie
Intermédiaires (bases)
• héritage
TP00 remis par • polymorphisme
• abstraction L'idiome RAII
les étudiant(e)s
au professeur S06
Décorateurs (bases)
Bases de programmation
générique (teintera le reste
de la session)
Minitests quasi-
hebdomadaires
Conteneurs et algorithmes Itérateurs
standards (introduction; sera
revu en profondeur dans le Observateurs et mécanismes
cours CSP) d abonnement (bases)
Opérateurs, classes
concrètes et homogénéité du
système de types
TP01 remis par
les étudiant(e)s
Héritage sous plusieurs L'idiome Pimpl et quelques
au professeur S12
coutures (privé, protégé, variantes
multiple, virtuel, etc.)
Truc Barton-Nackman et
l idiome CRTP
Refactorisation et
Examen réingénierie
final S14
INF 737 – A2023 Page 4
Roy, Patrice (chargé de cours à forfait)
6. Approche pédagogique préconisée
Pour favoriser l’intégration des nombreux concepts au menu, nous suivrons
essentiellement le modèle suivant :
• Exposés magistraux en classe (possibilité de classe « virtuelle » en fonction des
conditions sanitaires), où les étudiant(e)s sont fortement encouragé(e)s à contribuer par
leurs questions et commentaires.
• Travaux pratiques et exercices à teneur formative, qui permettront aux étudiant(e)s de
mesurer concrètement leur compréhension de la matière explorée, et qui pourront être
corrigés par le professeur ou encore autocorrigés à l’aide d’une grille de vérification,
selon le cas.
• Travaux pratiques à teneur sommative, évalués par le professeur en fonction des
mêmes critères que ceux appliqués dans le cadre des activités formatives;
• Des questions de réflexion (et parfois à saveur technique) sur une base quasi
hebdomadaire, et
• Un contrôle théorique récapitulatif, en toute fin de parcours, vérifiant formellement
l’atteinte des objectifs.
Les questions et contrôles seront conçus en tenant compte du fait que chaque membre
d’une équipe aura contribué activement à la réalisation de chacun des travaux pratiques et
aura bien compris les implications philosophiques et techniques de ces travaux.
INF 737 – A2023 Page 5
Roy, Patrice (chargé de cours à forfait)
7. Évaluation de l’apprentissage
Les évaluations sommatives seront réparties et pondérées comme suit.
Au moins huit minitests, souvent d’une seule question, auront lieu sur une Minitests
(40%)
base relativement régulière, soit une par semaine, la plupart des semaines.
Chaque question portera sur le thème de la semaine précédente ou des deux
semaines précédentes, Les questions seront surtout orientées sur la réflexion,
mais la technique à proprement dit s’y glissera à l’occasion.
Le poids de chacun de ces petits tests sera 5% de la note finale. En général,
le temps alloué pour y répondre sera d’environ 15 minutes, au début du
cours. Si plus de huit minitests ont lieu, alors les huit meilleurs résultats
seront conservés pour chaque étudiant(e).
Deux travaux pratiques seront à réaliser au cours de la session. Chacun Travaux
pratiques
vous demandera, à partir d’un problème concret, d’appliquer le modèle objet (30%)
à l’élaboration et à la réalisation de sa solution. Chacun demandera une part
importante de programmation.
En pratique, nous appliquerons les techniques et concepts du cours au petit
projet de jeu vidéo réalisé dans les autres cours de la session, ou encore au
cours d’intelligence artificielle (à votre choix). Ce que vous livrerez sera
chaque fois un rapport individuel démontrant, code à l’appui, votre capacité
de réaliser un transfert de connaissances et d’appliquer, de manière
pertinente et imaginative, la matière du cours INF737.
Chaque travail aura un poids de 15% sur la note finale.
Un examen final récapitulatif valant 30% de la note finale aura lieu lors de Examen
(30%)
la dernière séance de la session.
Aucun retard ne sera toléré dans la remise des travaux pratiques.
Tout travail devra être produit dans un français jugé de bonne qualité. Une pénalité allant
jusqu’à 5% des points pourra être appliquée à un travail produit dans un français ne
rencontrant pas les standards de qualité de la faculté des sciences.
Les règles de qualité des programmes qui seront distribuées en cours de session seront
applicables aux travaux pratiques et au code rédigé dans le cadre des contrôles.
Un pourcentage de chaque extrant sera consacré à la qualité du français et au
format (présentation).
Toute modification reliée à une date de remise doit avoir été acceptée par le groupe
et la direction du CeFTI dans un délai plus grand qu’une semaine avant l’échéance
de la remise.
INF 737 – A2023 Page 6
Roy, Patrice (chargé de cours à forfait)
Un document dont le texte et la structure se rapportent à des textes intégraux tirés d'un
livre, d'une publication scientifique ou même d'un site Internet, doit être référencé
adéquatement. Lors de la correction de tout travail individuel ou de groupe une attention
au rendement scolaire ou quant à la réussite d'une exigence relative à une activité
pédagogique, et b) l'attribution de la note E ou de la note 0 pour un travail, un examen ou
l'enseignement de la Faculté des sciences.
9. Adresse électronique pour remise des travaux
INF 737 – A2023 Page 7
Roy, Patrice (chargé de cours à forfait)
10.Médiagraphie
Les notes de cours qui vous seront distribuées constitueront votre référence principale pour
la session qui s’annonce. D’autres références vous sont proposées sous la forme d’une
médiagraphie commentée sur le site suivant :
http://h-deb.clg.qc.ca/Liens/Suggestions-lecture.html
Parmi les quelques suggestions que vous trouverez sur ce site, portez particulièrement
attention aux volumes suivants :
• Effective C++, Effective Modern C++ et Effective STL, de Scott Meyers
• Exceptional C++, de Herb Sutter
• Modern C++ Design, par Andrei Alexandrescu
• C++ Coding Standards, par Herb Sutter et Andrei Alexandrescu
• The C++ Programming Language, par Bjarne Stroustrup
• The C++ Standard Library – A Tutorial and Reference, 2nd Edition, par Nicolai
M. Josuttis
• C++ 17 The Complete Guide, par Nicolai M. Josuttis
• C++ Software Design: Design Principles and Patterns for High-Quality Software,
par Klaus Iglberger
Certaines de ces références ne couvrent pas les révisions de C++ depuis C++ 03, mais
sachez que dans ce cours (et dans les notes de cours), nous utiliserons C++ 20, avec
quelques incursions en C++ 23. Vous ne serez donc pas en reste.
Site Web du cours et autres références
Le site Web du cours devrait être, avec les notes de cours en tant que telles, votre référence
principale. Vous y trouverez beaucoup de matériel :
http://h-deb.clg.qc.ca/UdeS/COA/
Je déposerai entre autres sur ce site des références électroniques me semblant pertinentes.
Je vous invite donc fortement à le consulter sur une base régulière.
Mon site principal est :
http://h-deb.clg.qc.ca/
Dans tous les cas, faites attention aux majuscules et aux minuscules puisque l’adresse est
sensible à la casse.
INF 737 – A2023 Page 8
Roy, Patrice (chargé de cours à forfait)
```

### INF781 - Intelligence artificielle appliquée (3 cr.)
Fonte: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF781.pdf (plano oficial público; trimestre/ano do plano consta no texto)
```
INF 781 – Intelligence artificielle appliquée
Objectif général
• Favoriser le développement de compétences touchant la conception et
l’implémentation de stratégies propres à l’intelligence artificielle dans le
contexte du développement de jeux vidéo.
Objectifs spécifiques
Dans le contexte du développement de jeux vidéo et dans le cadre d’un
diplôme de 2ième cycle professionnel :
• L’étudiant ou l’étudiante devra acquérir des notions de base sur les
approches de l'intelligence artificielle classiques et les approches de
l'intelligence artificielle issues des sciences cognitives;
• L’étudiant ou l’étudiante devra acquérir la maîtrise d’un coffret de
solutions de base permettant de résoudre les principaux problèmes
touchant l’intelligence artificielle;
• L’étudiante ou l’étudiant devra être capable d’adapter ces solutions à des
problèmes typique du domaine du jeu vidéo;
• L’étudiant ou l’étudiante devra développer des stratégies permettant le
déverminage de modèles et d’algorithmes liés à l’intelligence artificielle;
et,
• L’étudiante ou l’étudiant devra démontrer sa capacité à maîtriser, de
manière autonome, des stratégies avancées permettant de résoudre des
problèmes touchant l’intelligence artificielle.
Valeurs à développer
• Communication;
• Aptitude à la résolution de problème;
• Esprit d’équipe/collectivité;
• Recherche/autonomie
• Synthèse
Contenu et stratégies pédagogiques
La présentation du contenu du cours se fera selon deux approches : 1) une
étude théorique et pratique des éléments de base associés au développement
de l’intelligence artificielle en jeux vidéo, et 2) l’élaboration d’un projet
synthèse intégrant la conception et l’implémentation d’algorithmes
d’intelligence artificielle appliquée.
De plus, chaque étudiant sera responsable de préparer une présentation orale
et écrite sur un élément de matière qui aura été sélectionné par l’enseignant.
L’étude des éléments de base associés à l’intelligence artificielle visera :
• À comprendre les défis associés au développement d'agents artificiels
dans des environnements riches et variés;
• À comprendre la différence entre les approches classiques et les
approches issues des sciences cognitives;
Le projet synthèse visera quant à lui :
• La recherche de solutions (principe des tables de travail avec rotation
des équipes)
• La mise en contexte des connaissances acquises dans un cadre applicatif.
Évaluation
• 1 Quiz sur les lectures dirigées (individuel) 5%
• 1 Rapport de projet (individuel) 10%
• 1 Rapport de projet (équipe) 10%
• 1 Analyse Théorique (individuel) 25%
Présentation Orale (50%)
Rapport (50%)
• 1 Examen synthèse (individuel) 15%
• 1 Projet synthèse (équipe) 35%
Rapport de projet (50%)
Qualité du code et originalité (25%)
Cartes Mystères (25%)
Planification du cours
Cours #1) Initiation à l'intelligence artificielle appliquée aux jeux
vidéo
2 Sept., 9h
• Présentation des objectifs et de la logistique du cours
• Différences entre IA classique et IA appliquée aux jeux vidéo
• Présentation des lectures dirigées
Cours #2) Architecture de systèmes de prise de décisions
9 Sept., 9h
• Modèle « Sense-Think-Act »
• Présentation du projet synthèse
• Travail individuel sur le projet synthèse
Cours #3) Modélisation de l'environnement et Planification de chemins
16 Sept., 9h
• Modélisation de l'environnement
• Algorithmes de recherche de chemin
• Suivi de chemin et navigation
• Travail individuel sur le projet synthèse
Cours #4) Machines à états finis (Finite State Machines - FSM) et
machines à état finis hiérarchiques (Hierarchical State Machine -
HFSM)
23 Sept., 9h
• Modélisation et implémentation de MÉF/MÉFH
• Avantages et inconvénients
• Travail individuel sur le projet synthèse
• Travail individuel sur le laboratoire FSM/BT
Cours #5) Arbres de comportements (Behavior Trees – BT)
30 Sept., 9h
• Modélisation et implémentation de
• Avantages et inconvénients
• Travail individuel sur le laboratoire FSM/BT
Cours #6) Projet synthèse
7 Oct., 9h
• Capsules théoriques sur l’IA
• Travail en équipe sur le projet synthèse
Cours #7) Préparation pour le séminaire #1
14 Oct., 9h
• Présentation des objectifs pour le séminaire #1
• Travail préparatif pour le séminaire #1
• Travail en équipe sur le projet synthèse
Cours #8) Projet synthèse
21 Oct., 9h
• Capsules théoriques sur l’IA
• Travail préparatif pour le séminaire #1
• Travail en équipe sur le projet synthèse
Cours #9) Projet synthèse
28 Oct., 9h
• Capsules théoriques sur l’IA
• Travail préparatif pour le séminaire #1
• Travail en équipe sur le projet synthèse
Cours #10, #11 et #12) Séminaire #1
4 Nov. 9h, 9 Nov., 9h, 9 Nov., 13h;
• Présentations orales (30 min par personne)
présentation (20 min) + questions (10 min)
• Travail en équipe sur le projet synthèse
Cours #13) Projet synthèse
16 Nov. 9h
• Capsules théoriques sur l’IA
• Travail en équipe sur le projet synthèse
• Travail préparatif pour le séminaire #2
Cours #14) Examen Synthèse
23 Nov. 9h
• Examen individuel (durée 2h)
• Travail en équipe sur le projet synthèse
• Travail préparatif pour le séminaire #2
Cours #15) Séminaire #2
30 Nov. 9h
• Présentation des projets synthèse (40 min par équipe)
- présentation (30 min) + questions (10 min)
Bibliographie
Obligatoires
L'intelligence artificielle en image. Howard Selina / Henry Brighton.
EDP Sciences. 2015.
Artificial Intelligence for Games, Ian Millington & John Funge, CRC
Press, 2019, 3e édition.
Remises
16 Septembre
Quiz sur les lectures dirigées
30 Septembre
Mini-rapport de projet #1 (individuel)
4 Novembre
Mini-rapport de projet #2 (équipe)
9 Novembre
Remise du rapport et du matériel de présentation du séminaire #1
(individuel)
23 Novembre
Examen synthèse (individuel)
30 Novembre
Remise du code source du projet synthèse et du matériel de présentation
du séminaire #2 (équipe)
3 Décembre, 23h59
Remise du rapport du projet synthèse (équipe)
```


## 8. Lacunas
Sessão exata de cada curso (somente INF710 sugere); fichas oficiais de curso; plano INF711 está no anexo mas sem bibliografia; alguns anos de plano são antigos (2019-2024).
