# Registro do diagnóstico

Uma linha por nó. O nível registrado é o mais alto confirmado pelo protocolo da skill `diagnostico-e-ensino` (melhor de três na fronteira). O que vai em cada coluna, os estados e os marcadores estão em `.claude/skills/diagnostico-e-ensino/references/rubricas.md`. O detalhe de cada pergunta fica em `sessoes/`.

Níveis: 1 Lembrar, 2 Entender, 3 Aplicar, 4 Analisar, 5 Avaliar, 6 Criar.

## `01-programacao-base-e-baixo-nivel.md`

| Nó | Alvo | Piso | Nível | Evidências | Estado e marcadores | Data | Lacuna principal |
|---|---|---|---|---|---|---|---|
| A1 Programação estruturada | Domínio | 6 | 5 | 2 no nível 5 (representação de estado, formato de arquivo); 3 no nível 4; 1 em código no nível 3 | 5 confirmado, 6 pendente de entrega | 29/11/2026 | Tende a negar custo da própria escolha até ser perguntado de novo e a apoiar-se em precedente; não examina o que a escala muda |
| A2 Orientação a objetos e composição | Competência | 4 | 6 | 0 | fechado; por autodeclaração | 29/11/2026 | Não medido: declarou nível 6, com anos de uso diário, vários padrões de projeto e criação de muitos protótipos; sem artefato disponível |
| A3 Estruturas de dados | Domínio | 6 | abaixo de 3 | 0 | fechado; por autodeclaração | 29/11/2026 | Sabe a teoria; diz não saber implementar tabela hash, árvore, grafo nem array dinâmico sem pesquisar. Estima estar bem acima em pilha, heap e lista ligada (não medido) |
| A4 Algoritmos e complexidade | Proficiência | 5 | abaixo de 5 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz que o nível varia muito por assunto (melhor em programação dinâmica, fraco em escrever algoritmos de ordenação, busca e grafos à mão) e que na média não chega ao 5 |
| A5 Matemática discreta | Noção | 3 | 3 | 0 | fechado; por autodeclaração | 29/11/2026 | Não medido: leu os primeiros capítulos de How to Prove It; diz não chegar ao 4 |
| A6 Práticas de software | Domínio | 6 | 5 | 3 de 4 (Git com branches, refatoração ou reescrita, defeito no histórico; erro em depuração). A de refatoração foi decidida por terceira correção | 5 confirmado, 6 pendente de entrega; sem evidência prática | 01/12/2026 | Não reconhece custo na própria escolha ("não tem custo"); faz a conta e não a usa para decidir. Na triagem disse usar só o básico do Git |
| A7 Sistemas | Proficiência | 5 | 5 | 2 no nível 5 (processo ou thread, onde rodar trabalho demorado); 2 no nível 4; 1 no nível 3 | fechado; lacuna de conteúdo em assembly (declarada, não testada) | 30/11/2026 | Dados compartilhados entre threads: não soube explicar a falha de memória em lista usada por duas threads. Estima custo sem medir (pedido de memória ao heap) |
| B1 C | Domínio | 6 | abaixo de 3 | 0 | fechado; por autodeclaração | 29/11/2026 | Nunca escreveu código com ponteiros nem alocação manual; trocou o papel de `*` e `&`; não sabe montar build |
| B1 C++ sem a parte de objetos | Competência | 4 | – | | não testado | | |
| B2 Memória e desempenho | Domínio | 6 | 5 | 2 no nível 5 (alocadores, guarda de entidades de tipos diferentes); 1 no nível 4; 1 no nível 3 | 5 confirmado, 6 pendente de entrega; pré-requisito abaixo de 3 | 29/11/2026 | Raciocina em termos qualitativos e raramente faz a conta com os números dados; desenho de medição (impressão dentro do laço medido) |
| B3 Concorrência | Competência | 4 | 3 | 0 | fechado; por autodeclaração | 30/11/2026 | Não medido: declarou 3. Conhece os conceitos (thread, mutex, semáforo, condição de corrida), nunca usou em projeto; diz conseguir aplicar consultando guia e sintaxe, com o nível 3 ainda pouco estável |

## `02-matematica-e-fisica.md`

| Nó | Alvo | Piso | Nível | Evidências | Estado e marcadores | Data | Lacuna principal |
|---|---|---|---|---|---|---|---|
| C1 Álgebra linear e geometria | Domínio | 6 | abaixo de 5 (nunca estudou) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: nunca estudou álgebra linear propriamente; noção mínima de vetores e matrizes |
| C2 Quaternions, interpolação e splines | Competência | 4 | 3 (estima 2 ou 3) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: já usou quaternion para girar objeto em engine, há tempo; viu uma ou duas palestras; não sabe o que é spline |
| C3 Cálculo I | Noção | 3 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: fez a disciplina, não usa há um ano e meio; diz só lembrar a regra da potência para derivar |
| C4 Probabilidade e estatística | Domínio | 6 | abaixo de 5 (estima 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: uma pergunta de nível 5 ficou sem nota. Diz conhecer as técnicas e saber qual usar, mas ter feito poucas contas ele mesmo: no sistema de RPG, as contas e os simuladores foram feitos com IA. Na pergunta aberta, raciocinou certo sobre a forma da distribuição do 3d6 e não chegou ao número |
| C5 Física | Competência | 4 | – | | não testado | | |
| C6 Simulação física e colisão | Proficiência | 5 | abaixo de 5 (estima 2 ou 3) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: sabe a física, não sabe montar nem otimizar um motor; viu quadtree e octree por cima |

## `03-jogos-e-graficos.md`

| Nó | Alvo | Piso | Nível | Evidências | Estado e marcadores | Data | Lacuna principal |
|---|---|---|---|---|---|---|---|
| D1 Game loop, tempo, input, estado | Domínio | 6 | abaixo de 5 (aplica dentro da Godot) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz saber fazer dentro da Godot, onde a engine entrega a maior parte pronta, e nunca ter implementado fora de uma engine comercial; conhece o laço pela função de processamento por frame |
| D2 Arquitetura de gameplay | Domínio | 6 | abaixo de 5 (aplica dentro da Godot) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz saber fazer dentro da Godot, onde a engine entrega a maior parte pronta, e nunca ter implementado fora de uma engine comercial. Ele chamaria o nó de arquitetura de código ou de sistemas: em engine comercial tem ideia de como montar; montar a própria, não saberia |
| D3 Colisão e física com bibliotecas | Competência | 4 | abaixo de 4 (aplica dentro da Godot) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz saber fazer dentro da Godot, onde a engine entrega a maior parte pronta, e nunca ter implementado fora de uma engine comercial |
| D4 Câmera, controle e personagem | Domínio | 6 | abaixo de 5 (aplica dentro da Godot) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz saber fazer dentro da Godot, onde a engine entrega a maior parte pronta, e nunca ter implementado fora de uma engine comercial; usa o nó de câmera pronto, nunca programou uma |
| D5 Pipeline de assets e ferramentas | Proficiência | 5 | abaixo de 5 (aplica dentro da Godot) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: sabe levar um asset do Blender para a Godot; não saberia montar um pipeline próprio |
| D6 UI, save, cenas, build | Competência | 4 | abaixo de 4 (aplica dentro da Godot) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz saber fazer dentro da Godot, onde a engine entrega a maior parte pronta, e nunca ter implementado fora de uma engine comercial |
| D7 Otimização em jogo | Proficiência | 5 | abaixo de 5 (aplica dentro da Godot) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz saber fazer dentro da Godot, onde a engine entrega a maior parte pronta, e nunca ter implementado fora de uma engine comercial |
| F1 IA: decisão | Proficiência | 5 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: sabe o que é máquina de estados e nunca implementou; as IAs que fez eram um raycast que atira ou um inimigo que persegue |
| F2 IA: movimento e pathfinding | Proficiência | 5 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: nunca implementou pathfinding |
| F3 IA: percepção, planejamento, tática | Noção | 3 | abaixo de 3 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: IA foi a parte que menos explorou |
| G1 Redes | Noção | 3 | abaixo de 3 (não declarado à parte) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: falou de multiplayer pela engine; não mencionou sockets nem protocolos |
| G2 Multiplayer | Noção | 3 | 3 (dentro da Godot, em rede local) | 0 | no piso; por autodeclaração | 01/12/2026 | Não medido: já sincronizou mais de um cliente em rede local com as chamadas remotas da Godot; nunca usou servidor nem internet |
| E1 Gráficos 2D | Proficiência | 5 | abaixo de 3 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber montar um pipeline 2D |
| E2 Pipeline 3D | Proficiência | 5 | abaixo de 3 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber montar um pipeline 3D; sabe importar modelos para a engine |
| E3 GPU e shaders | Proficiência | 5 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: sabe o que são shaders e GPU em termos gerais; brincou com OpenGL há muito tempo; não lembra de ter escrito um shader |
| E4 Estruturas espaciais e culling | Competência | 4 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: confirmou o 2 depois de saber que o nó trata de grid, quadtree e octree; tem ideia do funcionamento de uma octree e não saberia implementar |
| E5 Animação | Noção | 3 | abaixo de 3 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: só o básico (interpolar de A a B, alternar dois frames); nada de animação por ossos |

## `04-engine-e-linguagens.md`

| Nó | Alvo | Piso | Nível | Evidências | Estado e marcadores | Data | Lacuna principal |
|---|---|---|---|---|---|---|---|
| T1 Game loop e tempo | Domínio | 6 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T2 Modelo de objetos | Domínio | 6 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T3 Renderização 2D | Domínio | 6 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T3 Renderização 3D | Proficiência | 5 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T4 Física e colisão | Competência | 4 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T5 Áudio | Competência | 4 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T6 Input | Domínio | 6 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T7 Recursos e serialização | Domínio | 6 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T8 Scripting embutido | Domínio | 6 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T9 Rede | Noção | 3 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T10 Ferramentas e editor | Domínio | 6 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| T11 Memória, multithreading, jobs | Proficiência | 5 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S1 Conceitos de linguagens | Domínio | 6 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S2 Linguagens formais | Competência | 4 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S3 Análise léxica e sintática | Domínio | 6 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S4 Semântica e tipos | Proficiência | 5 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S5 Interpretadores | Domínio | 6 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S6 Transpilação para C | Proficiência | 5 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S6 Código de máquina | Noção | 3 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S7 Otimização | Noção | 3 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S8 Ambiente de execução e coleta de lixo | Competência | 4 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S9 Interoperabilidade com C | Competência | 4 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |
| S10 Ferramentas da linguagem | Competência | 4 | abaixo de 3 (talvez abaixo de 2) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada de construir engine ou linguagem própria |

## `05-design-e-experiencia.md`

| Nó | Alvo | Piso | Nível | Evidências | Estado e marcadores | Data | Lacuna principal |
|---|---|---|---|---|---|---|---|
| I1 Sistemas formais | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| I2 Vocabulário teórico | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| I3 Processo iterativo | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| I4 Design analógico | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| I5 Jogadores | Proficiência | 5 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| I6 Análise crítica | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| I7 Comunicação de design | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| J1 Core loops, progressão, dificuldade | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| J2 Economia de jogo | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| J3 Balanceamento | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| J4 Monetização | Competência | 4 | – | | não testado | | |
| H4 Planilhas e simulação | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| K1 Level design | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| K2 Geração procedural | Noção | 3 | abaixo de 3 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: entende a ideia geral e diz não conhecer nenhum algoritmo de geração procedural |
| L1 Narrativa: personagem, mundo, ritmo | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| L2 Narrativa não linear e ambiental | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| M1 UI e UX | Proficiência | 5 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| M2 Pesquisa com usuários | Proficiência | 5 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| M3 Game feel | Domínio | 6 | abaixo de 5 (estima 3 ou 4) | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: estima estar perto do 4 na maioria dos nós de design. Sabe aplicar e analisar com as soluções que já conhece; diz faltar repertório e visão ampla para comparar abordagens (5) e combinar áreas para criar algo novo (6), e ter pouca base teórica |
| N1 História e vocabulário crítico | Noção | 3 | acima de 3 | 0 | no piso; por autodeclaração | 01/12/2026 | Não medido: declarou estar "definitivamente acima" do 3. Planeja um projeto pessoal, uma linha do tempo abrangente dos jogos relevantes já lançados, que vai cobrir o assunto |

## `06-producao-negocio-marketing.md`

| Nó | Alvo | Piso | Nível | Evidências | Estado e marcadores | Data | Lacuna principal |
|---|---|---|---|---|---|---|---|
| P1 Escopo e planejamento | Domínio | 6 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| P2 Agile e Scrum | Competência | 4 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| P3 Marcos de produção | Domínio | 6 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| P4 QA, polimento e postmortem | Domínio | 6 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| P5 Equipe multidisciplinar | Competência | 4 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| P6 Documentação | Competência | 4 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| U1 Modelos de negócio e mercado | Proficiência | 5 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| U2 Pitch e plano de negócio | Competência | 4 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| U3 Orçamento, custo e preço | Proficiência | 5 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| U4 Financiamento | Competência | 4 | abaixo de 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada do que envolve publicar e ter empresa de jogos |
| U5 Contratos e propriedade intelectual | Noção | 3 | abaixo de 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada do que envolve publicar e ter empresa de jogos |
| U6 Empresa e tributação no Brasil | Noção | 3 | abaixo de 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada do que envolve publicar e ter empresa de jogos |
| U7 Regras das lojas | Competência | 4 | abaixo de 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada do que envolve publicar e ter empresa de jogos |
| U8 Gestão de equipe | Noção | 3 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| Q3 Portfólio | Domínio | 6 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| V1 Página de loja, wishlists, demo, festivais | Proficiência | 5 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| V2 Planejamento de lançamento | Competência | 4 | abaixo de 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada do que envolve publicar e ter empresa de jogos |
| V3 Escolha do jogo pelo mercado | Proficiência | 5 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| V4 Criadores de conteúdo e imprensa | Competência | 4 | abaixo de 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: diz não saber nada do que envolve publicar e ter empresa de jogos |
| V5 Gestão de comunidade | Competência | 4 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| V6 Conteúdo próprio | Competência | 4 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| V7 Métricas | Noção | 3 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| H1 Uma engine comercial | Competência | 4 | – | | não testado | | |
| H2 Visual scripting | Noção | 3 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| H3 Git em equipe | Competência | 4 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| O1 Direção de arte | Proficiência | 5 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| O2 Integração de assets | Competência | 4 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| O2 Produção de assets | Noção | 3 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
| O3 Som e música | Noção | 3 | 2 | 0 | fechado; por autodeclaração | 01/12/2026 | Não medido: declaração em bloco para o ramo: contato com o assunto, pouca experiência e nenhum estudo formal |
