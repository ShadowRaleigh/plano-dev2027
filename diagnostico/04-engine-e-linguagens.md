# Diagnóstico: engine própria e linguagens próprias

Regras em `00-como-funciona.md`. Vários nós de engine têm um par no arquivo de programação de jogos (T1 com D1, T4 com C6 e D3). Aqui as perguntas olham para o desenho da engine, não para o uso num jogo só.

## T1 Game loop e tempo · alvo Domínio

- **Lembrar.** O que uma engine oferece no loop que um jogo isolado não precisa?
- **Entender.** Explique por que a engine separa o tempo real do tempo de jogo.
- **Aplicar.** Defina a interface entre engine e jogo: que funções o jogo fornece e em que ordem a engine as chama num quadro.
- **Analisar.** Um jogo feito na sua engine dessincroniza áudio e imagem depois de pausar e voltar. Que relógios estão envolvidos e qual deles está errado?
- **Avaliar.** Compare a engine ser dona do loop e chamar o jogo com o jogo ser dono do loop e chamar a engine como biblioteca. Qual serve melhor a um estúdio pequeno?
- **Criar.** Implemente a camada de plataforma e tempo de uma engine: janela, loop com passo fixo, relógios separados e recarga do código do jogo sem fechar a janela.

## T2 Modelo de objetos · alvo Domínio

- **Lembrar.** O que são arquétipos e conjuntos esparsos num ECS?
- **Entender.** Explique a diferença de custo entre adicionar um componente a uma entidade num ECS de arquétipos e num de conjuntos esparsos.
- **Aplicar.** Mostre como a sua engine representaria uma relação de pai e filho entre entidades sem ponteiros.
- **Analisar.** Num ECS, um sistema cria e destrói entidades enquanto outro as percorre, e aparecem falhas raras. Decomponha o problema e a solução usual.
- **Avaliar.** Para os jogos que você quer fazer, defenda uma escolha entre ECS completo, arrays por tipo de entidade escritos à mão e "uma struct grande com tudo". Diga o que faria você mudar de ideia.
- **Criar.** Escreva o núcleo do modelo de objetos da sua engine, com criação, destruição, consulta e identificadores com geração, e um teste de carga que meça a iteração.

## T3 Renderização 2D · alvo Domínio

- **Lembrar.** O que é agrupar sprites em lotes?
- **Entender.** Explique por que a ordem de desenho e o agrupamento por textura entram em conflito quando há transparência.
- **Aplicar.** Descreva a estrutura de um comando de desenho na sua engine e como a lista de comandos é ordenada antes de ir para a GPU.
- **Analisar.** Um jogo desenha 20 mil sprites e passa de 500 chamadas de desenho. Como você descobre por que os lotes estão sendo quebrados?
- **Avaliar.** Para desenhar texto, compare atlas de bitmap pré-gerado, rasterização sob demanda e campos de distância. Qual você escolhe para um jogo em pixel art e qual para um jogo com muito texto em várias línguas?
- **Criar.** Implemente um renderizador 2D com lotes, camadas, câmera e texto, e use-o para um renderizador que converta uma imagem em caracteres ASCII.

## T3 Renderização 3D · alvo Proficiência

- **Lembrar.** O que é renderização direta e o que é renderização adiada?
- **Entender.** Explique o que é um material do ponto de vista da engine.
- **Aplicar.** Liste as passadas de um quadro 3D simples com sombras e um pós-efeito, na ordem.
- **Analisar.** Uma cena com cem luzes pequenas fica lenta na renderização direta. Onde está o custo e que duas abordagens o reduzem?
- **Avaliar.** Para o primeiro jogo 3D na sua engine, compare começar com renderização direta simples e adotar de saída uma arquitetura adiada ou agrupada. Qual você escolhe e o que deixa para depois?

## T4 Física e colisão · alvo Competência

- **Lembrar.** O que significa a física rodar em passo fixo separado do desenho?
- **Entender.** Explique o que a engine precisa expor de uma biblioteca de física para o código de jogo e o que deve esconder.
- **Aplicar.** Desenhe a camada entre a sua engine e uma biblioteca de física: como as posições vão e voltam a cada passo.
- **Analisar.** Depois de integrar a biblioteca, os objetos aparecem um quadro atrasados em relação à física. Onde está o descompasso?

## T5 Áudio · alvo Competência

- **Lembrar.** O que são taxa de amostragem e tamanho de buffer num sistema de áudio?
- **Entender.** Explique por que o áudio costuma rodar numa thread própria e o que não se pode fazer dentro do callback.
- **Aplicar.** Escreva a função que mistura várias fontes num buffer de saída com volume por fonte.
- **Analisar.** O jogo dá estalos no som quando carrega um nível. O que está acontecendo e como se resolve?

## T6 Input · alvo Domínio

- **Lembrar.** Qual é a diferença entre código de tecla física e caractere digitado?
- **Entender.** Explique por que o jogo deve consultar ações e não teclas.
- **Aplicar.** Defina as estruturas de dados de um sistema de ações que aceita teclado, mouse e controle e permite remapear.
- **Analisar.** Num controle, o personagem anda sozinho devagar. Qual é a causa e onde, na engine, a correção deve morar?
- **Avaliar.** Compare a engine entregar entrada por consulta de estado, por eventos e por um buffer de ações com carimbo de tempo. Qual você exporia ao jogo e por quê?
- **Criar.** Implemente o sistema de entrada da engine com ações, contextos (jogo, menu), remapeamento salvo em arquivo e gravação e reprodução de uma sessão.

## T7 Recursos e serialização · alvo Domínio

- **Lembrar.** O que é um identificador de recurso e para que serve a contagem de referências?
- **Entender.** Explique por que a engine carrega recursos de forma assíncrona e o que o jogo vê enquanto o recurso não chegou.
- **Aplicar.** Defina um formato binário versionado para um nível e a função que lê versões antigas.
- **Analisar.** Depois de horas de jogo, a memória cresce sem parar, embora todo nível descarregue seus recursos. Como você acha o que ficou preso?
- **Avaliar.** Compare serializar por reflexão gerada automaticamente, por funções escritas à mão e por despejo de memória com ponteiros relativos. Qual combina com uma engine em C orientada a dados?
- **Criar.** Implemente um gerenciador de recursos com carga assíncrona, recarga a quente quando o arquivo muda e um formato de save versionado.

## T8 Scripting embutido · alvo Domínio

- **Lembrar.** O que significa embutir uma linguagem de script numa engine?
- **Entender.** Explique o que é a fronteira entre script e código nativo e por que cruzá-la muitas vezes por quadro custa caro.
- **Aplicar.** Mostre como uma função em C da engine seria exposta a um script e como o script devolveria um valor.
- **Analisar.** Um jogo com lógica em script tem engasgos periódicos de alguns milissegundos. Qual é o suspeito principal e como confirmar?
- **Avaliar.** Para a sua engine, compare embutir uma linguagem existente, escrever a sua interpretada e não ter script, só código nativo recarregável. O que cada opção custa e o que entrega?
- **Criar.** Embuta um interpretador na engine, exponha entidades e entrada a ele e recarregue um script com o jogo rodando sem perder o estado.

## T9 Rede · alvo Noção

- **Lembrar.** O que é replicação de estado?
- **Entender.** Explique por que decidir tarde demais que um jogo será multiplayer costuma obrigar a reescrever a simulação.
- **Aplicar.** Na arquitetura de uma engine sua ou de uma que você conheça, marque que dados teriam de ser replicados e onde a simulação teria de ser autoritativa.

## T10 Ferramentas e editor · alvo Domínio

- **Lembrar.** O que é um editor embutido no jogo e o que é um editor separado?
- **Entender.** Explique por que desfazer e refazer precisa ser pensado desde o início de uma ferramenta.
- **Aplicar.** Descreva as estruturas de dados de um sistema de desfazer para um editor de tiles.
- **Analisar.** A equipe evita o editor de níveis e edita os arquivos à mão. O que isso diz sobre a ferramenta e como você descobre o que está errado?
- **Avaliar.** Compare construir o editor com interface de modo imediato dentro do jogo, com um kit de interface nativo separado e como extensão de um editor de terceiros. Qual escolhe para um estúdio de uma a três pessoas?
- **Criar.** Faça um editor de níveis para a sua engine, com salvar, carregar, desfazer e teste do nível sem sair do editor, e use-o para montar um nível de verdade.

## T11 Memória, multithreading, jobs · alvo Proficiência

- **Lembrar.** O que é um sistema de jobs?
- **Entender.** Explique por que engines usam alocadores por quadro e por nível em vez de alocação geral.
- **Aplicar.** Divida a atualização de um quadro em jobs, indicando quais podem rodar em paralelo e quais dependem de outros.
- **Analisar.** Com oito núcleos, o quadro ficou só 1,5 vez mais rápido do que com um. Que fatores limitam o ganho e como medi-los?
- **Avaliar.** Compare um sistema de jobs geral com paralelizar à mão dois ou três laços pesados. Para o tamanho dos seus jogos, qual compensa o custo?

## S1 Conceitos de linguagens · alvo Domínio

- **Lembrar.** Qual é a diferença entre tipagem estática e dinâmica, e entre forte e fraca?
- **Entender.** Explique escopo léxico e escopo dinâmico com um exemplo em que os dois dão resultados diferentes.
- **Aplicar.** Escreva o mesmo pequeno programa (somar os quadrados dos pares de uma lista) em estilo imperativo e em estilo funcional.
- **Analisar.** Pegue um recurso de linguagem que o incomoda, como herança, exceções ou valores nulos, e decomponha que problema ele tentava resolver e que problemas criou.
- **Avaliar.** Para uma linguagem de uso diário em jogos, defenda escolhas sobre gerência de memória, tratamento de erros e genéricos, dizendo o que cada escolha custa.
- **Criar.** Escreva a especificação de duas páginas da linguagem que você quer: objetivos, o que fica de fora, exemplos de código e as três decisões mais discutíveis.

## S2 Linguagens formais · alvo Competência

- **Lembrar.** O que são uma linguagem regular e uma linguagem livre de contexto?
- **Entender.** Explique por que expressões regulares não conseguem verificar parênteses balanceados.
- **Aplicar.** Escreva a gramática de expressões aritméticas com soma, multiplicação, parênteses e a precedência correta.
- **Analisar.** Dada uma gramática com `if` e `else` opcional, mostre a ambiguidade e duas formas de resolvê-la.

## S3 Análise léxica e sintática · alvo Domínio

- **Lembrar.** O que fazem o lexer e o parser?
- **Entender.** Explique a diferença entre análise descendente e ascendente e o que é recursão à esquerda.
- **Aplicar.** Escreva um parser descendente recursivo para expressões com precedência e associatividade, produzindo uma árvore.
- **Analisar.** O seu parser, depois do primeiro erro de sintaxe, despeja cinquenta erros falsos. O que falta nele?
- **Avaliar.** Compare escrever o parser à mão com usar um gerador. Qual você escolhe para uma linguagem que vai evoluir por anos e precisa de boas mensagens de erro?
- **Criar.** Escreva o lexer e o parser de uma linguagem pequena com funções, variáveis, `if` e laços, com erros que apontam linha e coluna e recuperação que permite relatar mais de um erro.

## S4 Semântica e tipos · alvo Proficiência

- **Lembrar.** O que é uma tabela de símbolos?
- **Entender.** Explique a diferença entre verificação e inferência de tipos.
- **Aplicar.** Descreva a passada que resolve nomes numa linguagem com escopo de bloco e funções aninhadas.
- **Analisar.** Numa linguagem com conversão implícita entre inteiro e ponto flutuante, um programa correto dá resultado errado. Mostre como a regra de conversão causa isso.
- **Avaliar.** Compare tipagem estática com inferência local, tipagem estática toda anotada e tipagem gradual. Qual você escolhe para a linguagem transpilada e qual para a interpretada?

## S5 Interpretadores · alvo Domínio

- **Lembrar.** Qual é a diferença entre um interpretador de árvore e uma máquina virtual de bytecode?
- **Entender.** Explique o que é um fechamento (closure) e o que o interpretador precisa guardar para ele funcionar.
- **Aplicar.** Defina o conjunto de instruções de uma máquina de pilha suficiente para expressões, variáveis locais e desvios, e mostre o bytecode de um laço `while`.
- **Analisar.** O seu interpretador de bytecode é dez vezes mais lento que outro para o mesmo programa. Onde você procura: despacho, representação de valores, alocação ou busca de variáveis?
- **Avaliar.** Compare máquina de pilha com máquina de registradores para uma linguagem de script embutida em jogo.
- **Criar.** Termine um interpretador de bytecode em C para uma linguagem com funções, fechamentos e estruturas de dados, com um conjunto de testes.

## S6 Transpilação para C · alvo Proficiência

- **Lembrar.** O que é transpilar?
- **Entender.** Explique que partes de um compilador a transpilação para C dispensa e que partes continuam necessárias.
- **Aplicar.** Mostre o C que você geraria para uma função da sua linguagem que devolve dois valores.
- **Analisar.** Um erro no programa do usuário aparece como erro do compilador C numa linha do arquivo gerado. Como você faz a mensagem apontar para o código original?
- **Avaliar.** Compare gerar C, gerar C++ e usar um backend como o LLVM. O que cada alvo dá e tira em desempenho, depuração e tempo de compilação?

## S6 Código de máquina · alvo Noção

- **Lembrar.** O que é uma representação intermediária?
- **Entender.** Explique o que é alocação de registradores e por que ela é um problema difícil.
- **Aplicar.** Traduza à mão `a = b + c * 2` para código de três endereços e depois para o assembly de uma arquitetura que você conheça.

## S7 Otimização · alvo Noção

- **Lembrar.** Cite três otimizações clássicas de compilador.
- **Entender.** Explique por que uma otimização só pode ser aplicada se preservar o comportamento observável e dê um caso em que isso a impede.
- **Aplicar.** Aplique propagação de constantes e eliminação de código morto a um trecho pequeno que será dado na hora.

## S8 Ambiente de execução e coleta de lixo · alvo Competência

- **Lembrar.** Qual é a diferença entre contagem de referências e coleta por rastreamento?
- **Entender.** Explique o que são as raízes de um coletor e por que errar nelas causa falhas difíceis de reproduzir.
- **Aplicar.** Descreva o algoritmo de marcar e varrer para a sua máquina virtual: o que é marcado, a partir de onde e quando roda.
- **Analisar.** Um jogo com script tem pausas de coleta visíveis. Que mudanças no coletor ou no uso da linguagem reduzem a pausa?

## S9 Interoperabilidade com C · alvo Competência

- **Lembrar.** O que é uma convenção de chamada?
- **Entender.** Explique por que duas linguagens precisam concordar sobre o layout de uma struct para trocá-la.
- **Aplicar.** Mostre como a sua linguagem transpilada declararia e chamaria uma função de uma biblioteca C que recebe um ponteiro para struct e um callback.
- **Analisar.** Uma chamada a uma biblioteca C corrompe a memória de forma intermitente. Quais divergências entre os dois lados você verifica?

## S10 Ferramentas da linguagem · alvo Competência

- **Lembrar.** O que é um servidor de linguagem para editores?
- **Entender.** Explique o que torna uma mensagem de erro de compilador boa.
- **Aplicar.** Reescreva três mensagens de erro ruins do seu compilador ou de um que você use, dizendo o que cada uma precisa saber para ficar melhor.
- **Analisar.** Para depurar um programa da sua linguagem transpilada com um depurador de C, o que precisa existir no código gerado e por quê?
