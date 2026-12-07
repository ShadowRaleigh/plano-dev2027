# Rubricas, pontuação e registro

## O que cada nível exige da pergunta e da resposta

Uma pergunta só mede o nível que parece medir se o caso for novo para ele. "Aplicar" num exemplo que ele já viu resolvido é "lembrar", e "analisar" um caso que ele já estudou a fundo também. Confira cada pergunta contra a segunda coluna antes de usá-la.

| Nível | A pergunta precisa | Evidência de que ele passou | Sinal de que não passou |
|---|---|---|---|
| 1 Lembrar | Pedir um fato, termo ou definição | Fato correto, sem consulta | Termo vago, definição circular, confusão com conceito vizinho |
| 2 Entender | Pedir explicação, exemplo próprio ou comparação | Explica com palavras suas e dá um exemplo que não é o do livro | Repete a definição; exemplo decorado; não sabe dizer o que mudaria num caso vizinho |
| 3 Aplicar | Dar um caso concreto e novo com resultado verificável | Chega ao resultado certo pelo procedimento certo, sem roteiro | Procedimento certo com erro que ele não percebe; só resolve se o caso for igual ao conhecido |
| 4 Analisar | Dar um caso com sintoma, com as grandezas que separam as hipóteses (tamanhos, magnitudes, tipos), e pedir causa, partes ou relações | Separa hipóteses, diz o que distingue uma da outra e como verificaria | Dá uma causa só, sem alternativa; lista de fatos sem ligação com o sintoma |
| 5 Avaliar | Dar alternativas reais e pedir, com todas as letras, que ele as compare, diga o que cada uma custa e decida. Se o enunciado pedir só "qual e por quê", pesar alternativas não pode ser critério essencial | Declara os critérios, pesa as alternativas por eles, decide, diz o que mudaria a decisão e levanta pelo menos uma consideração de conteúdo que alguém experiente levantaria | Escolhe por gosto ou autoridade; "depende" sem dizer de quê; formato certo com conteúdo raso |
| 6 Criar | Pedir algo novo, com restrições, que funcione | A entrega passa na verificação do tipo dela (abaixo) | Montagem de peças alheias que ele não sabe explicar; não funciona fora do caso feliz |

Verbos para conferir o nível de uma variante: lembrar (citar, definir, listar); entender (explicar, exemplificar, comparar); aplicar (calcular, implementar, usar em); analisar (diagnosticar, decompor, distinguir, achar a causa); avaliar (escolher, justificar, criticar, priorizar); criar (projetar, construir, escrever do zero).

A hierarquia de Bloom não é estritamente cumulativa na prática, sobretudo nos níveis altos: alguém pode julgar bem entre alternativas num assunto e errar um cálculo dele. Por isso o registro guarda o nível confirmado e as lacunas, e não só um número.

## Escala de 0 a 3

Vale para os níveis 1 a 5. Compare a resposta com os critérios gravados antes de perguntar.

| Nota | Significado | Passa? |
|---|---|---|
| 0 | Não respondeu, respondeu "não sei" ou errou no essencial | não |
| 1 | Falta ou está errado um critério essencial; ou só fechou com apoio; ou não cumpriu o critério gravado da sondagem de transferência | não |
| 2 | Todos os critérios essenciais presentes, com imprecisão ou omissão secundária | sim |
| 3 | Completa, precisa e sem apoio; antecipa uma objeção ou um caso de borda | sim |

Regras de leitura:

- Resposta longa não vale mais do que curta. Conte critérios atendidos, não volume.
- Vocabulário errado com raciocínio certo é 2, com a observação anotada. Vocabulário certo com raciocínio errado é 0 ou 1.
- Pergunta de várias partes: pontue pelos critérios essenciais do conjunto. Se as partes forem independentes e ele acertar umas e errar outras, registre quais e dê 1. A pergunta seguinte vem de outro subtópico, como sempre; a parte que falhou vai para a lacuna.
- Resposta entre 1 e 2 por estar incompleta: use a sondagem de esclarecimento antes de decidir.
- Se depois do esclarecimento ainda houver dúvida real entre 1 e 2, não arredonde: marque o item como "indeterminado", não conte, e faça outra pergunta do mesmo nível. Arredondar sempre para baixo seria um viés, e o melhor de três só protege contra erro ao acaso.
- Código: cada caso de teste é marcado com a letra do critério que verifica. Um critério essencial está cumprido quando todos os testes dele passam. Critérios secundários falhos não reprovam; vão para a lacuna e separam o 2 do 3.

## Verificação da entrega de nível 6

| Tipo de entrega | Ela passa quando |
|---|---|
| Código | Você compila e roda, e ela cumpre o pedido fora do caso feliz; ele explica uma decisão e uma alternativa descartada; ele faz ao vivo uma alteração pequena que você pede |
| Jogo ou protótipo jogável | Roda ou é jogável do começo ao fim; ele explica uma decisão de design e o que observou em quem jogou; ele diz o que mudaria para uma restrição nova que você propõe |
| Texto, documento de design, planilha, simulação | Cumpre o pedido e se sustenta sem ele ao lado; ele defende uma decisão contra uma objeção sua; ele responde a uma modificação hipotética ("e se o jogo fosse para quatro jogadores?") |
| Entrega que depende de outras pessoas (playtest, jogo testado por gente de fora) | Além do acima, ele mostra as anotações, fotos ou gravações do teste. Sem isso, registre como autorrelato |

Em todos os tipos, o que se verifica é que ele fez e entende o que entregou. Ferramenta de IA pode ter ajudado na produção; as três verificações é que mostram se o conhecimento é dele.

## O que vai em cada coluna do registro

**Nível.** O nível confirmado, de 3 a 6, ou "abaixo de N" quando o nível testado foi negado (não se mede quanto abaixo). Em autodeclaração, o que ele disser. Um traço enquanto o nó não foi testado.

**Evidências.** Acertos e erros na melhor de cinco, com os subtópicos, por exemplo "3 de 4 (alocadores, cache, layout)". Registros anteriores a 30/11/2026 seguem o formato antigo, com evidências por nível.

**Estado.** Um só, o principal:

| Estado | Significado |
|---|---|
| não testado | Ainda sem pergunta |
| em aberto, retomar no nível N | Sessão interrompida no meio do nó |
| fechado | Nível confirmado, abaixo do piso |
| 5 confirmado, 6 pendente de entrega | Só para nós de Domínio |
| no piso | Alcançou o nível do alvo. Em nó de Domínio, exige a entrega de nível 6 verificada |

**Marcadores.** Acumulam, separados por ponto e vírgula, na mesma célula do estado:

| Marcador | Quando usar |
|---|---|
| sem evidência prática | O nível foi confirmado só por respostas discursivas, sem código executado, conta conferida ou projeto. Sai quando ele trouxer um projeto real que use o assunto |
| instável no nível N | Só em registros do formato antigo: um acerto e dois erros no nível acima do registrado |
| 1 evidência | Nó de piso 3 fechado com um acerto só |
| autorrelato | Parte da evidência depende de um caso dele que não dá para verificar. Uma entrega de nível 6 só com autorrelato não leva ao estado "no piso" |
| lacuna de conteúdo em X | Ele declarou não conhecer o subtópico X. Em nó de piso 5 ou 6, impede "no piso" |
| baixa confiança do avaliador | Assunto volátil ou mal dominado por quem avaliou |
| por autodeclaração | O nível foi informado por ele, sem pergunta: ou "nunca vi", ou uma estimativa própria para um nó que ele não quis testar. Evidências fica em 0, e a lacuna diz "não medido". Vale para decidir o que estudar; não é medida |
| pré-requisito abaixo de 3 | Testado mesmo assim, a pedido dele; ou não testado por escolha dele |
| medição recente | Refeito menos de uma semana depois de estudar |
| nível N não medido | Os itens do nível N foram anulados por defeito de enunciado ou de critério; não há evidência a favor nem contra |

Exemplo: `fechado; instável no nível 5; lacuna de conteúdo em recursão`.

## Modelos dos arquivos de sessão

São dois arquivos por sessão em `diagnostico/sessoes/`. O de critérios é gravado antes de cada pergunta e só é juntado ao da sessão quando o nó fecha, para que abrir o arquivo da sessão no meio não entregue o gabarito.

`AAAA-MM-DD-ramo.criterios.md`:

```markdown
## <nó> · subtópicos: <3 a 5>

### Pergunta 1 · nível 3 · subtópico <qual>
- Critérios: (a) ...; (b) ...; (c) ... Essenciais: (a) e (b). Erro provável: ...
- Testes (código): "entrada" -> saída [a]; ... [b]; ...
- Sondagem de transferência (se for de fronteira): <pergunta>. Critério: ...
```

`AAAA-MM-DD-ramo.md`:

```markdown
# Sessão de diagnóstico: <ramo>, <data>

Nós previstos: <lista>. Triagem: <autodeclaração por nó>.

## <código e nome do nó> · piso <n>

### Pergunta 1 · nível 3 · subtópico <qual>
- Pergunta: <texto enviado>
- Confiança dele: <0 a 100%>
- Resposta (resumo fiel, com os erros): ...
- Sondagem: <tipo, pergunta e resposta, se houve>
- Nota: <0 a 3, ou indeterminado>. Justificativa: <qual critério foi ou não cumprido; em código, quais testes falharam>
- Ocorrências: <critério revisto, item anulado, disputa, apoio dado, segunda correção>

(ao fechar o nó, cole aqui os critérios e testes do outro arquivo)

Fechamento: nível <n> com <k> evidências (<subtópicos>). Estado e marcadores: <...>. Lacuna principal: <específica>.

## Pendências

<código em lote, entregas de nível 6, nós em aberto>
```

O resumo fiel da resposta é o que permite a ele, ou a outra sessão, discordar de uma nota com base no que foi dito.

## Calibração

`diagnostico/calibracao.md` acumula uma linha por resposta: data, nó, nível, confiança (0 a 100%) e nota. Com umas 30 respostas, agrupe por faixa de confiança (até 50%, de 51 a 79%, 80% ou mais) e compare com a proporção de acertos de cada faixa. Confiança alta com muitos erros é o achado mais importante, porque é o que ele não iria estudar por conta própria; confiança baixa com muitos acertos diz que ele pode avançar mais rápido. Antes de 30 respostas, registre e não interprete.

## Exemplo de critérios

Pergunta (A3, nível 4, subtópico localidade de memória): "Uma lista ligada de 100 mil inimigos é percorrida todo quadro e o jogo está lento, embora o algoritmo seja linear. O que está acontecendo no hardware?"

Critérios: (a) os nós podem estar espalhados na memória; (b) cada passo pode provocar uma falta de cache, e o tempo passa a ser dominado pela espera da memória; (c) diz como confirmaria ou propõe armazenamento contíguo. Essenciais: (a) e (b). Erro provável: culpar só a "indireção de ponteiro" sem falar de cache, ou a complexidade do algoritmo.

Leitura: (a), (b) e (c) vale 3; (a) e (b) vale 2; só "ponteiros são lentos" vale 1; "o algoritmo é O(n²)" vale 0.

Rota não prevista: se ele disser que nós alocados em sequência podem estar contíguos, que por isso a causa não é certa e que mediria faltas de cache antes de concluir, a resposta é melhor do que os critérios previram. Revise o critério (b) para "identifica a falta de cache como hipótese principal e sabe verificá-la", anote a revisão e dê 3.

Esta pergunta é um caso do que conferir no passo 2 da escada: para quem já estudou design orientado a dados, ela é lembrança, não análise. Com ele, troque por um sintoma que ele não tenha estudado.
