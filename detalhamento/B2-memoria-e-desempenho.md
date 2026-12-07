# B2 Memória e desempenho

Alvo: Domínio. Precisa antes: B1, A7, A3. Detalhado em 04/12/2026.

## Escopo

B2 cobre o que faz um programa em C rodar rápido ou devagar por causa da memória: a hierarquia de cache e o custo de cada nível, o layout dos dados (alinhamento, padding, AoS e SoA, hot/cold, densidade de informação), o design orientado a dados como forma de organizar o programa inteiro em torno das transformações de dados, os alocadores próprios (arena, stack, pool, free list, frame) e os handles com geração que substituem ponteiros, a medição com timer, profiler instrumentado e por amostragem e contadores de hardware, e a leitura do assembly gerado quando o objetivo é entender custo (cadeias de dependência, aliasing, vetorização, branches). É o nó onde mora a alternativa à orientação a objetos que o dono do plano adotou.

O nó termina onde começam os vizinhos. A7 dá o modelo de pilha, heap, processo e a leitura básica de assembly; B2 usa isso para raciocinar sobre custo. B3 cuida de threads e sincronização; B2 fica só com o lado de layout da concorrência (false sharing, dados separados por thread). T11 constrói o sistema de memória e de jobs da engine a partir dos alocadores de B2. D2 e T2 decidem a arquitetura de entidades (ECS por archetype ou sparse set, sistemas); B2 fornece a mecânica de arrays, índices, handles e layout que essas escolhas usam. D7 aplica medição e otimização a um jogo inteiro (orçamento de frame, gargalo de GPU); B2 ensina a medir e a mexer num trecho. S8 implementa coleta de lixo; B2 só precisa saber por que um jogo evita churn de alocação. T7 e D5 cuidam de carregar, transformar e fazer streaming de assets; B2 só registra o princípio de entregar os dados no formato em que serão consumidos.

Domínio, na prática, quer dizer: fazer a conta de envelope antes de medir (quantas cache lines um laço toca, quantos ciclos de miss contra quantos de trabalho), medir com método que resiste a ruído, mudar o layout e mostrar o ganho em números, e escrever do zero em C uma arena com memória temporária, um pool com free list embutida, um stack allocator e um esquema de handles com geração, sabendo defender cada escolha contra malloc e contra as alternativas.

## Tópicos

### Unidade 1: Hierarquia de memória e custo de acesso

- **Latências em ciclos e a conta de envelope.** Saber de cor a ordem de grandeza: no Pentium M que Drepper cita, registrador 1 ciclo, L1d cerca de 3, L2 cerca de 14 e memória principal cerca de 240. Acton usa a mesma escala para estimar um laço: leitura que falta na L2 custa cerca de 200 ciclos, multiplicação e soma em float cerca de 10, sqrt cerca de 30, e conclui que o tempo esperando a L2 contra o trabalho útil fica em torno de 10 para 1. Quem domina o nó faz essa conta antes de abrir o profiler. [F12, F9]
- **Organização da cache.** Linha de cache (64 bytes nos x86 atuais), conjuntos e vias, caches direct-mapped, set-associative e fully associative, e o que acontece em escrita (write-back, write-through, write-allocate). [F6, F12]
- **Critical stride e conflito de conjuntos.** Variáveis separadas por um múltiplo de (tamanho da cache / número de vias) disputam o mesmo conjunto; Agner mostra a transposição de uma matriz 64×64 de double num L1 de 8 KB com 4 vias (critical stride de 2048 bytes), que leva cerca de 40% mais tempo; no L2 de 512 KB e 8 vias a matriz 512×512 leva seis vezes mais, e alargar as linhas para 512×520 remove o conflito. Linhas de matriz com tamanho em potência de 2 alta são o sinal de alerta. [F13, F15]
- **Localidade e memory mountain.** Localidade espacial e temporal de dados e de instruções, e a memory mountain (vazão de leitura em função do stride e do tamanho do working set) como forma de ver os degraus L1, L2, L3 e RAM na própria máquina. [F6, F15]
- **Medir a hierarquia da própria máquina.** Escrever testes de vazão que variam o tamanho do bloco para achar onde cada nível de cache acaba, inclusive tamanhos que não são potência de 2, e testes de cache sets e indexação. [F15]
- **Prefetching.** O prefetcher de hardware reconhece acesso sequencial e com stride constante; acesso por ponteiro (pointer chasing) e acesso aleatório o derrotam. Prefetch por software existe, mas é último recurso. [F12, F14, F15]
- **Escrita sem poluir a cache.** Non-temporal stores (`_mm_stream_si128` e família) gravam sem trazer a linha para a cache e servem para preencher grandes blocos que não serão lidos logo. Write-combining aparece também nos tipos de memória que a GPU enxerga. [F12, F15, F9]
- **Latência contra vazão.** Os dois só coincidem em sistema sequencial; um laço pode ser limitado pela latência de uma cadeia de leituras dependentes ou pela banda da memória, e o remédio é diferente em cada caso. [F9, F15]
- **TLB, páginas e page faults.** Tradução de endereço com tabela de páginas em vários níveis, TLB como cache dessa tradução, custo do page fault na primeira escrita de uma página e ganho de large pages (huge pages) em leituras grandes. [F6, F12, F15, F14]
- **Cache de instruções e layout do código.** Código pequeno e quente junto: funções usadas em conjunto devem ficar próximas, inline em excesso incha o código, e há otimizações de front-end como function splitting, agrupamento de funções e PGO. [F13, F27, F14]
- **Coerência e false sharing.** Com vários núcleos, duas threads que escrevem em campos diferentes da mesma cache line fazem a linha pingar entre núcleos. B2 cobre o diagnóstico e a correção de layout (separar por thread, alinhar à linha); a sincronização fica em B3. [F8, F12, F14]

### Unidade 2: Layout de dados

- **Alinhamento e padding em structs C.** Regras de alinhamento de cada tipo, buracos de padding entre campos e no fim, e reordenação de campos por tamanho para eliminar buracos. [F6, F13]
- **Ver o layout real com ferramenta.** O `pahole` lê um binário com informação de depuração e mostra offset, tamanho e buracos de cada struct em relação à cache line; o exemplo de Drepper é um `int`, sete `long` e outro `int`, com 4 bytes de buraco. [F12]
- **Densidade de informação por cache line.** Medir quanto de cada linha carregada o laço usa de fato. Acton conta o desperdício por linha (ler 4 ou 8 bytes de uma linha de 64 desperdiça 60 ou 56, "90% waste", só 10% da capacidade usada). No exemplo da struct de 12 bytes em que o laço lê 4, 32 elementos tocam 6 linhas contra 2 com o campo separado; com cerca de 40 ciclos de sqrt e conta por elemento, sobram cerca de 213 ciclos de trabalho por linha contra cerca de 200 do miss, e ele resume que usar a linha até a capacidade dá cerca de 10 vezes de ganho. O cálculo cabe numa linha de papel. [F9]
- **AoS, SoA e mistura.** Array of structs contra struct of arrays, quando cada um ganha (laço que toca um campo de muitos elementos contra acesso a um elemento inteiro), e SoA como pré-condição para vetorizar. [F1, F8]
- **Hot/cold splitting.** Separar o que é lido a cada frame do que é lido raramente, seja por ponteiro para a parte fria, seja por arrays paralelos; decidir o que é quente costuma exigir experimento. [F11, F10]
- **Bools dentro de structs.** Um bool num objeto carrega 64 bytes de linha para decidir um bit, e decisões de última hora com bool atrapalham o compilador. No caso `is_spawn` de Acton, 10.000 frames compactados dão 915 bytes, cerca de 0,73 bit por frame, contra cerca de 2 misses de L2 por frame. [F9, F8]
- **Existência no lugar de flag.** Guardar cada estado numa coleção própria em vez de um enum ou bool por elemento: estar na lista "ativos" já é o estado, e o laço não testa nada. Acton chama isso de guardar cada tipo de estado separado; Fabian chama de existential processing. [F8, F9]
- **Arrays compactados com troca pelo último.** Manter os elementos ativos no começo do array com um contador e ativar ou desativar trocando com a fronteira; o flag de ativo some e o laço não tem branch. O custo é acoplar o dono do array ao elemento. [F11]
- **Bitfields e operações bit a bit.** Empacotar estado em bits, com o custo de leitura e escrita de cada campo, e usar operações bit a bit para testar vários valores de uma vez. [F1, F13]
- **Otimização de objetos pequenos.** Small buffer optimization (SOO e SSO, no curso de Sherbrooke): guardar o caso pequeno dentro da própria struct e só ir ao heap no caso grande. Em C vira union ou buffer inline com tamanho fixo. [F1]
- **Índices no lugar de ponteiros.** Índices de 16 ou 32 bits ocupam menos que ponteiros de 64, sobrevivem a realocação do array e deixam os dados mais densos. [F24, F11]
- **Ordem de laço e transposição.** Reordenar laços aninhados para percorrer a memória em sequência. Na multiplicação de matrizes de Drepper, transpor a segunda matriz leva o tempo a 23,4% do original, blocos do tamanho da linha a 17,3% e a versão vetorizada a 9,47% (de 318 MFLOPS a 3,35 GFLOPS). [F6, F12]
- **Blocking e algoritmos cache-oblivious.** Dividir o trabalho em blocos que cabem na cache (o cache lab do CMU 15-213 otimiza uma transposta para o menor número de misses) e conhecer a ideia de algoritmos cache-oblivious, que aparecem no MIT 6.172 e no INF709. [F4, F5, F7, F1]
- **Polimorfismo sem vtable.** Uma chamada virtual custa uma indireção e possivelmente um miss. Alternativas: um array por tipo com dispatch estático, type object, ou tabela de decisão; o objeto genérico com ponteiros fica para código frio. [F11, F8, F9]

### Unidade 3: Design orientado a dados como método

- **Princípios de Acton.** Todo programa transforma dados de uma forma em outra; quem não entende os dados não entende o problema; quem não entende o hardware não consegue raciocinar sobre o custo; onde há um, há muitos (inclusive ao longo do tempo); resolver o caso comum primeiro, não o mais genérico. [F9]
- **O trabalho é resolver o problema, não escrever código.** Acton apresenta o DOD como resposta à cultura de C++ e às "três grandes mentiras" que ela gerou, e resume: o trabalho do programador não é escrever código, é resolver um problema de transformação de dados. Inclui saber que o compilador resolve só a menor parte do problema e que o resto (o layout, as leituras, o que calcular) é do programador. [F9]
- **DOD não é data-driven.** Llopis separa explicitamente design orientado a dados (layout e fluxo para o hardware) de design guiado por dados (comportamento definido em arquivo); são eixos independentes. [F10]
- **Entrada, transformação, saída.** Escolher um subsistema, listar entradas e saídas, classificar cada dado como só leitura, leitura e escrita ou só escrita, e desenhar para lotes. Isso facilita paralelismo, teste sem mocks e troca de implementação. [F10]
- **Dados como tabelas.** Fabian trata o estado do jogo como banco relacional: normalização (até Boyce-Codd), chaves primárias, joins como interseção de conjuntos, e tabelas por tipo de dado em vez de objetos. [F8]
- **Não há entidade.** Componentes vivem em gerenciadores próprios e a entidade é só a chave que os liga; nenhum objeto guarda a lista dos seus componentes. [F8, F25]
- **Refatorar um objeto inchado.** O exemplo de Cal Poly parte de uma classe `Node` com colisão, animação, transformação, filhos, dirty flag, malha e shader e chega a `CollisionData`, `TransformData` e `RenderData` com handles, processados por `UpdateCollisions`, `ComputeAbsoluteTransforms` e `RenderAll`. [F28]
- **Busca e ordenação com dados em mente.** Índices, lookup orientado a dados, achar mínimo e máximo, e perguntar se é preciso ordenar ou se dá para manter a ordem ao inserir. [F8]
- **Fazer offline o que dá.** Dados no formato que exige menos transformação em tempo de execução, preparados no pipeline de assets; hashes de string pré-calculados no lugar de strings em tempo de execução. O pipeline em si é D5. [F10, F9]
- **Custos e limites do DOD.** Exige mudança de mentalidade, integra mal com código orientado a objetos existente (Llopis sugere aplicar por subsistema inteiro) e acopla código a layout. Fabian dedica capítulos a manutenção, reuso e depuração nesse estilo. [F10, F11, F8]

### Unidade 4: Alocação dinâmica por dentro

- **Como malloc funciona.** Free lists implícitas, explícitas e segregadas, boundary tags, splitting, coalescing e políticas de colocação (first fit, best fit). O malloc lab do CMU 15-213 pede implementar malloc, free e realloc pesando uso de espaço contra vazão. [F6, F5, F4, F22]
- **Fragmentação interna e externa.** Alocar e liberar blocos de tamanhos diferentes em ordem aleatória deixa buracos que impedem alocações mesmo com memória livre total suficiente e pioram a cache. Stack e pool não fragmentam. [F6, F13, F27]
- **Por que jogos evitam o alocador geral no frame.** Custo e imprevisibilidade da alocação, ponteiros invalidados quando um array cresce e é copiado, vazamentos e use-after-free. A Insomniac, segundo Acton, usa muitos alocadores próprios e não usa a STL. [F13, F9, F27]
- **Tamanho e tempo de vida.** Classificar cada alocação por tamanho conhecido ou não e tempo de vida conhecido ou não; gingerBill estima que cerca de 95% caem em "tamanho e vida conhecidos". Agrupar por geração: permanente, por frame (transiente) e scratch. [F18]
- **Memória intra-frame e inter-frame.** A divisão do curso de Cornell: dado que nasce e morre dentro do update (temporários, estruturas transitórias) contra estado que atravessa frames (modelo, controladores, caches). Cada grupo pede uma estratégia. [F3]
- **Memória virtual como ferramenta.** Reservar um intervalo grande de endereços sem comprometer memória física e ir comprometendo páginas conforme cresce (reserve e commit, ou mmap). Fleury lembra que o espaço de endereço varia: 48 bits em PC, 38 bits no Switch. [F23, F6]
- **Pilha contra heap é uma falsa dicotomia.** O processo tem um espaço de endereço linear que o programa reparte como quiser; a pilha é só um alocador LIFO preso à chamada de função. [F18, F23]

### Unidade 5: Alocadores próprios (construir)

- **Arena (linear allocator).** Um buffer e um offset que só avança; alocação O(1) e liberação de tudo de uma vez. Implementar `align_forward` com máscara (`p & (a-1)`, alinhamento sempre potência de 2), alinhamento padrão de `2*sizeof(void*)`, resize no lugar quando o bloco é o último e `free_all` zerando o offset. [F19, F23]
- **API de arena em C.** O conjunto de Fleury: `ArenaAlloc`, `ArenaRelease`, `ArenaPush`, `ArenaPushZero`, `ArenaPop`, `ArenaGetPos`, `ArenaSetPosBack`, `ArenaClear`, e macros `PushArray` e `PushStruct` para tipar o resultado. [F23]
- **Memória temporária e scratch arenas.** Guardar a posição e restaurá-la ao sair do escopo (`ArenaTempBegin` e `ArenaTempEnd`); scratch arenas por thread obtidas sob demanda. A regra de conflito: se a função já recebeu uma arena para o resultado, o pedido de scratch precisa excluir essa arena, e, se só uma arena persistente está em uso em cada caminho de chamada, duas scratch arenas bastam para qualquer profundidade, porque os frames de chamada alternam entre elas. [F23, F19]
- **Crescimento da arena.** Reserva virtual grande com commit incremental mantém o bloco contíguo; encadear blocos pedidos ao sistema é mais simples mas perde a contiguidade, e a arena deixa de servir como array dinâmico. [F23]
- **Frame allocator.** Arena zerada a cada frame, opcionalmente em buffer duplo para que os dados do frame i ainda valham no frame i+1. [F27, F23]
- **Stack allocator.** Libera em ordem LIFO usando um cabeçalho por alocação com o padding ou o offset anterior. Com o padding num byte, o alinhamento máximo fica em 128; guardar o offset anterior permite detectar liberação fora de ordem. A variante de duas pontas põe alocações longas numa ponta e temporárias na outra. [F20, F27]
- **Pool allocator.** Blocos de tamanho fixo com a free list guardada dentro dos próprios blocos livres; alocação e liberação O(1). O tamanho do bloco precisa ser pelo menos o de um nó da lista e arredondado ao alinhamento, e o início do buffer precisa ser alinhado. [F21, F27, F3]
- **Pré-alocação e free lists em linguagem com GC.** O caso de Cornell com LibGDX: pré-alocar o máximo de partículas e reciclar por free list (`Pool<T>`, `obtain`, `free`, `reset`) para não gerar lixo no frame. Serve de ponte para S8 e T8. [F3]
- **Free list geral.** Alocador de tamanho variável com cabeçalho de tamanho e padding, inserção ordenada por endereço e coalescing; busca O(N) com lista, O(log N) com árvore rubro-negra, o que torna best fit barato. [F22, F6]
- **Composição de alocadores.** Pool sobre arena para reciclar entidades de tamanho fixo, arena com estratégia de crescimento como array dinâmico. No sistema de Reinalter, uma arena é composta por políticas (alocação, thread, bounds checking, tracking, tagging) resolvidas em tempo de compilação, que somem no build final. [F23, F26]
- **Desfragmentação por relocação.** Mover blocos para uma ponta, um por frame se preciso, o que só é possível se o código guarda handles para uma tabela e não ponteiros crus. [F27]
- **Handles com geração.** Handle como índice mais contador de geração; ao destruir, incrementa a geração do slot e o handle antigo deixa de validar. Weissflog usa 16 bits divididos em 10 de índice e 6 de tag no exemplo e desativa o slot quando o contador estoura; o Bitsquid usa 22 bits de índice e 8 de geração. [F24, F25]
- **Reuso de índices e colisão de handles.** A ordem de reuso (LIFO ou FIFO) muda a chance de um handle velho coincidir com um novo; o Bitsquid só reusa um índice quando há mais de 1024 livres, o que empurra a repetição para cerca de 256 × 1024 ciclos de criação. [F24, F25]
- **Handles tipados em C.** Embrulhar o índice numa struct própria por tipo (não typedef) para o compilador rejeitar a mistura de handles; bits reservados para o tipo quando isso não basta; handles de intervalo (início e contagem). [F24]
- **Dono central da memória.** Cada sistema (render, física, animação) é o único que chama o alocador para os seus itens, guarda itens do mesmo tipo em arrays alocados no início e pode adiar a destruição, como no recurso de GPU que só é liberado quando a GPU parou de usá-lo. [F24]

### Unidade 6: Medição e profiling

- **Método de otimização.** Definir o problema, medir, analisar, implementar e confirmar com nova medição; saber o limite teórico do hardware para saber quando parar. [F8]
- **Timers.** RDTSC contra QueryPerformanceCounter (e equivalentes), o que cada um mede, resolução e overhead; timers de software e de hardware. [F15, F14]
- **Profiler instrumentado próprio.** Escrever blocos de medição aninhados e recursivos e medir o overhead do próprio profiler, como no curso de Muratori. [F15]
- **Tracy e profilers de frame.** Profiler híbrido de frame e amostragem com zonas de CPU, GPU, rastreio de alocação, análise de locks e troca de contexto, com integração direta em C. [F31]
- **Amostragem, instrumentação e tracing.** Quando usar cada abordagem, roofline model para saber se o trecho é limitado por computação ou por banda, e relatórios de otimização do compilador. [F14]
- **Contadores de hardware.** A PMU e as métricas derivadas: instruções retiradas contra executadas, IPC e CPI, cache misses, branches mal previstos, MPKI, top-down microarchitecture analysis. [F14, F13]
- **Ruído e repetição.** Fontes de ruído (frequência variável, outros processos, SO), repetition testing (rodar muitas vezes e olhar o mínimo e a distribuição), cuidados com microbenchmark e o apêndice de Bakhvalov sobre reduzir ruído. [F15, F14]
- **Armadilhas do teste isolado.** Agner alerta que um teste unitário de desempenho roda com cache quente e dados pequenos, o que não reproduz o programa real, e recomenda testar também o pior caso. [F13]
- **Cachegrind.** Conta instruções executadas (Ir) de forma determinística e repetível, útil para mudanças pequenas; a simulação de cache (D1mr, DLmr e outros) e de branch vem desligada por padrão e modela hardware antigo (cerca de 2002 a 2004). Para cache real, usar contadores de hardware. [F29, F12]
- **Page faults e contadores do SO.** Ler os contadores do sistema operacional (page faults, memória comprometida) durante o teste para separar custo de memória virtual do custo de cache. [F15, F12]
- **Orçamento de frame.** Trabalhar com o orçamento em milissegundos: 33 ms no "tempo real suave" de Acton, 16 ms a 60 FPS no curso de Cornell. O mesmo curso mostra que nem um SSD de console a 5,5 GB/s traz mais que cerca de 90 MB num frame de 16 ms. [F9, F3]
- **Estatísticas de memória e vazamentos.** Profiling e estatística de memória dentro do jogo (Gregory, seções 10.8 e 10.9), guard bytes na frente e atrás de cada alocação conferidos na liberação, arena que grava cada alocação e manda por rede para uma ferramenta externa. [F16, F26]
- **AddressSanitizer.** Detecta acesso fora dos limites em heap, pilha e globais, use-after-free, use-after-return, use-after-scope, double free e vazamento; custa cerca de 2 vezes em tempo e até 3 vezes em pilha. A página mostra que bibliotecas chamam o runtime do ASan para marcar memória envenenada (detecção de container overflow); o mesmo raciocínio vale para alocador próprio, cujas regiões livres o ASan não enxerga sozinho, mas a interface manual para isso está em "Sem fonte conferida". [F30]

### Unidade 7: Código, compilador e assembly do ponto de vista do custo

- **O que o compilador não consegue fazer.** Limites do otimizador diante de aliasing de memória e chamadas de função; eliminar ineficiências de laço e referências desnecessárias à memória à mão; `restrict` existe desde C99, mas Drepper nota que os compiladores demoraram a explorá-lo. [F6, F7, F8, F12]
- **Ghost reads and writes.** No exemplo de Acton, os compiladores testados (MSVC entre eles) releem um campo membro a cada iteração porque não podem provar que ele não mudou; a correção é copiar para local e içar leituras e branches invariantes para fora do laço. [F9]
- **Ler o assembly do laço quente.** Ver o que o compilador gerou para o laço medido, conferir se vetorizou, se içou as leituras e se há chamadas escondidas; é o conteúdo das disciplinas DigiPen CS 315 e CS 391 e de uma parte do curso de Muratori. [F2, F15, F7, F13]
- **Paralelismo no nível de instrução.** Cadeias de dependência limitam a vazão; múltiplos acumuladores, reassociação e loop unrolling quebram a cadeia. Modelo abstrato do processador com unidades funcionais, portas de execução e register renaming. [F6, F15, F13]
- **Branch prediction.** Custo do erro de previsão, troca de branch por tabela ou por predicação, e organização dos dados para que o laço nem precise decidir (arrays por estado). [F6, F14, F8, F11]
- **SIMD e auto-vetorização.** Layout SoA e alinhado permite que o compilador vetorize; saber conferir se vetorizou, alinhar memória alocada dinamicamente e escrever o caso simples com intrinsics. [F8, F13, F15]
- **Regras de Bentley e bit hacks.** O catálogo de otimizações de trabalho (MIT 6.172) e truques de bits usados em layout compacto. [F7]
- **Speculative execution, write buffer e penalidades de acesso desalinhado.** Efeitos de microarquitetura que aparecem quando o layout já está bom e o laço ainda não atinge o limite. [F8, F15]

### Unidade 8: Memória do jogo como um todo

- **Orçamento de memória por plataforma.** Ordens de grandeza do curso de Cornell: PS5 com 16 GB unificados a 448 GB/s, Switch com 3 GB a 25,6 GB/s. O orçamento por plataforma decide quanto cabe residente e quanto precisa de streaming (este último é T7). [F3]
- **Tamanho real dos assets na memória.** Uma imagem de 1280×1024 com 4 bytes por pixel ocupa cerca de 5 MB descomprimida, e mipmaps aumentam isso; o tamanho do arquivo compactado engana. [F3]
- **Limitar alocação dentro do frame.** Alocar no construtor do dono, manter objetos de cache para temporários do algoritmo e reciclar o que vive entre frames por free list. [F3]

## Como aparece na prática

- Insomniac Games (Acton, 2014) → C e C++ com cerca de 70% do código, uma lista de recursos de C++ evitados que inclui exceções e RTTI, nada de STL e muitos alocadores próprios e ferramentas próprias de depuração; mostra que o nó descreve prática de estúdio, não teoria. [F9]
- Revisão de Acton do `OgreNode.cpp` → bools de última hora, construtores complexos, leituras fantasmas e generalização excessiva numa engine aberta real, com a correção em três passos (organizar estados, fazer a triagem por probabilidade vezes contagem, reduzir desperdício). [F9]
- Multiplicação de matrizes de Drepper → transposição, blocos e vetorização levam de 318 MFLOPS a 3,35 GFLOPS no mesmo Core 2, só mexendo em acesso à memória. [F12]
- Bitsquid (engine Stingray) → entidade como inteiro de 30 bits, gerenciadores de componente que atualizam todos os seus dados de uma vez, com dados quentes na cache e profiling mais fácil. [F25]
- sokol_gfx e Oryol (Weissflog) → recursos de GPU acessados só por handles com geração, arrays por tipo alocados no início e destruição adiada. [F24]
- Molecule Engine (Reinalter) → arenas compostas por políticas; o autor relata que vazamentos e sobrescritas passaram a ser fáceis de achar e a fragmentação caiu ao casar cada alocador com seu uso. [F26]
- Game Programming Patterns (Nystrom) → trocar entidades ligadas por ponteiro por arrays de componente deixou o laço de update cerca de 50 vezes mais rápido no teste do autor. [F11]
- LibGDX `Pool<T>` no curso de Cornell → o mesmo padrão de pool aplicado numa linguagem com GC, para tirar o coletor do caminho do frame. [F3]
- ECS FAQ (Mertens) → archetypes (tabelas com componentes como colunas) favorecem iteração e consulta, sparse sets favorecem adicionar e remover componentes; a escolha é de D2 e T2, mas a razão é o layout de B2. [F32]
- CMU 15-213 → o cache lab usa traços de endereço do Valgrind para simular uma cache e otimizar uma transposta; o malloc lab força a escolha entre espaço e tempo num alocador real. [F4, F5]

## Armadilhas e erros comuns

- Guardar ponteiro para elemento de um array que cresce: a realocação copia o bloco e todos os ponteiros antigos ficam inválidos. Handles ou índices resolvem. [F13, F24]
- Double free num pool: a liberação só confere se o ponteiro cai dentro do buffer, e liberar duas vezes corrompe a free list sem aviso. Precisa de checagem em build de depuração. [F21]
- Pedir scratch arena sem informar a arena de resultado da função chamadora: o fim do escopo temporário apaga os resultados do chamador. [F23]
- Handle reaproveitado cedo demais: com reuso LIFO e poucos bits de geração, um handle velho passa a apontar para um item novo. [F24, F25]
- Medir com cache quente e dados pequenos num teste isolado e concluir que o trecho é rápido no jogo. [F13]
- Confiar na simulação de cache do Cachegrind como se fosse a máquina atual. [F29]
- Arrays com tamanho de linha em potência de 2 alta, que caem no critical stride e disputam o mesmo conjunto. [F13]
- Construir sistemas complexos de poda de update ou de cache de transformações antes de medir; atualizar tudo todo frame pode ser o mais simples e o mais rápido. [F28, F9]
- Decidir hot e cold de cabeça: a divisão é ambígua em jogo real e pede experimento. [F11]
- Abusar de inline, que incha o código e piora a cache de instruções. [F27]
- Alocar no laço do frame em linguagem com GC (vetores temporários a cada colisão), gerando churn e pausas de coleta. [F3]
- Aplicar DOD só num pedaço preso a código orientado a objetos e pagar a tradução nas bordas. [F10]

## Fora do alvo

- Detalhes elétricos de DRAM (precharge, CAS, tipos de módulo), Drepper seção 2: não mudam nenhuma decisão de layout.
- Programação NUMA e políticas de memória por nó (Drepper 5 e 6.5): PCs de um soquete e consoles não precisam.
- Memória transacional (Drepper 8): sem uso em jogo.
- Alocação paralela, runtime do Cilk e sincronização sem locks (MIT 6.172, aulas 12, 13 e 17): ficam em B3 e T11.
- Coleta de lixo por dentro (CS:APP 9.10): fica em S8.
- Type erasure, ponteiros inteligentes, metaprogramação e tipos soma em C++ (Sherbrooke INF709): pertencem a B1 C++, e o caminho em C não usa.
- CPU dispatch para vários conjuntos de instrução (Agner 14): só vale quando o jogo distribuir binário otimizado por CPU.
- Carregamento assíncrono e iterativo de assets com orçamento de tempo (Cornell): fica em T7.
- Otimização de GPU e profiling de GPU (ISART): fica em D7 e no ramo de gráficos.

## Livros e materiais para fichar

| Obra | Capítulos ou partes | Unidades | Por que esta |
|---|---|---|---|
| Richard Fabian, *Data-Oriented Design* (versão online, 2018) | Data-Oriented Design; Relational Databases; Existential Processing; Component Based Objects; Optimisations; Helping the compiler; Maintenance and reuse | 2, 3, 6, 7 | É o único livro inteiro sobre DOD e trata dados como tabelas; o capítulo "Helping the compiler" junta aliasing, false sharing, branch e vetorização. |
| Randal Bryant e David O'Hallaron, *Computer Systems: A Programmer's Perspective*, 3ª ed. (2016) | 3.9 (structs e alinhamento); 5 inteiro; 6.2 a 6.6; 9.6 a 9.9 | 1, 2, 4, 7 | Livro do CMU 15-213 e de A7; cobre a hierarquia, o cache lab, o malloc por dentro e a otimização de laço com números. |
| Ulrich Drepper, *What Every Programmer Should Know About Memory* (2007) | 3 (caches), 4 (memória virtual), 6.1 a 6.3 (o que o programador pode fazer), 7 (ferramentas) | 1, 2, 6 | Dá os números e os experimentos (pahole, transposição, non-temporal stores) que os outros só resumem. |
| Agner Fog, *Optimizing software in C++* (atualizado em 2026) | 3, 7.19 a 7.27, 9, 10, 13, 17 | 1, 2, 6, 7 | Gratuito, atualizado e prático; o capítulo 10 sobre memória e o 17 sobre teste de velocidade complementam Drepper com casos de critical stride. |
| Denis Bakhvalov, *Performance Analysis and Tuning on Modern CPUs*, 2ª ed. | 2 (medição), 3.5 e 3.6, 4, 6, 7, 9, 11 | 1, 6, 7 | O melhor sumário encontrado sobre método de medição, PMU e top-down analysis. |
| Jason Gregory, *Game Engine Architecture*, 3ª ed. | 2.3, 2.4, 3.3, 3.4, 3.5, 6.2, 6.3, 10.8, 10.9 | 1, 4, 5, 6 | Liga cada assunto ao contexto de engine e já é material de T11; ler pelos conceitos e ignorar a forma em C++. |
| Robert Nystrom, *Game Programming Patterns* | Data Locality | 2, 3 | Capítulo curto que ensina arrays compactados, hot/cold e polimorfismo com números de jogo. |
| Casey Muratori, *Performance-Aware Programming* (curso em vídeo) | Prologue; Part 2 (Basic Profiling); Part 3 (Moving Data) | 1, 6, 7 | É o único material em que o aluno constrói o próprio profiler e os próprios testes de cache e page fault; não é livro, mas o sumário foi conferido. |
| gingerBill, série *Memory Allocation Strategies* (2019 a 2021) e Ryan Fleury, "Untangling Lifetimes" (2022) | partes 1 a 5; artigo inteiro | 4, 5 | Implementações em C dos alocadores que o critério de graduação pede, com as decisões de API explicadas. |

## Fontes

1. F1. Plano de curso, Université de Sherbrooke, INF709 Concepts spécialisés de programmation, Hiver 2024, Patrice Roy. Cópia em `pesquisa-curriculos/sherbrooke.md`; original em https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF709.pdf. Tirei: planejamento por sessão (organização, tamanho e alinhamento; AoS e SoA; SOO e SSO; cache e cache-oblivious; bitfields; pooling). (lida, cópia no repositório)
2. F2. Descrições de catálogo, DigiPen, CS 315 Low-Level Programming e CS 391 Code Analysis and Optimization. Cópia em `pesquisa-curriculos/digipen.md`. Tirei: assembly para análise e otimização, caches e padrões de acesso, uso do conhecimento de compilador para resolver problemas de desempenho. (lida, cópia no repositório; o catálogo online não abriu agora)
3. F3. Slides "Memory Management", Cornell CS 3152, Spring 2025 (Game Design Initiative). http://www.cs.cornell.edu/courses/cs3152/2025sp/lectures/lecture15/slides-15.pdf. Tirei: memória e banda por console, cálculo de imagem, 90 MB por frame de SSD, intra-frame contra inter-frame, pré-alocação, free lists, `Pool<T>` do LibGDX. (lida)
4. F4. Cronograma, CMU 15-213/18-213 Introduction to Computer Systems, semestre de outono (ano não indicado na página). https://www.cs.cmu.edu/~213/schedule.html. Tirei: aulas Memory Hierarchy, Cache Memories, Virtual Memory, Dynamic Memory Allocation, Code Optimization; cache lab e malloc lab. (lida)
5. F5. Página de laboratórios do CS:APP, Bryant e O'Hallaron. http://csapp.cs.cmu.edu/3e/labs.html. Tirei: descrição do cache lab (simulador e transposta), malloc lab e performance lab. (lida)
6. F6. Sumário de *Computer Systems: A Programmer's Perspective*, 3ª ed., Bryant e O'Hallaron, Pearson, 2016. https://csapp.cs.cmu.edu/3e/pieces/preface3e.pdf. Tirei: seções 3.9.3, 5.1 a 5.14, 6.1 a 6.6, 9.3 a 9.11 com números de página. (lida)
7. F7. Lista de aulas, MIT 6.172 Performance Engineering of Software Systems, Fall 2018, OCW. https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/pages/lecture-slides/. Tirei: Bentley rules, bit hacks, assembly, o que compiladores podem e não podem fazer, medição, storage allocation, caching, cache-oblivious. (lida)
8. F8. Sumário de *Data-Oriented Design*, Richard Fabian, versão online, 2018. https://www.dataorienteddesign.com/dodbook/. Tirei: capítulos e seções listados nas unidades 2, 3, 6 e 7. (lida)
9. F9. Slides de "Data-Oriented Design and C++", Mike Acton, CppCon 2014. Cópia em PDF em https://neil3d.github.io/assets/img/ecs/DOD-Cpp.pdf; original em PPTX no repositório https://github.com/CppCon/CppCon2014 (grande demais para abrir). Tirei: princípios, três mentiras, custos em ciclos, exemplo de 10% de uso da linha, caso `is_spawn`, ghost reads, revisão do OgreNode, práticas da Insomniac. (lida)
10. F10. Artigo "Data-Oriented Design (Or Why You Might Be Shooting Yourself in the Foot With OOP)", Noel Llopis, Games from Within, 2009 (publicado na Game Developer de setembro de 2009). https://gamesfromwithin.com/data-oriented-design. Tirei: DOD contra data-driven, entrada e saída, classificação de dados, desvantagens. (lida)
11. F11. Capítulo "Data Locality", *Game Programming Patterns*, Robert Nystrom. https://gameprogrammingpatterns.com/data-locality.html. Tirei: ganho de 50 vezes, arrays compactados, hot/cold, polimorfismo, decisões de projeto. (lida)
12. F12. Artigo "What Every Programmer Should Know About Memory", Ulrich Drepper, Red Hat, 2007. https://people.freebsd.org/~lstewart/articles/cpumemory.pdf. Tirei: sumário completo, latências do Pentium M, tabela 6.2 de multiplicação de matrizes, non-temporal stores, pahole. (lida)
13. F13. Manual "Optimizing software in C++", Agner Fog, atualizado em 10/09/2026. https://www.agner.org/optimize/optimizing_cpp.pdf. Tirei: sumário, critical stride (10.2 e 10.10), desvantagens da alocação dinâmica (10.6), teste de velocidade (17). (lida)
14. F14. Sumário planejado da 2ª edição de *Performance Analysis and Tuning on Modern CPUs*, Denis Bakhvalov e outros. https://raw.githubusercontent.com/dendibakh/perf-book/main/new_toc.md. Tirei: capítulos de medição, microarquitetura, métricas, abordagens de análise, PMU, memória, branches, front-end, multithread. (lida)
15. F15. Sumário do curso "Performance-Aware Programming", Casey Muratori, Computer Enhance. https://www.computerenhance.com/p/table-of-contents. Tirei: os cinco multiplicadores, leitura de ASM, profiling básico com RDTSC, repetition testing, page faults, cache sets, non-temporal stores, prefetching. (lida)
16. F16. Sumário de *Game Engine Architecture*, 3ª ed., Jason Gregory, CRC Press (digitalização de sumário). https://vlb-content.vorarlberg.at/fhbscan1/330900107786.pdf. Tirei: seções 2.3 (p. 99), 2.4 (p. 101), 3.3 (p. 131), 3.4 (p. 164), 3.5 (p. 181), 6.2 (p. 426), 6.3 (p. 441), 10.8 (p. 608), 10.9 (p. 615). (lida)
17. F17. Sumário de *Game Engine Architecture*, 4ª ed., Jason Gregory. https://www.gameenginebook.com/toc.html. Tirei: confirmação de que a 4ª edição mantém a mesma estrutura de seções. (lida)
18. F18. Artigo "Memory Allocation Strategies, Part 1", gingerBill, 2019. https://www.gingerbill.org/article/2019/02/01/memory-allocation-strategies-001/. Tirei: tabela de tamanho e tempo de vida, gerações, visão do espaço de endereço. (lida)
19. F19. Artigo "Memory Allocation Strategies, Part 2: Linear/Arena Allocators", gingerBill, 2019. https://www.gingerbill.org/article/2019/02/08/memory-allocation-strategies-002/. Tirei: implementação de arena, `align_forward`, memória temporária. (lida)
20. F20. Artigo "Memory Allocation Strategies, Part 3: Stack Allocators", gingerBill, 2019. https://www.gingerbill.org/article/2019/02/15/memory-allocation-strategies-003/. Tirei: cabeçalhos, limite de alinhamento de 128, LIFO. (lida)
21. F21. Artigo "Memory Allocation Strategies, Part 4: Pool Allocators", gingerBill, 2019. https://www.gingerbill.org/article/2019/02/16/memory-allocation-strategies-004/. Tirei: free list embutida, restrições de tamanho e alinhamento, ausência de checagem de double free. (lida)
22. F22. Artigo "Memory Allocation Strategies, Part 5: Free List Allocators", gingerBill, 2021. https://www.gingerbill.org/article/2021/11/30/memory-allocation-strategies-005/. Tirei: lista contra árvore rubro-negra, first fit e best fit, coalescing. (lida)
23. F23. Artigo "Untangling Lifetimes: The Arena Allocator", Ryan Fleury, 2022. http://www.dgtlgrove.com/p/untangling-lifetimes-the-arena-allocator (antes em rfleury.com). Tirei: API de arena, scratch arenas e conflito, reserve e commit, encadeamento de blocos, frame arenas. (lida)
24. F24. Artigo "Handles are the better pointers", Andre Weissflog, 2018 (atualizado em novembro de 2018). https://floooh.github.io/2018/06/17/handles-vs-pointers.html. Tirei: dono central, arrays por tipo, divisão de bits, contador de geração, handles tipados. (lida)
25. F25. Artigo "Building a Data-Oriented Entity System (part 1)", Niklas, bitsquid development blog, 2014. https://bitsquid.blogspot.com/2014/08/building-data-oriented-entity-system.html. Tirei: entidade de 30 bits (22 de índice e 8 de geração), `MINIMUM_FREE_INDICES`, gerenciadores de componente. (lida)
26. F26. Artigos "Memory system, Part 1" e "Part 5", Stefan Reinalter, Molecular Musings, 2011. https://blog.molecular-matters.com/2011/07/05/memory-system-part-1/ e https://blog.molecular-matters.com/2011/08/03/memory-system-part-5/. Tirei: arena composta por políticas, guard bytes, arena de gravação. (lida)
27. F27. Slides "Systems", COS 486 Game Engine Architecture (conteúdo creditado a Roger Mailler, University of Tulsa), hospedados na Taylor University. https://gfx.cse.taylor.edu/courses/cos370-game//slides/02_Systems.md.html. Tirei: stack de duas pontas, pool, frame buffer simples e duplo, fragmentação, desfragmentação com handles, cuidado com inline. (lida)
28. F28. Aula "Lecture 9: Data-Oriented Design", CSC 476, Cal Poly, Winter 2018. https://calpoly-iandunn.github.io/csc476/lectures/09-data-oriented-design. Tirei: refatoração do `Node`, alerta contra poda de update prematura. (lida)
29. F29. Manual do Cachegrind, Valgrind. https://valgrind.org/docs/manual/cg-manual.html. Tirei: eventos, simulação desligada por padrão, limites do modelo. (lida)
30. F30. Documentação do AddressSanitizer, Clang/LLVM. https://clang.llvm.org/docs/AddressSanitizer.html. Tirei: erros detectados, custo de 2 vezes, pilha até 3 vezes, suporte em Windows. (lida)
31. F31. README do Tracy Profiler, Bartosz Taudul. https://github.com/wolfpld/tracy. Tirei: profiler híbrido de frame e amostragem, recursos e linguagens. (lida)
32. F32. ECS FAQ, Sander Mertens. https://github.com/SanderMertens/ecs-faq. Tirei: archetype contra sparse set contra bitset. (lida)
33. F33. Tony Albrecht, "Pitfalls of Object Oriented Programming", GCAP 2009. Link citado nos slides de Acton (research.scee.net). (só citada)
34. F34. Mike Acton sobre o `OgreNode.cpp`, resposta em http://yosoygames.com.ar/wp/2013/11/on-mike-actons-review-of-ogrenode-cpp/. Citada nos slides de Acton. (só citada)

## Sem fonte conferida

- Arena com página de guarda (guard page) no fim da reserva para pegar estouro sem custo em tempo de execução. Parece decorrer de reserve e commit, mas nenhuma fonte aberta descreve.
- AoSoA (blocos de SoA do tamanho de um registrador SIMD) como meio-termo entre AoS e SoA.
- Interface de poisoning manual do ASan (`ASAN_POISON_MEMORY_REGION`) para alocadores próprios: a página do Clang aberta não a cita, e o tópico de ASan acima depende dela.

## Lacunas

- **Gregory sem subseções.** As duas versões de sumário abertas (3ª e 4ª edição) só listam seções, então não deu para confirmar se 6.2 Memory Management trata de stack allocator, pool, fragmentação e alinhamento. O sumário do O'Reilly respondeu 403.
- **Livro de Bakhvalov.** O site do livro (easyperf.net) falhou por certificado; usei o sumário planejado da 2ª edição no GitHub, que ainda tem itens marcados como a fazer.
- **Palestra de Acton.** O PPTX oficial passou do limite de tamanho; usei uma cópia em PDF de terceiros cujo texto bate com o tema e a autoria, mas não é o arquivo oficial. O texto extraído menciona "The Three Big Lies" sem listar as três, que devem estar em imagem; não as registrei.
- **Mytkowicz e outros, "Producing Wrong Data Without Doing Anything Obviously Wrong!" (ASPLOS 2009).** Procurei para sustentar o tópico de viés de medição (tamanho do ambiente, ordem de link) e não achei uma cópia que abrisse.
- **Andrew Kelley, "A Practical Guide to Applying Data-Oriented Design" (Handmade Seattle 2021).** A página do evento não resolveu o domínio; só achei resumos de terceiros, que não usei.
- **Parte 6 de gingerBill (buddy allocator).** Aparece no índice da série, mas não abri o artigo.
- **Catálogo do DigiPen.** O domínio do catálogo não resolveu; as descrições de CS 315 e CS 391 vêm do arquivo do repositório.
- **Discordância sobre o custo de malloc.** Os slides de COS 486 dizem que cada alocação do heap passa do modo usuário para o kernel e volta. O sumário do CS:APP tem uma seção própria sobre "obter memória adicional do heap" (9.9.9), o que indica que o alocador só pede ao sistema quando o heap precisa crescer. O tópico da unidade 4 fala de custo e imprevisibilidade sem afirmar a ida ao kernel a cada chamada; vale medir antes de repetir a afirmação dos slides.
- **Cornell CS 3152.** A aula de memória aparece como 15 na lista do site e como 16 no próprio slide; o conteúdo é em Java com LibGDX, então só os princípios foram aproveitados.
- **Caso Elemental: War of Magic.** Os slides de COS 486 citam um vídeo da série "War Stories" da Ars Technica sobre problemas de memória e cache nesse jogo; não abri.
