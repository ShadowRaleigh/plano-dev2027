# J3 Balanceamento

Alvo: Domínio. Precisa antes: J2, C4, I3. Detalhado em 06/12/2026.

## Escopo

J3 trata da decisão sobre cada número que coloca as opções de um jogo em relação justa umas com as outras: quanto custa uma carta, quanto dano faz uma arma, que vantagem tem quem joga primeiro, quando uma classe está forte demais e o que mexer para corrigir. O nó cobre o vocabulário dos tipos de balanceamento (PvP e PvE, simétrico e assimétrico, transitivo, situacional e intransitivo), a curva de custo como ferramenta para comparar objetos diferentes, o valor esperado de efeitos situacionais e os custos ocultos, a solução de mecânicas intransitivas por matriz de payoff, o equilíbrio entre sorte e habilidade para um público, as patologias de jogos com três ou mais jogadores, a leitura de dados de playtest e telemetria para decidir mudanças, e o processo de ajuste: escolher a alavanca, o tamanho do passo, a ordem das correções, a comunicação e o registro do porquê de cada número. Os limiares numéricos de estúdios citados aqui (taxas de vitória, presença, banimento) valem na data da conferência, 06/12/2026, e na data de publicação de cada texto; são políticas de um jogo, não constantes da área.

A fronteira com os vizinhos fica assim. J2 (economia) é dono da estrutura de fluxos: fontes, drenos, conversores, engines e deadlocks, inflação; J3 recebe essa estrutura e decide o preço e a força de cada item dentro dela. J1 (loops, progressão, dificuldade) é dono da curva de dificuldade, do ritmo e da progressão como experiência, inclusive dificuldade adaptativa; J3 fica com a justiça entre opções e entre jogadores. H4 (planilhas e simulação) é dono do instrumento: organização da planilha, Monte Carlo, simulador determinístico em C, busca de combinação dominante; J3 usa o que H4 produz para decidir o valor final, e o truque de multiplicar ou dividir um valor por dois é daqui. C4 é dono da estatística formal (intervalo de confiança, tamanho de amostra); J3 usa as regras aplicadas e sabe quando um número é pequeno demais. I1 é dono da detecção estrutural de estratégia dominante; J3 fica com o ajuste numérico que a elimina. I3 é dono do ciclo de playtest e M2 do desenho de estudo e da instrumentação de telemetria; J3 começa quando o dado já chegou e precisa virar mudança. I5 é dono dos perfis de jogador; aqui eles entram só como público-alvo de uma mistura de sorte e habilidade. D2 e T7 são donos da arquitetura orientada a dados e do formato dos arquivos; J3 só exige que cada número ajustável esteja fora do código.

Domínio pede criar. Na prática, sem modelo pronto, a pessoa precisa conseguir: escolher o recurso central de um jogo seu e construir a curva de custo de um conjunto de pelo menos oito opções, com cada custo e benefício explicitado; precificar efeitos condicionais por valor esperado e reconhecer custos ocultos; resolver uma relação intransitiva para saber a proporção de uso que ela vai produzir; ler taxa de escolha e taxa de vitória sem confundir correlação com causa, com amostra suficiente; decidir qual alavanca mexer, em que ordem e com que tamanho de passo; e registrar cada mudança com contexto e valor antigo e novo, de modo que outra pessoa entenda por que o número é aquele. No caminho do dono do plano, isso significa tabelas de atributos carregadas pela engine própria (uma linha por entidade, uma coluna por atributo, que é o mesmo formato de um array de componentes no ECS), recarregáveis sem recompilar, e um log de eventos de partida escrito em C que alimenta a planilha de balanceamento.

## Tópicos

### Unidade 1: O que é balanceamento e de que tipo é o problema

- **Balanceamento é escolher números.** Todo jogo tem números, mesmo implícitos (em Tag, a velocidade de corrida, a distância e o tamanho da área); balancear é decidir quais usar, e por isso o trabalho existe até em jogos sem interface numérica. [F1]
- **Definição operacional em três camadas.** Jogo desbalanceado é fácil demais, difícil demais ou ótimo só para certos grupos de jogadores; em multijogador competitivo, balanceado também quer dizer que nenhuma estratégia é inerentemente melhor e que nenhum exploit pula o desafio; e um objeto isolado é "balanceado" quando o custo de obtê-lo é proporcional ao efeito, como cartas num CCG ou armas num FPS. [F20]
- **As duas condições de Sirlin.** Um jogo multijogador é balanceado quando um número razoavelmente grande de opções é viável no jogo de alto nível (viable options) e quando jogadores de mesma habilidade têm chances parecidas de vencer, mesmo começando com personagens, raças ou recursos diferentes (fairness). Milhares de golpes que perdem para a mesma tática dominante acrescentam complexidade, não opção. [F8]
- **Fairness vale para a escolha inicial, não para o que se pega no meio da partida.** Num FPS hipotético com oito armas (duas fortes, três medianas, três fracas que contra-atacam as fortes) isso pode estar balanceado; com oito personagens de luta, montados do mesmo jeito, não está, porque o jogador fica preso à escolha antes da partida. [F8]
- **Balanceamento local e global.** A justiça é exigida do jogo inteiro, não de cada situação: dois Zealots ganharem de oito Zerglings em StarCraft é aceitável se Protoss contra Zerg for justo no todo. [F9]
- **Tipos de balanceamento PvP e PvE.** A aula de Cornell separa PvP em fairness, pacing (chance razoável de recuperação) e politics (habilidade pesar mais que alianças), e PvE em desafio adequado, recursos com preço justo e ausência de estratégia dominante; balanceamento não precisa de oponente humano. PvE é mais fácil porque o designer controla os encontros e pode calcular valor esperado; PvP depende da estratégia do adversário e por isso pede playtest e métricas. [F17, F3]
- **Simetria não garante balanceamento, e assimetria é mais difícil, não pior.** Xadrez é quase simétrico, com vantagem do primeiro lance que só aparece em alto nível; jogos assimétricos (StarCraft com três raças, Guilty Gear com mais de 20 personagens muito diferentes) precisam de fairness entre opções iniciais além de opções viáveis em jogo. [F1, F8, F17]
- **Determinismo, informação e solvabilidade mudam o método de análise.** Jogo determinístico de informação perfeita é teoricamente solúvel, e então o balanceamento de Xadrez e Go se julga por intuição de especialista e estatística de torneio; jogo não determinístico pede análise da probabilidade de vitória de cada lance; jogo trivialmente solúvel (jogo da velha) é indesejável porque toda decisão fica óbvia. [F1]
- **Kinds of Balance como capítulo de abertura.** O livro de Schreiber e Romero abre pela tipologia, antes de vocabulário e relações numéricas, e fecha com "Beyond Balance"; no meio, o sumário vai de transitivo e curvas de custo a probabilidade, sorte e habilidade, situacional, progressão, estatística, analytics, metagame e, por último, intransitivo e matriz de payoff. [F7]

### Unidade 2: Mecânicas transitivas e curva de custo

- **Transitivo quer dizer que umas opções são simplesmente melhores e por isso custam mais.** Equipamento de RPG, poderes de BioShock, móveis de The Sims e custo de cartas funcionam assim, quase sempre em torno de um recurso parecido com moeda (Gil, Mana, ADAM) criado para tornar a compra possível. [F2]
- **Custo é qualquer limitação, não só pagamento.** Eficácia reduzida em certas situações, restrição de classe, durabilidade, dano a si mesmo e impedir outra ação são custos; a meta é que custos e benefícios somem o mesmo número. Schreiber prefere manter tudo positivo para trabalhar só com soma. [F2]
- **Quatro palavras para quatro diagnósticos.** Underpowered (já é grátis, só dá para subir benefício), overpowered (nem o custo máximo o torna justo, tem de cortar benefício), overcosted e undercosted (o pacote de benefícios é fixo, mexe-se só no custo); "acima" e "abaixo da curva" descrevem o desequilíbrio sem escolher a alavanca. A escolha de qual lado preservar é do designer. [F2]
- **Forma da curva é decisão de design.** Linear (+1 custo, +1 benefício) é rara; crescente é comum em RPG e evita despejar tudo num atributo; decrescente aparece quando esperar tem custo de oportunidade (Puerto Rico, Catan); custom, com saltos e limiares, cria fases de início, meio e fim de jogo. Nenhuma é certa em si; depende da duração e do ritmo desejados. [F2]
- **Como construir a curva.** Defina a relação custo-benefício, preço os efeitos que fazem uma só coisa, depois combine; efeitos combinados podem valer mais que a soma (bônus múltiplos numa ação), menos (sobreposição, situacional) ou exatamente a soma; custos não monetários se preço isolando uma incógnita e resolvendo por álgebra contra objetos já conhecidos. [F2]
- **O caso Magic 2011.** A engenharia reversa das criaturas dá: custo base 1 por carta, mana incolor 1, primeiro mana colorido 2, segundo 3, salto de custo a partir de 4 ou 5 de mana total conforme a cor, 1 por ponto de poder ou resistência, cerca de 1 por habilidade-chave, e Defender como custo. Com isso, um 1/4 por W3 tem custo 6 e benefício 5 e fica um abaixo da curva, corrigível para W2, 2/4 ou 1/5. O texto estima Deathtouch em 3 no corpo e em 2 na lista do exercício, sem reconciliar. [F2]
- **Escolha entre benefícios custa pelo menos o da melhor opção.** O jogador sempre pega a melhor, então uma carta "escolha A ou B" se precifica pela maior; benefício restrito nunca vira custo, vale sempre um pouco acima de zero. [F2]
- **Na dúvida, erre para o fraco.** Um objeto fraco demais só deixa de ser usado; um forte demais expulsa o conteúdo balanceado e domina o jogo. A mesma regra aparece no aviso de que o barato e poderoso estreita a variedade, enquanto o caro e fraco é só trabalho de designer jogado fora. [F2, F17]
- **Curva nova não tem referência, e mudar a curva é caro.** Em jogo novo há muitas curvas válidas: chuta-se a melhor e testa-se cedo; ajustar o valor de uma mecânica obriga a revisar tudo que a usa. [F2]
- **Power creep.** Em jogo com lançamentos contínuos, o imperfeito deixa objetos acima da curva, os jogadores migram para eles e o conteúdo novo precisa competir com o melhor existente, inflando o poder; inflar de propósito para vender aliena jogadores, e se houver aumento, que seja gradual. A Riot registrou o mesmo efeito em patches cheios de buffs depois do Mundial de 2019 e criou uma salvaguarda que procura nerfs quando mais da metade das mudanças seguidas são buffs. [F2, F13]
- **Exercício de DPS como recurso central.** O exercício de Halo 3 usa dano por segundo (dano × cadência) como recurso e relaciona alcance, precisão e habilidades a ele; o de D&D usa o dano médio de um dado de n faces, (n+1)/2, contra o preço em ouro para derivar a curva de armas. [F2]

### Unidade 3: Balanceamento situacional, custos ocultos e versatilidade

- **Valor que depende do contexto se mede por valor esperado.** Dano em área vale pouco contra um inimigo e muito contra um enxame; cura vale zero com vida cheia. Dobro de dano contra dragões que são 10% dos encontros dá 90% × 1,0 + 10% × 2,0 = 110%, ou seja, +10%, e mesmo isso raramente vale exatamente o dobro na prática. [F3]
- **O recurso central decide a comparação.** No d20 simplificado, a chance de acerto é o recurso central: +1 de BAB e +1 de AC valem 5% cada e empatam no um contra um, mas AC vale mais quando se está em menor número, e em D&D o mestre costuma colocar o grupo em menor número, de modo que AC acaba mais forte. A correção é encarecer AC ou mudar o mix de encontros. [F3]
- **Versatilidade vale na proporção da incerteza.** Se o jogador sabe o que vem, especialista é bom; se não sabe, versátil vale mais. Quanto mais fácil trocar de ferramenta, menos vale a versatilidade do objeto. No exemplo de proteção contra fogo ou gelo (10 de ouro cada), o pacote vale 10 se o elemento é conhecido, 20 se não dá para saber nem trocar, e 15 se dá para trocar num intervalo. [F3]
- **Custos ocultos: afundado e de oportunidade.** O Dragoon de StarCraft exige Cybernetics Core e Gateway, o que sobe o custo efetivo da unidade, amortizado pelo uso esperado; escolher magia de fogo fecha a de gelo. Um objeto que parece forte ou fraco demais costuma ter custo oculto não contado. [F3]
- **Troca sem custo gera retorno decrescente.** O valor de um item novo é o benefício extra sobre o que o jogador já tem, vezes a frequência de uso; as saídas citadas são desconto progressivo, preço como se o jogador não tivesse nada, curva de dinheiro crescente ou colocação no mundo que barateia os seguintes. [F3]
- **Combos e suporte.** O par Lich e Mirror Universe é precificado junto e o custo é dividido pela utilidade relativa; um buff de suporte de ~10% de ataque se precifica contra o valor de um atacante típico menos o custo de oportunidade de levar um atacante. Custos usam o melhor caso, porque o jogador otimiza. [F3]
- **Multiclasse como problema de versatilidade.** O ponto de partida sugerido é o personagem de classe única com cerca de 1,5 vez o poder do multiclasse; um nível 10 de classe única fica perto de um nível 7 ou 8 de duas classes. [F3]
- **"Nenhuma carta boa sozinha" como regra de gênero.** Em deck builders, qualquer carta forte isolada é cara demais ou nichada demais, o poder vem de sinergia e os inimigos acabam exigindo combos; condição de vitória alternativa precisa ter custo comparável à vitória tradicional, e combo infinito não é tratado como defeito, mas como vitória alternativa. [F18]

### Unidade 4: Mecânicas intransitivas e matriz de payoff

- **Intransitivo se resolve por proporção, não por curva.** Em relações tipo pedra-papel-tesoura (unidades de RTS, golpes de luta, armas e veículos de FPS, classes de MMO, metagame de CCG) a solução é a frequência com que cada opção é escolhida, e o designer mexe em custo e disponibilidade para moldar essa mistura. [F5]
- **Método.** Monte a tabela de payoff, escreva o retorno esperado de cada escolha como soma ponderada das probabilidades do oponente, assuma que toda escolha viável tem o mesmo retorno (zero se o jogo é simétrico e de soma zero), use que as probabilidades somam 1 e resolva por substituição ou com MMULT e MINVERSE na planilha. Elimine opções dominadas antes. [F5]
- **Pagar em dobro muda a proporção de outra opção.** Se vitórias de pedra valem dois, a solução vira pedra 1/4, papel 1/2, tesoura 1/4: quem mais aparece é papel, porque tesoura ficou arriscada. Isso explica comportamento observado em playtest que parece irracional. [F5, F1]
- **Custo e vitória parcial entram na matriz.** No RTS com cavaleiros a 50, arqueiros a 75 e voadores a 100, com vitórias que custam parte da vida, a mistura ótima dá 14/37, 10/37 e 13/37. Com três jogadores e pedra valendo dobro, a solução volta para perto de 1:1:1 (3/10, 4/10, 3/10). [F5]
- **Opção nova pode tornar outras irrelevantes.** Dinamite que domina papel devolve o jogo a pedra-papel-tesoura; um "veículo de construção" que bate pedra, perde para papel e empata com tesoura gera infinitas soluções e não deve entrar. Nash em estratégia mista existe mesmo sem equilíbrio em estratégia pura. [F5]
- **Toda opção precisa de resposta até a terceira camada.** Sirlin chama de yomi as camadas de leitura do oponente; o designer garante que cada golpe tem contra e que a situação suporta o contra do contra, senão há um movimento dominante escondido. Escolha às cegas (reação humana de 0,3 a 0,5 s em luta, informação de scouting atrasada em RTS) torna golpes mais fracos viáveis. [F9]
- **Contrapartida de "nada é o melhor".** A aula de Cornell pede não fazer as ações iguais, mas fazer com que nada seja sempre o melhor, separando "diferente" de "pior"; contra IA, a IA precisa ser previsível o bastante para o jogador aprender a lê-la. [F17]

### Unidade 5: Preço de recursos e de ações em combate

- **Subprecificar e sobreprecificar.** Ação barata e poderosa vira o verbo favorito e estreita o jogo (buffs de Might and Magic pelo mesmo mana de um ataque e durando o dia todo; magias de gelo de Dragon Age que estilhaçam no crítico junto com ladinos de crítico automático). Ação cara e fraca nunca é usada (munição Shredder de Mass Effect 2 com o mesmo dano da incendiária, que ainda põe fogo; Raise Dead com perda de atributo no D&D antigo). [F17]
- **O uso do recurso define a dificuldade.** A disponibilidade de munição em Resident Evil e a regra do D&D 3.x de gastar cerca de 20% dos recursos por encontro mostram que preço e oferta de recurso são a alavanca de dificuldade em PvE. [F17]
- **Comparar arquétipos pelos recursos que gastam.** Dano, cura, controle e invocação consomem recursos diferentes; a aula usa Dungelot (troca de dano a cada rodada, cura escassa, um paladino que reduz dano e um vampiro que se cura drenando) para perguntar qual dos dois é melhor e que recursos cada arquétipo envolve. [F17]
- **O sistema de combate como assunto próprio de curso.** DigiPen DES 212 trata economia e combate como os dois sistemas a analisar e simular, com automação e telemetria para depurar e balancear; a ementa de Rubika põe o balanceamento por playtest num bloco de competência do designer; Abertay DES312 junta materiais ortogonais, balanceamento e análise de dados de jogador. [F23, F25, F26]
- **Mudança de um campo entre duzentos.** A sessão de Griesemer sobre Halo 3 trata de uma única mudança, o tempo mínimo entre tiros do sniper de 0,5 para 0,7 s, num multijogador com mais de 1.000 objetos, mais de 40 armas únicas e mais de 200 campos funcionais só no sniper: o ajuste fino é escolher qual campo mexer, e a sessão pergunta por que aquele campo, como foi proposto, testado e avaliado. [F21]

### Unidade 6: Sorte, habilidade e público

- **Quanto mais sorte, mais nivelado o campo.** Sorte deixa jogadores de habilidade diferente jogarem uma boa partida, mantém imprevisibilidade e tira o peso da derrota; o jogador competitivo quer o contrário, e o exemplo do boliche com 20% de chance de vento desviar a bola mostra por quê. [F20]
- **A mistura depende do público.** Crianças pequenas precisam de muita sorte e decisões imediatas; jogos profissionais têm forte componente de habilidade (sem sorte em Xadrez e Go; com sorte dominada pela habilidade em Poker e Magic); jogo de família precisa de partida curta, regra simples, alguma sorte e decisões interessantes para adultos. [F20]
- **Sinais de playtest para sorte e habilidade.** Jogadores entediados indicam sorte demais ou decisões raras; entediados fora do próprio turno indicam falta de interação; confusos indicam decisões demais; um jogador vencendo todos por larga margem indica habilidade demais para a mistura de público, e pede aleatoriedade ou feedback negativo. [F20]
- **Como trocar sorte por decisão.** Toda alteração se reduz a adicionar ou remover aleatoriedade e decisões: automatizar o aleatório ("anda uma casa") ou trocá-lo por escolha ("anda de uma a três"); em jogo de reflexo, a habilidade que passa do limite do jogador vira sorte para ele. [F20]

### Unidade 7: Multijogador: ritmo, política e eliminação

- **Feedback decide o ritmo de recuperação.** Feedback positivo amplia o sucesso inicial, aumenta a distância e encurta o jogo; o negativo equaliza e alonga; demais de um vira bola de neve e abandono, demais do outro vira impasse e vencedor arbitrário. O ajuste do parâmetro (quanto o casco azul de Mario Kart deve doer) exige muito playtest. A forma de fonte e dreno do feedback é de J2; o quanto ele pesa na justiça é daqui. [F17]
- **Kill-the-leader e sandbagging.** Juntar-se contra o líder vira punição exagerada e leva a jogar mal de propósito para ficar em segundo; saídas: dificultar coalizões, esconder o placar, rodadas de pontuação crescente, tornar atacar o líder desfavorável ou dar ao líder feedback para se defender. Usar kill-the-leader para terceirizar o balanceamento aos jogadores é muleta. [F6, F1]
- **Kingmaking.** Exige que o jogador saiba o placar, saiba que não pode vencer e possa afetar os outros; remover qualquer um dos três o evita. Cornell lista as formas (ajuda excessiva, sabotagem, bloqueio) e os controles: jogo mais parecido com corrida, sabotagem cara, menos oportunidade de aliança. Diplomacy tolera porque a negociação é o núcleo. [F6, F17]
- **Turtling e eliminação.** Se lutar enfraquece os dois lados, esperar vence; corrige-se premiando agressão (exércitos por território e cartas só ao atacar em RISK) ou forçando ação. Jogador eliminado e parado é ruim em jogo longo; saídas: ataque caro, condição de vitória que não depende de eliminar, fim de jogo na primeira eliminação, ou um papel para o eliminado. [F6]
- **Checkmate e lame duck.** Situação em que um já venceu antes do fim é tolerável se o resto da partida é justo; Pardo defendeu que a nuke de StarCraft tem fraquezas embutidas (requer ghost, aviso de 10 s). Final longo e sem sentido deve ser evitado: o X-Factor de Marvel vs. Capcom 3 dá impulso a quem está no último personagem. [F9]
- **Leilão como muleta.** Deixar jogadores leiloarem a vantagem de um lado (ouro inicial para os Orcs) é preguiça de design; serve em playtest para achar o valor que depois se fixa no jogo. [F1]
- **Vantagem de posição se mede.** Dados de torneio de Catan mostram leve vantagem do segundo assento em quatro jogadores; Go compensa o primeiro lance com 6,5 ou 7,5 pontos conforme a regra; vale registrar assento ou ordem contra resultado. [F4]

### Unidade 8: Dados de playtest e telemetria para decidir

- **Escolha e vitória são métricas diferentes.** Para classes, facções, cartas ou personagens, acompanhe quantas vezes cada um é escolhido e o quanto se correlaciona com vitória; as duas divergem. Uso alto pode ser desequilíbrio ou só apelo; uso baixo pode ser fraqueza, custo alto, complexidade ou falta de graça, e testadores evitam o que não conhecem. [F4]
- **As duas métricas de Slay the Spire.** A Mega Crit montou um servidor de métricas desde o protótipo e registrava por carta quantas vezes era escolhida quando oferecida, contra o que, em quantos decks vencedores aparecia e o dano médio recebido de cada inimigo; as duas que mais importavam eram taxa de escolha (baixa = carta fora do jogo) e presença em decks vencedores (alta = forte demais). O painel foi de três gráficos para pelo menos noventa, e olhar com uma pergunta definida era regra. [F16]
- **Dado diz o quê, não o porquê nem como se sente.** Dual Wield quase não era escolhida; a mudança para copiar qualquer carta da mão gerou combo infinito e a correção final limitou a cópia a Skills; a Awakened One punia decks de Powers e foi ajustada. Para o que o dado não mostra, um bot de Discord recebia feedback marcado, e um post bem argumentado pesava mais que muitos pedidos de nerf. [F16, F4]
- **Limiares por segmento de habilidade.** O framework da Riot (2019) separa Average (abaixo dos 10% melhores), Skilled (10% melhores sem o topo), Elite (0,1%) e Pro, com nerf acima de 54,5% de vitória em Average quando o banimento está abaixo da média (~7%), caindo para 52,5% a cinco vezes a média; Skilled 54% a 52%; buff abaixo de 49%. Forte em qualquer segmento leva nerf; buff só se fraco em todos. [F12]
- **Quando a amostra é pequena, troque de métrica.** Em Elite a Riot usa banimento (45%) e presença (escolha + banimento) porque taxa de vitória "raramente" tem amostra; no profissional, com no máximo cerca de 200 partidas por patch, usa presença. Depois o Elite foi ampliado para os 0,5% melhores justamente por falta de partidas. [F12, F13, F14]
- **O que fica de fora do número de poder.** A Riot excluiu taxa de escolha (sem correlação significativa com poder), maestria (para não punir quem investiu no campeão) e frustração, que é tratada por pesquisa e feedback, e deixa campeões novos ou retrabalhados fora do framework por cerca de um mês. [F12]
- **Metagame em números para justificar um banimento.** O anúncio de Magic de 18/11/2019 baniu Oko: quase 70% dos decks no Mythic Championship Richmond o usavam, só um dos dez decks mais jogados tinha confronto favorável (pouco acima de 50%) e os decks de Food tinham cerca de 53% de vitória fora do espelho mesmo com o metagame focado em vencê-los; em Legacy, Temur Delver tinha 56,5% e mais de três vezes os 5-0 do segundo deck. [F22]
- **Armadilhas estatísticas aplicadas.** Correlação não é causa (95 de 100 vencedores compraram Factory pode ser causa reversa, terceiro fator ou acaso); amostra pequena engana (o autor testou mãos de Magic em amostra pequena e não viu que o deck tinha só 16 terrenos em 60); outliers saem para estudar o jogo normal e ficam para caçar exploit; média longe da mediana indica assimetria; minerar dados demais gera correlação espúria. [F4]
- **Estratégia dominante pode levar meses para aparecer.** Necropotence quase não foi jogada por meses antes de especialistas descobrirem seu poder; dado de lançamento não fecha a questão. [F4]
- **Teste A/B de balanceamento é injusto.** A recomendação é sortear versões só para o que não é gameplay (anúncio, tela de abertura, arte), porque diferença de balanceamento entre grupos cria injustiça entre jogadores. [F4]
- **Plano de métricas antes do dado.** O exercício pede, para um remake 2.0 de um jogo, a lista de perguntas de balanceamento, a métrica de cada uma, a análise (média, mediana, desvio, correlação) e, para perguntas de sim ou não, como seria um "sim" e um "não" no dado. Prever o resultado antes de olhar ajuda a pegar erro acidental. [F4]
- **Três escolas sobre métricas.** Projetar quase só por métricas (modelo Zynga), rejeitar métricas, ou o meio-termo em que métricas refinam picos locais e a intuição acha os globais; dado também empurra o design para o que é fácil medir. [F4]

### Unidade 9: Processo de ajuste, ordem das correções e registro

- **Ache a causa raiz antes de corrigir.** Desequilíbrios se propagam; pergunte "por quê" repetidamente até a origem, e desconfie de corrigir sintoma (como cartas-contra para um metagame quebrado num jogo impresso que não pode ser corrigido). Remova muletas como leilão e kill-the-leader para expor o desequilíbrio, corrija e só então as recoloque se forem importantes. [F1]
- **Regra do dois.** Se algo parece errado e não se sabe o quê, multiplique ou divida um valor por dois; a mudança drástica mostra como os valores interagem de um jeito que passos pequenos não mostram. [F20]
- **Curativo sobre curativo.** Corrigir uma mecânica ruim empilhando ajustes deixa o problema no jogo; às vezes o certo é remover a mecânica. [F20]
- **Comece forte o que é difícil de balancear.** Seguindo Rob Pardo, um movimento difícil de calibrar começa forte demais, para os jogadores se envolverem com ele e o limite superior ficar visível. [F10]
- **Tier list como instrumento de trabalho.** Agrupe personagens por poder parecido, não em ranking linear; o modelo de cinco níveis (god, top, middle, bottom, garbage) tem metas em ordem: esvaziar o god tier, eliminar o garbage tier e comprimir os níveis até o mais fraco ficar só um pouco atrás do mais forte. O topo define o nível de poder de referência, e Sirlin prefere subir os fracos a derrubar os fortes. [F10]
- **Ordem de prioridade na Riot.** Primeiro os fortes demais, depois os fracos em todos os segmentos, depois os balanceados só para alguns públicos; mudanças individuais de campeão são mais seguras que mudanças sistêmicas, que são difíceis de corrigir depois (a meta de Ardent Censer em 2017). Isso contrasta com a preferência de Sirlin por subir os fracos. [F12, F14]
- **Previsão contra resultado.** A Riot compara a mudança estimada na taxa de vitória com a taxa real depois do patch; é o ciclo que calibra a intuição de quem ajusta. [F13]
- **Espere a adaptação antes de julgar.** Jogadores reagem exageradamente a nerf e declaram inútil um personagem do topo levemente enfraquecido; é preciso tempo para o jogo se reacomodar. [F10]
- **Contra-matchup se corrige na causa, não com caso especial.** Guile sofria contra Vega e Dhalsim; a correção foi mudar a trajetória de um golpe de Guile e uma hitbox de Dhalsim que quase não afeta outros confrontos. Dar mais vida a Guile só naquele confronto ou montar uma tabela gigante de dano unidade contra unidade quebra a intuição do jogador. [F10]
- **Menos opções, mais balanceáveis.** Vinte personagens geram 190 confrontos e 20 a 30 já é muito; Marvel vs. Capcom 2 tem 54 personagens e cerca de 10 viáveis em torneio; customização total tende a deixar um ou dois decks viáveis por vez. Opções devem diferir em natureza (alcance, atraso de dano letal), não só em dano, velocidade e custo, e opção não viável deve sair. [F9, F10]
- **Salvaguardas que se balanceiam sozinhas.** Guilty Gear tem guard meter, gravidade progressiva, green blocking e burst, cada um limitando um tipo de abuso sem o designer precisar prever o abuso específico. [F10]
- **Intuição de especialista e autoridade.** Balancear jogo que não se resolve exige intuição construída por estudo de muitas versões (Street Fighter com mais de 20, Magic com cerca de três coleções por ano por mais de dez anos); o ciclo de retorno é de anos. No Street Fighter, Sirlin mudava o balanceamento diariamente pelo que parecia mais importante até a data de lançamento forçar o fim, e recomenda autoridade para ignorar reclamação alta e mal informada. [F11]
- **Registro de cada mudança: contexto, depois valor antigo e novo.** As notas de patch do League of Legends trazem para cada campeão um parágrafo de contexto (o objetivo, a causa) seguido das linhas "atributo: antigo ⇒ novo" (Corki 14.1: dano de ataque base 59 ⇒ 61, com o motivo de ter perdido força na reforma de Trinity Force e de aproximar o desempenho no bot e no mid). É o formato mínimo para "documentar o porquê de cada número". [F15]
- **Consistência é o objetivo do framework.** A Riot justificou o framework para tornar decisões previsíveis e explicáveis, limitar subjetividade e evitar balanceamento por viés; inconsistência é o que mais frustra jogadores. Usa dados globais, não regionais, para manter as mudanças explicáveis. [F12]

### Unidade 10: Números fora do código e quando não balancear

- **Todo número ajustável fora do código.** O padrão de Cornell para projeto de estudante é nenhuma regra fora da engine: a engine define o espaço de possibilidades e os dados e scripts definem o que existe; o editor serve para ajustar parâmetros (física, dificuldade), os arquivos são versionados no cabeçalho e o carregamento valida tudo e falha com mensagem útil. Para o dono do plano, isso é a tabela de atributos que a engine em C carrega para os arrays de componentes, sem recompilar a cada ajuste. [F19]
- **Ilusão de poder pode ser mantida.** Tafari em Kongai parece forte demais para iniciantes e é tier médio entre especialistas; Sirlin o manteve, porque a impressão faz parte da experiência. [F10]
- **Desequilíbrio aceito quando a injustiça é o jogo.** The Great Dalmuti é desbalanceado de propósito, com feedback positivo forte, e funciona porque a desigualdade é o tema; Betrayal at House on the Hill é desbalanceado e aleatório e diverte pelas histórias. Balanceamento é essencial onde o jogador espera disputa justa (daí a crítica ao rubber-banding em jogos de corrida). [F6]
- **Jogo para um jogador tem outra pressão.** Em Slay the Spire, ser para um jogador tirou a exigência de decks iguais, e patches semanais em acesso antecipado permitiam correção rápida; balancear foi tentativa e erro, com efeitos em cadeia nas cartas da mesma estratégia. [F16]

## Como aparece na prática

- **Riot, framework de balanceamento de campeões (2019, revisado em 2020)** → limiares numéricos públicos por segmento de habilidade, troca de métrica quando a amostra é pequena e metas de diversidade do metagame (em 10.12: 81% Average, 87% Skilled, 30% Elite, 36% Pro). [F12, F13]
- **Riot, balanceamento para o profissional** → presença em vez de vitória porque há no máximo ~200 partidas por patch; limiares mais duros perto do Mundial (90% num patch ou 80% em dois, contra 95% e 85% na temporada); meta de pelo menos 10 escolhas com 5% de presença por posição. [F14]
- **Mega Crit, Slay the Spire** → equipe pequena que não conseguia balancear centenas de cartas por intuição e montou telemetria desde o protótipo; Giovannetti disse que faria o mesmo em qualquer jogo seguinte. [F16]
- **Wizards of the Coast, banimento de Oko (2019)** → como apresentar ao público uma decisão de balanceamento com números de metagame, confronto e taxa de vitória. [F22]
- **Bungie, sniper de Halo 3** → uma mudança de 0,5 para 0,7 s num único campo entre mais de 200 mostra a escala do ajuste fino em jogo com mais de 1.000 objetos. [F21]
- **Sirlin, Street Fighter HD Remix e Kongai** → tier lists de cinco níveis, correção de contra-matchup na causa e manutenção deliberada de um personagem que parece forte. [F9, F10]
- **Schreiber, Magic 2011** → curva de custo reconstruída de cartas impressas, com casos acima e abaixo dela. [F2]
- **Cursos** → DigiPen DES 212 (combate e economia com automação e telemetria), Cornell CS/INFO 3152 (aula "Economies and Balance" no começo do semestre, antes de prototipagem), NYU com o exercício BATTLEBATTLE de balancear personagens como equipe e Utah GAMES 6050 com balanceamento em planilha e Machinations. [F23, F17, F24, F27, F28]

## Armadilhas e erros comuns

- Corrigir o sintoma e não a causa, ou empilhar curativos sobre uma mecânica que devia sair. [F1, F20]
- Usar leilão ou kill-the-leader para terceirizar o balanceamento aos jogadores. [F1]
- Ler taxa de escolha como poder: uso alto pode ser apelo, uso baixo pode ser complexidade ou falta de graça. [F4, F12]
- Tirar conclusão de amostra pequena, ou de correlação sem descartar causa reversa e terceiro fator. [F4]
- Julgar um nerf antes de os jogadores se adaptarem. [F10]
- Corrigir contra-matchup com caso especial ou tabela de dano unidade contra unidade, quebrando a intuição do jogador. [F10]
- Fazer mudança sistêmica sem como corrigir depois, como no caso de Ardent Censer. [F14]
- Inflar o poder para vender conteúdo novo. [F2]
- Precificar uma escolha "A ou B" pela média e não pela melhor opção. [F2]
- Esquecer custos ocultos, como pré-requisitos e opções que a escolha fecha. [F3]
- Corrigir um número ruim e criar um combo infinito, como em Dual Wield. [F16]
- Sortear versões de balanceamento diferentes entre jogadores. [F4]

## Fora do alvo

- **Estrutura de fontes, drenos, engines, deadlocks e inflação** — é de J2; a aula de Cornell traz engines (Dragon Age, vida e mana) e deadlock (Settlers 3), mas a correção de fluxo é de lá. [F17]
- **Curva de dificuldade, progressão, ritmo e modo fácil para quem quer só a história** — é de J1. [F17]
- **Construção da planilha, Monte Carlo, simulador determinístico e busca automática de estratégia dominante** — é de H4. 
- **Intervalo de confiança, teste de significância, tamanho de amostra formal** — é de C4; Schreiber cita intervalo de confiança só de passagem. [F4]
- **Desenho do estudo de playtest, recrutamento, questionário e instrumentação de telemetria** — é de M2 e I3.
- **DAU, MAU, ARPU, ARPPU e retenção** — Schreiber os põe no mesmo texto de métricas, mas são de V7 e J4. [F4]
- **Arquitetura orientada a dados, editor de níveis, formato e versionamento de arquivo** — são de D2, T7 e T10; aqui só a exigência de que o número ajustável esteja fora do código. [F19]
- **Perfis de jogador como teoria** — é de I5; aqui entram só como público-alvo de sorte e habilidade. [F20]
- **Matchmaking, Elo e frustração como métrica de pesquisa** — fora do alvo do nó; a Riot trata frustração fora do framework de poder. [F12]

## Livros e materiais para fichar

| Obra | Capítulos ou partes | Unidades | Por que esta |
|---|---|---|---|
| Schreiber, Ian e Romero, Brenda. *Game Balance*. CRC Press, 2021. | Kinds of Balance; Transitive Mechanics and Cost Curves; Managing Luck and Skill; Situational Balance; Statistics; Analytics; Metagame Systems; Intransitive Mechanics and Payoff Matrices; Beyond Balance (só o sumário aberto, sem números de capítulo) | 1 a 10 | É o livro-texto dedicado ao assunto; a árvore o cita para J3 e o sumário cobre quase todas as unidades. |
| Schreiber, Ian. *Game Balance Concepts* (curso aberto, 2010). | Level 1 (intro), Level 3 (curvas de custo), Level 6 (situacional), Level 8 (métricas e estatística), Level 9 (intransitivo), Level 10 (multijogador, fun versus balance) | 1 a 9 | Versão aberta e gratuita do mesmo material, com exemplos numéricos e exercícios em cada lição. |
| Brathwaite, Brenda e Schreiber, Ian. *Challenges for Game Designers*. Course Technology, 2009. | Glossário (definição de balance); cap. 1 (Rule of Two, aviso contra curativos); cap. 8 "Chance and Skill: Finding the Balance" (com Playtesting for Luck/Skill Balance) | 1, 6, 9 | A árvore cita; dá a definição operacional e o capítulo prático de sorte e habilidade. |
| Sirlin, David. "Balancing Multiplayer Games", partes 1 a 4 (sirlin.net). | Definições; opções viáveis; fairness e tier lists; intuição | 1, 4, 7, 9, 10 | A melhor fonte para assimetria, tier list e processo de quem balanceou um jogo comercial. |
| Riot Games, posts "/dev: Champion Balance Framework" (2019), "/dev: Balance Framework Update" (2020) e "/dev: Balancing for Pro Play". | Inteiros | 8, 9 | Única fonte aberta com limiares numéricos de uma política de balanceamento em produção. |
| Griesemer, Jaime. "Design in Detail: Changing the Time Between Shots for the Sniper Rifle from 0.5 to 0.7 Seconds for Halo 3", GDC 2010. | Só a descrição da sessão foi aberta; a palestra não foi vista | 5, 9 | Estudo de caso de uma única mudança de valor, do pedido à avaliação. |

## Fontes

F1. Curso aberto. Ian Schreiber, *Game Balance Concepts*, "Level 1: Intro to Game Balance", 07/07/2010, https://gamebalanceconcepts.wordpress.com/2010/07/07/level-1-intro-to-game-balance/ — página inteira. Números em jogo, determinismo, solvabilidade, intransitividade, simetria, metagame, causa raiz, muletas (leilão, kill-the-leader). (lida)

F2. Curso aberto. Schreiber, "Level 3: Transitive Mechanics and Cost Curves", 21/07/2010, https://gamebalanceconcepts.wordpress.com/2010/07/21/level-3-transitive-mechanics-and-cost-curves/ — página inteira. Custo e benefício, formas de curva, Magic 2011, escolha entre benefícios, power creep, exercícios de D&D e Halo 3. (lida)

F3. Curso aberto. Schreiber, "Level 6: Situational Balance", 11/08/2010, https://gamebalanceconcepts.wordpress.com/2010/08/11/level-6-situational-balance/ — página inteira com comentários. Valor esperado, BAB contra AC, versatilidade, custos ocultos, multiclasse, PvE contra PvP. (lida)

F4. Curso aberto. Schreiber, "Level 8: Metrics and Statistics", 25/08/2010, https://gamebalanceconcepts.wordpress.com/2010/08/25/level-8-metrics-and-statistics/ — página inteira. Escolha contra vitória, armadilhas estatísticas, Necropotence, Catan e Go, teste A/B, escolas sobre métricas, plano de métricas. (lida)

F5. Curso aberto. Schreiber, "Level 9: Intransitive Mechanics", 01/09/2010, https://gamebalanceconcepts.wordpress.com/2010/09/01/level-9-intransitive-mechanics/ — página inteira. Método da matriz de payoff e exemplos numéricos. (lida)

F6. Curso aberto. Schreiber, "Level 10: Final Boss", 08/09/2010, https://gamebalanceconcepts.wordpress.com/2010/09/08/level-10-final-boss/ — os primeiros 100 mil de 114 mil caracteres. Problemas de multijogador e fun versus balance. (lida, parcialmente)

F7. Página de livro. Routledge, Schreiber e Romero, *Game Balance*, 2021, https://www.routledge.com/Game-Balance/Schreiber-Romero/p/book/9781498799577 — só o sumário (lista de capítulos sem numeração). (lida)

F8. Artigo. David Sirlin, "Balancing Multiplayer Games, Part 1: Definitions", https://www.sirlin.net/articles/balancing-multiplayer-games-part-1-definitions — página inteira. Opções viáveis, fairness, profundidade, simetria. (lida)

F9. Artigo. Sirlin, "Balancing Multiplayer Games, Part 2: Viable Options", https://www.sirlin.net/articles/balancing-multiplayer-games-part-2-viable-options — página inteira. Camadas de yomi, balanceamento local e global, checkmate, lame duck, cortar opções não viáveis. (lida)

F10. Artigo. Sirlin, "Balancing Multiplayer Games, Part 3: Fairness", https://www.sirlin.net/articles/balancing-multiplayer-games-part-3-fairness — página inteira. Salvaguardas, número de personagens, tier lists, começar forte, ilusões, contra-matchups. (lida)

F11. Artigo. Sirlin, "Balancing Multiplayer Games, Part 4: Intuition", https://www.sirlin.net/articles/balancing-multiplayer-games-part-4-intuition — página inteira. Intuição de especialista, processo diário no Street Fighter. (lida)

F12. Post de desenvolvedor. Riot Games, "/dev: Champion Balance Framework", 30/05/2019, https://www.leagueoflegends.com/en-us/news/dev/dev-champion-balance-framework/ — página inteira. Segmentos, limiares, prioridades, exclusões. Números conferidos em 06/12/2026. (lida)

F13. Post de desenvolvedor. Riot Games, "/dev: Balance Framework Update", 30/06/2020, https://www.leagueoflegends.com/en-us/news/dev/dev-balance-framework-update/ — página inteira (os gráficos com limiares não vieram no texto). Elite ampliado, salvaguarda contra power creep, previsão contra resultado, metas de diversidade. (lida)

F14. Post de desenvolvedor. Riot Games, "/dev: Balancing for Pro Play", sem data conferida (o texto fala de metas de 2020 e do patch 10.16), https://www.leagueoflegends.com/en-au/news/dev/dev-balancing-for-pro-play/ — página inteira. Presença, limiares de temporada e Mundial, prioridade de mudança individual sobre sistêmica. (lida)

F15. Notas de patch. Riot Games, "Patch 14.1 Notes", https://www.leagueoflegends.com/en-us/news/game-updates/patch-14-1-notes/ — os primeiros 100 mil de 134 mil caracteres. Formato contexto + antigo ⇒ novo; exemplo de Corki. (lida, parcialmente)

F16. Artigo. Game Developer, "How Slay the Spire's devs use data to balance their roguelike deck-builder", 27/02/2018, https://gamedeveloper.com/design/how-i-slay-the-spire-i-s-devs-use-data-to-balance-their-roguelike-deck-builder — página inteira. Métricas, Dual Wield, Awakened One, limites do dado. (lida)

F17. Slides de aula. Cornell University, CS/INFO 3152 (primavera de 2025), aula "Economies and Balance", https://www.cs.cornell.edu/courses/cs3152/2025sp/lectures/lecture6/slides-6.pdf — o PDF inteiro, convertido para texto (o slide de título diz "Lecture 7"). Tipos de balanceamento PvP e PvE, preço de recursos, feedback, política e kingmaking. (lida)

F18. Slides de aula. Cornell University, CS 5152 (primavera de 2026), aula 15 "Deck Builders", https://www.cs.cornell.edu/courses/cs5152/2026sp/lectures/lecture15/slides-15.pdf — o PDF inteiro, convertido para texto. Sinergia em vez de carta forte isolada, vitória alternativa com custo comparável, combo infinito. (lida)

F19. Slides de aula. Cornell University, CS/INFO 3152 (primavera de 2025), aula "Data-Driven Design", https://www.cs.cornell.edu/courses/cs3152/2025sp/lectures/lecture11/slides-11.pdf — a primeira metade do PDF, convertido para texto. Nenhum código fora da engine, ajuste de parâmetros no editor, versionamento e validação de arquivos. (lida, parcialmente)

F20. Livro (PDF do autor). Brathwaite e Schreiber, *Challenges for Game Designers*, Course Technology, 2009, https://www.dreamco.com/challenges.pdf — sumário, glossário, final do cap. 1 (Rule of Two, curativos) e cap. 8 até "Exchanging Luck and Skill". (lida, parcialmente)

F21. Página de sessão. GDC Vault, Jaime Griesemer (Bungie), "Design in Detail: Changing the Time Between Shots for the Sniper Rifle from 0.5 to 0.7 Seconds for Halo 3", GDC 2010, https://www.gdcvault.com/play/1012211/Design-in-Detail-Changing-the — só a descrição da sessão. (lida)

F22. Anúncio. Wizards of the Coast, "November 18, 2019 Banned and Restricted Announcement", https://magic.wizards.com/en/news/announcements/november-18-2019-banned-and-restricted-announcement — página inteira. Números de metagame de Oko e Wrenn and Six. (lida)

F23. Catálogo. DigiPen Institute of Technology, DES 212 System Design Methods, https://redmond-digipen-catalog.cleancatalog.io/design/des-212 — página inteira. (lida)

F24. Calendário de curso. Cornell CS/INFO 3152, primavera de 2025, https://www.cs.cornell.edu/courses/cs3152/2025sp/info/calendar/ — página inteira. Posição da aula "Economies and Balance" no semestre. (lida)

F25. Ficha de escola. `pesquisa-curriculos/rubika.md` (bloco BC12, balanceamento por playtest) e `pesquisa-curriculos/sheridan.md` (GAME27748 Game Design 6: Data & Design, só título e créditos). (lida pela cópia do repositório)

F26. Ficha de escola. `pesquisa-curriculos/nav-abertay-modulos.md`, DES312 Gameplay Prototyping and Analytics. (lida pela cópia do repositório)

F27. Ficha de escola. `pesquisa-curriculos/nav-nyu-syllabi-publicos.md` (semana 10, exercício BATTLEBATTLE) e `pesquisa-curriculos/nav-nyu-ut150-la-2022.md` (semanas 13 e 14, exercícios de balancear sistemas complexos e jogos multijogador). (lida pela cópia do repositório)

F28. Ficha de escola. `pesquisa-curriculos/utah-eae.md`, GAMES 6050 Game Systems Design (2025). (lida pela cópia do repositório)

## Sem fonte conferida

- Uso de simulação com agentes (bots) para medir taxa de vitória entre opções antes do playtest humano: a ferramenta é de H4, mas a leitura do resultado como decisão de balanceamento não foi encontrada numa fonte aberta nesta rodada.
- Balanceamento por frame data em jogo de luta (vantagem em frames ao bloquear, punição): as fontes de Sirlin falam de golpes e hitbox, mas nenhuma página lida trouxe números de frame.

## Lacunas

- O orçamento de buscas na web acabou no meio da pesquisa; o resto foi feito só por WebFetch em URLs conhecidas. Por isso não foram procuradas a ementa de Sheridan GAME27748 (a ficha do repositório já registra que a descrição não é pública) nem o referencial completo de Rubika.
- O livro *Game Balance* de Schreiber e Romero só teve o sumário aberto; os capítulos de Statistics, Analytics e Metagame Systems foram cobertos pelo curso aberto de 2010, que pode estar desatualizado em relação ao livro.
- As palestras da GDC de Giovannetti (Slay the Spire, 2019) e de Griesemer (Halo 3, 2010) não foram vistas; de Griesemer só a descrição. A matéria da Wired sobre o laboratório de Halo 3 não abriu (site bloqueado para a ferramenta). O artigo de Mark Rosewater "When Cards Go Bad" deu 404 na URL tentada; uma página de taxas de kill de Dead by Daylight também deu 404; o post da Riot "join us for a patch cycle" redirecionou para a home.
- Divergência nos limiares profissionais da Riot: o framework de 2019 dá nerf a 90% de presença num patch ou 80% em patches seguidos [F12]; o post de balanceamento profissional dá 95% e 85% na temporada regular e 90% e 80% no Mundial [F14]. Os mais conservadores (que mexem mais cedo) são 90% e 80%. O limiar de Elite de 2019 (45% de banimento) foi depois mudado, mas os novos números estavam em imagens que não vieram no texto [F13].
- Divergência de doutrina: Sirlin prefere subir os fracos a derrubar o topo [F10]; a Riot prioriza nerfar os fortes demais primeiro [F12]. A leitura conjunta (a Riot também usa salvaguarda contra excesso de buffs) é minha.
- Schreiber estima Deathtouch em 3 no corpo da lição e em 2 no exercício, sem reconciliar [F2].
- A aula de Cornell "Economies and Balance" aparece como aula 6 no calendário e como "Lecture 7" no slide de título [F17, F24].
- Os PDFs F17, F18, F19 e F20 foram salvos automaticamente pela ferramenta de leitura e convertidos com `pdftotext` numa pasta temporária fora do repositório.
