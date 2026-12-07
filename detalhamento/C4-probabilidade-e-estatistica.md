# C4 Probabilidade e estatística

Alvo: Domínio. Precisa antes: A5. Detalhado em 06/12/2026.

## Escopo

C4 cobre a matemática do acaso e da medida que um designer de sistemas usa de fato: calcular a probabilidade de um resultado de dados ou cartas, a distribuição inteira de uma mecânica (não só a média), o valor esperado e a dispersão de uma jogada, a dependência entre sorteios quando o baralho muda a cada carta, os processos que podem durar indefinidamente (rerolagem, explosão, carta que sai de jogo com certa chance por turno), a escolha entre conta exata e simulação, a correção do gerador de números aleatórios que transforma essa conta em código, e o lado estatístico: resumir dados de playtest e de partidas, dizer quanta confiança um número merece, testar se um dado (físico ou digital) se comporta como deveria e modelar habilidade de jogador com distribuições. O mapa de requisitos cita o assunto em DigiPen MAT 105 (curso de design), USC CTIN 110, MIT CMS.608, Utah CS 3130 e NYU Math for Game Designers; o recorte abaixo segue o que esses cursos e os textos de quem projeta jogos cobram.

A fronteira com os vizinhos é de quem é dono da pergunta. A5 entrega a contagem (permutações, combinações, regra do produto); C4 a usa para chegar a probabilidades. I1 é dono de onde pôr o acaso no sistema e de como o jogador o percebe; C4 calcula o que o sistema produz de verdade, inclusive quando o acaso é manipulado para parecer justo. H4 é dono da máquina de simulação (planilha, Machinations, simulador em C com passo fixo); C4 diz quantas amostras bastam e como ler o resultado. J3 decide os números do balanceamento; M2 desenha o estudo com pessoas; V7 lê as métricas da loja e da retenção; K2 usa distribuições como parâmetro de gerador; J4 cuida de gacha e preço. Em todos esses casos a derivação estatística (tamanho de amostra, intervalo de confiança, teste) é deste nó, e os vizinhos a aplicam.

Domínio, na prática, quer dizer: diante de uma mecânica nova de dados ou cartas (do RPG de mesa do dono do plano ou de um jogo digital), escrever a distribuição completa à mão ou numa ferramenta como AnyDice, perceber quando a conta não fecha em forma simples e trocar por simulação com número de execuções justificado, implementar o sorteio em C sem viés, e confrontar a previsão com dados de playtest dizendo quanto da diferença é ruído e quanto é defeito. Valores de ferramentas e sistemas de rating citados abaixo valem na data da conferência, 06/12/2026.

## Tópicos

### Unidade 1: Probabilidade discreta sobre dados e cartas

- **Contar resultados equiprováveis, não resultados visíveis.** Dois lançamentos de moeda têm quatro resultados (HH, HT, TH, TT), não três, e "um de cada" é o dobro de provável. Em 2d6 há 36 combinações ordenadas, e contar um par ordenado duas vezes (1+2 e 2+1) ou esquecer dele é o erro mais comum. O 7 sai em 6 de 36 jogadas, por isso o ladrão de Catan se move em média uma vez a cada seis turnos. [F1, F4]
- **Regra da soma só para eventos mutuamente exclusivos.** "Paus ou ás" em 52 cartas tem 16 casos favoráveis, não 17, porque o ás de paus está nos dois conjuntos; "pelo menos um 10 em 2d10" tem 19 casos em 100 (9 + 9 + 1). Somar probabilidades independentes (50% + 50% para dois lançamentos) é o erro que Schreiber aponta como o mais perigoso. [F1, F4]
- **Regra do produto e cadeia de testes.** Eventos independentes em sequência multiplicam: tirar 5 ou mais em cada um de 3d6 dá 1/27; o "Roll Six Times" (d10 seis vezes, cada turno exige superar o número do turno) dá 9/10 × 8/10 × ... × 4/10, cerca de 6%. Cinco testes de d6 com limiar crescente passam em cerca de 1,5%. Uma cadeia de testes moderados vira um evento raro, e o designer precisa ver isso antes do playtest. [F1, F4]
- **Complemento como atalho.** A chance de pelo menos um 6 em 6d6 é 1 − (5/6)^6, cerca de 67%; a de pelo menos um ás nas duas primeiras cartas é 1 − (48/52 × 47/51), cerca de 14,9%. A soma das chances de todos os resultados tem de dar 100%, e isso serve de verificação de qualquer tabela. [F1, F4]
- **Probabilidade condicional e informação revelada.** Cartas reveladas mudam a probabilidade, cartas não reveladas não: se 51 cartas foram vistas sem a dama de paus, a última é certa; se não foram vistas, continua 1/52. Monty Hall (trocar sobe de 1/3 para 2/3) e o problema dos irmãos (1/3; 13/27 com "menina nascida numa terça") são os exercícios que mostram que a condição muda o espaço amostral. [F1]
- **Condicional, probabilidade total e Bayes como unidade de curso.** Os cursos de engenharia que o mapa cita dedicam várias aulas seguidas a espaço amostral, condicional, probabilidade total, independência e regra de Bayes antes de chegar a variável aleatória (Utah CS 3130, quatro aulas); o MIT 18.05 abre com contagem e faz o mesmo caminho. Para o designer, Bayes é a ferramenta para responder "dado que o jogador viu X, qual a chance de Y". [F5, F6]
- **Chances escritas como X:Y.** 2:5 quer dizer 2 vitórias para 5 derrotas, portanto 2/7, e não 2/5; o 7 em 2d6 é 6:30, ou 1:5. Um pagamento "3:1" de aposta é outra coisa: devolve a aposta mais 3. Converter entre as notações é necessário para ler jogo de cassino e regra de RPG antigo. [F4]

### Unidade 2: Variável aleatória, esperança, variância e a forma da distribuição

- **Valor esperado como soma ponderada.** O d6 tem média 3,5, que não é um resultado possível; um dado com faces 1, 1, 1, 2, 2, 3 tem média 5/3. Em casos não uniformes, multiplica-se cada resultado pela sua chance e soma-se. Linearidade: 2d6 tem média 7 sem precisar listar as 36 jogadas. [F1, F4]
- **Mesma média, jogo diferente.** Um jogador ganha 7 pontos fixos por turno, o outro rola 2d6: médias iguais, mas se a vitória é "primeiro a chegar a 8", o que rola vence 721, empata 540 e perde 35 das 1296 combinações de dois turnos. Condição de vitória com corte duro torna a variância decisiva, e é por isso que C4 não para na média. [F4]
- **Vantagem da casa e retorno ao jogador (RTP).** Na field bet do craps, somar Ways × Value sobre os 36 resultados dá 34/36, retorno de 94,4% e vantagem de 5,55%; pagar triplo no 12 corta a vantagem para 1/36 (2,78%). O jogo de 2d6 de Schreiber perde US$ 2 a cada 36 jogadas, 1/18 por jogada. O mesmo cálculo serve para qualquer aposta dentro de um jogo. [F1, F4]
- **Número de dados controla a variância.** 1d6+4 e 5d2 têm o mesmo intervalo (5 a 10) e a mesma média (7,5), mas 5d2 se concentra em 7 e 8. Comparando 2d6, 3d4, 4d3 e 6d2, mais dados com menos faces estreitam a distribuição. Somar muitos dados aproxima a normal; Box-Muller é o atalho quando se quer a normal diretamente. [F1, F11]
- **Deslocamento e escala.** Uma constante (2d6+1, 2d6−3 com piso em 0) move a distribuição sem mudar a forma. Para cobrir um intervalo de X a Y com N dados, rola-se N dados de 0 a (Y−X)/N e soma-se X. Escolher primeiro intervalo, depois variância, depois assimetria é o roteiro de projeto da Red Blob. [F11]
- **Assimetria por máximo, mínimo, descarte e reroll.** O maior de duas rolagens puxa a distribuição para cima; 3 dados descartando o menor puxa mais; o menor de duas inverte, com rajadas ocasionais de valores altos. O crítico como segunda rolagem somada com chance X% cria uma cauda direita. A recomendação da fonte é assimetria para cima em atributos e mínimo ou crítico em dano. [F11]
- **Distribuição arbitrária por tabela de pesos.** Qualquer histograma desejado vira uma tabela (peso, valor) percorrida pelos pesos acumulados; para tabela grande, busca binária, lookup ou o alias method. Guardar a tabela em CSV ou JSON deixa o designer iterar sem recompilar, o que casa com o design orientado a dados do dono do plano. [F11]
- **Desvio padrão e covariância como vocabulário formal.** Os cursos tratam variância de variáveis discretas e contínuas, distribuição conjunta, covariância e correlação, e normal bivariada (MIT 18.05 aulas 5a a 7; Utah CS 3130 com Dekking et al., caps. 7, 9 e 10). Para o designer, a correlação entre dois atributos rolados ou entre duas métricas de playtest é o ponto em que "independente" deixa de valer. [F5, F6]
- **Distribuições nomeadas que aparecem em jogo.** Binomial (quantos sucessos em N testes independentes, como ao contar sucessos num dice pool) e geométrica (quantas tentativas até o primeiro sucesso, como um drop) abrem a parte de variáveis discretas em Utah; a normal fecha a parte contínua. O DigiPen MAT 105 do curso de design pede binomial e normal sem cálculo. [F5, F23]

### Unidade 3: Cartas, eventos dependentes e o baralho

- **Sem reposição: cada carta muda o baralho.** Baralho, saco de peças e urna são mecanicamente o mesmo objeto. O par a partir de uma carta em 52 sai com 3/51 (1/17); com dois coringas (54 cartas) é preciso separar o caso "primeira carta é coringa" e chega-se a 79/1431, cerca de 5,5%. [F1]
- **Árvore de caminhos para informação parcial.** A chance de pelo menos um ás em duas cartas pode ser tirada somando o caminho "ás na primeira" (4/52) com "não ás, depois ás" (48/52 × 4/51), e dá o mesmo 14,9% do complemento. A versão por caminhos é a que serve no meio de uma mão, quando parte das cartas já foi vista. No jogo Pairs (baralho triangular 1×1 até 10×10, 55 cartas), comprar com 9 e 10 na mão dá 17/53, cerca de 32%. [F4]
- **Hipergeométrica para mãos e compras.** A chance de exatamente k terrenos numa mão inicial de 7 cartas de um deck de 60 com n terrenos é hipergeométrica; somar de 2 a 4 terrenos e maximizar em n dá 25,4 terrenos. Estimativas por proporção (3/7 da mão; 5/11 e 5/12 das cartas vistas até o turno 5) dão 25,7, 27,2 e 25, e a média de 26,1 bate com o número que os jogadores usam. [F14]
- **A pergunta errada dá número absurdo.** Garantir pelo menos dois terrenos em toda mão inicial exige 55 terrenos em 60 cartas, o que ignora o excesso de terrenos. Merriam usa o caso para mostrar que a primeira decisão é qual probabilidade otimizar, não qual fórmula aplicar. [F14]
- **Quando a hipergeométrica não basta.** Mulligan, várias cores de terreno e "conjurar na curva" tornam a conta fechada impraticável; a resposta usada por Karsten é Monte Carlo. A adaptação de teryror à regra London Mulligan rodou um milhão de jogos por combinação de terrenos, 5 milhões de mãos por estratégia e chegou a resultados "bem próximos" dos analíticos de Karsten, além de testar estratégias de mulligan explícitas. [F15]
- **Embaralhar é um algoritmo com prova de uniformidade.** O Fisher-Yates troca a posição i com uma posição sorteada entre as ainda não fixadas; sortear em todo o array a cada passo gera n^n sequências para n! permutações (27 para 6 com três cartas), e algumas ordens ficam mais prováveis. Sortear estritamente abaixo de i vira o algoritmo de Sattolo, em que nenhuma carta fica na posição original. Ordenar com comparador aleatório dá resultado não uniforme e pode travar. [F17, F2]

### Unidade 4: Processos sem fim definido e cadeias de Markov

- **Somas infinitas e distribuição geométrica.** A carta IMF Lottery de Chron X sai de jogo com 10% por turno e rende 5 a mais a cada turno; o resultado esperado é 45 recursos (10 turnos em média), achado por recursão (uma equação que refere a si mesma) ou por simulação, e ligado à distribuição geométrica. O livro *Game Balance* dedica um capítulo a "probabilidades infinitas". [F1, F2, F3]
- **Rerolagem até parar, com fórmula fechada.** Em Tunnels & Trolls, atributo é 3d6 e trinca rola de novo e soma, até não sair trinca; o valor esperado é 54/5 = 10,8 (contra 10,5 sem a regra), e no teste de 2d6 com dupla é 42/5 = 8,4. A fórmula geral para n dados de s faces é n(s+1)/2 dividido por 1 − s^(1−n): a regra mexe pouco na média, salvo com dois dados pequenos, mas cria uma cauda pequena de valores muito altos. [F8]
- **Explosão e profundidade.** Dados que explodem (rolam de novo no máximo) são uma soma infinita; ferramentas de cálculo exato cortam a recursão numa profundidade máxima, e o AnyDice devolve um dado vazio com aviso quando a profundidade de função é excedida, com opção de aumentá-la ao custo de memória. A pessoa precisa saber quanta massa de probabilidade o corte joga fora. [F9, F10]
- **Cadeia de Markov para jogo sem memória.** Escadas e Serpentes depende só da casa atual, então vira uma matriz de transição; a datagenetics reduziu de 101×101 para 82×82 tirando as casas onde o jogador não para (cabeça de serpente, pé de escada) e multiplicou o vetor inicial pela matriz n vezes para obter a chance de terminar até a jogada n. Blackjack, com memória das cartas, não cabe nesse modelo sem ampliar o estado. [F16]
- **Mesma resposta por dois caminhos.** Um bilhão de partidas simuladas e a cadeia de Markov deram curvas quase idênticas: partida mínima de 7 jogadas (cerca de 2 por mil), moda 20, mediana 29, média de 36,2, máximo simulado de 394, e 97,6% das partidas terminam em até 100 jogadas. A concordância valida o código e o tamanho da simulação ao mesmo tempo. [F16]
- **Mudar o tabuleiro não tem efeito monotônico.** Acrescentar escadas em geral encurta a partida e serpentes alongam, mas não sempre: uma serpente pode devolver o jogador para antes de uma escada longa que ele tinha pulado, e uma escada curta pode fazê-lo pular uma longa. É o tipo de efeito que só a distribuição inteira mostra. [F16]

### Unidade 5: Conta exata ou simulação

- **Enumerar quando o espaço é pequeno.** Para poucos dados, laços aninhados que percorrem todas as combinações dão a resposta exata; para estimar, uma fórmula de planilha como `=FLOOR(RAND()*6)+1` repetida muitas vezes. Schreiber apresenta as duas lado a lado como rotas para a mesma pergunta. [F1]
- **Linguagens de dados como calculadora exata.** No AnyDice, um parâmetro de função tipado como número faz a função rodar uma vez para cada resultado do dado recebido e devolve um novo dado com a distribuição resultante; tipado como sequência, roda para cada sequência que os dados podem produzir. A biblioteca traz `highest N of`, `lowest N of`, `middle N of`, `explode`, `count VALUES in SEQUENCE`, entre outras. [F9, F10]
- **Simulação com alvo de precisão.** Monte Carlo serve quando a conta não fecha (mulligan com regras, várias cores de terreno), mas resultado raro exige muitas iterações para aparecer na proporção certa, e há experimentos que não se repetem. A pessoa precisa saber dizer quantas execuções bastam para a pergunta e comparar a simulação com um caso que tem resposta exata. [F16, F15]
- **Quantas execuções bastam, em fórmula.** O erro de Monte Carlo cai com a raiz do número de amostras: quadruplicar as amostras corta o erro pela metade. Para estimar uma média com erro máximo ε e confiança dada por z, n ≥ s²z²/ε², com s² estimado numa rodada preliminar pequena; quando todo resultado está entre a e b, há uma cota sem variância, n ≥ 2(b−a)² ln(2/(1−δ/100))/ε², com ε definido como o dobro da diferença máxima admitida. Aplicando a primeira a uma proporção (s² = p(1−p) ≤ 0,25): para ±1 ponto percentual a 95% (z = 1,96), n ≥ 0,25 × 3,84 / 0,0001 = 9.604 execuções; para ±0,1 ponto, cerca de 960 mil. É a conta que justifica o milhão de jogos de F15 e o bilhão de F16. [F34]
- **Cálculo exato de dice pool por programação dinâmica.** Calculadoras gerais enumeram todas as sequências ordenadas dos dados, o que explode com o tamanho do pool; o artigo de Liu (AIIDE 2022) propõe um algoritmo de programação dinâmica que percorre os resultados possíveis "na vertical" (resultado por resultado, contando quantos dados caíram em cada um) em vez de dado por dado, ideia creditada ao `dice_roll.py` de Ilmari Karonen. A biblioteca Icepool, em Python puro com frações exatas, resolve manter os maiores, conjuntos e sequências e mecânicas do tipo RISK, além de suporte limitado a baralho (sem reposição), e cita Troll e AnyDice como antecessores. Para um RPG com pool de dados, é a rota quando o AnyDice estoura a profundidade ou o tempo. [F35]
- **Simulação também testa o gerador.** O teste de Monte Carlo que Schreiber descreve é plotar milhares de pares de coordenadas gerados e procurar treliça ou aglomerado; o teste qui-quadrado de aderência (Unidade 8) é a versão numérica. [F2, F20]
- **Contas de jogo grande ficam parciais.** A tabela de estratégia básica do blackjack tem cerca de 300 nós e cresce muito com contagem de cartas; uma estratégia perfeita de Catan "pareceria uma enciclopédia". Em jogo de autor, o método é isolar segmentos (o teste, a mão inicial, o combate) e calcular cada um, sabendo o que ficou fora. [F4]

### Unidade 6: Aleatoriedade no computador

- **Número pseudoaleatório é determinístico.** Um PRNG produz uma sequência fixada pela semente; semear com os milissegundos do relógio deixa só cerca de mil embaralhamentos possíveis. Para baralho, o estado do gerador limita o que pode sair: chegar às 52! ordens exige pelo menos 226 bits de estado, e um gerador de 32 bits alcança uma fração ínfima delas. [F2, F17]
- **Viés do módulo.** `rand() % n` favorece os primeiros resultados: 2^32 dividido por 52 deixa resto 48, então 48 cartas têm uma chance a mais que as outras 4; em intervalos acima de 2^31 com gerador de 32 bits, o viés chega a 50%: alguns números saem com metade da frequência de outros. Usar 0 a 99 para obter 0 a 15 deixa 0 a 3 cerca de 17% mais frequentes. Multiplicação em ponto flutuante tem o mesmo viés. [F12, F17]
- **Sorteio em intervalo sem viés, e rápido.** O'Neill compara módulo, multiplicação em ponto flutuante e inteira (enviesados) com rejeição por divisão, módulo debiased (OpenBSD, Java), bitmask com rejeição (Apple) e a multiplicação de Lemire com rejeição barata. A recomendação é Lemire com as otimizações de limiar; trocar o método de intervalo cortou cerca de 66% do tempo do benchmark, mais do que trocar de gerador (cerca de 45%). Em C, é uma função pequena que a engine do dono do plano deve ter uma vez só. [F12]
- **Tabela de pesos em tempo constante: alias method de Vose.** Para sortear de uma distribuição discreta arbitrária (tabela de drop, tabela de encontros), a roleta com pesos acumulados custa Θ(n) para montar e Θ(log n) por sorteio com busca binária; o alias method reorganiza as probabilidades em n colunas de mesma altura com no máximo dois resultados cada, e cada sorteio vira um dado justo mais uma moeda viciada, Θ(1). A versão de Vose monta as tabelas em Θ(n) com duas listas (pequenos e grandes). Em ponto flutuante IEEE-754 a versão original falha: valores que deveriam ser 1 ficam um pouco abaixo e caem na lista errada; a correção é parar quando qualquer lista esvaziar, pôr 1 nas sobras e atualizar com p_g := (p_g + p_l) − 1. É a estrutura que a engine deve usar para tabelas grandes lidas de dados. [F36]
- **Sincronia e save.** Clientes de rede com estados de PRNG separados divergem, e checksum expõe a diferença; "salvar em qualquer lugar" permite rerolar recarregando, e salvar a semente torna o inimigo previsível. São consequências probabilísticas de onde o estado do gerador mora; a arquitetura de rede é de G2 e o save de D6. [F2]

### Unidade 7: Acaso manipulado e o que ele produz

- **O que o jogador espera não é o que o número diz.** No Civilization Revolution, unidades em vantagem de 3 para 1 que perdiam 25% das vezes eram vistas como injustas; jogadores aceitavam perder às vezes em 2:1, mas esperavam ganhar em 20:10, mesma razão. Schreiber cita a palestra: com 75 a 80% exibidos, jogadores esperavam cerca de 95%. A decisão de como reagir é de I1; aqui entra calcular o efeito de cada correção. [F22, F2]
- **Chance que cresce até acontecer.** Meier passou a considerar resultados de batalhas anteriores; Pardo, no WoW, aumentava a chance de item de missão a cada morte de inimigo até o item cair e então zerava, porque jogadores culpavam o acaso nas sequências ruins. Esse tipo de mecanismo tem a média e a cauda calculáveis (número máximo de tentativas, distribuição do intervalo entre sucessos), e a pessoa em Domínio precisa calcular ambas para manter a taxa anunciada. [F22]
- **Pseudo-random distribution (PRD) de Warcraft III e Dota 2.** Na N-ésima tentativa desde o último acerto a chance é P(N) = C × N, e C é escolhido para que a taxa de longo prazo seja a nominal; não há forma fechada conhecida para C, que se acha por iteração. No Bash (nominal 25%), C ≈ 0,0847: cerca de 8,5% no primeiro golpe, 17% no segundo, 25,5% no terceiro, e acerto garantido por volta do 12º (1/C). A distribuição reduz tanto sequências de acertos quanto longos jejuns. A fonte afirma que o motor do Warcraft III codifica valores de C errados para chances altas. Conferência própria por bisseção sobre E[N] = 1/p reproduz C ≈ 0,0847 e teto de 12 tentativas para 25%, e dá C ≈ 0,0557 (teto 18) para 20% e C ≈ 0,302 (teto 4) para 50%. [F31]
- **Limite da PRD linear e uma variante.** Skarupke observa que a PRD linear quebra perto de 60 a 70%: um alvo de 70% exige 100% na segunda tentativa, o que torna o resultado previsível, e a Blizzard teria compensado baixando os valores digitados (70% no editor dando cerca de 60%). A variante dele multiplica a chance de falha por uma constante a cada falha (tabela de 99 entradas): para um drop de 50%, a primeira tentativa fica em 35,5% e dez falhas seguidas passam a menos de 1 em 10 bilhões. Para escolher entre vários itens, propõe pôr cada item numa reta e avançá-lo por distância aleatória escalada pelo peso (min-heap, O(log n) por sorteio); em um milhão de sorteios de um item com frequência 3/10, o maior intervalo entre aparições caiu de 36 (aleatório puro) para 14, e sequências de quatro iguais de 4.087 para 769, com as frequências de longo prazo preservadas. Código em C++. [F32]
- **Pity de gacha como distribuição.** No Genshin Impact, a partir do soft pity a chance sobe "base × 10" a cada tiro (soft pity no 74º tiro para personagem 5★, 63º para arma, 9º para 4★), com garantia no fim. O modelo estatístico da comunidade, ajustado a dados de tiros coletados, dá os percentis de tiros necessários: personagem em destaque (C0) com mediana 80, 95º percentil 158, 99º 161; arma em destaque (R1) 99, 199 e 204. A taxa nominal, a taxa efetiva com pity e os percentis são três números diferentes, e calcular os três é deste nó; o desenho e a divulgação são de J4. [F33]
- **Exibir uma chance e rolar outra.** Schreiber descreve exibir 75% e rolar como 95%, com falhas cada vez menos prováveis após cada falha, e um comentarista mostra um script que ajusta a chance por jogada depois de vitórias e derrotas preservando a média de longo prazo. Saber verificar, por conta ou simulação, que a média preservada é de fato a anunciada é a parte deste nó; a decisão ética de esconder é de I1. [F2]
- **Sequências longas acontecem numa base grande.** Um drop de 1/10 falhar quatro vezes seguidas é 1 em 10 mil, o que é quase certo entre 50 mil jogadores ativos; seis caras iguais no início ocorrem em 1 a cada 32 partidas, ou cerca de 100 mil jogadores numa base de 3,2 milhões. O cálculo responde ao "o gerador está quebrado" antes de mexer no gerador. [F1, F2]
- **Falácia do apostador, mão quente e regressão à média.** Pessoas que inventam sequências "aleatórias" de moeda trocam de lado cerca de 60% das vezes; acrescentar eventos aleatórios não corrige um atraso aleatório anterior, por isso os melhores jogos puramente de sorte são curtos. A mão quente aparece como mecânica (NBA Jam "on fire"). [F2, F4]
- **Sorte e habilidade como alavancas numéricas.** Schreiber lista três alavancas: transformar decisão em evento aleatório, mudar o intervalo (1d6 para 1d20) e mudar o impacto do resultado; a lei dos grandes números diz que, com poucos eventos aleatórios por partida, o resultado fica menos parelho. O *Game Balance* tem capítulos próprios sobre gerir sorte e habilidade, sobre intuição humana e sobre números pseudoaleatórios. [F2, F3]

### Unidade 8: Estatística com dado de playtest e de partidas

- **Descritiva antes de inferência.** O curso de análise de dados para jogos da WPI (IMGD 2905) segue fundamentos, apresentação de dados, estatística descritiva, probabilidade, inferência e regressão linear simples, com projetos sobre dados de PUBG, Hearthstone e de uma ferramenta de labirinto, feitos em planilha e Python. O USC CTIN 110 é uma disciplina inteira de estatística para pesquisa com usuário e avaliação de projetos interativos. [F7, F24]
- **Lei dos grandes números e teorema central do limite.** São o motivo de a média de muitas partidas estabilizar e de a soma de muitos dados parecer normal; o MIT 18.05 os junta a histogramas numa mesma aula, antes de passar a estatística. [F6, F11]
- **Intervalo de confiança para uma proporção.** Taxa de vitória, de conclusão ou de morte num trecho é proporção. O intervalo de Wald (p̂ ± z√(p̂(1−p̂)/n)) pode dar limite negativo e é considerado inferior; o de Wilson não tem esse defeito e funciona bem em quase todas as combinações de n e p; com amostra muito pequena usa-se o exato binomial. Exemplo do NIST: 4 em 20 dá p̂ = 0,20 e intervalo de 90% de 0,071 a 0,400, largura típica de um playtest pequeno. [F21]
- **Teste de hipótese e de aderência.** Os cursos cobrem rejeição, z e t, qui-quadrado e ANOVA (MIT 18.05 aulas 17 a 19; Utah CS 3130, Dekking caps. 25 a 28). O qui-quadrado de aderência compara contagens observadas e esperadas por faixa, com graus de liberdade k − c (faixas não vazias menos parâmetros estimados mais 1), e é sensível à forma como os dados são agrupados; é o teste para dizer se um dado físico, um gerador ou uma tabela de drop se comporta como o especificado. [F6, F5, F20]
- **Fixar o tamanho da amostra antes e não espiar.** Num teste A/B sem efeito real, testando após cada observação e parando quando der significativo a 5% ou ao chegar a 150 observações (o pior caso, segundo a fonte), gerou-se 26,1% de falsos positivos; para manter 5% real com uma espiada é preciso exigir 2,9%, e com dez espiadas 1,0%. A regra de bolso para o tamanho é n = 16σ²/δ², com σ² = p(1−p) para proporção; alternativas são desenho sequencial com pontos de checagem fixados e desenho bayesiano. [F13]
- **Bayes e bootstrap como ferramentas de inferência.** O MIT 18.05 dedica seis aulas a atualização bayesiana (priores discretos, chances, priores contínuos, beta e priores conjugados) e uma comparação com NHST, além de intervalos de confiança por bootstrap; Utah lista simulação e bootstrap entre os métodos computacionais. Para dados de playtest pequenos, a atualização bayesiana de uma taxa com prior beta é a forma natural de juntar o que se esperava com o que se viu. [F6, F5]
- **Comparar previsão e dado.** O roteiro de Schreiber termina em "comparar o real com o esperado"; Ernest acrescenta que playtest tem poucas repetições e muitos eventos raros, então a análise diz se a "catástrofe de dados" do último teste foi acaso ou defeito. A ferramenta para isso é o intervalo ou o teste acima, não a impressão da mesa. [F1, F4]
- **Ordenar por avaliação com o limite inferior de Wilson.** Para ranquear fases, itens ou mods por votos positivos e negativos, a diferença (positivos − negativos) põe 5.500/4.500 (55%) acima de 600/400 (60%), e a média põe 2/0 (100%) acima de 100/1 (99%). A correção de Miller é ordenar pelo limite inferior do intervalo de Wilson a 95% (z = 1,96): (p̂ + z²/2n − z√((p̂(1−p̂) + z²/4n)/n)) / (1 + z²/n), que pune amostra pequena sem descartá-la. É a mesma fórmula da Unidade 8 aplicada a um painel de jogo. [F37, F21]

### Unidade 9: Modelos probabilísticos de habilidade

- **Elo como modelo de desempenho normal.** O Elo trata o desempenho de cada jogador como sorteado de uma curva normal; no exemplo do xadrez, desvio de 200 para os dois lados, e 200 pontos de diferença dão cerca de 75% de vitória ao mais forte. O fator K escala a atualização (24 no exemplo, 32 para novatos, cerca de 10 para grandes mestres), e novatos passam por rating provisório nas primeiras 20 partidas. [F18]
- **TrueSkill: média e incerteza.** Cada jogador tem média μ e desvio σ, o que troca o K fixo por um dinâmico; a ordenação usa a estimativa conservadora μ − 3σ. σ encolhe pouco em resultado esperado e mais em zebra; β é a distância de habilidade que dá cerca de 80% de vitória (pequeno para Go, grande para Uno); o empate é modelado por uma margem. O objetivo declarado é estimativa razoável em 5 a 10 partidas; é o sistema padrão do Xbox Live. [F18]
- **Parâmetros padrão e partidas necessárias.** A implementação aberta `trueskill` em Python usa μ = 25, σ = 25/3 (8,333), β = σ/2 (4,167), τ = σ/100 (0,0833) e probabilidade de empate 0,1; para placar recomenda ordenar pela "exposição", que começa em 0 e converge para a média (o μ − 3σ de F18). O número aproximado de partidas para estabilizar depende do formato: 12 em duelo livre de 2 jogadores, 5 em livre de 4, 46 em 4 contra 4 e 91 em 8 contra 8. Times grandes diluem a informação de cada partida sobre cada jogador, o que pesa na escolha do sistema para um jogo cooperativo ou de equipe. [F38]
- **Glicko: desvio que cresce com a ausência.** O rating deviation é um desvio padrão (350 para jogador sem rating), o intervalo de 95% é rating ± 1,96 RD, e o RD cresce com o tempo sem jogar por √(RD₀² + c²t) até 350, com c ≈ 34,6 calibrado para que um RD de 50 volte a 350 em 100 períodos. O Glicko-2 acrescenta a volatilidade σ (0,06 inicial) controlada por τ. Usado em Dota 2, Counter-Strike 2, Lichess e outros. O desenho da fila de matchmaking em si é de G2. [F19]

## Como aparece na prática

- Settlers of Catan, ladrão no 7 → a probabilidade de um resultado de 2d6 vira ritmo de jogo (uma vez a cada seis turnos em média). [F4]
- Craps, field bet → Ways × Value somados sobre 36 resultados dão RTP e vantagem da casa; mudar um único pagamento corta a vantagem pela metade. [F4]
- Magic: The Gathering, número de terrenos → hipergeométrica dá 25 a 26 terrenos em 60 cartas; mulligan e cores exigem Monte Carlo com milhões de mãos. [F14, F15]
- Tunnels & Trolls, rerolagem de trincas → soma infinita com fórmula fechada, efeito de 0,3 na média e cauda longa. [F8]
- Escadas e Serpentes → cadeia de Markov e um bilhão de simulações concordam; mediana 29, média 36,2. [F16]
- Civilization Revolution e World of Warcraft → odds exibidas ajustadas pela história recente; chance de drop crescente até o item cair. [F22]
- Chron X, IMF Lottery → valor esperado de um processo que pode durar para sempre, por recursão. [F1, F2]
- Xbox Live, Dota 2, Lichess → TrueSkill e Glicko como modelos de habilidade com incerteza explícita. [F18, F19]
- Benchmark de O'Neill → o método de sorteio em intervalo pesa mais no tempo do que o gerador escolhido. [F12]
- Dota 2, Bash → PRD com C ≈ 0,0847 para 25% nominal; 8,5% no primeiro golpe e garantia por volta do 12º. [F31]
- Genshin Impact, banner de personagem → soft pity no 74º tiro; mediana de 80 e 99º percentil de 161 tiros para o personagem em destaque. [F33]
- TrueSkill em equipes → 12 partidas para estabilizar em duelo, 91 em 8 contra 8. [F38]

## Armadilhas e erros comuns

- Somar probabilidades de eventos independentes em vez de multiplicar, ou contar duas vezes o caso que está nos dois conjuntos ("paus ou ás"). [F1, F4]
- Tratar dado como carta (falácia do apostador) ou carta como dado (esquecer que o baralho muda). [F4, F1]
- Comparar duas mecânicas só pela média quando a condição de vitória tem corte duro. [F4]
- `rand() % n` e embaralhamento ingênuo ou por comparador aleatório; semente do relógio em milissegundos. [F12, F17, F2]
- Gerador com estado menor que o necessário para o espaço de permutações do baralho. [F17]
- Fazer a pergunta errada à fórmula (55 terrenos para "garantir" duas na mão). [F14]
- Simular pouco para eventos raros e não conferir a simulação contra um caso exato. [F16]
- Cortar a recursão de explosão ou de rerolagem sem saber quanta probabilidade foi jogada fora. [F9]
- Espiar o resultado de um teste e parar quando "deu significativo" (26,1% de falsos positivos no exemplo). [F13]
- Usar o intervalo de Wald em amostra pequena e obter limites impossíveis; ler 4 em 20 como "20%" sem o intervalo de 7% a 40%. [F21]
- Agrupar os dados do qui-quadrado de qualquer jeito: o resultado depende das faixas. [F20]
- Achar que o gerador está quebrado por causa de uma sequência que, numa base de jogadores grande, é esperada. [F1, F2]
- Usar PRD linear com chance nominal alta (acima de 60 a 70%) e obter resultado previsível ou taxa real abaixo da anunciada. [F32, F31]
- Escolher o número de execuções de uma simulação "no olho" em vez de n ≥ s²z²/ε². [F34]
- Ranquear por média simples de votos e pôr no topo o item com dois votos. [F37]
- Implementar o alias method de Vose em ponto flutuante sem a correção de estabilidade. [F36]

## Fora do alvo

- Probabilidade contínua com cálculo (densidade, integrais, normal bivariada em profundidade, regressão múltipla): os cursos de engenharia cobrem, mas o uso em design de jogos é discreto; entra só o que serve à leitura de dados.
- Estatística de inferência avançada (ANOVA, testes de covariância, verossimilhança máxima formal): citada nos cursos, mas fora do que balanceamento e playtest pequenos pedem.
- Construção do simulador e da planilha (passo fixo, Machinations, organização de colunas): H4.
- Onde pôr o acaso, como o jogador o percebe e a ética de esconder as odds: I1.
- Ajuste dos números a partir dos resultados: J3. Desenho do estudo com pessoas e questionários: M2. Métricas de loja e retenção: V7.
- Gacha, pity como monetização e divulgação de odds: J4.
- Fila de matchmaking, rede e determinismo entre clientes: G2.
- Teoria dos jogos (matriz de ganhos, equilíbrio, mecânicas intransitivas): aparece no *Game Balance* como capítulo próprio, mas pertence a J3.
- Qualidade estatística de geradores (baterias de teste como TestU01) e escolha do algoritmo de PRNG: fica com a engine (T-ramo) e B2; aqui só a correção do mapeamento para intervalo e do embaralhamento.

## Livros e materiais para fichar

| Obra | Capítulos ou partes | Unidades | Por que esta |
|---|---|---|---|
| Ian Schreiber e Brenda Romero, *Game Balance*, CRC Press, 2021 | Probability and Randomness (Dice); Probability and Dice (Cards); Managing Luck and Skill; Human Intuition; Pseudorandom Numbers; Infinite Probabilites; Statistics; Analytics (títulos do sumário; números de capítulo não conferidos) | 1 a 8 | É o material da árvore e o único texto que junta conta, percepção, gerador e analytics do ponto de vista de quem balanceia. |
| Ian Schreiber, *Game Balance Concepts*, níveis 4 e 5, 2010 (curso aberto em blog) | Level 4 e Level 5 inteiros | 1, 2, 3, 6, 7 | Versão gratuita e anterior do mesmo conteúdo, com exercícios e respostas. |
| Brenda Brathwaite e Ian Schreiber, *Challenges for Game Designers*, 2009 | cap. 5 sobre acaso, caps. 6 a 8 sobre habilidade, estratégia e chance (pela leitura do MIT CMS.608; sumário não aberto) | 1, 7 | Livro-texto do MIT CMS.608 e material da árvore; exercícios não digitais. |
| F. M. Dekking et al., *A Modern Introduction to Probability and Statistics* | caps. 2-5, 7, 9-10, 15-17, 19, 22-28 (pelo cronograma de Utah CS 3130; sumário não aberto) | 1, 2, 8 | Texto usado em Utah CS 3130; cobre do espaço amostral a regressão com foco em compreensão. |
| MIT OCW 18.05, *Introduction to Probability and Statistics*, primavera de 2022 | aulas 1 a 7 (probabilidade), 10 a 16 (Bayes), 17 a 24 (NHST, intervalos, bootstrap) | 1, 2, 8 | Curso aberto completo com material de aula; a única fonte da lista com bloco bayesiano extenso. |
| David M. Levine e David F. Stephan, *Even You Can Learn Statistics and Analytics*, 3ª ed., 2015 | caps. 1-7 e 10 (pelo curso WPI IMGD 2905; sumário não aberto) | 8 | Texto do curso de análise de dados para jogos da WPI, sem cálculo. |
| Torben Mogensen, "Dice-Rolling Mechanisms in RPGs", 2006, e documentação do Troll | sumário não aberto | 2, 4, 5 | Análise de mecanismos de RPG feita por quem escreveu uma linguagem de dados; perto do caminho do dono do plano (RPG de mesa e linguagens próprias). |
| AnyDice, documentação | Functions; Function Library | 4, 5 | Ferramenta de cálculo exato de distribuições de dados. |
| Amit Patel, Red Blob Games, "Probability and Games: Damage Rolls" | página inteira | 2 | Forma da distribuição com código e roteiro de projeto. |
| M. E. O'Neill, "Efficiently Generating a Number in a Range", 2018 | página inteira | 6 | Comparação medida de métodos de sorteio em intervalo, com código em C/C++. |
| Keith Schwarz, "Darts, Dice, and Coins: Sampling from a Discrete Distribution", 2011 | página inteira | 2, 6 | Todos os métodos de sorteio por tabela de pesos com complexidade e a versão estável do alias method. |
| Malte Skarupke, "A New Algorithm for Controlled Randomness", 2019 | página inteira | 7 | Limites da PRD e alternativa medida, com código em C++. |
| Albert Julius Liu, "Icepool: Efficient Computation of Dice Pool Probabilities", AIIDE 2022, pp. 258-265 | artigo inteiro (não aberto; ver Lacunas) | 5 | Algoritmo de cálculo exato de dice pool para quem vai escrever a própria ferramenta. |

## Fontes

F1. Artigo de curso aberto, Ian Schreiber, "Level 4: Probability and Randomness", *Game Balance Concepts*, 28/07/2010. https://gamebalanceconcepts.wordpress.com/2010/07/28/level-4-probability-and-randomness/ — (lida, página inteira por resumo) notação de dados, média, 1d6+4 contra 5d2, soma e produto, complemento, Farkle, aposta de 2d6, sequência de 1/10 entre 50 mil jogadores, cartas dependentes, par com coringas, Monty Hall, problema dos irmãos, roteiro de projeto, IMF Lottery, `=FLOOR(RAND()*6)+1`.

F2. Artigo de curso aberto, Ian Schreiber, "Level 5: Probability and Randomness Gone Horribly Wrong", *Game Balance Concepts*, 04/08/2010. https://gamebalanceconcepts.wordpress.com/2010/08/04/level-5-probability-and-randomness-gone-horribly-wrong/ — (lida, página inteira por resumo) vieses, números da palestra de Meier, 60% de troca, 1 em 32, semente em milissegundos, teste de Monte Carlo do gerador, embaralhamento ingênuo, divergência em rede, save e reload, alavancas de sorte, exibir 75% e rolar 95%, script do comentarista, IMF Lottery resolvida (45).

F3. Página da editora, Routledge, *Game Balance*, Ian Schreiber e Brenda Romero, CRC Press, 2021. https://www.routledge.com/Game-Balance/Schreiber-Romero/p/book/9781498799577 — (lida, só o sumário, sem números de capítulo) títulos dos capítulos de probabilidade, sorte e habilidade, intuição, pseudoaleatório, probabilidades infinitas, estatística, analytics e matrizes de ganho.

F4. Resenha de palestra, "Probability for Game Designers", sobre a aula de James Ernest na Gen Con 2014, publicada no site da Crab Fragment Labs, atualizada em 16/01/2020. https://crabfragmentlabs.com/s/Probability-For-Game-Designers.pdf — (lida, PDF inteiro convertido para texto) moedas, Pairs, Roll Six Times, paus ou ás, 2d10, Catan, ases dependentes por caminhos, 7 fixo contra 2d6 (721/540/35), jogo de US$ 4, field bet, vantagens da casa, falácia do apostador, notação X:Y, blackjack com cerca de 300 nós.

F5. Cronograma de curso, Jeff Phillips, CS 3130/ECE 3530 Engineering Probability and Statistics, University of Utah. https://users.cs.utah.edu/~jeffp/teaching/cs3130.html — (lida, cronograma inteiro; o ano do semestre não aparece no resumo) sequência de aulas e capítulos de Dekking et al. As páginas de Shandian Zhe (primavera de 2025) apareceram na busca com a lista de objetivos (combinatória, independência, condicional, Bayes, simulação, bootstrap), mas foram vistas só pelo resumo da busca.

F6. Calendário de curso, MIT OpenCourseWare 18.05 Introduction to Probability and Statistics, primavera de 2022. https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/pages/calendar/ — (lida, calendário inteiro) ordem das 27 aulas, bloco bayesiano, NHST, bootstrap.

F7. Página de curso, Mark Claypool, IMGD 2905 Data Analysis for Game Development, WPI, período D 2024. https://web.cs.wpi.edu/~imgd2905/d24/index.html — (lida, página inteira; o cronograma semanal fica em outra página, não aberta) tópicos, livro, projetos com PUBG, Mazetool e Hearthstone, ferramentas, pesos.

F8. Artigo, Tommi Brander, "Expected characteristic in Tunnels & Trolls character creation, with generalizations", arXiv 1901.06869. https://ar5iv.labs.arxiv.org/html/1901.06869 — (lida, por resumo da página) 54/5, 42/5, fórmula geral, conclusão sobre o efeito pequeno e a cauda.

F9. Documentação, AnyDice, "Functions". https://anydice.com/docs/functions/ — (lida, página inteira) tipos de parâmetro n, d e s, função chamada por resultado, profundidade máxima de função e o dado vazio.

F10. Documentação, AnyDice, "Function Library". https://anydice.com/docs/function-library/ — (lida, página inteira) as 12 funções embutidas.

F11. Artigo, Amit Patel, "Probability and Games: Damage Rolls", Red Blob Games. https://www.redblobgames.com/articles/probability/damage-rolls.html — (lida, página inteira por resumo) forma por número de dados, deslocamento, assimetria, crítico, tabela de pesos, alias method, roteiro de projeto, dados em CSV ou JSON.

F12. Artigo, M. E. O'Neill, "Efficiently Generating a Number in a Range", PCG blog, 22/07/2018. https://www.pcg-random.org/posts/bounded-rands.html — (lida, página inteira por resumo) viés do módulo com 52, métodos comparados, resultados de benchmark, recomendação.

F13. Artigo, Evan Miller, "How Not To Run an A/B Test", 18/04/2010. https://www.evanmiller.org/how-not-to-run-an-ab-test.html — (lida, página inteira) 26,1% de falsos positivos, limiares por número de espiadas, n = 16σ²/δ², alternativas sequencial e bayesiana.

F14. Artigo, Ross Merriam, "The Role of Math in Magic", StarCityGames, 06/12/2017. https://articles.starcitygames.com/articles/the-role-of-math-in-magic/ — (lida, página inteira) hipergeométrica, 25,4, 55 terrenos, estimativas por proporção.

F15. Texto técnico, teryror, simulações de mão inicial e base de mana adaptadas do código de Frank Karsten, GitHub Gist. https://gist.github.com/teryror/881d60e08480a56043895d3bbb83c374 — (lida, página inteira) tamanhos de simulação, estratégias de mulligan, concordância com os resultados analíticos de Karsten.

F16. Artigo, DataGenetics, análise de Chutes and Ladders, novembro de 2011. http://datagenetics.com/blog/november12011/index.html — (lida, página inteira por resumo) Monte Carlo com um bilhão de partidas, matriz 82×82, mínimo, moda, mediana, média, máximo, efeito não monotônico de escadas e serpentes.

F17. Enciclopédia, Wikipedia, "Fisher–Yates shuffle". https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle — (lida, seções de erros de implementação e viés) n^n contra n!, Sattolo, viés do módulo de 17%, 226 bits para 52!, ordenação com comparador aleatório. Conferida em 06/12/2026.

F18. Artigo, Jeff Moser, "Computing Your Skill", Moserware, 2010. https://www.moserware.com/2010/03/computing-your-skill.html — (lida, por resumo da página) Elo com desvio 200 e 75%, fator K, provisório de 20 partidas, μ e σ, μ − 3σ, β, margem de empate, 5 a 10 partidas, Xbox Live. Os valores padrão 25 e 25/3 não estão na página.

F19. Enciclopédia, Wikipedia, "Glicko rating system". https://en.wikipedia.org/wiki/Glicko_rating_system — (lida, página inteira por resumo) RD, 350, ± 1,96 RD, fórmula do aumento com c ≈ 34,6, volatilidade 0,06 e τ, jogos que usam. Conferida em 06/12/2026.

F20. Manual técnico, NIST/SEMATECH e-Handbook of Statistical Methods, "Chi-Square Goodness-of-Fit Test", seção 1.3.5.15. https://www.itl.nist.gov/div898/handbook/eda/section3/eda35f.htm — (lida, página inteira) estatística, graus de liberdade k − c, dependência das faixas, exemplos.

F21. Manual técnico, NIST/SEMATECH e-Handbook of Statistical Methods, seção 7.2.4.1, intervalos de confiança para proporção. https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm — (lida, página inteira) Wald, Wilson, exato binomial, exemplos de 13% em 200 e 4 em 20.

F22. Reportagem de palestras, Shacknews, "Sid Meier and Rob Pardo on Probability and Player Psychology", GDC 2010. https://www.shacknews.com/article/62807/sid-meier-and-rob-pardo — (lida, página inteira) 3:1 com 25% de derrota, 2:1 contra 20:10, ajuste pelo histórico de batalhas, rest XP, drop de item de missão crescente.

F23. Arquivo do repositório, `pesquisa-curriculos/digipen.md`, item MAT 105 Introductory Probability and Statistics do BA em Game Design. — (lida pela cópia do repositório) probabilidade e estatística sem cálculo: binomial, normal, estimação, testes de hipótese, qui-quadrado.

F24. Arquivo do repositório, `pesquisa-curriculos/usc.md`, item CTIN 110 Statistical Analysis for Games: Storytelling with Numbers. — (lida pela cópia do repositório) curso introdutório de análise estatística para pesquisa com usuário e avaliação de projetos interativos.

F25. Arquivo do repositório, `pesquisa-curriculos/nyu-game-center.md`, item GAMES-UT 242 Math for Game Designers. — (lida pela cópia do repositório) descrição de catálogo; probabilidade como uma das áreas.

F26. Arquivo do repositório, `pesquisa-curriculos/cursos-abertos.md`, MIT CMS.608 (2010). — (lida pela cópia do repositório) sessão 7 sobre chance com o cap. 5 de *Challenges for Game Designers* e sessões 8 e 9 com os caps. 6 a 8.

F27. Torben Mogensen, "Dice-Rolling Mechanisms in RPGs" (2006) e a página do Troll na DIKU, https://hjemmesider.diku.dk/~torbenm/Troll/ — (só citada) a página e a coluna "Roll the Bones #2" recusaram a conexão; o uso do Troll no World of Darkness e a data do ensaio vieram só do resumo da busca.

F28. F. M. Dekking, C. Kraaikamp, H. P. Lopuhaä e L. E. Meester, *A Modern Introduction to Probability and Statistics: Understanding Why and How*. — (só citada, em F5)

F29. David M. Levine e David F. Stephan, *Even You Can Learn Statistics and Analytics*, 3ª ed., Pearson, 2015. — (só citada, em F7)

F30. Frank Karsten, "How Many Lands Do You Need to Consistently Hit Your Land Drops?", 2017. — (só citada, em F15 e na busca; o texto original e o artigo de Karsten sobre Monte Carlo no Hareruya não abriram)

F31. Nota técnica, Diplograph, "The Dota 2 Pseudo-Random Distribution Creates Semi-Consistent Effects", sem autor nem data na página (rodapé 2005–2024). https://diplograph.net/notes/games/randomness/dota-2-prd — (lida, página inteira por resumo) P(n) = c·n, ausência de forma fechada para c, Bash com c ≈ 0,0847 e chances de 8,5%, 17% e 25,5%, garantia no teste 1/c, afirmação sobre valores errados no Warcraft III. Os valores de C para 20% e 50% e os tetos de tentativas no tópico são conferência própria por bisseção, não da fonte.

F32. Artigo, Malte Skarupke, "A New Algorithm for Controlled Randomness", Probably Dance, 28/08/2019. https://probablydance.com/2019/08/28/a-new-algorithm-for-controlled-randomness/ — (lida, página inteira por resumo) quebra da PRD perto de 60 a 70%, compensação da Blizzard (relatada como "reportedly"), variante multiplicativa, algoritmo da reta com min-heap, números de um milhão de sorteios.

F33. Página de comunidade, KQM Theorycrafting Library, "Gacha" (Evidence Vault, General Mechanics). https://library.keqingmains.com/evidence/general-mechanics/gacha — (lida, página inteira por resumo) aumento de "base × 10" por tiro no soft pity, inícios 74, 63 e 9, tabela de percentis de tiros; dados atribuídos a Cgg e Genshin Wishes. A taxa base e o hard pity não estão nesta página.

F34. Enciclopédia, Wikipedia, "Monte Carlo method", seções Integration e Simple Monte Carlo (Determining a sufficiently large n). https://en.wikipedia.org/wiki/Monte_Carlo_method — (lida, primeira metade da página por resumo) quadruplicar amostras divide o erro por dois, n ≥ s²z²/ε², cota para resultados limitados. Conferida em 07/12/2026. O exemplo de 9.604 execuções é conta feita sobre a fórmula.

F35. Repositório, HighDiceRoller (Albert Julius Liu), Icepool, GitHub. https://github.com/HighDiceRoller/icepool — (lido, README por resumo) Python puro com frações exatas, mecânicas resolvidas, suporte limitado a baralho, iteração "vertical" creditada a Ilmari Karonen, citação do artigo AIIDE 2022 (DOI 10.1609/aiide.v18i1.21971), projetos similares (Troll, AnyDice). O artigo em si foi bloqueado pelo site da AAAI.

F36. Artigo, Keith Schwarz, "Darts, Dice, and Coins: Sampling from a Discrete Distribution", atualizado em 29/12/2011. https://www.keithschwarz.com/darts-dice-coins/ — (lida, página inteira por resumo) métodos de sorteio por pesos, tabela de complexidade, alias method de Vose e a correção numérica.

F37. Artigo, Evan Miller, "How Not To Sort By Average Rating", 06/02/2009. https://www.evanmiller.org/how-not-to-sort-by-average-rating.html — (lida, página inteira) os dois contraexemplos, limite inferior de Wilson com z = 1,96, fórmula.

F38. Documentação, `trueskill` (implementação aberta em Python; autor não conferido na leitura). https://trueskill.org/ — (lida, página inteira por resumo) valores padrão de μ, σ, β, τ e empate, exposição para placar, tabela de partidas por formato.

## Sem fonte conferida

- Tabela completa de C da PRD publicada pela wiki de Dota 2 (a fonte aberta traz só o Bash; os demais valores no tópico são conferência própria).
- Taxa base oficial (0,6%), hard pity (90) e taxa média com pity (1,6%) do Genshin Impact: apareceram só em resumos de busca, não na página aberta; o tópico usa apenas o que F33 traz.
- Fórmula de regra de bolso de Karsten para terrenos em função do custo médio de mana: não confirmada em nenhuma página aberta.
- Valores do aim assist oculto de XCOM 2 (limiar de 50%, teto de 95%, ajuste por sequência de erros): só em fóruns, que não entraram.

## Lacunas

- DigiPen MAT 105, USC CTIN 110 e NYU GAMES-UT 242: não achei syllabus semana a semana; ficaram só as descrições de catálogo do repositório. A busca por "Math for Game Designers" com cronograma não trouxe nada da NYU.
- O ensaio de Mogensen e as páginas do Troll (DIKU) recusaram a conexão HTTPS; o PDF do Troll na CORE deu 403. O uso do Troll para comparar mecanismos do novo World of Darkness apareceu só no resumo da busca e não entrou nos tópicos.
- Os artigos de Frank Karsten (Hareruya, em manutenção) e a página da wiki de Dota 2 e da Liquipedia sobre pseudo-random distribution (402 e 403) não abriram; a pergunta do Gaming Stack Exchange também não.
- A página de projeto do TrueSkill na Microsoft Research não trouxe conteúdo técnico; o artigo do Glicko-2 em glicko.net não respondeu.
- O sumário de *Challenges for Game Designers* (O'Reilly) deu 403; o capítulo de chance foi identificado só pela leitura do MIT CMS.608.
- MeasuringU sobre intervalo com cinco usuários deu 403; o tópico de intervalos ficou com o NIST.
- O limite de buscas na web desta sessão foi atingido antes de procurar a pseudo-random distribution por outra rota, os valores padrão do TrueSkill e uma fonte sobre erro de Monte Carlo; esses pontos estão em "Sem fonte conferida".
- O PDF de F4 foi salvo pela ferramenta de leitura na pasta de resultados da sessão e convertido com pdftotext numa pasta temporária fora do repositório; nada ficou no repositório.
- A resenha F4 não traz o nome de quem a escreveu, só o palestrante (James Ernest) e o evento.
- Complemento de 07/12/2026: a PRD, os parâmetros do TrueSkill, o erro de Monte Carlo e o pity de gacha saíram de "Sem fonte conferida" (F31 a F34, F38). Continuaram fechados: a wiki de Dota 2 no Fandom (402) e o Gaming Stack Exchange (ferramenta bloqueada); o ensaio de Mogensen (cópias só no Scribd, sem texto, e Wayback Machine bloqueada); o artigo de Karsten na ChannelFireball (uma cópia em PDF num site de terceiros veio com o texto comprimido e ilegível, e o resumo do Draftsim não traz o método dele); o artigo Icepool no site da AAAI (bloqueado por anti-robô), por isso o tópico da Unidade 5 usa só o README.
- Auditoria por amostra de 07/12/2026 (cerca de dez números de F12, F13 e F16): só um erro, em F12, onde "50% mais prováveis" foi corrigido para "metade da frequência"; em F13 o 26,1% foi precisado como teste a cada observação.
