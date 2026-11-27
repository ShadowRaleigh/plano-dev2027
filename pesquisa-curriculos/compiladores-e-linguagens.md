# Disciplinas de compiladores e de projeto/implementação de linguagens: UnB, USP e universidades internacionais

Pesquisa feita em 2026-11-27. Regra seguida: só consta o que apareceu em uma página consultada nesta sessão. O que não foi achado ou estava bloqueado está marcado como "não encontrado" ou "não verificado".

Legenda de confiança:
- **[oficial]**: página da universidade (catálogo, JupiterWeb, SIGAA, site do curso).
- **[oficial, via busca]**: o dado veio do resumo de uma busca sobre uma página oficial, mas a página em si não pôde ser aberta. Tratar como não verificado.
- **[não oficial]**: GitHub de professor ou aluno, guia estudantil.

Limites de acesso desta sessão (afetam o que foi coletado):
- `matriculaweb.unb.br`, `www.cic.unb.br` e o PDF do PPC `cic.unb.br/images/uploads/2019/12/ppc_bcc.pdf` não puderam ser abertos (host fora da rede permitida ou HTTP 403). O PPC da Engenharia de Software da FGA (`software.unb.br/...PPC_Software_2024_12_16.pdf`) também deu 403.
- Os sites de curso do Berkeley CS164 de semestres passados e do semestre atual exigem login (redirecionam para `auth.berkeley.edu`).
- Várias páginas de catálogo/curso devolveram 404 (CMU `csd.cmu.edu/course-profiles/...`, `cs.cmu.edu/~15312/`, Caltech catalog).
- A codificação de caracteres do JupiterWeb vem corrompida. Os acentos abaixo foram restaurados, o texto não foi alterado.

---

## Parte A. Brasil

### A1. UnB, Departamento de Ciência da Computação (CIC), Bacharelado em Ciência da Computação

**Dados verificados (SIGAA público, lista de componentes do departamento)** [oficial]
Fonte: https://sigaa.unb.br/sigaa/public/departamento/componentes.jsf?id=508

| Código | Nome | CH |
|---|---|---|
| CIC0204 | COMPILADORES | 60 h |
| CIC0010 | INTRODUCAO A COMPILACAO | 90 h |
| CIC0106 | TRADUTORES | 90 h |
| CIC0161 | AUTÔMATOS E COMPUTABILIDADE | 90 h |
| CIC0093 | LINGUAGENS DE PROGRAMACAO | 60 h |
| CIC0095 | TEORIA DA COMPUTACAO | 60 h |
| CIC0133 | PROGRAMACAO FUNCIONAL | 60 h |
| CIC0002 | FUNDAMENTOS TEÓRICOS DA COMPUTAÇÃO | 60 h |

- Não existe componente chamado "Linguagens Formais" nem "Paradigmas" nessa lista de 399 componentes. O conteúdo de linguagens formais fica em CIC0161 (Autômatos e Computabilidade).
- Se CIC0010 e CIC0106 estão em currículo vigente ou são legado: não verificado.

**Informações do curso** [oficial]
Fonte: https://cic.unb.br/bach-em-ciencia-da-computacao/
- Total exigido: "214 créditos (3.210 horas)", sendo 146 créditos obrigatórios e 68 optativos do Módulo Integrante; até 24 créditos de Módulo Livre; até 40 créditos de atividades complementares.
- Áreas: Formação Básica, Formação Tecnológica, Formação Complementar.
- A página cita como assuntos do curso: "linguagens formais e autômatos, compiladores, arquitetura de computadores" (sem códigos de disciplina).
- TCC em três disciplinas: Metodologia Científica, Trabalho de Graduação 1 e 2.

**PPC (resumo do SIGAA)** [oficial]
Fonte: https://sigaa.unb.br/sigaa/public/curso/ppp.jsf?lc=pt_BR&id=414599
- Segue a Resolução CNE/CES nº 5/2016.
- Fundamentos teóricos que o PPC exige do egresso: "Linguagens Formais e Autômatos, Compiladores e Arquitetura de Computadores", além de Álgebra, Matemática Discreta, Computabilidade e Complexidade.
- "A ênfase não está em uma linguagem de programação específica."
- A maior parte das obrigatórias divide a carga entre aulas expositivas e laboratório.
- A estrutura curricular ativa é a 1856/4 (criada em 2026). A lista de componentes dessa estrutura não pôde ser aberta (link "#"). Fonte: https://sigaa.unb.br/sigaa/public/curso/curriculo.jsf?lc=pt_BR&id=414599

**Compiladores (CIC0204): o que consegui e o que não**
- Código, nome e CH 60 h: verificados (tabela acima).
- Semestre: 7º, com 4 créditos, "equivale a 116459-Tradutores". [oficial, via busca] Resumo de busca sobre o PPC `cic.unb.br/images/uploads/2019/12/ppc_bcc.pdf` (PPC de 2015). O PDF deu 403. Outro resultado de busca citou o currículo do Matrícula Web com "Compiladores (117951, 4 créditos)". Os códigos 116459/117951 são do sistema antigo e não foram confirmados por mim. Não verificado.
- Ementa oficial, pré-requisitos, bibliografia: **não encontrado** (SIGAA e Matrícula Web inacessíveis; a consulta pública de componentes exige formulário JSF).
- Resumo de busca (não verificado): o PPC diz que a disciplina "aplica conhecimentos sobre os diferentes modelos computacionais, em especial sobre autômatos finitos, para a implementação de linguagens de programação".
- Projetos: não encontrado.

**Autômatos e Computabilidade (CIC0161), Linguagens de Programação (CIC0093)**
- Só código, nome e CH (tabela). Resumo de busca (não verificado) citou "6 créditos teóricos e 2 práticos" para Autômatos e Computabilidade. Ementa, pré-requisitos e semestre: **não encontrado**.

### A2. UnB, FGA (Faculdade do Gama), Engenharia de Software: Compiladores 1

- Ementa oficial, código, carga horária, semestre e pré-requisitos: **não encontrado**. O PPC (https://software.unb.br/images/ESW/PPC_Software_2024_12_16.pdf, com seções "10.1 Matriz Curricular Atual" e "10.2 Nova Matriz Curricular") deu 403. A página `fga.unb.br/software/reunioes/atas-nde/nde-novamatriz.pdf` redireciona para a home da UnB.
- Resumo de busca (não verificado, só do snippet): a ementa de "Compiladores 1" no Matrícula Web (cod=101095) incluiria análise léxica, expressões regulares, análise sintática, gramáticas regulares e livres de contexto, análise semântica e geração e otimização de código. Matrícula Web não pôde ser aberto.

**Material de professor no GitHub [não oficial]**
Fonte: https://github.com/sergioaafreitas/COMP1 (README descreve "Disciplina de Compiladores 1 do curso de Engenharia de Software da UnB"; professor Sergio A. A. Freitas; licença MIT)
- Ferramentas: Flex e Bison, com C/gcc e make.
- Semanas: 1 introdução e ambiente; 2 expressões regulares no Flex; 3 projeto inicial do compilador, fase léxica; 4 parser inicial integrado ao scanner; 5 parser com tratamento de erros sintáticos; 6 análise semântica, AST, tabela de símbolos, tipos. O README diz que semanas posteriores trarão análise semântica e geração de código.
- Projeto: arquivo "Trabalho de Compiladores.md", descrito como "uso de PBL, equipes, entregas P1 e P2, entrevista final". Linguagem fonte e alvo: não verificado (o arquivo não foi lido).
- Sem bibliografia no README.

Outro repositório [não oficial]: https://github.com/drianne/Compilators ("matéria de Compiladores, FGA/UnB"; arquivos em Python: `analisadorsintatico.py`, `tokenizadorLinguagem.py`). Sem ementa.

---

### A3. USP, IME (JupiterWeb), Bacharelado em Ciência da Computação (curso 45052)

Fonte da grade: https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=45&codcur=45052&codhab=0&tipo=N [oficial]. Créditos abaixo no formato aula/trabalho.

**Achado estrutural importante:** na grade do IME-BCC **não há disciplina de compiladores obrigatória**. A única disciplina de compilação na grade é **ACH2087 Construção de Compiladores**, da EACH, marcada como **eletiva** (7º período). A obrigatória de linguagens é MAC0316 (5º período). Linguagens formais e autômatos aparece como **MAC0414 (eletiva, 6º)**, não obrigatória. Obrigatórias relacionadas: MAC0239 (2º) e MAC0216 (2º).

#### MAC0316 Conceitos Fundamentais de Linguagens de Programação [oficial]
Fonte: https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=MAC0316&verdis=1
- Créditos 4/0, 60 h. Obrigatória, 5º período ideal (grade acima).
- Pré-requisito (https://uspdigital.usp.br/jupiterweb/listarCursosRequisitos?coddis=MAC0316): **MAC0350 Introdução ao Desenvolvimento de Sistemas de Software** (BCC, período ideal 5).
- Objetivo: "Introduzir o aluno aos principais paradigmas de linguagens de programação e aos conceitos fundamentais a eles relacionados."
- Programa (texto da página): linguagens funcionais, funções como valores de primeira ordem, polimorfismo, ambientes e fechamentos; avaliação "adiada"; linguagens orientadas a objetos, tipos abstratos de dados, módulos, herança e hierarquias; linguagens lógicas, predicados, cláusulas e unificação; "Implementação dos vários paradigmas em um interpretador; compilação vs implementação"; administração de memória, pilha vs heap, coleta de lixo.
- Avaliação: média ponderada de provas e exercícios; média >= 5 e 70% de presença.
- Bibliografia: S. Kamin, *Programming Languages: An Interpreter-Based Approach* (Addison-Wesley, 1990); H. Abelson e J. Sussman, *Structure and Interpretation of Computer Programs* (McGraw-Hill/MIT Press, 1996); R. Sethi, *Programming Languages, Concepts and Constructs* (Addison-Wesley, 1996; a página grafa "Sethu").
- Projetos: a página não menciona.

#### MAC0239 Introdução à Lógica e Verificação de Programas [oficial]
Fontes: https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=MAC0239 e https://uspdigital.usp.br/jupiterweb/listarCursosRequisitos?coddis=MAC0239
- 4/0, 60 h. Obrigatória, 2º período. Pré-requisito: MAC0110 Introdução à Computação.
- Programa: cálculo proposicional e de predicados; semântica axiomática, lógica de Hoare, pré e pós-condições, invariantes e terminação.
- Bibliografia: Gries, *The Science of Programming* (1981); da Silva, Finger, de Melo, *Lógica para Computação* (2006); Huth e Ryan, *Logic in Computer Science* (2ª ed., 2004).

#### MAC0414 Autômatos, Computabilidade e Complexidade [oficial]
Fontes: https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=MAC0414 e https://uspdigital.usp.br/jupiterweb/listarCursosRequisitos?coddis=MAC0414
- 4/0, 60 h. Eletiva, 6º período ideal no BCC. Pré-requisito no BCC: MAC0323 Algoritmos e Estruturas de Dados II. (No bacharelado em Matemática: MAC0122 ou MAT0265.)
- Programa (10 unidades): problemas, linguagens e expressões regulares; linguagens regulares; autômatos determinísticos e não determinísticos; Teorema de Kleene; autômatos reduzidos; máquinas de Turing e tese de Church-Turing; redutibilidade e problemas indecidíveis; complexidade de tempo, P e NP; problemas NP-completos e Teorema de Cook-Levin; tópicos opcionais (minimização de autômatos, linguagens livres de contexto, Teorema da Recursão, complexidade de espaço).
- Bibliografia: Lewis e Papadimitriou, *Elementos de Teoria da Computação* (2ª ed., Bookman, 2000); Sipser, *Introduction to the Theory of Computation* (3ª ed., Cengage, 2012); Hefferon, *Theory of Computation* (online, gratuito).

#### ACH2087 Construção de Compiladores (EACH-USP) [oficial]
Fonte: https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=ACH2087 (título em inglês: "Compiler Design"); requisitos: https://uspdigital.usp.br/jupiterweb/listarCursosRequisitos?coddis=ACH2087
- Escola de Artes, Ciências e Humanidades. Créditos 4/2, 120 h, ativada em 01/01/2008. Docente responsável listado: Ariane Machado Lima.
- Período ideal 7 no Bacharelado em Sistemas de Informação (código 86200). Requisitos fracos: ACH2024 Algoritmos e Estruturas de Dados II e ACH2043 Introdução à Teoria da Computação. No IME-BCC aparece como eletiva do 7º período, mas **o JupiterWeb não listou requisitos para o BCC**: não verificado.
- Objetivo: "Ensinar os conceitos envolvidos na construção de compiladores." Ementa: "Análise léxica e semântica do código; geração e otimização de código."
- Programa: processo de tradução; estrutura de um compilador; análise léxica; análise sintática (gramáticas livres de contexto, descendente e ascendente); análise semântica; ambientes de execução; geração de código; otimização de código.
- Avaliação: aulas expositivas, "orientação de projeto" e provas; nota final é média ponderada de provas e projeto. Linguagem fonte/alvo do projeto: não encontrado.
- Bibliografia: livro-texto Louden, *Compiladores: princípios e práticas* (Pioneira Thomson, 2004); Aho, Sethi, Ullman, *Compilers, Principles, Techniques, and Tools*; complementar: Menezes (*Linguagens Formais e Autômatos*), Kowaltowsky (*Implementação de Linguagens de Programação*), Parr (*The Definitive ANTLR Reference*).

#### ICMC-USP, Bacharelado em Ciências de Computação (curso 55041) [oficial]

**SCC0217 Linguagens de Programação e Compiladores**
Fontes: https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=SCC0217 e https://uspdigital.usp.br/jupiterweb/listarCursosRequisitos?coddis=SCC0217
- 4/2, 120 h. Período ideal 7. Requisito fraco: SCC0205 Teoria da Computação e Linguagens Formais.
- Objetivos: "Dar ao aluno as noções básicas sobre linguagens de programação"; em inglês, apresentar teoria e técnicas de construção de compiladores.
- Programa: introdução às linguagens de programação; análise léxica; análise sintática ascendente e descendente; análise semântica e tabela de símbolos; tratamento de erros léxicos, sintáticos e semânticos; geração de código objeto; "Definição de uma linguagem e implementação de um compilador para uma máquina hipotética" (este é o formato de projeto: linguagem própria definida pelo aluno, alvo uma máquina hipotética).
- Avaliação: aulas expositivas, orientação ao projeto, provas.
- Bibliografia básica: Aho, Sethi, Ullman (1986); Louden (2004); Aho e Ullman, *Principles of Compiler Design* (1977); Sebesta, *Concepts of Programming Languages* (2010). Complementar: Kowaltowsky (1983); Neto, *Introdução à Compilação* (1987); Setzer e Melo, *A Construção de um Compilador* (1983); Wirth, *Algorithms and Data Structures* (1986); Menezes; Price e Toscani (2001).

**SCC0205 Teoria da Computação e Linguagens Formais**
Fontes: https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=SCC0205 e https://uspdigital.usp.br/jupiterweb/listarCursosRequisitos?coddis=SCC0205
- 4/2, 120 h. Período ideal 6. Requisito fraco: SCC0201 Introdução à Ciência de Computação II.
- Programa: linguagens regulares (AFD/AFN, expressões regulares); livres de contexto (gramáticas, derivações, árvores, ambiguidade, autômatos com pilha); sensíveis ao contexto e recursivamente enumeráveis (máquinas de Turing, Church-Turing); indecidibilidade e máquina universal; complexidade de tempo e espaço.
- Bibliografia: Hopcroft, Ullman e Motwani, *Introdução à teoria de autômatos, linguagens e computação* (Campus, 2003); Sipser, *Introdução à teoria da computação* (Thomson, 2005); Rosa, *Linguagens Formais e Autômatos* (LTC, 2010). Complementar: Harel, *Algorithmics*; Garey e Johnson; Cormen, Leiserson, Rivest; Divério e Menezes; Menezes; Toscani e Veloso.

**SCC0605 Teoria da Computação e Compiladores**
Fontes: https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=SCC0605 e https://uspdigital.usp.br/jupiterweb/listarCursosRequisitos?coddis=SCC0605
- Curso associado nos requisitos: **97001 Engenharia de Computação**. 4/2, 120 h, ativada em 01/01/2013. Período ideal 7. Requisito fraco: SCC0606 Estrutura de Dados II.
- Objetivo: noção formal de algoritmo, computabilidade, decidibilidade e formalismos para definir linguagens.
- Programa: linguagens regulares; livres de contexto; dependentes de contexto e máquinas de Turing; indecidibilidade; fundamentos de compilação (análise léxica, sintática, semântica, tabela de símbolos, tratamento de erros, geração de código objeto).
- Avaliação: aulas expositivas, orientação ao projeto, provas.
- Bibliografia: livro-texto Rosa, *Linguagens Formais e Autômatos* (LTC, 2010); Aho et al. (1986); Harel; Sipser (1997); Hopcroft e Ullman (2001). Complementar: Kowaltowsky; Aho, Ullman, Sethi (Guanabara, 1995); Divério e Menezes; Menezes; Price e Toscani; Louden (2004).

**Nota:** MAC0420, MAC0425 (que o enunciado deixava em aberto) não são compiladores: MAC0420 é Introdução à Computação Gráfica e MAC0425 é Inteligência Artificial. No IME não achei outra disciplina de compiladores na grade do BCC.

---

## Parte B. Universidades internacionais

### B1. Stanford CS143 Compilers
- Página do curso (oferta atual, horário Ter/Qui 10:30-11:50, Gates B1): https://web.stanford.edu/class/cs143/ [oficial]
- Catálogo: https://bulletin.stanford.edu/courses/1056721 [oficial]
- **Código/nome:** CS 143, Compilers. **Unidades:** 3-4. **Pré-requisitos (catálogo):** "103 or 103B, 107 equivalent, or consent from instructor" (CS103 Mathematical Foundations of Computing; CS107 Computer Organization & Systems; os nomes por extenso não vieram da página, apenas o resumo de busca sobre material arquivado os associou). Semestre típico: não encontrado (catálogo diz "Not Available").
- **Descrição (catálogo):** "Principles and practices for design and implementation of compilers and interpreters." Cobre análise léxica, teoria de parsing, sistemas de tipos, geração de código, análise e otimização básica de programas; os alunos constroem um compilador para uma linguagem orientada a objetos simples.
- **Lista de 18 aulas (página atual):** Course Overview; Cool: The Course Project; Lexical Analysis; Implementation of Lexical Analysis; Introduction to Parsing; Syntax-Directed Translation; Top-Down Parsing; Bottom-Up Parsing; Semantic Analysis & Type Checking I e II; Run-time Environments; Code Generation; Operational Semantics; Intermediate Code & Local Optimization; Global Optimization; Register Allocation; Automatic Memory Management; JIT Compilers and Fast Compilation.
- **Projetos:** 5 Programming Assignments e 4 Written Assignments, sobre **Cool** (Classroom Object-Oriented Language). Materiais citados: Cool Reference Manual, Tour of the Cool Support Code, Cool Runtime, SPIM Manual, manuais de Flex e Bison. O alvo é o assembly MIPS rodado no simulador SPIM (inferido do manual SPIM listado; a página não diz "MIPS" explicitamente). Equipe ou individual: não encontrado.
- **Edição arquivada** (https://web.stanford.edu/class/archive/cs/cs143/cs143.1128/ , semestre não confirmado; o calendário diz 30/3 a 6/3): PA1 lexical, PA2 syntax, PA3 semantic, PA4 IR generation, PA5 (data) e um "Optimizer"; WA1 a WA4; midterm em sala; 19 aulas em arquivos 00-19 incluindo Garbage Collection e Code Optimization. [oficial, arquivo]
- **Bibliografia:** **não encontrado** (a página atual e o arquivo não listam livro-texto).

### B2. MIT 6.1100 / 6.110 / 6.035 Computer Language Engineering
- OCW 6.035 Spring 2010: https://ocw.mit.edu/courses/6-035-computer-language-engineering-spring-2010/ e `.../pages/syllabus/` [oficial]
- Site 6.110 Spring 2025: https://6110-sp25.github.io/syllabus , `/schedule` , `/resources` [oficial, site do curso]
- Catálogo (via busca): 6.1100, pré-requisitos "6.1020[6.031] and 6.1910[6.004]", unidades 4-4-4, primavera. [oficial, via busca] O catálogo `catalog.mit.edu` deu 503 ao tentar abrir. Uma listagem do registrar indicou que não é oferecida em 2025-26 (não verificado).
- **Pré-requisitos históricos (OCW 6.035, 2010):** "6.170 and proficiency in Java". Formato: até 4 aulas de 1 h por semana, recitações, 5 projetos, quizzes.
- **Projeto:** compilador para **Decaf** ("a simple imperative language similar to C or Pascal"). OCW 2010: 5 projetos (scanner/parser, semantic checker, code generator, data-flow analysis, optimizer), "multi-person project". Em 2025 (6.110): Phase 1 lexing e parsing (individual); Phase 2 IR e verificação semântica; Phase 3 geração de código; Phase 4 otimização por dataflow; Phase 5 alocação de registradores e outras otimizações; resto em grupos de 3-4. Alvo: "não encontrado" na página de syllabus (a página de recursos aponta o manual Intel x64 e Godbolt, o que sugere x86-64, mas não é declaração explícita).
- **6.110 Spring 2025, tópicos por semana (página de schedule):** L1 Intro, L2 Regex, L3 Parsing (semana 03/02); L4 IR; L5 Semantics; L6 Codegen; L7 Optimization; L8 Dataflow; L9 Loop Optimizations; L10 Register Allocation; L11 Parallelization; L12 Dataflow Theory; L13 Memory Optimization; palestra de convidado (Yaron Minsky, Jane Street); Compiler Derby no último dia.
- **Bibliografia:** OCW: "There are no required texts"; opcionais Appel (*Modern Compiler Implementation in Java*) e Muchnick. 6.110: "no officially required textbook"; recomendados: Cooper e Torczon *Engineering a Compiler* (3ª ed.), Nystrom *Crafting Interpreters*, Appel e Palsberg (tiger book), Aho et al. 2ª ed. (dragon book), Muchnick (whale book), Queinnec e Callaway *Lisp in Small Pieces*; mais Intel x64 manual, Godbolt, Agner Fog.

### B3. CMU 15-411 Compiler Design
- Páginas: https://www.cs.cmu.edu/afs/cs/academic/class/15411-s26/www/index.html , `.../policies.html` , lab handouts em `.../labs/lab1.pdf`, `lab3.pdf`; https://csd.cmu.edu/course/15411/s26 [oficial]
- **Descrição:** "This course covers the design and implementation of compiler and run-time systems for high-level languages." Interação entre projeto de linguagem, de compilador e organização de runtime; parsing e lexing, verificação de tipos, geração e otimização de código, gestão de memória.
- **Pré-requisitos:** a página atual não lista nenhum formal; diz que se espera "significant experience in a high-level programming language" e que um texto sobre x86-64 (Bryant e O'Hallaron, CS:APP cap. 3; "slides from 213") será indispensável. Um resumo de busca sobre o perfil do CSD diz que o pré-requisito formal é 15-213, com 15 unidades (perfil atualizado em ago/2017; páginas de 2011-2014 diziam 12 unidades). [oficial, via busca; não verificado]. Oferecida geralmente no outono (também em 2026 primavera, segundo a página s26).
- **Projeto:** compilador para subconjuntos crescentes de **C0** (linguagem do 15-122) com alvo **x86-64** (rubrica: policies s26). Labs 1 a 4 (L1 a L4), mais um "Lab LLVM" (gerar .ll para L3), code review depois do Lab 3 e **Project 5** (otimização do compilador L4). Lab 1: estender um compilador fornecido que gera assembly abstrato com registradores infinitos; Lab 3: ligação com runtime separado (biblioteca C0). Em 2015 os labs eram: straight-line code, control, functions, memory. **Equipes de 2** "strongly encouraged"; lições de casa individuais. Pontuação total 1060 (labs 400, LLVM 60, code review 60, projeto 5 300, homework 240). Observação: a página `policies.html` do s26 traz data de registro de equipes "1/20/2025", portanto parte do texto pode ter sido copiado de edição anterior; a página também é inconsistente entre "five" e "four" written homeworks.
- **Tópicos por aula (edição 2017, https://www.cs.cmu.edu/~janh/courses/411/17/schedule.html):** Compiler Design; Inductive Definitions; Instruction Selection; Register Allocation I e II; Liveness Analysis; Lexical Analysis; Context-Free Grammars; Shift-Reduce Parsing; Static Semantics I e II; Intermediate Representations; SSA; Calling Conventions; Dynamic Semantics; Mutable Store; Structs; Dataflow Analysis; Register Coalescing; Peephole & CSE; Memory Optimizations; Loop Optimizations; Function Optimization; Garbage Collection & LLVM; First-class functions; Concurrent C0; Verified compilation & CompCert. Note a ordem: **backend antes do frontend**.
- **Bibliografia:** sem livro-texto obrigatório; referência de assembly CS:APP cap. 3 (2ª ou, de preferência, 3ª edição) e ABI x86-64.

### B4. UC Berkeley CS 164 Programming Languages and Compilers
- Catálogo: https://www2.eecs.berkeley.edu/Courses/CS164 e https://classes.berkeley.edu/node/444153 [oficial]
- **Unidades:** 4 (3 h de aula e 1 h de discussão por semana). **Pré-requisitos:** COMPSCI 61B e COMPSCI 61C. Instrutores: Fall 2026 Max Willsey; S. E. Chasins aparece na página de classes (Spring 2027 segundo o catálogo EECS).
- **Descrição de catálogo:** "Survey of programming languages"; "Principles and techniques of scanning, parsing, semantic analysis, and code generation"; "Implementation of compilers, interpreters, and assemblers"; "Overview of run-time organization and error handling."
- **Projetos, tópicos semanais, bibliografia:** os sites oficiais do curso (`inst.eecs.berkeley.edu/~cs164/...`) exigem login Berkeley: **não verificado**. Um resumo de busca sobre a syllabus de Fall 2022 diz que os alunos "get hands-on practice developing compilers for a series of increasingly complex languages" (não verificado). Livro-texto: a página de classes remete à syllabus; nenhum encontrado.
- **[não oficial]** Guia HKN (estudantes, editado verão 2020): https://hkn.eecs.berkeley.edu/courseguides/CS/164 , cita "~7 solo programming assignments", tópicos lexical analysis, parsing, static analysis (scope and types), operational semantics, code generation, lightweight optimization, 15-20 h por semana.

### B5. Cornell CS 4120 Introduction to Compilers (com CS 4121 prática)
- Site Spring 2026: https://www.cs.cornell.edu/courses/cs4120/ ; edição 2023: https://www.cs.cornell.edu/courses/cs4120/2023sp/ ; edição 2019: https://www.cs.cornell.edu/courses/cs4120/2019sp ; roster: https://classes.cornell.edu/browse/roster/SP26/class/CS/4120 [oficial]
- **Créditos:** 3, letter grade only (roster SP26). **Pré-requisitos:** roster SP26 "CS 3110 or permission of instructor, and CS 3420 or CS 3410"; **co-requisito CS 4121** (prática). Site: "Familiarity with programming in Java is also expected".
- **Descrição:** "specification and implementation of modern compilers": análise léxica, parsing, verificação de tipos, geração de código, análise de programas e otimização, suporte a runtime; "students will build a working compiler for an object-oriented language".
- **Projeto:** 6 Programming Assignments em **grupos de 3 ou 4**: PA1 Implementing Lexical Analysis; PA2 Implementing Syntactic Analysis; PA3 Implementing Semantic Analysis; PA4 Intermediate Code Generation; PA5 Assembly Code Generation; PA6 Optimization and Extension (2019 tinha PA6 Optimization e PA7 Object-Oriented Features). Linguagem fonte: **Eta** (e **Rho**, extensão; RhoO opcional na 2026); implementação em Java por padrão. Alvo: ABI própria ("Xi ABI specification" nas edições antigas), arquitetura não nomeada nas páginas. Pesos (2026): homeworks 15%, PAs 42%, exames 40%, participação.
- **Homeworks (2026):** HW1 Lexical Analysis; HW2 Syntactic Analysis; HW3 Semantic Analysis; HW4 Program Analysis.
- **Schedule de aulas:** a página tem "Placeholder for schedule": não encontrado.
- **Bibliografia:** "no required textbook". Sugeridos: Appel e Palsberg, *Modern Compiler Implementation in Java* (2ª ed., 2002); Aho, Lam, Sethi, Ullman (2ª ed., 2006); Cooper e Torczon, *Engineering a Compiler* (2004); Muchnick (1997).

### B6. Cursos de linguagens de programação

**CMU 15-312 Foundations of Programming Languages / "Principles of Programming Languages"**
- Páginas: https://www.andrew.cmu.edu/course/15-312/ e `/schedule.html` (a página parece ser da edição Fall 2018: Piazza fall2018, midterm 18/10/2018, última modificação 27/08/2018; o termo não é declarado). [oficial, site do curso]
- Página do CSD, edição Fall 2025: https://csd.cmu.edu/course/15312/f25 [oficial]. Unidades: não listadas. Sem pré-requisito formal; "Required Background Knowledge": "proficiency with Standard ML is required, as is experience with writing proofs"; alunos de mestrado precisam de permissão do instrutor. Tópicos listados: paradigmas imperativo, funcional, lógico e concorrente; sintaxe abstrata, binding e escopo; provas por indução estrutural; statics (tipos) e dynamics; segurança da linguagem; interpretadores derivados da sintaxe, statics e dynamics. Livro: a página menciona um texto em "Learning Resources" sem nomeá-lo. (A URL sem "/f25" e `cs.cmu.edu/~15312/` deram 404.)
- **Descrição (2018):** "introduces the fundamental principles of programming language design, semantics, and implementation."
- **Livro:** Robert Harper, *Practical Foundations for Programming Languages* (2ª ed., Cambridge, 2016; a página grafa "Practical Principles").
- **Avaliação:** homework 50%, midterm 20%, final 30%.
- **Tópicos por semana (PFPL cap. entre parênteses):** 1 inductive definitions, abstract syntax, binding and scope (1-3); 2 static and dynamic semantics, type safety, progress and preservation (4-6); 3 Gödel's T (8-9), produtos e somas (10-11); 4 generic programming (14), inductive e coinductive types (15); 5 polymorphism (16), existential types (17); 6 parametricity, PCF (19); 7 recursive types FPC (20), dynamic languages DPCF (22); 8 dynamic dispatch (26), midterm; 9 exceptions (28-29), continuations (30); 10 parallelism work and span (37); 11 Modernized Algol (34), capabilities; 12 dynamic classification, laziness (36); 13 Haskell e ML; 14 pi-calculus, Concurrent Algol; 15 modularity and linking.
- **Tarefas:** Homework 0 a 6 (escritas no Gradescope, código no Autolab). Implementação de interpretadores faz parte dos tópicos da descrição de outra edição.

**Brown CSCI 1730 Programming Languages (antigo CS173)**
- Páginas: https://cs.brown.edu/courses/cs173/ (agora "CSCI 1730, Programming Languages"; "Next showing: Fall 2026"); edição 2025: https://cs.brown.edu/courses/csci1730/2025/ e `/assignments.html` [oficial]
- Pré-requisitos, créditos, descrição: **não encontrado** na página.
- Linguagem: **Racket** (8.18). Livro: Shriram Krishnamurthi, *Programming Languages: Application and Interpretation* (PLAI, 3ª ed. 3.2.5, gratuito em https://www.plai.org/). Assignments 2025: SMoL, Stacker, Mystery Languages, Implementation, Analysis. Tópicos semanais: não encontrado.

**UW CSE 341 Programming Languages**
- Página: https://courses.cs.washington.edu/courses/cse341/ (4 créditos; pré-requisito "CSE 123 or CSE 143"); Spring 2026: https://courses.cs.washington.edu/courses/cse341/26sp/ ; Spring 2020 syllabus: https://courses.cs.washington.edu/courses/cse341/20sp/syllabus.html [oficial]
- Edição 2020: pré-requisito CSE 143; objetivo "reasonable proficiency in the ML, Racket, and Ruby languages"; sem livro-texto (notas e vídeos de instrutores anteriores); 7-8 homeworks (70%) e 3-4 quizzes (30%).
- Edição Spring 2026: o menu lista **OCaml, Racket e Ruby** (OCaml no lugar de ML). Tópicos por semana e descrição: não encontrado. Edição Autumn 2024 (https://sites.google.com/cs.washington.edu/cse341autumn2024): sem detalhes; materiais "adapted from Dan Grossman and James Wilcox".

### B7. Referência adicional: UW CSE 401 Introduction to Compiler Construction
- https://courses.cs.washington.edu/courses/cse401/ [oficial]
- 4 créditos, pré-requisitos "CSE 332; CSE 351", descrição "Fundamentals of compilers and interpreters; symbol tables... lexical, syntax, and semantic analysis, code generation, and optimizations for general-purpose languages". A página de Spring 2026 só traz logística (MWF 2:30-3:20); projeto, livro e cronograma: **não encontrado** (ficam no Canvas/páginas de calendário).

Tentativas sem sucesso: Harvard CS153, Caltech CS 164 (catálogo 404): **não verificado**.

---

## Cadeia de pré-requisitos (o que os cursos exigem antes de compiladores)

Somente o que está nas páginas acima.

| Curso | Exigido antes | Natureza |
|---|---|---|
| Stanford CS143 | CS103 (fundamentos matemáticos/linguagens formais básicas) e CS107 (sistemas), ou consentimento | oficial (catálogo) |
| MIT 6.1100 | 6.1020 (Software Construction) e 6.1910 (arquitetura de computadores); 6.035 antigo: 6.170 e Java | oficial |
| CMU 15-411 | página atual: "experiência significativa em linguagem de alto nível" e conhecimento de x86-64 via 213; formal 15-213 só via busca | misto |
| Berkeley CS164 | CS 61B (estruturas de dados) e CS 61C (arquitetura) | oficial |
| Cornell CS4120 | CS 3110 (programação funcional, OCaml) e CS 3410 ou 3420 (sistemas/organização), co-requisito CS 4121 | oficial |
| UW CSE 401 | CSE 332 (estruturas de dados) e CSE 351 (hardware/software) | oficial |
| UnB CIC0204 | não encontrado (PPC indica uso de autômatos finitos; semestre 7) | não verificado |
| USP ICMC SCC0217 | SCC0205 Teoria da Computação e Linguagens Formais (requisito fraco), que exige SCC0201 | oficial |
| USP ICMC SCC0605 | SCC0606 Estrutura de Dados II (requisito fraco) | oficial |
| USP EACH ACH2087 | ACH2024 (Algoritmos e Estruturas de Dados II) e ACH2043 (Introdução à Teoria da Computação), requisitos fracos | oficial |
| USP IME MAC0316 | MAC0350 (Introdução ao Desenvolvimento de Sistemas de Software) | oficial |
| CMU 15-312 | sem formal; proficiência em Standard ML e experiência com provas (Fall 2025) | oficial |
| UW CSE 341 | CSE 123 ou 143 (programação introdutória) | oficial |

Padrão recorrente: (1) estruturas de dados e algoritmos; (2) organização de computadores / sistemas / assembly (Stanford 107, MIT 6.1910, CMU 213, Berkeley 61C, Cornell 3410, UW 351); (3) teoria de linguagens formais (Stanford 103, ICMC SCC0205, EACH ACH2043); (4) programação funcional ou linguagem forte em tipos (Cornell 3110, CMU 15-312 exigindo SML). No Brasil, a teoria de autômatos precede ou acompanha compiladores. Os cursos de PL (Brown, UW 341, 15-312, MAC0316) pedem pouco: programação introdutória, com 15-312 exigindo experiência com provas.

---

## Tabela de livros e onde aparecem

| Livro | Onde aparece (verificado) |
|---|---|
| Aho, Lam, Sethi, Ullman, *Compilers: Principles, Techniques, and Tools* (dragon book) | Cornell 4120 (sugerido); MIT 6.110 (recomendado); USP ACH2087, SCC0217, SCC0605 (edições de 1986/1995) |
| Appel e Palsberg, *Modern Compiler Implementation in Java* (tiger book) | Cornell 4120; MIT 6.035 (opcional) e 6.110 (recomendado) |
| Cooper e Torczon, *Engineering a Compiler* | Cornell 4120; MIT 6.110 (3ª ed.) |
| Muchnick, *Advanced Compiler Design and Implementation* (whale book) | Cornell 4120; MIT 6.035 e 6.110 |
| Louden, *Compiladores: princípios e práticas* | USP ACH2087 (livro-texto), SCC0217, SCC0605 |
| Nystrom, *Crafting Interpreters* | MIT 6.110 ("default recommendation") |
| Queinnec e Callaway, *Lisp in Small Pieces* | MIT 6.110 |
| Bryant e O'Hallaron, *CS:APP* (cap. 3, x86-64) | CMU 15-411 |
| Harper, *Practical Foundations for Programming Languages* | CMU 15-312 |
| Krishnamurthi, *Programming Languages: Application and Interpretation* | Brown CSCI 1730 |
| Kamin, *Programming Languages: An Interpreter-Based Approach* | USP MAC0316 |
| Abelson e Sussman, *SICP* | USP MAC0316 |
| Sethi, *Programming Languages: Concepts and Constructs* | USP MAC0316 |
| Sebesta, *Concepts of Programming Languages* | USP SCC0217 |
| Sipser, *Introduction to the Theory of Computation* | USP MAC0414, SCC0205, SCC0605 |
| Hopcroft, Ullman, Motwani (autômatos, linguagens e computação) | USP SCC0205; Hopcroft e Ullman 2001 em SCC0605 |
| Rosa, *Linguagens Formais e Autômatos* (LTC, 2010) | USP SCC0205, SCC0605 (livro-texto) |
| Lewis e Papadimitriou, *Elementos de Teoria da Computação* | USP MAC0414 |
| Menezes, *Linguagens Formais e Autômatos* (UFRGS/Sagra) | USP ACH2087, SCC0205, SCC0217, SCC0605 (complementar) |
| Kowaltowsky, *Implementação de Linguagens de Programação* | USP ACH2087, SCC0217, SCC0605 (complementar) |
| Parr, *The Definitive ANTLR Reference* | USP ACH2087 (complementar) |
| Gries, *The Science of Programming*; Huth e Ryan, *Logic in Computer Science* | USP MAC0239 |
| Pierce, *Types and Programming Languages* | CMU 15-312 (edição 2014, via busca; não verificado) |

Bibliografia da UnB (CIC0204, Compiladores 1 da FGA): não encontrado. Stanford, Berkeley, CMU 15-411 e UW 401: sem livro-texto na página (CMU recomenda só CS:APP cap. 3).

---

## Formatos de projeto observados

| Curso | Linguagem fonte | Alvo | Etapas | Equipe |
|---|---|---|---|---|
| Stanford CS143 | Cool (OO) | MIPS/SPIM (inferido) | 5 PAs (léxico, sintático, semântico, geração, otimização/extensão) + 4 WAs | não encontrado |
| MIT 6.110 | Decaf (C/Pascal-like) | não declarado na syllabus | 5 fases | Fase 1 solo; depois 3-4 |
| CMU 15-411 | L1-L4 (subconjunto de C0) | x86-64 | Labs 1-4, LLVM, code review, projeto 5 de otimização | 2 pessoas (incentivado) |
| Cornell 4120 | Eta (e Rho) | ABI própria; arquitetura não nomeada | 6 PAs | 3-4 |
| Berkeley 164 | não verificado | não verificado | ~7 PAs individuais (guia estudantil, não oficial) | solo (não oficial) |
| USP ICMC SCC0217 | linguagem definida pelo aluno | máquina hipotética | projeto orientado; etapas não detalhadas | não encontrado |
| USP EACH ACH2087 | não encontrado | não encontrado | "projeto" + provas | não encontrado |
| UnB FGA Comp 1 (GitHub não oficial) | não verificado | não verificado | P1 e P2 + entrevista; Flex/Bison | equipes, PBL |
| Brown 1730 | Racket (interpretadores, "Mystery Languages") | interpretação | 5 assignments | não encontrado |

---

## Lista de fontes

Oficiais, abertas e lidas:
- https://web.stanford.edu/class/cs143/
- https://bulletin.stanford.edu/courses/1056721
- https://web.stanford.edu/class/archive/cs/cs143/cs143.1128/
- https://ocw.mit.edu/courses/6-035-computer-language-engineering-spring-2010/
- https://ocw.mit.edu/courses/6-035-computer-language-engineering-spring-2010/pages/syllabus/
- https://6110-sp25.github.io/syllabus , https://6110-sp25.github.io/schedule , https://6110-sp25.github.io/resources
- https://www.cs.cmu.edu/afs/cs/academic/class/15411-s26/www/index.html
- https://www.cs.cmu.edu/afs/cs/academic/class/15411-s26/www/policies.html
- https://csd.cmu.edu/course/15411/s26
- https://www.cs.cmu.edu/~janh/courses/411/17/schedule.html
- https://www2.eecs.berkeley.edu/Courses/CS164
- https://classes.berkeley.edu/node/444153
- https://www.cs.cornell.edu/courses/cs4120/ , /2023sp/ , /2019sp ; https://courses.cs.cornell.edu/cs4120/2026sp/
- https://classes.cornell.edu/browse/roster/SP26/class/CS/4120
- https://www.andrew.cmu.edu/course/15-312/ e /schedule.html
- https://cs.brown.edu/courses/cs173/ ; https://cs.brown.edu/courses/csci1730/2025/ e /assignments.html ; https://www.plai.org/
- https://courses.cs.washington.edu/courses/cse341/ ; /20sp/syllabus.html ; /26sp/
- https://courses.cs.washington.edu/courses/cse401/ e /26sp/
- https://sigaa.unb.br/sigaa/public/departamento/componentes.jsf?id=508
- https://sigaa.unb.br/sigaa/public/curso/ppp.jsf?lc=pt_BR&id=414599
- https://sigaa.unb.br/sigaa/public/curso/curriculo.jsf?lc=pt_BR&id=414599
- https://cic.unb.br/bach-em-ciencia-da-computacao/
- https://uspdigital.usp.br/jupiterweb/listarGradeCurricular?codcg=45&codcur=45052&codhab=0&tipo=N
- JupiterWeb `obterDisciplina?sgldis=` para MAC0316, MAC0239, MAC0414, MAC0425, MAC0332, ACH2087, SCC0605, SCC0217, SCC0205; `listarCursosRequisitos?coddis=` para MAC0316, MAC0239, MAC0414, ACH2087, SCC0605, SCC0217, SCC0205 (base `https://uspdigital.usp.br/jupiterweb/`)

Oficiais, só resumo de busca (não verificado diretamente):
- https://cic.unb.br/images/uploads/2019/12/ppc_bcc.pdf (PPC UnB BCC; 403)
- https://software.unb.br/images/ESW/PPC_Software_2024_12_16.pdf (PPC ESW FGA; 403)
- https://www.matriculaweb.unb.br/graduacao/disciplina.aspx?cod=101095 e `cod=116459` (host bloqueado)
- https://catalog.mit.edu/subjects/6/ (503)
- https://csd.cmu.edu/course-profiles/15-411_611-compiler-design (404 ao abrir)
- https://inst.eecs.berkeley.edu/~cs164/ (login)

Não oficiais:
- https://github.com/sergioaafreitas/COMP1
- https://github.com/drianne/Compilators
- https://hkn.eecs.berkeley.edu/courseguides/CS/164

---

## Lacunas

1. **UnB CIC (CIC0204 Compiladores, CIC0161 Autômatos e Computabilidade, CIC0093 Linguagens de Programação):** ementa, pré-requisitos, bibliografia, projetos e semestre não foram lidos nas fontes oficiais. Falta abrir o PPC (403) ou o Matrícula Web (host não permitido na sessão). Liberar `matriculaweb.unb.br` e `www.cic.unb.br` na rede permitiria fechar essa lacuna, ou colar o texto do PPC.
2. **UnB FGA Engenharia de Software:** código, carga horária, ementa, semestre e pré-requisitos de Compiladores 1 não verificados (PPC 2024 deu 403). Só há material de professor no GitHub (não oficial).
3. **USP IME:** ver que não há compiladores obrigatório no BCC do IME. A listagem do curso de compiladores usada pelos alunos do IME é ACH2087 (EACH), cujos requisitos para o BCC não aparecem no JupiterWeb. Não verifiquei a grade de Licenciatura/Matemática Aplicada nem Bacharelado em Estatística. ICMC: só Ciências de Computação e Eng. de Computação foram vistos; semestre típico lido apenas como "período ideal" do JupiterWeb. Projetos reais (linguagem e alvo concretos) de ACH2087 e SCC0605 não aparecem no JupiterWeb. Não verifiquei planos de ensino no e-Disciplinas.
4. **Stanford CS143:** livro-texto, unidades por turma, regras de equipe e formato exato dos PAs não aparecem nas páginas abertas (info.html deu 404, PDF de handout ilegível).
5. **Berkeley CS164:** syllabus, projetos, livro e cronograma atuais exigem login. Há só catálogo e guia estudantil não oficial.
6. **CMU 15-411:** unidades e pré-requisito formal (15-213) apenas por resumo de busca; as páginas atuais não os trazem. A página `policies.html` do s26 mistura datas de 2025.
7. **CMU 15-312:** unidades não listadas; o cronograma lido parece ser de 2018 (termo não declarado), a página de Fall 2025 não traz cronograma.
8. **Cornell 4120:** schedule de aulas é "Placeholder"; alvo (arquitetura) não é nomeado nas páginas lidas.
9. **MIT 6.1100:** o syllabus 2025 não declara o alvo (provavelmente x86-64, mas só inferido); catálogo oficial não abriu.
10. **Brown CSCI 1730 e UW CSE 341:** páginas de entrada sem descrição, pré-requisitos (Brown) ou cronograma semanal; CSE 341 mudou de ML para OCaml (2026), sem syllabus detalhado. CSE 401: projeto e cronograma ficam fora das páginas abertas.
11. **Outras referências possíveis (Harvard CS153, Caltech CS 164, ICMC no e-Disciplinas, UFMG, Unicamp MC921):** não explorados; Caltech e Harvard deram erro ou não foram abertos.
12. **Ano/versão:** boa parte das fontes USP/UnB não traz data de revisão da ementa. As bibliografias do MAC0316 (anos 1990) sugerem ementa antiga.
