# Estado do planejamento

Nota de passagem para continuar o trabalho em outra sessão. Escrita em 27/11/2026 e atualizada no mesmo dia, depois das respostas às cinco perguntas que estavam em aberto.

## Objetivo

Dar a um desenvolvedor de jogos um mapa do que estudar e fazer, em que ordem e com que material. O objetivo deixou de ser organizar o ano de 2027: ele quer uma árvore de habilidades para estudo por exploração, sem cronograma, que sirva por vários anos.

## Método combinado

1. Levantar os requisitos a partir do que as melhores escolas ensinam. **Feito.**
2. Definir a lista de requisitos e a profundidade alvo de cada item. **Feito e revisto com as respostas dele.**
3. Montar a árvore: pré-requisitos de cada nó, critério para dá-lo por cumprido e material. **Primeira versão feita, ainda não revisada por ele.**
4. Diagnosticar onde ele está em cada nó. **Listas prontas, nenhuma sessão feita.** Ele pediu perguntas pela taxonomia de Bloom para ser testado; estão em `diagnostico/`, 504 perguntas para os 106 nós. O teste é aplicado em conversa, por ramo, seguindo a skill `diagnostico-e-ensino` (em `.claude/skills/`), e o resultado vai para `diagnostico/registro.md` e `diagnostico/sessoes/`. Ele continua decidindo quando "graduou" um nó e pode "desgraduar".

## Arquivos

| Arquivo | O que é |
|---|---|
| `arvore-de-habilidades.md` | Os nós com pré-requisitos, critério de graduação e material; os projetos como portões; três entradas possíveis |
| `diagnostico/` | Protocolo (`00-como-funciona.md`), seis arquivos de perguntas por ramo e o registro de resultados |
| `.claude/skills/diagnostico-e-ensino/` | Protocolo de avaliação (critérios fixados antes, escala de 0 a 3, duas evidências, calibração) e modo de estudo |
| `lista-de-requisitos.md` | 106 itens com profundidade alvo, mais 6 degraus de projeto |
| `pesquisa-curriculos/00-mapa-de-requisitos.md` | Inventário neutro do que as escolas ensinam, com a evidência de cada item |
| `pesquisa-curriculos/*.md` | Dados brutos por escola e por tema, com URLs |
| `pesquisa-curriculos/nav-*.md` | Segunda coleta, feita em navegador local |

## O que ele já contou

- **Objetivo de longo prazo:** fundar o próprio estúdio com pouco capital, como generalista, usando uma engine interna e linguagens próprias.
- **Meta declarada antes para dezembro de 2027:** portfólio consistente, no mínimo; se possível, estar num estúdio ou começando o primeiro jogo comercial. Depois ele disse que não quer o plano preso a um ano.
- **Experiência:** cerca de dois anos e meio projetando um sistema próprio de RPG de mesa, que mudou de forma três vezes; um ou dois anos de programação; projetos pequenos (clone de Snake, web scraping).
- **Arte e áudio:** quer gosto e capacidade de decisão, não execução técnica; pretende terceirizar.
- **Canal no YouTube:** quer ter, por razões além da venda de jogos.
- **Tempo no primeiro semestre de 2027:** cerca de 6 horas por dia, podendo chegar a 8, porque terá poucas matérias na faculdade.
- **Projeto pessoal em vista:** uma linha do tempo abrangente de todos os jogos relevantes já lançados. Ele espera estudar história dos jogos por meio dela (nó N1).
- **Data fixa:** fechar o sistema de RPG em janeiro de 2027 e começar uma campanha com amigos.

## Respostas às cinco perguntas

1. **Curso.** Engenharia de Software na UnB, na FCTE (antiga FGA), em 2027. Tem créditos para as disciplinas iniciais (cálculo, física, APC), e a grade está sendo reestruturada. Pediu que o plano não dependa da faculdade: estuda por fora, de preferência adiantado, para chegar às disciplinas já sabendo o conteúdo.
2. **Função num estúdio.** Flexível. Para trabalhar para outra pessoa, prefere design (de gameplay, de sistemas e narrativo) ou programação de gameplay e de sistemas. Também gostaria de ferramentas e engine, de gráficos e de produção. Level design só o atrai nos próprios jogos. No estúdio próprio, quer atuar em todas as áreas.
3. **Engine e paradigma.** A engine em que tem mais experiência é a Godot; tem alguma com Unity e pouco C#. Passou a rejeitar orientação a objetos e adotou design orientado a dados e ECS, e por isso não gosta de programar em nenhuma engine comercial atual. Essa é parte da razão da engine própria. Está estudando C por causa de APC, gosta da linguagem e quer fazer os primeiros projetos em C puro; vê C++ como utilizável sem a parte de objetos.
4. **2D ou 3D.** Os dois. Quer ser capaz de fazer qualquer jogo que imaginar e, quando não souber uma técnica (voxel, gráficos em ASCII), ter os pré-requisitos para aprendê-la. Não precisa escrever o melhor motor físico, mas quer entender o básico de como montar e otimizar um.
5. **Tempo.** Os projetos são a prioridade. Não quer cronograma nem prazo por item; quer uma estrutura para se orientar, decidir sozinho o que priorizar e voltar atrás quando a base estiver fraca.

## Decisões de alvo

- Trilha híbrida (programação e design), estendida com compiladores, negócio e marketing.
- Engine própria em Domínio no longo prazo, com ênfase em modelo de objetos e ferramentas. Primeiro degrau: engine 2D com um jogo terminado nela.
- Linguagens próprias: uma transpilada para C e uma interpretada, com profundidade menor que a da engine.
- Depois das respostas: C em Domínio e C++ sem objetos em Competência; orientação a objetos desceu para Competência; engine comercial desceu para Competência; álgebra linear subiu para Domínio; quaternions e física subiram para Competência; narrativa subiu para Domínio.

## Pisos por nível de Bloom

Ele definiu que nenhum nó vale abaixo de aplicar, porque repetir o que já viu é o que uma IA faz melhor. Os alvos passaram a ser quatro: Noção pede aplicar (nó nichado), Competência pede analisar (bom saber), Proficiência pede avaliar (alguma importância) e Domínio pede criar (importante de verdade). Proficiência é nova: 22 nós que estavam em Competência subiram, escolhidos por quem montou a lista a partir das prioridades dele.

## Pontos que ele ainda não viu ou não confirmou

- **A divisão entre Competência e Proficiência.** Ele não revisou quais 22 nós subiram, nem se os 19 em Noção são mesmo os nichados (matemática discreta e cálculo estão lá).

- **A árvore inteira.** Os critérios de graduação e as arestas de design, produção, negócio e marketing são, em boa parte, julgamento de quem montou, porque as escolas não publicam cadeia de pré-requisitos para essas áreas.
- **Engine comercial em Competência: confirmado por ele.** A tensão continua registrada na árvore (as funções em que ele aceitaria trabalhar para outra pessoa são exercidas em Unity ou Unreal), mas ele considera que a habilidade se transfere e que sabe contornar o paradigma dentro da engine.
- **Material marcado com †.** São sugestões de fora da pesquisa de currículos e não foram conferidas.
- **Ponto de partida.** A árvore presume quais nós ele já tem a partir do que contou; o diagnóstico ainda não foi aplicado.
- **As perguntas do diagnóstico.** Foram escritas para este fim, sem gabarito; ele não as revisou. 

## Achados da pesquisa que continuam valendo

- As escolas organizam o currículo como uma escada de projetos terminados, do pequeno ao grande. Ele ainda não tem jogos digitais terminados de porte.
- Nos cursos pesquisados, engine vem depois de um curso básico de programação de jogos, e compiladores vem depois de estruturas de dados, organização de computadores e linguagens formais. Interpretadores pedem bem menos.
- A USC e a CMU fazem a série de jogos pequenos em C++ sobre um código base fino, sem engine comercial, o que combina com a preferência dele.
- Não há evidência sistemática de que canal ou devlog vendam jogos; os casos publicados apontam efeito pequeno e lento.
