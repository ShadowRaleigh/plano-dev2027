# V3 Escolha do jogo pelo mercado

Alvo: Proficiência. Precisa antes: U1, I6. Detalhado em 06/12/2026.

## Escopo

V3 cobre a decisão que vem antes de qualquer página de loja, trailer ou post: qual jogo fazer, tratada como decisão de mercado. Isso inclui como o Steam define e agrupa gêneros (tags, subgêneros, combinações de tags), como ler o desempenho de um gênero sem cair no viés do sobrevivente (mediana e quartis em vez do maior sucesso, contagem de hits, gêneros "winner take all", tempo de jogo mediano), como estimar quanto venderam os jogos parecidos a partir de dados públicos (o método Boxleiter e suas correções por ano, volume, Early Access e preço) e como avaliar o apelo de uma ideia antes de jogá-la (gancho, âncora, apelo visual, a frase "X + Y", a cápsula que sinaliza o gênero). O fio do nó é a comparação: pôr duas ou mais ideias lado a lado, cada uma com o seu conjunto de 10 a 20 jogos comparáveis, e escolher com base no que esses jogos fizeram, não no gosto.

O nó termina onde os vizinhos começam. U1 cobre modelos de negócio e o tamanho do mercado como um todo (o setor, as plataformas, o método de dimensionar mercado); V3 usa esses números só para comparar ideias entre si. I6 dá o método de análise crítica de um jogo; V3 aplica esse método aos jogos comparáveis para achar os ganchos deles. I5 cuida de quem é o jogador e do que ele busca; V3 trata o público como mercado (quantos são, quantos jogos compram). J4 decide preço e modelo de receita; aqui o preço só entra como variável que muda a chance de sucesso de um comparável. V1 monta a página, as tags efetivas, a cápsula e a demo; V3 só usa as tags e a cápsula como teste de clareza da ideia. V7 lê as métricas de um jogo já publicado; U3 faz a planilha de custo; P1 corta o escopo. M2 faz o playtest que mede se o jogo é bom, que é a outra metade da validação.

Proficiência pede avaliar. Na prática, o dono do plano precisa conseguir: pegar duas ideias suas, montar para cada uma a lista de jogos parecidos, estimar com faixa (baixa, média, alta) quanto esses jogos venderam e renderam líquido, dizer se o gênero tem audiência larga ou concentrada num vencedor, escrever o gancho e a âncora de cada ideia e dizer se cabem numa cápsula, cruzar tudo com o que ele consegue construir na engine própria em C, e defender a escolha com os números e as fontes. Os valores de mercado abaixo (contagens de lançamentos, medianas, multiplicadores, rankings de gênero) valem na data da conferência, 06/12/2026, e cada um leva a data do estudo de origem; são estimativas de terceiros, porque a Valve não publica vendas.

## Tópicos

### Unidade 1: O tipo de jogo como a maior decisão de marketing

- **A tese e de onde ela vem.** Zukowski afirma que o tipo de jogo é a decisão de marketing mais importante e que, uma vez fixados gênero e estilo de arte, o resto (horário de post, hashtags, subreddits) pesa muito menos; ele baseia isso no acompanhamento de três anos de desempenho de gêneros no Steam, que achou estável de ano para ano. [F3, F7]
- **Tarde demais quando o jogo está pronto.** Na entrevista à Unity, Zukowski diz que escolher o tipo de jogo é a primeira decisão de marketing e que esperar o jogo ficar pronto para pensar em marketing é "too late". A palestra de Pitcher na GDC 2026 parte da mesma premissa: o marketing começa no game design, não no TikTok nem no Discord. [F7, F8]
- **Algoritmo como canal principal.** No caso Tyroller, a Discovery Queue respondeu por mais de 50% das visitas à página nos dias de lançamento examinados, e Thronefall recebeu muito mais tráfego dela do que Will You Snail?; a conclusão de Zukowski é que jogo fora dos gêneros preferidos do Steam rende menos independentemente da promoção. Ele mesmo avisa que é estudo qualitativo de um só desenvolvedor. [F5]
- **O mesmo autor, três jogos, três resultados.** Tyroller lançou ISLANDERS (cerca de 20 mil wishlists no lançamento), Will You Snail? (cerca de 60 mil) e Thronefall (cerca de 200 mil), com o mesmo canal de YouTube por trás; a diferença é atribuída ao gênero ("platformer tax" contra o "crafty-buildy-strategy" que o Steam prefere). É o caso controlado mais próximo de um experimento que as fontes trazem. [F5, F2]
- **Gênero também decide o custo do erro.** Weinbaum conclui, depois de analisar tags por faixa de receita, que tipo de jogo e demanda de mercado pesam mais para recuperar o custo do que as outras decisões de marketing, mas adverte que dado de tag serve mais para entender do que para escolher projeto sozinho. [F12]

### Unidade 2: Como o Steam define um gênero

- **Tag é a unidade de gênero no Steam.** A documentação do Steamworks divide as tags em gênero (supergênero, gênero e, sobretudo, o subgênero mais específico), propriedades visuais (2D, 2.5D, 3D, câmera, estilo visual), temas e humores, e features. Uma ideia precisa ser descrita nessas quatro camadas para ser comparada com outras. [F18]
- **Quais tags contam.** Só as 20 tags de maior peso aparecem e são usadas para visibilidade; alguns filtros priorizam as 15 primeiras; o mínimo antes do lançamento é 5. As 20 primeiras decidem quais jogos o Steam considera parecidos ("More Like This"), e a sobreposição de várias tags pesa mais que a ordem. [F18]
- **Tag rara pesa mais.** O Steamworks diz que "Action" quase não influencia e que uma tag específica como "Party-Based RPG" influencia mais. Para V3 isso quer dizer que o vizinho de mercado de uma ideia é definido pelas tags específicas, não pelo supergênero. [F18]
- **Gênero como combinação de tags.** Na análise de 2022, Zukowski definiu couch co-op como Casual + Co-op + Funny + Multiplayer + Party Game, e simulação/gestão como Simulator + Management; Weinbaum descartou tags com menos de 30 títulos (amostra pequena) e com mais de 2.000 (vagas demais), e chamou a tag "indie" de quase inútil. Montar o conjunto de comparáveis é escolher essa combinação. [F3, F12]
- **Tag exclusiva contra tag sobreposta.** A GameDiscoverCo, para medir participação de receita, atribuiu a cada jogo um só gênero e um só subgênero, porque as tags sobrepostas do Steam tornam a participação de mercado ilegível; o próprio Carless admite que a atribuição é imperfeita. Saber qual dos dois recortes um estudo usou muda a leitura do número. [F14]

### Unidade 3: Ler o desempenho de um gênero

- **Mediana e quartis, não o maior sucesso.** Zukowski compara gêneros por mediana, quartis e o 1% do topo, e usa o argumento do avião (viés do sobrevivente) contra a anedota do grande sucesso. A pergunta é quanto vende o jogo típico do gênero, não quanto vendeu o melhor. [F3]
- **Gênero "winner take all".** É o gênero em que um ou dois jogos concentram o público e poucos outros mantêm base fiel. Battle Royale é o exemplo: 1% do topo muito alto, mediana e quartil inferior no fundo; VR, FPS e plataforma 3D mostram padrão parecido. [F3, F4]
- **Audiência que compra muitos jogos.** Clark distingue mercado de jogadores "polyamorous" (jogam muitos jogos, entrada mais fácil) de "monogamous" (ficam num jogo só, como MOBA, entrada difícil). Zukowski diz o mesmo com outros termos: roguelike deckbuilder, visual novel, couch co-op e 4X têm fãs que experimentam vários jogos do gênero. [F19, F3]
- **Contagem de hits como medida de largura.** Na análise de 2025, Zukowski define hit como jogo com pelo menos 1.000 reviews (dados VGInsights de 04/01/2026): de 20.282 lançamentos, 608 chegaram lá, 520 depois de filtrar IP famosa e jogos só em chinês. O topo por número de hits: Narrative 51, Simulation 43, Horror 39, RPG 28, Idle/Incremental 27, Roguelike 22, Sexual content 21, Multiplayer Shooter 21, Shooter 21, Management 19. Ele recomenda escolher pelo número de hits, não pelo maior faturamento. [F4]
- **Os gêneros mudam devagar.** Nove dos dez gêneros do topo de 2025 já estavam no topo de 2024 (Multiplayer Shooter entrou, Open World Survival Craft saiu); em 2022 Zukowski já dizia que apostar num plataforma esperando o gênero crescer é como tentar um "inside straight" no pôquer. [F4, F3]
- **Gêneros que os indies fazem e o Steam não compra.** Pela análise de 2019 a 2022 (32.202 jogos indie, 18.563 com mais de 10 reviews), plataforma 2D e 3D, VR, FPS, shoot 'em up e tower defense vendem pouco mesmo no 1% do topo; puzzle aparece como gênero com oferta demais. Roguelike deckbuilder tinha só 99 lançamentos em três anos e superava 4X na mediana. [F3]
- **Participação de receita não é chance de entrada.** Entre jogos que passaram de US$ 1 milhão, Action tem 58,37% da receita do Steam, RPG 17,11%, Strategy 13,97% e Simulation 9,76%, mas Arena Shooter, Battle Royale e Hero Shooter somam só 29 jogos acima de US$ 1 milhão na história; Action Roguelike (104 jogos, mais de 70 desde 2020), Psychological Horror (44) e JRPG (121) mostram largura maior. O próprio Carless avisa que o recorte acima de US$ 1 milhão esconde os milhares de concorrentes pequenos. [F14]
- **Taxa de acerto por gênero (estudo de 2026).** O relatório da We Love It, com cerca de 100 mil jogos e receita estimada por multiplicador de reviews (20x, 35x e 50x), põe Sandbox em primeiro, com 27,4% dos jogos acima de US$ 100 mil, seguido por visual novel, simulação, RPG e horror em receita estimada; plataforma 2D e 3D, arcade e hidden object ficam por último. Li o estudo só por cobertura de imprensa. [F17]
- **Tempo de jogo mediano como sinal do gênero.** Pelo Time Played Explorer da GameDiscoverCo (agosto de 2025): JRPG tem a maior mediana (7,5 h), Grand Strategy a maior média (29,1 h); Metroidvania fica em 3,5 h, Puzzle Platformer em 2,3 h, Twin-Stick Shooter em 2,2 h. Carless liga isso ao custo: gênero de entrada barata tende a ter tempo de jogo menor, e diz que não é recomendação para fazer só os gêneros do topo. [F15]

### Unidade 4: Estimar as vendas dos jogos parecidos

- **O método Boxleiter.** Como o Steam não publica vendas, estimam-se unidades multiplicando o número de reviews (o total "All Reviews" da página) por um fator. Birkett, em 2018, achou média 82x e mediana 77x em mais de 50 jogos, com faixa de cerca de 30x a 150x; só 8 pontos eram de 2017 (média 63x), e ele mesmo escreveu que não se deve tomar decisão de negócio com aquilo. [F9]
- **O fator caiu com o tempo, e por quê.** O "NB number" de Carless (2020, 237 jogos): média 63, mediana 58, 80% do meio entre 25 e 100; jogos lançados em 2020 com mediana 38. A causa apontada é o pedido de review que o Steam passou a mostrar no fim de outubro de 2019, depois de 2 a 3 horas de jogo, o que aumentou reviews por venda. Clone Drone in the Danger Zone mostra o efeito: 67 de 2017 a 2019, 14 só em 2020. [F10]
- **Fator por volume de vendas.** Na pesquisa de cerca de 200 jogos de 2020 a 2022, a mediana do fator foi 20x abaixo de 1.000 unidades, 36x de 1.000 a 9.999, 49x de 10.000 a 49.999, 59x de 50.000 a 99.999 e 48x acima de 100 mil; a mediana geral de 2022 ficou em 29x. Jogo em Early Access recebe de 20% a 30% menos reviews por venda, e Carless sugere somar 25% ao fator. [F11]
- **Valores de praticante que divergem.** Para a mesma conta, Weinbaum (2019) usa 50x, Zukowski no caso Tyroller usa 50x, o estudo We Love It usa 35x como padrão e Carless dá mediana de 29x para 2022; Peglin mostrou 74 vendas por review na primeira semana. O mais conservador para estimar vendas de um comparável é o menor fator (cerca de 20x a 30x para jogo pequeno recente); a estimativa honesta é uma faixa, não um número. [F12, F5, F17, F11, F6]
- **Da unidade à receita líquida.** Weinbaum multiplica unidades × preço de lista nos EUA × 0,38, onde 0,38 sai de IVA (0,93), reembolsos (0,92), preço regional médio (0,8), desconto médio (0,8) e corte da loja (0,7); Carless estima que o desenvolvedor fica com 30% a 50% do bruto otimista. Clark avisa a mesma coisa: não multiplicar dono por preço, porque desconto e bundle comem a receita. [F12, F10, F19]
- **Curva de vendas no tempo.** Para comparar um jogo de três meses com um de três anos, Weinbaum projeta a receita vitalícia por uma curva acumulada: 13% na primeira semana, 33% em três meses, 58% em um ano, 75% em dois, 87% em três, 95% em quatro e 100% em cinco; ele diz que a curva é menos verificada depois do primeiro ano e que a estimativa final pode ficar entre 50% e 300% do real. [F12]
- **Quando o multiplicador falha.** Jogo muito popular começa com fator alto e converge para perto de 60x porque as reviews demoram 5 a 7 dias para alcançar as vendas; Elden Ring teve 1 review a cada 20 a 25 jogadores contra o mais comum 1 a cada 50 a 60; jogos com mais de 90% de aprovação talvez tenham fator menor (suspeita, não prova); jogos free-to-play foram tirados como outliers. A varredura de perfis (SteamSpy) piorou desde que perfis ficaram privados por padrão em abril de 2018 e com chaves do Humble Choice. [F11, F10]

### Unidade 5: O tamanho da concorrência

- **Volume de lançamentos.** Cerca de 18.900 jogos no Steam em 2024 segundo a SteamDB citada pela GameDiscoverCo, e 20.282 em 2025 pela contagem de Zukowski com dados VGInsights; a Codecks compara com cerca de 7.000 em 2014. Toda ideia compete com essa oferta, e a pergunta de V3 é em que parte dela a ideia cai. [F13, F4, F23]
- **A forma da distribuição.** Para os jogos lançados em 2024, receita bruta até 01/01/2025: o 100º lugar fez US$ 5 milhões, o 500º US$ 457 mil, o 1.000º US$ 118 mil e o 2.500º cerca de US$ 11 mil, o que já é o topo de 13% dos lançamentos. [F13]
- **A mediana real é minúscula.** A Gamalytic estimou mediana de receita de US$ 249 para jogos de 2025 (até 21 de outubro) e US$ 222 para 2024; 66% dos jogos de 2025 ganharam menos de US$ 1.000, 47,5% venderam menos de 100 cópias, 1,8% passou de 100 mil cópias e cerca de 40% não recuperou a taxa de US$ 100. A comparação de ideias, portanto, é entre chances de sair da mediana, não entre faturamentos esperados. [F16]
- **Preço muda a chance do comparável.** Entre os jogos de 2024 com mais de 1.000 cópias, a chance de chegar ao Top 250 (cerca de US$ 1,43 milhão bruto) foi 1,7% abaixo de US$ 5, 3,4% entre US$ 10 e 14,99, 6,3% entre US$ 15 e 19,99, 19,2% entre US$ 20 e 29,99 e 62% acima de US$ 40; só uns dois jogos de US$ 40 ou mais saem por semana. Ao montar comparáveis, a faixa de preço tem de bater com a da ideia. [F13]

### Unidade 6: Gancho, âncora e apelo

- **Gancho segundo Clark.** Gancho é a informação sobre o jogo que faz alguém querer experimentá-lo ou falar dele, e funciona antes de a pessoa jogar; Clark pede avaliar quantidade e qualidade dos ganchos e, idealmente, tornar única cada faceta (jogabilidade, arte, áudio, nome, história, equipe). Em Crypt of the NecroDancer ele lista o nome-trocadilho, o conceito roguelike de ritmo, o compositor conhecido, a pixel art e o tapete de dança na PAX. [F19]
- **Âncora: o familiar que deixa comprar.** Logan define o gancho como a coisa nova e a âncora como o design seguro que o jogador reconhece: em Shadow of Mordor o Nemesis System é o gancho e o combate no molde de Arkham e Assassin's Creed é a âncora; "roguelite brawler" e "soulslike metroidvania" comunicam a âncora em duas palavras. Brown cita Arco como exemplo de ideia original demais que vendeu mal. [F20, F22]
- **A fórmula X + Y.** Peglin se vendia na página como "Peggle and Slay the Spire" e Zukowski diz que esse enquadramento funcionou; Brown dá "Minecraft, but underwater" (Subnautica) como ideia de trocar o tema de um jogo existente. Clark adverte o outro lado: "jogo X, mas melhor" ou "jogo X, mas no espaço" não basta. [F6, F22, F19]
- **Mash-up corta o público.** Para Clark, o mercado real de uma mistura de gêneros é a interseção dos dois públicos: atrai fãs dos dois, mas exclui quem não gosta de um deles. Ele achou que NecroDancer seria lucrativo e não um sucesso garantido justamente pela confusão de gênero. [F19]
- **Apelo antes de jogar.** Brown, citando Tyroller, separa apelo (fantasia, exploração, brinquedo, desafio, comédia, nostalgia) como o que atrai antes de a pessoa jogar; os testes rápidos são escrever uma manchete de notícia sobre o jogo e imaginar o trailer, a página e a cápsula. Lucas Pope, citado no mesmo texto, sugere que se não dá para imaginar um trailer legal, a ideia talvez não valha a pena. [F22]
- **A cápsula diz o gênero em segundos.** Zukowski diz que a página precisa mostrar o tipo de jogo de relance, que o jogador decide nos primeiros segundos e que a cápsula sinaliza gênero por pistas visuais (o martelo que sugere construção). Uma ideia cujo gênero não cabe numa cápsula carrega desvantagem antes da primeira linha de código. [F7]
- **Gancho e mercado se compensam.** Clark: um mercado grande sustenta jogo com gancho mais fraco; mercado pequeno ou "monogâmico" exige gancho muito forte. Isso é o que permite pôr duas ideias na mesma régua. [F19]

### Unidade 7: Comparar e escolher

- **O procedimento de Clark.** Achar os 10 a 20 jogos mais próximos do design, jogar todos, examinar os ganchos de cada um e estudar as vendas, incluindo os que venderam mal, até conseguir explicar por que cada um vendeu o que vendeu; depois perguntar se há fãs suficientes e se até o mais vendido ganhou o bastante, e se a concorrência está entrincheirada (MOBA) ou se os jogadores seguem adiante depois de 5 a 20 horas. [F19]
- **Os cinco filtros.** Clark só segue uma ideia com ganchos fortes, mercado viável, facilidade de promoção, entusiasmo do desenvolvedor e habilidade e recursos para construir, e estima que 99% das ideias ficam aquém; o conselho é não começar a produção antes. O registro dele: 10 jogos desde 2004, 8 lucrativos ou no zero a zero, 3 acima de US$ 1 milhão bruto. [F19]
- **Os três círculos de Birkett.** Jogos que você quer fazer, jogos que você consegue fazer (técnica, orçamento, tempo) e jogos com mercado, seguidos de análise de risco: tempo, custo, receita realista e o que fazer se estourar prazo. Ele tinha um documento de cerca de 150 ideias; o problema é filtrar, não gerar. [F21]
- **Consegue fazer? A regra do protótipo.** Pela regra de Tyroller citada por Brown, protótipo de jogabilidade que leva um ou dois dias sugere projeto de um ou dois anos; se leva duas semanas, o projeto é muito longo. No caminho do dono do plano, o círculo "consigo fazer" inclui o que a engine própria em C já sabe fazer, o que pesa contra gêneros que exigem 3D pesado, rede ou muitos assets. [F22, F1]
- **Testar o gancho com comportamento.** Clark manda testar ganchos cedo com teaser e demo em evento e julgar pelo que as pessoas fazem (aglomerar no estande, voltar, pagar), não pelo que dizem. A Codecks separa o que se testa sem código (gênero, tema, público, estilo visual) do que só o protótipo testa (qualidade), e lista screenshots falsos, trailer de mentira, arte conceitual em rede social e página no Steam cedo. [F19, F23]
- **Comparar conceitos ao mesmo tempo.** A Codecks recomenda testar vários conceitos em paralelo para ter referência (500 curtidas contra 100) e procurar diferenças de 100% a 1000%, não de poucos por cento; wishlist isolada é sinal fraco, e só no agregado confirma interesse. [F23]
- **Sinais de desejo depois do protótipo.** No caso Peglin: demo no ar por cerca de dois anos com tempo de jogo mediano de 67 minutos contra 25 da mediana da pesquisa de Zukowski, fãs fazendo mod da demo e pedindo conteúdo, streamers voltando a jogar. Se esses sinais não aparecem mesmo com marketing normal, Zukowski sugere lançar e passar ao próximo projeto. [F6]
- **O caso Pitcher.** Pitcher passou de um jogo fracassado a outro com mais de 20 publishers fazendo contato, desenhando o jogo com um mercado em mente e usando pesquisa de mercado para gerar a ideia; a sessão promete maneiras de avaliar uma ideia, mas só li a descrição. [F8]

## Como aparece na prática

- **Tyroller, ISLANDERS, Will You Snail? e Thronefall** → o mesmo desenvolvedor e o mesmo canal produzem 20 mil, 60 mil e 200 mil wishlists conforme o gênero; Will You Snail? levou cerca de 4 anos-pessoa e teve o pior resultado. [F5]
- **Peglin** → 80.204 unidades e US$ 1.049.413 brutos na primeira semana, 76 mil wishlists no lançamento e conversão de 38%; a escolha "Peggle + roguelike" e a demo longa explicam mais que a campanha. [F6]
- **Crypt of the NecroDancer e Darkest Dungeon** → Clark previu antes do lançamento que Darkest Dungeon faria o dobro de NecroDancer e diz que os dados do SteamSpy confirmaram; é o exercício de prever vendas por ganchos e conferir depois. [F19]
- **Clone Drone in the Danger Zone** → o fator de reviews caiu de 67 para 14 depois que o Steam passou a pedir review; mostra que o multiplicador depende do ano. [F10]
- **The Wandering Village** → 100 mil cópias na primeira semana com 1.148 reviews, cerca de 87x, bem acima da mediana; jogo quente começa com fator alto. [F11]
- **Battle Royale** → o 1% do topo é altíssimo e a mediana está no fundo; é o gênero exemplo de "winner take all" em 2022 e de novo em 2026. [F3, F4]
- **Visual novels chinesas em 2025** → boa parte do crescimento de Narrative em hits veio de FMV traduzidos do chinês; contagem de hits por tag pode mudar por um fluxo de oferta, não por demanda nova. [F4]

## Armadilhas e erros comuns

- Julgar um gênero pelo maior sucesso dele em vez da mediana e dos quartis (viés do sobrevivente). [F3]
- Escolher plataforma 2D, puzzle ou shoot 'em up por gosto pessoal sem olhar que estão entre os gêneros mais feitos e menos comprados no Steam. [F3, F5]
- Usar um multiplicador de reviews antigo (77x de 2018) para jogos recentes e superestimar as vendas em duas vezes ou mais. [F9, F10, F11]
- Multiplicar unidades por preço de lista e chamar de receita, ignorando desconto, preço regional, reembolso, IVA e corte da loja. [F12, F19]
- Comparar a ideia só com os comparáveis que venderam bem; Clark pede incluir os que venderam mal e explicar a diferença. [F19]
- Usar a tag "indie" ou uma supertag como "Action" para definir o mercado, quando o Steam pesa as tags específicas. [F12, F18]
- Gancho original demais, sem âncora, que o público não entende (Arco). [F22, F20]
- "Jogo X, mas melhor" sem gancho próprio. [F19]
- Ler participação de receita de um gênero como chance de entrada, quando poucos jogos antigos dominam a receita. [F14]
- Confiar em curtidas e opiniões em vez de comportamento; avaliar um conceito sozinho, sem outro para comparar. [F19, F23]

## Fora do alvo

- Dimensionamento de mercado total, modelos de negócio, plataformas além do Steam: U1.
- Método de análise crítica de um jogo (o diário, separar o que o jogo faz do gosto): I6.
- Pesquisa de quem é o jogador e playtest para medir qualidade: I5 e M2.
- Preço, desconto e modelo de receita como decisão: J4; custo do projeto e preço justificado pelo custo: U3.
- Montar a página, escolher as tags efetivas, cápsula, trailer, demo e festival: V1 e V2.
- Ler wishlists, conversão e retenção do próprio jogo depois de publicado: V7.
- Uso de streamers e imprensa como canal: V4.
- Corte de escopo e estimativa de prazo: P1.

## Livros e materiais para fichar

| Obra | Capítulos ou partes | Unidades | Por que esta |
|---|---|---|---|
| Ryan Clark, "What Makes an Indie Hit?: How to Choose the Right Design", Game Developer, 2015 | texto inteiro | 6, 7 | É o único procedimento passo a passo de escolha de design por mercado que achei, de quem tem histórico de jogos lucrativos. |
| Chris Zukowski, How To Market A Game: posts de gênero de 2022 e de 2025, caso Tyroller (2024), caso Peglin (2022) | os quatro posts | 1, 3, 7 | Dados anuais de gênero com método declarado e casos com números. |
| GameDiscoverCo (Simon Carless): "Steam sales estimates" (2022), "shape of the PC market" (2025), "Which genres have ruled Steam" (2025), playtime por gênero (2025) | partes abertas; o resto é pago | 3, 4, 5 | Melhor fonte de multiplicadores e de distribuição de receita, com amostra declarada. |
| Danny Weinbaum, "Genre viability on Steam", Game Developer, 2019 | texto inteiro; planilhas não abertas | 2, 4 | Única fonte com o fator de receita líquida decomposto e curva de vendas no tempo. |
| Steamworks, documentação de tags | página inteira | 2 | Regra oficial de como o Steam agrupa jogos parecidos. |
| Mark Brown, "How to find amazing game ideas", Game Maker's Toolkit, 2025 | texto inteiro | 6, 7 | Junta gancho, âncora, apelo e a regra do protótipo de Tyroller num texto só. |
| Joost van Dreunen, *One Up* | sumário não aberto | (U1) | Material da árvore para U1; não conferi se cobre escolha de gênero. |

## Fontes

F1. Repositório: `arvore-de-habilidades.md` (linhas de V3, U1, I6 e vizinhos), `lista-de-requisitos.md` (V3 com asterisco em Proficiência), `pesquisa-curriculos/00-mapa-de-requisitos.md` (V3: gênero e apelo visual, base em dados de praticantes e palestra da GDC 2026). (lida pela cópia do repositório)

F2. `pesquisa-curriculos/marketing-e-comunidade.md`, coleta de 27/11/2026: caso Tyroller, tabela de tópicos ("Design do jogo como marketing"), Pitcher. (lida pela cópia do repositório; arquivo inteiro)

F3. Chris Zukowski, "What genres are popular on Steam in 2022", How To Market A Game, 18/04/2022 (atualizado 24/04/2022). https://howtomarketagame.com/2022/04/18/what-genres-are-popular-on-steam-in-2022/ — método (VGInsights, 32.202 jogos indie, filtro de 10 reviews), gêneros fortes e fracos, winner take all, definição de couch co-op por tags. (lida; página inteira em resumo da ferramenta; os valores de mediana estão só nos gráficos; conferida em 06/12/2026)

F4. Chris Zukowski, "What the hell happened in 2025", How To Market A Game, 27/01/2026. https://howtomarketagame.com/2026/01/27/what-the-hell-happened-in-2025/ — definição de hit (1.000 reviews), 20.282 lançamentos, 608 e 520 hits, top 10 de gêneros com contagens. (lida; página inteira em resumo; conferida em 06/12/2026)

F5. Chris Zukowski, "What Jonas Tyroller's games reveal about the Steam algorithm", 07/10/2024. https://howtomarketagame.com/2024/10/07/what-jonas-tyrollers-games-reveal-about-the-steam-algorithm/ — tabela dos três jogos, Discovery Queue acima de 50%, "platformer tax", regra de 50 vendas por review. (lida; página inteira em resumo)

F6. Chris Zukowski, "How Peglin made $1,049,413 in 1 week", 04/05/2022. https://howtomarketagame.com/2022/05/04/how-peglin-made-1049413-in-1-week/ — números de vendas, wishlists, conversão, 74 vendas por review, demo com 67 min de mediana, "Peggle and Slay the Spire". (lida; página inteira em resumo)

F7. Michael Saver (Unity), "5 tips & strategies for marketing indie games", 22/05/2025, com entrevista de Chris Zukowski. https://unity.com/blog/tips-strategies-for-marketing-indie-games — tipo de jogo como primeira decisão, "too late", cápsula que sinaliza gênero, decisão em segundos. (lida; página inteira em resumo)

F8. GDC Vault, sessão "Influencing Fandom: Making Games That Market Themselves", Emily Pitcher, GDC 2026, track Discovery & Marketing. https://gdcvault.com/play/1035721/Influencing-Fandom-Making-Games-That — descrição da sessão. (lida; só a descrição, vídeo não visto; a página de programação em schedule.gdconf.com deu 403)

F9. Jake Birkett, "Using Steam reviews to estimate sales", Game Developer, 04/05/2018. https://www.gamedeveloper.com/business/using-steam-reviews-to-estimate-sales — fator 82x/77x, faixa 30x a 150x, amostra de mais de 50 jogos, variação por gênero como especulação. (lida; página inteira em resumo)

F10. Simon Carless, "How that game sold on Steam, using the 'NB number'", Game Developer, 03/08/2020. https://www.gamedeveloper.com/business/how-that-game-sold-on-steam-using-the-nb-number-2 — 237 jogos, médias por ano de lançamento, efeito do pedido de review de outubro de 2019, Clone Drone, parcela do desenvolvedor de 30% a 50%. (lida; página inteira em resumo)

F11. Simon Carless, "Steam sales estimates: why game popularity matters!", GameDiscoverCo, 14/11/2022. https://newsletter.gamediscover.co/p/steam-sales-estimates-why-game-popularity — fator por faixa de volume, Early Access +25%, The Wandering Village, Elden Ring, limites da varredura de perfis. (lida; parte aberta)

F12. Danny Weinbaum, "Genre viability on Steam and other trends — an analysis using review count", Game Developer, 15/11/2019. https://www.gamedeveloper.com/business/genre-viability-on-steam-and-other-trends---an-analysis-using-review-count — fator 50x, fator líquido 0,38 decomposto, curva de vendas, filtros de tags, tag "indie". (lida; texto inteiro em resumo; planilhas e gráficos não abertos)

F13. Simon Carless, "The 'shape' of the PC new game market in 2024", GameDiscoverCo, 18/02/2025. https://newsletter.gamediscover.co/p/the-shape-of-the-pc-new-game-market — 18.900 lançamentos, receita por posição, chance de Top 250 por faixa de preço. (lida; parte aberta; conferida em 06/12/2026)

F14. Simon Carless, "Which genres have 'ruled' Steam? A new view!", GameDiscoverCo, 27/06/2025. https://newsletter.gamediscover.co/p/which-genres-have-ruled-steam-a-new — participação de receita por gênero e subgênero entre jogos acima de US$ 1 milhão, tag exclusiva. (lida; parte aberta, marcada como paga)

F15. Simon Carless, "Which game genres get the most playtime?", GameDiscoverCo, 01/08/2025. https://newsletter.gamediscover.co/p/which-game-genres-get-the-most-playtime — mediana e média de horas por gênero. (lida; parte aberta)

F16. Theodore McKenzie, "Analysts report drop in game revenue on Steam despite growing number of releases", 80.lv, 22/10/2025, sobre análise da Gamalytic. https://80.lv/articles/analysts-report-drop-in-game-revenue-on-steam-despite-growing-number-of-releases — mediana de US$ 249 (2025) e US$ 222 (2024), distribuição de receita e de cópias. (lida; página inteira em resumo; fonte secundária)

F17. Boris Piletskiy, matéria da IXBT Games sobre o relatório de receita do Steam da We Love It, 24/08/2026. https://ixbt.games/en/news/2026/08/24/430121-ne-vyzivanie-issledovateli-steam-opredelili-samyi-doxodnyi-zanr-igr.html — cerca de 100 mil jogos, multiplicadores 20x/35x/50x, Sandbox com 27,4% acima de US$ 100 mil, gêneros piores. (lida; página inteira em resumo; fonte secundária)

F18. Valve, Steamworks, documentação "Steam Tags". https://partner.steamgames.com/doc/store/tags — mínimo de 5 tags, 20 visíveis, 15 em filtros, categorias, peso de tag rara, "More Like This". (lida; página inteira em resumo; sem data de atualização visível; conferida em 06/12/2026)

F19. Ryan Clark, "What Makes an Indie Hit?: How to Choose the Right Design", Game Developer, 17/09/2015. https://www.gamedeveloper.com/business/what-makes-an-indie-hit-how-to-choose-the-right-design — três passos, ganchos, mercado polyamorous/monogamous, 10 a 20 comparáveis, mash-up, cinco critérios, NecroDancer e Darkest Dungeon, histórico do autor. (lida; página inteira em resumo)

F20. David Logan, "Indie Insights: Hooks and Anchors", Game Developer, 09/12/2020. https://www.gamedeveloper.com/business/indie-insights-hooks-and-anchors — definições e exemplos de gancho e âncora. (lida; página inteira em resumo)

F21. Jake Birkett, "How to choose what game to make next", Game Developer, 08/10/2018. https://www.gamedeveloper.com/business/how-to-choose-what-game-to-make-next-2 — três círculos e análise de risco. (lida; página inteira em resumo)

F22. Mark Brown, "How to find amazing game ideas", Game Maker's Toolkit (Substack), 25/02/2025. https://gmtk.substack.com/p/how-to-find-amazing-game-ideas — fontes de ideias, gancho, âncora, apelo, regra do protótipo de Tyroller, Arco, Lucas Pope. (lida; página inteira em resumo)

F23. Riad (Codecks), "How to Validate Your Game Idea Before You Build It", 08/10/2025. https://www.codecks.io/blog/2025/how-to-validate-your-game-idea-before-you-build-it — testes de comercialidade sem código, comparar conceitos, diferenças de 100% a 1000%, 7.000 contra 18.000 lançamentos. (lida; página inteira em resumo)

F24. Ryan Clark, "How to Consistently Make Profitable Indie Games", GDC Vault 1023685. (só citada; apareceu em busca, não abri)

## Sem fonte conferida

- Efeito do mercado brasileiro e da língua portuguesa na escolha do gênero (qual gênero o jogador brasileiro compra mais no Steam, peso da localização em chinês simplificado). Não achei fonte nesta rodada.
- Comparação de gêneros fora do Steam (itch.io, consoles, mobile) para a mesma ideia.

## Lacunas

- O limite de buscas na web da sessão acabou no meio da pesquisa; ficaram sem busca: entrevistas e textos de Emily Pitcher além da descrição da GDC, o post de Zukowski sobre testar ideias antes de construir, a metodologia publicada da VGInsights e da Gamalytic, e dados de gênero para o Brasil.
- O vídeo da palestra de Pitcher (GDC 2026) e a palestra de Clark na GDC não foram vistos; só descrições.
- A página de metodologia da VGInsights (wp.vginsights.com) não resolveu o endereço; a matéria da PC Gamer sobre o relatório We Love It não abriu (limite da ferramenta) e a da Automaton chegou truncada.
- O relatório We Love It foi lido só por cobertura de imprensa. A taxa de acerto do Sandbox aparece como 27,4% na IXBT e, em resultados de busca não abertos, como 27,3% e 27,6% em outros veículos; não confirmei qual valor está no relatório. A definição de "hit rate" (participação acima de US$ 100 mil) vem só da IXBT.
- Multiplicadores de reviews divergem entre fontes: 77x (Birkett, 2018), 58x (Carless, 2020, todos os anos), 38x (jogos de 2020), 29x (mediana de 2022), 35x (We Love It), 50x (Weinbaum e Zukowski). O mais conservador para jogo pequeno recente é o menor (cerca de 20x a 30x, F11). Nenhuma fonte aberta publica multiplicador de 2024 ou 2025.
- Contagem de lançamentos de 2025: 20.282 (Zukowski, dados VGInsights de janeiro de 2026) contra a análise da Gamalytic feita até 21/10/2025, que não dá contagem. Os dois não se contradizem, mas não medem o mesmo período.
- Todos os números de vendas são estimativas de terceiros a partir de reviews, porque a Valve não publica vendas; amostras de pesquisa de Carless e Zukowski são voluntárias.
- Nenhuma ementa universitária aberta trata a escolha do jogo por mercado como tópico; o mapa de requisitos já registrava que a base é de praticantes.
- Não abri o sumário de nenhum livro-texto para este nó.
