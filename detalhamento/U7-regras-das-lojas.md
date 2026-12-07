# U7 Regras das lojas

Alvo: Competência. Precisa antes: nada. Detalhado em 04/12/2026.

## Escopo

Este nó cobre as regras comerciais e operacionais que uma loja impõe a quem publica um jogo: quanto custa entrar, em que ordem e com que prazos as etapas acontecem, como o preço e os descontos são regulados, quem recebe o dinheiro, em que moeda, quando e com quais descontos, e o que muda para quem recebe do exterior estando no Brasil. O centro do nó é a Steam, porque é a loja do critério de graduação ("sabe o custo, o prazo e o caminho do dinheiro de um lançamento na Steam"). As outras lojas entram para comparação: itch.io, Epic Games Store, GOG, as lojas de celular e o que se sabe do acesso aos consoles.

Competência pede analisar. Na prática, a pessoa precisa conseguir, a partir das regras, montar o fluxo de caixa e a linha do tempo de um lançamento fictício (quanto sai, quando, de qual conta; quanto entra, em que mês, em dólar, depois de que retenção), apontar qual regra trava qual etapa e comparar duas lojas pelo que cada uma exige e devolve. Todo valor e prazo abaixo foi conferido nas páginas listadas em Fontes em 04/12/2026; as páginas da Steam não trazem data de edição própria, então trate cada número como "vale até a Valve mudar" e reconfira antes de decidir.

Fronteiras. A estratégia da página de loja (cápsulas, trailer, tags, texto, quando publicar, o que postar) é de V1, e a montagem do calendário de lançamento com festivais é de V2; aqui entram só as regras e os prazos que essas etapas obedecem. Quanto cobrar, o custo do jogo e a planilha são de U3; aqui entram a mecânica de preço da loja (mínimo, moedas, trava de 30 dias, regras de desconto). Escolha de regime (MEI, ME, Simples, fator "r"), CNAE, nota fiscal e imposto brasileiro são de U6; aqui entra apenas o que a loja exige do cadastro e o ponto em que a regra da loja encosta no imposto brasileiro, marcado como pergunta para o contador, sem resposta. Monetização dentro do jogo (J4) e engine/licença de engine (por exemplo a taxa do Unity ou o royalty da Unreal) ficam fora.

## Tópicos

### Unidade 1: Entrar na Steam (cadastro, taxa e quem assina)

- **Taxa por app e como ela volta.** São US$ 100 (ou equivalente) por novo app, paga uma vez por produto. A taxa não é reembolsável, mas é "recoupable": volta como linha separada no relatório mensal, no primeiro pagamento depois que o produto atinge US$ 1.000,00 de Adjusted Gross Revenue (Steam Store e compras no app). A devolução e o próprio pagamento podem ser retidos se a taxa for contestada, estornada ou tida como fraude. A página não diz se demo e DLC exigem taxa própria. [F4, F1]
- **Quem paga a taxa e para quem vai a fatura.** O crédito do app fica preso à conta Steam de quem pagou e só essa pessoa o ativa; só quem tem permissão Admin num parceiro existente paga a taxa de novos apps; saldo da Carteira Steam não vale. A Valve cobra IVA/GST sobre a taxa quando o país exige, e emite a fatura para o usuário que estava logado, sem segunda via: se a empresa vai reembolsar o sócio, isso se resolve por contabilidade interna. [F4]
- **Entidade legal, nome e conta bancária têm de bater.** O Company Legal Name é a entidade que detém ou tem direito de publicar o produto e assina o Steam Distribution Agreement; nada de apelido ou DBA; o nome tem de coincidir com os registros bancários e com os documentos fiscais. Pessoa física entra como "Sole Proprietorship" com nome e sobrenome legais, e a conta bancária precisa estar no mesmo nome. A formação da empresa, se houver, tem de estar pronta antes do papelório digital. [F1, F7]
- **Ordem das etapas de onboarding e caminho crítico.** Na ordem da página de onboarding: assinar a papelada digital (NDA e Steam Distribution Agreement, com dados da empresa); pagar a taxa do app; concluir papelada bancária e fiscal e verificação de identidade; preparar página, builds, recursos e preço; passar na revisão; cumprir os prazos mínimos; lançar. Quem monta o cronograma precisa saber qual etapa depende de qual: sem dados bancários e fiscais válidos e verificados não há lançamento. [F1, F7]
- **Os três relógios dos primeiros jogos.** Os prazos de espera valem para os "first few titles" do parceiro, sem dizer quantos. Pelo menos 21 dias entre pagar a taxa e lançar aquele jogo; página "coming soon" pública por pelo menos duas semanas antes do lançamento; verificação fiscal por terceiro de até 30 dias (a outra FAQ da Valve diz 2 a 7 dias úteis, ver Lacunas). Como os relógios correm em paralelo, o prazo mínimo é o maior dos caminhos, e a decisão prática é pagar a taxa e abrir o cadastro fiscal cedo, não só na reta final. [F1, F7, F17]
- **Restrições de país e de parte.** A Valve não negocia com quem está nas listas SDN e FSE do Tesouro dos EUA nem com indivíduos ou entidades em países sancionados (Crimeia, Cuba, Irã, Coreia do Norte). Não afeta o Brasil, mas faz parte do contrato que se assina. [F7]
- **O que o contrato promete.** O desenvolvedor garante que o jogo não terá conteúdo ilegal ou infrator e será coerente com os materiais de marketing; o texto completo do Steam Distribution Agreement só aparece para quem tem acesso à conta de parceiro. [F12, F39]

### Unidade 2: Como o dinheiro anda na Steam

- **Base de cálculo: Net Revenues.** O pagamento é a receita líquida (Gross Revenues menos Applicable Adjustments: impostos, devoluções, estornos) vezes o percentual de divisão, já descontada a retenção de imposto. O IVA e o sales tax entram na receita bruta e saem nos ajustes. Isso explica por que o número do portal de vendas é maior que o que cai no banco. [F2, F3, F19]
- **Divisão de receita.** O percentual-base (70/30, na imprensa) não aparece em página oficial pública que consegui abrir; o que está na documentação pública da Valve e na imprensa são as faixas por app: 75/25 sobre o que passar de US$ 10 milhões e 80/20 sobre o que passar de US$ 50 milhões, contadas desde 1º/10/2018 e incluindo pacotes, DLC e vendas no jogo. A conta de um jogo pequeno usa a base; o valor exato deve ser confirmado no contrato que o parceiro assina. [F39, F42, F43]
- **Calendário de pagamento.** Pagamento mensal, "by the 30th of the month following sales" (vendas de fevereiro até 30 de março); pode levar dias úteis para entrar no banco; não existe pagamento fora do ciclo; pagamento devolvido é reemitido no lote do mês seguinte. Quem calcula fluxo de caixa de um lançamento precisa deslocar toda a receita em pelo menos um mês depois da venda. [F3, F19]
- **Piso de pagamento e "Holding Payment".** A Valve pode segurar o pagamento até somar US$ 100; o parceiro pode subir o piso em "View And Edit Company Information". Mudanças de banco ou de piso exigem permissão Actual Authority e devem ser feitas até o dia 15 do mês, senão o status bancário pode ficar inválido e o pagamento é segurado até o ciclo seguinte. [F3]
- **Moeda e meio: somente dólar, somente transferência.** Pagamento só em USD, sem moeda local; ACH para bancos nos EUA, SWIFT em USD para bancos fora dos EUA; nenhum outro método. A conta precisa estar no nome do parceiro (contas FFB/FFC não valem), um pagamento por parceiro, sem divisão entre contas. A Valve não repassa tarifa de wire, mas bancos intermediários e o receptor podem cobrar, então o valor recebido pode diferir do relatório. A Steam vende em reais (BRL está entre as 37 moedas), mas o desenvolvedor recebe em dólar. [F3, F19, F22]
- **Relatórios: portal bruto, relatório mensal líquido.** O portal de Sales & Activations dá dados quase em tempo real, mas bruto (sem reembolsos, estornos e impostos); o relatório mensal mostra deduções e o valor a pagar, em CSV, sem notificação, publicado até o dia do pagamento. Não é preciso enviar fatura à Valve. A visão por país ("Steam Sales by Country") serve para estimar a parcela de origem americana. [F3, F2, F19]
- **Reembolsos no fluxo de caixa.** Reembolso e estorno reduzem a receita líquida como Applicable Adjustments; a Valve oferece relatório de reembolsos por pacote (taxa = reembolsos ÷ compras no mesmo período, com motivos dados pelos jogadores) e avisa que a taxa sobe depois de descontos. A página não detalha o momento exato em que cada reembolso desce no pagamento. [F14, F3]
- **IVA que a Valve recolhe e o que sobra para o desenvolvedor.** A Valve coleta IVA/GST em 71 países listados e repassa às autoridades; nos demais vende "cross-border" e não coleta. Nos EUA e Canadá o sales tax é somado ao preço; nos países com IVA, o preço da Steam já o inclui. O Brasil não está na tabela, e a página manda o desenvolvedor consultar um tributarista sobre as próprias obrigações. [F2]

### Unidade 3: Impostos dos EUA e o que muda para quem está no Brasil

- **Entrevista fiscal e o que ela produz.** Questionário de 5 a 10 minutos, feito por terceiro, que guia o preenchimento do W-9 (EUA) ou W-8BEN (fora). Não dá para salvar; tem de ser feita no mesmo nome da informação da empresa; refazer apaga a anterior, mesmo verificada, então só se refaz com mudança de circunstância; não se altera a informação fiscal enquanto a verificação não termina. O resultado (alíquota) aparece ao fim da entrevista e depois na conta de parceiro, em Users & Permissions/Company Details, só com Actual Authority. [F7, F2, F1]
- **Retenção de 0% a 30% sobre receita de fonte americana.** O IRS obriga a Valve a reter imposto da parcela do repasse originada de vendas nos EUA ("US Share", coluna do relatório mensal); retenção = US Share × alíquota. O resto da receita (vendas fora dos EUA) não tem retenção americana. [F2, F3]
- **Royalty de copyright e royalty de filme.** Pagamentos de divisão de receita são classificados como royalty; há duas alíquotas separadas, a de "royalty copyright" (jogos e DLC) e a de "royalty film" (filme e vídeo), que não se acumulam. [F2]
- **Brasil sem tratado: 30%.** Sem tratado de renda entre o país e os EUA, o IRS exige retenção de 30%. A lista do IRS de tratados (revisada em 03/01/2026) não contém o Brasil (B: Bangladesh, Barbados, Belarus, Belgium, Bulgaria). Logo, para o Brasil, a regra pública é 30% sobre a US Share. A alíquota exata aplicada a cada conta só aparece na entrevista; não existe tabela por país nas páginas públicas. [F2, F33]
- **W-8BEN, TIN e por que o Brasil não ganha com isso.** O W-8BEN serve para reivindicar benefício de tratado e exige TIN estrangeiro ou americano; como não há tratado, não há alíquota reduzida a reivindicar. Convém saber o mecanismo mesmo assim: EIN (indivíduo como sole proprietor ou empresa) por telefone, fax do SS-4 (cerca de 4 dias úteis) ou correio (cerca de 4 semanas); ITIN (só indivíduo) pode levar meses; pedir ITIN para tratado não exige declaração de imposto nos EUA; TIN recente pode levar até 30 dias para validação pelo IRS. [F2, F7]
- **A retenção não volta pela Valve.** Se a alíquota cair depois (por exemplo, ao refazer a entrevista com TIN num país com tratado), a Valve não devolve o que já remeteu ao IRS. [F2]
- **Formulários anuais.** Parceiros não americanos que enviaram W-8 recebem o IRS Form 1042-S (prazo do IRS: 15 de março) com só a renda de fonte americana e a retenção; parceiros americanos recebem o 1099-MISC (até 31 de janeiro). Os formulários não entregues eletronicamente vão pelo correio e ficam disponíveis na conta até esses prazos. O 1042-S é o comprovante que o contador brasileiro vai pedir. [F2, F3]
- **Exemplo de cálculo (ilustrativo, números meus).** Se em um mês os repasses da Steam fossem US$ 1.000 e a US Share fosse US$ 300, a retenção a 30% seria US$ 90 e o pagamento antes de tarifa bancária, US$ 910. A página não deixa explícito se a US Share já é líquida da fatia da Valve; confirmar com o relatório real. O exercício serve para a pessoa saber onde procurar cada número, não para prever o valor. [F2, F3]
- **Onde a regra da Steam encosta no imposto brasileiro (perguntas para U6).** (a) A Receita Federal, nas Soluções de Consulta Cosit 219 e 220 de 2024, entendeu segundo a imprensa especializada que optante do Simples não aproveita imposto retido no exterior (não deduz do PGDAS-D nem compensa), o que pode gerar bitributação; a leitura é de reportagem, não do texto da solução. (b) O ISS não incide sobre exportação de serviços (LC 116, art. 2º, I), mas o parágrafo único exclui serviço desenvolvido no Brasil cujo resultado aqui se verifique; se a receita da Steam é exportação de serviço ou licenciamento de software (royalty) é uma questão para o contador, que as fontes lidas não resolvem. (c) IOF de câmbio de receita de exportação aparece como alíquota zero em fontes secundárias; o texto atual do decreto não foi confirmado. [F35, F34, F36, F46, F44, F45]
- **Pessoa física, empresa e conta bancária brasileira.** A Steam aceita pessoa física (sole proprietorship) com conta no mesmo nome, e exige conta que receba SWIFT em USD. Se isso funciona numa conta de pessoa física brasileira, com qual banco e com que custo, as fontes não respondem. [F1, F3]

### Unidade 4: Revisão, prazos de publicação e conformidade

- **Duas revisões, em ordem.** Há o checklist de Store Presence (página) e o de Game Build (build e configuração), cada um enviado com "Mark as ready for review"; a página tem de ser enviada e revisada antes de o build ser enviado; os dois têm de ser aprovados antes do lançamento. Sem feedback, a página fica "Ready for release". [F6]
- **Prazos de revisão e margem.** A página de lançamento fala em 3 a 5 dias úteis para a página e manda enviar com pelo menos 7 dias de folga; as páginas de revisão e de coming soon dizem "pelo menos 7 dias úteis"; a de onboarding diz 1 a 5 dias; páginas e builds com conteúdo adulto podem demorar mais. Para o cronograma, use o pior caso (7 dias úteis) e some o tempo de refazer. [F6, F16, F17, F1]
- **O que o revisor confere na página.** Nome em inglês e consistente; descrição sem preço, links para outros jogos ou notas; pelo menos cinco screenshots de gameplay; arte só com o nome do jogo, sem texto extra, prêmios ou notas; requisitos de sistema, links funcionando, divulgação correta de Early Access, conta de terceiros, DRM e anti-cheat; Content Survey correto. [F16]
- **O que o revisor confere no build.** Plataformas da página batendo com as do Steamworks, cada uma com build funcional (macOS em 64 bits); build completo (não demo) na branch default; baixar e rodar pelo Steam sem downloads externos; pacote devcomp com as mesmas depots do pacote da loja; redistribuíveis marcados; configuração Release, não Debug; pelo menos um trailer de gameplay; todos os recursos listados funcionando (conquistas, Cloud, idiomas, multiplayer, Workshop); compra no jogo só via Steam Wallet, com compra real de teste e sandbox desligado; sem pedido de avaliação dentro do jogo nem anúncio invasivo. O revisor joga em máquina limpa e checa crash na abertura e saída pelo menu. [F16]
- **Teste de cinco minutos.** O playtime de cinco minutos na Steam tem de estar dentro dos 7 dias anteriores à revisão (ou desde o último build, se mais antigo). Isso cria uma dependência: build novo perto do envio. [F16]
- **Content Survey e divulgação de IA.** O questionário precisa ser concluído antes de enviar página e build; descreve conteúdo maduro mesmo que não esteja acessível no jogo; separa IA pré-gerada (revisada como conteúdo comum, com descrição detalhada) de IA gerada ao vivo (exige descrever guardrails; se há custo por uso, o acesso e o pagamento passam pela Steam); ferramentas de IA só de produtividade ficam fora. Conteúdo sexual adulto gerado ao vivo por IA não é permitido. Alterar certas respostas depois exige o Suporte. [F12]
- **Classificação etária na Alemanha.** Desde 15/11/2024 a Steam deixa de mostrar a clientes alemães jogos sem classificação válida. A Valve emite classificação pelo questionário; só se informa USK se a USK revisou exatamente a versão da Steam, e nunca uma classificação IARC de loja de terceiros. Como o caso mostra, regras de classificação regional podem barrar um mercado inteiro sem aviso comercial. [F20]
- **Botão de lançamento é manual.** Título aprovado não sai sozinho; o desenvolvedor clica "Release App", o que publica o pacote, ativa desconto de lançamento, marca como jogável e carimba "agora". Requer duas permissões: publicar mudanças e gerenciar preço e desconto. [F6]
- **Formas de lançar.** Coming Soon (wishlist, sem compra), Early Access, Full Release e Pre-Purchase; pré-compra não é de autoatendimento, a Valve a configura e em geral desaconselha, e não faz com parceiro novo. [F18]
- **Data de lançamento: exibida e interna.** Cinco formatos de exibição (data exata, mês e ano, trimestre, só ano, sem data); a data interna específica é obrigatória e pode ser mudada até duas semanas antes; dentro da janela de 14 dias ela trava e só muda falando com a Valve. Lançamento em fim de semana é possível mas desaconselhado, pois a equipe da Steam não está disponível. [F15, F18]
- **Coming soon: o mínimo e o que ele liga.** Mínimo de 14 dias públicos antes do lançamento de produto novo; tornar a página visível ativa o hub de comunidade e a wishlist; no lançamento a Steam envia e-mail aos que têm o jogo na wishlist. [F17]

### Unidade 5: Preço e desconto como mecânica da loja

- **Moedas e preço obrigatório por moeda.** Há 37 moedas (BRL inclusa); sem preço numa moeda, quem paga naquela moeda não consegue comprar. Preço-base mínimo equivale ao patamar de US$ 0,99 (convertido por moeda); o menor preço de transação é 50% do mínimo (cerca de US$ 0,49); descontos máximos por faixa: 50% no patamar de US$ 0,99, 75% no de US$ 1,99, 90% no de US$ 4,99. [F5, F22]
- **Ferramentas de preço regional.** Há conversão só por câmbio, só por poder de compra, ou "multi-variable" (poder de compra, preço de bens comparáveis e câmbio); dá para fixar preço manual por moeda e usar a ferramenta Propose Pricing a partir de um preço em dólar. O jogo é cobrado no preço escolhido em BRL e liquidado em USD, então o risco cambial entre venda e pagamento (pelo menos um mês) fica com o desenvolvedor. [F5, F3]
- **Revisão de preço e mudança de preço.** A Valve revisa preço inicial e propostas em geral em 1 a 2 dias úteis; não se altera preço nos 30 dias após o lançamento (erro de lançamento corrige-se por suporte); depois, aumentar preço em qualquer moeda trava descontos por 30 dias; não se muda preço-base com desconto ativo ou agendado. Mudança de gratuito para pago ou vice-versa exige pedido ao suporte e aviso de pelo menos uma semana por News Event. [F5, F9]
- **Desconto padrão e de lançamento.** Desconto padrão: 10% a 95%, de 1 a 14 dias; desconto de lançamento: 10% a 40%, 7 a 14 dias, definido antes do lançamento; custom discount pode começar já no dia calendário seguinte; cancelar é pôr 0%. Desconto de 20% ou mais pode disparar notificação de wishlist. [F9, F10, F5]
- **Trava de 30 dias, em três formas.** Não se aplica desconto nos 30 dias após o lançamento (exceto o de lançamento); nem nos 30 dias depois de um aumento de preço; nem dentro de 30 dias de outro desconto (ou depois do fim do desconto de lançamento). Seasonal sale é isenta da trava entre descontos, mas não das de lançamento e aumento. Quem planeja um calendário de promoções precisa desenhá-lo em cima dessas três travas. [F9, F10, F5]
- **Vendas sazonais e datas.** Quatro vendas sazonais por ano (primavera, verão, outono, inverno), com entrada por conta própria no painel de descontos, sem prazo de inscrição na página; Winter Sale 2026 vai de 17/12/2026 a 04/01/2027, Spring 2027 de 18 a 25/03/2027, Summer 2027 de 24/06 a 08/07/2027, Autumn 2027 ainda sem data. Entrar não garante destaque; só jogos com desconto ficam elegíveis às seções de "especiais". Promoções curadas (Daily Deals, Weeklong, Free Weekend) a Valve propõe, o parceiro não submete. [F10, F9]
- **Fronteira com U3.** O nó diz quais limites a loja impõe ao preço; qual preço cobrar e se ele cobre o custo do jogo é U3.

### Unidade 6: Chaves, demos, playtests, Early Access e festivais

- **Chaves Steam: gratuitas, com teto e com paridade.** Chaves não têm taxa; até 5.000 por lançamento, pedidos adicionais avaliados caso a caso; o primeiro jogo espera três semanas depois de criar o AppID para pedir chaves. Vender chaves em outra loja é permitido desde que cliente da Steam não receba oferta pior; volume desproporcional às vendas (algumas centenas de vendas pedindo dezenas de milhares de chaves) costuma ser negado. [F11]
- **Quem não pode receber chave.** Chave "Release State Override" nunca é vendida (teto de 2.500); chave de dev comp não vai para cliente; sorteio de 100 chaves ou mais (só abaixo de 100 é isento) exige oferta igual na Steam; crowdfunding só cumpre recompensa de produto com distribuição Steam confirmada, em campanha de no máximo 30 dias. [F11]
- **Early Access: regras do contrato com o jogador.** Early Access tem de estar à venda na Steam e não antes em outro lugar; preço não pode ser maior que em outro serviço; não se promete data de término, nem recursos futuros; é preciso já ser jogável (trailer de gameplay, não só tech demo); não serve para financiar o desenvolvimento nem como pré-venda; o Q&A de Early Access é revisado e a página precisa ser revista ao menos uma vez por ano; jogo não pode ser Early Access e Coming Soon ao mesmo tempo; depois de lançado não volta a Coming Soon nem a Early Access; desconto permanente não existe; ao sair do Early Access, 30 dias de espera entre mudanças de preço. [F13]
- **Demo.** É um app separado ligado ao base, com depots e builds próprios, sem hub de comunidade, sem fee citada na página; página própria da demo é opcional, mas pede trailer e pelo menos cinco screenshots específicos; se a demo sai antes do jogo, a página do jogo precisa estar visível como coming soon; depois de lançar a demo é preciso republicar a página do jogo para o botão aparecer; notificação de wishlist uma vez, dentro de duas semanas após a primeira versão jogável, com resfriamento de duas semanas por app. [F23]
- **Playtest.** É gratuito para o desenvolvedor e para o jogador; não se cobra acesso nem se vende ou empacota chave de playtest; não há NDA automático; pedidos acima de 50.000 chaves sugerem beta aberto e são avaliados; não afeta avaliações, wishlist ou reembolsos do jogo base. [F24]
- **Next Fest: regras de elegibilidade.** Cada título participa de um único Next Fest; a página precisa estar pública, com demo jogável no início; o jogo não pode lançar antes do fim do evento; prólogos de jogo já lançado não valem; o registro é feito pelo jogo base; a demo entra em revisão de build 5 semanas antes (se sai antes do Press Preview) ou 3 semanas antes (se sai antes do início). A página de Next Fest, em 04/12/2026, lista "February 2027" como cancelado e junho de 2027 como próximo, sem datas exatas. A estratégia de festival é V2. [F21]

### Unidade 7: Reembolsos e o que eles fazem com a receita

- **Política de reembolso do jogador.** Jogo e software: até 14 dias da compra e menos de 2 horas de jogo; pré-lançamento: o limite de 2 horas conta desde a compra (inclui Early Access), mas a janela de 14 dias começa no lançamento; DLC reembolsável se o jogo base teve menos de 2 horas desde a compra do DLC e o DLC não foi consumido; compra dentro do jogo de terceiros só reembolsa se o desenvolvedor aderir (a loja informa na compra); pedidos fora das regras ainda podem ser enviados à revisão; reembolso é emitido integral em cerca de uma semana; quem reembolsa e recompra na promoção não é considerado abuso. [F8]
- **O que o desenvolvedor precisa entender.** O reembolso reduz receita líquida; uma taxa de reembolso alta num lançamento é número de decisão, não só irritação, porque encurta o caixa que chega no mês seguinte. A página de reembolso do parceiro ensina onde ver motivos e taxas, não o prazo exato de abatimento no pagamento. [F14, F3]

### Unidade 8: Outras lojas (o que cada uma exige e devolve)

- **itch.io: divisão que o vendedor escolhe e dois modos de receber.** O vendedor define de 0% a 100% para o itch.io (padrão 10%); mais o processador (PayPal ou Stripe: US$ 0,30 + 2,9% por transação), o que recomenda preço mínimo de cerca de US$ 2. Modo "direct to you": o processador é o merchant of record, o vendedor trata imposto e IVA e responde por estorno. Modo "collected by itch.io (Payouts)": o itch.io é merchant of record, recolhe e repassa IVA, e o vendedor faz entrevista fiscal. [F25]
- **itch.io: saque e retenção para quem está fora dos EUA.** Saldo disponível após 7 dias da compra, saque mínimo de US$ 5, análise de pelo menos 7 dias (em geral 10 a 14), pagamento por PayPal ou Payoneer; para entidades de fora dos EUA no modo Payouts a retenção padrão é 30%, reduzida só com TIN válido num país com tratado; reembolso depois do saque vira ajuste em saque futuro; taxa única de US$ 3,00 de verificação de identidade fiscal; saldo parado há mais de um ano pode gerar taxa de manutenção. [F25]
- **Epic Games Store.** O anúncio oficial diz que o desenvolvedor fica com 100% dos primeiros US$ 1 milhão de receita líquida por produto por ano e 88/12 depois, em pagamentos que a Epic processa (PC, Mac, iOS, iPadOS, Android); o limite reinicia em 1º de janeiro a partir de 2026; o Epic First Run dá 100% por seis meses em troca de exclusividade; a página aberta não trata de recoupment, nem de contrato, nem de pagamento; as páginas de distribuição da Epic devolveram 403. [F27]
- **GOG: contrato, piso e paridade.** A divisão é a percentagem de cada Digital Distribution Form sobre a receita líquida; pagamento em USD, EUR ou PLN; relatório até 30 dias após o período e, para quem não é da Polônia, pagamento em 7 dias da emissão do relatório, sem fatura; piso de US$ 500 antes de qualquer pagamento; paridade obrigatória de recursos, atualizações, data de lançamento, sistemas e localização com as outras lojas (falha segura a receita; se não corrigida em seis meses, GOG pode rescindir e pagar 50% do retido); exclusividade em outra plataforma é quebra grave. A nota lateral diz que a GOG hoje não retém imposto sobre a receita do publisher (nota sem valor jurídico). [F26]
- **Apple e Google (celular).** Apple Small Business Program: 15% de comissão se o total de proceeds no ano anterior e no corrente fica em até US$ 1 milhão, voltando ao padrão ao passar disso. Google Play: nos mercados que não são EEE, Reino Unido, EUA, Austrália e Japão, 15% sobre os primeiros US$ 1 milhão por ano e 30% acima, e 15% em assinaturas; nos mercados novos há uma estrutura em % de 20 a 25 mais 5% de cobrança, com marcos em 30/06/2026 e 30/09/2026; a página não deixa claro, no texto lido, onde o Brasil se enquadra. [F29, F30]
- **Consoles: o que o acesso exige.** Nintendo Developer Portal: cadastro e ferramentas gratuitos, aberto a maiores de idade, empresa não obrigatória, endereço residencial aceito, classificação IARC sem custo para digital, custo principal em dev kit; aprovação para Switch não detalhada. ID@Xbox: maioridade, NDA, país onde a Microsoft opere; a página não traz custo nem divisão. PlayStation não foi pesquisado. [F32, F31]
- **Comparar pelo critério certo.** Para cada loja, a pessoa deve conseguir preencher: custo de entrada, divisão, prazo de saque, moeda, piso, retenção para o Brasil, quem é o merchant of record (quem recolhe IVA) e cláusulas de paridade ou exclusividade. Esse é o exercício que prova a graduação deste nó além da Steam. [F25, F26, F27, F1, F3]

### Unidade 9: Montar o fluxo de caixa e a linha do tempo de um lançamento

- **Linha do tempo regressiva.** Dada uma data-alvo de lançamento, derivar: pagar a taxa e abrir o onboarding (21 dias antes no mínimo, bem mais cedo pela verificação fiscal de até 30 dias), postar coming soon (pelo menos 14 dias antes), enviar página (7 dias úteis antes no mínimo), enviar build depois da página aprovada, cuidar da janela de data (travada nas últimas duas semanas), e a primeira vez que dinheiro entra (último dia do mês seguinte ao do lançamento). [F1, F6, F15, F16, F17, F3]
- **Fluxo de caixa de um mês de vendas.** Receita bruta (inclui IVA) menos reembolsos, estornos e impostos recolhidos gera a receita líquida; aplica-se a percentagem do desenvolvedor; retira-se a retenção sobre a US Share; somam-se, se for o caso, a devolução da taxa de US$ 100 (quando a receita ajustada passar de US$ 1.000) e desconta-se a tarifa bancária do SWIFT. O resultado cai em USD, até o dia 30 do mês seguinte, se passar do piso de US$ 100. [F2, F3, F4, F19]
- **Probabilidade de nem recuperar a taxa.** Para calibrar, um levantamento citado pela imprensa a partir da Gamalytic aponta mais de 40% dos 12.732 jogos lançados na Steam em 2025 (até 21/10) sem atingir os US$ 1.000 que devolvem a taxa, com 47,4% abaixo de 100 cópias vendidas; a mesma fonte cita estimativa de até 65,9% com outros dados abertos. É fonte secundária, usada só para calibrar expectativa, e é mais assunto de U3 e V1. [F37]
- **Um relato de dentro.** Um desenvolvedor solo que publicou Core Defense na Steam em 2020 descreve US$ 20.186 na primeira semana a US$ 9,99, cerca de 3.000 wishlists vindas de uma demo em app separado ao custo de cerca de US$ 100 de crédito de app, e mais da metade das vendas fora do inglês; o artigo não fala de divisão, impostos ou saque. Mostra o efeito comercial das regras de demo e de página, não as regras de dinheiro. [F38]

## Como aparece na prática

- **Taxa recuperável do Steam Direct.** A documentação trata a taxa como depósito antispam recuperável e a devolve como linha separada no relatório mensal depois de US$ 1.000 de receita ajustada; os números da Gamalytic mostram que cerca de 40% dos jogos de 2025 não chegaram lá. → mostra que o custo de entrada é baixo, mas o risco de não recuperar é real. [F4, F37]
- **Alemanha e classificação.** A Steam passou a esconder jogos sem classificação válida para clientes alemães em 15/11/2024. → mostra que uma regra regional vira trava de mercado e que o Content Survey é obrigação de calendário. [F20, F12]
- **Early Access e preço.** A regra de que o preço de Early Access não pode ser maior que em outro lugar e de que não há desconto permanente. → mostra que a política de preço de lançamento já amarra o resto da vida do jogo. [F13, F9]
- **GOG e paridade.** O contrato prevê reter e dividir 50% da receita retida se a versão da GOG ficar defasada por mais de seis meses. → mostra que cláusula de paridade vira custo financeiro quando a equipe não consegue atualizar todas as lojas ao mesmo tempo. [F26]
- **Epic e a mudança de 2025.** A Epic passou a abrir mão da comissão dos primeiros US$ 1 milhão por produto por ano a partir de 01/06/2025. → mostra que as regras de loja mudam por decisão comercial e que a tabela do nó tem data de validade. [F27]
- **Steam e demo como app separado.** O relato de Core Defense e a documentação de demos convergem: a demo em app próprio gera visibilidade e wishlist, e o app extra custa crédito. → mostra a diferença entre página-demo e app-demo na regra e no resultado. [F23, F38]
- **Next Fest de fevereiro de 2027 cancelado.** O calendário público da Steam, em dezembro de 2026, traz o evento como cancelado. → mostra que calendário de festival não pode ser tratado como fixo. [F21]

## Armadilhas e erros comuns

- Tratar o nome da empresa como detalhe: nome diferente entre cadastro, banco e documento fiscal trava verificação e pagamento, e a informação fiscal não se altera durante a verificação. [F1, F7, F2]
- Refazer a entrevista fiscal por impulso: apaga a anterior, mesmo verificada. [F7]
- Esperar a retenção cair depois de tratado ou TIN: a Valve não devolve o que já remeteu. [F2]
- Confundir o portal de vendas (bruto, quase em tempo real) com o que cai no banco (líquido, em USD, um mês depois, menos tarifa de banco). [F19, F3]
- Mudar dados bancários depois do dia 15: o pagamento pode ficar seguro até o ciclo seguinte. [F3]
- Contar com o prazo mínimo de revisão: as páginas da própria Valve divergem entre 1 a 5 dias, 3 a 5 dias úteis e 7 dias úteis. [F1, F6, F16]
- Trocar a data de lançamento depois da janela de duas semanas, ou lançar em fim de semana sem suporte. [F15]
- Subir o preço pouco antes de uma promoção: trava descontos por 30 dias; e subir antes de sair do Early Access cancela o desconto de lançamento. [F9, F13]
- Pedir chaves em volume desproporcional ao das vendas, ou dar à outra loja oferta melhor que a da Steam. [F11]
- Usar Early Access como pré-venda ou prometer data de 1.0. [F13]
- Declarar errado o Content Survey, inclusive IA: a Valve compara respostas com build e página. [F12]
- Supor que a Valve cobra o IVA do Brasil: a tabela não o lista, e a página manda o desenvolvedor consultar seus próprios tributaristas. [F2]
- Supor que imposto retido nos EUA sempre vira crédito no Brasil: no Simples, a Receita disse que não, segundo a imprensa; em outro regime é pergunta aberta. [F35]

## Fora do alvo

- Texto completo do Steam Distribution Agreement e a alíquota exata da conta: só para quem assina; fica na entrevista do dono do plano. [F39]
- Regime tributário, CNAE, nota fiscal de exportação e Reforma Tributária: pertencem a U6.
- Preço ótimo, precificação psicológica e custo do jogo: pertencem a U3.
- Texto e arte da página, trailer, estratégia de wishlist e de festival: pertencem a V1 e V2.
- Monetização dentro do jogo (microtransação, loot, passes): J4; só aparece aqui que a Steam exige Steam Wallet para compra no jogo.
- Licença e royalty de engine (Unity, Unreal): fica com a escolha de engine; o dono do plano quer a própria. A Unity cobra Pro acima de US$ 200 mil de receita e fundos, e o Runtime Fee foi cancelado em 12/09/2024. [F28]
- Processo de certificação de console e contrato com publisher: exigem NDA e não são públicos; ficam para depois do primeiro jogo.
- Direito autoral, marca, EULA e privacidade (LGPD): pertencem a U5.

## Livros e materiais para fichar

Este nó se apoia mais em documentação do que em livros. As obras abaixo aparecem citadas nas fontes do repositório (negocio-e-gestao.md); não abri os sumários nem confirmo capítulos.

| Obra | Capítulos ou partes que servem | Unidades do nó que cobre | Por que esta |
|---|---|---|---|
| Josef, Van Lepp e Carper, *The Business of Indie Games* (CRC Press, 2022) | não verificado | 1, 2, 8, 9 | leitura essencial no módulo GME704 de Glyndŵr, segundo o repositório [F40] |
| Lipson e Brain, *Game Development Business and Legal Guide* (2009) | não verificado | 1, 3 | recomendado no módulo de economia do Cologne Game Lab [F40]; é de 2009, então as regras de loja estão defasadas |
| Documentação do Steamworks (páginas das fontes F1 a F24) | todas | 1 a 7 | é a única fonte oficial e atual; o livro serve de contexto, não de regra |

## Fontes

Lidas via WebFetch em 04/12/2026 (o WebFetch devolve resumo feito por modelo, não o texto bruto; números críticos devem ser conferidos na URL). Auditoria em 07/12/2026: reabertas F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F15, F16, F21, F25, F26, F27, F29 e F33; taxa e recoup, calendário e piso de pagamento, só USD/SWIFT, dia 15, alíquota de 30% sem tratado, ausência do Brasil (IRS, revisada em 03/01/2026) e na tabela de 71 países de IVA, 37 moedas, faixas de desconto, travas de 30 dias, datas das vendas sazonais, Next Fest de fevereiro de 2027 cancelado, termos de itch.io, GOG, Epic e Apple conferiam com as páginas nesta data.

- F1 (lida). Steamworks, Onboarding Requirements. https://partner.steamgames.com/doc/gettingstarted/onboarding?l=english. Etapas, nome legal, banco, verificação fiscal até 30 dias, taxa, 21 dias, coming soon de duas semanas, revisão de 1 a 5 dias.
- F2 (lida). Steamworks, Taxes FAQ. https://partner.steamgames.com/doc/finance/taxfaq?l=english. Retenção 0% a 30%, sem tratado 30%, W-8BEN, TIN, 1042-S, royalties, 71 países de IVA, Brasil ausente da tabela, ITIN/EIN.
- F3 (lida). Steamworks, Payments FAQ. https://partner.steamgames.com/doc/finance/payments_salesreporting/faq?l=english. Calendário, piso de US$ 100, só USD, ACH/SWIFT, regras de banco, relatórios.
- F4 (lida). Steamworks, App Fee. https://partner.steamgames.com/doc/gettingstarted/appfee?l=english. US$ 100, recoup em US$ 1.000, quem paga, fatura.
- F5 (lida). Steamworks, Pricing. https://partner.steamgames.com/doc/store/pricing?l=english. 37 moedas, mínimo, travas de 30 dias, revisão de preço.
- F6 (lida). Steamworks, Release Process. https://partner.steamgames.com/doc/store/releasing?l=english. Duas revisões, 3 a 5 dias úteis, 7 dias de folga, botão manual.
- F7 (lida). Steamworks, Getting Started FAQ. https://partner.steamgames.com/doc/gettingstarted/faq?l=english. Entidade, entrevista, 2 a 7 dias úteis, sanções.
- F8 (lida). Steam, Refund policy. https://store.steampowered.com/steam_refunds/. 14 dias e 2 horas, exceções.
- F9 (lida). Steamworks, Discounting. https://partner.steamgames.com/doc/marketing/discounts?l=english. Limites, durações, travas.
- F10 (lida). Steamworks, Seasonal Sales. https://partner.steamgames.com/doc/marketing/discounts/seasonalsales?l=english. Datas das vendas.
- F11 (lida). Steamworks, Steam Keys. https://partner.steamgames.com/doc/features/keys?l=english. Teto, paridade, crowdfunding.
- F12 (lida). Steamworks, Content Survey. https://partner.steamgames.com/doc/gettingstarted/contentsurvey?l=english. IA, conteúdo adulto.
- F13 (lida). Steamworks, Early Access. https://partner.steamgames.com/doc/store/earlyaccess?l=english.
- F14 (lida). Steamworks, Developer Refund Reporting. https://partner.steamgames.com/doc/finance/refunds?l=english.
- F15 (lida). Steamworks, Release Dates. https://partner.steamgames.com/doc/store/release_dates?l=english.
- F16 (lida). Steamworks, Review Process. https://partner.steamgames.com/doc/store/review_process?l=english.
- F17 (lida). Steamworks, Coming Soon. https://partner.steamgames.com/doc/store/coming_soon?l=english.
- F18 (lida). Steamworks, Release Options. https://partner.steamgames.com/doc/store/types?l=english.
- F19 (lida). Steamworks, Payments and Sales Reporting. https://partner.steamgames.com/doc/finance/payments_salesreporting?l=english.
- F20 (lida). Steamworks, Age Ratings in Germany. https://partner.steamgames.com/doc/gettingstarted/contentsurvey/germany?l=english.
- F21 (lida). Steamworks, Steam Next Fest. https://partner.steamgames.com/doc/marketing/upcoming_events/nextfest?l=english. Regras e fevereiro de 2027 cancelado.
- F22 (lida). Steamworks, Currencies. https://partner.steamgames.com/doc/store/pricing/currencies?l=english. Lista de 37, BRL.
- F23 (lida). Steamworks, Demos. https://partner.steamgames.com/doc/store/application/demos?l=english.
- F24 (lida). Steamworks, Playtest. https://partner.steamgames.com/doc/features/playtest?l=english.
- F25 (lida). itch.io, Payments. https://itch.io/docs/creators/payments.
- F26 (lida). GOG, termos de distribuição. https://sites.google.com/gog.com/terms-and-conditions/terms-and-conditions. Piso, paridade, retenção.
- F27 (lida). Epic Games, anúncio de repartição (cópia no fórum da Unreal). https://forums.unrealengine.com/t/epic-games-store-updates-revenue-share-keep-100-of-the-first-1m-per-product-per-year/2539084.
- F28 (lida). Unity, Pricing Updates. https://unity.com/products/pricing-updates.
- F29 (lida). Apple, App Store Small Business Program. https://developer.apple.com/app-store/small-business-program/.
- F30 (lida). Google Play, service fees. https://support.google.com/googleplay/android-developer/answer/112622. Leitura ambígua da tabela.
- F31 (lida). Microsoft, Publish games (ID@Xbox). https://developer.microsoft.com/en-US/games/publish. Sem custo nem divisão.
- F32 (lida). Nintendo Developer Portal, FAQ. https://developer.nintendo.com/faq.
- F33 (lida). IRS, tratados A a Z (revisada em 03/01/2026). https://www.irs.gov/businesses/international-businesses/united-states-income-tax-treaties-a-to-z. Brasil não consta.
- F34 (lida). Planalto, Lei Complementar 116/2003, art. 2º. https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp116.htm.
- F35 (lida, secundária). Capital Aberto, "Bitributação chega a empresas do Simples Nacional" (24/09/2024). https://capitalaberto.com.br/legislacao-mercados/2024/09/bitributacao-chega-a-empresas-do-simples-nacional. Soluções Cosit 219 e 220 de 2024, segundo a reportagem.
- F36 (lida, secundária). Agilize, "Desenvolvedor PJ: passo a passo para receber do exterior". https://agilize.com.br/artigos/?p=4340. Contabilidade; usada só como lista de perguntas.
- F37 (lida, secundária). Outlook Respawn, notícia sobre Steam e a taxa de US$ 100 (dados da Gamalytic, 2025). https://respawn.outlookindia.com/gaming/gaming-news/thousands-of-steam-games-fail-to-recoup-100-submission-fee.
- F38 (lida). Game Developer, estudo de caso de Core Defense. https://gamedeveloper.com/business/case-study-making-core-defense-a-solo-dev-success-2.
- F39 (lida, no repositório). pesquisa-curriculos/nav-steamworks.md. Registro anterior das páginas da Steam, de 26/11/2026.
- F40 (lida, no repositório). pesquisa-curriculos/negocio-e-gestao.md.
- F41 (lida, no repositório). pesquisa-curriculos/marketing-e-comunidade.md.

Só citadas (apareceram em busca ou abriram sem o corpo).

- F42 (só citada). Valve, anúncio "New Revenue Share Tiers..." (30/11/2018). https://steamcommunity.com/groups/steamworks/announcements/detail/1697191267930157838?l=english. A página aberta devolveu só título; o conteúdo vem de F39 e F43.
- F43 (só citada). PC Gamer, Fortune e outras notícias de 2018 sobre 70/30, 75/25 e 80/20, vistas em resultado de busca.
- F44 (só citada). Solução de Consulta Cosit 107/2023 (licença de software, IRRF, PIS/Cofins-Importação), vista só em resumos de escritórios e sites de contabilidade. É sobre pagamento ao exterior, não recebimento; não usada como regra.
- F45 (só citada). Soluções Cosit 219 e 220 de 2024, vistas só em resultado de busca; não abri o texto.
- F46 (só citada). Decreto 6.306/2007 (IOF). Aberto parcialmente; o trecho lido tinha o art. 15-A, II (alíquota zero para ingresso de receitas de exportação) como revogado, e o art. 15-B, vigente, não apareceu no recorte.

## Sem fonte conferida

- Divisão-base de 70/30 na Steam em página oficial pública (só na imprensa e no contrato fechado).
- Alíquota de retenção efetivamente aplicada a uma conta brasileira (só a entrevista mostra); a leitura de 30% decorre da ausência do Brasil na lista do IRS e da regra da Valve, e não de um texto da Valve sobre o Brasil.
- Se uma conta bancária brasileira de pessoa física recebe SWIFT em USD da Steam e a que custo (tarifa, spread, tempo).
- Como a receita da Steam é classificada no Brasil (exportação de serviço, licença de software, royalty), qual tributo incide e como se emite documento fiscal.
- Como o imposto retido nos EUA é tratado no imposto de renda de pessoa física brasileira e no lucro presumido; no Simples, a leitura de F35 é de imprensa.
- Contrato de câmbio, limite de US$ 10.000 e IOF atual para recebimento de exportação (só em F36 e em resultados de busca).
- Custo e prazo reais de dev kit para Switch, Xbox e PlayStation; comissão das lojas de console.
- Condições de pagamento da Epic Games Store (prazo, piso, retenção) e termos de recoupment.
- Se a entrega eletrônica do 1042-S exige consentimento numa seção da conta de parceiro: a Taxes FAQ (F2), reaberta em 07/12/2026, não descreve esse consentimento.

## Lacunas

- Páginas que devolveram 403: Epic (store.epicgames.com), Unreal Engine EULA, GOG Support FAQ. A página de impostos de itch.io (…/payments/taxes) e a de "getting paid" deram 404.
- Valve diverge de si mesma em dois pontos: verificação fiscal (2 a 7 dias úteis em F7; até 30 dias em F1) e revisão da página (1 a 5 dias, F1; 3 a 5 dias úteis com 7 dias de folga, F6; 7 dias úteis, F16 e F17). O nó adota o pior caso.
- A tabela do Google Play (F30) tem layout ambíguo no texto devolvido; não confirmei em que linha o Brasil cai.
- A página de reembolso do parceiro não diz quando o abatimento aparece no pagamento (F14).
- A Valve não diz se demo ou DLC exigem taxa de US$ 100 própria (F4); a página de demos fala em "custo de crédito de app" só no relato de F38.
- O Next Fest de fevereiro de 2027 aparece como cancelado em F21; o mapa anterior do repositório (marketing-e-comunidade.md) o citava como próximo evento. Valeu a página de hoje.
- Cosit 139/2026, que segundo resultados de busca permitiria dedução de imposto pago no exterior para lucro real, e outras decisões de 2026 não foram abertas; podem ter mudado o quadro de F35.
- Não pesquisei PlayStation, Steam Deck Verified, regras de cada país para pagamento, nem alterações da Reforma Tributária sobre exportação de serviços e licenças.
- Todo valor vem de página sem data de edição; por isso a data de conferência (04/12/2026) vai em cada fonte.
