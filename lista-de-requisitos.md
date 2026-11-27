# Lista de requisitos

Versão de 27/11/2026. Deriva do mapa em `pesquisa-curriculos/00-mapa-de-requisitos.md`; os códigos (A1, J2...) são os mesmos, e lá está a evidência de cada item.

## Perfil a que a lista serve

Desenvolvedor generalista que pretende fundar o próprio estúdio com pouco capital:

- forte em programação e em design de sistemas e de níveis;
- capaz de construir uma engine própria e uma linguagem própria como peças de portfólio;
- capaz de gerir a produção, o dinheiro e a comunicação do estúdio;
- arte e áudio terceirizados ou comprados, com conhecimento suficiente para dirigir e integrar.

A referência é a trilha híbrida (o curso de Computer Science and Game Design do DigiPen), estendida com compiladores, negócio e marketing.

## Profundidade alvo

| Alvo | Significado |
|---|---|
| **Domínio** | Faz sozinho, com qualidade profissional, e sabe explicar as escolhas |
| **Competência** | Faz sozinho o bastante para um jogo comercial pequeno |
| **Noção** | Entende o suficiente para decidir, contratar e avaliar o trabalho de outra pessoa |

## Tamanho da lista

São 103 itens de conhecimento e 6 degraus de projeto. Como formação, isso equivale a um bacharelado híbrido de quatro anos, mais a cadeia de compiladores (na UnB, três disciplinas que desembocam no 7º período), mais negócio e marketing. A lista é o destino de vários anos, não o conteúdo de 2027. O diagnóstico vai mostrar quanto dela você já tem, e o plano de 2027 escolhe por onde começar.

## 1. Programação: base

| Código | Requisito | Alvo |
|---|---|---|
| A1 | Programação estruturada | Domínio |
| A2 | Orientação a objetos e composição | Domínio |
| A3 | Estruturas de dados | Domínio |
| A4 | Algoritmos e complexidade | Competência |
| A5 | Matemática discreta | Noção |
| A6 | Práticas de software: Git, debugging, refatoração, patterns | Domínio |
| A7 | Sistemas: organização de computadores, assembly, processos e threads | Competência |

A7 fica em Competência porque é pré-requisito de compiladores e de engine nos cursos pesquisados.

## 2. C++ e baixo nível

| Código | Requisito | Alvo |
|---|---|---|
| B1 | C e C++: ponteiros, alocação, templates, biblioteca padrão | Domínio |
| B2 | Memória e desempenho: cache, layout de dados, profiling | Competência |
| B3 | Concorrência | Noção |

B1 é Domínio por causa da engine própria: C++ é a linguagem de quase todos os cursos de engine.

## 3. Matemática e física

| Código | Requisito | Alvo |
|---|---|---|
| C1 | Álgebra linear e geometria: vetores, matrizes, transformações | Competência |
| C2 | Quaternions, interpolação e splines | Noção |
| C3 | Cálculo I | Noção |
| C4 | Probabilidade e estatística | Domínio |
| C5 | Física: cinemática, forças, energia, rotação | Noção |
| C6 | Simulação física e colisão | Competência |

C4 é Domínio porque sustenta design de sistemas e balanceamento, que é o seu ponto forte declarado.

## 4. Programação de jogos

| Código | Requisito | Alvo |
|---|---|---|
| D1 | Game loop, tempo, input, estado de jogo | Domínio |
| D2 | Arquitetura de gameplay: componentes, dados, eventos | Domínio |
| D3 | Colisão e física com bibliotecas | Competência |
| D4 | Câmera, controle e personagem | Domínio |
| D5 | Pipeline de assets e ferramentas | Competência |
| D6 | UI de jogo, save, cenas, build | Competência |
| D7 | Otimização e profiling em engine | Competência |
| F1 | IA: máquinas de estado, behavior trees | Competência |
| F2 | IA: movimento e pathfinding | Competência |
| F3 | IA: percepção, planejamento, tática | Noção |
| G1 | Redes: TCP/IP e sockets | Noção |
| G2 | Multiplayer: replicação, servidor | Noção |

Redes ficam em Noção enquanto você não decidir fazer um jogo multiplayer.

## 5. Engine comercial e ferramentas

| Código | Requisito | Alvo |
|---|---|---|
| H1 | Uma engine comercial a fundo, com sua linguagem | Domínio |
| H2 | Visual scripting | Noção |
| H3 | Git em equipe | Competência |
| H4 | Planilhas e simulação de sistemas | Domínio |

H1 é requisito mesmo com engine própria no plano: todas as escolas entregam os jogos de portfólio em engine comercial, e é o que estúdios pedem.

## 6. Gráficos

| Código | Requisito | Alvo |
|---|---|---|
| E1 | Gráficos 2D: rasterização, transformações, sprites | Competência |
| E2 | Pipeline 3D: transformações, câmera, rasterização | Competência |
| E3 | GPU e shaders | Competência |
| E4 | Estruturas espaciais e culling | Noção |
| E5 | Animação: keyframes, cinemática inversa | Noção |

## 7. Engine própria

| Código | Requisito | Alvo |
|---|---|---|
| T1 | Game loop e tempo | Domínio |
| T2 | Modelo de objetos: componentes, ECS, grafo de cena | Competência |
| T3 | Renderização 2D sobre OpenGL ou similar | Competência |
| T3 | Renderização 3D | Noção |
| T4 | Física e colisão | Competência |
| T5 | Áudio | Competência |
| T6 | Input | Competência |
| T7 | Gerência de recursos e serialização | Competência |
| T8 | Scripting embutido | Competência |
| T9 | Rede | Noção |
| T10 | Ferramentas e editor | Noção |
| T11 | Memória, multithreading, jobs | Noção |

O alvo é uma engine 2D na qual você termina um jogo, que é o formato de NC State, Pomona e, segundo fontes não oficiais, da disciplina de jogos da UnB. T8 está em Competência porque é onde a linguagem própria pode se encaixar.

## 8. Linguagem própria

| Código | Requisito | Alvo |
|---|---|---|
| S1 | Conceitos de linguagens: escopo, tipagem, paradigmas | Competência |
| S2 | Linguagens formais: regulares, livres de contexto, gramáticas | Competência |
| S3 | Análise léxica e sintática | Domínio |
| S4 | Análise semântica e sistemas de tipos | Competência |
| S5 | Interpretadores | Domínio |
| S6 | Representação intermediária e geração de código | Noção |
| S7 | Otimização | Noção |
| S8 | Ambiente de execução e coleta de lixo | Competência |

O alvo é uma linguagem interpretada, completa e documentada. Compilar para código de máquina com otimização (S6, S7) é o que os cursos de compiladores fazem em um semestre inteiro de dedicação e fica em Noção.

## 9. Game design

| Código | Requisito | Alvo |
|---|---|---|
| I1 | Sistemas formais: regras, mecânicas, informação, aleatoriedade | Domínio |
| I2 | Vocabulário teórico: MDA, emergência, flow | Domínio |
| I3 | Processo iterativo: protótipo, playtest, iteração | Domínio |
| I4 | Design analógico: cartas, tabuleiro, RPG de mesa | Domínio |
| I5 | Jogadores: tipos, motivação, psicologia | Competência |
| I6 | Análise crítica de jogos | Domínio |
| I7 | Comunicação de design: pitch, visão, documento | Domínio |
| J1 | Core loops, progressão, recompensas, dificuldade | Domínio |
| J2 | Economia de jogo | Domínio |
| J3 | Balanceamento com planilhas e dados de playtest | Domínio |
| J4 | Monetização | Competência |
| K1 | Level design: encontros, orientação, ritmo | Domínio |
| K2 | Geração procedural | Noção |
| L1 | Narrativa: personagem, mundo, ritmo | Competência |
| L2 | Narrativa não linear e ambiental, missões | Competência |
| M1 | UI e UX | Competência |
| M2 | Pesquisa com usuários e playtest formal | Competência |
| M3 | Game feel | Domínio |
| N1 | História e vocabulário crítico de jogos | Noção |
| N2 | Ética | Noção |

## 10. Arte e áudio

| Código | Requisito | Alvo |
|---|---|---|
| O1 | Comunicação visual: cor, composição, tipografia | Competência |
| O2 | Produção de assets 2D e 3D e animação | Noção |
| O2 | Integração de assets na engine | Competência |
| O3 | Som e música | Noção |

O1 é Competência porque dirigir a arte de terceiros e montar página de loja exigem esse olho, mesmo sem produzir os assets.

## 11. Produção

| Código | Requisito | Alvo |
|---|---|---|
| P1 | Escopo e planejamento | Domínio |
| P2 | Agile e Scrum: backlog, estimativa, riscos | Competência |
| P3 | Marcos: protótipo, vertical slice, alpha, beta, gold | Domínio |
| P4 | QA, polimento e postmortem | Domínio |
| P5 | Trabalho em equipe multidisciplinar | Competência |
| P6 | Documentação técnica e de design | Competência |

## 12. Negócio e gestão

| Código | Requisito | Alvo |
|---|---|---|
| U1 | Modelos de negócio e análise de mercado | Competência |
| U2 | Pitch e plano de negócio | Competência |
| U3 | Orçamento, custo de projeto, fluxo de caixa, preço | Competência |
| U4 | Financiamento: editais, publishers, investidores | Competência |
| U5 | Contratos, propriedade intelectual, contratação de freelancers | Noção |
| U6 | Abrir empresa e tributação no Brasil | Noção |
| U7 | Regras comerciais da Steam e de outras lojas | Competência |
| U8 | Gestão de equipe | Noção |
| Q3 | Portfólio e perfil profissional | Domínio |

U5 e U6 ficam em Noção porque o trabalho em si é de advogado e contador; o seu papel é saber o que pedir e conferir.

## 13. Marketing e comunidade

| Código | Requisito | Alvo |
|---|---|---|
| V1 | Página de loja, wishlists, demo, festivais | Competência |
| V2 | Planejamento de lançamento | Competência |
| V3 | Escolha do jogo pelo mercado: gênero e apelo | Competência |
| V4 | Contato com criadores de conteúdo e imprensa | Competência |
| V5 | Gestão de comunidade: Discord, moderação, comunicados | Competência |
| V6 | Criação de conteúdo próprio: vídeo e devlog | Competência |
| V7 | Métricas | Noção |

V6 está na lista porque você quer o canal. A evidência de que ele vende jogos é fraca; V1 a V4 têm base melhor.

## 14. Projetos

Os itens acima só contam como cumpridos quando aparecem em jogos terminados. A escada vem das escolas:

| Código | Requisito |
|---|---|
| R1 | Jogos analógicos projetados, testados e iterados |
| R2 | Uma série de clones e protótipos digitais solo, de uma semana cada |
| R3 | Vários jogos pequenos de 2 a 4 semanas, de preferência com outras pessoas |
| R4 | Um jogo de cerca de quatro meses com marcos formais, postmortem e trailer |
| R5 | Um jogo polido e publicado em loja |
| R6 | Peças de portfólio individuais: a engine com um jogo feito nela, e a linguagem |

## Fora da lista

A pesquisa encontrou estes itens, mas eles não são requisito para o seu perfil:

- Cálculo II, cálculo vetorial, ondas, óptica e termodinâmica (trilha de programação do DigiPen).
- Teoria da computabilidade e da complexidade além de linguagens formais.
- Renderização avançada: Vulkan, DirectX 12, ray tracing.
- Computação de alto desempenho e aprendizado de máquina (ISART).
- Modelagem 3D, rigging e composição musical como produção própria.
- Estudos de jogos em profundidade acadêmica.
- Formação geral dos bacharelados (redação, humanidades, ciências).

## Referências principais por bloco

| Bloco | Livro |
|---|---|
| Programação de jogos | Madhav, *Game Programming in C++*; Nystrom, *Game Programming Patterns* |
| Engine | Gregory, *Game Engine Architecture* |
| Matemática | Lengyel, *Mathematics for 3D Game Programming and Computer Graphics* |
| IA | Millington & Funge, *Artificial Intelligence for Games*; Buckland, *Programming Game AI by Example* |
| Gráficos | Akenine-Möller et al., *Real-Time Rendering* |
| Linguagens | Nystrom, *Crafting Interpreters*; Aho et al., *Compilers*; Sipser, *Introduction to the Theory of Computation* |
| Design | Fullerton, *Game Design Workshop*; Salen & Zimmerman, *Rules of Play*; Schell, *The Art of Game Design* |
| Produção | Lemarchand, *A Playful Production Process*; Keith, *Agile Game Development* |
| Negócio | van Dreunen, *One Up*; Josef et al., *The Business of Indie Games* |

Para marketing e comunidade não há livro adotado em curso; a base é a documentação do Steamworks, do YouTube e do Discord, registrada em `pesquisa-curriculos/marketing-e-comunidade.md`.
