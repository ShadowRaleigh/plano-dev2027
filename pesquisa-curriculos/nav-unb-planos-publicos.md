# UnB: planos de ensino públicos de Compiladores, Autômatos, Linguagens de Programação e Desenvolvimento de Jogos

Pesquisa feita em 26 e 27/11/2026, só em fontes públicas, sem login no SIGAA, sem baixar arquivos por curl, script ou navegador. O único PDF lido foi o do PPC, aberto pelo WebFetch (a cópia temporária foi guardada pela própria ferramenta em sua pasta de resultados, não por mim; nada foi baixado para a subpasta unb-pdfs ou para o repositório).

## Resultado geral

- Nenhum plano de ensino por turma (cronograma semanal, avaliações com pesos, projetos oficiais) das quatro disciplinas aparece em fonte pública do CIC. As páginas dos docentes em cic.unb.br trazem apenas Lattes, e-mail e a lista de semestres em que lecionaram; não há link para página pessoal, GitHub ou material de aula. A página "Guias e roteiros" do CIC não tem planos de ensino.
- Achado oficial mais valioso: o PPC do Bacharelado em Ciência da Computação (matriz 1856/4, aprovado pela Resolução CEPE nº 0142/2026, com alterações de 12/08/2026) traz ementa e bibliografia atualizadas de CIC0093, CIC0161 e CIC0204. Em CIC0093 e CIC0161 a bibliografia do PPC difere da do programa antigo do SIGAA. O PPC não traz cronograma, avaliação nem projetos.
- Para trabalhos pedidos, só há material não oficial de alunos (Haskell/BNFC em LP, SDL2 em IDJ, transpilador C para Python em Compiladores), sem semestre ou professor confirmados em boa parte dos casos.
- Lattes dos docentes não foi aberto.

## Fontes oficiais gerais

- PPC do Bacharelado em Ciência da Computação (154 páginas). Página pública do PPC no SIGAA: https://sigaa.unb.br/sigaa/public/curso/ppp.jsf?lc=pt_BR&id=414599 , que leva por redirecionamento a https://arquivos.unb.br/arquivos/2026007107570d4246784c66a8bf54b99/ppc_bcc_1856_4_12_08_2026.pdf . O link antigo https://cic.unb.br/images/uploads/2019/12/ppc_bcc.pdf (versão de 2015, citada em buscas) hoje responde 403 Forbidden.
- Páginas de docentes no CIC (disciplinas e semestres lecionados, sem material): https://cic.unb.br/pessoa/germana-menezes-da-nobrega/ , https://cic.unb.br/pessoa/thiago-paulo-faleiros/ , https://cic.unb.br/pessoa/marcelo-ladeira/ , https://cic.unb.br/pessoa/vander-ramos-alves/ , https://cic.unb.br/pessoa/carla-denise-castanho/ , https://cic.unb.br/pessoa/claudia-nalon/
- Docentes por disciplina conforme essas páginas: Germana Nóbrega lista CIC0204 e CIC0158 de 2023.1 a 2026.2; Thiago Faleiros lista CIC0161 (além de CIC0002, CIC0095, CIC0269); Marcelo Ladeira lista CIC0093 e CIC0104; Vander Ramos Alves lista CIC0093 de 2023.1 a 2026.2, mais CIC0087, CIC0101, CIC0133 (2025.2), CIC0208 e CIC0209; Carla Castanho lista CIC0004, CIC0087 e CIC0191 (2023 a 2026). Cláudia Nalon, em sua página atual, lista só CIC0182 Lógica Computacional 1 e DPG1161; não consegui confirmar que lecionou Compiladores recentemente (um agregador de terceiros, Escavador, a lista como monitora/auxiliar de Tradutores CIC 116459 em 2014, 2016 e 2018, o que é fonte secundária).
- SIGAA público, disciplinas ministradas por Carla Castanho (sem links de plano): https://sigaa.unb.br/sigaa/public/docente/disciplinas.jsf?siape=2497584

---

## CIC0204 Compiladores

### Fonte oficial

- Ementa e bibliografia do PPC (matriz 1856/4, página 146 do PDF do PPC, URL acima). Ementa: "Histórico dos compiladores. Classificação de tradutores. Estrutura geral de um tradutor. Análise léxica. Análise sintática. Análise semântica. Geração de código. Especificação e implementação." Bibliografia básica e complementar idênticas às do programa do SIGAA já registrado em nav-unb.md (Aho et al., Grune et al., Hansen, Kowaltowski, Louden, Rice e Toscani, Aho e Ullman vols. 1 e 2).
- Texto do PPC sobre o componente (seção de justificativa dos componentes, mesmo PDF): "aplica os conhecimentos sobre os diferentes modelos computacionais, em especial sobre autômatos finitos, para a implementação de linguagens de programação. São vistas técnicas utilizadas na construção de compiladores e/ou interpretadores, que são implementadas como parte das atividades do componente." Indica que há implementação prática, sem detalhar projeto.
- Cronograma, avaliações e pesos, projeto oficial, bibliografia atual do professor: não encontrado. Motivo: nenhuma página pública do CIC ou de Germana Nóbrega traz plano; a página da docente no CIC só lista a disciplina nos semestres 2023.1 a 2026.2.

### Fonte não oficial

- https://github.com/pedrolrm/compiladores-unb e https://pedrolrm.github.io/compiladores-unb/ : projeto de aluno da disciplina de Compiladores da UnB; semestre e professora não informados (não dá para afirmar que é CIC0204 do campus Darcy Ribeiro nem de qual docente). Pedia um compilador/transpilador em C com Flex e Bison que traduz um subconjunto de C para Python 3, em quatro etapas: análise léxica (erros por linha e coluna), sintática (gramática livre de contexto e AST), semântica (tabela de símbolos, tipos, limites de vetores, retorno) e geração de código. Escopo excluía ponteiros, structs e switch. Ferramentas: C, Flex, Bison, Python 3, make, MkDocs. Nada sobre notas ou prazos.

### Material de outra unidade (não é CIC0204; registrado só como referência)

- Faculdade UnB Gama (FGA), Compiladores para Engenharia de Software, professor Bruno Ribas, 2024-2 (cabeçalho inconsistente com "2024/1" no texto): https://www.brunoribas.com.br/compiladores/2024-2/ . Aulas às terças e quintas, 60 h, MF = ((P1+P2)/2 × 8 + T1 × 2)/10 (provas 80%, projeto 20%), aprovação com MF ≥ 50 e 75% de frequência; provas em 5/12 e 30/01, reposição em 13/02, entrega do projeto em 18/02. Projeto individual ou em equipes de até 4: compilador PDDL para SAS em lexer (20%), parser (40%) e gerador (40%), com Flex, Bison, C/C++/Python 3, correção pelo MOJ. Conteúdo: expressões regulares, AFD/AFN, autômatos com pilha, GLC, análise léxica e sintática (top-down, LR/SLR), geração de código. Bibliografia citada: Kowaltowski, Implementação de Linguagens de Programação; Tremblay e Sorenson; Wirth, Compiler Construction; Singh. Plano de 2019.1 do mesmo professor: https://www.brunoribas.com.br/compiladores/2019-1/Plano-Aula-Compiladores.pdf (não aberto).
- Slides de Edson Alves, Compiladores na FGA: https://github.com/edsomjr/Compiladores . Cinco unidades: introdução; compilador simples de uma passagem; análise léxica; análise sintática (GLC, top-down); tradução dirigida pela sintaxe. Sem semestre, cronograma, avaliação ou bibliografia na página. Edson Alves é da FGA, e não do CIC; não achei registro dele lecionando CIC0204.

---

## CIC0161 Autômatos e Computabilidade

### Fonte oficial

- Ementa e bibliografia do PPC (matriz 1856/4, página 142 do PDF). Ementa igual à do SIGAA ("Linguagens regulares, livres de contexto, sensíveis ao contexto, recursivas, recursivamente enumeráveis e não recursivamente enumeráveis... Complexidade: NP-completude, espaço-completude."). A bibliografia do PPC é diferente do programa antigo do SIGAA:
  - Básica: Hopcroft, J. E.; Motwani, R.; Ullman, J. D., Introdução à teoria de autômatos, linguagens e computação (Elsevier, 2002); Sipser, M., Introdução à teoria da computação (Thomson, 2007); Sipser, M., Introdução à teoria da computação (Cengage Learning, 2007, recurso online).
  - Complementar: Lewis, H. R.; Papadimitriou, C., Elementos da Teoria da Computação (Bookman, 2000); Linz, P., An Introduction to Formal Languages and Automata (Jones & Bartlett Learning, 2017).
- O PPC cita CIC0161 como componente que explora os limites teóricos da computação (junto com Teoria e Projeto de Algoritmos/complexidade), sem detalhar.
- Cronograma, avaliações, projetos, bibliografia atual do professor: não encontrado. A página de Thiago Faleiros no CIC lista CIC0161 mas sem links. Buscas por site pessoal, GitHub e Aprender3 não retornaram nada; busca no GitHub por CIC0161 não achou repositório de turma.

### Fonte não oficial

- Nenhuma encontrada com certeza. Resultados como https://mat.unb.br/ayala/LECTURES/LFA/lfa.html (Linguagens Formais e Autômatos, curso de outro departamento da UnB) não são da disciplina e não foram abertos.

---

## CIC0093 Linguagens de Programação

### Fonte oficial

- Ementa e bibliografia do PPC (matriz 1856/4, página 135 do PDF). Ementa: "Introdução aos conceitos: variáveis, expressões, escopo, comandos, tipagem, procedimentos, tipos de dados, abstração e controle. Paradigmas e linguagens de programação: imperativas, lógicas e orientadas a objetos." Bibliografia muito mais atual que o programa de 1998.2 do SIGAA:
  - Básica: Pratt, T. W.; Zelkowitz, M. V., Programming languages: design and implementation (4th ed., Prentice-Hall of India, 2008); Sebesta, R. W., Conceitos de linguagens de programação (9. ed., Bookman, 2011); Sebesta, R., Conceitos de linguagens de programação (11. ed., Bookman, 2018, recurso online).
  - Complementar: Ranta, A., Implementing Programming Languages (College Publications, 2012).
- Cronograma, avaliações, projetos e bibliografia dos professores atuais: não encontrado em fonte oficial pública. As páginas de Marcelo Ladeira e Vander Ramos Alves no CIC listam CIC0093 sem links de material. A ementa do PPC é de paradigmas imperativo, lógico e OO; não menciona funcional, embora os repositórios abaixo mostrem Haskell.

### Fonte não oficial (trabalhos de alunos, semestre 2020/2; professor não informado nas páginas)

- https://github.com/bananahell/trabalhoLP-Haskell : trabalho 1 de Linguagens de Programação, UnB, 2020/2. O README do enunciado (https://raw.githubusercontent.com/bananahell/trabalhoLP-Haskell/master/Enunciado.txt) descreve o trabalho "UnB Care" em Haskell: 10 questões valendo 10 pontos mais 1 questão extra de 1 ponto; implementar funções em UnBCare.hs respeitando tipos dados (ModeloDados.hs e Exemplos.hs fixos); entrega só do UnBCare.hs, individual, via Aprender 3. Critérios: casos de teste de Exemplos.hs 40%, casos de teste da equipe de avaliação (monitores e professor) 40%, código-fonte (individualidade, correção, robustez, legibilidade) 20%. Trabalhos duplicados ou ilegíveis não são aceitos. Ferramenta: ghci.
- https://github.com/bananahell/trabalhoLP-CriaLinguagem : trabalho 2, 2020/2, em grupo (três autores). Pedia criar uma linguagem imperativa com sintaxe baseada em Haskell usando BNFC (gera AbsLI.hs) e estender um Interpreter.hs; cinco questões (pastas questao1 a questao5), cada uma com interpretador e Testes.hs.
- https://github.com/IagoBGCarvalho/unb-linguagens-de-programacao : estudos de Haskell (pastas 1-haskell_basico, 2-listas, 3-generalização, Trabalho-02); semestre não informado.
- https://github.com/dede6giu/CIC0093-LP : soluções (pasta Solutions, arquivos .hs); semestre e professor não informados.
- Em resumo, pelo material de alunos, LP na UnB já usou Haskell como linguagem principal e BNFC/interpretador para o segundo trabalho. Não confirma que o mesmo vale para os docentes de 2026.2.

---

## CIC0191 Introdução ao Desenvolvimento de Jogos (IDJ)

### Fonte oficial

- O PPC não traz ementa de IDJ (é optativa; só aparece na tabela de optativas com código antigo CIC0286). Ementa e bibliografia continuam sendo as do SIGAA, já registradas em nav-unb.md.
- Matéria institucional da UnB Ciência, 16/07/2018, sobre a 8ª Exibição de Jogos Digitais: https://unbciencia.unb.br/exatas/79-ciencia-da-computacao/581-o-futuro-esta-nos-games . A disciplina foi criada por Carla Castanho há cerca de dez anos; passou a reunir alunos de Exatas e Humanas, com Design (Tiago Barros), Música (Mário Brasil) e a FGA; os alunos fazem protótipos de jogos em equipes multidisciplinares (designers, programadores, músicos) que simulam uma empresa de jogos; há uma aula conjunta com mais de cem alunos em que as equipes são formadas; quem é de Computação e Engenharia de Software programa, inclusive um motor de jogo (game engine); os jogos ficam em site e repositório e são apresentados na Exibição de Jogos Digitais ao fim do semestre (13 jogos em 2018). Os protótipos não podem ser comercializados e a patente é da UnB. Sem critérios de nota.
- Cronograma, pesos, enunciados oficiais: não encontrado. A página da Carla Castanho no CIC lista CIC0191 sem link de material.

### Fonte não oficial (repositórios de alunos, C++ com SDL2, trabalhos em etapas T1 a T7)

- https://github.com/LTavaresDrumond/IDJ-lucas-tavares-231011650 : turma T01 de 2026.2, o mais recente. README descreve a etapa T1: classe Game (engine em Singleton, com Window e Renderer), State (carrega imagem de fundo e toca música), Sprite (texturas com SDL_image) e Music (música de fundo com SDL_mixer). Ferramentas: g++, make/mingw32-make (MSYS2/MinGW no Windows, Codespaces no Linux), SDL2, SDL2_image, SDL2_mixer, SDL2_ttf. Professora, prazos e nota não informados.
- https://github.com/phbm2003/Trabalho-IDJ-2025.2 : projeto em equipe de 2025.2, um jogo de zumbi; C++, SDL2 (image, mixer, ttf), CMake, Git.
- https://github.com/igorbeduin/IDJ-2019 : 2019/1, "Profª Carla Denise Castanho e seus monitores"; trabalhos T1 a T7, um por branch, todos concluídos; sem enunciados no README; Makefile, pastas assets/include/src.
- https://github.com/bananahell/idj : 2018/1, C++ e SDL2, pasta jogo_idj.
- https://github.com/IagoLobo/idj_example_game : jogo exemplo para ensinar a criar uma engine em C++ com SDL, com "pontos de parada" dos trabalhos em branches; na página só consta a branch master (atualizada em 05/2018). Autor se apresenta como aluno (matrícula 14/0082921), papel de monitor não confirmado.
- https://github.com/victorgmbraga/lokuras-no-espaco : jogo 2D C++ com SDL 1.2, Turma A de 2013, Profª Carla Castanho (resultado de busca; não aberto).
- Em resumo, o padrão observado ao longo dos anos é uma engine incremental em C++/SDL em sete trabalhos (Game, State, Sprite, Music no primeiro), seguida de um jogo final em equipe. Os enunciados dos trabalhos (T2 a T7) e o peso de cada um não foram encontrados publicados.
- Fora do escopo: a disciplina "Introdução aos Jogos Eletrônicos" da FGA (https://github.com/fgagamedev/IJE e https://github.com/GesielFreitas/IJE) é outra disciplina, de outra unidade; não aberta.

---

## PDFs pendentes e URLs não lidas

- PPC antigo do CIC, https://cic.unb.br/images/uploads/2019/12/ppc_bcc.pdf : 403 Forbidden (versão de 2015 com mais ementas; já substituído pelo PPC 2026 acima, que foi lido).
- https://www.brunoribas.com.br/compiladores/2019-1/Plano-Aula-Compiladores.pdf : não aberto; é da FGA, não do CIC.
- web.archive.org é bloqueado pela ferramenta de leitura; não foi possível tentar versões arquivadas das páginas antigas do CIC (por exemplo, páginas pessoais em cic.unb.br/~usuario, que deram 404 ou host inexistente: cic.unb.br/~nalon, www.cic.unb.br).
- Matrícula Web (matriculaweb.unb.br) não resolveu o host a partir da ferramenta de leitura.
