# UnB: Compiladores, Autômatos, Linguagens de Programação e Desenvolvimento de Jogos

Coletado em 26/11/2026 no portal público do SIGAA, sem login.

Caminho de cliques comum a todas as disciplinas: `https://sigaa.unb.br/sigaa/public/componentes/busca_componentes.jsf?aba=p-ensino`, nível "GRADUAÇÃO", marcar o filtro "Código do Componente", digitar o código, "Buscar Componentes". Na linha do resultado há dois ícones: "Detalhes do Componente Curricular" (ementa, pré-requisitos, equivalências, currículos) e "Programa Atual do Componente" (ementa, objetivos, bibliografia, conteúdo). A URL fica sempre a mesma (formulário JSF), então não há link direto estável.

Os quatro códigos batem com os nomes. Todos pertencem ao DEPTO CIÊNCIAS DA COMPUTAÇÃO (11.01.01.15.01).

Observação sobre o campo "Objetivos": em CIC0204 e CIC0161 a bibliografia aparece colada dentro do campo "Objetivos" do programa (o rótulo "Bibliografia Básica" some no CIC0161); os objetivos propriamente ditos não existem. Nada neste material depende de login.

---

## CIC0204 - COMPILADORES

- Fonte: SIGAA público, detalhes e programa atual (caminho de cliques acima).
- Tipo e carga: DISCIPLINA, presencial, 60 h (60 h teóricas, 0 h práticas).
- Pré-requisitos (ativo desde 01/08/2019): `( ( CIC0093 E CIC0104 E CIC0161 ) )`, ou seja Linguagens de Programação, CIC0104 (nome não visto na página) e Autômatos e Computabilidade. Co-requisitos: nenhum.
- Equivalência: CIC0106 - TRADUTORES. É pré-requisito de CIC0391 - MONITORIA EM COMPILADORES.
- Ementa: "Histórico. Classificação de tradutores. Estrutura geral de um tradutor. Análise léxica. Análise sintática. Análise semântica. Geração de código. Especificação e implementação."
- Programa: versão de 2015.1. Objetivos: vazio. Conteúdo: vazio (campo em branco).
- Bibliografia básica (como no programa):
  - Aho, A. V. et al., Compiladores Princípios, Técnicas e Ferramentas, 2a ed., tradução de Daniel Vieira, Pearson, Addison Wesley, 2008.
  - Grune, D. et al., Projeto Moderno de Compiladores - Implementação e Aplicações, Ed. Campus, 2001.
  - Hansen, B., Pascal Compilers, Prentice-Hall, 1985.
- Bibliografia complementar:
  - Kowaltowski, T., Implementação de Linguagens de Programação, Guanabara Dois, 1983.
  - Louden, K. C., Compiladores Princípios e Práticas, Thomson, 1997.
  - Rice, A. M. de A. e Toscani, S. S., Implementação de Linguagens de Programação: Compiladores, 3a ed., Editora Sagra Luzzatto, 2005.
  - Aho, A. V. e Ullman, J. D., The Theory of Parsing Translation and Compiling, Volume 1, Prentice-Hall, 1972.
  - Aho, A. V. e Ullman, J. D., The Theory of Parsing Translation and Compiling, Volume 2, Prentice-Hall, 1973.
- Posição no currículo: obrigatória, 7º período, no Bacharelado em Ciência da Computação (matriz 1856/4, implementada em 2026.2, ativa; versões anteriores 1856/2, 1856/1, 1856/3 também obrigatórias no 7º período). Optativa na Licenciatura em Computação, em Engenharia de Computação (matriz 1741/3, 2026.1) e nas quatro ênfases do novo Bacharelado em Inteligência Artificial (matriz 2680, 2026.1).
- Conteúdo semana a semana, projeto e critérios de nota: não encontrado no portal público (o conteúdo do programa está em branco; planos de ensino por turma exigem outra tela, ver abaixo).

## CIC0161 - AUTÔMATOS E COMPUTABILIDADE

- Fonte: SIGAA público, detalhes e programa atual.
- Tipo e carga: DISCIPLINA, presencial, 90 h.
- Pré-requisitos (ativo desde 01/08/2019): `( ( MAT0034 ) OU ( MAT0038 ) )`. Co-requisitos e equivalências: nenhum. É pré-requisito de CIC0410 - MONITORIA EM AUTÔMATOS E COMPUTABILIDADE (e, como visto acima, de CIC0204).
- Ementa: "Linguagens regulares, livres de contexto, sensíveis ao contexto, recursivas, recursivamente enumeráveis e não recursivamente enumeráveis: reconhecedores e geradores. Computabilidade: máquinas de Turing e funções recursivas. Decidibilidade, redutibilidade. Complexidade: NP-completude, espaço-completude."
- Programa: versão de 2003.1. Objetivos: vazio.
- Conteúdo (7 blocos, sem divisão por semana):
  1. Autômatos finitos determinísticos e não-determinísticos, expressões regulares, equivalência e minimização de autômatos, lema do bombeamento.
  2. Gramáticas regulares, gramáticas livres de contexto, ambiguidade, formas normais, autômatos com pilha, lema do bombeamento, gramáticas sensíveis ao contexto.
  3. A máquina de Turing, variantes, a tese de Church-Turing, decidibilidade, linguagens recursivas, recursivamente enumeráveis e não recursivamente enumeráveis, o problema da parada.
  4. Redutibilidade, autômatos linearmente limitados, funções recursivas, redutibilidade por mapeamento.
  5. Auto-referência, o teorema da recursão, oráculos e Turing-redutibilidade.
  6. Complexidade de tempo, as classes P e NP, NP-completude, linguagens NP-difíceis.
  7. Complexidade de espaço, as classes PSPACE e NPSPACE, PSPACE-completude.
- Bibliografia básica (aparece sem rótulo, dentro do campo "Objetivos"):
  - Hopcroft, J. E., Motwani, R. e Ulmann, J., Introduction do automata theory, languages, and computation, Addison Wesley, 3a ed., 2006.
  - Harry R. Lewis, Christos H. Papadimitriou, Elementos de Teoria da Computação, Bookman, 2a ed., 1998.
  - Michael Sipser, Introduction to the Theory of Computation, Cengage Learning, 3a ed., 2012.
  - Thomas A. Sudkamp, Languages and Machines, Wesley, 2a ed., 1997.
  - R. Gregory Taylor, Models of Computation and Formal Languages, Oxford, 1a ed., 1998.
- Bibliografia complementar:
  - Paulo Blauth Menezes, Linguagens Formais e Autômatos, Sagra, 3a ed., 2000.
  - Tiaraju Asmuz Divério e Paulo Blauth Menezes, Teoria da Computação, Sagra, 1a ed., 1999.
  - Ann Yasuhara, Recursive Function Theory & Logic, Academic Press, 1a ed., 1971.
- Projetos, critérios de nota, cronograma semanal: não encontrado no portal público.

## CIC0093 - LINGUAGENS DE PROGRAMACAO

- Fonte: SIGAA público, detalhes e programa atual. O nome está sem acento no cadastro.
- Tipo e carga: DISCIPLINA, presencial, 60 h.
- Pré-requisitos: `( ( CIC0090 ) )` (nome de CIC0090 não visto na página). Co-requisitos e equivalências: nenhum.
- É pré-requisito de: CIC0105 Engenharia de Software, CIC0133 Programação Funcional, CIC0154 Linguagens para Inteligência Artificial, CIC0158 Informática Aplicada à Educação, CIC0160 Multimídia na Educação, CIC0225 Introdução a Sistemas Operacionais, CIC0364 Monitoria em Linguagens de Programação, e de CIC0204 Compiladores.
- Ementa (caixa alta no original): "INTRODUCAO CONCEITOS: VARIAVEIS, EXPRESSOES, ESCOPO, COMANDOS, TI- PAGEM, PROCEDIMENTOS, TIPOS DE DADOS, ABSTRACAO, CONTROLE ETC. PARADIG- MAS E LINGUAGEM DE PROGRAMACAO: IMPERATIVAS, LOGICAS, E ORIENTADAS POR OBJETOS."
- Programa: versão de 1998.2 (antiga). Objetivos: vazio.
- Conteúdo: Parte I, Conceitos: 1 estudo de LPs (por que estudar, história curta, o que faz uma boa linguagem, efeitos de ambientes); 2 projeto de linguagem (estrutura do computador, computador virtual e tempo de amarração, paradigmas); 3 tradução de linguagem (sintaxe, estágios, modelos de tradução formal); 4 tipos de dados (propriedades, elementares, estruturados); 5 abstração e encapsulamento (TADs, subprogramas, definição de tipos, administração de memória); 6 sequência de controle (implícita e explícita, com e sem expressão aritmética, entre comandos); 7 controle de subprograma (sequência, atributos de controle de dado, compartilhamento de dados); 8 abstração e herança (TAD revisitado, herança, polimorfismo). Parte II, Paradigmas e linguagens: programa comum a todas (história, ambiente, visão geral, objetos de dados, controle de sequência, subprogramas e gerência de memória, abstração e encapsulamento, avaliação de linguagem) e depois imperativas simples (Fortran ou C), imperativas estruturadas em blocos (Pascal), orientadas a objetos (C++ ou Smalltalk), funcionais (LISP e ML) e lógicas (Prolog).
- Bibliografia (única lista, sem separar básica e complementar; transcrita como no programa):
  - Ghezzi, Carlo e Jazayeri, Mehdi (grafado "CHEZZI" no cadastro), Programming Language Concepts, John Wiley & Sons, 3a ed., 1997.
  - Pratt, Terrence e Zelkowitz, Marvin, Programming Languages: Design and Implementation, Prentice Hall, 1996.
  - Watt, David Anthony, Programming Language Concepts & Paradigms, Prentice Hall, 1992.
  - Horowitz, Ellis, Fundamentals of Programming Languages, Computer Science Press, 2a ed., 1984.
  - Sethi, Ravi, Programming Languages: Concepts and Constructs, Addison-Wesley, 1990.
- Projetos, critérios de nota, cronograma semanal: não encontrado no portal público. O programa registrado é de 1998.2 e a bibliografia é bem anterior ao que se usa hoje; pode haver plano de ensino mais recente por turma.

## CIC0191 - INTRODUÇÃO AO DESENVOLVIMENTO DE JOGOS

- Fonte: SIGAA público, detalhes e programa atual.
- Tipo e carga: DISCIPLINA, presencial, 60 h.
- Pré-requisitos (ativo desde 06/05/2022): `( ( CIC0197 ) OU ( CIC0090 E CIC0008 ) OU ( CIC0151 ) OU ( FGA0147 E FGA0158 E FGA0208 ) OU ( ENE0024 ) )`. Versões anteriores: sem ENE0024 (07/11/2021 a 05/05/2022); antes disso incluía CIC0092 (até 06/11/2021). Nomes dessas disciplinas não vistos na página. Co-requisitos e equivalências: nenhum. É pré-requisito de CIC0390 - MONITORIA EM INTRODUÇÃO AO DESENVOLVIMENTO DE JOGOS.
- Ementa: "Tópicos introdutórios ao desenvolvimento de jogos. linguagens e arquitetura de jogos. fundamentos de programação aplicados ao desenvolvimento de jogos. tópicos avançados em desenvolvimento de jogos, tais como detecção de colisão e inteligência artificial."
- Programa: versão de 2023.1. Objetivos: "-" (vazio).
- Conteúdo (4 partes, sem divisão por semana):
  - Parte 1, introdutórios: história dos jogos; jogos e a sociedade; teoria da diversão natural; game design.
  - Parte 2, linguagens e arquitetura: C++, Java e linguagens de scripting; arquitetura de jogos; SDL (Simple DirectMedia Layer, grafado "Simple Direct Layer" no cadastro).
  - Parte 3, fundamentos de programação aplicados a jogos: vetores, vetores de bit e matrizes; listas encadeadas, pilhas e filas; tabela hash; árvores, árvores binárias e BSTs; filas de prioridade e heaps; grafos e máquinas de estado finitas; orientação a objetos.
  - Parte 4, tópicos avançados: padrões de projeto; gerenciamento de recursos; serialização; detecção e resolução de colisão; inteligência artificial.
- Bibliografia (listada como tipo "Outros", sem divisão básica e complementar):
  - Rabin, Steve, Introduction to Game Development, 2a ed., Charles River Media, 2010.
  - Penton, Ron, Data Structures for Game Programmers, 1a ed., Premier Press, 2003.
  - Buckland, Mat, Programming Game AI by Example, 1a ed., Wordware Publishing, 2005.
  - Pazera, Ernest, Focus on SDL, 1a ed., Premier Press, 2003.
- Posição no currículo: não obrigatória em nenhuma matriz (período 0). Aparece como optativa em Ciência da Computação (matrizes 1856/x, ativa a 1856/4 de 2026.2), Computação Licenciatura, Engenharia de Computação, Engenharia de Software (FCTE, matriz 6360/2 de 2024.2, ativa), Engenharia de Redes de Comunicação, Engenharia Mecatrônica e as ênfases do Bacharelado em Inteligência Artificial (2026.1).
- Projetos, critérios de nota, cronograma semanal: não encontrado no portal público.

---

## O que ficou de fora e o que exigiria login

- Não consultei www.cic.unb.br nem matriculaweb.unb.br, porque o SIGAA público já entregou ementa, pré-requisitos, conteúdo e bibliografia das quatro disciplinas.
- Cronograma semanal, projetos e critérios de nota não estão no portal público. Em geral ficam nos planos de ensino de turmas específicas; no SIGAA isso exige entrar com login (menus de turmas e "Consulta de Turmas" ou o portal do docente), e não tentei. Alternativa pública a investigar: página do departamento ou do professor da turma.
- Nomes de CIC0104, CIC0090, CIC0008, CIC0197, CIC0151 e das disciplinas FGA/ENE citadas como pré-requisito não foram abertos; seria preciso buscar cada código da mesma forma.
