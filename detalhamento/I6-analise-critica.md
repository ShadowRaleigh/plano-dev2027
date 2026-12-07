# I6 Análise crítica

Alvo: Domínio. Precisa antes: I2. Detalhado em 06/12/2026.

## Escopo

I6 é a prática de jogar um jogo como objeto de estudo e escrever sobre ele de um jeito que outra pessoa possa conferir. O nó cobre quatro coisas: a postura (crítica não é resenha, a experiência própria vale como evidência só quando qualificada, e a intenção do designer não se adivinha); a coleta de evidência (jogar e rejogar, anotar durante a sessão, recortar um trecho, usar walkthrough e cheat sem deixar que eles substituam a própria experiência); os instrumentos de descrição e de leitura (primitivas, camadas, verbos, nível de abstração, ferramentas formais abstratas, skill atoms, contexto, comparação, interpretação); e a escrita (tese, recorte, contraexemplo, recomendação concreta). Por cima disso, o nó pede o hábito: um diário de jogos mantido ao longo do tempo, que vira repertório de soluções que podem ser reaproveitadas. As fontes de curso que sustentam isso são as diretrizes de análise do MIT CMS.300, a disciplina de Fernández-Vara, a crítica de designer do curso Game Design Concepts, os game journals do Utah, a "critical play" da NYU Games 101 e o uso de Upton no USC CTIN 488 [F1, F9, F19, F21, F25].

A fronteira com os vizinhos fica assim. I1 é dono dos elementos formais em si (regras, estado, informação, acaso) e da análise formal em três passos como método de design; I6 usa esse vocabulário como instrumento, mas é dono do procedimento completo (jogar, registrar, recortar, argumentar, escrever) e da separação entre descrever e julgar. I2 é dono de MDA, emergência, progressão e flow; aqui eles aparecem só como lentes aplicadas a um jogo concreto. N1 é dono de período, linhagem e cânone; I6 usa o contexto histórico só como uma das seções de apoio de uma análise. I3 e M2 são donos do playtest do jogo próprio, informal e formal; I6 observa jogos dos outros e, no máximo, observa outra pessoa aprendendo a jogar. P4 é dono do postmortem do projeto próprio; I6 lê postmortems alheios como evidência de intenção. V3 e U1 são donos da comparação de jogos parecidos por desempenho de mercado; I6 compara por decisões de design. L1 e L2 são donos do ofício narrativo e M3 do game feel; aqui narrativa e sensação entram como objeto de leitura. A árvore não tem nó próprio para ética e representação; as leituras culturais aparecem aqui só como um tipo de análise que a pessoa reconhece e sabe quando usar.

O alvo é Domínio. Na prática, a pessoa precisa conseguir, sem modelo pronto: escolher um jogo e um recorte que permitam dizer algo novo; jogá-lo de forma que a evidência seja dela e esteja registrada; descrevê-lo de modo que um leitor que nunca jogou entenda o que se faz nele; formular uma tese defensável e sustentá-la com exemplos concretos e contraexemplos; comparar dois jogos pelos aspectos que de fato permitem comparação; separar no texto o que o jogo faz, o que ela sentiu e o que o designer pretendia (e de onde tirou essa intenção); transformar a análise em recomendação ou empréstimo concreto para um jogo dela; e manter o diário por semanas, criando um método próprio de registro. No caminho do dono do plano, que programa a própria engine em C, isso inclui reconstruir uma mecânica a partir da observação, já que o código-fonte quase nunca está disponível. Os números de cursos (tamanho de trabalho, pesos de nota) valem na data da conferência, 06/12/2026, e mudam a cada semestre.

## Tópicos

### Unidade 1: Postura — crítica, resenha e gosto

- **Crítica não é resenha.** As diretrizes do CMS.300 definem a crítica como decompor o objeto e usar conceitos teóricos de modo sistemático, com argumento e evidência; a resenha avalia a qualidade e tende a ser subjetiva. O objetivo declarado de uma análise não é dizer se o jogo é bom ou ruim, e sim explicar o que torna o jogo digno de estudo. [F1]
- **Três papéis diferentes: resenhista, crítico, jornalista.** O curso Game Design Concepts separa quem ajuda a decidir a compra (resenhista), quem explica por que o jogo importa (crítico) e quem relata notícias (jornalista), com Catan como exemplo dos três olhares. Para o designer, só a crítica alimenta diretamente os próprios projetos. [F9]
- **Crítica de designer tem de ser útil para designer.** O mesmo texto opõe uma leitura de xadrez como jogo patriarcal (inútil para quem desenha um jogo de estratégia) à análise das suas mecânicas e dinâmicas (útil). A regra prática é escrever para outros designers, sem nota e sem recomendação de compra. [F9]
- **O contraponto: a crítica de corpo e de cultura também é crítica.** Keogh mostra o custo de cortar tudo o que não é "jogo puro": cutscenes, menus, gráficos, o corpo do jogador e o hardware somem da análise, e com eles casos como a luta contra Psycho Mantis em *Metal Gear Solid*. Para Domínio, a pessoa precisa saber qual das duas posturas um texto está adotando e escolher a sua de propósito. [F14]
- **Experiência própria vale quando qualificada.** As diretrizes dizem que a experiência estética depende da habilidade e do repertório de quem joga; ela é válida desde que qualificada, e não deve ser generalizada. O contraste se faz com walkthroughs, resenhas e o que os desenvolvedores declararam querer. [F1]
- **Intenção do designer exige evidência.** A intenção não se deduz do que aparece na tela: precisa de fato, como entrevista ou postmortem. Isso separa "o jogo faz X" de "o designer quis X". [F1]
- **Gosto entra nas notas, não na tese.** As notas de sessão devem registrar o que agradou, o que irritou e o que surpreendeu; o texto final, porém, não estabelece qualidade. O gosto é dado bruto para achar o que analisar. [F1]
- **Qualidade e sentido são eixos separados.** Konzack avisa que não há ligação entre a qualidade de um jogo (o valor dele para quem joga) e o seu sentido semântico. Um jogo pode ser excelente e quase vazio de significado, ou o contrário. [F7]
- **Convenções que o jogador experiente não vê mais.** O primeiro trabalho do CMS.300 manda ensinar um jogo "hardcore" a quem não joga, ou aprender com quem joga, por 4 a 5 horas, anotando o que foi mais difícil, o que foi mais fácil e o que o professor deu por sabido. O objetivo é tornar visíveis as convenções que bloqueiam o novato. A discussão vale 40% da nota (conferido em 06/12/2026). [F4]
- **Primeira impressão contra visão retrospectiva.** Juul mostra que o jogador entende as regras aos poucos, prevendo pela ficção e pelo gênero e corrigindo com o tempo; a visão do designer ou do teórico é retrospectiva e costuma conflitar com a inicial. Uma análise séria registra as duas. [F12]

### Unidade 2: Coletar evidência jogando

- **Jogar muito e rejogar.** O guia pede terminar o jogo ou conhecer todos os modos, dominá-lo o quanto possível e, se já foi jogado antes, jogar de novo, porque rejogar gera percepções novas. Precisa constar como se jogou: dificuldade, personagem, modo. [F1]
- **Vídeo não substitui jogar.** O CMS.300 exige rejogar para o trabalho e diz que assistir a vídeos de outra pessoa não é aceitável, porque a falta de jogo recente aparece no texto. [F3]
- **Notas durante a sessão, com save de referência.** O guia recomenda anotar durante o jogo o que surpreendeu, o que lembra outra obra e os possíveis exemplos para o texto, e guardar um savegame para voltar ao trecho. [F1]
- **Walkthrough com parcimônia e declarado.** Seguir um walkthrough desde o início reproduz a experiência de outra pessoa, e quem escreve walkthrough ensina a contornar bugs e design quebrado, justamente o que o analista precisa sentir. Usar é permitido para não travar, mas precisa ser declarado, dizendo o que mudou na experiência. [F1]
- **Cheat e hack mudam o que se vê.** Lankoski e Björk aceitam cheat codes para explorar o sistema, mas apontam que eles mudam a transparência e precisam de justificativa. O guia do CMS.300 lembra que cheats, mods e modos alternativos podem ser objetos de análise, porque revelam aspectos não óbvios do jogo. [F8, F1]
- **Sessão não é sistema.** Uma partida é uma instância e difere do sistema geral; conclusões não devem depender de uma sessão só. Formas de conhecer o sistema: jogar repetidamente, testar ações diferentes, observar outras pessoas jogando e, em jogos de mesa, ler o livro de regras. [F8]
- **Recortar antes de descrever.** Jogos atuais são grandes demais para uma descrição completa. Lankoski e Björk recortam *Plants vs. Zombies* nas fases 1 a 10 e *Ico* até o primeiro save point. O guia do CMS.300 pede, ao analisar um trecho, dizer como ele se liga ao resto do jogo e se pede estratégia diferente. [F8, F1]
- **Ler o que já se escreveu.** Resenhas, artigos, press releases, diários de desenvolvimento, postmortems, a caixa e o manual dão o contexto e a história da produção; o guia cita repositórios de caixas e manuais quando a cópia não tem os originais. [F1]
- **Validade de uma descrição.** Lankoski e Björk listam como garantias: descrição rica, declarar a formação e os interesses de quem analisa (para expor vieses), passar muito tempo com o jogo, conferir cada categoria contra a sua definição e pedir que outra pessoa confira a descrição. [F8]

### Unidade 3: Descrever o jogo — instrumentos formais

- **Primitivas: estado, componentes, ações, metas.** No vocabulário de Lankoski e Björk, o estado é o valor de todas as primitivas num instante; componentes são entidades manipuláveis (naves e aliens em *Space Invaders*), alguns definindo o espaço; ações se dividem em ações do jogador, ações de componente (que viram "agentes") e ações do sistema (gerar inimigos, contar pontos); metas podem ser obrigatórias (para vencer) ou não obrigatórias (alternativas estratégicas). Para quem escreve ECS em C, essa lista já é quase um inventário de componentes e sistemas. [F8]
- **Três níveis de descrição.** Primeiro as primitivas e suas relações; depois os princípios de design; por fim o papel de primitivas e princípios no jogo. Os níveis altos dependem dos baixos: não se descreve o papel de um elemento sem antes isolá-lo. A abordagem vem dos padrões de Björk e Holopainen, que por sua vez partem de Alexander. [F8]
- **Padrões de gameplay como vocabulário comparativo.** A wiki mantida por Björk e Holopainen reúne padrões de gameplay extraídos de jogos concretos, com o fim declarado de apoiar design e análise de qualquer tipo de jogo. Serve para dar nome a uma solução e achar outros jogos que a usam. [F24]
- **Descrição geral antes das camadas.** Konzack diz que o defeito do método por camadas é perder o todo ao focar fragmentos; o remédio é escrever uma descrição geral do jogo antes de analisar. Essa descrição separa o espaço virtual (tabuleiro e peças, arena) do playground (a sala, a TV, os controles e os jogadores). [F7]
- **Sete camadas de Konzack.** Hardware, código, funcionalidade, gameplay, sentido, referencialidade e sociocultura, analisáveis em separado; a análise inteira precisa passar por todas, e quem pula uma declara que a análise é incompleta. O exemplo do artigo é *Soul Calibur* no Dreamcast. [F7]
- **Funcionalidade sem saber que é jogo.** Na camada de funcionalidade, Konzack usa as categorias de Aarseth: dinâmica, determinabilidade, transitoriedade (tempo real é transiente, turno não é), perspectiva, acesso (aleatório ou controlado), linking (explícito, condicional, nenhum) e função do usuário (interpretativa, exploratória, configurativa, textônica). [F7]
- **Código pela funcionalidade.** Sem acesso ao código-fonte, Konzack diz que boa parte dele pode ser entendida de forma indireta pela camada de funcionalidade. No caminho do dono do plano, isso casa com o projeto final do UT 121 da NYU, que é fazer engenharia reversa de um jogo existente: reimplementar o comportamento observado e conferir contra o original. [F7, F27]
- **Fatores ludológicos.** Na camada de gameplay: posições (jogador, juiz, mestre), recursos, espaço, tempo, metas e submetas, obstáculos, conhecimento (aberto, oculto, aleatório) e recompensas ou penalidades. Em *Soul Calibur*, o computador ocupa ao mesmo tempo a posição de juiz e de adversário. [F7]
- **Verbos.** O guia do CMS.300 pede descrever o núcleo pelos verbos mais recorrentes: em *Super Mario Bros.*, correr, pular, pegar, deslizar, pisar; em *Tetris*, girar, soltar, limpar. Anthropy e Clark constroem o vocabulário inteiro a partir de verbos e objetos, depois cenas (com "momentos de inversão" e ritmo) e contexto (primeiras impressões, motivos recorrentes, câmera, som). [F1, F15]
- **Regras do mundo contra o que o jogador pode fazer.** O guia separa o modelo que o mundo simula (em *GTA: San Andreas*, pedestres na calçada, trânsito obedecendo regras, ciclo de dia e noite de 20 minutos) do que o jogador tem permissão de fazer (em *Halo*, personagens conversam em cutscene, mas o jogador não escolhe quando falar nem o quê). Cada possível e impossível é uma decisão de design. [F1]
- **Nível de abstração.** Juul define o nível de abstração como a fronteira entre o que é só ficção e o que é ficção implementada nas regras, ou seja, o nível em que o jogador pode agir. *Cooking Mama* deixa fatiar um pepino de várias formas; *Diner Dash* tem ficção parecida, mas não deixa cozinhar, e por isso é outro jogo. Mudar o nível muda o gênero. [F12, F1]
- **Abstração como projeto, decodificação e otimização.** O designer escolhe o que implementar; o jogador decodifica do que o jogo está abstraindo, usando ficção e gênero; e o jogador competitivo reduz a informação ao que importa (baixa os gráficos; no xadrez, a ficção some). Em *StarCraft*, os Zerg dão pouca pista da regra pela ficção, ao contrário de *Age of Empires II*. [F12]
- **A distância entre jogador e jogo.** Avatar dado ou customizável, se pode morrer, manipulação direta sem avatar (*Bejeweled*), seleção de várias entidades (RTS), interação por menu (*SimCity*), como a informação aparece na tela e no som. Esse é o bloco que o guia chama de mediação e interface. [F1]
- **Ferramentas formais abstratas.** Church propõe um vocabulário formal (definível) e abstrato (independente de um jogo) e testa três ferramentas: intenção (o jogador faz um plano próprio executável), consequência perceptível (o jogador entende por que algo aconteceu) e história. Em *Mario 64*, controles consistentes e várias metas por mundo dão intenção; em jogos de esporte com camada estatística, a consequência fica menos perceptível. Ele aponta a tensão entre intenção e história roteirizada e avisa contra usar os termos como jargão vazio. [F10]
- **Skill atoms e skill chains.** Cook decompõe o aprendizado do jogador em ação, simulação, feedback e modelagem, liga os átomos num grafo e marca cada habilidade como dominada, parcial, não exercitada, ativa ou em burnout. O diagrama de *Tetris* mostra que uma mecânica simples gera uma cadeia grande. Burnout cedo corta tudo o que depende daquela habilidade; história e cenário que não levam a habilidade nenhuma são "red herrings". A ferramenta serve para ler jogos dos outros; desenhar a progressão do jogo próprio é de J1. [F13]
- **Progressão contra emergência, e saves.** O guia pede verificar se o jogo impõe sequência, como guia o jogador à ação certa, se há vários caminhos e espaço para comportamento emergente, e onde e quando o jogo deixa salvar. [F1]
- **Regras e ficção sem recontar a história.** Como o cenário se apresenta dentro e fora do jogo e como se liga às regras e metas; a premissa pode ser resumida, mas a análise não pode virar resumo do enredo. [F1]

### Unidade 4: Contexto, gênero e comparação

- **Contexto mínimo: três aspectos.** Desenvolvedora e equipe, gênero e jogos relacionados, contexto tecnológico, contexto sócio-histórico, público e relação com outras mídias. Fora de uma análise histórica, a seção é curta, mas precisa ter pelo menos três deles. [F1]
- **Versão e plataforma exatas.** *Assassin's Creed* de DS é outro jogo que o de PS3; a tecnologia decide duração e até se há final (arcades do início dos anos 80). A lista de erros do CMS.300 cobra o mesmo nas referências: dizer qual *Zelda*, não "é como Zelda". [F1, F2]
- **Gênero como referência.** Konzack trata gênero como referencialidade: ele ajuda a entender o novo pelo antigo. A camada usa as categorias de Caillois (agon, alea, ilinx, mimicry), lembra que a maioria dos jogos digitais é agon e mostra *Soul Calibur* ligado a *Soul Blade*, a *Tekken* e a uma linhagem que vem de *Kung Fu Master*. [F7]
- **Convenção de gênero que sobrevive à tecnologia.** Juul mostra que *Dead or Alive 4* mantém a luta num eixo só, apesar dos gráficos 3D, herdando de *Street Fighter* e *Karate Champ*. A análise precisa distinguir limitação técnica de convenção mantida. [F12]
- **Comparação exige aspectos comparáveis.** Pôr dois jogos no mesmo texto não é análise comparativa; é preciso escolher os aspectos que permitem comparar, por contraste ou por semelhança inesperada. *World of Warcraft* contra *Passage* é um salto grande; *Cooking Mama* contra *Diner Dash* e *KOTOR* contra *Shadows of the Empire* funcionam por compartilharem premissa ou universo. O risco é cair numa "análise dupla". [F1, F2]
- **Comparação em dois tempos.** No exemplo do CMS.300 com *System Shock* e *BioShock*, o primeiro trabalho traça pontos comuns (equipes, primeira pessoa, gravações de áudio) e diferenças (mundos, NPCs); o segundo usa isso para mostrar como cada jogo molda a agência do jogador e a relação com a ficção. [F3]

### Unidade 5: Ler além do sistema

- **Tipos de análise.** O guia lista comparativa, leitura ou interpretação (*Tetris* como metáfora do consumismo, por Murray; leitura psicológica de *Silent Hill 2*), histórica e estudo de caso (*Metal Gear Solid 2* e a quebra da quarta parede como comentário sobre o comportamento do jogador). A interpretação é subjetiva e só convence com evidência e com um método já existente. [F1]
- **Valores da história contra valores da mecânica.** Uma das abordagens sugeridas pelo CMS.300 é contrastar os valores que a história declara com os que a mecânica recompensa. [F3]
- **Dissonância ludonarrativa.** Hocking cunhou o termo em 2007 sobre *BioShock*: a mecânica premia o interesse próprio (colher as Little Sisters) e a história força o jogador a servir a outro. O termo depois foi aplicado a *Call of Duty 4*, *Mass Effect* e *Uncharted* (*Uncharted 4* tem um troféu chamado "Ludonarrative Dissonance" por matar 1.000 inimigos), e o roteirista de *Spec Ops: The Line* defendeu usar a dissonância de propósito. O texto original de Hocking não abriu; o resumo vem de fonte secundária. [F11]
- **Mesmo gameplay, sentidos diferentes.** Konzack diz que dois jogos com o mesmo gameplay e signos diferentes (imagem, som, texto) comunicam sentidos diferentes, e que em *Soul Calibur* a história dos personagens é dispensável para jogar. [F7]
- **Crítica corporificada.** Keogh propõe tratar jogador, hardware, corpo e imagem como um circuito único, rejeita a ideia de imersão (que esconde o corpo e a máquina) e cita *Game Feel*, de Swink, como ferramenta. Para o designer, é a lente que explica por que controle e resposta são parte do sentido. [F14]
- **Camada sociocultural.** Konzack separa o estudo do uso real do jogo (público por gênero, idade, classe; o jogo entre amigos como disputa de poder simbólico) da análise do jogo como artefato, e reconhece que o relato baseado na experiência pessoal é uma forma mais fraca dessa camada. [F7]

### Unidade 6: Escrever a análise

- **Tese explícita no início.** O guia dá exemplos de tese: um sistema de moralidade louvado como complexo que, de perto, é binário; ou a defesa de que *Metal Gear Solid 2* não quebra a imersão, e sim estende o espaço do jogo até o espaço do jogador. A tese aparece na introdução e diz o que será analisado e como. [F1]
- **Poucos aspectos, a fundo.** Escolher cedo um ou dois aspectos e usar as outras seções como apoio, em vez de cobrir tudo. [F1]
- **Teoria antes do argumento.** Começar pela teoria e por como ela se aplica ao jogo, provando que o jogo a confirma, que é exceção ou que mostra o que ela não cobre; não escrever o argumento e colar o vocabulário depois. [F1, F6]
- **Os sinais de um texto fraco.** A lista do CMS.300 inclui: ausência de tese ou de conclusão; termos não definidos; listas de exemplos sem argumento; falta de exemplos concretos; falta de contraexemplos; generalizações como "a sociedade" ou "todo mundo"; termos de aula colados sem domínio; citações enfiadas que não dizem respeito ao parágrafo; e repetir o argumento de um livro como tese própria. [F2]
- **Explicar o jogo a quem não jogou.** A seção de visão geral diz número de jogadores, regras e metas resumidas, o que se faz (verbos), espaços e experiência, sem supor que o leitor conhece o jogo. [F1]
- **Formato da crítica de designer.** Nome e designer; mecânicas centrais descritas o bastante para entender as decisões, sem copiar as regras; dinâmicas e estética e de onde elas saem; metas do designer e se foram cumpridas; balanceamento e usos incomuns de componentes; e mudanças específicas (que regra, que valor, que objeto). "Deixe o jogo mais interativo" não serve. [F9]
- **Conclusão que abre.** Reafirmar a tese e a evidência, e dizer por que o jogo importa para o estudo, o que é inovador e se pode ser aplicado a outros jogos, ou que perguntas ficam. [F1]
- **Tamanhos usados em curso.** CMS.300: 1.000 a 1.200, 1.200 a 1.500 e 1.500 a 1.700 palavras nos três trabalhos (20% a mais na pós), com o terceiro aprofundando o jogo contextualizado no segundo. USC CTIN 190: análise crítica de 1.000 a 1.250 palavras e um Pecha Kucha de 20 slides de 20 segundos sobre um jogo. Valores conferidos em 06/12/2026. [F5, F25]

### Unidade 7: O diário e o repertório

- **Game journals como entrega recorrente.** No GAMES 3710 do Utah (primavera de 2025), os journals são individuais, aparecem em conjuntos nas semanas 3, 9 e 12 e misturam compreensão teórica de design com log de produção; a página dá dois pesos diferentes, 25% e 15%. Compartilhar o texto com a equipe conta como plágio. A coleta do repositório registra os journals do Utah como "jogar e analisar". [F19, F26]
- **Critical play como atividade principal.** Na NYU, a Games 101 é pré-requisito de todas as disciplinas do Game Center, e a página define a atividade central como jogar e escrever sobre jogos; os objetivos incluem descrever qualidades formais, culturais e expressivas. [F21]
- **Escrita semanal curta.** O CMS.608 do MIT exige pelo menos um parágrafo por semana no fórum e diz que a nota não depende da qualidade nem da diversão dos jogos produzidos. [F22]
- **Escolher o jogo pelo que ele permite dizer.** Conhecer bem um jogo não basta; o critério é ter um ponto a ensinar ao leitor. As sugestões do CMS.300 incluem jogo obscuro ou cult que subverte expectativas, valores embutidos, construção do espaço dentro e fora da tela e leitura alternativa guiada pelas leituras do curso. [F3]
- **Aprender com o erro dos outros.** O argumento do curso Game Design Concepts para a crítica de designer é que é mais barato aprender com os erros dos outros do que com os próprios; o fim do diário é a lista do que roubar e do que evitar. [F9]
- **Postmortem alheio como fonte de intenção.** O EAE 3710 do Utah (outono de 2018) tem como leitura obrigatória *Postmortems* de Raph Koster e cobra escrever e apresentar um postmortem. Para I6, postmortens publicados são a evidência de intenção que o guia do CMS.300 exige. [F20, F1]
- **Benchmark como disciplina.** A ISART põe "Analyse et culture du jeu" (história e teoria, benchmark, QA, criatividade) já no primeiro ano de Game Design. [F29]
- **Análise formal como abertura de projeto.** No UT 150 da NYU (2022), o projeto Mechanics Game começa com uma análise formal de um jogo existente antes de criar o próprio. [F30]
- **Situação e experiência de momento a momento.** Upton apresenta o livro como método para projetar e criticar jogos a partir da experiência do jogador momento a momento, com a tese de que a ludicidade surge do encontro de um jogo com um jogador adequado, e não do sistema sozinho. O USC CTIN 488 lê os capítulos 1 a 8 entre as semanas 9 e 13. [F17, F18, F25]
- **Repertório de análises publicadas.** O livro de Fernández-Vara organiza a análise em contexto, visão geral e elementos formais, seguidos de escrita, e traz em apêndice análises de exemplo e uma lista de outras análises publicadas, que servem de ponto de partida para o repertório. [F16]

## Como aparece na prática

- *Soul Calibur* (Namco, 1999) analisado por Konzack camada por camada → mostra o que acontece quando uma camada é pulada por falta de acesso (o código) e como declarar isso no texto. [F7]
- *Plants vs. Zombies*, fases 1 a 10, com tabela de ações de componentes (Peashooter, Sunflower, Squash) → mostra o recorte e a tabela de primitivas como entrega concreta de uma análise formal. [F8]
- *Ico* até o primeiro save point, lido com a teoria de narração fílmica de Bordwell → mostra o limite de aplicar teoria de cinema quando as escolhas do jogador mudam os eventos. [F8]
- *BioShock* e a dissonância ludonarrativa → mostra como uma crítica de um jogador e designer virou termo de trabalho da indústria, contestado depois pela própria equipe de *Uncharted 4* e usado de propósito em *Spec Ops: The Line*. [F11]
- *Mario 64* contra jogos de esporte com camada estatística, em Church → mostra a mesma ferramenta (consequência perceptível) separando dois projetos. [F10]
- *Tetris* em skill chain → mostra que uma análise por habilidades revela tamanho e pontos de abandono que a descrição das regras não mostra. [F13]
- *Cooking Mama* contra *Diner Dash* → mesma ficção e nível de abstração diferente; caso usado por Juul e pelo guia do CMS.300. [F12, F1]
- Luta contra Psycho Mantis em *Metal Gear Solid* → caso em que uma análise só de regras perde o que o jogo faz com o hardware e com o corpo do jogador. [F14]
- Ensinar um jogo "hardcore" a quem não joga por 4 a 5 horas → exercício do CMS.300 que expõe convenções invisíveis para o analista experiente. [F4]

## Armadilhas e erros comuns

- Escrever resenha com nota em vez de crítica; recomendar compra. [F1, F9]
- Analisar de memória ou por vídeo, sem rejogar. [F3]
- Seguir walkthrough desde o início e herdar a experiência (e os desvios de bug) de outra pessoa sem declarar. [F1]
- Tirar conclusão de uma sessão só, como se a instância fosse o sistema. [F8]
- Adivinhar a intenção do designer pelo que se vê na tela. [F1]
- Generalizar a própria experiência ("os jogadores sentem..."). [F1, F2]
- Perder o todo por analisar fragmentos, sem descrição geral antes. [F7]
- Pôr dois jogos lado a lado sem escolher o aspecto comparado e fazer duas análises soltas. [F1, F2]
- Colar vocabulário teórico depois do argumento pronto, ou usar termos como jargão vazio. [F1, F2, F10]
- Recontar o enredo no lugar de analisar a relação entre ficção e regra. [F1]
- Recomendar mudança vaga ("mais interativo") em vez de dizer que regra ou valor mudar. [F9]
- Usar um vocabulário de granularidade errada para a pergunta (fino demais ou grosso demais); Lankoski e Björk mandam simplificar ou adaptar o vocabulário a cada estudo. [F8]
- Tratar a descrição formal como estudo completo: sem uma pergunta, a descrição não responde nada. [F8]

## Fora do alvo

- Definição e teoria de MDA, emergência, flow e progressão — pertencem a I2; aqui só se aplicam.
- Os elementos formais como objeto de design e a previsão do efeito de mudar uma regra — pertencem a I1.
- Playtest do jogo próprio, informal e formal (roteiro, questionário, telemetria) — pertencem a I3 e M2.
- Periodização, cânone e linhagem como saber próprio — pertencem a N1.
- Postmortem do projeto próprio — pertence a P4.
- Comparar jogos parecidos por vendas, preço e desempenho de loja — pertence a V3 e U1.
- Estudos de efeito, etnografia, entrevistas em profundidade, grupos focais e métodos quantitativos que aparecem em *Game Research Methods* — são métodos de pesquisa acadêmica sobre jogadores, além do que um designer de estúdio pequeno precisa. [F23]
- Leituras psicanalíticas, desconstrução e teoria crítica como disciplina (USC CTIN 462) — o nó só exige reconhecer esse tipo de leitura e saber quando cabe. [F31]
- Desenho de curva de progressão e de skill chain do jogo próprio — pertence a J1.
- Construção de game feel — pertence a M3; aqui a sensação de controle é só objeto de leitura.

## Livros e materiais para fichar

| Obra | Capítulos ou partes | Unidades | Por que esta |
|---|---|---|---|
| Clara Fernández-Vara, *Introduction to Game Analysis*, 3ª ed., Routledge, 2024 | caps. 1 a 7 (porquês, preparação, contexto, visão geral, elementos formais, escrita, fechamento) e apêndices de análises | 1, 2, 3, 4, 6, 7 | É o livro do método que as diretrizes do CMS.300 (da mesma autora) resumem; a mesma estrutura de contexto, visão geral e elementos formais. Sumário aberto; edição 2ª de 2019 tem a mesma estrutura de capítulos segundo a busca, não conferida. |
| MIT OCW CMS.300, Fall 2011: *Game Analysis Guidelines*, *Big Red Flags*, *Choosing the Game*, Written Assignment 1 | documentos inteiros | 1, 2, 3, 4, 5, 6 | Material aberto, curto e operacional; lido por inteiro. |
| Brian Upton, *Situational Game Design*, CRC Press/A K Peters, 2017 | sumário divergente (11 capítulos na Routledge, 8 na Perlego); o USC CTIN 488 lê caps. 1 a 8 | 1, 7 | Material da árvore; é o método que trata a crítica pela experiência de momento a momento. Conteúdo dos capítulos não aberto. |
| Petri Lankoski e Staffan Björk (orgs.), *Game Research Methods: An Overview*, ETC Press, 2015 | cap. 3, "Formal analysis of gameplay" | 2, 3 | Acesso aberto; dá o procedimento, as primitivas e os critérios de validade com dois exemplos completos. |
| Lars Konzack, "Computer Game Criticism: A Method for Computer Game Analysis", DiGRA/CGDC 2002 | artigo inteiro | 3, 4, 5 | Método por camadas com análise completa de um jogo; inclui a camada de código, útil para quem faz engine. |
| Anna Anthropy e Naomi Clark, *A Game Design Vocabulary*, Addison-Wesley, 1ª ed. | caps. 2 a 4 (verbos e objetos, cenas, contexto) e 6 (resistência) | 3 | Vocabulário de designer para descrever jogos concretos; Clark leciona na Games 101 da NYU. Só o sumário foi aberto. |
| Jesper Juul, "A Certain Level of Abstraction", DiGRA 2007 | artigo inteiro | 1, 3, 4 | Conceito de nível de abstração com casos; citado pelo guia do CMS.300. |
| Doug Church, "Formal Abstract Design Tools", 1999 | artigo inteiro | 3 | Clássico de praticante sobre vocabulário de análise. |
| Daniel Cook, "The Chemistry of Game Design" | artigo inteiro | 3 | Ferramenta de análise por habilidades, testável. |
| Brendan Keogh, artigo no *Journal of Games Criticism* 1(1) | artigo inteiro | 1, 5 | O contraponto à análise só formal. |
| Curso Game Design Concepts, "Level 19: Game Criticism and Analysis", 2009 | post inteiro | 1, 6 | O formato da crítica de designer para designer. |
| Mary Flanagan, *Critical Play: Radical Game Design*, MIT Press, 2009 | sumário não aberto; o USC CTIN 190 lê pp. 1-10 | 5 | Citado em syllabus; a página da editora recusou o acesso. |

## Fontes

- F1. Clara Fernández-Vara (instrutora), *Game Analysis Guidelines*, MIT OCW CMS.300/CMS.841, Fall 2011. https://ocw.mit.edu/courses/cms-300-introduction-to-videogame-studies-fall-2011/pages/assignments/game-analysis/ (PDF ligado na página) — (lida, PDF inteiro, convertido para texto em 06/12/2026). Postura crítica contra resenha, jogar e anotar, walkthroughs, tipos de análise, contexto, visão geral, elementos formais, conclusão.
- F2. *Big Red Flags that Give Away a Weak Paper*, MIT OCW CMS.300, Fall 2011, PDF ligado em https://ocw.mit.edu/courses/cms-300-introduction-to-videogame-studies-fall-2011/pages/assignments/some-basic-advice/ — (lida, PDF inteiro). Lista de defeitos de um texto de análise.
- F3. *Choosing the Game*, MIT OCW CMS.300, Fall 2011. https://ocw.mit.edu/courses/cms-300-introduction-to-videogame-studies-fall-2011/pages/assignments/choosing-the-game/ — (lida, página inteira). Critério de escolha, rejogar, comparação *System Shock*/*BioShock*.
- F4. *Written Assignment 1: Learning to Play Videogames*, MIT OCW CMS.300, Fall 2011. https://ocw.mit.edu/courses/cms-300-introduction-to-videogame-studies-fall-2011/pages/assignments/written-assn-1/ — (lida, página inteira; pesos conferidos em 06/12/2026).
- F5. *Assignments*, MIT OCW CMS.300, Fall 2011. https://ocw.mit.edu/courses/cms-300-introduction-to-videogame-studies-fall-2011/pages/assignments/ — (lida, página inteira; tamanhos conferidos em 06/12/2026).
- F6. *Some Basic Advice*, MIT OCW CMS.300, Fall 2011. https://ocw.mit.edu/courses/cms-300-introduction-to-videogame-studies-fall-2011/pages/assignments/some-basic-advice/ — (lida, página inteira). Teoria para achar aspectos do jogo, não como enchimento.
- F7. Lars Konzack, "Computer Game Criticism: A Method for Computer Game Analysis", Proceedings of CGDC, Tampere, 2002. https://dl.digra.org/index.php/dl/article/view/17 — (lida, PDF inteiro, convertido para texto). Sete camadas, descrição geral, espaço virtual e playground, análise de *Soul Calibur*.
- F8. Petri Lankoski e Staffan Björk, "Formal analysis of gameplay", cap. 3 de *Game Research Methods: An Overview*, ETC Press, 2015, cópia em https://mediarep.org/server/api/core/bitstreams/049946a6-8e8e-4524-9239-b21ec06e9df1/content — (lida em parte: sumário do livro e a maior parte do cap. 3; o exemplo de *Ico* veio truncado). Primitivas, três níveis, procedimento, validade, armadilhas.
- F9. "Level 19: Game Criticism and Analysis", curso Game Design Concepts, 31/08/2009. https://gamedesignconcepts.wordpress.com/2009/08/31/level-19-game-criticism-and-analysis/ — (lida, post inteiro; o autor não aparece assinado na página lida). Resenhista, crítico e jornalista; formato da crítica de designer.
- F10. Doug Church, "Formal Abstract Design Tools", Game Developer, 1999. https://www.gamedeveloper.com/design/formal-abstract-design-tools — (lida, página inteira).
- F11. "Ludonarrative dissonance", Wikipedia. https://en.wikipedia.org/wiki/Ludonarrative_dissonance — (lida, página inteira; fonte secundária). Origem do termo e usos posteriores.
- F12. Jesper Juul, "A Certain Level of Abstraction", DiGRA 2007. https://www.jesperjuul.net/text/acertainlevel/ — (lida, página inteira).
- F13. Daniel Cook, "The Chemistry of Game Design", Game Developer (ano não conferido). https://www.gamedeveloper.com/design/the-chemistry-of-game-design — (lida, página inteira).
- F14. Brendan Keogh, artigo no *Journal of Games Criticism*, vol. 1, n. 1 (título e ano não conferidos na resposta da leitura). https://gamescriticism.org/articles/keogh-1-1/ — (lida, página inteira).
- F15. Anna Anthropy e Naomi Clark, *A Game Design Vocabulary*, Addison-Wesley, 1ª ed., página da editora (ano não aparece na resposta da leitura). https://www.informit.com/store/game-design-vocabulary-exploring-the-foundational-principles-9780321886927 — (lida, descrição e sumário com seções).
- F16. Clara Fernández-Vara, *Introduction to Game Analysis*, 3ª ed., Routledge, 2024, página da editora. https://www.routledge.com/Introduction-to-Game-Analysis/Fernandez-Vara/p/book/9781032318349 — (lida, descrição e sumário).
- F17. Brian Upton, *Situational Game Design*, página da editora. https://www.routledge.com/Situational-Game-Design/Upton/p/book/9781138031814 — (lida, descrição e sumário de 11 capítulos).
- F18. Brian Upton, *Situational Game Design*, página da Perlego. https://www.perlego.com/book/1571015/situational-game-design-pdf — (lida, descrição e sumário de 8 capítulos).
- F19. Syllabus de GAMES 3710-001, Spring 2025, University of Utah. https://utah.instructure.com/courses/1030397/assignments/syllabus — (lida, página do syllabus; pesos conferidos em 06/12/2026).
- F20. Syllabus de EAE 3710-003, Fall 2018, University of Utah. https://utah.instructure.com/courses/512180/assignments/syllabus — (lida, página do syllabus).
- F21. Games 101, NYU Game Center. https://gamecenter.nyu.edu/courses/games-101/ — (lida, descrição e objetivos; sem leituras nem trabalhos na página).
- F22. Syllabus de CMS.608 Game Design, Fall 2010, MIT OCW. https://ocw.mit.edu/courses/cms-608-game-design-fall-2010/pages/syllabus/ — (lida, página inteira).
- F23. Game Research Methods: An Overview, sumário completo (mesma cópia de F8) — (lida, sumário). Usada para separar o que fica fora do alvo.
- F24. Gameplay Design Patterns, wiki mantida por Staffan Björk e Jussi Holopainen. https://gdp.cse.chalmers.se/ — (lida, só a página inicial).
- F25. `pesquisa-curriculos/nav-usc-syllabi-design.md` (USC CTIN 488 Spring 2025 e Fall 2024; CTIN 190 Fall 2022) — (lida pela cópia do repositório).
- F26. `pesquisa-curriculos/utah-eae.md` — (lida pela cópia do repositório). Game journals no 3710 e Koster como leitura.
- F27. `pesquisa-curriculos/nyu-game-center.md` (UT 121 com engenharia reversa; Games 101; Thesis com projeto de crítica) — (lida pela cópia do repositório).
- F28. `pesquisa-curriculos/cursos-abertos.md` (CMS.608 e CMS.300, leituras) — (lida pela cópia do repositório).
- F29. `pesquisa-curriculos/isart.md` — (lida pela cópia do repositório).
- F30. `pesquisa-curriculos/nav-nyu-ut150-la-2022.md` — (lida pela cópia do repositório).
- F31. `pesquisa-curriculos/usc.md` (CTIN 462 Critical Theory and Analysis of Games; CTIN 190) — (lida pela cópia do repositório).
- F32. `arvore-de-habilidades.md`, `lista-de-requisitos.md`, `pesquisa-curriculos/00-mapa-de-requisitos.md` e as seções "Escopo" de I1, I3, I7, M2 e N1 em `detalhamento/` — (lida pela cópia do repositório, só as linhas e seções citadas).
- F33. Clint Hocking, "Ludonarrative Dissonance in Bioshock", blog Click Nothing, 2007 — (só citada; o endereço original redireciona para outro site).
- F34. Mia Consalvo e Nathan Dutton, "Game analysis: Developing a methodological toolkit for the qualitative study of games", *Game Studies* 6(1), 2006 — (só citada; o servidor recusou a conexão).
- F35. Jim Bizzocchi e Joshua Tanenbaum, "Well Read: Applying Close Reading Techniques to Gameplay Experiences", em *Well Played 3.0*, ETC Press, 2011 — (só citada; o endereço do PDF não resolveu).
- F36. Mary Flanagan, *Critical Play: Radical Game Design*, MIT Press, 2009 — (só citada, pelo syllabus do USC CTIN 190 em F25; a página da editora devolveu 403).

## Sem fonte conferida

- **Método de registro de sessão com objetos, interface, mapa de interação e log de jogo.** A caixa de ferramentas de Consalvo e Dutton é a referência mais citada para um diário estruturado, mas o artigo não abriu (F34).
- **Leitura atenta em várias passadas (jogador ingênuo e jogador crítico).** Atribuída a Bizzocchi e Tanenbaum; o capítulo não abriu (F35).
- **Exercícios de "jogar como designer" em *Game Design Workshop*.** A página da editora devolveu outro livro, e o sumário do capítulo 1 não foi conferido.

## Lacunas

- **Sumário de *Situational Game Design* diverge.** A Routledge lista 11 capítulos (Epistemology, Constraints, Situations, Interactivity, Choices, Consequences, Anticipation, Goals, Performance, Narrative, Meaning); a Perlego lista 8 (Introduction, Situations Constraints and Moves, Playfulness, Anticipation, Goals, Methods, Narrative, Meaning). O USC CTIN 488 lê os caps. 1 a 8, o que bate melhor com a Perlego. Os conceitos internos do livro (restrições, movimentos interpretativos, antecipação) não foram conferidos; a única página com o texto encontrada era de distribuição não autorizada e não foi aberta.
- **Peso dos game journals no Utah.** A mesma página dá 25% (seção Evaluation) e 15% (tabela de pesos). O valor mais conservador para a importância da tarefa é 15%. Formato e roteiro dos journals não constam na página.
- **Game Studies inacessível.** gamestudies.org recusou conexão em todas as tentativas: ficaram sem leitura Consalvo e Dutton (F34), Sicart, "Against Procedurality", e a análise de Montfort que o guia do CMS.300 cita como modelo.
- **Aarseth, "Playing Research" (2003).** Procurado como fonte sobre níveis de envolvimento do analista; nenhuma cópia aberta.
- **Hocking (2007).** O texto original não abriu; o conteúdo do tópico vem da Wikipedia (F11).
- **Autoria de F9.** A página lida não traz o nome do autor; a atribuição comum do curso Game Design Concepts não foi conferida.
- **Limite de buscas e de acesso.** A cota de WebSearch da sessão esgotou e alguns domínios (ocw.mit.edu, half-real.net) ficaram com a verificação de segurança limitada no fim do trabalho; o syllabus do CMS.300 e a página de *Half-Real* ficaram sem leitura. Também faltou uma fonte de praticante sobre manter diário de jogos fora do contexto de curso (blog ou palestra de designer).
- **Edição de Fernández-Vara.** A página da Routledge mostra a 3ª edição (2024); a busca dá o mesmo sumário para a 2ª (2019), sem conferência direta.
