# Lista de requisitos

Versão de 27/11/2026, revista no mesmo dia com os ajustes de alvo para engine, linguagem e arte, e de novo com as respostas sobre curso, função, paradigma e 2D ou 3D (os alvos alterados nessa última revisão estão marcados com *). Deriva do mapa em `pesquisa-curriculos/00-mapa-de-requisitos.md`; os códigos (A1, J2...) são os mesmos, e lá está a evidência de cada item.

## Perfil a que a lista serve

Desenvolvedor generalista que pretende fundar o próprio estúdio com pouco capital:

- forte em programação e em design de sistemas, de narrativa e de níveis;
- que programa em C e em estilo orientado a dados, e evita orientação a objetos por escolha;
- capaz de fazer jogos 2D e 3D, com base suficiente para aprender uma técnica nova (voxel, renderização em ASCII) quando um jogo pedir;
- que, se for trabalhar para outro estúdio, entra por design ou por programação de gameplay e de sistemas;
- com domínio de desenvolvimento de engine e de ferramentas, para que o estúdio trabalhe, no longo prazo, numa engine interna;
- capaz de criar linguagens próprias para uso no dia a dia: uma transpilada para C ou C++ e uma interpretada para iteração rápida;
- capaz de gerir a produção, o dinheiro e a comunicação do estúdio;
- arte e áudio terceirizados ou comprados, com gosto formado para decidir o que combina com o jogo e conhecimento para integrar.

A referência é a trilha híbrida (o curso de Computer Science and Game Design do DigiPen), estendida com compiladores, negócio e marketing.

## Profundidade alvo

Os alvos são definidos pelo nível da taxonomia de Bloom que você precisa alcançar no item. O critério é seu: saber apenas repetir o que já viu vale pouco quando uma IA faz isso melhor, então o piso da maioria dos itens é analisar.

| Alvo | Nível de Bloom a alcançar | Para que tipo de item |
|---|---|---|
| **Domínio** | 6, Criar | O que é importante de verdade: você produz algo novo que funciona e defende as escolhas |
| **Proficiência** | 5, Avaliar | O que tem alguma importância: você julga entre alternativas com critério |
| **Competência** | 4, Analisar | O que é bom saber: você decompõe um caso e acha a causa |
| **Noção** | 3, Aplicar | O que é nichado: basta ter aplicado uma vez para lembrar que existe e saber delegar ou voltar a estudar |

Nenhum item fica abaixo de Aplicar. A divisão entre Competência e Proficiência foi feita por mim a partir das suas prioridades (design, programação de gameplay e de sistemas, engine, gráficos) e ainda não foi revisada por você; os 22 itens em Proficiência estão marcados com asterisco, junto com os outros alvos alterados.

## Tamanho da lista

São 106 itens de conhecimento e 6 degraus de projeto. Como formação, isso equivale a um bacharelado híbrido de quatro anos, mais a cadeia de compiladores (na UnB, três disciplinas que desembocam no 7º período), mais negócio e marketing. A lista é o destino de vários anos, não o conteúdo de 2027, e não tem cronograma. A ordem entre os itens, o critério para dar cada um por cumprido e o material de estudo estão em `arvore-de-habilidades.md`.

## 1. Programação: base

| Código | Requisito | Alvo |
|---|---|---|
| A1 | Programação estruturada | Domínio |
| A2 | Orientação a objetos e composição | Competência* |
| A3 | Estruturas de dados | Domínio |
| A4 | Algoritmos e complexidade | Proficiência* |
| A5 | Matemática discreta | Noção |
| A6 | Práticas de software: Git, debugging, refatoração, patterns | Domínio |
| A7 | Sistemas: organização de computadores, assembly, processos e threads | Proficiência* |

A7 fica em Competência porque é pré-requisito de compiladores e de engine nos cursos pesquisados.

A2 desceu para Competência porque você trabalha fora do paradigma. Continua na lista porque quase todo o material de engine pesquisado e as engines comerciais são orientados a objetos, e é preciso ler esse código.

## 2. C++ e baixo nível

| Código | Requisito | Alvo |
|---|---|---|
| B1 | C: ponteiros, alocação manual, build | Domínio |
| B1 | C++ sem a parte de objetos: templates, biblioteca padrão, leitura de código alheio | Competência* |
| B2 | Memória e desempenho: cache, layout de dados, profiling | Domínio |
| B3 | Concorrência | Competência |

O bloco inteiro sobe por causa da engine própria: desempenho é a razão de existir de uma engine interna. A linguagem de trabalho é C, por escolha sua. C++ fica em Competência porque é a linguagem de quase todos os cursos, livros e bibliotecas de engine. B2 inclui o design orientado a dados, que é a sua alternativa à orientação a objetos.

## 3. Matemática e física

| Código | Requisito | Alvo |
|---|---|---|
| C1 | Álgebra linear e geometria: vetores, matrizes, transformações | Domínio* |
| C2 | Quaternions, interpolação e splines | Competência* |
| C3 | Cálculo I | Noção |
| C4 | Probabilidade e estatística | Domínio |
| C5 | Física: cinemática, forças, energia, rotação | Competência* |
| C6 | Simulação física e colisão | Proficiência* |

C4 é Domínio porque sustenta design de sistemas e balanceamento, que é o seu ponto forte declarado. C1, C2 e C5 subiram porque você quer fazer 2D e 3D e entender o básico de um motor físico.

## 4. Programação de jogos

| Código | Requisito | Alvo |
|---|---|---|
| D1 | Game loop, tempo, input, estado de jogo | Domínio |
| D2 | Arquitetura de gameplay: componentes, dados, eventos | Domínio |
| D3 | Colisão e física com bibliotecas | Competência |
| D4 | Câmera, controle e personagem | Domínio |
| D5 | Pipeline de assets e ferramentas | Proficiência* |
| D6 | UI de jogo, save, cenas, build | Competência |
| D7 | Otimização e profiling em engine | Proficiência* |
| F1 | IA: máquinas de estado, behavior trees | Proficiência* |
| F2 | IA: movimento e pathfinding | Proficiência* |
| F3 | IA: percepção, planejamento, tática | Noção |
| G1 | Redes: TCP/IP e sockets | Noção |
| G2 | Multiplayer: replicação, servidor | Noção |

Redes ficam em Noção enquanto você não decidir fazer um jogo multiplayer.

## 5. Engine comercial e ferramentas

| Código | Requisito | Alvo |
|---|---|---|
| H1 | Uma engine comercial, com sua linguagem | Competência* |
| H2 | Visual scripting | Noção |
| H3 | Git em equipe | Competência |
| H4 | Planilhas e simulação de sistemas | Domínio |

H1 desceu para Competência: você tem experiência com Godot e alguma com Unity, mas rejeita o paradigma das duas e quer a engine própria para sair dele. Continua na lista porque todas as escolas entregam os jogos de portfólio em engine comercial, e é o que estúdios pedem para as funções de design e de gameplay em que você aceitaria trabalhar. Se o caminho do emprego ganhar peso, este alvo volta a subir.

## 6. Gráficos

| Código | Requisito | Alvo |
|---|---|---|
| E1 | Gráficos 2D: rasterização, transformações, sprites | Proficiência* |
| E2 | Pipeline 3D: transformações, câmera, rasterização | Proficiência* |
| E3 | GPU e shaders | Proficiência* |
| E4 | Estruturas espaciais e culling | Competência |
| E5 | Animação: keyframes, cinemática inversa | Noção |

## 7. Engine própria

| Código | Requisito | Alvo |
|---|---|---|
| T1 | Game loop e tempo | Domínio |
| T2 | Modelo de objetos: componentes, ECS, grafo de cena | Domínio |
| T3 | Renderização 2D sobre OpenGL ou similar | Domínio |
| T3 | Renderização 3D | Proficiência* |
| T4 | Física e colisão | Competência |
| T5 | Áudio | Competência |
| T6 | Input | Domínio |
| T7 | Gerência de recursos e serialização | Domínio |
| T8 | Scripting embutido | Domínio |
| T9 | Rede | Noção |
| T10 | Ferramentas e editor | Domínio |
| T11 | Memória, multithreading, jobs | Proficiência* |

O alvo de longo prazo é uma engine interna de nível comercial, feita para as necessidades do estúdio e não de propósito geral. O modelo de objetos (T2) e as ferramentas (T10) estão em Domínio porque são as duas razões que você deu para ter engine própria: escolher o paradigma em vez de herdar o da engine, e ter ferramentas sob medida.

O primeiro degrau continua sendo o dos cursos pesquisados: uma engine 2D na qual você termina um jogo. T8 é onde a linguagem interpretada se encaixa.

## 8. Linguagens próprias

| Código | Requisito | Alvo |
|---|---|---|
| S1 | Conceitos de linguagens: escopo, tipagem, paradigmas | Domínio |
| S2 | Linguagens formais: regulares, livres de contexto, gramáticas | Competência |
| S3 | Análise léxica e sintática | Domínio |
| S4 | Análise semântica e sistemas de tipos | Proficiência* |
| S5 | Interpretadores | Domínio |
| S6 | Geração de código C ou C++ a partir da árvore sintática (transpilação) | Proficiência* |
| S6 | Geração de código de máquina | Noção |
| S7 | Otimização | Noção |
| S8 | Ambiente de execução e coleta de lixo | Competência |
| S9 | Interoperabilidade com bibliotecas C e C++ | Competência |
| S10 | Ferramentas da linguagem: mensagens de erro, depuração, integração com editor | Competência |

São duas linguagens: uma transpilada para C ou C++, para ter desempenho e acesso direto às bibliotecas existentes, e uma interpretada, para iterar rápido. A profundidade é menor que a da engine.

Transpilar para C dispensa a parte final de um compilador (código de máquina, registradores, otimização), que fica em Noção. A parte inicial continua inteira: léxico, sintático, semântico e tipos são o grosso do trabalho nos cursos pesquisados. S1 sobe para Domínio porque projetar uma linguagem melhor que as atuais exige conhecer bem as decisões que elas tomaram.

S9 e S10 não vêm da pesquisa de currículos; decorrem do seu objetivo de usar a linguagem no trabalho diário.

## 9. Game design

| Código | Requisito | Alvo |
|---|---|---|
| I1 | Sistemas formais: regras, mecânicas, informação, aleatoriedade | Domínio |
| I2 | Vocabulário teórico: MDA, emergência, flow | Domínio |
| I3 | Processo iterativo: protótipo, playtest, iteração | Domínio |
| I4 | Design analógico: cartas, tabuleiro, RPG de mesa | Domínio |
| I5 | Jogadores: tipos, motivação, psicologia | Proficiência* |
| I6 | Análise crítica de jogos | Domínio |
| I7 | Comunicação de design: pitch, visão, documento | Domínio |
| J1 | Core loops, progressão, recompensas, dificuldade | Domínio |
| J2 | Economia de jogo | Domínio |
| J3 | Balanceamento com planilhas e dados de playtest | Domínio |
| J4 | Monetização | Competência |
| K1 | Level design: encontros, orientação, ritmo | Domínio |
| K2 | Geração procedural | Noção |
| L1 | Narrativa: personagem, mundo, ritmo | Domínio* |
| L2 | Narrativa não linear e ambiental, missões | Domínio* |
| M1 | UI e UX | Proficiência* |
| M2 | Pesquisa com usuários e playtest formal | Proficiência* |
| M3 | Game feel | Domínio |
| N1 | História e vocabulário crítico de jogos | Noção |

L1 e L2 subiram porque design narrativo está entre as funções que você mais quer exercer. K1 continua em Domínio pelo estúdio próprio, embora não seja a função que você buscaria num emprego.

## 10. Arte e áudio

| Código | Requisito | Alvo |
|---|---|---|
| O1 | Direção de arte: julgar estilo, cor, composição e coerência visual | Proficiência* |
| O2 | Produção de assets 2D e 3D e animação | Noção |
| O2 | Integração de assets na engine | Competência |
| O3 | Som e música | Noção |

O1 é Competência como capacidade de julgamento, não de execução: decidir o estilo do jogo, avaliar o que um artista entrega e montar a página de loja. A execução técnica fica de fora.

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
| U1 | Modelos de negócio e análise de mercado | Proficiência* |
| U2 | Pitch e plano de negócio | Competência |
| U3 | Orçamento, custo de projeto, fluxo de caixa, preço | Proficiência* |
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
| V1 | Página de loja, wishlists, demo, festivais | Proficiência* |
| V2 | Planejamento de lançamento | Competência |
| V3 | Escolha do jogo pelo mercado: gênero e apelo | Proficiência* |
| V4 | Contato com criadores de conteúdo e imprensa | Competência |
| V5 | Gestão de comunidade: Discord, moderação, comunicados | Competência |
| V6 | Criação de conteúdo próprio: vídeo e devlog | Competência |
| V7 | Métricas | Noção |

V6 está na lista porque você quer o canal por razões próprias, além da venda de jogos. Para vender, a evidência a favor do canal é fraca; V1 a V4 têm base melhor.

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
- Renderização de ponta: ray tracing e técnicas de jogos de grande orçamento.
- Computação de alto desempenho e aprendizado de máquina (ISART).
- Modelagem 3D, rigging e composição musical como produção própria.
- Estudos de jogos em profundidade acadêmica.
- Formação geral dos bacharelados (redação, humanidades, ciências).
- Ética em jogos (N2 no mapa: uma disciplina em Utah e uma aula no MIT). Retirada em 01/12/2026 a pedido seu: você pretende fazer jogos de compra única, sem microtransação nem componente online, que é onde o assunto pesa, e não quer estudá-lo. Se um jogo com compras dentro do jogo entrar nos planos, vale rever, porque J4 (monetização) encosta nisso.

## Referências principais por bloco

| Bloco | Livro |
|---|---|
| C e baixo nível | Bryant & O'Hallaron, *Computer Systems: A Programmer's Perspective* |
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
