# V1 Página de loja, wishlists, demo, festivais

Alvo: Proficiência. Precisa antes: U7, O1. Detalhado em 06/12/2026.

## Escopo

V1 cobre a vitrine do jogo antes do lançamento e o que alimenta essa vitrine: a página da Steam (cápsulas, screenshots, trailers, short description, "About This Game", tags, localização da página, anúncios), a wishlist como mecanismo (o que conta, o que dispara notificação, o que ela prevê e o que deixou de prever), a demo como produto separado (app próprio, página própria ou não, feedback, quanto tempo fica no ar, o que a engine precisa fazer para ela) e os festivais (Steam Next Fest, festivais temáticos e de terceiros com destaque na Steam, festivais fora da Steam). O centro é a Steam porque é a loja do critério de graduação ("publicou a página de um jogo e acompanhou as wishlists"); outras lojas ficam fora. O mapa cita o Cologne Game Lab, onde a entrega do primeiro semestre de projeto inclui uma página de loja na Steam com comunidade inicial, o que mostra que o nó é ensinado como entrega de projeto, e não como teoria. [F36]

Fronteiras, por código. U7 dá as regras comerciais (taxa, prazos de revisão, preço, descontos, caminho do dinheiro); aqui elas aparecem só quando mudam uma decisão de página ou de demo. V2 monta o calendário (data de lançamento, Popular Upcoming, Personal Calendar, semana de lançamento, rodadas de atualização); aqui entra a escolha do festival e do momento da demo como decisão de marketing, e V2 põe a decisão numa data. V4 recebe a demo e a página prontas e decide quem as recebe (criadores, imprensa, chaves, Curator Connect). V7 lê o funil em profundidade (UTM, impressões, conversão por fonte); aqui entra a leitura mínima que o critério pede: acompanhar wishlists e saber o que o número vale. O1 decide o estilo visual; V1 decide como esse estilo vira cápsula legível a 120×45 e encomenda a arte. V3 escolhe o jogo pelo mercado; aqui o gênero aparece só como o que a cápsula e as tags precisam comunicar.

Proficiência pede avaliar. Na prática, a pessoa precisa conseguir auditar uma página (a própria ou a de outro) contra as regras da Valve e contra o que os dados de praticantes associam a bom desempenho, apontar o que muda primeiro e por quê; decidir quando abrir a página, se e quando soltar a demo, com página separada ou não, e qual festival vale o esforço, defendendo cada escolha com número e fonte; e ler a curva de wishlists sabendo quanto ela vale em vendas, quanto vale uma wishlist de festival e quando a amostra de um benchmark não sustenta a conclusão. Todas as regras e dimensões da Steam abaixo foram conferidas em 06/12/2026; as páginas do Steamworks não trazem data própria, então cada número vale até a Valve mudar. Os benchmarks de praticantes levam a data do estudo.

## Tópicos

### Unidade 1: A página como conjunto de peças com regra

- **Quatro cápsulas de loja, cada uma com um lugar.** Header 920×430 (topo da página, "Recommended For You", Big Picture), Small 462×174 (listas, busca, mais vendidos; a Steam gera 184×69 e 120×45 a partir dela), Main 1232×706 (carrossel da home) e Vertical 748×896 (topo da home em liquidações sazonais). As quatro são obrigatórias; a Small pode ter arte diferente das outras, e o logo deve quase encher a cápsula para continuar legível no menor tamanho. [F1]
- **O que não pode estar numa cápsula, desde 01/09/2022.** Só arte, nome e subtítulo oficial. Proibido: nota de review (da Steam ou de imprensa), nome ou logo de prêmio, texto de desconto, chamada para ação como "wishlist" ou "pré-compra", promoção de outro produto (inclusive sequência) e qualquer outro texto. Quem descumpre pode ter visibilidade limitada e fica fora de destaque em eventos e liquidações oficiais. Citações e prêmios têm lugar próprio na página (Accolades). [F2]
- **Artwork Override é a única porta para texto temporário.** Texto de atualização grande, evento sazonal ou DLC só entra por override, com limite de 14 dias, localizado nas mesmas línguas do jogo, e só descrevendo conteúdo já disponível ("Major Update now Live!"); data futura ("Available Oct 4th") é proibida. [F1, F2]
- **Screenshots: no mínimo cinco, 1920×1080, só gameplay.** Arte conceitual, still de cinemática pré-renderizada e imagem com prêmio ou texto de marketing são proibidos; menu só se for parte única do jogo; pelo menos quatro precisam ser marcadas como adequadas para todas as idades. Screenshots localizadas sobem por cima da miniatura. O fundo de página (1438×810) é opcional e sai da última screenshot se não for enviado. [F1]
- **Assets de biblioteca são outro conjunto.** Library Capsule 600×900, Library Header 920×430, Library Hero 3840×1240 sem nenhum texto e com área segura central de 860×380, e Library Logo em PNG transparente (1280 de largura e/ou 720 de altura) posicionado por ferramenta de preview. Só aparecem para app com página publicada. [F2, F3]
- **Short description: algumas centenas de caracteres, texto puro.** Aparece no topo da página e onde falta espaço; quebras de linha e marcadores não renderizam; deve dizer o que o jogo tem de único e, em geral, o gênero; proibido texto datado ("Now Available", data, "Prepurchase now"). Num painel da GDC relatado por Zukowski, a Valve elogiou a short description que junta gancho e pilares de design, com Tiny Glade como exemplo. [F5, F32]
- **About This Game: formatação, imagem e limites de peso.** Aceita negrito, cabeçalhos, imagens, GIFs em loop e clipes curtos; cada imagem abaixo de 5 MB e o total de screenshots e GIFs abaixo de 15 MB; a Valve pede texto curto e escaneável e imagens sem texto, porque texto em imagem precisa ser refeito para cada idioma. Henson (2021) acrescenta que a Steam mostra cerca de 600 palavras antes do "Read More", que a seção é um segundo gancho e não deve repetir a short description, e que GIF serve para mostrar uma mecânica específica, não para repetir trailer. [F5, F20]
- **Proibições do texto da página.** Nada de link em descrição ou imagem (inclusive QR code e URL implícita como "DOTA2 DOT COM"); links para redes e site vão nos campos de Basic Info. Nada que imite a interface da Steam (botão falso de wishlist ou compra, preço falso, cápsula de mentira) e nada que anuncie outro jogo fora das seções de DLC e "More From". [F5]
- **Classificação e divulgação de IA aparecem na página por causa do Content Survey.** O questionário tem três partes obrigatórias: conteúdo geral (gera as classificações etárias regionais mostradas após o lançamento), conteúdo adulto (tudo que está no build, mesmo inacessível) e IA generativa, separada em pré-gerada (revisada como qualquer conteúdo) e gerada ao vivo (exige descrever as salvaguardas). As respostas de conteúdo adulto decidem como o jogo aparece para cada usuário conforme as preferências dele. [F18]
- **Página de Early Access tem peças próprias.** Questionário obrigatório revisado pela Valve (por que Early Access, duração, diferença para a versão completa, estado atual, preço, participação da comunidade), data opcional de 1.0 e aviso automático se não houver build nem evento em 12 meses. A regra 2 proíbe promessa específica sobre o futuro, e a regra 6 exige ao menos um trailer de gameplay para lançar. [F17]

### Unidade 2: O que cada peça tem de fazer

- **A cápsula informa o gênero; o resto informa a diferença.** Para Zukowski, a cápsula existe para dizer ao fã do gênero que tipo de jogo é, e não para ser original; a originalidade fica para trailer e texto. Ele lê tendências por gênero em capas de mais vendidos (martelo em jogo de crafting, propulsores acesos em construção de nave, herói de corpo inteiro em diagonal em shooter). Para o dono do plano, isso é briefing para o artista: mandar exemplos dos líderes do gênero e apontar os símbolos comuns. [F35, F22]
- **Caso Imagine Earth: troca de cápsula, de 0 a 3 para 40 a 60 vendas por dia.** Em junho de 2015, um ano após o Early Access, os Serious Bros trocaram só a cápsula, de uma arte ambígua para uma que lê como estratégia (planeta, texto brilhante, nave), e as vendas diárias subiram cerca de 20 vezes e ficaram lá, segundo o desenvolvedor. Zukowski estima uma cápsula profissional em US$ 500 a 1.000 e avisa que o efeito depende do jogo ser bom e caber no público da Steam. [F22]
- **Caso Kingdom Workshop: de cerca de 5 para cerca de 20 wishlists por dia sem promoção externa.** O desenvolvedor trocou uma cápsula feita de screenshot por um retrato ilustrado (o tráfego subiu quase de imediato, sobretudo pelo Discovery Queue) e refez as tags pela concorrência de cada uma (Base builder com 989 jogos, Medieval com 1.176, Strategy com mais de 5.000), deixando as amplas nas posições 6 a 10. A cápsula nova trazia "ADD TO WISHLIST!", o que a regra de 2022 hoje proíbe. [F31, F2]
- **Trailer: o primeiro deve ser gameplay, entendido em menos de 10 segundos e sem som.** A Valve põe os dois primeiros trailers válidos antes das screenshots, pede que o primeiro seja de gameplay com HUD visível e lembra que no Discovery Queue o espectador dá menos de 10 segundos e muitas vezes sem áudio. O microtrailer (laço de 6 segundos com seis cortes de 1 segundo) é gerado do primeiro trailer visível e não é editável. Zukowski pede gameplay nos 5 primeiros segundos, sem logo de estúdio nem abertura lenta de texto, e diz que 30 segundos bastam para abrir a página. [F6, F23, F32]
- **Especificação de trailer que evita falha de upload.** 1920×1080 ou 1280×720, 30 ou 60 fps, 5.000 kbps ou mais, H.264 com AAC, 44 ou 48 kHz; categorias (Cinematic, Teaser, Gameplay, Dev Diary) aparecem no player; poster e miniatura devem ser quadros do próprio vídeo, sem texto. Não se lança o jogo com trailer ainda convertendo, e reenviar põe o vídeo no fim da fila. [F6]
- **Tags: mínimo de 5 antes de lançar, 20 contam.** Só as 20 de maior peso aparecem e influenciam visibilidade, páginas de tag e "More Like This"; as 5 primeiras devem descrever o jogo e alguns filtros olham as 15 primeiras. Na similaridade, a sobreposição pesa mais que a ordem e tag rara pesa mais que tag comum como "Action". Jogadores também aplicam tags e mudam os pesos com o tempo; a remoção é pelo Tag Wizard ou sinalizando na página. Demo herda as tags do jogo base. [F4]
- **Avaliar tag pela competição, não pela vaidade.** O caso Kingdom Workshop mostra o método (contar quantos jogos usam cada tag e escolher as relevantes com menos concorrência) e o efeito contrário: tags genéricas indesejadas (Indie, Action, Adventure, Casual) voltavam por ação de jogadores, e os períodos com elas coincidiram com queda de tráfego até serem removidas. [F31, F4]
- **Localização da página é decisão de mercado com dado da Valve.** A Steam diz que mais de 60% dos usuários a usam em língua que não é inglês, tem 29 idiomas com suporte oficial completo e favorece produto localizado, mas o suporte de idioma que conta é o do jogo, não o da página. Texto, imagens e trailers são localizáveis por idioma, e trailers podem ser restritos por país (ISO 3166-1). Para um estúdio no Brasil, pt-BR vem quase de graça; os outros idiomas se escolhem pela quebra regional de wishlists. [F15, F6, F7]
- **Anúncios aparecem na página e no feed de quem segue.** A página mostra os dois últimos anúncios abaixo da seção de DLC; o evento vai ao hub, à biblioteca, ao feed de atividade de quem segue o produto e a um RSS; publicar pode atrasar cerca de uma hora por moderação; o espaço "featured" é para evento grande e deve ser usado com parcimônia. [F16]

### Unidade 3: Quando abrir a página

- **Coming Soon: pelo menos 2 semanas antes do lançamento e 7 dias úteis para revisão.** A página só vai ao ar depois da revisão e do botão "Post as Coming Soon"; daí em diante pode ser editada a qualquer hora, e o hub da comunidade abre junto. A Valve diz que antecedência longa não tem desvantagem forte: quem põe na wishlist dois anos antes compra mais ou menos tanto quanto quem põe duas semanas antes. O risco é o jogo mudar muito de arte ou de conjunto de mecânicas e confundir quem chegou cedo. [F12]
- **As cinco condições de Zukowski para abrir.** Gênero decidido, estilo de arte decidido (não arte final), arte de três ambientes distintos para não parecer asset flip, cápsula profissional e trailer de gameplay; nada de grey box ou placeholder de engine; filmagem in-engine de algo que ainda será implementado é aceitável, CG falso não. Ele sugere tentar uns dois a três meses colocar o anúncio num festival ou com criadores antes de abrir sozinho, e só um mês para quem está no primeiro jogo. [F23]
- **A página nova não ganha tráfego por existir.** A Valve disse na GDC 2025 que a página "em breve" sozinha não divulga o jogo, e a documentação de visibilidade diz que tráfego na página não é fator de visibilidade e que o cliente pode precisar ver o jogo "dezenas de vezes" antes de notar. Zukowski repete: a Steam não promove página recém-aberta. [F13, F23, F32]
- **Wishlists do anúncio como sinal de ritmo.** Na amostra de Zukowski (278 jogos, 209 com vendas), as wishlists das duas primeiras semanas de página tiveram mediana 111 (percentis 25 e 75: 38 e 407), e a escala dele é 0–20 fraco, 21–200 misto, 201–1.000 bom, acima de 1.000 excelente. Elas correlacionam com a receita (r = 0,728 em log-log), menos que as wishlists no dia do lançamento (r = 0,887). Anúncio fraco não é punido pela Steam; refazer o marketing do mesmo jogo é melhor que abrir outro App ID. [F24]
- **Wishlist não envelhece, segundo os dados de coorte disponíveis.** Em Song of Iron (89.082 wishlists no lançamento, 8,9% removidas), a conversão por mês de entrada ficou em torno de 8% com desvio de cerca de 2 pontos, sem tendência de queda com a idade; Cosmoteer, com quatro anos de marketing, ficou em cerca de 19% e também estável. A conclusão de Zukowski é que conversão depende de o jogo cumprir a expectativa, não da idade da wishlist. A base é praticamente um jogo mais uma comparação. [F30, F23]

### Unidade 4: Wishlist como mecanismo e como previsão

- **O que a wishlist dispara.** E-mail ou push no lançamento (Early Access ou completo) e de novo na saída do Early Access; desconto de 20% ou mais, que dure mais de 8 horas e atinja o pacote de menor preço; uma notificação de demo, até duas semanas depois de a demo ficar pública. Cada usuário tem resfriamento de duas semanas por app, estendível em liquidações, e só recebe quem tem e-mail verificado. A documentação de demos sugere espaçar a notificação da demo pelo menos duas semanas de outros gatilhos. [F7, F8]
- **Wishlist e algoritmo: a documentação e o corredor divergem.** A página de visibilidade diz que wishlist "em geral não é fator algorítmico", com exceções como Popular Upcoming, e a de wishlists diz que não há mínimo para a Steam mostrar o jogo. Num relato de conversa informal na GDC 2025, um funcionário da Valve teria dito que wishlists são ponderadas por três níveis de conta (a mais baixa, sem compras nem horas de jogo, parece bot). A versão oficial é a primeira; a segunda explica por que comprar wishlist é inútil. [F13, F7, F32]
- **Relatório de wishlists.** Adições, compras e remoções por app no portal de vendas, quebra regional, dados até o dia anterior; visitas vindas de e-mail aparecem em Traffic Breakdown e a conversão das campanhas no detalhamento de wishlists. A leitura profunda é V7; aqui basta saber onde estão os números e que eles chegam com um dia de atraso. [F7]
- **Quanto uma wishlist vale em vendas, por estudo.** Carless (2020, 50 respostas): vendas da primeira semana por wishlist com média 0,36 e mediana 0,2. GameDiscoverCo (2025, amostra não divulgada): mediana 0,17 para lançamentos com mais de 10 mil wishlists, 0,15 acima de 25 mil e 0,10 só com jogos acima de US$ 10. Benchmark de Zukowski (dado de 2020, de Carless): conversão mediana de 15% a 25% conforme a faixa de wishlists. As medidas usam janelas diferentes (semana 1, mês 1); não se compara número de uma com outra. [F37, F38, F40]
- **Inflação de wishlist (2026).** Em 160 jogos, um lançamento de 2023–2025 vendeu no primeiro mês cerca de metade das unidades por wishlist de um de 2020–2022, mas o poder de previsão quase não mudou (R² log-log 0,77 contra 0,72). Causas propostas: estrela de wishlist por hover sem visitar a página, mais jogos em festivais da Valve e mais desenvolvedores caçando wishlist. Em 2023–2025, a velocidade de 30 dias não previu melhor que o total. [F29]
- **Faixas de referência no lançamento.** Os benchmarks de Zukowski põem Bronze em 5.000, Prata 8.000, Ouro 50.000 e Diamante 90.000 wishlists no lançamento (atualização de junho de 2026), sem declarar a amostra. Servem para posicionar uma curva, não para prometer receita. [F40]
- **Wishlist não é a única relação com o jogador.** Zukowski resume a hierarquia como wishlist para a maioria, Discord para superfãs e lista de e-mail para os mais engajados, e avisa que chamar para um Discord vazio cedo demais afasta quem entra. A operação do servidor é V5. [F41]

### Unidade 5: Demo e playtest

- **Demo é outro app.** Tem App ID próprio ligado ao jogo base, depots, builds, checklist e tipo "Demo"; pode ter página própria ou só aparecer como botão na página do jogo; nunca tem hub próprio. Página própria exige conteúdo específico da demo, trailer e pelo menos cinco screenshots próprias, cápsulas que indiquem que é demo e Content Survey da demo; review de usuário só existe com página própria. Depois de lançar a demo, é preciso republicar a página do jogo base para o botão aparecer. [F8]
- **Trabalho de engine que a demo pede.** Desligar conquistas na demo e concedê-las no jogo completo a partir de save em Steam Cloud compartilhado; compartilhar depots e nuvem para o jogador continuar de onde parou (só funciona com o jogo completo lançado); abrir a página da loja dentro da demo pelo overlay (`ActivateGameOverlayToStore`); verificar licença Steam, porque demo desativada ainda roda fora da Steam se não checar; não há matchmaking entre demo e jogo completo. Na engine própria em C, tudo isso é chamada ao SDK do Steamworks que precisa existir no código da demo. [F8]
- **Valve e praticantes discordam sobre quando soltar a demo.** A documentação recomenda, em geral, a demo no lançamento, e a demo antecipada só quando o jogador precisa tocar no jogo para entendê-lo, com alta qualidade. Zukowski defende demo o mais cedo possível e sempre no ar, porque o valor dela está em virar conteúdo para streamers e chave de festival, não em convencer um a um; ele cita Dome Keeper (demo mais um streamer, cerca de 40 mil wishlists em um mês) e Mob Factory (salto de wishlists cerca de 3 dias após a demo). Ele mesmo exclui jogo "de truque", que se esgota rápido. [F8, F26]
- **Tamanho da demo em caso medido.** Tape To Tape usou um de três atos, cerca de 20% dos power-ups e uma prévia do segundo mapa, com dificuldade difícil desbloqueada ao terminar; a mediana de jogo na demo foi de cerca de 32 a 33 minutos (média 1h26), contra 16 minutos numa build anterior sem elementos roguelike. A Valve só diz: o bastante para empolgar sem mostrar tudo. [F34, F8]
- **Conversão da demo: medir sem tomar por meta.** No Next Fest de fevereiro de 2026 (cerca de 170 jogos), "jogou e pôs na wishlist" dividido por jogadores teve mediana de 16,33% (percentis 30 e 70: 12% e 20%) e correlação fraca a moderada com as wishlists ganhas (r = 0,457); vários coops que foram bem converteram menos de 10%. Zukowski lê conversão baixa como sinal de que a demo não cumpre o que a página promete. [F21]
- **A demo pode revelar o problema do jogo.** Em Song of Iron, as wishlists do Next Fest de junho de 2021 converteram 5,51%, a pior coorte (média 8,02%); Zukowski atribui à demo ter mostrado problemas de controle e dificuldade, e trata a demo como sintoma, não causa. [F30]
- **Desativar demo e o que sobra.** "Deactivate Demo" impede baixar e abrir, mas quem tem continua vendo na biblioteca; tirar o botão da página e desativar a página da demo são passos separados. A Valve pede anunciar a data de desativação na tela inicial da demo e diz que jogadores se frustram quando ela some logo depois do festival; Zukowski desaconselha tirar a demo para criar urgência. [F8, F9, F10, F26]
- **Steam Playtest é para teste, não para vitrine.** App filho gratuito, sem página própria (o cadastro fica na página do jogo), com reviews, horas e reembolso separados; entrar ou sair não mexe na wishlist do jogo. Acesso em lotes aleatórios, com filtro por país, ou aberto; chaves de Release Override limitadas a cerca de 2.500 por app e, acima de 50 mil chaves de playtest, a Valve trata como beta aberto. Não é confidencial nem pode ser cobrado; a Valve não recomenda rodar playtest durante o Next Fest. [F14, F9]

### Unidade 6: Steam Next Fest

- **Regras de entrada.** Três edições por ano (fevereiro, junho, outubro), uma semana; cada título participa de um Next Fest só; jogo não lançado e que não lance antes do fim; página pública e demo jogável no início; prólogo, prévia ou versão curta de jogo já lançado não entra; Early Access e free-to-play não lançados entram. Inscrição pelo jogo base, com uma ou duas categorias principais. O Next Fest de fevereiro de 2027 aparece como cancelado na documentação e na lista de eventos; o próximo listado é junho de 2027. [F9, F19]
- **Linha do tempo em relação ao início.** 5 semanas antes: preview para desenvolvedores e prazo de revisão do build se a demo for ao ar para a imprensa; 3 semanas antes: último prazo de revisão da demo; 11 dias antes: preview para a imprensa (a página de dicas diz 10 dias); 4 dias antes: trailer do festival; dia 7: fim e recap. A revisão confere se o jogo roda e se as alegações batem, não a qualidade; atualizações depois da revisão não são revisadas de novo. A Valve recomenda a demo no ar pelo menos 30 minutos antes. [F9, F10]
- **Posição no festival.** Só jogo com demo lançada aparece; categorias e tags decidem as seções "By Genre" e "By Feature"; os primeiros dias são aleatórios fora das listas nomeadas e segmentos personalizados, depois os carrosséis se personalizam pelo comportamento. Segundo relato de Zukowski da GDC 2025, a Valve confirmou um modelo de machine learning avaliando estatísticas nos dias 1 e 2, sem saber qual métrica pesa mais, e disse que corrigir a demo durante o festival é permitido e incentivado. [F9, F10, F32]
- **O que ganha wishlist no festival é a base que se leva para ele.** Em fevereiro de 2026 (182 respostas), a mediana de wishlists ganhas foi 322 para quem entrou com menos de 1.000, 1.006 para 1.000 a 9.999, 5.215 para 10.000 a 99.999 e 12.882 para mais de 100.000; a correlação com o total prévio foi 0,825 e com a velocidade das duas semanas anteriores 0,819. Demos lançadas bem antes do festival tiveram em média 2,5 vezes mais wishlists, com correlação fraca (r = −0,205). Recomendações do autor: demo polida bem antes, sem lançamento surpresa, página separada para a demo, e chegar com mais de 2.000 wishlists. [F21]
- **Escala e ruído em outubro de 2026.** 7.240 jogos no festival (contra 4.382 em junho de 2026 e 887 em junho de 2023); o top 25 por pico de jogadores na demo tinha mediana de 5.519 seguidores antes do festival, contra 15 no grupo de 6.942 jogos de baixo; seguidores prévios correlacionaram 0,55 com o pico. A divulgação de uso de IA cresce quando o ranking cai (8% no top 25, 35% no resto). A Valve dá a todos o mesmo mínimo de exposição na home, não a mesma visibilidade. [F27]
- **Tipos de resultado em outubro de 2025.** Zukowski separa três faixas: menos de 1.000 wishlists (primeiro jogo, gênero fraco, sem marketing), 1.000 a 5.000 (boa execução sem faísca) e 20 mil a 300 mil (faísca logo antes: post viral, onda de criadores, vitrine, nova demo). Casos: Cairn com demo no ar quase um ano antes e cerca de 400 criadores contatados; LORT com demo duas semanas antes após teste com cerca de 500 jogadores, de 45 mil para cerca de 85 mil wishlists; Desktop Defender com demo duas horas antes e 20 mil wishlists, que ele classifica como exceção arriscada. [F33]
- **Gênero pesa no festival.** No Next Fest de fevereiro de 2022, entre os 12 primeiros em jogadores diários de demo havia 7 de estratégia, construção ou simulação, 4 de horror e nenhum plataforma; em outubro de 2026, 19,5% dos action RPG passaram de 10 jogadores simultâneos, contra 1,5% dos precision platformers. A escolha do gênero é V3; aqui ela entra como expectativa realista do festival. [F28, F27]
- **Operação durante o festival.** Botão de feedback no menu principal ou de pausa da demo (fórum, Discord, bug tracker), sub-fórum de feedback no jogo base, demo marcada para aparecer acima das opções de compra, data de desativação na tela inicial, transmissão testada várias vezes antes com chat aberto por padrão e ferramenta RTMP. Em 2022 cada participante tinha 2 horários de transmissão em destaque, e Zukowski sugeria misturar um cedo e um tarde. [F10, F28]
- **Efeito histórico do festival, com a ressalva da regra.** Em 2021 a Valve relatou que a mediana dos jogos aumentou 1.364% as wishlists diárias durante o evento e ficou 26% acima do período anterior nas três semanas seguintes; em 2022, Zukowski cita 500% para a mediana. A regra mudou desde então (uma participação por título), então os números atuais não são comparáveis. [F39, F28]

### Unidade 7: Outros festivais e o valor de uma wishlist de festival

- **Festivais de terceiros na Steam.** Organizados por terceiros com ajuda do time de eventos da Steam, que não mantém calendário nem faz apresentações; o jogo entra por convite ou pedindo ao organizador; não há teto de eventos por ano, mas um jogo só entra em uma liquidação de publisher/desenvolvedor e uma de franquia por ano; desconto é opcional e não escapa do resfriamento de 30 dias; o organizador não pode cobrar pela posição na loja, só por outros benefícios (estande, segmento de live). O tráfego aparece como "Sales Page" no relatório. [F11]
- **Festivais temáticos da Valve.** A lista de eventos traz uma dúzia de "Fests" temáticos de 2026–2027 (Couch Co-Op, Racing, Real-Time Strategy, Rhythm, Shop Keeper e outros) além do Next Fest e da Winter Sale; a escolha é pelo encaixe do gênero no tema. [F19]
- **Quando pagar para entrar.** Em 2021–2022, Zukowski estimava 400 a 1.000 wishlists (às vezes 2.000) em poucos dias para um jogo destacado num festival de terceiros, citava Exo One (cinco dos maiores picos vieram de festivais) e Jupiter Moons Mecha (nove dos maiores picos, mais de 20 mil wishlists no total), e apontava taxas de até US$ 1.000, que ele considerava em geral compensadas pela exposição quando o festival tem destaque na Steam, que ele chama de melhor forma de ser visto. O calendário de festivais que ele indica é uma planilha mantida por terceiros, com custo e avaliação de cada um. [F25]
- **Valve aceita festival criado por você, com critérios.** Segundo o relato da GDC 2025, desenvolvedores podem criar festivais na Steam que ganham destaque na home se forem bons; motivos de recusa listados: tema amplo, estreito ou vago demais, nenhum jogo de vendas relevantes, e cara de autopromoção (o post não atribui cada motivo à Valve com clareza). [F32]
- **Wishlist de festival vale menos.** Zukowski (2022) manda descontar 50% as wishlists de festival ao projetar vendas, apoiado numa conjectura de Carless de que valem 50% a 75% de uma orgânica, porque muita gente usa a wishlist como marcador. O dado de coorte de Song of Iron (5,51% no festival contra 8,02% de média) vai na mesma direção, e o post de inflação de 2026 suspeita dos festivais como uma das causas. [F28, F30, F29]
- **Peso do festival entre as fontes de wishlist.** Numa pesquisa com mais de 100 jogos (2023), festivais aparecem em primeiro lugar entre as fontes de wishlist, à frente de TikTok, streamers, Reddit, imprensa e Twitter, mas sem números por fonte. Em Tape To Tape, o Next Fest de fevereiro de 2023 rendeu mais de 27 mil das cerca de 53 mil wishlists no lançamento, depois de um Kickstarter (7.373) e do Games From Quebec. [F41, F34]

## Como aparece na prática

- Imagine Earth (Serious Bros, 2015) → uma troca de cápsula, sem mais nada, levou as vendas de 0–3 para 40–60 por dia; a cápsula decide se a pessoa abre a página. [F22]
- Kingdom Workshop (2020) → cápsula ilustrada mais tags escolhidas pela concorrência levaram de cerca de 5 a cerca de 20 wishlists por dia sem promoção; tags genéricas reaplicadas por jogadores coincidiram com quedas. [F31]
- Tape To Tape (2023) → Kickstarter, Games From Quebec, Next Fest e Northern Lion somaram cerca de 53 mil wishlists e 34.020 unidades em 8 dias; a demo de um ato tinha mediana de cerca de 33 minutos de jogo; anúncio pago e streamer pago foram avaliados como mau retorno, sem números. [F34]
- Song of Iron (2021) → 89 mil wishlists com conversão estável por idade (cerca de 8%), exceto a coorte do Next Fest (5,51%); demo que expõe o problema do jogo pesa mais que a idade da wishlist. [F30]
- Cairn, LORT, YAPYAP e Desktop Defender (Next Fest de outubro de 2025) → demo longa no ar com centenas de criadores, demo duas semanas antes depois de playtest, base herdada de um sucesso anterior, e uma aposta de última hora que deu certo como exceção. [F33]
- Next Fest de outubro de 2026 → 7.240 demos e mediana de 15 seguidores no grupo de baixo mostram que entrar no festival não é ser visto; a exposição mínima é igual e o resto vai para quem chega com base. [F27]
- Cologne Game Lab, M.A. Digital Games → a página Steam com comunidade inicial é entrega avaliada do Game Studio 1, ao lado de plano de projeto e pitch. [F36]
- Vaga de community manager da Red Games (2026) → manter página da Steam (texto, screenshots, trailers, key art, coordenação com artistas) e usar wishlists, demos, festivais e hubs aparece como atribuição de um único cargo, que no estúdio pequeno será do dono. [F42]

## Armadilhas e erros comuns

- Pôr na cápsula "wishlist", nota de review, prêmio, desconto ou data futura: proibido desde 2022, e o castigo é visibilidade limitada e exclusão de eventos. Conselho antigo de blog (como o "ADD TO WISHLIST!" de 2020) contradiz a regra atual. [F2, F31]
- Colocar link clicável para Discord no "About This Game", como Henson sugeria em 2021: a documentação atual proíbe link em descrição e imagem. [F20, F5]
- Usar screenshot como cápsula ou cápsula ambígua sobre o gênero: os dois casos de troca de cápsula mostram o custo. [F22, F31, F35]
- Primeiro trailer com logo de estúdio e abertura lenta: no Discovery Queue há menos de 10 segundos, muitas vezes sem som. [F6, F23]
- Deixar tags genéricas no topo ou deixar jogadores empurrarem tags erradas sem revisar. [F4, F31]
- Abrir a página com grey box ou placeholder de engine, ou trocar de gênero e estilo depois de colher wishlists. [F23, F12]
- Esperar que a Steam traga tráfego para a página recém-aberta. [F13, F23, F32]
- Gastar a única participação no Next Fest com base de menos de 1.000 wishlists e demo lançada em cima da hora. [F21, F33]
- Soltar a notificação da demo colada num desconto ou no lançamento e perdê-la no resfriamento de duas semanas. [F7, F8]
- Esquecer de republicar a página do jogo base depois de lançar a demo, e o botão não aparece. [F8]
- Tirar a demo do ar logo após o festival sem aviso, ou para criar urgência. [F10, F26]
- Rodar Steam Playtest durante o Next Fest. [F9]
- Somar wishlists de festival como se valessem o mesmo que orgânicas ao projetar vendas, ou comparar conversão de semana 1 com conversão de mês 1. [F28, F37, F38]
- Ler benchmark de pesquisa voluntária como lei: as amostras de Zukowski e Carless são autosselecionadas e algumas não informam o tamanho. [F37, F38, F40]

## Fora do alvo

- Taxa de app, prazos de revisão como regra, preço mínimo, descontos e repasse: U7.
- Data de lançamento, Popular Upcoming, Personal Calendar, semana de lançamento e rodadas de atualização: V2.
- Kit de imprensa, lista de criadores, chaves, Curator Connect e embargo: V4.
- Gestão do Discord e notas de atualização: V5. Devlog e canal próprio: V6.
- UTM, Traffic Breakdown, impressões e conversão por fonte em detalhe: V7.
- Fazer a arte da cápsula e definir o estilo: O1 e O2; aqui só o briefing e a avaliação.
- Escolher o gênero pelo mercado: V3.
- Montar e editar o trailer como ofício (edição, ritmo, captura): fica fora da árvore como execução; aqui só o que o trailer precisa mostrar e a especificação técnica.
- Páginas em itch.io, Epic, GOG e lojas de console: o critério de graduação é Steam.
- Kickstarter como fonte de wishlist: U4.

## Livros e materiais para fichar

| Obra | Capítulos ou partes | Unidades | Por que esta |
|---|---|---|---|
| Valve, documentação do Steamworks (seções Store Presence e Marketing: assets, regras de asset, descrição, trailers, tags, wishlist, demos, playtest, Next Fest, eventos de terceiros, localização) | as páginas F1 a F19 | 1 a 7 | É a regra que vale; muda sem aviso, então fichar com data. |
| Chris Zukowski, How To Market A Game (blog), 2020–2026 | posts F21 a F35 | 2 a 7 | Única série com dados de dezenas a centenas de jogos sobre wishlist, Next Fest e demo; amostras voluntárias. |
| Simon Carless, GameDiscoverCo e Game Developer, 2020 e 2025 | posts de conversão de wishlist | 4, 7 | Segunda fonte independente de conversão; parte atrás de paywall. |
| Donovan (ed.), *Indie Games: From Dream to Delivery* (CRC, 2023) | sumário não aberto | provável 3 a 7 | Recomendado pelo Cologne Game Lab no módulo que exige a página Steam. |
| Godin, *This Is Marketing* (2018) | sumário não aberto | 2 | Recomendado pelo Cologne Game Lab; marketing geral, não de Steam. |

## Fontes

F1. Documentação. Valve, Steamworks, "Store Graphical Assets", https://partner.steamgames.com/doc/store/assets/standard. Dimensões e lugares das cápsulas, screenshots, fundo, bundle; Artwork Overrides. (lida, página inteira, 06/12/2026)

F2. Documentação. Valve, Steamworks, "Graphical Asset Rules", https://partner.steamgames.com/doc/store/assets/rules. Proibições nas cápsulas, override de 14 dias, vigência em 01/09/2022, consequências, Accolades. (lida, página inteira, 06/12/2026)

F3. Documentação. Valve, Steamworks, "Library Assets", https://partner.steamgames.com/doc/store/assets/libraryassets. Dimensões, área segura do hero, logo. (lida, página inteira, 06/12/2026)

F4. Documentação. Valve, Steamworks, "Steam Tags", https://partner.steamgames.com/doc/store/tags. Mínimo de 5, top 20, top 5 e 15, raridade e sobreposição, Tag Wizard, demos herdam. (lida, página inteira, 06/12/2026)

F5. Documentação. Valve, Steamworks, "Store Page Description", https://partner.steamgames.com/doc/store/page/description. Short description, About This Game, 5 MB e 15 MB, proibição de links e de imitar a interface. (lida, página inteira, 06/12/2026)

F6. Documentação. Valve, Steamworks, "Trailers", https://partner.steamgames.com/doc/store/trailer. Especificação, ordem, menos de 10 segundos, microtrailer, localização por idioma e país. (lida, página inteira, 06/12/2026)

F7. Documentação. Valve, Steamworks, "Wishlists", https://partner.steamgames.com/doc/marketing/wishlist. Notificações, 20%, 8 horas, resfriamento, relatório. (lida, página inteira, 06/12/2026)

F8. Documentação. Valve, Steamworks, "Demos", https://partner.steamgames.com/doc/store/application/demos. App separado, página própria, conquistas, nuvem, overlay, timing, desativação. (lida, página inteira, 06/12/2026)

F9. Documentação. Valve, Steamworks, "Steam Next Fest", https://partner.steamgames.com/doc/marketing/upcoming_events/nextfest. Elegibilidade, prazos, categorias, fevereiro de 2027 cancelado. (lida, página inteira, 06/12/2026)

F10. Documentação. Valve, Steamworks, "Steam Next Fest Tips", https://partner.steamgames.com/doc/marketing/upcoming_events/nextfest/tips. Imprensa 10 dias antes, feedback, desativação, transmissão. (lida, página inteira, 06/12/2026)

F11. Documentação. Valve, Steamworks, "Participating in Third-Party Sales Events", https://partner.steamgames.com/doc/store/promo/thirdpartyevents. Regras de festivais de terceiros. (lida, página inteira, 06/12/2026)

F12. Documentação. Valve, Steamworks, "Coming Soon", https://partner.steamgames.com/doc/store/coming_soon. Duas semanas, 7 dias úteis, wishlist de dois anos. (lida, página inteira, 06/12/2026)

F13. Documentação. Valve, Steamworks, "Visibility on Steam", https://partner.steamgames.com/doc/marketing/visibility. Wishlist e tráfego como não fatores, "dezenas de vezes". (lida, página inteira, 06/12/2026)

F14. Documentação. Valve, Steamworks, "Steam Playtest", https://partner.steamgames.com/doc/features/playtest. Limites de chaves, wishlist, confidencialidade. (lida, página inteira, 06/12/2026)

F15. Documentação. Valve, Steamworks, "Localization and Languages", https://partner.steamgames.com/doc/store/localization. 60%, 29 idiomas, suporte pelo jogo. (lida, página inteira, 06/12/2026)

F16. Documentação. Valve, Steamworks, "Events and Announcements", https://partner.steamgames.com/doc/marketing/event_tools. Lugares, dois últimos anúncios na página, atraso de moderação. (lida, página inteira, 06/12/2026)

F17. Documentação. Valve, Steamworks, "Early Access", https://partner.steamgames.com/doc/store/earlyaccess. Questionário, 12 meses, regras 2 e 6. (lida, página inteira, 06/12/2026)

F18. Documentação. Valve, Steamworks, "Content Survey", https://partner.steamgames.com/doc/gettingstarted/contentsurvey. Três seções, IA pré-gerada e ao vivo. (lida, página inteira, 06/12/2026)

F19. Documentação. Valve, Steamworks, página de eventos em https://partner.steamgames.com/doc/marketing/third_party_events. Só a lista de eventos próximos (Next Fest de junho de 2027, fevereiro de 2027 cancelado, Fests temáticos, Winter Sale 2026); o texto de regras não estava nela. (lida, 06/12/2026)

F20. Artigo. Joe Henson, "How to improve the About This Game section on your Steam store page", Game Developer, 10/05/2021, https://www.gamedeveloper.com/business/how-to-improve-the-about-this-game-section-on-your-steam-store-page. 600 palavras antes do "Read More", GIFs, features, link para Discord. (lida, página inteira)

F21. Artigo com dados. Chris Zukowski, "Benchmarks: how many wishlists can I get from Steam Next Fest", 26/03/2025, atualizado em 08/04/2026, https://howtomarketagame.com/2025/03/26/benchmarks-how-many-wishlists-can-i-get-from-steam-next-fest/. Tabela por faixa, correlações, conversão de demo, 2,5 vezes, página separada. (lida, página inteira, 06/12/2026)

F22. Artigo. Zukowski, "How one new image increased sales 20-fold", 13/04/2020, https://howtomarketagame.com/2020/04/13/how-one-new-image-increased-sales-by-20x/. Caso Imagine Earth, custo da cápsula. (lida, página inteira)

F23. Artigo. Zukowski, "When should I post my Steam coming-soon page?", 10/03/2025, https://howtomarketagame.com/2025/03/10/when-should-i-post-my-steam-coming-soon-page/. Cinco regras, trailer de 30 segundos, sem promoção para página nova. (lida, página inteira)

F24. Artigo com dados. Zukowski, "How many wishlists can you expect when you launch your game's coming soon Steam page", 12/12/2021, https://howtomarketagame.com/2021/12/12/how-many-wishlists-can-you-expect-when-you-launch-your-games-coming-soon-steam-page/. 278 e 209 jogos, mediana 111, correlações. A página parece ter sido atualizada depois de 2021 (cita anos de lançamento recentes), sem data de atualização visível no resumo. (lida, página inteira, 06/12/2026)

F25. Artigo. Zukowski, "How to find and apply for game festivals in 2022", 06/12/2021, https://howtomarketagame.com/2021/12/06/how-to-find-and-apply-for-game-festivals-in-2022/. 400 a 1.000 wishlists, taxas até US$ 1.000, Exo One, Jupiter Moons Mecha, calendário de terceiros. (lida, página inteira)

F26. Artigo. Zukowski, "Why demos don't hurt your visibility", 07/03/2023, https://howtomarketagame.com/2023/03/07/why-demos-dont-hurt-your-visibility/. Demo como chave para streamers e festivais, Dome Keeper, Mob Factory. (lida, página inteira)

F27. Artigo com dados. Zukowski, "How sloppy is the October 2026 Steam Next Fest", 21/10/2026, https://howtomarketagame.com/2026/10/21/how-sloppy-is-the-october-2026-steam-next-fest/. 7.240 jogos, seguidores por faixa, IA, gêneros. (lida, página inteira)

F28. Artigo. Zukowski, "How to market during the Steam Next Fest: observations from the February 2022 edition", 03/03/2022, https://howtomarketagame.com/2022/03/03/how-to-market-during-the-steam-next-fest-observations-from-the-february-2022-edition/. Gênero dos 12 primeiros, 2 transmissões, desconto de 50%, 500%. (lida, página inteira)

F29. Artigo com dados. Zukowski, "Wishlist inflation is real, but you still need them", 13/10/2026, https://howtomarketagame.com/2026/10/13/wishlist-inflation-is-real-but-they-are-still-important/. 160 jogos, metade das unidades por wishlist, R², causas. (lida, página inteira; o gráfico de valores exatos é imagem e não foi lido)

F30. Artigo com dados. Zukowski, "Do wishlists get old?", 27/01/2025, https://howtomarketagame.com/2025/01/27/do-wishlists-get-old/. Coortes de Song of Iron e Cosmoteer. (lida, página inteira)

F31. Artigo. Zukowski, "How to drastically increase your game's daily wishlist rate", 21/12/2020, https://howtomarketagame.com/2020/12/21/how-to-increase-your-games-daily-wishlist-rate/. Caso Kingdom Workshop. (lida, página inteira)

F32. Relato de palestra. Zukowski, "What I heard from Valve at GDC", 14/04/2025, https://howtomarketagame.com/2025/04/14/what-i-heard-from-valve-at-gdc/. Falas da Valve separadas da opinião do autor; slides de estatística só como imagem. (lida, página inteira)

F33. Artigo. Zukowski, "Steam Next Fest October 2025: checking in on the games that broke through", 20/10/2025, https://howtomarketagame.com/2025/10/20/steam-next-fest-october-2025-checking-in-on-the-games-that-broke-through/. Faixas e casos. (lida, página inteira)

F34. Estudo de caso. Zukowski, "Tape To Tape: how an indie sports title generated amazing sales", 16/05/2023, https://howtomarketagame.com/2023/05/16/tape-to-tape-how-an-indie-sports-title-generated-amazing-sales/. Fontes de wishlist, demo, vendas. (lida, página inteira)

F35. Artigo. Zukowski, "Five trends in Steam capsule art", 27/07/2020, https://howtomarketagame.com/2020/07/27/five-trends-in-steam-capsule-art/. Cápsula como sinal de gênero. (lida, página inteira)

F36. Catálogo de módulos. TH Köln / Cologne Game Lab, Module Handbook MA Digital Games, abril de 2026, https://colognegamelab.de/wp-content/uploads/2026/05/Module-Handbook-MA-Digital-Games-2026.pdf. Entregas do Game Studio 1 e leituras recomendadas. (lida pela cópia do repositório, `pesquisa-curriculos/negocio-e-gestao.md`)

F37. Artigo com dados. Simon Carless, "Steam: the new 'wishlists to first week sales' expectations", Game Developer, 15/06/2020, https://www.gamedeveloper.com/business/steam-the-new-wishlists-to-first-week-sales-expectations. 50 respostas, média 0,36, mediana 0,2. (lida pela cópia do repositório, `pesquisa-curriculos/marketing-e-comunidade.md`)

F38. Artigo com dados. GameDiscoverCo, "The state of Steam wishlist 'conversions': 2024-2025", 17/10/2025, https://newsletter.gamediscover.co/p/the-state-of-steam-wishlist-conversions. Medianas 0,17, 0,15 e 0,10. (lida pela cópia do repositório)

F39. Notícia. Game Developer, 01/12/2021, repetindo post da Valve sobre o Next Fest (1.364% e 26%). URL não registrada na cópia. (lida pela cópia do repositório)

F40. Benchmarks. Zukowski, https://howtomarketagame.com/benchmarks/. Faixas de wishlist no lançamento e conversão por faixa. (lida pela cópia do repositório)

F41. FAQ. Zukowski, "Frequently asked question about marketing your game", 14/03/2023, https://howtomarketagame.com/2023/03/14/frequently-asked-question-about-marketing-your-game/. Ranking de fontes de wishlist sem números; wishlist, Discord e e-mail. (lida pela cópia do repositório)

F42. Vaga. Red Games Co., Community Manager, retirada em 26/08/2026, https://www.builtinnyc.com/job/community-manager/10297640. Atribuições de página Steam, wishlists, demos e festivais. (lida pela cópia do repositório)

## Sem fonte conferida

- Conferir a cápsula reduzida a 120×45 antes de publicar, como teste de legibilidade. A Valve pede que o logo fique legível no menor tamanho [F1], mas o teste em si só apareceu em resumo de busca de um guia de terceiros, não aberto.
- Festivais fora da Steam com relevância para estúdio brasileiro (BIG Festival e semelhantes): regras de inscrição, taxa e se há evento na Steam. O site não respondeu.
- Edição de trailer como ofício (ritmo, gancho, captura de gameplay) por quem faz trailers profissionalmente: o blog de Derek Lieu não respondeu.

## Lacunas

- **Busca esgotada.** O limite de WebSearch da sessão acabou no meio do trabalho; o resto foi por WebFetch em URLs conhecidas. Não consegui procurar syllabus de Cologne além da cópia do repositório, nem palestras da GDC sobre página de loja, nem dados da GameDiscoverCo sobre demos.
- **Popular Upcoming e a faixa de 7.000 wishlists.** Zukowski (outubro de 2025) diz que cerca de 7.000 wishlists levam ao Popular Upcoming [F33]; o detalhamento de V2 registra que o widget mudou em 04/06/2026 e que essa faixa deixou de valer. Não abri a fonte da mudança; fica com V2.
- **Valor da wishlist de festival.** 50% de desconto como regra de bolso [F28], 50% a 75% como conjectura de Carless (não aberta), cerca de 36% "de menor qualidade" num post de 2021 (só em resumo de busca, não aberto) e 5,51% contra 8,02% num único jogo [F30]. O resumo de busca também atribuía a Tape To Tape uma conversão de festival de 15% contra 14% natural, mas a página lida [F34] não trouxe números por coorte; descartado. O valor mais conservador para projeção é o desconto de 50%.
- **Pagar para entrar em festival.** Um resumo de busca atribuía a Zukowski (post de 2022 sobre orçamento pequeno) a regra de só pagar taxa se o organizador garantir destaque na Steam; o post não foi aberto, então a regra ficou fora dos tópicos. O e-book *60 Game Marketing Mistakes* do mesmo autor também apareceu só na busca.
- **Prazo da preview de imprensa do Next Fest.** A página de regras diz 11 dias antes [F9] e a de dicas diz 10 dias [F10]. O mais conservador é ter a demo revisada para 11 dias.
- **Quando soltar a demo.** A Valve recomenda em geral no lançamento [F8]; Zukowski defende o mais cedo possível [F26] e o próprio dado dele dá correlação fraca para o efeito do momento (r = −0,205) [F21]. Não há estudo que separe o efeito do momento do efeito da qualidade do jogo.
- **Wishlist como fator algorítmico.** A documentação diz que, em geral, não é [F13]; o relato informal da GDC fala de ponderação por tipo de conta [F32]. Sem fonte oficial para a segunda versão.
- **F24 com data incerta.** O post é de 2021, mas o conteúdo lido cita amostra e correlações que parecem atualizadas; não vi a data de atualização.
- **Números de inflação.** A cópia do repositório trazia 0,45 contra 0,22 vendas por wishlist no primeiro mês (por matéria da Inven Global); o post original [F29] só diz "cerca de metade", com os valores num gráfico que não li. Usei "cerca de metade".
- **Steamworks sem página de boas práticas.** `/doc/store/marketing/bestpractices` e páginas de Followers e Curators não foram abertas nesta rodada; não há dado oficial da Valve sobre o efeito de cada peça da página.
- **Livros.** Nenhum sumário de livro foi aberto; Donovan e Godin entram só porque o Cologne Game Lab os recomenda.
- **Downloads.** Nenhum arquivo foi baixado.
