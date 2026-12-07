# Diagnóstico pela taxonomia de Bloom

Versão de 27/11/2026, revista com os quatro pisos definidos pelo dono do plano. Estas listas servem para estimar em que nível você está em cada nó de `arvore-de-habilidades.md`. Cada nó tem uma escada de perguntas, uma por nível da taxonomia de Bloom revisada, e a escada vai até o alvo do nó.

O modo de aplicar, pontuar e registrar está na skill `diagnostico-e-ensino`, em `.claude/skills/`. Este arquivo é o resumo para quem vai ser testado.

## Os seis níveis

| Nível | O que a pergunta pede | Como costuma ser |
|---|---|---|
| 1. Lembrar | Reconhecer ou citar um fato, termo ou definição | Resposta curta, de memória |
| 2. Entender | Explicar com as próprias palavras, dar exemplo, comparar | Um parágrafo falado |
| 3. Aplicar | Usar o conhecimento num caso concreto e novo | Um cálculo, um trecho de código, um esboço |
| 4. Analisar | Decompor, achar a causa, distinguir o que importa | Diagnosticar um caso dado |
| 5. Avaliar | Julgar entre alternativas e defender a escolha com critério | Uma decisão justificada |
| 6. Criar | Produzir algo novo que funcione | Uma pequena tarefa com entrega |

## Até onde vai a escada de cada nó

| Alvo do nó | Piso (nível a alcançar) | Para que tipo de nó |
|---|---|---|
| Noção | 3, Aplicar | Nichado: vale mais saber que existe |
| Competência | 4, Analisar | Bom saber |
| Proficiência | 5, Avaliar | Tem alguma importância |
| Domínio | 6, Criar | Importante de verdade |

Nenhum nó tem piso abaixo de Aplicar. São 106 nós e 504 perguntas.

## Como é uma sessão

Formato em vigor desde 30/11/2026, proposto pelo dono do plano.

1. Antes de testar um ramo, você diz o que sabe de cada nó. Nos nós em que já sabe estar baixo, ou em que não quer gastar teste, vale a sua autodeclaração: fica registrada como tal, sem pergunta.
2. Cada nó é testado direto no nível que decide: o piso dele, limitado a 5. Nós de piso 5 e 6 são testados no nível 5; de piso 4, no 4; de piso 3, no 3. Num nó de piso 3 ou 4 você pode pedir para ser testado no 5.
3. São até cinco perguntas desse nível, de assuntos diferentes dentro do nó. Três acertos confirmam, três erros negam, e o teste para aí. Cada resposta recebe nota de 0 a 3, e passa quem tira 2 ou 3.
4. Se o nível for negado, o registro diz "abaixo de N" e encerra. Não se mede quanto abaixo, a não ser que você peça.
5. O nível 6 não é testado em conversa. Ele é avaliado nos projetos reais que você trouxer.
6. O enunciado diz o que a resposta precisa conter. As perguntas destes arquivos são o modelo; na sessão você recebe uma variante com outro caso.
7. Vale papel, compilador e documentação de referência. Não vale IA, nem autocompletar com IA, nem resposta pronta.
8. A confiança é 100% por padrão; avise quando for consideravelmente menor. "Não sei" e "nunca vi esse assunto" são respostas válidas. Você pode pedir esclarecimento do enunciado e contestar uma pergunta ou uma nota.
9. Não há correção de uma resposta enquanto houver perguntas do mesmo nó; o retorno vem quando o nó fecha. Uma segunda correção, feita às cegas por outro agente, roda em paralelo, e você é avisado se ela divergir.
10. Os critérios de cada pergunta são gravados num arquivo `.criterios.md` em `sessoes/` antes de a pergunta ser enviada. Não abra esse arquivo nem expanda essas chamadas enquanto o nó estiver aberto.
11. Um nível confirmado só por respostas discursivas fica com a marca "sem evidência prática", que sai quando um projeto seu usar o assunto.
12. Termos técnicos vêm em inglês (stack, heap, cache miss), com o resto em português.

## Como ler o resultado

O diagnóstico em conversa vai até o nível 5; o 6 depende de projeto. Comparado com o piso do nó:

| Situação | Estado no registro | O que fazer |
|---|---|---|
| Nível testado negado | fechado, com "abaixo de N" | Estudar o nó, começando pelas lacunas anotadas |
| Nível 5 confirmado num nó de piso 6 | 5 confirmado, 6 pendente de entrega | Trazer um projeto que use o assunto |
| Nível do piso confirmado | no piso | Conhecimento no alvo; falta o sinal da coluna "Graduou quando" da árvore |

Ao estado podem se juntar marcadores, como "instável no nível 5", "autorrelato" ou "lacuna de conteúdo em recursão".

Limite importante: pergunta mede conhecimento e raciocínio numa conversa, não hábito. A árvore só dá um nó por graduado quando ele aparece em algo que você fez. O diagnóstico diz por onde começar e o que pular.

## Arquivos

| Arquivo | Ramos |
|---|---|
| `01-programacao-base-e-baixo-nivel.md` | A1 a A7, B1 a B3 |
| `02-matematica-e-fisica.md` | C1 a C6 |
| `03-jogos-e-graficos.md` | D1 a D7, F1 a F3, G1 e G2, E1 a E5 |
| `04-engine-e-linguagens.md` | T1 a T11, S1 a S10 |
| `05-design-e-experiencia.md` | I1 a I7, J1 a J4, H4, K, L, M, N |
| `06-producao-negocio-marketing.md` | P, U, Q3, V, H1 a H3, O |
| `registro.md` | O nível e o estado de cada nó |
| `sessoes/` | O registro detalhado de cada sessão, com perguntas, critérios, respostas e notas |
| `calibracao.md` | Confiança declarada contra nota, acumulada |
| `estudo.md` | Registro das sessões de estudo, separado do diagnóstico |

As perguntas foram escritas para este diagnóstico; não vêm de prova de nenhuma das escolas pesquisadas.
