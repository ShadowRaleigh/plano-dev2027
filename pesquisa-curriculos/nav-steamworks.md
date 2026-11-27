# Steamworks: divisão de receita, taxa por app, pagamentos e impostos

Coletado em 2026-11-26 pelo navegador local, a partir de páginas públicas (sem login). Isto é registro de fonte, não aconselhamento fiscal. Páginas em inglês (parâmetro `?l=english`) salvo indicação. Trechos entre aspas são traduções ou citações curtas do texto da página.

Legenda: [OFICIAL-Valve] = documentação do Steamworks ou anúncio da Valve. [OFICIAL-IRS] = site do fisco dos EUA, linkado pela própria Valve. [SECUNDÁRIA] = qualquer outra fonte (nenhuma foi usada).

## 1. Divisão de receita Valve / desenvolvedor

- [OFICIAL-Valve] Anúncio "New Revenue Share Tiers and other updates to the Steam Distribution Agreement", Steamworks Development, 30/11/2018: https://steamcommunity.com/groups/steamworks/announcements/detail/1697191267930157838?l=english
  - Contando a partir de 1º de outubro de 2018 (receita anterior não conta), quando um jogo passa de US$ 10 milhões na Steam, a divisão daquele aplicativo passa a 75%/25% sobre os ganhos acima de US$ 10 milhões.
  - Aos US$ 50 milhões, passa a 80%/20% sobre os ganhos acima de US$ 50 milhões.
  - A receita considerada inclui pacotes do jogo, DLC, vendas dentro do jogo e taxas do Community Marketplace.
  - O texto não diz qual é o lado do desenvolvedor, mas a ordem e o contexto (faixas "melhores" para jogos grandes) indicam desenvolvedor/Valve. A fatia desenvolvedor/Valve é uma leitura minha da ordem "75%/25%".
- A divisão base (abaixo de US$ 10 milhões, comumente citada como 70/30): **não encontrada em nenhuma página pública oficial visitada**. O anúncio acima só trata das faixas acima de 10 milhões e remete ao Steam Distribution Agreement, que só aparece para membros com Actual Authority após login no Steamworks (restrito a parceiros). Páginas verificadas sem menção: https://partner.steamgames.com/doc/gettingstarted/onboarding, https://partner.steamgames.com/doc/finance/taxfaq, https://partner.steamgames.com/doc/finance/payments_salesreporting/faq, https://partner.steamgames.com/doc/store/pricing, https://partner.steamgames.com/doc/features/microtransactions.
- [OFICIAL-Valve] Base de cálculo, do Taxes FAQ (https://partner.steamgames.com/doc/finance/taxfaq?l=english): o pagamento é sobre "Net Revenues", definido como "Gross Revenues less Applicable Adjustments". A receita bruta inclui IVA e imposto sobre vendas, quando aplicáveis; os ajustes incluem impostos, devoluções e estornos. A receita líquida é multiplicada pelo percentual de divisão, e o resultado é pago já descontado da retenção de imposto aplicável.

## 2. Taxa de publicação por app (Steam Direct fee)

- [OFICIAL-Valve] https://partner.steamgames.com/doc/gettingstarted/appfee?l=english
  - US$ 100 (ou equivalente) por novo app.
  - Pode ser paga com qualquer método de pagamento aceito pela Steam no país, exceto saldo da Carteira Steam. O crédito fica vinculado à conta Steam de quem pagou, e só essa pessoa pode ativá-lo. Só usuários com permissão Admin em um parceiro existente podem pagar a taxa de novos apps.
  - Recuperação: a taxa não é reembolsável, mas é "recoupable" no pagamento feito depois que o produto tiver pelo menos US$ 1.000,00 de receita bruta ajustada ("Adjusted Gross Revenue") na loja Steam ou em compras dentro do app. A devolução aparece como linha separada no relatório mensal. O pagamento de receita e a devolução da taxa podem ser retidos se o pagamento da taxa for contestado, reembolsado ou considerado fraudulento.
  - Impostos sobre a taxa: a Valve cobra IVA, GST ou tributos de consumo semelhantes sobre a taxa conforme exigências do país. A fatura é emitida ao usuário individual logado no momento do pagamento, e a Valve não emite fatura dupla.
- [OFICIAL-Valve] Versão em português da mesma regra, em https://partner.steamgames.com/steamdirect (texto: US$ 100,00 por produto; reembolso no primeiro pagamento após US$ 1.000,00 de receita bruta ajustada).
- [OFICIAL-Valve] Prazos de onboarding (https://partner.steamgames.com/doc/gettingstarted/onboarding?l=english): espera de 21 dias entre o pagamento da taxa e o lançamento; página "coming soon" pública por pelo menos duas semanas; revisão de 1 a 5 dias; verificação dos dados fiscais por terceiro pode levar até 30 dias.

## 3. Regras de pagamento

Fontes: https://partner.steamgames.com/doc/finance/payments_salesreporting?l=english e https://partner.steamgames.com/doc/finance/payments_salesreporting/faq?l=english (ambas [OFICIAL-Valve]).

- Periodicidade: mensal. Vendas de um mês são pagas "by the 30th of the month following sales" (vendas de fevereiro até 30 de março). Pode levar alguns dias úteis para cair no banco. Não há pagamentos fora do ciclo; pagamento devolvido entra no lote do mês seguinte. A outra página resume como "30 dias após as vendas, normalmente no fim do mês".
- Valor mínimo: a Valve "may hold your payment until a minimum of $100 payout is earned". O desenvolvedor pode escolher um limite maior ("Holding Payment"), em "View And Edit Company Information"; alterar banco ou limite exige permissão Actual Authority e deve ser feito até o dia 15 do mês.
- Moeda: somente dólares americanos. Não há pagamento em moeda local. A conta precisa aceitar transferência SWIFT em USD.
- Método: transferência bancária (EFT). ACH para bancos nos EUA, SWIFT em USD para bancos fora dos EUA. Nenhum outro método. A Valve não repassa tarifa de transferência, mas não controla tarifas de bancos intermediários ou receptor.
- Dados bancários exigidos (onboarding, https://partner.steamgames.com/doc/gettingstarted/onboarding?l=english): número de roteamento (routing number), número da conta e endereço do banco. O nome do titular da conta deve ser igual ao nome legal informado no cadastro. O FAQ acrescenta: não aceita contas FFB/FFC (a conta tem de estar diretamente no nome do parceiro); um pagamento por parceiro (não divide entre contas); não é necessário enviar fatura à Valve.
- Sem dados bancários e fiscais completos e verificados, não há pagamento, e o jogo não pode ser lançado (FAQ de onboarding, https://partner.steamgames.com/doc/gettingstarted/faq?l=english).
- O texto da página de onboarding em inglês diz que é possível se cadastrar como pessoa física ("sole proprietorship", usando o nome legal completo).
- Brasil aparece na lista de territórios da região "Latin America" para fins de relatório (página de payments_salesreporting). Isso é só classificação regional.

## 4. Entrevista fiscal e retenção nos EUA

Fontes: https://partner.steamgames.com/doc/gettingstarted/faq?l=english, https://partner.steamgames.com/doc/finance/taxfaq?l=english, https://partner.steamgames.com/doc/gettingstarted/onboarding?l=english ([OFICIAL-Valve]).

- Entrevista: questionário que leva 5 a 10 minutos e guia o preenchimento do W-9 (EUA) ou W-8BEN (fora dos EUA). É conduzida por um serviço de terceiros ("TaxIdentity", da empresa Lilaham), por isso a URL não é da Valve. Não dá para salvar e continuar depois. Precisa ser feita no mesmo nome da informação da empresa. Refazer a entrevista apaga a anterior.
- Verificação: feita por serviço terceirizado. O FAQ de onboarding diz 2 a 7 dias úteis; a página de onboarding diz até 30 dias. Há possibilidade de pedidos de documentos adicionais. TINs recentes podem levar até 30 dias para validação pelo IRS.
- Faixa de retenção: "may range from 0% to 30% withholding on U.S. source income", conforme as respostas da entrevista. A taxa resultante aparece ao final da entrevista e depois na conta do parceiro (exige Actual Authority).
- Rendimento tributado: a retenção incide só sobre a "US Share" (parcela originada de vendas nos EUA), multiplicada pela alíquota. Os pagamentos de divisão de receita são classificados como royalty. Há duas alíquotas separadas: "royalty copyright" (jogos e DLCs) e "royalty film" (filme e vídeo); não se acumulam.
- Sem tratado: "We will be required by the IRS to withhold 30%". A página sugere consultar assessor tributário sobre crédito por imposto estrangeiro.
- Com tratado: para reduzir de 30%, é preciso W-8BEN com TIN estrangeiro ou americano. Um TIN dos EUA pode ser EIN (pessoa física ou empresa) ou ITIN (só pessoa física); pedir ITIN para fins de tratado não exige entregar declaração nos EUA; pode levar "a few months or longer". O FAQ cita exceção para residentes da Eslováquia (exigem TIN dos EUA). Detalhe: a Valve não reembolsa retenção já feita se a alíquota cair depois.
- Formulários anuais: não residentes recebem o IRS Form 1042-S (até 15 de março) só com a renda de fonte americana; US persons recebem 1099 (até 31 de janeiro), exceto C/S corporations.
- Caso Brasil, o que as páginas dizem:
  - Páginas da Valve: não há menção específica ao Brasil nem alíquota para o Brasil. A Valve remete à lista do IRS ("Countries that have tax treaties with the U.S.", http://www.irs.gov/Businesses/International-Businesses/United-States-Income-Tax-Treaties-A-to-Z) e diz que a taxa é definida pela entrevista.
  - [OFICIAL-IRS] Em https://www.irs.gov/businesses/international-businesses/united-states-income-tax-treaties-a-to-z (acessada em 2026-11-26), a lista alfabética vai de "Bangladesh, Barbados, Belarus, Belgium, Bulgaria, Canada..." e **não contém o Brasil**. A página https://www.irs.gov/individuals/international-taxpayers/tax-treaty-tables também não menciona Brazil. Portanto, segundo a lista que a própria Valve indica, não consta tratado de renda entre os EUA e o Brasil. Pela regra da própria Valve, a consequência é a retenção de 30% sobre a parcela de fonte americana. A alíquota exata aplicada a um desenvolvedor brasileiro só aparece na entrevista, dentro da conta de parceiro (restrito); não há tabela por país nas páginas públicas.

## 5. IVA e impostos sobre vendas recolhidos pela Valve

Fonte: https://partner.steamgames.com/doc/finance/taxfaq?l=english (seção "VAT and Sales Tax" e "Current Tax Rates", [OFICIAL-Valve]).

- A Valve coleta IVA/GST/JCT nos países da tabela "Currently Collected"; em todos os outros "we are selling cross-border and are not required to collect". Os preços da Steam incluem IVA onde ele é cobrado. A Valve repassa periodicamente o imposto às autoridades.
- Nos EUA a Valve cobra sales tax conforme a lei; é adicionado sobre o preço (aditivo), assim como em jurisdições do Canadá. Valve repassa periodicamente.
- A receita bruta usada no cálculo inclui IVA e sales tax; os ajustes incluem impostos (ver seção 1).
- A responsabilidade tributária própria do desenvolvedor não é orientada: "consult your tax advisors". O relatório "Steam Sales by Country" pode ajudar nesse cálculo.
- Tabela de alíquotas (exemplos da página): Alemanha 19%, França 20%, Reino Unido 20%, Japão 10%, Coreia do Sul 10%, México 16%, Chile 19%, Colômbia 19%, Peru 18%, Índia 18%, Austrália 10%, Suíça 8,1%, China 6%. Todas "Inclusive". A tabela completa tem cerca de 70 países.
- **Brasil**: não aparece na tabela "Currently Collected" nessa data; pela regra da página, a venda para o Brasil seria transfronteiriça, sem coleta pela Valve. (Observação: a loja exibe preços em R$, mas a tabela de impostos não lista o Brasil.)

## 6. Restrito a parceiros / não encontrado

- Texto do Steam Distribution Agreement (inclui divisão base): restrito, requer login e Actual Authority.
- Alíquota de retenção concreta para um residente no Brasil: restrita (resultado da entrevista, dentro da conta).
- Divisão base de receita em fonte oficial pública: não encontrada.
- A página https://partner.steamgames.com/steamdirect avisa que é "Conteúdo confidencial da Valve" para parte do fluxo, mas o texto lido era público sem login.
- Observação de navegação: algumas URLs (por exemplo /doc/finance/payments e /doc/finance/finance_faq) redirecionaram para a página inicial da documentação; as páginas corretas foram descobertas pelos links do menu e estão listadas acima.

## 7. Fontes secundárias

Nenhuma consultada.
