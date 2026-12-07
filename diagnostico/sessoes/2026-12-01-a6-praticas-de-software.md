# Sessão de diagnóstico: A6 Práticas de software, 01/12/2026

Primeira sessão no formato novo: melhor de cinco, direto no nível 5 (o nó tem piso 6), sem sondagem obrigatória, confiança de 100% por padrão. Hora e cansaço: no fim da sessão ele disse estar bem cansado e adiou a quinta pergunta.

Antes da sessão: A4 Algoritmos e complexidade registrado como "abaixo de 5", por autodeclaração. Ele disse que o nível varia muito conforme o assunto dentro do nó, e que na média não chega ao 5.

Triagem de A6, dada em 29/11: Git no básico (pull, push, publicar no GitHub), usado em vários projetos; depuração, noções de ferramentas básicas; refatoração, descrita como renomear em todas as ocorrências pela IDE.

## A6 Práticas de software · piso 6, testado no nível 5

### Pergunta 1 · nível 5 · subtópico Git: branches

- Pergunta: você trabalha sozinho num jogo, com o repositório no GitHub, e já há jogadores com uma versão publicada. Você vai trocar o sistema de save, uma mudança de umas duas semanas que deixa o jogo quebrado no meio do caminho. Nesse período você também precisa corrigir bugs pequenos e publicar as correções. Três formas: (1) fazer tudo na branch main, com commits conforme avança; (2) criar uma branch para o save novo, continuar corrigindo bugs na main e juntar as duas no fim; (3) não fazer commit da mudança grande até ela ficar pronta, deixando o trabalho só na pasta local. Em até dez linhas: qual você escolhe e por quê; qual é o principal custo da sua escolha; e o que tornaria a forma 1 aceitável.
- Confiança dele: 100% (padrão; não sinalizou dúvida).
- Resposta (resumo fiel, com os erros; ditada): a forma 3 é "horrível" e a 1 "muito ruim"; escolhe a 2. A funcionalidade nova fica numa branch própria, que entra na main por merge quando estiver funcional; na main ele continua mandando aos jogadores as correções já testadas. Custo: gerenciar duas branches aumenta a complexidade, e a branch nova fica atrás da main nos commits de correção, o que pode dar conflito na hora do merge. Forma 1 aceitável: se a cada commit o jogo continuar jogável e o sistema novo estiver no código sem estar ligado para os jogadores, acessível só pela build de desenvolvimento ou pelo editor.
- Sondagem: não houve.
- Nota: 2. Justificativa: os três essenciais cumpridos e ligados aos fatos. (a) forma 2, pelo motivo dado no enunciado: manter a main publicável para as correções. (b) custo verdadeiro: a divergência entre as branches e os conflitos no merge. (c) uma condição concreta e correta, o código novo presente mas desligado. Perto do 3: descreveu a causa dos conflitos sem dizer como reduzi-los (trazer a main para a branch de tempos em tempos), e não disse por que a forma 3 é ruim.
- Ocorrências: placar da melhor de cinco: 1 acerto, 0 erros.

### Pergunta 2 · nível 5 · subtópico depuração de um defeito raro

- Pergunta: num jogo de plataforma, o personagem às vezes atravessa o chão. Acontece cerca de uma vez a cada dez minutos de jogo, sem padrão aparente, e carregar um save de antes não reproduz o defeito. A função de colisão roda umas 300 vezes por frame, e o jogo usa passo de tempo variável. Três formas de investigar: (1) pôr prints na função de colisão e jogar até acontecer; (2) pôr no debugger um breakpoint condicional, que só para quando a posição vertical do personagem fica abaixo do chão, e jogar com o debugger ligado; (3) gravar as entradas do jogador e o estado inicial da sessão e, quando o defeito acontecer, reproduzir a gravação até um frame antes. Em até dez linhas: qual você escolhe e por quê; qual é o principal custo da sua escolha; e o que teria de mudar no jogo para a forma 3 funcionar.
- Confiança dele: 100% (padrão). Avisou falta de certeza só num ponto: disse "realmente não sei" sobre o custo, antes de concluir que não há.
- Resposta (resumo fiel, com os erros; ditada): a favorita seria a forma 3, mas ela exige um jogo feito desde o início para isso; num jogo genérico, escolhe a 2. Contra a forma 1: com a colisão rodando 300 vezes por frame, o terminal ficaria inundado, e o print do momento do defeito seria igual a todos os outros. Custo da escolha: "eu realmente não sei... acho que não tem custo, é full de graça"; pôr um breakpoint condicional é simples, e não vê custo oculto nem diferente das outras alternativas. Para a forma 3 funcionar: o jogo teria de ser 100% determinístico desde o começo, de modo que estado inicial mais entradas gravadas deem sempre a mesma saída; citou o uso descuidado de float como algo que quebra isso. Não mencionou o passo de tempo variável, que estava no enunciado.
- Sondagem: não houve. O segundo item foi respondido, e a resposta foi que não há custo; não é caso de esclarecimento.
- Nota: 1. Justificativa: (a) cumprido, com o motivo ligado ao fato das 300 chamadas por frame. (c) cumprido: determinismo é a exigência certa. O essencial (b) não: afirmou que a escolha não tem custo. Tem pelo menos dois. Um breakpoint condicional numa função chamada 300 vezes por frame faz o debugger avaliar a condição a cada chamada, o que em muitos debuggers deixa o jogo muito lento. E a condição só dispara quando o personagem já está abaixo do chão, ou seja, depois do erro; o estado que causou o atravessamento pode já ter passado.
- Ocorrências: placar da melhor de cinco: 1 acerto, 1 erro.

### Pergunta 3 · nível 5 · subtópico refatoração antes de uma mudança grande

- Pergunta: um jogo seu funciona e está todo num arquivo de 3 mil linhas, sem nenhum teste automatizado. O estado do jogador fica em variáveis globais (`jogador_x`, `jogador_vida` e assim por diante). Você decide acrescentar um modo cooperativo para dois jogadores, o que mexe em cerca de 40% das funções. O prazo é de seis semanas. Três caminhos: (1) acrescentar o segundo jogador direto, duplicando as globais (`jogador2_x`...) e os trechos de código que as usam; (2) refatorar antes: juntar o estado do jogador numa estrutura, passá-la às funções por parâmetro, e só depois acrescentar o segundo jogador; (3) reescrever o jogo do zero, já pensado para vários jogadores. Em até dez linhas: qual você escolhe e por quê; qual é o principal custo da sua escolha; e como você saberia, ao longo do trabalho, que não quebrou o que já funcionava.
- Confiança dele: 100% (padrão; não sinalizou dúvida, mas disse não saber dizer com certeza qual é a melhor entre a 2 e a 3).
- Resposta (resumo fiel, com os erros; ditada): rejeita a forma 1: duplicar globais e código introduz muitos defeitos e overhead, "approach muito ingênuo". Entre a 2 e a 3, "depende demais" e, só com as informações dadas, não sabe dizer qual é melhor. Do que depende: se as funções já recebem dados e devolvem dados, refatorar é simples e lógico; se o jogo foi feito com globais e funções de retorno void que mexem nelas, refatorar tudo e garantir que nada foi esquecido pode dar mais trabalho do que reescrever, já com a experiência da primeira versão. Custos: reescrever é mais trabalho, mas livra de carregar erros de design e da paranoia de ter esquecido uma função; refatorar aproveita a estrutura existente, mas dá menos flexibilidade. Terceiro item: sem testes automatizados, "e assumindo que eu não posso colocar testes automatizados, que isso é parte da premissa", o único jeito é testar à mão.
- Sondagem: esclarecimento, por o primeiro item pedir uma escolha e ela não ter vindo. Pergunta enviada: "O primeiro item pede uma escolha. Com os fatos do enunciado, que são o estado em variáveis globais, 40% das funções afetadas, seis semanas de prazo e um jogo que funciona, qual das duas você escolhe? E um esclarecimento meu: o enunciado diz que hoje não há testes automatizados; não diz que você não pode criar." Resposta: reconheceu a desatenção ("não tinha percebido que você tinha declarado a quantidade de funções e o estado nas globais"). Com esses fatos, escolhe a forma 3, reescrever: a estrutura parece girar em torno de funções void e globais, sem a base mínima para a refatoração valer a pena, e desfazer tudo e garantir que nada ficou para trás daria mais trabalho; o que puder ser reaproveitado, copia. Terceiro item: como vai reescrever, aproveita para criar testes automatizados ao longo do caminho; a cada funcionalidade nova, testa à mão, confirma e escreve o teste. Disse que a pergunta sobre não quebrar o que já funcionava quase não se aplica, porque está começando do zero.
- Nota: 2. Justificativa: os três essenciais cumpridos depois do esclarecimento. (a) escolha da forma 3, com motivo ligado a dois fatos do enunciado. (b) o custo veio na primeira resposta: reescrever é bem mais trabalho. (c) deu um método, com o quê e quando: teste manual e depois teste automatizado a cada funcionalidade. Não é 3, e fica perto do limite inferior do 2: não pesou o prazo de seis semanas nem o fato de o jogo atual funcionar, que eram os dois fatos contra a reescrita; tratou a refatoração descrita, que é mecânica, como mais arriscada do que refazer tudo; e descartou a parte central do terceiro item, porque numa reescrita o jogo antigo é a referência do que tem de continuar igual.
- Ocorrências: precisou do esclarecimento para decidir; a restrição que ele tinha assumido (não poder criar testes) não existia. Placar da melhor de cinco: 2 acertos, 1 erro. Item marcado para a segunda correção.

### Pergunta 4 · nível 5 · subtópico achar no histórico a origem de um defeito

- Pergunta: você percebe que o pulo do personagem está mais baixo do que deveria. Há um mês estava certo, com certeza, e você não sabe que mudança causou isso. De lá para cá foram 130 commits, com umas 6 mil linhas alteradas. Compilar uma versão e abrir o jogo para conferir o pulo leva uns 3 minutos. Três formas: (1) ler o diff entre a versão de um mês atrás e a de hoje, procurando o que mexe no pulo; (2) voltar o repositório a commits antigos e testar o pulo em cada um, cortando o intervalo pela metade a cada teste; (3) usar o debugger na versão de hoje, acompanhando o cálculo do pulo passo a passo. Em até dez linhas: qual você escolhe e por quê; qual é o principal custo da sua escolha; e quantos testes, mais ou menos, a forma 2 precisa para achar o commit entre os 130.
- Confiança dele: 100% (padrão; não sinalizou dúvida).
- Resposta (resumo fiel, com os erros; ditada): prefere a forma 3, com um acréscimo: usar o debugger também na versão de um mês atrás, que funcionava, para ter a referência do que é "certo", e comparar com a de hoje. Olhando a call stack, os parâmetros e as funções chamadas a cada frame nas duas versões, restringe a leitura ao código que participa do pulo (gravidade, impulso) e ignora o resto das 6 mil linhas. Custo: é inspeção manual, função por função, "escovar bit". Chamou a forma 2 de testar "cegamente" e "meio que aleatório". Terceiro item: fez a conta em voz alta, cortando 65, 32, 16, 8, 4, 2 e 1, e chegou a 7 testes no pior caso.
- Sondagem: não houve.
- Nota: 2. Justificativa: os três essenciais cumpridos. (a) forma 3, com motivo ligado ao fato das 6 mil linhas e com um acréscimo bom, comparar com a versão que funcionava. (b) custo verdadeiro: inspeção manual. (c) 7 testes, correto, com o raciocínio. Não é 3: não usou o próprio resultado para pesar as alternativas (7 testes de 3 minutos são uns 21 minutos, com resultado garantido), e descreveu a forma 2 como cega, quando ela é sistemática.
- Ocorrências: placar final da melhor de cinco: 3 acertos, 1 erro. Nível 5 confirmado; a quinta pergunta não foi necessária.

### Fechamento de A6

Nível 5 (avaliar) confirmado com 3 acertos em 4 perguntas: Git com branches, refatoração antes de uma mudança grande, e achar no histórico a origem de um defeito. Erro: depuração de um defeito raro. Estado: 5 confirmado, 6 pendente de entrega. Marcador: sem evidência prática. O marcador pesa neste nó em particular: na triagem ele disse usar do Git só o básico (pull, push, publicar) e descreveu refatoração como renomear pela IDE; as quatro perguntas mediram julgamento entre abordagens, não o uso das ferramentas.

Lacuna principal: reconhecer o custo da própria escolha. Na pergunta 2 afirmou que o breakpoint condicional "não tem custo"; é a segunda ocorrência no diagnóstico (em A1, pergunta 7, negou custo na primeira resposta). Segunda lacuna: usar os números para comparar alternativas; fez a conta dos 7 testes e não a levou para a decisão. Terceira: fatos do enunciado que passam batido até serem apontados (pergunta 3; ele atribui a desatenção).

### Segunda correção às cegas de A6 e reabertura do nó

Os quatro itens foram julgados válidos. Notas do segundo corretor: pergunta 1, nota 3 (eu dei 2); pergunta 2, nota 1 (igual); pergunta 3, nota 1 (eu dei 2); pergunta 4, nota 2 (igual).

A divergência na pergunta 3 muda o resultado. Motivos dele: a escolha de reescrever ignora três fatos do enunciado (o jogo funciona, o prazo, a refatoração ser mecânica) e se apoia numa suposição; e o terceiro pedido não foi cumprido, porque ele disse que a pergunta sobre não quebrar o que funcionava não se aplicava, quando numa reescrita o jogo antigo é justamente a referência. Eu tinha anotado esses mesmos pontos e dado 2 "perto do limite inferior". Pela regra, divergência que muda o resultado torna o item indeterminado, e ele deixa de contar.

Placar revisto: 2 acertos (perguntas 1 e 4), 1 erro (pergunta 2), 1 indeterminado (pergunta 3). O fechamento escrito acima ficou suspenso até o desempate, registrado adiante. Erro meu de processo: dei o resultado como fechado antes de a segunda correção voltar, num item que eu mesmo tinha marcado como limítrofe.

### Disputa da pergunta 3 (01/12, depois da segunda correção)

Ele não respondeu à pergunta 5, por cansaço, e contestou a leitura da pergunta 3. Argumentos: um jogo de 3 mil linhas é pequeno; seis semanas bastam para reescrevê-lo, ainda mais conhecendo o destino e podendo copiar as funções que não mudam; reescrever traz a chance de criar os testes que não existiam e de escrever melhor o que já foi escrito uma vez; num jogo desse tamanho a vantagem de refatorar seria marginal, e a escolha entre as duas é mais preferência do que uma opção objetivamente melhor; se fossem 300 mil linhas, a refatoração pesaria. Reconheceu, como lacuna dele, não ter percebido que a refatoração descrita é mecânica.

Desfecho: o argumento sobre o prazo procede. Com 3 mil linhas e seis semanas, o prazo não é objeção séria à reescrita, e tanto eu quanto o segundo corretor o tratamos como se fosse; essa objeção sai do registro, e a escolha dele fica como defensável. A divergência que tirou o item da conta, porém, estava no terceiro pedido (como saber que não quebrou o que já funcionava), e o argumento não trata dele. Ali as duas leituras continuam de pé: pela letra do critério, ele deu um método, com o quê e quando; pela leitura do segundo corretor, o método protege o código novo e não a igualdade com o jogo antigo, que era o que "o que já funcionava" queria dizer. O item permanece indeterminado: não conta a favor nem contra.

Placar mantido: 2 acertos, 1 erro, 1 indeterminado. Nó em aberto; retomar pela pergunta 5, noutra sessão, com ele descansado.

### Terceira correção da pergunta 3 e fechamento definitivo

Ele contestou a necessidade de uma quinta pergunta: a dúvida estava entre dois corretores, não na resposta, e ele entendia estar sendo penalizado por uma resposta fora do esperado. Em vez da quinta pergunta, o item foi a um terceiro corretor, às cegas, só com o enunciado, os critérios, as duas respostas do teste e as regras escritas da skill (critério só cobra o que o enunciado pede; não há resposta esperada; caminho não previsto vale). A explicação que ele deu depois do retorno, de que o código novo é comparado com o antigo, não foi incluída.

Resultado: nota 2, "na parte baixa da faixa, mas decidida". Os três critérios cumpridos; (a) e (c) com imprecisão. Sobre o (c), o ponto que dividiu os corretores: ele nega a premissa da pergunta e em seguida a responde, e o método que dá (verificação manual de cada parte reconstruída, fixada por teste automatizado) de fato daria o sinal pedido ao longo do trabalho; a falta de comparação com o jogo original pesa como imprecisão, não como ausência do critério.

Com duas correções em 2 e uma em 1, a pergunta 3 conta como acerto.

Placar final da melhor de cinco: 3 acertos (perguntas 1, 3 e 4), 1 erro (pergunta 2). Nível 5 confirmado. A pergunta 5 não foi feita.

O fechamento escrito mais acima volta a valer, com duas correções: a pergunta 1 teve nota 3 do segundo corretor (fica 2 no registro, com a observação); e a objeção do prazo na pergunta 3 foi retirada depois da disputa.

## Pendências


## Critérios (juntados no fechamento)


## A6 Práticas de software · piso 6, testado no nível 5 · melhor de cinco · subtópicos: Git (branches e histórico); depurador; refatoração; achar a origem de um defeito no histórico; testes e build

### Pergunta 1 · nível 5 · subtópico Git: branches

- Checagem do enunciado: (a) a escolha, com o motivo ligado aos fatos, pedido em "qual você escolhe e por quê"; (b) o principal custo da escolha, correto, pedido no segundo item; (c) o que tornaria a forma 1 aceitável, pedido no terceiro item. Essenciais: (a), (b) e (c). Fatos dados: trabalho solo; repositório no GitHub; mudança de duas semanas que deixa o jogo quebrado no meio; correções pequenas a publicar nesse período para quem já joga.
- Critério de conteúdo, aberto. Exemplos, não gabarito: com a forma 2, a main continua funcionando e publicável para as correções, e o trabalho grande fica guardado e versionado; o custo é a branch se afastar da main, com conflitos na hora do merge, que diminuem trazendo a main para a branch de tempos em tempos. A forma 1 deixa a main quebrada e impede publicar correções. A forma 3 deixa duas semanas de trabalho sem histórico e sem cópia fora da máquina. A forma 1 seria aceitável se não houvesse versão publicada para manter, se a mudança fosse pequena, ou se o código novo ficasse desligado por uma opção até estar pronto.
- Erro provável: escolher a forma 2 dizendo que não tem custo; para o terceiro item, "nunca".
- Leitura: (a), (b) e (c) corretos e ligados aos fatos valem 2; com a forma de reduzir o custo (trazer a main para a branch com frequência) ou o risco da forma 3 (trabalho sem cópia), 3; um dos três ausente ou errado, 1; escolha sem motivo ligado aos fatos, 0.

### Pergunta 2 · nível 5 · subtópico depuração de um defeito raro

- Checagem do enunciado: (a) a escolha, com o motivo ligado aos fatos, pedido em "qual você escolhe e por quê"; (b) o principal custo da escolha, correto, pedido no segundo item; (c) o que teria de mudar no jogo para a forma 3 funcionar, pedido no terceiro item. Essenciais: (a), (b) e (c). Fatos dados: o defeito aparece cerca de uma vez a cada dez minutos, sem padrão; carregar um save anterior não o reproduz; a função de colisão roda cerca de 300 vezes por frame; o jogo usa passo de tempo variável.
- Critério de conteúdo, aberto. Exemplos, não gabarito: a forma 1 gera 300 linhas por frame, dezenas de milhares por segundo, difíceis de ler e capazes de mudar o tempo do jogo; a forma 2 para exatamente quando o sintoma aparece, com todo o estado à vista, mas o breakpoint condicional pode deixar o jogo lento, e o momento do sintoma pode ser depois da causa; a forma 3 permite voltar ao frame anterior quantas vezes quiser, mas custa construir a gravação. Para a forma 3: a simulação tem de dar o mesmo resultado para as mesmas entradas, o que pede passo de tempo fixo (ou gravar o tempo de cada frame), entradas gravadas com o número do frame, e semente fixa para os números aleatórios.
- Erro provável: escolher sem usar os fatos (as 300 chamadas por frame, a raridade); para o terceiro item, falar só em "gravar as teclas" sem tocar no passo de tempo variável, que está no enunciado.
- Leitura: (a), (b) e (c) corretos e ligados aos fatos valem 2; com o determinismo tratado por inteiro (tempo, entradas e aleatoriedade) ou a observação de que o sintoma pode aparecer depois da causa, 3; um dos três ausente ou errado, 1; escolha sem motivo ligado aos fatos, 0.

### Pergunta 3 · nível 5 · subtópico refatoração antes de uma mudança grande

- Checagem do enunciado: (a) a escolha, com o motivo ligado aos fatos, pedido em "qual você escolhe e por quê"; (b) o principal custo da escolha, correto, pedido no segundo item; (c) como ele saberia, ao longo do trabalho, que não quebrou o que já funcionava, pedido no terceiro item. Essenciais: (a), (b) e (c). Fatos dados: um arquivo de 3 mil linhas que funciona; nenhum teste automatizado; o estado do jogador em variáveis globais; o modo para dois jogadores mexe em cerca de 40% das funções; prazo de seis semanas.
- Critério de conteúdo, aberto. Exemplos, não gabarito: a forma 1 é a mais rápida no começo, mas duplica código e defeitos e fecha a porta para um terceiro jogador; a forma 2 gasta tempo sem funcionalidade nova visível e arrisca quebrar o que funciona, por não haver testes; a forma 3 joga fora comportamento já ajustado e é a que mais ameaça o prazo. Para saber que nada quebrou: passos pequenos com um commit por passo; rodar o jogo depois de cada um; uma lista fixa de coisas a conferir à mão; alguns testes escritos antes para as funções mais mexidas; comparar o comportamento com uma gravação da versão anterior; usar o histórico para achar o commit que introduziu um defeito.
- Erro provável: dizer que a escolha não tem custo; para o terceiro item, "testando" sem dizer o quê nem quando.
- Leitura: (a), (b) e (c) corretos e ligados aos fatos valem 2; com um método concreto para o terceiro item que não dependa só de jogar e ver, 3; um dos três ausente ou errado, 1; escolha sem motivo ligado aos fatos, 0.

### Pergunta 4 · nível 5 · subtópico achar no histórico a origem de um defeito

- Checagem do enunciado: (a) a escolha, com o motivo ligado aos fatos, pedido em "qual você escolhe e por quê"; (b) o principal custo da escolha, correto, pedido no segundo item; (c) quantos testes a forma 2 precisa com 130 commits no intervalo, pedido no terceiro item. Essenciais: (a), (b) e (c). Fatos dados: há um mês o pulo estava certo; 130 commits no intervalo; cerca de 6 mil linhas alteradas; conferir o pulo numa versão leva uns 3 minutos.
- Referência para (c): cortando o intervalo pela metade a cada teste, 130 commits pedem 7 ou 8 testes (2 elevado a 7 é 128), cerca de 21 a 24 minutos. Aceito de 7 a 8, ou "uns 7".
- Critério de conteúdo, aberto. Exemplos, não gabarito: a forma 2 acha o commit com certeza e em tempo previsível, desde que todos os commits do intervalo compilem e o defeito tenha uma causa só; depois ainda é preciso ler o commit culpado. A forma 3 pode ser a mais rápida se a causa estiver no próprio cálculo do pulo, mas não ajuda se a causa estiver longe (uma constante de gravidade, o passo de tempo). A forma 1 depende de sorte em 6 mil linhas.
- Erro provável: dizer que a forma 2 pede 130 testes, ou 65; escolher sem usar os números.
- Leitura: (a), (b) e (c) corretos e ligados aos fatos valem 2; com o tempo total calculado ou a condição de que cada commit precisa compilar, 3; (c) fora da faixa, ou outro essencial ausente ou errado, 1; escolha sem motivo ligado aos fatos, 0.


## Pergunta 5, preparada e não usada


### Pergunta 5 · nível 5 · subtópico testes automatizados: onde investir pouco tempo

- Checagem do enunciado: (a) a escolha, com o motivo ligado aos fatos, pedido em "qual você escolhe e por quê"; (b) o principal custo da escolha, correto, pedido no segundo item; (c) o que a escolha dele não pega, pedido no terceiro item. Essenciais: (a), (b) e (c). Fatos dados: trabalho solo; 15 mil linhas; três quebras em dois meses, em que mexer num sistema quebrou outro e só se notou dias depois; a última entre inventário e save; cerca de 4 horas por semana para prevenir isso.
- Critério de conteúdo, aberto. Exemplos, não gabarito: a forma 1 não cabe em 4 horas por semana para 15 mil linhas e gasta tempo em código que nunca quebrou; a forma 2 concentra o tempo onde as quebras aconteceram e avisa no commit, em vez de dias depois, mas não vê sistemas sem teste nem defeito de sensação ou de imagem; a forma 3 é barata de montar, mas depende de disciplina, toma tempo a cada versão e só avisa na hora de publicar, não quando a quebra entra.
- Erro provável: dizer que a escolha não tem custo; dizer que a escolha pega tudo.
- Leitura: (a), (b) e (c) corretos e ligados aos fatos valem 2; com a relação entre o momento em que a quebra entra e o momento em que é percebida, ou a conta do que cabe em 4 horas por semana, 3; um dos três ausente ou errado, 1; escolha sem motivo ligado aos fatos, 0.

