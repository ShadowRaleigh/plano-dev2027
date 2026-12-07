# Q3 Portfólio

Alvo: Domínio. Precisa antes: R2 (e os degraus seguintes, que produzem as peças). Detalhado em 06/12/2026.

## Escopo

Q3 cobre o conjunto de material com que uma pessoa mostra o que sabe fazer em jogos a quem decide sobre ela: a página de portfólio, a página de cada projeto (o estudo de caso), o vídeo curto de cada projeto, a versão jogável, o código exposto como peça, a declaração honesta do papel em trabalho de equipe, o currículo e a carta que apontam para tudo isso, e a preparação para a conversa que vem depois (triagem, teste prático, entrevista). O fio do nó é o leitor: um recrutador ou gerente com pouco tempo, que lê em etapas e não instala nada, e cada decisão (que projeto entra, em que ordem, com que vídeo, em que formato jogável) se justifica pelo que esse leitor consegue verificar em poucos minutos. As escolas usam esse formato no último ano: DigiPen fecha com GAM 400/450 (portfólio pessoal), Sheridan com Professional Profile Development 1 (Strategy) e 2 (Execution), NYU com Survival Skills e ENJMIN com um vídeo de portfólio avaliado.

O nó termina onde começam os vizinhos. O jogo em si e o que o torna bom pertencem aos degraus R2 a R5 e aos nós técnicos e de design; Q3 só escolhe, recorta e apresenta. A cadeia de captura e codificação de vídeo no Windows, a série de vídeos e a leitura de retenção são de V6; aqui fica só o vídeo curto por projeto, com duração, ordem e legenda. Press kit, contato com imprensa e criadores são de V4; página de loja, trailer de venda e demo como ferramenta de marketing são de V1. O pitch para publisher ou edital, com dinheiro envolvido, é de U2, e o pacote de build que uma chamada pede é de U2 e U4; Q3 só registra que o mesmo portfólio serve de prova de capacidade nesses dossiês. O README e a documentação técnica do repositório são de P6; aqui o código entra como peça de leitura rápida. A técnica de exportar para web (Emscripten) é tratada aqui só no que o portfólio exige; o laço do jogo é de D1, a plataforma da engine própria é de T1 a T10. Direitos sobre trabalho feito para terceiros e NDA ficam em U5; aqui só a regra de crédito e o cuidado de não revelar título não anunciado.

Domínio, na prática, quer dizer: construir do zero e publicar uma página com jogos jogáveis (pelo menos um no navegador, compilado do C), um vídeo curto de cada projeto e a descrição do que foi feito pessoalmente em cada um; ter duas seleções diferentes do mesmo acervo, uma para vaga de design e outra para vaga de programação de gameplay ou engine, e defender cada corte; escrever o currículo de uma página que leva a ela; e sustentar numa entrevista cada linha que a página afirma. Limites de plataforma (itch.io, GitHub Pages, SmartScreen, autoplay de navegador, flags do Emscripten) foram conferidos em 06/12/2026 e mudam com o tempo; os conselhos de recrutadores vêm de artigos e páginas de estúdios de 2007 a 2026 e refletem a prática de quem escreveu, não uma norma da indústria.

## Tópicos

### Unidade 1: Quem lê e como lê

- **As quatro barreiras do currículo.** Levy descreve o caminho de uma candidatura como quatro leitores em sequência: triagem de RH que procura palavras-chave sem saber fazer jogos, gerente de contratação que confere se as habilidades batem com a vaga (e abre LinkedIn e portfólio), entrevista por telefone que precisa justificar o custo de trazer a pessoa, e entrevistas presenciais em que o currículo recebe cinco minutos ou menos e costuma render uma pergunta sobre um item. Cada peça do portfólio tem de passar pela barreira em que será lida. [F10]
- **O leitor não instala e não lê documento longo.** O mesmo autor diz que o revisor gasta cerca de um minuto no currículo e só depois, se houver tempo, abre o site; dificilmente instala jogos, lê documentos inteiros ou abre planilhas. Daí a recomendação de um vídeo curto por peça. Lazy Foo pede o mesmo do lado de programação: evitar pedir que o revisor baixe executável desconhecido. [F8, F14]
- **O portfólio pesa mais que o currículo para chegar à entrevista.** Levy relata que o retorno mais frequente que dava a currículos era "trabalhe no seu portfólio" e que um portfólio forte foi o fator isolado que mais levava a uma entrevista por telefone. A Creative Assembly, citada por Mann, diz que quer ver o portfólio, com trabalho comprovado e a capacidade de falar do processo. [F8, F18]
- **A proporção de concorrentes.** Lazy Foo registra, como relato próprio, um estúdio pequeno com mais de 100 candidatos por vaga e dois ou três considerados a sério, e uma divisão aproximada: metade só com trabalho de faculdade, 10% com um projeto Unity, 5% com Unity ou Unreal mais demos de baixo nível e 5% com jogos fortes e habilidade de baixo nível. O número é anedótico, mas mostra onde fica a fatia que passa. [F14]
- **O processo de um estúdio grande.** A Riot descreve quatro etapas (candidatura revisada por recrutador, conversa com recrutador, série de entrevistas especializadas sobre trabalho passado, ofício e valores, oferta), diz que a revisão de portfólio depende do papel e que algumas áreas, entre elas engenharia e game design, têm teste para fazer em casa. [F13]
- **O mercado próximo usa Unity.** Na 1ª Pesquisa Nacional da Indústria de Games (Abragames e ApexBrasil, divulgada em 2022, dados de 2021), 83% dos estúdios brasileiros usavam Unity e 23% Unreal; 57% venderam serviços ou jogos para fora do país. Para quem quer vaga ou trabalho contratado no Brasil, um portfólio só com engine própria em C fala com a minoria; a peça em engine comercial vem de H1. [F31, F14]

### Unidade 2: Seleção e curadoria do acervo

- **Poucas peças, todas fortes.** As fontes convergem em pouco: Seemann (Massive) pede de dois a quatro projetos ligados à vaga; Frencic (WPI) fala em três a cinco, com um portfólio júnior típico de dois a quatro projetos polidos, um jogo de game jam e um estudo de caso mais profundo; a Riot diz que poucas peças fortes valem mais que mostrar tudo. A faixa mais curta (2 a 4) é a mais conservadora. [F19, F20, F12]
- **Terminado e pequeno vence grande e pela metade.** Levy manda começar por jogos pequenos, completos e polidos, feitos sozinho se não houver equipe de confiança, e sugere sair da faculdade com cerca de um jogo lançado por ano de curso. Frencic lista como erro subir projetos inacabados e ambiciosos demais, trabalhos fracos de disciplina e ideias sem nada jogável. [F8, F20]
- **Evidência do ciclo inteiro.** Para Levy, a peça mais forte é o jogo lançado, porque prova que a pessoa terminou, publicou e reagiu a retorno de jogadores (métricas, comentários, resenhas), e o portfólio deve dizer como esse retorno mudou o trabalho. [F8]
- **Casar a peça com a vaga.** Levy sugere usar as ferramentas que os estúdios oferecem ao público para produzir trabalho no gênero da vaga (editores de mod de RPG para missões, editores de RTS para um protótipo de MOBA); Seemann e Frencic pedem foco em uma ou duas áreas (gameplay, nível, sistemas) para o portfólio ter direção. [F8, F19, F20]
- **A sequência de projetos de um programador.** Lazy Foo propõe um clone de Tetris primeiro, depois um projeto de cerca de um ano com prazo fixo (um plataforma, por exemplo), e por fim um jogo de conclusão polido e uma demo técnica; diz que mostrar só Unity é sinal ruim e que o trabalho de baixo nível em C++ deve aparecer ao lado de um projeto Unity e um Unreal. Duffy (2007) pede, como amostra, um jogo completo e jogável com código e executável. [F14, F15]
- **Profundidade num sistema.** Um revisor citado num fórum de programação de jogos diz que quer ver um sistema não trivial construído quase sozinho, com indicação clara de onde começar a ler o código; a mesma ideia aparece em Lazy Foo como "acesso fácil ao código". O fórum respondeu 403 e o trecho só foi visto em resumo de busca. [F34, F14]
- **O projeto de portfólio como disciplina.** No catálogo da DigiPen, GAM 400/450 é o projeto em que o aluno prepara o portfólio pessoal: ou um projeto novo para demonstrar uma habilidade profissional específica, ou um projeto anterior levado a qualidade muito alta. Os capstones de design da mesma escola pedem "uma experiência completa adequada a portfólio". É a decisão de Domínio: em vez de mais uma peça, polir a que já existe. [F1]
- **Jogos de equipe curtos como fonte de peças.** Na CMU, 53-471 termina o semestre com quatro jogos feitos em equipes que rodam papéis, explicitamente para portfólio. Os degraus R2 e R3 da árvore produzem esse acervo. [F7]
- **Duas seleções do mesmo acervo.** Riot organiza a orientação por disciplina e diz que o que se espera varia com o papel; Levy diz que o que importa é a prova da habilidade da vaga e nada mais. Para o dono do plano, que é generalista, isso vira duas páginas de entrada (ou duas ordens) sobre o mesmo acervo: uma que abre pelos sistemas e documentos de design, outra que abre pelo código e pela demo técnica. [F12, F8]

### Unidade 3: A página de cada projeto

- **Estrutura de estudo de caso.** Frencic resume o caso como problema, meta de design, protótipo, iteração (o que falhou, o que mudou, que retorno veio) e resultado final, e pede em cada página o papel, uma imagem ou GIF de capa, um resumo curto e as ferramentas usadas. [F20]
- **Contar a história, inclusive o que foi rejeitado.** Seemann pede o contexto e não só o artefato final: o desafio, o papel, como foi a colaboração e o que se aprendeu; ideias inacabadas e alternativas descartadas mostram criatividade e flexibilidade. A Riot pede o mesmo para arte conceitual: iterações, referências, razões das escolhas, o raciocínio e não só o produto. [F19, F12]
- **Documentos que cabem no tempo do leitor.** Levy lista formatos que provam design sem exigir leitura longa: tratamento de 5 a 7 páginas em vez de documento de 75 ou mais, brief de uma feature nova num jogo conhecido com wireframes e a justificativa no topo, avaliação de balanceamento a partir de várias sessões de jogo, redesenho de uma tela ruim de um jogo popular, planilha de balanceamento limpa e anotada, e protótipo de papel documentado. Mann diz que nenhum recrutador lê um documento de design de 40 páginas. [F8, F18]
- **Registrar o processo enquanto ele acontece.** O módulo DES101 de Abertay inclui "capturar o processo de design" como portfólio documentado, ao lado de reflexão escrita. Sem registro feito na hora, o estudo de caso vira reconstrução de memória. [F5]
- **O que um caso técnico precisa responder.** A lista de expectativas de Mike Acton para engenheiros (palestra da GDC de 2019, aqui pela transcrição comentada de Adam Johnson) serve de roteiro para a página de uma peça de engine: qual problema exato, quais os valores reais dos dados, qual o hardware alvo e como ele moldou o desenho, quando foi feito o último profiling de tempo e de memória, como os dados estão dispostos na memória, quais os critérios de pronto. Esse é o vocabulário do caminho orientado a dados do dono do plano, e uma página que responde a isso fala diretamente com um líder de engine. [F22, F35]
- **Uma subseção por projeto.** Mann pede uma seção própria para cada projeto, com imagens e vídeo de gameplay, e conteúdo que mostre o melhor no menor tempo. [F18]

### Unidade 4: Papel, crédito e honestidade

- **Crédito descreve o papel, não o desempenho.** O guia de crédito da IGDA (versão 10.1, março de 2023) tem como princípio que o crédito reflete a posição ocupada na equipe, não o quão bem ela foi exercida, e exige nome, sobrenome e papel associado (ATTR.1). [F21]
- **O direito de citar o crédito e o limite do NDA.** A regra USAG.4 diz que a pessoa pode listar o crédito em currículo ou referência pública como aparece no jogo ou como achar melhor, mas é responsável por não revelar informação não pública nem título não anunciado; as formas aceitas para mencionar projeto não anunciado são "[Unannounced Title]", "[TBA]" ou "[Redacted]". [F21]
- **Fabricar crédito queima a pessoa.** O mesmo guia desaconselha inventar crédito e avisa que é fácil perceber quando alguém fala acima do próprio nível ou descreve trabalho que não fez; quem reivindica um crédito deve estar pronto para discutir o envolvimento real. [F21]
- **O crédito oficial falha com frequência.** Na pesquisa de 2023 do grupo de crédito da IGDA, 51,3% dos respondentes (299 de 582) disseram receber crédito oficial "nunca", "raramente" ou "às vezes", e 83,1% não sabiam ou diziam que o empregador não tinha política de crédito. Por isso o portfólio é muitas vezes a única prova do papel de alguém. [F21]
- **Limiares de crédito como referência.** O guia recomenda creditar quem trabalhou 30 dias ou mais, permite omitir "Lead" de quem passou menos de 50% do ciclo como líder e manda listar em nível inferior ("Additional Design") contribuições abaixo de 30 dias; dias de crunch não contam a mais. Esses números ajudam a descrever com honestidade a própria participação num projeto de equipe. [F21]
- **Títulos sem inflar.** Levy manda usar "Team Lead" em vez de "Executive Producer" e "Designer" em vez de "Lead Designer" em projeto de estudante. Mencher, do lado de quem contrata, recomenda perguntar exatamente que partes de um projeto grande o candidato construiu e como foi a colaboração. [F10, F16]
- **A página de ex-alunos como modelo de declaração de papel.** Os portfólios de ex-alunos do BVW da CMU registram por projeto a composição da equipe (dois programadores, dois artistas, um de som), a plataforma e a restrição da rodada, o que deixa claro o que cabia a cada um. [F36]

### Unidade 5: O vídeo curto de cada projeto

- **Duração.** As fontes discordam: Levy pede um vídeo de 90 segundos ou menos por peça; a Riot pede cerca de um minuto para reel de animação, VFX e rigging; Reames aceita no máximo dois minutos e prefere um minuto bom a dois com peças fracas. O teste de diagnóstico da árvore usa um minuto. A ENJMIN avalia um vídeo de portfólio de 5 minutos, mas como trabalho de curso (50% da nota, ao lado de um dossiê individual), não como peça para recrutador. O valor mais conservador para a peça pública é um minuto. [F8, F12, F17, F4]
- **O que o vídeo mostra.** Para Levy, o vídeo cobre o trabalho, as metas de design, como foram atingidas e como o retorno de jogadores foi tratado; na ENJMIN, o vídeo apresenta o portfólio com observações sobre realizações pessoais e de grupo. Um vídeo só de gameplay sem dizer o que a pessoa fez não cumpre o critério da árvore. [F8, F4]
- **O melhor primeiro e corte sem dó.** Reames manda abrir com nome e contato e ir direto ao trabalho, pôr o material mais forte no começo, cortar peça fraca em vez de completar tempo e pôr trabalho novo no início de um reel antigo. [F17]
- **Formato e reprodução.** Reames recomenda hospedagem em serviço de streaming (Vimeo ou YouTube), arquivo para download de até 50 MB e conferir que o vídeo toca no celular. A Riot pede para testar se o reel está acessível. [F17, F12]
- **Vídeo embutido na página.** Pelo guia de autoplay da MDN, navegadores só deixam tocar sozinho vídeo sem áudio ou mudo, ou depois de interação do usuário; a forma recomendada é `<video autoplay muted playsinline controls>`, e `playsinline` é exigido pelo Safari. Um loop de gameplay na capa do projeto precisa ser mudo; quando `play()` falha com `NotAllowedError`, mostra-se um botão. [F30]
- **Reel na capa ou não.** Mann aconselha não abrir a página inicial com um reel e sim com a personalidade e os projetos; Lazy Foo pede um "gancho de 30 segundos". Duffy (2007) dizia que programador não precisa de reel. A árvore exige vídeo por projeto, o que resolve a divergência: vídeo dentro de cada projeto, não necessariamente na capa. [F18, F14, F15]

### Unidade 6: O jogo jogável, do C para o navegador e para o Windows

- **Exportar C para web com raylib.** A wiki do raylib manda usar o SDK do Emscripten, compilar a biblioteca com `PLATFORM_WEB` e `GRAPHICS_API_OPENGL_ES2` (ou ES3, que exige `-s MAX_WEBGL_VERSION=2`), ligar com `-s USE_GLFW=3`, usar `--shell-file` com o `minshell.html` e empacotar os assets com `--preload-file`. A saída é `.html`, `.js`, `.wasm` e `.data`. [F24]
- **O laço precisa devolver o controle ao navegador.** O README do SDL3 para Emscripten explica que um `while` infinito não funciona porque a thread principal do navegador precisa ficar livre; o trabalho de cada quadro vai numa função que retorna rápido, chamada por `emscripten_set_main_loop(mainloop, 0, 1)`, e com fps 0 o ritmo segue `requestAnimationFrame`. A wiki do raylib dá o mesmo conselho (`UpdateDrawFrame()` com estado global) e oferece `-s ASYNCIFY` como saída com pequena perda de desempenho; com ASYNCIFY, `WindowShouldClose` insere espera fixa (16 ms no raylib 5.5, 12 ms no 5.6) que pode causar engasgos. Um jogo com o laço de D1 já separado em "atualiza e desenha um quadro" porta sem reescrever. [F25, F24]
- **Memória do heap web.** A wiki do raylib diz que o padrão é 16 MB, sugere fixar o máximo necessário (exemplo de 64 MB com `-s TOTAL_MEMORY=67108864`) e marca `ALLOW_MEMORY_GROWTH` como não recomendado; o README do SDL3 recomenda `ALLOW_MEMORY_GROWTH=1` para programas maiores. Fixar o tamanho é o caminho mais conservador e combina com alocadores de tamanho conhecido; a divergência está em Lacunas. [F24, F25]
- **Áudio bloqueado até o primeiro clique.** O SDL3 explica que o navegador descarta o som até haver interação do usuário e sugere uma camada "clique para jogar"; o itch.io já usa "Click to Play" por padrão e avisa que o som pode sair mudo com início automático. A wiki do raylib registra a falha "ccall is not defined" no áudio e a correção com `-s EXPORTED_RUNTIME_METHODS=ccall`. [F25, F23, F24]
- **Save no navegador.** O sistema de arquivos padrão do Emscripten (MEMFS) vive na RAM e some ao fechar a aba; IDBFS persiste em IndexedDB mas é assíncrono, e o dado não está seguro até a sincronização terminar, o que pode levar alguns quadros. `--embed-file` serve para pouco dado, porque o jogador baixa tudo a cada carga. [F25]
- **Threads na web pedem cabeçalhos.** Código com pthreads só funciona se a página for servida com Cross-Origin-Opener-Policy e Cross-Origin-Embedder-Policy (que liberam SharedArrayBuffer); na thread principal, `pthread_join` e mutex viram espera ativa e podem travar a aba, e `PROXY_TO_PTHREAD` roda o `main()` fora dela. O GitHub Pages não documenta cabeçalhos próprios e a página do itch.io não fala do assunto; para portfólio, o build web sem threads é o mais seguro. [F26, F25, F28, F23]
- **Testar como o leitor vai abrir.** A wiki do raylib avisa que abrir o HTML gerado direto do disco pode falhar e manda servir com `python -m http.server 8080` ou `emrun`; o cache do navegador esconde mudanças (Ctrl+F5). [F24]
- **Regras do itch.io para HTML5.** O ZIP precisa ter `index.html`, no máximo 1.000 arquivos, 500 MB extraídos, 200 MB por arquivo e 240 caracteres de caminho; nomes são sensíveis a maiúsculas, caminhos absolutos falham e só ZIP é aceito. O modo de exibição escolhe entre embutir com tamanho fixo e abrir em tela cheia, e jogo HTML5 só aceita doação; venda exige versão para baixar. [F23]
- **O executável para Windows e o SmartScreen.** Pela documentação da Microsoft, um `.exe` sem assinatura mostra "Windows protected your PC" e o usuário precisa escolher "Run anyway"; assinatura própria (self-signed) tem o mesmo efeito, e no Windows 11 o Smart App Control pode bloquear executável sem assinatura e sem reputação. Mesmo assinado, um binário novo é marcado como não reconhecido até acumular reputação, sem limiar exato, em semanas e centenas de instalações. Certificado EV não pula mais o aviso. O serviço Artifact Signing da Microsoft começa em US$ 9,99 por mês e exige validação de identidade. [F27]
- **Consequência para o portfólio.** Juntando a Microsoft e Lazy Foo (não pedir ao revisor que baixe executável desconhecido): a peça principal deve rodar no navegador; o `.exe` fica como opção secundária, com o aviso do SmartScreen explicado na página. [F27, F14]

### Unidade 7: A página, a hospedagem e o código à vista

- **Formato on-line e sem senha.** A Riot prefere portfólio on-line (site pessoal ou ArtStation), aceita PDF só para papéis sem movimento, pede senha apenas para trabalho sob NDA (com a senha na candidatura) e manda pôr o link no currículo e no formulário, porque o link pode quebrar. [F12, F13]
- **Navegação e teste.** Seemann pede um portfólio fácil de navegar, limpo, com todo link, imagem, vídeo e protótipo funcionando, testado com outras pessoas e iterado; Lazy Foo pede nome profissional no domínio, só os melhores projetos, acesso fácil ao código e vídeo ou imagem para quem não roda a plataforma. [F19, F14]
- **Personalidade e poucas ferramentas.** Seemann sugere desenhar o portfólio de modo que reflita o gosto da pessoa, em vez de mandar imagens por link de compartilhamento, e listar só as poucas ferramentas que se domina de fato; Mann pede a página inicial com a personalidade da pessoa. [F19, F18]
- **GitHub Pages como hospedagem.** Limites documentados: site publicado de até 1 GB, repositório recomendado até 1 GB, banda "soft" de 100 GB por mês, 10 builds por hora (sem limite quando o deploy é por GitHub Actions próprio), deploy com tempo-limite de 10 minutos e um site de usuário por conta. O uso principal como negócio ou comércio é proibido, o que importa quando a página pessoal virar a do estúdio. [F28]
- **itch.io para os jogos, site próprio para o resto.** Frencic recomenda builds jogáveis no itch.io e código no GitHub; o itch.io cuida da tela cheia, do botão de tela cheia e da marcação "Mobile Friendly". A página pessoal aponta para lá. [F20, F23]
- **Fixar o que deve ser lido no GitHub.** O perfil do GitHub permite fixar até seis itens (repositórios e gists) e ordená-los; é a vitrine que o revisor vê primeiro no perfil. [F29]
- **Código como amostra.** A lista de Duffy para candidatos a programador põe a amostra de código como item próprio, de preferência o código e o executável de um jogo completo e jogável, ao lado de C++ fluente, álgebra linear 3D básica, experiência de equipe e currículo ajustado a cada vaga. Mencher, do lado de quem contrata, aceita código aberto e mods como demo quando o trabalho profissional está sob NDA. [F15, F16]

### Unidade 8: Currículo, carta e perfil

- **Currículo de uma página, com o link.** Levy fixa uma página, com nome e contato, link do portfólio, educação e trabalho como obrigatórios; o resto é opcional. Mann também pede uma página, só com o que importa à vaga, e candidatura ajustada a cada estúdio em vez de currículo genérico. [F10, F18]
- **Projeto como emprego.** Para quem não tem emprego na área, Levy manda agrupar por projeto e tratar cada um como uma entrada de trabalho, com duas a três linhas, cada uma uma "hero story" diferente. [F10]
- **O que cortar.** Tudo o que a pessoa não quer ver perguntado numa entrevista: empregos de verão sem relação, cargos em clubes, linguagens obscuras que não sabe defender, declaração de missão genérica, hobbies, lista de disciplinas e projetos velhos que não fortalecem mais. [F10, F8]
- **Hero stories e currículo de fracassos.** Levy sugere escrever antes, em tópicos, as histórias de trabalho que provam a adequação (o exemplo dele: 22 iterações de um protótipo em 24 horas, conferidas contra metas escritas) e um "currículo de fracassos" (ideia que ele atribui a Tina Seelig) com os maiores erros e o que se aprendeu, para responder a perguntas sobre falha. [F9]
- **Carta curta e ajustada.** Levy recomenda carta ou e-mail de dois a três parágrafos por vaga, embora diga que viu cartas pesarem pouco; a Riot diz que a carta é opcional e que a candidatura não pode ser alterada depois de enviada. [F10, F13]
- **O perfil é buscado.** Levy relata que parceiros de RH procuram candidatos no LinkedIn e repassam ao gerente; por isso as experiências-chave precisam estar visíveis no perfil, não só no currículo. [F9]
- **Disciplina de carreira nas escolas.** NYU Survival Skills cobre currículo, portfólio, busca de vaga e tipos de carreira dentro e fora da indústria; Abertay CMP424 trabalha avaliação técnica, CV e portfólio, expectativas da indústria e simulação de entrevista; a semana 7 do CTIN 458 da USC é dedicada a currículo, portfólio, entrevistas e networking; o GME704 de Glyndŵr avalia por portfólio mais apresentação ou entrevista simulada. [F3, F5, F6, F37]

### Unidade 9: Entrevista e teste

- **Etapas e tipos de pergunta.** Lazy Foo descreve triagem por telefone (currículo, portfólio e algoritmos básicos), teste com respostas certas, e entrevistas ao vivo abertas por área (gameplay, matemática e física, algoritmos, arquitetura de engine, rede). Exemplos de C e memória: custo de herança e polimorfismo, misturar `malloc`/`free` com `new`/`delete`, otimizar um trecho sem mudar as funções; de matemática: ângulos de Euler contra matriz contra quaternion, representação de ponto flutuante, colisão de polígonos convexos. Do pedido ao primeiro dia ele estima dois a três meses. [F14]
- **Teste com várias respostas.** Mencher recomenda testes de raciocínio com várias soluções e pede a mais otimizada; o exemplo é achar o número que falta entre 99 inteiros embaralhados de 1 a 100 (marcar 100 flags, ou somar e subtrair de 5050, ou ordenar e procurar o buraco). Ele também manda avisar o candidato com antecedência sobre o teste. [F16]
- **Sinais de alerta de quem contrata.** Mencher lista culpar os outros por projeto não lançado, dizer que conserta qualquer coisa, desprezar os colegas, programar jogos sem jogar o jogo e tratar programação só como ganha-pão; como sinal bom, testar o próprio trabalho antes de entregar e falar do jogo do estúdio com palavras próprias. [F16]
- **Preparação pelo estúdio.** Levy manda jogar cada jogo do estúdio por pelo menos 20 minutos, pesquisar os entrevistadores (pedindo os nomes ao RH) e preparar perguntas sabendo o que elas sinalizam; perguntar logo quando se vira líder é, para ele, um grande sinal de alerta. [F11]
- **Defender o que está escrito.** Lazy Foo manda não mentir nem inflar e estar pronto para defender cada item; o guia da IGDA diz o mesmo sobre créditos. A página e o currículo são a pauta da entrevista. [F14, F21]

### Unidade 10: Manter o portfólio vivo

- **Estratégia e execução como fases.** Sheridan divide a disciplina em Professional Profile Development 1: Strategy (sétimo semestre) e 2: Execution (oitavo), em paralelo com Studio Practice; a grade não traz a ementa, mas a divisão indica decidir o alvo antes de produzir. [F2]
- **Balanço do que se domina e do que falta.** O dossiê individual da ENJMIN que acompanha o vídeo pede um resumo das competências adquiridas e das que ainda faltam dominar (cerca de 10 páginas na primeira sessão, cerca de 20 na segunda). O GME704 de Glyndŵr inclui definir metas e prática reflexiva. É a ponte entre o portfólio e o diagnóstico da árvore. [F4, F37]
- **Retorno de fora e depois de cada recusa.** Mann pede mostrar o portfólio a colegas e recrutadores, não só a amigos e família, pesar a crítica pelo público a que serve e pedir retorno depois de cada recusa. Seemann pede o mesmo ciclo de testar e iterar. [F18, F19]
- **Trocar, não acumular.** Levy manda tirar projetos velhos que não fortalecem mais a candidatura e Reames manda pôr o trabalho novo no começo; o acervo cresce, a vitrine não. [F10, F17]

## Como aparece na prática

- DigiPen GAM 400/450 → a escola dedica um projeto inteiro do último ano ao portfólio individual, depois de anos de projetos em equipe, e admite como entrega o polimento de um projeto antigo. [F1]
- ENJMIN US3333 → o vídeo de portfólio de 5 minutos vale metade da nota do módulo, ao lado de um dossiê sobre competências adquiridas e a adquirir; vídeo e reflexão andam juntos. [F4]
- CMU 53-471 → quatro jogos por semestre em equipes com papéis rotativos, apresentados como peças de portfólio. [F7]
- Portfólios de ex-alunos do BVW (CMU) → páginas por projeto com equipe, papéis, plataforma e restrição da rodada, que é o formato de declaração de papel pedido pela árvore. [F36]
- Riot Games → orientação de portfólio por disciplina, reel de cerca de um minuto para áreas de movimento, senha só para NDA, teste para fazer em casa em engenharia e design. [F12, F13]
- Call of Duty: Modern Warfare II (2022), citado pela IGDA → a seção "[Studio] Is" lista todos os funcionários de estúdios terceirizados, exemplo de crédito inclusivo que dá ao profissional algo verificável para pôr no portfólio. [F21]
- raylib e SDL3 na web → duas bibliotecas em C que o dono do plano pode usar documentam o mesmo ajuste para rodar no navegador: o quadro vira função chamada pelo navegador. [F24, F25]
- Microsoft SmartScreen → a documentação de 2026 diz que nem o certificado EV evita o aviso a um binário novo, o que tira o executável baixável do papel de peça principal. [F27]

## Armadilhas e erros comuns

- Projeto enorme e inacabado no lugar de vários pequenos terminados; trabalho fraco de disciplina incluído para encher. [F20, F8]
- Pedir ao revisor que instale um executável, abra uma planilha ou leia um documento longo. [F8, F14, F18]
- Vídeo só de gameplay, sem dizer o que a pessoa fez e qual era a meta; reel longo com peça fraca para completar tempo. [F8, F17]
- Título inflado ("Lead Designer" num projeto de estudante) ou crédito que a pessoa não sabe sustentar na entrevista. [F10, F21]
- Revelar título não anunciado ou material sob NDA ao listar créditos. [F21]
- Proteger o portfólio inteiro com senha, ou deixar só um link que pode quebrar. [F12, F13]
- Link, vídeo ou protótipo quebrado; portfólio nunca testado por outra pessoa. [F19, F12]
- Build web com `while` infinito no laço principal, testado abrindo o HTML direto do disco, ou com som que não toca até o clique. [F25, F24]
- Build web com threads hospedado onde não se controlam os cabeçalhos COOP e COEP. [F26]
- Mostrar só Unity, ou só engine própria, para uma vaga que pede o outro. [F14, F31]
- Currículo genérico enviado para muitos estúdios. [F18, F10]

## Fora do alvo

- Captura, codificação e edição de vídeo, e série de vídeos com retenção: V6.
- Trailer de venda, página de loja, demo como funil de wishlist: V1.
- Press kit e contato com imprensa e criadores: V4.
- Pitch deck e pacote de build para publisher ou edital: U2 e U4.
- README, instruções de build e documentação do repositório: P6.
- Cláusulas de NDA e cessão de direitos em contrato de freelancer: U5.
- Portfólio de artista (anatomia, PBR, rigging) e de áudio: as fontes cobrem em detalhe, mas o dono do plano é designer e programador; a arte entra só como integração (O2).
- Preparação aprofundada para entrevista técnica de algoritmos e gráficos: o conteúdo pertence aos nós técnicos (A4, B1, C1, E2); aqui só o formato da entrevista.
- Assinatura de código do executável como processo de lançamento comercial: U7 e V2; aqui só como motivo para preferir o build web.

## Livros e materiais para fichar

| Obra | Capítulos ou partes que servem | Unidades | Por que esta |
|---|---|---|---|
| Ethan Levy, série "Breaking into game design", Game Developer, 2013 | partes 2 (portfólio), 3 (vender-se), 4 (currículo) e 5 (entrevista), lidas | 1, 2, 3, 5, 8, 9 | A fonte mais concreta sobre como um gerente de design lê candidatura, com números (minuto de leitura, vídeo de 90 s, tratamento de 5 a 7 páginas). |
| IGDA Game Credits SIG, *Game Crediting Guide 10.1*, 2023 | regras Inclusion, Attribution e Usage, lidas | 4 | Única norma setorial sobre crédito; dá a regra de citar crédito em portfólio e de tratar título não anunciado. |
| Lazy Foo' Productions, "Interviewing for Game Programming", 2022 | artigo inteiro | 1, 2, 7, 9 | Visão de programação, com etapas, tipos de pergunta e a composição do portfólio de quem passa. |
| Wiki do raylib "Working for Web (HTML5)" e README Emscripten do SDL3 | páginas inteiras | 6 | Documentação oficial das duas bibliotecas em C para levar o jogo ao navegador. |
| Microsoft, "SmartScreen reputation for Windows app developers", 2026 | página inteira | 6 | Regra oficial do aviso que um executável novo recebe. |
| Ernest Adams, *Break Into the Game Industry* | sumário não aberto | 1, 8, 9 | Citado como leitura sugerida numa cópia não oficial do syllabus de USC CTIN 458; livro antigo, conferir edição. |
| Josef, Van Lepp e Carper, *The Business of Indie Games*, CRC Press, 2022 | sumário não aberto | 10 | Leitura essencial do GME704 de Glyndŵr, que avalia portfólio; o foco é negócio indie, não carreira. |

## Fontes

- F1. Catálogo DigiPen (GAM 400/450 Project IV; capstones de design), via `pesquisa-curriculos/digipen.md` (lida pela cópia do repositório, trechos sobre GAM 400/450 e capstone). Um resumo de busca do viewbook da DigiPen Bilbao repete a descrição de GAM 400, sem abrir a página.
- F2. Sheridan College, Honours Bachelor of Game Design, grade por semestre, via `pesquisa-curriculos/sheridan.md` (lida pela cópia do repositório, arquivo inteiro). Só títulos; sem ementa.
- F3. NYU Game Center, GAMES-GT/UT 500 Survival Skills, via `pesquisa-curriculos/nyu-game-center.md` e `negocio-e-gestao.md` (lida pela cópia do repositório, descrição do catálogo).
- F4. Cnam-ENJMIN, ficha de US3333 Problems and Advanced Concepts in Game Design, https://enjmin.cnam.fr/enjmin/us3333-problems-and-advanced-concepts-in-game-design-1510954.kjsp (lida, ficha inteira, 06/12/2026): conteúdo, avaliação 50% dossiê e 50% vídeo de 5 minutos.
- F5. Abertay University, módulos CMP424 Professional Development e DES101 Developing Game Concepts, via `pesquisa-curriculos/nav-abertay-modulos.md` (lida pela cópia do repositório).
- F6. USC, CTIN 458, semana 7 "Professionalization Week" e objetivos, via `pesquisa-curriculos/nav-usc-syllabi-design.md` (lida pela cópia do repositório; o repositório marca a cópia do syllabus como não oficial).
- F7. CMU, 53-471 Game Design, Prototyping, and Production, via `pesquisa-curriculos/cmu-etc.md` (lida pela cópia do repositório).
- F8. Ethan Levy, "Breaking into game design: Part 2 - build your portfolio", Game Developer, 21/06/2013, https://www.gamedeveloper.com/design/breaking-into-game-design-part-2-build-your-portfolio (lida, artigo inteiro em resumo da ferramenta).
- F9. Ethan Levy, "Breaking into game design: Part 3 - learn to sell yourself", Game Developer, 27/06/2013, https://www.gamedeveloper.com/design/breaking-into-game-design-part-3-learn-to-sell-yourself (lida).
- F10. Ethan Levy, "Breaking into game design: Part 4 - write your resume", Game Developer, 2013, https://www.gamedeveloper.com/design/breaking-into-game-design-part-4-write-your-resume (lida).
- F11. Ethan Levy, "Breaking into game design: Part 5 - prepare to interview", Game Developer, 12/07/2013, https://www.gamedeveloper.com/design/breaking-into-game-design-part-5-prepare-to-interview (lida).
- F12. Riot Games, "Portfolio and reel suggestions", https://www.riotgames.com/en/portfolio-and-reel-suggestions (lida, página inteira, 06/12/2026).
- F13. Riot Games, "Interviewing at Riot", https://www.riotgames.com/en/work-with-us/interviewing-at-riot (lida, 06/12/2026).
- F14. Lazy Foo' Productions, "Interviewing for Game Programming", atualizado em 14/02/2022, https://lazyfoo.net/articles/article12_interviewing-for-game-programming/index.php (lida, artigo inteiro em resumo; números são relato do autor).
- F15. Jill Duffy, "Ask The Experts: A Programmer Applicant's Checklist", Game Developer, 25/07/2007, https://www.gamedeveloper.com/game-platforms/ask-the-experts-a-programmer-applicant-s-checklist- (lida; a ferramenta devolveu a lista de seis itens).
- F16. Marc Mencher, "Hiring Managers: Vetting Game Programmers", Game Developer, 01/03/2013, https://gamedeveloper.com/programming/hiring-managers-vetting-game-programmers (lida).
- F17. Sterling Reames, "Building a better demo reel", Game Developer, 07/10/2013, https://gamedeveloper.com/design/building-a-better-demo-reel (lida).
- F18. Simon Mann (Creative Assembly), "Game design portfolio building tips from a Creative Assembly vet", Game Developer, 2018, https://gamedeveloper.com/design/game-design-portfolio-building-tips-from-a-creative-assembly-vet (lida). A frase de Luke Johnson (Creative Assembly) veio só de resumo de busca.
- F19. Eileen Seemann (Massive Entertainment), "My top 5 portfolio tips: UX game design", sem data, https://www.massive.se/blog/recruitment/my-top-5-portfolio-tips-ux-game-design/ (lida).
- F20. Brandon Frencic, WPI Career Development Center, "Building a Game Design Portfolio", 14/05/2026, https://cdc.wpi.edu/blog/2026/05/14/building-an-imgd-portfolio/ (lida).
- F21. IGDA Game Credits SIG, *Game Crediting Guide 10.1*, março de 2023, https://igda.org/wp-content/uploads/2021/11/IGDA-Game-Crediting-Guidelines-10.1-March-2023.pdf (lida, introdução, Inclusion, Attribution e Usage; PDF convertido com pdftotext).
- F22. Adam Johnson, "Mike Acton's Expectations of Professional Software Engineers", 17/06/2022, https://adamj.eu/tech/2022/06/17/mike-actons-expectations-of-professional-software-engineers/ (lida; paráfrase das 50 expectativas).
- F23. itch.io, "Uploading HTML5 games", https://itch.io/docs/creators/html5 (lida, página inteira, 06/12/2026).
- F24. raylib, wiki "Working for Web (HTML5)", https://github.com/raysan5/raylib/wiki/Working-for-Web-(HTML5) (lida, página inteira, 06/12/2026).
- F25. SDL, "README-emscripten" do SDL3, https://wiki.libsdl.org/SDL3/README-emscripten (lida, página inteira, 06/12/2026).
- F26. Emscripten, documentação "Pthreads support", https://github.com/emscripten-core/emscripten/blob/main/site/source/docs/porting/pthreads.rst (lida pela fonte no GitHub; emscripten.org não respondeu).
- F27. Microsoft Learn, "SmartScreen reputation for Windows app developers", data do artigo 04/05/2026, https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation (lida, página inteira, 06/12/2026).
- F28. GitHub Docs, "GitHub Pages limits", https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits (lida, 06/12/2026).
- F29. GitHub Docs, "Pinning items to your profile", https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/pinning-items-to-your-profile (lida, 06/12/2026).
- F30. MDN, "Autoplay guide for media and Web Audio APIs", https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay (lida, 06/12/2026).
- F31. Felipe Goldenboy, Canaltech, sobre a 1ª Pesquisa Nacional da Indústria de Games (Abragames e ApexBrasil, divulgada em 07/07/2022), https://canaltech.com.br/games/brasil-tem-mais-de-mil-estudios-de-games-revela-pesquisa-220393/ (lida; números da pesquisa por reportagem, não pelo relatório).
- F32. GDC, sessão "Designing the Ideal Level Design Portfolio: What Hiring Teams Actually Look For", https://schedule.gdconf.com/session/designing-the-ideal-level-design-portfolio-what-hiring-teams-actually-look-for/918280 (só citada; 403).
- F33. ArtStation Magazine, "Top 10 Portfolio Tips for Game Artists" (resumo de palestra da GDC 2019), https://magazine.artstation.com/2019/03/games-portfolio-top-10/ (só citada; 403).
- F34. GameDev.net, tópico "Getting started on a gameplay programming portfolio", https://gamedev.net/forums/topic/711243-getting-started-on-a-gameplay-programming-portfolio/5443674/ (só citada; 403, conteúdo visto só em resumo de busca).
- F35. Mike Acton, "Everyone Watching This Is Fired", palestra GDC 2019 (só citada; lida pela transcrição comentada em F22).
- F36. Portfólios de ex-alunos do BVW da CMU, via `pesquisa-curriculos/nav-cmu-etc-handbook.md` (lida pela cópia do repositório).
- F37. Glyndŵr (Wrexham) University, GME704 Game Industry and Professional Enterprise, especificação de módulo, via `pesquisa-curriculos/negocio-e-gestao.md` (lida pela cópia do repositório).

## Sem fonte conferida

- Versão do portfólio em inglês e em português. A pesquisa da Abragames mostra que 57% dos estúdios vendem para fora (F31), mas nenhuma fonte lida trata do idioma da página; a decisão é inferência.
- Portfólio do estúdio (página institucional com os jogos e a equipe) como peça diferente do portfólio pessoal, para quem abre empresa: nenhuma fonte lida separa os dois.
- Uso de game jams (Global Game Jam e jams brasileiras) como fonte de peças: Frencic cita "um jogo de jam" (F20), mas nada sobre regras ou visibilidade das jams foi aberto.

## Lacunas

- As ementas de Sheridan Professional Profile Development 1 e 2 não existem em fonte pública (o repositório já registra isso); só os títulos foram usados.
- O catálogo oficial da DigiPen não foi reaberto nesta sessão; a descrição de GAM 400/450 vem da cópia do repositório e de um resumo de busca do viewbook de Bilbao.
- A sessão da GDC sobre portfólio de level design, o resumo da ArtStation da palestra "Killer Portfolio" e o tópico do GameDev.net deram 403. Não achei palestra da GDC específica sobre portfólio de programador nem de designer de sistemas.
- O relatório da 2ª Pesquisa Nacional da Indústria de Games (2023) passa do tamanho que a ferramenta lê; os números de 1.042 estúdios e 13.225 profissionais apareceram só em resumo de busca e não entram nos tópicos. Não achei dado sobre vagas abertas, tipo de contrato ou o que estúdios brasileiros pedem em portfólio.
- A documentação do emscripten.org não respondeu; a de pthreads foi lida pela fonte no GitHub, e a do laço principal (`emscripten_set_main_loop`) só pelo README do SDL3.
- O limite de pesquisas na web da sessão acabou antes de conferir se o itch.io oferece suporte a SharedArrayBuffer (COOP/COEP) para jogos HTML5 e de abrir o artigo da Filament Games para engenheiros, que não respondeu.
- Divergência: duração do vídeo por projeto. Levy: até 90 s (F8); Riot: cerca de 1 min, para áreas de movimento (F12); Reames: até 2 min (F17); ENJMIN: 5 min, como trabalho avaliado (F4). O mais conservador para peça pública é 1 min.
- Divergência: número de projetos. Seemann: 2 a 4 (F19); Frencic: 3 a 5 (F20). O mais conservador é 2 a 4.
- Divergência: memória no build web. A wiki do raylib marca `ALLOW_MEMORY_GROWTH` como não recomendado e sugere fixar o heap (F24); o README do SDL3 recomenda ativá-lo para programas grandes (F25). Fixar é o mais conservador.
- Divergência: reel para programador e reel na capa. Duffy (2007) diz que programador não precisa de reel (F15); Lazy Foo pede vídeos e um gancho de 30 s (F14); Mann desaconselha abrir a página inicial com um reel (F18). A árvore pede vídeo por projeto.
- Um resumo de busca atribuiu a um artigo da Game Developer (provavelmente F15) a ideia de que quem contrata lê a amostra de código para medir profissionalismo (estilo, nomes, consistência da indentação), com um comentário de Mick West; a página aberta só devolveu a lista de itens, então o ponto ficou fora dos tópicos.
- Os conselhos de recrutadores vêm em boa parte de 2007 a 2013 (F8 a F11, F15 a F17); as fontes de 2022 a 2026 (F14, F20, F12) confirmam a maioria, mas falta uma fonte recente de líder de engine.
