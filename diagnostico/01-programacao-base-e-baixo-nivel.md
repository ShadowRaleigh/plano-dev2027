# Diagnóstico: programação base e baixo nível

Regras em `00-como-funciona.md`. Os exemplos de código pressupõem C.

## A1 Programação estruturada · alvo Domínio

- **Lembrar.** Quais são os tipos inteiros de C e o que a linguagem garante sobre o tamanho de cada um?
- **Entender.** Explique a diferença entre passar um valor e passar um ponteiro para uma função, e dê um caso em que cada um é a escolha certa.
- **Aplicar.** Escreva uma função que recebe uma string e devolve quantas palavras ela tem, tratando espaços repetidos e string vazia.
- **Analisar.** Uma função recursiva que percorre um diretório estoura a pilha em algumas máquinas e em outras não. Que hipóteses você levanta e como testa cada uma?
- **Avaliar.** Você precisa ler um arquivo de configuração de texto. Compare ler linha a linha com `fgets`, carregar o arquivo inteiro na memória e usar `fscanf`, e escolha um para um jogo.
- **Criar.** Escreva um programa de linha de comando que lê um arquivo CSV de itens de jogo, valida os campos e imprime um relatório de erros com número de linha.

## A2 Orientação a objetos e composição · alvo Competência

- **Lembrar.** O que são encapsulamento, herança e polimorfismo?
- **Entender.** Explique o que é despacho dinâmico e o que ele custa em tempo de execução.
- **Aplicar.** Dada uma hierarquia `Inimigo` com subclasses `Voador` e `Atirador`, mostre como você representaria um inimigo que voa e atira usando composição.
- **Analisar.** Descreva um problema concreto que você teve com orientação a objetos num jogo seu e separe o que era culpa do paradigma do que era culpa do desenho específico que você fez.

## A3 Estruturas de dados · alvo Domínio

- **Lembrar.** Qual é o custo de inserir, buscar e remover num array dinâmico, numa lista ligada e numa tabela hash?
- **Entender.** Por que um array dinâmico que dobra de capacidade tem custo amortizado constante na inserção?
- **Aplicar.** Implemente uma tabela hash de endereçamento aberto com sondagem linear, com inserir, buscar e remover.
- **Analisar.** Uma lista ligada de 100 mil inimigos é percorrida todo quadro e o jogo está lento, embora o algoritmo seja linear. O que está acontecendo no hardware?
- **Avaliar.** Para guardar entidades que nascem e morrem o tempo todo e são referenciadas por outras, compare ponteiros diretos, índices num array e identificadores com geração. Qual você escolhe e por quê?
- **Criar.** Projete e implemente um contêiner de entidades com remoção em tempo constante, iteração contígua e identificadores estáveis que detectam uso depois da remoção.

## A4 Algoritmos e complexidade · alvo Proficiência

- **Lembrar.** O que significam O(n), O(n log n) e O(n²)? Cite um algoritmo de cada.
- **Entender.** Explique a diferença entre busca em largura e busca em profundidade e que tipo de pergunta cada uma responde melhor.
- **Aplicar.** Dado um mapa em grade com custos diferentes por casa, escreva o algoritmo que acha o caminho mais barato entre dois pontos.
- **Analisar.** Um teste de colisão compara todos os pares de 2 mil objetos por quadro. Quantas comparações são, e que estrutura reduz esse número sem perder colisões?
- **Avaliar.** Para ordenar entidades por profundidade a cada quadro, sabendo que a ordem muda pouco de um quadro para o outro, compare quicksort, insertion sort e radix sort e escolha um.

## A5 Matemática discreta · alvo Noção

- **Lembrar.** O que é uma prova por indução e quais são as duas partes dela?
- **Entender.** Explique a diferença entre permutação e combinação com um exemplo de cartas.
- **Aplicar.** Prove por indução que a soma dos n primeiros números ímpares é n², ou conte quantas mãos de cinco cartas têm exatamente um par.

## A6 Práticas de software · alvo Domínio

- **Lembrar.** O que fazem `git commit`, `git branch`, `git merge` e `git rebase`?
- **Entender.** Explique o que é um ponto de parada condicional e um ponto de observação num depurador, e quando cada um poupa tempo.
- **Aplicar.** Um bug apareceu em algum dos últimos 200 commits. Mostre os comandos para achar o commit culpado.
- **Analisar.** Um programa falha só na versão otimizada e funciona na de depuração. Liste as causas prováveis, da mais para a menos comum, e como confirmar cada uma.
- **Avaliar.** Um arquivo de 3 mil linhas concentra toda a lógica do jogo e funciona. Diga em que condições vale refatorar e em que condições é melhor deixar como está.
- **Criar.** Pegue um projeto antigo seu e monte para ele um build de um comando só, um conjunto mínimo de testes e um histórico de commits que conte o que mudou.

## A7 Sistemas · alvo Proficiência

- **Lembrar.** O que são a pilha e o heap de um processo?
- **Entender.** Explique o que acontece, em termos de registradores e pilha, quando uma função chama outra e quando ela retorna.
- **Aplicar.** Dado o assembly x86-64 gerado para um laço que soma um array, identifique onde está o contador, onde está o acumulador e onde está o acesso à memória.
- **Analisar.** Duas threads incrementam o mesmo contador um milhão de vezes cada e o resultado final é menor que dois milhões. Explique no nível das instruções por que isso acontece.
- **Avaliar.** Compare carregar um arquivo grande com leitura comum e com mapeamento em memória, num jogo, e diga quando cada um vale a pena.

## B1 C · alvo Domínio

- **Lembrar.** Qual é a diferença entre `malloc`, `calloc` e `realloc`?
- **Entender.** Explique a relação entre arrays e ponteiros em C e um caso em que eles não são intercambiáveis.
- **Aplicar.** Escreva uma função que duplica uma lista ligada simples, tratando falha de alocação sem vazar memória.
- **Analisar.** Explique o que é comportamento indefinido, dê três exemplos e diga por que um deles pode "funcionar" numa máquina e quebrar em outra.
- **Avaliar.** Compare três formas de organizar a posse de memória num programa em C: quem aloca libera, arenas por tempo de vida e contagem de referências. Qual você adotaria num jogo?
- **Criar.** Escreva uma pequena biblioteca em C, com cabeçalho e implementação separados, que ofereça um array dinâmico genérico, e um programa de teste que a exercite sem vazamento.

## B1 C++ sem a parte de objetos · alvo Competência

- **Lembrar.** O que são referências, templates e namespaces em C++?
- **Entender.** Explique o que é RAII e por que ele existe.
- **Aplicar.** Reescreva uma função em C que ordena um array de structs usando `std::sort` e uma lambda.
- **Analisar.** Leia um trecho de biblioteca com templates e herança e descreva que memória cada objeto ocupa e quando cada destrutor roda.

## B2 Memória e desempenho · alvo Domínio

- **Lembrar.** O que é uma linha de cache e qual é o tamanho típico dela?
- **Entender.** Explique a diferença entre array de structs e struct de arrays e por que isso muda o desempenho.
- **Aplicar.** Dado um struct de partícula com posição, velocidade, cor e tempo de vida, reorganize os dados para um laço que só atualiza posição e mostre o novo laço.
- **Analisar.** Um profiler mostra que 40% do tempo de um quadro está numa função pequena chamada por ponteiro para cada entidade. Decomponha de onde vem esse custo.
- **Avaliar.** Compare alocador de arena, de pool e o alocador geral do sistema para três usos: dados temporários do quadro, projéteis e texturas carregadas.
- **Criar.** Escreva um alocador de arena e um de pool, use os dois num programa de teste e meça a diferença contra `malloc` com números.

## B3 Concorrência · alvo Competência

- **Lembrar.** O que são mutex, condição de corrida e deadlock?
- **Entender.** Explique por que duas threads escrevendo em variáveis diferentes na mesma linha de cache podem ficar lentas.
- **Aplicar.** Divida a atualização de 100 mil partículas entre quatro threads e diga como garante que nenhuma escreve no dado da outra.
- **Analisar.** Um jogo trava de vez em quando ao carregar um nível em segundo plano. Com duas threads e dois mutexes envolvidos, descreva o cenário que explica o travamento e como prová-lo.
