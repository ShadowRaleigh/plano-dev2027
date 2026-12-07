# J2 Economia de jogo

Alvo: Domínio. Precisa antes: J1, H4. Detalhado em 04/12/2026.

## Escopo

J2 trata da economia interna do jogo no sentido de Adams e Dormans: todo recurso que pode ser contado (dinheiro, munição, vida, XP, tempo, unidades, itens, reputação), as entidades que guardam esses recursos e os mecanismos que os criam, destroem, convertem e trocam. Isso inclui a moeda e o comércio, mas vai além deles: a economia de munição de um shooter e a de minerais e SCVs de um RTS pertencem ao nó tanto quanto o mercado de um MMO. O nó cobre o vocabulário (fontes, drenos, conversores, trocadores, pools), a dinâmica que surge da estrutura (feedback positivo e negativo, equilíbrio, arms race, deadlock, inflação), o desenho de preço e troca, a modelagem em grafo e a simulação antes de implementar, a implementação em código que não deixa recurso nascer do nada, e a leitura da economia depois que o jogo está no ar.

A fronteira com os vizinhos fica assim. J1 (loops e progressão) é dono do core loop, da curva de XP e do ritmo de recompensas como experiência; J2 recebe esse loop e responde se os fluxos de recursos que o sustentam fecham, onde acumulam e onde secam. J3 (balanceamento) é dono das curvas de custo e benefício, da transitividade, do ajuste fino de números a partir de playtest e da análise de cada item contra os outros; J2 entrega a J3 a estrutura e o orçamento de fluxo, e o ponto de contato é a tabela "quanto tempo do jogador vale cada coisa". J4 (monetização) é dono de preço em dinheiro real, ofertas, LTV, ARPPU, gacha e loja; J2 fica só com o efeito estrutural dessas decisões sobre a economia interna (moeda premium como fonte, ponte ouro-dinheiro como fuga, compra que pula um dreno). H4 (planilhas e simulação) é dono da ferramenta: fórmulas, Monte Carlo como técnica, organização de planilha; J2 usa H4 para responder perguntas de economia e define quais perguntas fazer.

O alvo é Domínio. Na prática, a pessoa precisa conseguir, sem modelo pronto: listar todos os recursos de um jogo seu e o grafo de fontes, drenos e conversões; prever pela estrutura que forma a economia vai ter (equilíbrio, explosão, colapso); modelar isso em Machinations ou numa simulação própria e rodar mil partidas antes de escrever o código de gameplay; implementar a economia como dados e transações que preservam invariantes; escolher instrumentos (indicadores, dashboards) para ver a economia viva; e defender cada escolha com casos reais de economias que deram certo ou quebraram.

## Tópicos

### Unidade 1: Vocabulário e anatomia da economia interna

- **Recurso como qualquer coisa contável.** Recurso é tudo que o jogo mede numericamente e que se produz, coleta ou destrói; plataformas e paredes fixas não são recursos, mas tempo, vida e inimigos podem ser. Saber dizer, num jogo qualquer, quais recursos existem é o primeiro passo de todo desenho e de toda análise. [F7, F1]
- **Tangível, intangível, abstrato e concreto.** Recurso tangível ocupa lugar no mundo e precisa ser transportado (a árvore em Warcraft); intangível é só um número (a lumber depois da coleta). Abstrato é calculado a partir do estado e não fica guardado (a vantagem estratégica no xadrez, a altitude); XP parece abstrato mas é concreto, porque é ganho e gasto. A conversão de tangível em intangível é uma decisão de design com efeito sobre logística e ritmo. [F7]
- **Entidade simples, composta e atributo.** Uma quantidade de recurso vive numa entidade; a entidade simples guarda um valor, a composta agrupa vários (uma unidade com vida, dano e velocidade, que são seus atributos). Para quem programa em ECS isso mapeia direto: entidade econômica é um componente com quantidade, e o pool do Machinations é uma linha numa tabela. [F7, F10]
- **Os quatro mecanismos.** Fonte cria recurso do nada; dreno destrói; conversor transforma um tipo em outro a uma taxa; trocador move recurso entre donos sem criar nem destruir. A distinção entre conversor e trocador importa porque só o conversor muda o total no sistema, e isso define o que se conserva. [F7, F11, F1]
- **Elementos extras de um modelo.** Além dos quatro mecanismos, a ementa de economia da UQAC e a documentação do Machinations trazem pool, gate (determinístico ou aleatório), register, delay, queue e end condition; e duas espécies de ligação, a de recurso (que move quantidade) e a de estado (que altera regra, dispara ou ativa nós). [F1, F9, F10]
- **Tipos de economia.** A ementa 8DJV106 separa economia simples de economia complexa (com crafting) e pede exemplos como StarCraft, Civilization e Minecraft. Adams e Dormans organizam por gênero: ação (economia que complementa a física), estratégia (economia como dimensão estratégica), RPG e corrida (economia que dá opções de customização), construção (economia como núcleo). [F1, F7, F6]
- **Tempo como recurso-base.** Vários praticantes convertem todo valor em tempo de jogo: uma espada de 1.000 de ouro num ritmo de 100 por hora custa dez horas. Essa conversão é o que liga J2 a J1 e J3, e é o primeiro número de qualquer orçamento econômico. [F35, F41, F19]
- **Os três pilares de Castronova.** Uma moeda saudável cumpre meio de troca, unidade de conta e reserva de valor; o preço deve acompanhar oferta e demanda; e a distribuição deve dar partida igual e recompensa proporcional ao esforço. O handbook de Karpenko usa os três como lista de verificação, com o Stone of Jordan do Diablo II como caso de moeda que perdeu a função. [F41, F39]

### Unidade 2: Fontes e drenos, tipologia e calibração

- **Tipos de fonte.** Cook classifica fontes em capped (limite fixo), trickle (linear no tempo), grind (tempo trocado por recurso), investment (crescimento exponencial por feedback) e random (ruído sobre outra fonte). Cada tipo tem uma assinatura de curva e pede um tipo de dreno correspondente. [F14]
- **Tipos de dreno.** Do lado do dreno: fixed, repeatable (linear), exponential e competitive (adaptativo, como leilão entre jogadores). A regra de Cook é casar potência: fonte de potência menor alimenta dreno igual ou maior, e fonte exponencial exige dreno exponencial ou teto rígido. [F14]
- **Corrente esticada.** A soma dos drenos deve ficar levemente acima da soma das fontes; dreno de menos gera abundância e o jogador deixa de passar pelos nós anteriores, dreno demais gera escassez dolorosa. [F14]
- **Fontes reais de um MMO.** Ludgate lista monstros e quests como fonte de moeda, coleta e loot como fonte de bens, venda a NPC como conversão de bem em moeda, e venda de ouro por dinheiro real como fonte externa. O argumento central dele é que as fontes de bens, sobretudo equipamento, pesam mais que as de moeda. [F20]
- **Drenos de item e drenos de moeda.** Simpson contou cinco drenos de item no Ultima Online (fabricação que falha, desgaste, limpeza de itens abandonados, consumo, venda a NPC que destrói) e dois de ouro (compras em NPC, com escrituras de casa como grande parcela, e aluguel de vendor); os jogadores aceitavam bem o consumo e a venda a NPC e detestavam os três primeiros. [F15]
- **Aceitação do dreno pelo jogador.** O texto sobre estabilidade de preços ordena drenos de moeda do mais aceito ao menos aceito (reconhecimento de acumulação, compra de item do sistema, taxas, impostos, aposta, marcadores de status, remoção pelo desenvolvedor) e faz o mesmo para itens. Dreno que irrita o jogador custa retenção; escolher dreno é escolher qual frustração aceitar. [F17]
- **Só interação com o sistema drena.** Troca entre jogadores redistribui riqueza mas não a remove; não conta como dreno, por mais que pareça. Isso derruba a intuição de que um mercado ativo "consome" moeda. [F17, F15]
- **Moeda que se consome sozinha.** Path of Exile trocou ouro por orbs que são ao mesmo tempo moeda e ferramenta de crafting; como a maioria das trocas termina com o recebedor usando o orb, cada unidade é seu próprio dreno, e o jogo pôde tirar reparo, compra de poção e taxa de morte. A diário lista os requisitos que a equipe exigiu de uma moeda de escambo: homogênea, útil, escassa, fácil de manusear. [F21]
- **Caps e pools limitados.** Pool com teto (a fonte capped de Cook) funciona como dreno implícito: o excedente se perde ou transborda para outra cadeia pelo padrão overflow. Moran não prescreve teto, mas põe entre as perguntas que o designer deve responder se há limite para quanta moeda o jogador pode ter de uma vez. [F14, F35]
- **Orçamento por segmento de tempo.** Moran divide o jogo em segmentos por tempo (onboarding, onboarding estendido, início, meio, fim, endgame) e pede que, em cada um, o que entra e o que sai de moeda feche perto de zero; segmentar por semana daria mais de 52 segmentos e é inviável. [F35]
- **Valor esperado de evento.** A documentação do Roblox calcula o EV de uma ação (pesca com 70/20/10% a 10/20/30 de ouro dá 14 por tentativa, 14.000 por dia a mil tentativas) e mostra que um evento sem fonte e dreno pareados inundou o jogo de ouro, os jogadores pararam de comprar e a receita caiu depois. A regra é parear cada nova fonte de evento com um dreno, por exemplo moeda de evento separada. [F33]

### Unidade 3: Estrutura e dinâmica

- **Forma da economia.** Adams e Dormans pedem que o designer imagine o gráfico de cada recurso ao longo da partida; o xadrez mostra material em queda e vantagem estratégica oscilando, e as três fases (abertura, meio, final) aparecem nesse gráfico. Não há forma boa em si: a forma desejada sai da experiência que o jogo quer. [F7]
- **Feedback negativo e equilíbrio.** Feedback negativo estabiliza e define um ponto de equilíbrio, que pode ser fixo, mudar com o tempo ou ser periódico. O equilíbrio interessante costuma ser dinâmico, dependente da diferença entre jogadores e não de valores absolutos (o basquete de feedback negativo de Marc LeBlanc, o rubber-banding e o sorteio de itens do Mario Kart). [F7]
- **Feedback positivo e arms race.** Feedback positivo dá curva exponencial e amplia pequenas diferenças; no StarCraft, minerais compram SCVs que coletam minerais. Serve para encerrar a partida depois que surge uma diferença decisiva; aplicado a um mecanismo destrutivo vira espiral descendente, que não é o mesmo que feedback negativo. [F7]
- **Deadlock e dependência mútua.** Quando dois recursos dependem um do outro (minerais e SCVs), perder os dois trava a produção; a mesma estrutura aparece na arma única com dez balas que o jogador gasta antes do chefe. A defesa é uma fonte renovável, como os potes que se restauram em Zelda, que além disso servem de dica do que vem. [F7]
- **Investir ou acumular.** No modelo de SCVs, quem investe por mais tempo começa a acumular depois mas ultrapassa quem parou antes; o ponto ótimo de parar depende do objetivo e da pressão do adversário. É a decisão econômica central de quase todo jogo de construção e estratégia. [F7]
- **Value chain.** Cook descreve a cadeia linear de nós (ação, entradas, saídas) que termina numa âncora motivacional (as necessidades da teoria da autodeterminação, autonomia, competência e relação, e as motivações da Quantic Foundry); a âncora dá sentido às ações de baixo valor que a alimentam, como catar gravetos que só passaram a valer quando surgiu decoração. Ele propõe uma notação de texto do tipo `ChopTree (-treeHealth & -player time) -> +stick`. [F14]
- **Arquiteturas de cadeias.** Cadeias paralelas, com recursos próprios, são mais fáceis de balancear e de aposentar; o padrão overflow joga excedente de uma cadeia em outra; buff e eficiência fazem uma cadeia acelerar outra; lock-and-key cria escolha entre opções que disputam um recurso-chave escasso; entradas múltiplas diferenciadas obrigam o jogador a passar pelas duas cadeias. [F14]
- **Padrões de Machinations.** O apêndice de Adams e Dormans nomeia padrões de estrutura econômica: static engine, dynamic engine, converter engine, engine building, static friction, dynamic friction, stopping mechanism, attrition, escalating challenge, arms race, trade, worker placement, slow cycle. Domínio pede reconhecer cada um num diagrama e saber a curva que ele produz. [F6]
- **Riscos de customização.** Quando a economia dá opções (itens e skills num RPG), a combinação mais eficiente se espalha e reduz o espaço de possibilidades; o livro recomenda feedback negativo (cada nível custa mais XP) e escolhas mutuamente exclusivas para que a decisão tenha consequência. [F7]
- **Efeito à distância.** O diretor de design da DigiPen compara a mudança num sistema ao caso dos lobos de Yellowstone: mexer num número afeta partes distantes. É a justificativa para modelar o sistema inteiro antes de ajustar uma peça. [F5]

### Unidade 4: Moeda, preço e troca

- **Preço de vendor como piso e teto.** Com NPCs que compram a preço fixo e vendem a preço fixo, a moeda deixa de ser fiduciária: vira recurso colhido, com valor dado pelo tempo de obtenção. Ludgate argumenta que, com recursos infinitos e respawn, os preços não sobem como numa economia real. [F19, F20]
- **Preço dinâmico simulado.** O UO lançou com lojistas que ajustavam preço e estoque por oferta e procura; como as cidades ficavam perto, os preços se igualaram e os lojistas encheram de estoque que ninguém queria. A equipe passou a zerar periodicamente o histórico das lojas. [F16, F15]
- **Preço dinâmico com fórmula.** O comércio com aldeões do Minecraft tem demanda que começa em menos duas vezes o estoque, sobe com as compras a cada reabastecimento e só aumenta o preço quando positiva; reputação e o efeito Hero of the Village descontam. É um exemplo pequeno e completo de preço adaptativo num jogo single-player. [F30]
- **Preço como alavanca de balanceamento.** Rise of Nations encarece cada unidade a cada compra para forçar exércitos variados; Power Grid põe o recurso numa trilha de preço em que comprar encarece para o próximo. Soren Johnson avisa que preço não conserta tudo e que encarecer a opção favorita é sentido como punição. [F18]
- **O caso da Glock bomb.** Counter-Strike: Source testou preço semanal de armas pela demanda; a Desert Eagle chegou a 16.000 e a Glock a 1. Preço dinâmico sem amortecimento e sem limites quebra a lógica do jogo. [F18]
- **Mercado transparente.** Puerto Rico e Vinci usam subsídio crescente para a opção que ninguém escolhe, com regras visíveis de antemão; M.U.L.E. mostra compradores subindo e vendedores descendo até se encontrarem. Mercado explícito é mais aceito pelo jogador do que ajuste escondido. [F18]
- **Escambo e numéraire.** Varoufakis descreve o TF2 como economia de escambo sofisticada em que a moeda esperada não surgiu; escambo exige dupla coincidência de desejos, e por isso economias tendem a eleger um numéraire. Path of Exile fez do escambo o desenho principal. [F22, F21]
- **Arbitragem e consistência de taxas cruzadas.** No exemplo de Varoufakis com quatro itens, existe uma taxa entre dois deles que impede o lucro por ciclo de trocas; qualquer outra permite transformar 6 unidades em 12 em três passos. Ao fixar taxas de conversão entre muitos recursos, o designer precisa conferir que nenhum ciclo cria valor. [F22]
- **Nenhum laço que cria valor sem custo.** A ArenaNet declara que a economia do Guild Wars 2 não tem laço em que se cria valor de graça; o exemplo é fabricar por 50 e vender ao NPC por 100. Um laço assim, usado em massa, hiperinfla a moeda. [F36]
- **Taxas de conversão assimétricas.** O crafting do Hearthstone desmancha uma carta comum por 5 de dust e a fabrica por 40 (lendária: 400 e 1.600); a perda na volta é o dreno que impede o ciclo de troca livre, e a devolução integral temporária depois de um nerf é a válvula para não punir o jogador por mudança de balanceamento. [F31]
- **Desenho do mercado entre jogadores.** Ludgate compara escambo por fórum (Asheron's Call), casa de leilões só de venda (FFXI, com undercutting que impede o vendedor casual de vender), bazar de barracas (FFXIV) e o livro de ordens de compra e venda do EVE, que ele considera o modelo: a concorrência nas duas pontas estreita o preço perto do custo de oportunidade e deixa o jogador casual vender na hora para a maior ordem de compra. Num mercado só de venda, taxa de listagem e prazo limitam o undercutting. [F19]
- **Formatos de leilão.** A lição final do curso de Schreiber trata de sistemas de troca (regras, momento, restrições, negociação) e de leilões (formatos, regras de pagamento, o que acontece quando ninguém dá lance), junto com economias abertas e fechadas e soma zero. [F42, F8]
- **Especialização e interdependência.** Ludgate recomenda especializações que dependam umas das outras e possam ser trocadas sem custo; Johnson observa que o livre mercado funciona melhor quando a especialização já faz parte do núcleo do jogo, e que em RTS com troca livre o preço tende a desabar quando a produção passa da necessidade. [F20, F18]

### Unidade 5: Inflação, acumulação e falhas macroeconômicas

- **Inflação vem de desequilíbrio de fluxo.** Ludgate formula como MIMO (money in, money out): é o desequilíbrio entre entrada e saída que inflaciona, não o estoque de moeda em si; a "drippy faucet" de renda incidental constante baixa o custo de oportunidade de todos. O exemplo dele são as dailies do Sunwell no WoW. [F19]
- **Inflação de moeda e inflação de preço.** O mesmo autor separa as duas: com preços de vendor fixos, mais moeda não implica necessariamente preço maior; o efeito aparece nos bens entre jogadores, sobretudo itens raros. [F20]
- **Mudflation.** Cook cita a abundância de itens nos MMOs como falha de cadeia: o recurso se acumula, perde valor e deixa de puxar o jogador pelas etapas anteriores. A defesa é dreno de item, não só de moeda (o texto sobre estabilidade de preços diz o mesmo). [F14, F17]
- **Acumulação.** No UO, jogadores guardaram itens em massa (um personagem com mais de dez mil camisas iguais), o que derrubava servidor; vendors usados como cofre e casas como depósito alimentaram o problema. Simpson defende que o desenho econômico desestimule a acumulação. [F15]
- **Superprodução por avanço por uso.** Quando a skill sobe com o uso, o jogador produz em massa sem olhar a demanda; a oferta desloca para a direita, o preço do básico cai e o jogador acusa de bug o lojista que se recusa a comprar. Koster tira a mesma lição. [F15, F16]
- **O laço fechado que não fecha.** O UO tentou um banco fechado de recursos (fabricar retira, destruir devolve); com spawn injetando ouro e pouco para comprar, a moeda parou nos acumuladores e a liquidez desabou. A equipe abriu o laço e deixou a moeda achar equilíbrio com os drenos existentes; a taxa ficou estável em cerca de 200 de ouro por dólar até a mudança seguinte. [F16, F15]
- **Dados estáticos amarram a moeda.** Recompensas de criatura, preço de castelo e custo de vida fixos no conteúdo tornam a inflação difícil de corrigir: subir as recompensas para acompanhar só alimenta a inflação. É um argumento para guardar esses valores em tabela ajustável, não espalhados no código. [F16]
- **Falsificação e exploits.** Um bug de clonagem de ouro no UO gerou inflação estimada em centenas de milhares a milhões de vezes, e o jogo voltou ao escambo; a ArenaNet relata um item de karma com preço errado comprado 1,46 milhão de vezes por 4.862 jogadores. Simpson chama de Hacker's Law a regra de que exploits aparecem mais rápido do que correções. [F15, F36]
- **Subsídio radical.** Koster descreve a fase depois do UO Renaissance: com o ouro de spawn mais fácil de colher, a moeda caiu para cerca de um centésimo do valor do período estável; em seguida o jogo passou a pagar ouro só por logar, o que ele esperava desvalorizar ainda mais. [F16]
- **Desequilíbrio planejado por mudança de conteúdo.** Antes de um patch que dava novo uso a itens Fine e Masterwork (mais de 75% vendidos a NPC), o economista do GW2 avisou que todos os materiais ficariam fora de equilíbrio por um tempo. Dar demanda nova a bem sobreofertado é uma forma de dreno sem criar taxa. [F37]
- **Imposto e item sink como política.** O estudo sobre o Old School RuneScape mede com inferência causal um imposto sobre transação e um item sink: o imposto quase não mudou o volume nas faixas de cobrança, o sink subiu o preço dos bens de luxo sem reduzir volume, e o mercado ilegal de ouro ficou praticamente igual. [F32]
- **Wipe como última saída.** Koster registra que jogos online costumam encerrar o ciclo inflacionário com um wipe de equipamento e bens, preservando o personagem. Saber quando a economia passou do ponto de correção faz parte do Domínio. [F16]

### Unidade 6: Crescimento exponencial e economias de reset

- **Custo exponencial contra produção polinomial.** Nos idle games o custo do próximo gerador é base vezes taxa elevada ao número possuído, enquanto a produção cresce linear com multiplicadores; o exponencial sempre alcança, e balancear é escolher quando. No AdVenture Capitalist a taxa da Lemonade Stand é 1,07. [F28]
- **Forma fechada da compra em lote.** O custo de comprar n quando se tem k é b·r^k·(r^n − 1)/(r − 1), e o máximo comprável com c de moeda sai de um logaritmo; isso evita laços e dá a resposta exata para a interface de compra. Só vale para custo exponencial simples. [F28]
- **Multiplicadores por marco.** Multiplicadores ligados a quantidades (dobrar a 25 e a 50) aproximam produção de custo por um tempo e geram picos de compra; variar os valores entre geradores muda a prioridade do jogador ao longo da partida e evita que o gerador mais novo domine sempre. [F28]
- **Moeda de prestige.** As fórmulas de reset variam: raiz quadrada do ganho máximo (dobrar exige cerca de 4 vezes), raiz do ganho total (3 a 4 vezes), raiz cúbica (8 vezes), expoente perto de 1/7 desde o reset no Egg, Inc. (cerca de 128 vezes, runs quase independentes). A escolha define se vale resetar no mesmo ponto. [F29]
- **Fonte exponencial pede dreno exponencial ou reset.** Cook coloca os idle games como o caso de fonte exponencial com dreno exponencial um pouco mais forte, zerado por ascensão; é a mesma regra de casar potência da Unidade 2 levada ao extremo. [F14, F29]

### Unidade 7: Modelagem em grafo e simulação

- **Economia como grafo.** A ementa 8DJV106 pede modelagem do sistema econômico em grafo e simulação numa ferramenta (Machinations); o curso de sistemas de Utah exige um modelo completo com progressão, economia, tabela de loot, combate e monetização, entregue em quatro etapas (conceito, framework de regras e fórmulas, conteúdo de teste para previsão, balanceamento), tanto na versão de 2018 quanto na de 2025; a de 2025 acrescenta o Machinations às ferramentas (ao lado do Google Sheets) e dá a ele a semana 11. [F1, F3, F47]
- **Pull e push, any e all.** No Machinations um nó puxa pelas entradas ou empurra pelas saídas; em pull-any pega o que houver, em pull-all só pega se a quantidade inteira estiver disponível. A escolha decide se uma ação acontece pela metade ou não acontece, e é onde mora metade dos erros de modelo. [F12]
- **Gates e ligações de estado.** Gate determinístico divide por pesos em ordem fixa; gate aleatório divide por probabilidade. Ligação de estado não move recurso: muda a fórmula de outra ligação, dispara ou ativa um nó. Com elas se modela feedback e se modela regra condicional. [F10]
- **Conversor versus trocador no modelo.** O conversor precisa de ao menos uma entrada e uma saída e pode converter uma ou várias vezes por passo; o trocador precisa de duas entradas e duas saídas, cada tipo com filtro de cor, e falha se um lado não tiver o recurso. [F11]
- **Monte Carlo e tamanho de amostra.** Uma previsão roda o diagrama muitas vezes; registers guardam o resultado. A própria documentação mostra que 36 jogadas de dois dados não costumam dar os seis setes esperados, que 100 se aproximam mais e que só com 1.000 o histograma lembra a curva normal; no exemplo de estimar pi, 3.000 lançamentos acertam mais que 1.000. Tirar conclusão de poucas rodadas é o erro clássico. [F13, F9]
- **Simulação de partidas de jogo de tabuleiro e RTS.** Adams e Dormans dedicam um capítulo a playtests simulados, com Monopoly e um jogo de guerra (SimWar) balanceados no modelo, e outro a construir economias, analisando Caesar III e desenhando uma colônia lunar. [F6]
- **Golden path e simplificação pela média.** Para análise de longo prazo, Cook estima quantas vezes um jogador ideal passa por cada nó e troca fontes aleatórias pela média. É o modelo mais simples que ainda responde se a cadeia fecha. [F14]
- **Planilha de economia.** Karpenko separa constantes, variáveis e valores finais (com cores), evita valor fixo no meio da fórmula e usa intervalos nomeados; Pecorella simulou em planilha a compra ótima e a curva de renda antes de lançar. A técnica é de H4; o que J2 acrescenta é a lista de perguntas que a planilha deve responder. [F41, F28]
- **Simulação baseada em agentes.** Doran e Parberry propõem um mercado de agentes com papéis de produção, crença de preço por faixa, livro de ofertas que casa maior bid com menor ask e troca agente falido por um do papel mais lucrativo; o sistema orbita o equilíbrio e se recupera de choques (um incêndio que corta a madeira). Doucet implementou o modelo como BazaarBot, de código aberto. [F26, F25]
- **Caos e sensibilidade numérica.** Os autores perceberam o comportamento caótico porque a saída mudava ao ligar o otimizador do compilador: um erro de arredondamento faz um agente comprar ou não uma ferramenta, e a partir daí a história diverge. Para quem escreve a própria simulação em C, isso pede aritmética determinística e semente fixa para reproduzir resultados. [F26]
- **Limites do modelo de agentes.** Doucet chama seus agentes de "meio burros", avisa que commodities homogêneas, sem crédito nem juros, não modelam uma economia real, e que complexidade emergente não é diversão por si; recomenda começar simples. [F25]
- **Teste de estresse antes do lançamento.** Uma das três regras de analytics de Karpenko é testar a economia antes do lançamento, inclusive em cenários raros como só jogadores ricos online, e achar os pontos de controle que mais mexem no equilíbrio. [F41]

### Unidade 8: Implementação em código

- **Economia como dados.** Entidade econômica é uma variável (Adams e Dormans dizem literalmente isso ao programador); preços, taxas e recompensas guardados em tabela permitem o ajuste ao vivo que Moran e a Unity pedem e evitam o problema dos dados estáticos do UO. No caminho do dono do plano, isso é uma tabela de componentes e um system que aplica fluxos por tick. [F7, F35, F34, F16]
- **Transação que preserva invariantes.** Cada transferência é uma atualização condicional (só acontece se dono e versão forem os esperados) e o ouro anda num razão de partidas dobradas em que todo movimento soma zero; quantidade em unidades inteiras mínimas, saldo negativo proibido por restrição. O projeto citado é pessoal, mas a técnica é a resposta direta ao dupe. [F40]
- **Falhas que geram dupe.** Corrida em janela de troca, item no chão e no inventário ao reconectar, desconexão no meio da troca creditando só um lado, transferência entre regiões e gasto duplo de ouro lendo o mesmo saldo. [F40]
- **Reconciliação.** Invariantes rodando como consulta periódica (oferta de ouro igual ao total emitido, nenhum item com dois donos, todo lançamento balanceado) e a ressalva de que qualquer ferramenta de admin que escreva direto fura a garantia. [F40]
- **Exploit como risco de sistema.** O GW2 trata exploit como dano a todos (riqueza deve refletir jogo, não abuso) e o UO aprendeu que exploit chega antes da correção; o código econômico precisa de log de transação suficiente para achar e reverter. [F36, F15]
- **Fonte de cheat contamina a telemetria.** No caso relatado por Karpenko, trapaceiros com moeda grátis inflaram a atividade de gasto; a equipe leu como economia saudável, subiu preços e expulsou os jogadores honestos. O filtro de dados anômalos é parte da implementação, não só da análise. [F41]

### Unidade 9: Observar a economia viva

- **Indicadores de uma economia grande.** O relatório mensal do EVE mostra fontes e drenos por categoria, oferta de moeda ativa, velocidade, índices de preço, produção contra destruição, mineração e balança comercial por região. É o catálogo de instrumentos que um jogo menor pode copiar em escala reduzida. [F23, F24]
- **Velocidade da moeda.** O EVE define velocidade como a soma móvel de 30 dias do valor negociado dividida pela moeda ativa; em 2015 estava pouco abaixo de 0,5 e caindo, lida como jogadores segurando moeda sem uso. [F23]
- **Índice de preço encadeado.** Os índices do EVE são Laspeyres encadeados com base 100, com cesta que muda mês a mês porque o jogo cria produtos novos; a cesta fixa de 2004 não serviria. Há índices separados para consumidor, minerais, produtor primário e secundário. [F23]
- **Produção contra destruição.** Comparar o valor produzido com o valor destruído, normalizado por jogadores ativos, mostra se a economia está viva mesmo com população caindo. [F23]
- **O que registrar.** A documentação do Roblox lista: quem compra o quê, que ações rendem moeda, moeda ganha contra moeda comprada, onde se gasta, quando se usa cada item e com que frequência se usa cada função. [F33]
- **Distribuição de riqueza.** Moran pede saber como a riqueza se distribui na base de jogadores antes de lançar uma recompensa: 5.000 moedas para quem tem no máximo 100 geram frustração. O artigo dele também diz para agir contra o jogador que está indo bem demais (subir preço, tirar oferta, endurecer desafio) e, com veteranos, manter tudo estável e não mudar nada, para a frustração virar expectativa. [F35]
- **Medir a economia de fora.** Shokrizade testou o GW2 com conta nova quatro meses depois do lançamento e mediu custos de reparo e teleporte, taxa de 5% do leilão e cerca de 15% de corte na troca de gemas; concluiu que o loot comum virou lixo vendido a NPC no prejuízo. É um método de auditoria de economia que vale para jogo próprio e concorrente. [F38]

### Unidade 10: Economias multijogador e a fronteira com dinheiro real

- **Casa de leilões que destrói a recompensa.** Jay Wilson disse em 2013 que a casa de leilões do Diablo III "really hurt the game"; a notícia acrescenta que quase todos os cerca de 3 milhões de jogadores mensais a usavam, quando a Blizzard esperava poucos, e que a troca de itens danificou a recompensa do loot. As casas foram desligadas em março de 2014. [F27]
- **Moeda do jogo com preço em dólar.** Castronova estimou para o EverQuest salário nominal de US$ 3,42 por hora e uma unidade de moeda valendo cerca de US$ 0,0107; o UO estabilizou em cerca de 200 de ouro por dólar. Quando a moeda tem preço externo, toda fonte passa a ser renda e todo bot passa a ser negócio. [F39, F16]
- **Gold farming.** Ludgate traz o farmer de ouro como problema de spam, exploit, roubo de conta e fraude de cartão, e mostra que ele explora o fato de a única barreira da fonte ser tempo. A defesa estrutural é tornar a fonte menos linear no tempo ou menos negociável. [F20]
- **Ponte oficial entre moeda e dinheiro.** O PLEX do EVE funciona como padrão-ouro do jogo e tem preços diferentes em servidores separados; a troca de gemas do GW2 cobra corte que age como dreno. O efeito disso em receita é de J4; o efeito na economia interna (nova fonte, novo dreno, teto de preço) é de J2. [F23, F38]
- **Moeda à prova de pay-to-win.** Moedas de prestígio que só se ganham e só se trocam com NPC (Karma e Glory no GW2) criam um caminho de recompensa que a compra não corrompe. [F38]
- **Economia de evento separada.** Moeda de evento gasta só na loja do evento protege a economia principal; eventos em sequência que pedem a moeda do evento anterior servem de dreno. [F33]
- **Monetização integrada ao laço.** A ementa 8DJV106 inclui microtransações integradas ao laço do sistema e a economia paralela; o curso de Utah exige monetização no modelo, nas versões de 2018 e de 2025 (na de 2025 ela é componente obrigatório do projeto, mas não aparece como tema de nenhuma semana). Em J2 isso se resume a tratar a compra como mais uma fonte ou mais um atalho no grafo e simular o efeito. [F1, F3]

## Como aparece na prática

- Ultima Online, 1997 a 2002 → o caso completo de economia que passou por três modelos (preço simulado de lojistas, laço fechado de ouro, faucet e drain), com inflação por clonagem, acumulação, vendors usados como cofre e drenos fracos. [F15, F16]
- StarCraft → feedback positivo de minerais e SCVs, deadlock quando se perdem os dois, e o dilema de investir ou acumular. [F7]
- Zelda → potes que se restauram como fonte renovável contra deadlock de itens consumíveis. [F7]
- Super Mario Bros. → moedas como recompensa e breadcrumb, com o risco de pôr uma moeda isolada numa armadilha mortal. [F7]
- Prince of Persia: The Sands of Time → areia do tempo como recurso único que o jogador decide gastar em combate ou em plataforma. [F7]
- Path of Exile → moeda que é ferramenta de crafting, consumida na troca, permitindo tirar reparo e taxa de morte. [F21]
- Team Fortress 2 → economia de escambo em que a moeda esperada não surgiu, medida com um índice de potencial de arbitragem. [F22]
- EVE Online → relatório econômico mensal com fontes, drenos, velocidade, índices encadeados e balança regional. [F23, F24]
- Guild Wars 2 → regra de nenhum laço de valor grátis, exploit de karma, desequilíbrio anunciado antes de patch e auditoria externa da economia. [F36, F37, F38]
- Diablo III → casa de leilões que esvaziou a recompensa do loot e foi desligada. [F27]
- Old School RuneScape → imposto de transação e item sink avaliados com inferência causal. [F32]
- Counter-Strike: Source → preço dinâmico semanal que produziu a Glock bomb. [F18]
- Rise of Nations, Power Grid, Puerto Rico, M.U.L.E. → preço como alavanca e mercado transparente. [F18]
- Hearthstone → taxas de crafting e desmanche assimétricas e reembolso integral depois de nerf. [F31]
- Minecraft → preço adaptativo de aldeões com demanda, reputação e desconto. [F30]
- AdVenture Capitalist, Realm Grinder, Cookie Clicker, Egg, Inc. → fórmulas de custo exponencial e de moeda de prestige. [F28, F29]
- Cozy Grove, Animal Crossing, Valheim → fontes com teto diário, recarga e âncoras de cadeia de valor. [F14]
- Dreamdale → jogadores acumulando moeda e a correção com novos upgrades e eventos como drenos. [F41]
- BazaarBot → mercado de agentes de código aberto baseado em Doran e Parberry. [F25, F26]

## Armadilhas e erros comuns

- Contar troca entre jogadores como dreno. [F17]
- Pôr só dreno de moeda e esquecer o de item, deixando a mudflation correr. [F17, F14, F20]
- Fonte exponencial com dreno linear. [F14]
- Fonte de evento sem dreno pareado: o evento inunda a economia e a receita cai depois. [F33]
- Laço de conversão que cria valor do nada, inclusive por taxas cruzadas inconsistentes. [F36, F22]
- Avanço por uso que faz o jogador produzir o que ninguém quer. [F15, F16]
- Valores de recompensa e preço espalhados no conteúdo, impossíveis de corrigir quando a moeda desvaloriza. [F16]
- Vendors e armazenamento sem custo proporcional ao valor declarado, virando cofre. [F15]
- Preço dinâmico sem limite nem amortecimento (Glock bomb). [F18]
- Corrigir preço com base em telemetria contaminada por trapaça. [F41]
- Casa de leilões ou mercado eficiente demais num jogo cuja recompensa é achar item. [F27]
- Duas fontes que alimentam o mesmo recurso indiferenciado: o jogador ignora a menos eficiente e o conteúdo dela se perde. [F14]
- Trocar um dreno de potência alta por um dreno grande de potência baixa (magnitude mimicry), que só aguenta jogo de duração fixa. [F14]
- Deadlock de recurso consumível necessário para avançar. [F7]
- Concluir de poucas rodadas de simulação. [F13]
- Simulação própria não determinística que não reproduz o mesmo resultado. [F26]
- Dupe por troca que não é atômica. [F40]

## Fora do alvo

- Preço em dinheiro real, desenho de loja, ofertas, segmentação de pagantes, LTV e gacha: são de J4; aqui só entra o efeito estrutural na economia interna.
- Curva de custo e benefício por item, transitividade, matriz de payoff e ajuste por dados de playtest: são de J3 (o sumário de Schreiber e Romero põe esses temas em capítulos próprios). [F8]
- Core loop, curva de XP e ritmo de recompensa como experiência: são de J1.
- Técnica de planilha e de Monte Carlo como ferramenta: é de H4.
- Integração do Machinations com Unity, plugin de engine, MCP e sincronização em tempo real: o dono do plano usa engine própria; vale só o formato de exportação de dados, se algum dia precisar. [F9]
- Regulação de loot box e jogo de azar: tema de J4 e de negócio.
- Economia de criptomoeda e NFT citada no handbook de Karpenko: fora do caminho de um estúdio pequeno e sem fonte técnica lida que a justifique.
- Infraestrutura de banco distribuído (Aurora DSQL, DynamoDB) do projeto de razão contábil: vale a técnica de transação e invariante, não a pilha. [F40]

## Livros e materiais para fichar

| Obra | Partes que servem | Unidades | Por que esta |
|---|---|---|---|
| Ernest Adams e Joris Dormans, *Game Mechanics: Advanced Game Design*, New Riders, 2012 | Caps. 4 (Internal Economy), 5 (Machinations), 6 (Common Mechanisms), 7 (Design Patterns), 8 (Simulating and Balancing Games), 9 (Building Economies), apêndices A e B | 1, 3, 7 | É a base conceitual citada pela árvore e a origem do Machinations; o cap. 4 foi lido na amostra da editora e cobre exatamente o vocabulário da Unidade 1. [F6, F7] |
| Ian Schreiber e Brenda Romero, *Game Balance*, CRC Press, 2021 | Caps. Economic Systems e Trading Systems (4.º e 5.º na ordem do sumário); Analytics para a Unidade 9 | 2, 4, 5, 9 | É o livro que o handbook de Karpenko chama de fonte principal da área; o sumário confirma dois capítulos inteiros de economia, e o resto do livro serve a J3. [F8, F41] |
| Daniel Cook, "Value chains", Lost Garden, 2021 | Texto inteiro | 2, 3 | Única fonte lida com tipologia de fontes e drenos e regras de casamento de potência; curta e densa. [F14] |
| Zachary Booth Simpson, "The In-game Economics of Ultima Online", 1999 | Caps. de macroeconomia e de problemas (faucets, drains, vendors, falsificação) | 2, 5 | O postmortem de economia mais citado; lido só em parte. [F15] |
| Jonathon Doran e Ian Parberry, "Emergent Economies for Role Playing Games", *International Journal of Intelligent Games & Simulation* 7(3), 2012 | Modelo, algoritmo de resolução de ofertas, experimentos de choque e seção sobre caos | 7 | Dá o algoritmo completo para quem vai escrever a própria simulação em C. [F26] |
| Anthony Pecorella, "The Math of Idle Games", partes I a III, 2016 | Partes I e III | 6 | Fórmulas fechadas de custo, compra em lote e prestige, com números de jogos reais. [F28, F29] |

## Fontes

1. Ementa oficial, Université du Québec à Chicoutimi, 8DJV106 Design de l'économie des jeux et monétisation, página vigente, https://programmes.uqac.ca/8DJV106 (lida). Componentes (recursos, fontes, drenos, trocadores, conversores), economia simples e com crafting, grafo, simulação em Machinations, exemplos StarCraft, Civilization e Minecraft, monetização no laço, economia paralela.
2. Página de curso, NYU Game Center, Economics for Game Designers, instrutor Alexander King, https://gamecenter.nyu.edu/?p=20454 (lida). Modelagem de economias, balanceamento, incentivos, teoria dos jogos, planilhas.
3. Syllabus, University of Utah, EAE 6900 Game Systems Design, Matt Anderson, 2018, https://utah.instructure.com/courses/512181/assignments/syllabus (lida). Projeto com progressão, economia, loot, combate e monetização em quatro entregas; Google Sheets.
4. Syllabus, University of Utah, EAE 6015 Paper Prototyping, Matt Anderson, primavera de 2019, https://utah.instructure.com/courses/544143/assignments/syllabus (lida). Semana 9: game economies e resource engines; semana 12: snowballing e catch-up.
5. Artigo, DigiPen, "Game design disciplines explained: systems design", 2021, https://digipen.edu/showcase/news/digipen-game-design-disciplines-explained-systems-design (lida). Economia, crafting e loot como partes de um sistema; efeito à distância.
6. Sumário de livro, Adams e Dormans, *Game Mechanics: Advanced Game Design*, 2012, https://designersnotebook.com/Books/Game_Mechanics/game_mechanics.htm (lida). Capítulos e lista de padrões do apêndice B.
7. Capítulo de amostra, Adams e Dormans, cap. 4 Internal Economy, Peachpit/Pearson, https://ptgmedia.pearsoncmg.com/images/9780321820273/samplepages/0321820274.pdf (lida; texto extraído do PDF). Recursos, entidades, quatro mecanismos, feedback, deadlock, usos por gênero.
8. Sumário de livro, Schreiber e Romero, *Game Balance*, CRC Press, 2021, https://www.routledge.com/Game-Balance/Schreiber-Romero/p/book/9781498799577 (lida). Ordem dos capítulos, incluindo Economic Systems e Trading Systems.
9. Documentação, Machinations, índice, https://machinations.io/docs/ (lida). Tipos de nó, ligações, Monte Carlo, charts, integrações.
10. Documentação, Machinations, Framework basics, https://machinations.io/docs/framework-basics (lida). Seis nós básicos, ligação de recurso e de estado, gates.
11. Documentação, Machinations, Converters and traders, https://machinations.io/docs/converters-traders (lida).
12. Documentação, Machinations, Pulling and pushing resources, https://machinations.io/docs/pulling-pushing-resources (lida).
13. Documentação, Machinations, Monte Carlo forecasts, https://machinations.io/docs/the-monte-carlo-simulations (lida).
14. Artigo de designer, Daniel Cook, "Value chains", Lost Garden, 12/12/2021, https://lostgarden.com/2021/12/12/value-chains/ (lida). Tipos de fonte e dreno, âncora, arquiteturas, falhas.
15. Artigo e palestra, Zachary Booth Simpson, "The In-game Economics of Ultima Online", 1999, apresentado na CGDC 2000, cópia em https://gwern.net/doc/economics/1999-04-07-simpson-theingameconomicsofultimaonline.html (lida em parte). Fontes e drenos do UO, falsificação, vendors, acumulação, superprodução.
16. Artigo de designer, Raph Koster, "The evolution of UO's economy", textos de 2002, página de 2014, https://www.raphkoster.com/?p=16263 (lida). Três modelos, taxa de 200 por dólar, dados estáticos, wipe.
17. Artigo, "Price Stability in MMORPG Economies", 2006, autor não identificado na página, https://www.draftymanor.com/bart/gdesign/Price%20Stability.htm (lida). Ordem de aceitação de drenos, troca não é dreno.
18. Artigo de designer, Soren Johnson, "The trials and tribulations of balancing your in-game economy", Game Developer, 2008 (reimpresso em 2013), https://www.gamedeveloper.com/design/the-trials-and-tribulations-of-balancing-your-in-game-economy (lida). Glock bomb, Rise of Nations, Power Grid, M.U.L.E.
19. Artigo, Simon Ludgate, "Virtual economic theory: how MMOs really work", Game Developer, 2010, https://gamedeveloper.com/business/virtual-economic-theory-how-mmos-really-work (lida). MIMO, vendor como piso e teto, desenhos de mercado.
20. Artigo, Simon Ludgate, "The F-words of MMOs: Faucets", Game Developer, 2011, https://gamedeveloper.com/design/the-f-words-of-mmos-faucets (lida). Tipos de fonte, gold farming, recomendações.
21. Diário de desenvolvimento, Grinding Gear Games, "Rethinking Gold as a Currency", 07/02/2011, https://pathofexile.com/forum/view-thread/55102 (lida). Moeda de escambo consumível.
22. Artigo, Yanis Varoufakis, "Arbitrage and equilibrium in the Team Fortress 2 economy", blog de economia da Valve, 2012, cópia em https://gwern.net/doc/economics/2012-varoufakis-teamfortress2arbitrage.html (lida em parte). Escambo, arbitragem, taxa de equilíbrio.
23. Relatório, CCP, "EVE Economy Update: EVE Vegas 2015 Report", https://eveonline.com/article/eve-economy-update-eve-vegas-2015-report (lida). Velocidade, índices encadeados, produção contra destruição, PLEX.
24. Relatório, CCP, Monthly Economic Report de novembro de 2024, https://concord-killmail.eveonline.com/news/view/monthly-economic-report-november-2024 (lida; só títulos dos gráficos, sem valores). Lista de indicadores.
25. Artigo, Lars Doucet, "BazaarBot: an open source economics engine", Game Developer (2013 segundo a busca), https://gamedeveloper.com/design/bazaarbot-an-open-source-economics-engine (lida). Implementação e limites do modelo de agentes.
26. Artigo acadêmico, Jonathon Doran e Ian Parberry, "Emergent Economies for Role Playing Games", *International Journal of Intelligent Games & Simulation* 7(3), 2012, https://ianparberry.com/pubs/econ.pdf (lida; texto extraído do PDF). Algoritmo, experimentos, caos.
27. Notícia, Engadget, "Diablo III's auction house 'really hurt the game'", 28/03/2013, https://www.engadget.com/2013/03/28/diablo-iiis-auction-house-really-hurt-the-game/ (lida). Declarações de Jay Wilson; data de desligamento conferida nos resultados de busca.
28. Artigo, Anthony Pecorella, "The Math of Idle Games, Part I", Game Developer, 13/10/2016, https://gamedeveloper.com/design/the-math-of-idle-games-part-i (lida). Fórmulas de custo e compra em lote.
29. Artigo, Anthony Pecorella, "The Math of Idle Games, Part III", Game Developer, https://gamedeveloper.com/design/the-math-of-idle-games-part-iii (lida). Fórmulas de prestige.
30. Wiki, Minecraft Wiki, "Trading", https://minecraft.wiki/w/Trading (lida em parte). Fórmula de preço com demanda, reputação e desconto.
31. Wiki, Hearthstone Wiki, "Crafting", https://hearthstone.wiki.gg/wiki/Crafting (lida). Valores de dust e reembolso depois de nerf.
32. Artigo acadêmico, Hogan-Hennessy, Xenopoulos e Silva, "Market Interventions in a Large-Scale Virtual Economy", arXiv:2210.07970, 2022, https://arxiv.org/abs/2210.07970 (lida; só o resumo). Efeito do imposto e do item sink no OSRS.
33. Documentação, Roblox Creator Hub, "Balance virtual economies", https://create.roblox.com/docs/en-us/production/game-design/balance-virtual-economies.md (lida). EV de evento, moeda de evento, métricas.
34. Guia, Unity, "Design a balanced in-game economy, part 3", https://unity.com/how-to/design-balanced-in-game-economy-guide-part-3 (lida). Fontes e drenos contra tempo, variáveis para teste A/B.
35. Artigo, Michael Moran, "The fundamentals of game economy design", Game Developer, 18/05/2021, https://www.gamedeveloper.com/business/the-fundamentals-of-game-economy-design (lida). Tempo como recurso, segmentos, soma zero, distribuição de riqueza.
36. Post oficial, John Smith (ArenaNet), "John Smith on the State of the Guild Wars 2 Economy", 14/09/2012, https://guildwars2.com/en/news/john-smith-on-the-state-of-the-guild-wars-2-economy/ (lida). Laço sem valor grátis, exploit de karma.
37. Post oficial, John Smith (ArenaNet), "Economy Report: Brace Yourself, Disequilibrium is Coming", 30/08/2013, https://guildwars2.com/en/news/economy-report-brace-yourself-disequilibrium-is-coming (lida).
38. Artigo, Ramin Shokrizade, "Guild Wars 2 economy review", Game Developer, 26/04/2013, https://www.gamedeveloper.com/design/guild-wars-2-economy-review (lida). Auditoria externa, taxas, moedas de prestígio.
39. Resumo de working paper, Edward Castronova, "Virtual Worlds: A First-Hand Account of Market and Society on the Cyberian Frontier", CESifo WP 618, 2001, https://ideas.repec.org/p/ces/ceswps/_618.html (lida; só o resumo). Salário e taxa de câmbio de Norrath.
40. Artigo técnico, Kaviya Kumar, "How I made item duplication impossible to represent in a game economy", DEV Community, ano não indicado, https://dev.to/kaviyakumar23/how-i-made-item-duplication-impossible-to-represent-in-a-game-economy-with-aurora-dsql-46pg (lida). Atualização condicional, razão de partidas dobradas, invariantes.
41. Artigo longo, Alex Karpenko (assina Alex Wiserax), "I designed economies for $150M games, here's my ultimate handbook", Game Developer, 15/11/2024, https://gamedeveloper.com/production/i-designed-economies-for-150m-games-here-s-my-ultimate-handbook (lida). Três pilares, fluxograma de recursos, planilha, caso de cheat, analytics.
42. Curso em blog, Ian Schreiber, *Game Balance Concepts*, "Level 10: Final Boss", 08/09/2010, https://gamebalanceconcepts.wordpress.com/ (lida em parte, pela página inicial). Economias abertas e fechadas, troca, leilões.
43. Livro, Vili Lehdonvirta e Edward Castronova, *Virtual Economies: Design and Analysis*, MIT Press, 2014 (só citada). Sumário em catálogo de biblioteca não abriu.
44. Livro, Brenda Brathwaite e Ian Schreiber, *Challenges for Game Designers*, 2009 (só citada). Sumários parciais e divergentes em catálogos; nenhum capítulo de economia confirmado.
45. Página da wiki do OSRS, "Update: Grand Exchange Tax & Item Sink", https://oldschool.runescape.wiki/w/Update:Grand_Exchange_Tax_%26_Item_Sink (só citada; HTTP 403).
46. Palestra, Chris Wilson, "Designing Path of Exile to Be Played Forever", GDC 2019 (só citada; só o anúncio apareceu na busca).
47. Syllabus, University of Utah, GAMES 6050-001 Game Systems Design, Matt Anderson, Fall 2025, https://utah.instructure.com/courses/1170619/assignments/syllabus (lida). Projeto de semestre: modelo completo de um jogo com progressão do jogador, economia, loot table, motor de combate e monetização; quatro entregas (Conceptualization, Framework, Test Content and Extrapolation, Balance and Tuning); ferramentas Google Sheets e Machinations; semana 11 "Machinations"; semana 15 "Player Effort and Economy". O corpo do syllabus usa o código EAE 6050-001.

## Sem fonte conferida

- Economia de jogo single-player premium com loja fixa (o caso mais provável do primeiro jogo do estúdio): preço de loja em função da curva de dinheiro esperado por capítulo, venda de volta com desconto, ouro sem uso no fim do jogo. As fontes lidas tratam disso só de passagem (Adams e Dormans para ação e RPG; Moran para segmentos).
- Economia de crafting com árvore de receitas profunda (como calcular o custo em tempo de um item de topo somando a árvore, e como detectar receitas dominadas). A ementa da UQAC cita crafting e o handbook de Karpenko menciona o problema de precificar uma árvore grande, mas nenhuma fonte lida dá o método.
- Formato de arquivo de dados para economia em engine própria (tabela de recursos, receitas e fontes carregada em tempo de execução), com validação automática de laços que criam valor.

## Lacunas

- O syllabus de 2025 do GAMES 6050 de Utah foi aberto depois, no endereço certo (fonte 47; a cópia do repositório trazia as URLs de dois cursos trocadas, já corrigidas). Ele confirma uma sessão de Machinations na semana 11 e "Player Effort and Economy" na semana 15, e o mesmo projeto de semestre da versão de 2018 (mesmos cinco componentes e mesmas quatro entregas, conferidos lado a lado; os tópicos das Unidades 7 e 10 agora citam as duas versões). O conteúdo de cada semana além do título não foi lido, e a página não diz se o modelo de semestre deve ser feito em Machinations ou só em planilha.
- A página da NYU para Economics for Game Designers mostra o código GAMES-UT 243 e GAMES-GT 243, enquanto o repositório registra GAMES-UT 244 (e 243 como Designing for Improvisational Play). Não resolvi a divergência; não há syllabus semana a semana público.
- Sheridan GAME21723 Game Design 5: Systems e DigiPen DES 220 Systems Design I: nenhuma ementa detalhada encontrada além do que já está em `pesquisa-curriculos/`.
- O PDF de Simpson e o post de Varoufakis foram lidos só em parte (texto muito longo, com imagens embutidas); faltaram as conclusões de ambos.
- Os sumários de *Virtual Economies* (Lehdonvirta e Castronova) e de *Challenges for Game Designers* não abriram (HTTP 403 nos catálogos). Os resultados de busca indicam que o primeiro tem capítulos sobre bens, oferta e demanda, regulação de mercado, instituições, moeda e gestão macroeconômica, mas isso não foi conferido. A árvore cita Brathwaite e Schreiber para J2; não confirmei capítulo de economia nesse livro.
- A seção "The Internal Economy" de *Fundamentals of Game Design* (Adams), citada no cap. 4 de Adams e Dormans como leitura de base, não foi aberta.
- A wiki do OSRS e a Liquipedia (taxa de mineração e saturação de trabalhadores no StarCraft II) devolveram HTTP 403. A taxa de 1% do imposto do OSRS, o teto e o aumento para 2% em 2025 apareceram só em resumos de busca.
- Sobre a existência de ouro em Path of Exile 2, as fontes da busca se contradizem; não usei esse ponto.
- O ponto de partida do modelo faucet e drain diverge entre fontes: Koster diz que o problema foi notado em 1985 no Habitat, e um comentarista atribui a origem do modelo ao UO.
- Números do handbook de Karpenko sobre receita de mobile (por exemplo, 60% da receita vinda de missões com paywall) aparecem sem fonte primária; não entraram nos tópicos.
