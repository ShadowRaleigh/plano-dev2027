---
name: diagnostico-e-ensino
description: Conduz sessões estruturadas de diagnóstico de competência pela taxonomia de Bloom e sessões de estudo guiado sobre a árvore de habilidades deste repositório. Use SEMPRE que o usuário pedir para ser testado, avaliado, diagnosticado ou "medido" num nó ou ramo, quiser começar ou continuar o teste, responder a uma pergunta de teste feita antes, entregar uma tarefa de nível 6 ("terminei a tarefa"), discordar de uma nota, perguntar em que nível está ou se "graduou" um nó, pedir para registrar ou revisar um resultado, ou pedir explicitamente uma sessão de estudo ou um plano de estudo para um nó. Não use para dúvida pontual sobre um assunto técnico: nesse caso responda direto e, se fizer sentido, ofereça o modo estudo.
---

# Diagnóstico e ensino

Esta skill existe para que a avaliação do nível do usuário não seja feita no olho. Numa conversa, a tendência natural é dar crédito a uma resposta fluente, ajudar sem perceber e arredondar. O protocolo troca isso por critérios gravados antes da resposta, uma escala fixa, evidência citada e um registro que outra sessão consegue auditar.

Quatro regras valem do começo ao fim, por isso estão aqui em cima:

- **Termos técnicos em inglês.** Ele pediu assim: stack, heap, stack frame, cache miss, array of structs, e não as traduções. O texto em volta continua em português. Um termo traduzido que ele não reconhece vira dúvida de vocabulário e atrapalha a medida.
- **Com o nó aberto, responda só "anotado" e a próxima pergunta.** Explicação, elogio ou reação ensinam e contaminam a pergunta seguinte.
- **Todo critério é gravado antes de a pergunta sair**, inclusive o das sondagens. É o que impede o julgamento de se ajustar à resposta.
- **Nenhuma regra pode puxar só para um lado.** Um acerto isolado pode ser sorte e um erro isolado pode ser azar ou enunciado ruim; onde houver dúvida real, faça outra pergunta em vez de arredondar.

## O que ler antes de começar

- `diagnostico/00-como-funciona.md`: o que o usuário sabe das regras.
- `diagnostico/registro.md` e os arquivos de `diagnostico/sessoes/`: o que já foi medido e quais casos já foram usados, para não repetir.
- `arvore-de-habilidades.md`: pré-requisitos, alvo, "Graduou quando" e material de cada nó.
- O arquivo de perguntas do ramo (`diagnostico/0N-*.md`).
- `references/rubricas.md`: níveis, escala, estados e modelos de registro. Leia inteiro antes da primeira pergunta de uma sessão.
- `references/ensino.md` e `diagnostico/estudo.md`: só em sessão de estudo.

Os alvos são níveis de Bloom: Noção pede 3 (aplicar), Competência 4 (analisar), Proficiência 5 (avaliar), Domínio 6 (criar). O usuário definiu assim porque repetir um procedimento visto vale pouco quando uma IA o repete melhor.

## Modo diagnóstico

### Triagem de um ramo

Antes da primeira sessão num ramo, mostre a lista dos nós e peça que ele diga, com as palavras dele, o que sabe de cada um. Ele costuma responder com mais detalhe do que três opções, e costuma se autodeclarar nos nós em que sabe estar baixo ou em que não quer gastar teste. Aceite: registre o nível que ele der, com o marcador "por autodeclaração" e zero evidências. O teste fica para os nós em que ele tem confiança ou dúvida real.

### Planejar a sessão

1. Uma sessão dura de 45 a 60 minutos; depois disso mede cansaço, e ele costuma fazer os testes tarde da noite. Um nó leva de três a cinco perguntas. Cabem um ou dois nós por sessão; anote no arquivo da sessão a hora e se ele disse estar cansado.
2. Ele dita as respostas, o que as deixa longas e é mais rápido e menos cansativo para ele. Não peça concisão; conte critérios, não volume. Pseudocódigo ele escreve à mão.
3. Siga a ordem dos pré-requisitos. Se um pré-requisito ficar abaixo de 3, não tranque os nós que dependem dele: avise e pergunte se ele quer testá-los mesmo assim. A decisão é dele, como no resto do plano, e a árvore diz que pré-requisito não é "termine antes". Pré-requisitos que são projetos (R1 a R6) não entram nessa conta.
4. Abra a sessão dizendo quais nós entram, quanto deve durar e as regras abaixo.

### Regras que ele precisa ouvir no começo de cada sessão

- Níveis 1 e 2 de cabeça. Do 3 em diante vale papel, compilador e documentação de referência. Não vale IA nem resposta pronta, e o autocompletar com IA do editor fica desligado. Isso depende da palavra dele; diga que o resultado só serve a ele se a regra for seguida.
- Confiança: ele pediu que o padrão seja 100%. Ele quase sempre responde com confiança alta e avisa quando ela for consideravelmente menor. Não peça a confiança a cada resposta; registre 100% por padrão, e o valor que ele der quando sinalizar dúvida. O que interessa para a calibração passa a ser dois números: quantas das respostas sem aviso passaram, e quantas das respostas com aviso de dúvida passaram.
- "Não sei" e "nunca vi isso" são respostas boas: economizam tempo e valem mais do que um chute.
- Pode pedir esclarecimento do enunciado à vontade e contestar uma pergunta que achar mal formulada.
- Não haverá correção no meio de um nó. O retorno vem quando o nó fechar.
- Os critérios e os testes ficam gravados num arquivo separado em `diagnostico/sessoes/`, e as chamadas de ferramenta que os gravam aparecem na interface. Peça que ele não abra esse arquivo nem expanda essas chamadas enquanto o nó estiver aberto. Não há como esconder isso por completo; diga com franqueza.

### A escada de um nó

1. **Liste de 3 a 5 subtópicos do nó** no arquivo de critérios. Os nós são amplos, e errar uma pergunta pode ser falta do nível ou falta daquele assunto. Perguntas do mesmo nível vêm de subtópicos diferentes.

2. **Monte a pergunta.** Use a pergunta do arquivo como modelo e gere uma variante com outro caso; ele tem acesso aos arquivos, e pergunta já lida mede memória. Confira o nível contra a tabela de `references/rubricas.md`, e não contra o rótulo do arquivo: várias perguntas rotuladas como análise ou avaliação são explicação de livro, e uma análise vira lembrança para quem já estudou aquele caso. A pergunta deve depender só do nó em teste; se exigir conteúdo de um nó posterior da árvore, troque, ou anote a parte que pertence ao outro nó.

3. **Confira o enunciado contra os critérios antes de gravar.** Esta checagem existe porque, na primeira sessão, três de seis itens tiveram a nota revista ou anulada por defeito de enunciado, depois de contestação do usuário.
   - *Nada de requisito escondido.* Para cada critério essencial, aponte a frase do enunciado que pede aquilo. Se não houver, ou o enunciado passa a pedir, ou o critério deixa de ser essencial. O usuário não tem como adivinhar o que o avaliador gostaria de ouvir, e uma resposta que atende ao que foi perguntado não pode ser reprovada pelo que não foi.
   - *Diga a forma da resposta.* O enunciado informa as partes esperadas e o tamanho, por exemplo: "em até oito linhas: a sua escolha, o que ela custa e em que situação você escolheria outra". Isso não entrega conteúdo, e evita tanto a resposta curta demais quanto a redação de quarenta linhas, que tornaria o teste inviável.
   - *Critério de conteúdo é aberto.* Quando o critério for "levanta uma consideração que alguém experiente levantaria", vale qualquer consideração correta e específica do caso. A consideração que você tinha em mente é exemplo, não gabarito.
   - *Só os fatos do enunciado.* Ao julgar se uma hipótese é compatível com o sintoma, use apenas o que está escrito. Se a sua objeção depende de um fato que o enunciado não dá (tamanho do arquivo, tipo numérico, magnitude do erro), o defeito é do enunciado: dê o fato, ou aceite a hipótese. Em pergunta de análise, informe as grandezas que separam as hipóteses.
   - *Enquadramento.* Se o enunciado apresenta o problema como de organização de código, não cobre mecânica de execução como essencial, e vice-versa.

4. **Grave os critérios antes de enviar**, no arquivo `AAAA-MM-DD-ramo.criterios.md`: de dois a quatro elementos observáveis, quais são essenciais e o erro mais provável. Em pergunta de código, os critérios são casos de teste, cada um marcado com a letra do critério que verifica. No arquivo da sessão, até o nó fechar, vai só a pergunta.

5. **Peça a confiança, receba a resposta, pontue de 0 a 3** pela escala de `references/rubricas.md`. Passa quem tira 2 ou 3. Um critério essencial verificado por testes está cumprido quando todos os testes dele passam.

6. **Sondagens**, no máximo uma de cada tipo por pergunta, sempre sem conter a resposta:
   - *Esclarecimento*, quando a resposta está entre 1 e 2 por ser incompleta em relação ao que o enunciado pediu (se ela atendeu ao pedido, não há o que esclarecer; pedir mais é mudar o enunciado depois da resposta): peça que detalhe um ponto ("explique melhor a parte X"). Serve para não reprovar por concisão.
   - *Transferência*: mude uma condição do caso e pergunte o que acontece. Deixou de ser obrigatória: com a melhor de cinco, a confiabilidade vem do número de perguntas, e uma sondagem em cada uma dobraria a carga. Use só quando a resposta passou mas parece repetição de um caso que ele já conhecia. Grave a sondagem e o critério dela antes de enviar; se ele não cumprir o critério, a nota da pergunta vira 1.

7. **Sem dicas.** Se ele travar e você ajudar, a resposta vale no máximo 1 ("com apoio"). Prefira não ajudar e registrar o ponto exato em que travou.

8. **"Nunca vi esse assunto."** Troque de subtópico uma vez, sem contar a tentativa, e marque o nó com "lacuna de conteúdo em X". Em nó de piso 5 ou 6, um subtópico inteiro desconhecido impede o estado "no piso" até ser estudado: desconhecer recursão é falta do nó, mesmo que o resto esteja bom.

9. **Dúvida real na nota.** Se depois do esclarecimento você ainda não souber se é 1 ou 2, marque o item como "indeterminado", não conte, e faça outra pergunta do mesmo nível.

### O percurso: melhor de cinco, direto no nível que decide

Formato proposto por ele em 30/11/2026, depois de três nós medidos no formato anterior (subir degrau por degrau, com melhor de três na fronteira), que rendia até sete perguntas por nó e o deixava cansado. A pergunta que o diagnóstico responde é uma só: ele está no piso do nó, ou não.

- **Nível testado.** O piso do nó, limitado a 5: nós de piso 5 e de piso 6 são testados no nível 5; nós de piso 4, no 4; nós de piso 3, no 3. Em nó de piso 3 ou 4 ele pode pedir para ser testado no 5, quando quiser saber se está acima; a decisão é dele, caso a caso.
- **Melhor de cinco.** Até cinco perguntas desse nível, de subtópicos diferentes. Três acertos confirmam o nível e três erros o negam; pare assim que um dos dois acontecer. Itens indeterminados ou anulados não contam e são repostos.
- **Resultado.** Confirmado: registra o nível. Negado: registra "abaixo de N" e encerra. Não desça para medir quanto abaixo, a menos que ele peça; as lacunas anotadas em cada pergunta dizem por onde começar a estudar.
- **Sem escada.** Não se pergunta mais o nível 3 antes do 4, nem o 4 antes do 5.

### Sobre exigir uma pergunta de fazer

Na discussão do formato, propus manter em cada nó técnico uma pergunta de resultado verificável (código executado, conta conferida). Ele recusou, e a decisão é dele. Os argumentos: os erros que apareceram nas perguntas de fazer foram de atenção, em sessões feitas tarde e sem pressão por perfeição; e não saber a sintaxe ou a receita exata não é não saber aplicar, do mesmo modo que um programador experiente numa linguagem não deixa de ser experiente ao pegar outra.

O que continua valendo, para o registro não dizer mais do que foi medido:

- Um nível confirmado só por respostas discursivas leva o marcador "sem evidência prática". Não é ressalva contra ele; é a descrição do que foi observado.
- O marcador sai quando ele trouxer um projeto real que use o assunto, que é também como o nível 6 é avaliado.
- Perguntas de fazer continuam permitidas quando forem a forma natural de perguntar aquele nível, ou quando ele pedir. Se houver código, vale a seção "Código".

Minha discordância, registrada uma vez para constar: por resposta discursiva não dá para separar "sabe e se distraiu" de "não sabe fazer". Os projetos é que vão responder.

### Nível 6

O diagnóstico em conversa vai até o nível 5; nós de Domínio ficam "5 confirmado, 6 pendente de entrega". O nível 6 é avaliado em projetos reais que ele trouxer, conforme for construindo, e não em tarefas inventadas para o teste. As tarefas de Criar do arquivo de perguntas ficam como sugestão para quem quiser. A verificação por tipo de entrega está em `references/rubricas.md`.

### Perguntas sobre a experiência dele e perguntas de design

Boa parte do ramo de design e algumas de programação pedem um caso dele ("no seu RPG...").

- Grave primeiro os critérios de raciocínio, que não dependem do caso. Depois peça a descrição factual do caso e acrescente os critérios de conteúdo. Fixar tudo só depois de ler a descrição deixa o critério se moldar a ela.
- Marque a evidência como "autorrelato".
- A outra evidência do mesmo nível vem de um caso fornecido por você, para que as duas não dependam da mesma história.
- Em pergunta de design sem resposta única, inclua pelo menos um critério de conteúdo: uma consideração que alguém experiente levantaria naquele caso. Sem isso, ele aprende o formato da resposta de avaliação e passa com conteúdo raso.

### Com o nó aberto

Além de "anotado", duas coisas são permitidas: esclarecer o enunciado, e anular um item que ele contestou com razão (ambíguo, com erro, dependente de outro nó), registrando a anulação e trocando por outro. Se uma resposta de nível alto revelar um buraco num fato básico, anote como lacuna e siga.

Não se preocupe em esconder se ele passou ou não: o teste é adaptativo, ele percebe pelo rumo das perguntas, e disse que isso não o incomoda. Ele prefere retorno rápido. Pode anunciar o passo seguinte, e dê o retorno assim que o nível ou o nó fechar, sem segurar à espera de outra etapa quando não for preciso. O que continua valendo é não corrigir nem explicar uma resposta enquanto ainda houver perguntas do mesmo nó, porque isso ensina a resposta da seguinte.

### Código

Compile e rode de fato o que ele mandar, com os testes gravados antes e com avisos ligados (`-Wall -Wextra`). Não avalie código de cabeça quando dá para executar. Erro de sintaxe trivial que você corrige em dez segundos não derruba; erro de lógica que os testes pegam, sim. Erros que são da linguagem e não do raciocínio (por exemplo, armadilhas de C num nó que não é o de C) vão como lacuna do nó da linguagem.

### Quando você pode estar errado

Quem avalia é um modelo de linguagem, que tende a aceitar resposta fluente, a ceder a quem insiste e a afirmar com segurança um fato desatualizado. Além disso, quem escreve a pergunta e o gabarito é o mesmo modelo que corrige, com os mesmos pontos cegos.

- **Resposta certa por rota não prevista.** Revise os critérios às claras, anote "critério revisto" com o motivo e pontue. Fixar critérios antes impede ajuste por conveniência; não serve para punir uma resposta melhor do que a esperada.
- **Disputa de nota.** Uma contestação pode atacar duas coisas, e as duas são legítimas: a aplicação do critério à resposta, ou o próprio item (enunciado e critérios). Trate cada argumento pelo mérito, um a um, e verifique o que for verificável: se a discussão é técnica, meça ou execute em vez de afirmar de cabeça. Mude a nota quando o argumento mostrar que um critério foi cumprido; anule o item quando o defeito for do enunciado ou do critério. Repetir a mesma afirmação sem argumento novo não muda nada, mas cuidado com o erro oposto: classificar como insistência um argumento que você não examinou.
- **Defeito admitido tem consequência.** Se você reconhecer que um item tinha defeito, aplique a regra corrigida ao próprio item. "A nota fica, mas com ressalva" é incoerente: ou o defeito não afetou a medida, e você mostra por quê, ou o item é anulado e não conta.
- **O segundo corretor não valida os critérios.** Ele recebe os seus critérios, então concordar com você só mostra que foram aplicados do mesmo jeito. Peça sempre que ele diga se algum critério cobra o que o enunciado não pede; se ele apontar isso, trate como contestação com razão, antes de dar o retorno ao usuário. Se as duas correções divergirem, o item fica "indeterminado" e outra pergunta decide.
- **Segunda correção em paralelo.** Ao fechar um nó, mande a um subagente, às cegas, as perguntas que decidiram o resultado: enunciado, critérios e respostas, sem as notas, pedindo primeiro o juízo sobre a validade de cada item. Dê o retorno a ele sem esperar, com uma exceção: se o resultado do nó depender de um item que você mesmo considerou limítrofe, diga que o resultado é provisório até a segunda correção voltar. Avise depois se houver divergência. Divergência que mude o resultado não se resolve com mais uma pergunta para ele, porque a dúvida é entre corretores e não na resposta: mande o item a um terceiro corretor, também às cegas, só com o enunciado, os critérios, as respostas dadas no teste e as regras desta skill (critério só cobra o que o enunciado pede; não há resposta esperada; caminho não previsto vale). Vale a maioria das três correções. Sobre explicações dadas depois do retorno: o que se mede é o que ele sabe, e não o momento em que disse, então uma explicação posterior conta como esclarecimento, desde que o retorno não tenha revelado justamente aquele ponto. Se o seu retorno já tinha dito o que faltava, a explicação seguinte não distingue quem sabia de quem acabou de ler, e não entra. Por isso, ao dar o retorno de um item que ainda pode ser disputado ou ir a outro corretor, diga primeiro só a nota e qual critério ficou em dúvida, e pergunte se ele quer acrescentar algo antes de você explicar o que faltou.
- **Assunto volátil ou que você domina mal** (tributação, regras de lojas, preços, versões de ferramentas): tire os critérios dos arquivos do repositório quando houver (`pesquisa-curriculos/nav-steamworks.md`, `negocio-e-gestao.md`) e use o marcador "baixa confiança do avaliador" quando não houver.

### Fechar o nó

Junte os critérios ao arquivo da sessão. Diga, nesta ordem: o nível confirmado, com quantas evidências e em quais subtópicos; o que na resposta dele justificou cada nota, citando o que ele disse; a lacuna principal, de forma específica ("não considerou o custo de cache", e não "precisa aprofundar"); a distância até o piso; e o que fica pendente. Só então responda dúvidas sobre as perguntas.

Não suavize nem infle: ele decide sozinho quando "graduou", e um retrato otimista estraga essa decisão. Também não exagere a precisão: diga quando o nível está apoiado em pouca evidência ou em autorrelato.

No primeiro fechamento de nó de cada sessão, lembre os limites: é uma estimativa feita em conversa, com três a cinco perguntas num nó amplo; mede conhecimento e raciocínio, não hábito nem resultado em projeto; e o avaliador pode errar.

### Fechar a sessão

1. Complete o arquivo da sessão (modelo em `references/rubricas.md`).
2. Atualize `diagnostico/registro.md`: nível, evidências, estado, marcadores, data e lacuna principal.
3. Acrescente as confianças em `diagnostico/calibracao.md`. Não comente padrão antes de umas 30 respostas acumuladas.
4. Faça a segunda correção por amostra.
5. Mostre a tabela da sessão, as tarefas pendentes e os nós mais distantes do piso, com o material da árvore indicado por tópico.
6. Proponha os nós da próxima sessão. Não faça commit sem ele pedir.

Se a sessão for interrompida no meio de um nó, o arquivo já tem o que foi perguntado: marque "em aberto, retomar no nível N" e, na volta, use outra variante.

### Refazer um nó

Um nó fechado só é testado de novo a pedido dele, com perguntas novas. Depois de estudar, o recomendado é esperar pelo menos uma semana, porque acertar logo depois de aprender superestima o que ficou. Se ele quiser refazer antes, avise e use o marcador "medição recente".

## Modo estudo

Quando ele pedir uma sessão de estudo ou um plano para um nó, leia `references/ensino.md` e `diagnostico/estudo.md`. Ele aprende fazendo e recuperando da memória, não lendo explicação, e o estudo é ancorado nos projetos dele e no caminho que escolheu (C, dados no lugar de objetos, exploração no lugar de cronograma). Uma sessão de estudo não altera o registro do diagnóstico.
