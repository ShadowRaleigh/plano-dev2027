# B2 Memória e desempenho

Alvo: Domínio. Precisa antes: B1, A7, A3. Detalhado em 2026-12-04.

## Escopo

B2 cobre o que fica entre "o programa funciona" e "o programa roda no orçamento de tempo e de memória": medir onde o tempo vai, entender como o hardware lê a memória (cache line, prefetcher, página, TLB), organizar os dados para casar com esse hardware (AoS, SoA, hot/cold, empacotamento, handles) e controlar de onde a memória vem (arena, stack allocator, pool, allocator de uso geral, memória virtual). É também o nó onde mora o design orientado a dados: a premissa de que um programa é uma sequência de transformações de dados, e de que o custo dessas transformações se calcula a partir do tamanho dos dados e da quantidade de cache lines tocadas. Sherbrooke INF709 (a escola que o mapa cita) trata os mesmos eixos: organização, tamanho e alinhamento, AoS vs SoA, otimização de cache, bitfields, pooling [F1]. DigiPen CS 315 junta assembly para análise e otimização com caches e padrões de acesso à memória [F2].

O nó termina onde começam os vizinhos. A7 ensina pilha, heap, chamada de função e leitura de assembly como conhecimento de sistema; B2 usa isso como ferramenta para ler o que o compilador fez com um laço quente. B3 cuida de threads, filas de tarefas e condição de corrida; em B2 entram apenas os efeitos da concorrência sobre a memória (false sharing, alocador por thread). D7 é a otimização de um jogo inteiro (orçamento de frame, gargalo CPU/GPU, conteúdo); B2 entrega as técnicas e a disciplina de medição. D2 e T2 usam o modelo de dados daqui para estruturar um jogo e uma engine (ECS, gerenciamento de entidades); aqui entram só o armazenamento e o custo, não a arquitetura de gameplay. T11 monta alocadores e jobs dentro da engine; B2 faz os alocadores como exercício isolado. S8 (coletor de lixo) fica fora.

No alvo Domínio a pessoa precisa conseguir: (1) pegar um trecho lento, medi-lo com repetição e profiler, estimar o custo em cache lines antes de mexer, mudar o layout e mostrar o ganho com números; (2) projetar e escrever do zero um alocador de arena, um de stack, um de pool e uma tabela de handles, escolhendo qual usar por tempo de vida e por tamanho; (3) defender, com contas e medidas, quando AoS, SoA ou hot/cold splitting se justificam e quando não. Como o dono do plano programa em C, quase todas as fontes de C++ viram o mesmo conceito sem a camada de classes; onde a fonte pressupõe construtor, destrutor, `new` ou STL, isso está dito no tópico.

## Tópicos

### Unidade 1: Medir antes de mexer

- **Orçamento de tempo como ponto de partida.** Desempenho começa de um número alvo: Insomniac trabalhava com tempo real "suave" de 33 ms por frame e listava prazo, desempenho, manutenção e depuração como valores concorrentes, não só velocidade [F12]. A pessoa precisa traduzir a meta (por exemplo, um laço de simulação em X microssegundos por frame) em orçamento por sistema antes de otimizar.
- **Ciclo medir, analisar, implementar, confirmar.** Fabian descreve a otimização como uma estratégia em passos: definir o problema, medir, analisar, implementar, confirmar, e só então declarar vitória [F9]. O ponto prático é que "confirmar" é uma segunda medição na mesma condição da primeira, não uma impressão.
- **Repetition testing.** O curso de Casey Muratori ensina a medir vazão de dados com um testador que repete a mesma operação, guarda o melhor tempo e monitora contadores do SO, em vez de rodar uma vez e anotar [F18]. É a técnica que separa ruído (page faults da primeira passada, cache fria) do custo real do laço.
- **Relógio e sobrecarga de medição.** O mesmo curso cobre RDTSC, `QueryPerformanceCounter`, como cada um mede tempo e o custo de usá-los dentro do laço medido [F18]. Quem mede precisa saber quanto o próprio relógio custa antes de instrumentar blocos pequenos.
- **Profiler de instrumentação com blocos aninhados e recursivos.** O curso constrói um profiler por instrumentação e trata o caso de blocos aninhados e recursivos (tempo exclusivo versus inclusivo) e o overhead do próprio profiler [F18]. Escrever um assim, do zero, é compatível com o critério de graduação do nó.
- **Profiler de sampling versus de instrumentação.** `perf record -F 99` amostra a pilha a cada 99 Hz (escolhido para não cair em sincronia com atividade periódica) e dá visão estatística sem alterar o código; instrumentação (zonas manuais) dá fronteiras exatas por trecho [F27, F28]. Tracy é um profiler híbrido de frame e sampling, com perfil de alocações de memória, de locks e de GPU, feito para jogos [F28].
- **Contadores de hardware.** `perf stat` mostra instruções por ciclo e eventos como `L1-dcache-load-misses`, `LLC-load-misses` e `dTLB-load-misses`; amostragem precisa (`:p`, PEBS no Intel, IBS no AMD) reduz o deslocamento do endereço reportado [F27]. Agner Fog acrescenta que contadores de performance também servem para testar velocidade, e que teste de unidade tem armadilhas ao medir desempenho [F15].
- **Simulação de cache com Cachegrind.** Cachegrind conta instruções exatas (`Ir`) por linha e, com `--cache-sim=yes`, miss de leitura/escrita em I1, D1 e LL; com `--branch-sim=yes`, desvios mal previstos [F26]. A contagem é reprodutível, o que permite comparar uma mudança pequena com `cg_annotate --diff`. O modelo é antigo (cache aproximando um Athlon do começo dos anos 2000, sem TLB nem especulação), então vale para comparar layouts, não para prever o tempo em hardware real [F26].
- **Cuidados para o profiler enxergar o programa.** Sem frame pointers a pilha fica truncada (alternativas: `--call-graph dwarf`, LBR); sem símbolos aparecem endereços em hex; sem `-g` o Cachegrind devolve `???` nas linhas [F27, F26]. Compilar com símbolos e com a otimização de release é pré-condição para medir.
- **Flame graph e leitura de perfil.** O perfil de `perf` é lido em árvore de chamadas ou em flame graph gerado do mesmo `perf.data` [F27]. A pessoa deve achar o trecho que domina, não o que parece suspeito.
- **Medir o pior caso e não só o médio.** Agner Fog dedica uma seção a teste de pior caso e a como o teste de unidade esconde problemas de velocidade [F15]. Em jogo, o frame que estoura importa mais que a média.

### Unidade 2: Hierarquia de memória e cache

- **Latência da memória como restrição de projeto.** Nystrom afirma que a CPU ficou muito mais rápida que a RAM e que buscar dado fora do cache custa centenas de ciclos; seus programas de teste que diferiam só no comportamento de cache tiveram diferença de cinquenta vezes [F11]. Em outra conta, Acton usa cerca de 200 ciclos para uma leitura que falta o L2, contra cerca de 3 para uma escrita em L1 e cerca de 30 para uma raiz quadrada [F12].
- **Cache line como unidade de transferência.** A memória chega ao cache em linhas de 64 bytes (128 em algumas máquinas) [F11, F14]. Acton faz a conta do desperdício: ler 4 bytes de uma linha de 64 desperdiça 60, ou seja, cerca de 90% da capacidade; o exercício é calcular quantas linhas um laço toca por iteração [F12].
- **Conta de costas de envelope.** Acton e Albrecht (via Fredriksson) estimam o custo de um laço como (linhas tocadas) × (custo de miss) e comparam com o custo aritmético: em um exemplo, cerca de 300 ciclos esperando memória contra cerca de 40 de trabalho (88% de espera), e relação aproximada de 10:1 entre espera por L2 e trabalho útil [F12, F25]. Reorganizar o laço para streaming de registros de 12 bytes (cerca de 5 por linha) dá cerca de 10x sem SIMD [F25].
- **Associatividade, conjuntos e critical stride.** Em cache de 8 KB com linhas de 64 bytes em 32 conjuntos de 4 vias, o conjunto de um endereço é `(endereço / linha) % conjuntos`; endereços separados por um múltiplo do critical stride (`conjuntos × linha`) competem pelo mesmo conjunto [F15]. Drepper dedica seções a organização do cache, associatividade e posicionamento [F14].
- **Transposição de matriz e potências de dois.** Agner mede a transposição de matrizes: 512×512 custa 230,7 ciclos por elemento contra cerca de 38 para 511×511 ou 513×513; adicionar colunas de preenchimento (512×520) ou fazer tiling elimina o problema [F15]. É o exemplo canônico de dado bem organizado perdendo para conflito de conjuntos.
- **Efeito do working set em gráfico.** Drepper mostra, medindo tempo por elemento contra o tamanho do working set, os degraus de L1, L2 e RAM, o efeito do prefetch em acesso sequencial e a degradação em acesso aleatório; o tamanho do elemento (NPAD) muda a curva [F14]. A pessoa deve saber montar esse experimento e ler a curva.
- **Prefetch de hardware e de software.** O prefetcher de hardware cobre acesso sequencial e com passo regular; prefetch de software e `NTA` existem, mas Fredriksson recomenda tratá-los como etapa tardia, depois que o profiler mostrar necessidade, e Muratori trata prefetch e stores não-temporais como medidas, não como regras [F14, F25, F18].
- **Cache de instruções.** Agner recomenda manter juntas as funções usadas juntas e separar o caminho raro (tratamento de erro) do quente; Acton lista "icache não gerenciado" (virtuals) como custo de generalização [F15, F12]. Drepper trata o cache de instruções e código automodificável em seção própria [F14].
- **Escrita, write combining e buffers.** Drepper cobre o comportamento de escrita (write-through, write-back) e Fabian pede consciência do write buffer: gravar em memória contígua e compacta, e uma única vez por transformação [F14, F9, F10].
- **Acesso sequencial e ordem dos laços.** O último índice de um array multidimensional deve variar no laço mais interno; acesso para trás é pior que para a frente e acesso aleatório é muito pior [F15].
- **Memória não é uniforme: NUMA e TLB.** Drepper trata NUMA, afinidade e política de memória; Acton estende o raciocínio de NUMA até I/O e dados pré-construídos [F14, F12]. Para o dono do plano o mínimo é saber que existe e quando o custo aparece (multi-socket, servidores), sem implementar.

### Unidade 3: Layout de dados

- **Tamanho, alinhamento e padding de struct.** Um tipo é acessado de forma ótima em endereço divisível pelo seu tamanho; membros reordenados podem reduzir o tamanho da struct, e o alinhamento de membros pode desperdiçar cache [F15]. A pessoa precisa calcular `sizeof` e `offsetof` à mão e usar `alignas(64)` para alinhar um array à cache line [F15].
- **Alinhamento de blocos alocados dinamicamente.** Agner nota que memória alocada pode não vir otimamente alinhada e remete a uma seção própria sobre alinhar memória dinâmica para vetorização; no C do dono do plano isso vira `aligned_alloc` ou o alinhamento embutido no alocador próprio [F15, F19].
- **AoS versus SoA.** O mesmo laço lê só alguns campos; com AoS a linha traz campos mortos, com SoA cada linha traz só o que o laço usa [F9, F30, F1]. O custo: SoA pode piorar acesso aleatório e complica passar "o objeto" para outro código [F30]. Agner mostra o caso inverso: dois arrays lidos em ordem alternada `a[i], b[i]` ganham ao virar array de structs [F15].
- **Hot/cold splitting.** Campos raramente lidos (Nystrom usa o loot de um inimigo) saem para uma estrutura separada apontada pela parte quente, para a linha de cache só levar dado frequente [F11]. O limite entre quente e frio é difícil de traçar em jogo real e pede medição [F11].
- **Arrays contíguos no lugar de ponteiros.** Trocar entidades ligadas por ponteiros por um array plano por tipo de componente foi, no exemplo de Nystrom, cerca de 50x no laço de atualização; menos `->` é sinal de melhora [F11]. Acton resume o diagnóstico em "onde há um, há muitos" e em tratar o caso comum primeiro, não o mais genérico [F12].
- **Packed data (ativos na frente).** Manter partículas ativas no início do array e um contador elimina a flag `active` por elemento e reduz branches mal previstos; ativar e desativar vira troca de posição [F11].
- **Booleanos em structs.** Acton mostra que `bool` em struct tem densidade de informação muito baixa: compactando 10.000 frames de um flag ele chega a cerca de 0,73 bit por frame de informação real contra 128 bytes de cache lines tocadas por frame [F12]. A alternativa é separar objetos por estado (tabela por estado, sem campo de estado) em vez de testar flag a cada leitura [F12, F10].
- **Estado como tabela, não como campo.** Fabian modela máquina de estados com o estado implícito na tabela em que a entidade está, transições coletadas em buffer e confirmadas depois do passo, o que dá determinismo independente da ordem dos sinais [F10]. Acton dá a mesma regra: guarde cada tipo de estado separado e os de mesmo estado juntos [F12].
- **Bitfields e compactação.** Sherbrooke INF709 lista bitfields e organização bit a bit; Agner trata bitfields, uniões e booleanos como construções com custo específico [F1, F15]. Aqui entra decidir quando compactar economiza linha e quando custa instruções.
- **Sorting, índices e busca orientados a dados.** Fabian dedica capítulos a busca e ordenação: manter dados ordenados versus ordenar quando precisar, busca binária versus estrutura amigável a cache (B-tree) [F9, F10]. No caso Max Payne 3 que ele relata, abandonar a lista ordenada mantida e ordenar uma vez para as duas consultas raras foi mais rápido [F10].
- **Normalização e tabelas.** O livro de Fabian parte de modelo relacional (formas normais, chaves primárias) para pensar estado de jogo como tabelas em vez de objetos [F9]. Para o dono do plano é a ponte entre ECS e o raciocínio de banco de dados; o aprofundamento dessa ponte pertence a D2 e T2.
- **Containers e a sua fragilidade.** Agner mostra que `std::vector` crescendo um a um fez sete alocações para dez elementos (tamanhos 1, 2, 3, 4, 6, 9, 13) e que `reserve` evita isso; lista encadeada paga uma alocação por nó, não é contígua e forma cadeia de dependência (cada ponteiro só carrega depois do anterior) [F15]. Em C, o equivalente é o array dinâmico com capacidade pré-calculada e a regra de não guardar ponteiro para elemento que pode se mover.
- **Estruturas que não aceitam array puro.** Sherbrooke INF709 trata type erasure, tipos soma e produto, `skip_list` e "facetas" como estruturas híbridas úteis em engines [F1]. Em C isso vira tagged union e tabelas de despacho; o que se leva é o custo de indireção, não a sintaxe.

### Unidade 4: Design orientado a dados como método

- **Os princípios de Acton.** Programa existe para transformar dados; sem entender os dados não se entende o problema; sem entender o custo não se entende o problema; sem entender o hardware não se raciocina sobre o custo; problemas que você provavelmente não tem criam problemas que você certamente terá [F12]. A pessoa deve conseguir aplicá-los a um sistema seu e justificar uma decisão com eles.
- **Latência e vazão só coincidem em sistema sequencial.** Acton usa essa distinção para argumentar que processar em lote muda o custo por item, e a regra "onde há um, há muitos" para procurar o lote no eixo do tempo [F12]. Isso fundamenta organizar o trabalho por sistema em vez de por objeto.
- **Exemplo do Ogre `Node`.** Acton revisa o `Ogre::Node` e aponta bools e decisões de última hora, leituras fantasma (reler membro de dentro do laço por medo de aliasing), generalização excessiva (construtor complexo implica leituras não gerenciadas) e restrições indefinidas (strings e nomes de arquivo) [F12]. Cada item vira regra: içar leituras invariantes para fora do laço, não pagar por generalidade, fazer offline o que dá para fazer offline (hashes de string pré-calculados) [F12].
- **Passos de Acton para consertar: organizar, triar, reduzir desperdício.** Separar estados para raciocinar sobre eles, pesar cada caso por probabilidade × quantidade e só então reduzir desperdício com a conta de leituras [F12]. Aplicar o mesmo processo recursivamente em sub-rotinas.
- **Pipeline de dados em vez de modelo de objetos.** Na aula de Cal Poly, um `Node` com colisão, animação, transformação e render vira arrays por estágio (`CollisionData`, `TransformData`, `RenderData`) processados por funções por estágio, e a observação é que cache miss custa cerca de uma ordem de grandeza mais que uma operação cara como raiz quadrada [F13]. O mesmo curso ressalva que hierarquias não são sempre erradas (culling por frustum usa hierarquia) [F13].
- **Quando objetos custam caro: virtual e indireção.** Fabian cita cerca de 600 ciclos por carga em console moderno sem acerto de cache e estima cerca de 1800 ciclos desperdiçados por uma única chamada virtual em um jogo grande [F10]. É afirmação do autor, não medição reproduzível aqui; serve para dar ordem de grandeza.
- **Componentes sem hierarquia.** Fabian descreve o caminho de componentes na prática, de "away from the hierarchy" a gerentes e "não existe entidade" [F9]. Bitsquid mostra a implementação: entidade é um inteiro, cada `ComponentManager` guarda os seus dados e atualiza todos de uma vez, com estrutura de arrays num único buffer [F23].
- **ECS: archetype versus sparse set.** No FAQ de Mertens, archetype guarda entidades em tabelas (componentes como colunas) com iteração rápida e query que reutiliza tabelas já combinadas; sparse set favorece adicionar e remover componente; nenhuma das duas vence em tudo e estruturas espaciais ou árvores são fracas em ECS [F30]. O detalhe de como arquitetar o jogo em cima disso é de D2/T2; aqui interessa o custo de memória de cada escolha.
- **Casos de redesenho real.** Fabian relata o caso Outsider (checar dirty bit antes de chamar código virtual faz a CPU carregar o código à toa; solução: juntar as instâncias a atualizar num array local) e o do renderizador Broadsword (lista plana de ponteiros no lugar do scene graph) [F10]. Nikolov (Coherent) refez animações CSS num motor de navegador em estilo orientado a dados; só o resumo foi lido, não os números [F31].
- **Limites do método.** Fabian dedica um capítulo a "o que está errado" (mapear o problema, estado interno, divisão de trabalho) e um a manutenção (ciclos de vida, evitar ponteiros, bad state); Acton diz explicitamente que se trata de lembrar princípios, não de ideia nova, e resposta à cultura do C++ [F9, F12]. A pessoa deve ser capaz de dizer onde dados em arrays atrapalharam (código de uma vez só, UI, lógica irregular).

### Unidade 5: Alocadores

- **Tempo de vida como critério de projeto.** gingerBill organiza alocação em tamanho, vida útil e uso, e estima que cerca de 95% das alocações têm tamanho e tempo de vida conhecidos; gerações: permanente, transitória (por ciclo, como um frame) e scratch [F19]. Fleury chega no mesmo ponto: `malloc/free` permite tempos de vida arbitrários e sobrepostos, enquanto pilhas aninham, e arenas dão "muitas pilhas" [F20].
- **Alocador linear/arena.** Um bloco de memória e um deslocamento; alocar avança o deslocamento (O(1)), liberar é no-op e a memória volta inteira com `reset` ou savepoint [F19, F21]. Sem cabeçalho por alocação, pode envolver memória somente-leitura, e a instância cabe em uma cache line [F21].
- **Alinhar para frente.** `alinhado = (p + a - 1) & ~(a - 1)` vale para `a` potência de dois (verificada com `(x & (x-1)) == 0`); o alinhamento padrão do exemplo é `2*sizeof(void*)` e é calculado sobre o endereço absoluto, depois convertido para deslocamento [F19].
- **Overflow aritmético no alocador.** Alinhamento ou tamanho grandes podem estourar a conta de ponteiro e voltar para endereço menor; é preciso checar depois de alinhar e depois de somar o tamanho [F21].
- **Redimensionar a última alocação.** Se o bloco é o mais recente (`buf + prev_offset == old`), cresce no lugar; senão aloca e copia `min(old, new)` [F19]. Por isso o alocador guarda `prev_offset` e `curr_offset`.
- **Memória temporária e scratch arenas.** `ArenaTempBegin/End` salvam e restauram a posição para criar sub-vidas; arenas scratch por thread recebem uma lista de arenas "em conflito" para nunca devolver uma que guarda resultado, e com uma arena persistente por caminho de chamada bastam duas scratch [F20]. Armadilha: passar a arena persistente onde se espera scratch libera os resultados em silêncio [F20].
- **Frame arena e double buffering.** Arena limpa a cada frame; duplicada, mantém válido o dado do frame anterior [F20]. Bitsquid chamava o equivalente de `FrameAllocator` (pointer-bump, liberado de uma vez) [F22].
- **Stack allocator (LIFO).** Libera por bloco, avançando o deslocamento para trás; cada alocação leva um cabeçalho (padding, offset anterior ou tamanho) para o `free` saber o quanto recuar; a versão solta não impõe LIFO e a rígida guarda `prev_offset` e dá assert em ordem errada [F19]. A versão com padding de um byte limita o alinhamento a 128 [F19]. gingerBill recomenda arena com checkpoints na maioria dos casos e deixa o stack para quando há construtores e destrutores [F19].
- **Double-ended stack.** Cresce dos dois extremos do buffer, aproveitando melhor a memória com pouca fragmentação, desde que os extremos não se cruzem [F19].
- **Pool allocator.** Divide um buffer em chunks de tamanho igual e mantém uma free list no próprio chunk livre (nó no início do chunk); `alloc` tira a cabeça, `free` empilha a cabeça; O(1) e quase sem fragmentação [F19]. O chunk precisa caber o nó da lista, ser arredondado ao alinhamento e a contagem é `buf_len / chunk_size` (a sobra é perdida) [F19].
- **Armadilhas do pool.** Um tamanho e um alinhamento por pool; pool vazio é erro, então se dimensiona para o pico; `free` que só confere "ponteiro dentro do buffer" não pega ponteiro desalinhado nem double free; `memset` por alocação tem custo [F19]. Pool crescível se compõe sobre arena com free list de entidades devolvidas [F20].
- **Interface única de alocador.** Bitsquid usa uma interface (`allocate(size, align)`, `deallocate(p)`, `allocated_size(p)`) com instâncias separadas por subsistema; código de engine só aloca por ela (um assert pega `malloc`/`new`), cada alocador conta alocações e bytes e o destrutor dá assert se sobrou algo, o que acha vazamento no desligamento [F22]. Em C, é uma struct de função e ponteiro de contexto.
- **Alocador proxy e de rastreio.** Um proxy repassa a outro alocador e soma uso por subsistema (por exemplo "som"); um trace allocator guarda a pilha de chamadas de cada alocação e só é ligado nos suspeitos por custo [F22].
- **Alocador de uso geral e hierarquia.** Bitsquid usa um `HeapAllocator` sobre dlmalloc, um `PoolAllocator`, o `FrameAllocator` e um `PageAllocator` de páginas do SO, e alocadores podem ter um alocador de apoio que fornece blocos grandes [F22]. A conclusão a defender é qual camada atende a que tempo de vida.
- **`realloc` e determinismo.** Bitsquid omite `realloc` por ser não determinístico, preferindo otimização explícita [F22]. Em C, é uma decisão de interface.
- **Thread safety por alocador.** Bitsquid define segurança de thread por alocador (a maioria segura, alguns mais rápidos sem segurança); o texto de Fleury não trata do assunto e leitores perguntam sobre TLS e push/pop não atômicos [F22, F20]. A decisão exata de quem sincroniza fica para T11.
- **Design de alocador de uso geral: free list fragmentada.** O mimalloc usa uma free list por página (64 KiB) em vez de uma por classe de tamanho, para que objetos alocados em sequência fiquem próximos; frees de outras threads vão para uma lista própria por página, evitando atômicas no caminho rápido; a lista local de frees vira a de alocação quando esta esvazia, dando um "ritmo temporal" [F29]. Núcleo com menos de 3500 linhas, metadados de cerca de 0,2% e até 1/8 de desperdício nas classes de tamanho [F29]. Serve como referência de como um alocador real trata localidade; não é exercício deste nó.
- **Free-space management clássico.** OSTEP dedica um capítulo a Free Space Management (depois de Address Translation e Segmentation) e outro à Memory API; CMU 15-213 tem duas aulas de dynamic memory allocation e o malloclab (implementar `malloc`, `free`, `realloc` pesando espaço e tempo) [F17, F6, F7]. É a base teórica (fragmentação interna e externa, first-fit e semelhantes) para entender por que arenas e pools evitam o problema.
- **Contar e achar vazamentos.** CS:APP/Cachelab à parte, GEA 4ª edição separa "Memory Leak and Corruption Detection" e "In-Game Memory Stats and Leak Detection" [F16]. Alocador próprio com contagem (Bitsquid) cobre a primeira metade; ferramentas de vazamento externas ficam como apoio de B1.

### Unidade 6: Handles, pools de objetos e identidade

- **Handle como índice com geração.** Weissflog descreve o handle: bits baixos como índice no array do sistema, bits altos como tag; na versão de 2018 a tag é um contador de geração por slot, incrementado ao liberar [F24]. Bitsquid usa um id de 30 bits (22 de índice, 8 de geração) para cerca de 4 milhões de entidades [F23].
- **Validar handle na conversão para ponteiro.** O índice é conferido contra o tamanho, o slot precisa estar ativo, e o handle completo é comparado ao guardado no slot; falha de comparação é acesso pendurado [F24]. Em Bitsquid, `alive(e)` compara a geração em um único acesso a array [F23].
- **Reuso de índices e estouro de geração.** Se um contador estoura, o slot pode ser desativado até um ponto seguro (troca de fase); a ordem de reuso (LIFO ou FIFO) muda a taxa de repetição de tags; Bitsquid só reutiliza índices quando a fila tem mais de 1024, para a mesma id demorar a reaparecer [F24, F23]. Com 8 bits, mais de 256 criações no mesmo slot podem duplicar um id [F23].
- **Armadilhas dos handles.** Destruir uma entidade morta pode duplicar o índice na fila ou matar uma viva que reutilizou o slot; e não se guarda o ponteiro obtido de um handle entre chamadas, porque o array pode se mover [F23, F24].
- **Por que handles ajudam o layout.** Como o código de fora só vê índices, o sistema pode mudar de AoS para SoA, manter itens quentes contíguos e crescer o array sem invalidar referências, e dá para salvar handles em disco; leaks aparecem comparando contagem com um teto [F24].
- **Remoção por troca com o último.** Para manter o array denso, remover um item copia o último sobre ele; o índice do item movido precisa ser atualizado no mapa de handles. (Não consegui abrir a parte do Bitsquid que cobre isso; o mecanismo está implícito no relato de Nystrom sobre "packed data" [F11].)

### Unidade 7: Memória virtual, páginas e o sistema operacional

- **Reserve versus commit.** Reservar espaço de endereço virtual não gasta memória física; commitar páginas sob demanda faz o alocador crescer mantendo a memória contígua [F21, F20]. Fleury cita `VirtualAlloc` e que o limite de endereço depende da plataforma (38 bits no Nintendo Switch) [F20].
- **Granularidade e custo de commit.** Commit e decommit são chamadas ao kernel que atualizam tabelas de página e invalidam entradas da TLB; commitar em blocos maiores (por exemplo 128 KB) em vez de 4 KB reduz esse custo, e um `Reset` que decommita tudo pode commitar e decommitar demais sem uma política de folga [F21].
- **Esgotamento.** Espaço virtual é finito (2 a 4 GB em 32 bits) e commit pode falhar por fragmentação da memória física, principalmente se páginas de 2 MB e de 4 KB forem misturadas [F21].
- **Page fault, páginas grandes e mapeamento de arquivo.** O curso de Muratori inclui sondar o comportamento de page fault do SO, paginação de quatro níveis, técnicas de mapeamento de páginas, leituras mais rápidas com páginas grandes e arquivos mapeados em memória (alguns como bônus) [F18]. Drepper trata TLB, impacto da virtualização e otimização de page fault [F14].
- **Memória virtual como conhecimento de base.** OSTEP cobre tradução de endereço, paginação, TLB, tabelas de página avançadas e swapping, e CMU 15-213 tem duas aulas de memória virtual; isso é pré-requisito vindo de A7 e fica aqui só como referência [F17, F6].

### Unidade 8: Compilador, assembly e vetorização

- **Ler o que o compilador gerou.** O curso de Muratori inclui inspecionar o assembly do laço, intuir latência e vazão, analisar cadeias de dependência, ver diagramas de CPU e usar uops.info [F18]. DigiPen CS 315 ensina assembly "para análise, debugging e otimização" [F2]; USC ITP 485 tem duas atividades de assembly e uma de cache em sala [F3].
- **Aliasing e "leituras fantasma".** Em um exemplo, o MSVC relia e retestava um membro dentro do laço por causa de regras conservadoras de aliasing; Acton manda içar leituras e branches invariantes para fora do laço mesmo quando "deveriam estar em registrador" [F12]. Fabian cita `restrict` mas avisa que pode depender do fornecedor, e manda conferir o assembly [F10]; Agner tem seção sobre obstáculos à otimização pelo compilador e sobre conferir o que o compilador faz [F15].
- **Cadeias de dependência e vazão de execução.** Agner trata dependency chains e execution unit throughput; Muratori ensina a medir latência versus vazão e a interleaving de cadeias para esconder latência [F15, F18]. Lista encadeada é caso de cadeia de dependência de memória [F15].
- **Predição de desvio e branches.** Fabian trata predição de desvio e execução especulativa; Cachegrind simula desvios mal previstos e Muratori dedica aulas à predição [F9, F26, F18]. Acton liga branch a dado: bool testado a cada item gera decisão repetida [F12].
- **SIMD e SoA.** Muratori cobre SIMD (máscaras, shuffles, gather, transposição), Fabian cobre SIMD e autovetorização, GEA 4ª edição tem seção "SIMD/Vector Processing" [F18, F9, F16]. Vetorização exige dado contíguo sem branch nem chamada de função [F30]. Agner trata alinhamento para vetor e despacho por conjunto de instruções [F15].
- **Otimização em tempo e em espaço.** Sherbrooke INF709 fala em otimização local versus sistêmica e em "equilíbrio sistêmico": otimizar um ponto pode piorar o todo [F1]. A pessoa deve distinguir otimização de trecho de redesenho de dados.

### Unidade 9: Concorrência e memória (fronteira com B3)

- **False sharing.** Dados escritos por threads diferentes na mesma cache line geram sincronização de cache cara; Nystrom manda colocar esses dados em linhas separadas, e Drepper mede o efeito (cerca de 1500 ciclos por item em uma de suas medições com várias threads) [F11, F14]. Fabian lista "false sharing" nas técnicas de ajudar o compilador [F9].
- **Alocação em ambiente paralelo.** O MIT 6.172 dedica uma aula a alocação paralela de memória depois de uma aula de storage allocation, e CMU 15-213 liga memória e sincronização [F5, F6]. Em B2 basta: alocador por thread, scratch arena por thread, e o problema de free feito por outra thread (que o mimalloc resolve com lista própria) [F20, F29].
- **Cache-oblivious e tiling.** MIT 6.172 tem aulas de caching e algoritmos eficientes em cache, e cache-oblivious, com o laboratório Cachegrind; Sherbrooke cita "Cache-Oblivious" no plano [F5, F1]. Tiling (dividir a matriz em blocos) é a mesma ideia que Agner usa contra o critical stride [F15].

## Como aparece na prática

- Insomniac (engine team) → programa em C/C++ (cerca de 70% C++), sem STL, com alocadores próprios em quantidade e ferramentas de depuração próprias; mede em 33 ms por frame [F12].
- Bitsquid/Stingray → toda alocação passa por uma interface de alocador, com proxy por subsistema, rastreio de pilha só nos suspeitos e assert em `malloc` e `new` do código de engine [F22].
- Bitsquid → entidade é um id de 30 bits (22 de índice, 8 de geração) e cada componente tem um gerente que atualiza tudo em lote [F23].
- Sokol (Weissflog) → recursos acessados por handle índice+geração, o que permite trocar o layout sem tocar quem usa [F24].
- Max Payne 3 (relatado por Fabian) → lista de dano sem ordenação mantida foi mais rápida; consultas raras ordenam uma vez [F10].
- Game Programming Patterns (Nystrom) → array contíguo por componente trouxe cerca de 50x num laço de atualização [F11].
- Mike Acton, review do Ogre `Node` → leituras fantasma, bools e generalização; passos de organizar, triar e reduzir desperdício [F12].
- Albrecht (via Fredriksson) → cerca de 10x ao trocar um laço por objeto por streaming, sem SIMD nem assembly [F25].
- mimalloc (Microsoft Research) → alocador de uso geral com free list por página para localidade, núcleo de menos de 3500 linhas; o relatório cita ganhos de 7% e 14% sobre tcmalloc e jemalloc no redis [F29].
- CMU 15-213 → cachelab (simulador de cache e transposição que minimiza misses) e malloclab (malloc/free/realloc) como laboratórios [F7].
- MIT 6.172 → projetos quinzenais de otimização de um programa (matrizes, depois jogo Leiserchess) entremeados com aulas de medição, alocação e cache [F5].
- Coherent Labs (Nikolov) → redesenho de animações CSS de um motor de navegador em estilo orientado a dados, comparado ao Chromium [F31, só citada].

## Armadilhas e erros comuns

- **Medir sem repetir e sem aquecer.** Page faults e cache fria da primeira passada contaminam a medição; é por isso que Muratori usa repetition testing [F18].
- **Confiar no modelo do Cachegrind como se fosse hardware.** Ele não modela TLB, kernel nem especulação e imita um cache do começo dos anos 2000; serve para comparar versões, e o manual manda recorrer a `perf` para o comportamento real [F26].
- **Otimizar sem símbolos ou sem frame pointer.** O perfil sai com endereços ou com pilhas quebradas [F27, F26].
- **Otimizar o que parece lento.** Fredriksson e Acton avisam que a raiz quadrada não é o custo; a leitura que falta o cache é [F25, F12].
- **Hot/cold e SoA aplicados por reflexo.** Nystrom diz que a fronteira quente/fria é difícil e que SoA pode piorar acesso aleatório; Fabian dá o caso de acesso alternado `a[i], b[i]` em que AoS ganha [F11, F30, F15].
- **Matriz com potência de dois.** 512×512 custou cerca de seis vezes mais por conflito no L2; preenchimento de linha resolve [F15].
- **Passar a arena errada.** Dar uma arena persistente onde se espera scratch libera resultados em silêncio [F20].
- **Arena sem cuidado com aritmética de ponteiro.** Overflow na soma de alinhamento e tamanho gera ponteiro para trás; o código de exemplo de gingerBill tem bugs (não compila numa versão, falta checagem de NULL e de limite no redimensionamento), então é para ler, não para copiar [F21, F19].
- **Double free em pool e stack.** O pool de exemplo só confere que o ponteiro está no buffer; o stack solto ignora double free sem avisar [F19].
- **Pool vazio dimensionado para o caso médio.** Pool precisa ser dimensionado para o pico [F19].
- **Chamar `destroy` em entidade já morta, ou reaproveitar índice cedo demais.** Mata entidade viva ou duplica id; 8 bits de geração se repetem após 256 reciclagens do slot [F23].
- **Guardar o ponteiro de um handle.** O array pode crescer ou o slot ser reutilizado [F24].
- **Commit e decommit frequentes.** Cada chamada ao kernel atualiza tabelas de página e a TLB; sem folga o alocador virtual pode oscilar [F21].
- **Misturar páginas de tamanhos diferentes.** A memória física fica com buracos pequenos demais para uma página grande [F21].
- **Aliasing pessimista.** Leituras repetidas de membro dentro do laço; a correção é içar a leitura e conferir o assembly [F12, F10].
- **Ordenar ou manter ordem sem precisar.** Fabian pergunta se a pessoa realmente precisa ordenar antes de investir em estrutura ordenada [F9, F10].
- **Achar que arena resolve vazamento "de graça".** Fleury argumenta que vazamentos são muitas vezes inofensivos porque o SO devolve a memória na saída, e que o problema real é o tempo de vida entrelaçado; a contrapartida é que a arena não libera itens individuais [F20].

## Fora do alvo

- **Profiling de GPU e de frame de jogo inteiro** (Tracy com GPU, Intel/AMD tools): pertence a D7 e a R-nós de render; aqui só o princípio de medir.
- **Programação lock-free, atômicas, modelo de memória e transactional memory:** Drepper e GEA cobrem; pertence a B3 [F14, F16].
- **NUMA e hardware de servidor em detalhe:** Drepper dedica capítulo; o dono do plano faz jogos para máquina de cliente. Basta saber que existe [F14].
- **Estrutura interna de DRAM, protocolo de acesso e temporizações:** Drepper capítulo 2; hardware, não decisão do programador de jogo [F14].
- **Y86, pipeline simulado e arquitetura de processador:** o Architecture Lab do CS:APP é de A7 [F7].
- **Garbage collection e smart pointers de C++:** S8 e B1 C++; INF709 cobre smart pointers (`ptr_partage`, `observer_ptr`) como técnica de C++ [F1].
- **Template metaprogramming e despacho por CPU em detalhe:** Agner capítulos 14 e 16; só vale se a engine precisar de múltiplos conjuntos de instruções [F15].
- **Streaming de assets e I/O de arquivo:** Muratori cobre leitura de arquivo sobreposta à computação; fica com T-nós de recursos [F18].
- **Ferramentas de vazamento e corrupção** além do alocador próprio: B1 [F16].

## Livros e materiais para fichar

| Obra | Capítulos ou partes que servem | Unidades | Por que esta e não outra |
|---|---|---|---|
| Richard Fabian, *Data-Oriented Design* (versão online, 2018) [F9] | Existential Processing; Component Based Objects; Searching; Sorting; Optimisations; Helping the compiler; What's wrong? | 3, 4, 8 | É a obra de referência do nó na árvore; o sumário que abri tem os capítulos acima. Há também uma versão beta online com capítulos diferentes ("In Practice", "Design Patterns"), que usei em F10. |
| Mike Acton, "Data-Oriented Design and C++" (CppCon 2014) [F12] | Slides inteiros (cerca de 200) | 2, 3, 4, 8 | Tem as contas de cache line e a revisão do Ogre; as slides abri em PDF e conferi o texto. |
| Ulrich Drepper, *What Every Programmer Should Know About Memory* (v1.0) [F14] | Cap. 3 (CPU caches), 4 (virtual memory), 6 (o que programadores podem fazer), 7 (ferramentas) | 2, 7, 9 | Fonte primária das curvas de working set e do false sharing; só li o sumário e trechos. |
| Agner Fog, *Optimizing software in C++* [F15] | Cap. 9 (compilador), 10 (memória), 11 (multithread), 13 (vetores), 17 (testar velocidade) | 2, 3, 8 | Gratuito e com tabelas medidas (transposição, vector). |
| Jason Gregory, *Game Engine Architecture* 4ª ed. [F16] | 2.3, 2.4, 3.3 a 3.5, 4.10, 6.2, 6.3, 10.8, 10.9 | 1, 3, 5, 8 | Indicado na árvore; o sumário que abri (4ª edição) mostra as seções de memória, containers e profiling. A forma de organizar o código vem de B2 e D2, como diz a árvore. |
| Bryant e O'Hallaron, *CS:APP* 3ª ed. [F6, F7, F8] | Cap. de otimização de programa, hierarquia de memória, memória virtual, alocação dinâmica | 2, 5, 7, 8 | É o texto de CMU 15-213 e A7. Não consegui abrir o sumário numerado; o que li foram o cronograma da disciplina e a página de laboratórios. |
| Robert Nystrom, *Game Programming Patterns*, cap. Data Locality [F11] | O capítulo inteiro | 3, 4 | Indicado na árvore para D2; mostra contiguous arrays, packed data e hot/cold com exemplos curtos em C++. |
| Casey Muratori, *Performance-Aware Programming* (Computer Enhance) [F18] | Parts 2 e 3 (profiling básico; moving data) | 1, 2, 7, 8 | Curso com exercícios e testador de repetição; cobre page faults e cache de forma que nenhum livro da lista cobre. |
| Arpaci-Dusseau, *OSTEP* [F17] | Caps. 13 a 23 (memória virtual), em especial 14 e 17 | 5, 7 | Gratuito, citado na árvore para A7; o capítulo de free space management fundamenta os alocadores. |
| gingerBill, "Memory Allocation Strategies" (partes 1 a 4 lidas) [F19] | Partes 1 a 4 | 5 | Passo a passo de arena, stack e pool com código; deve ser lido com atenção aos bugs que o próprio autor deixa. |
| Ryan Fleury, "Untangling Lifetimes: The Arena Allocator" [F20] | Artigo | 5 | Argumento de tempo de vida e scratch arenas, em C. |
| Nicolas Frechette, série "Memory Allocators" [F21] | Linear allocator; virtual memory aware linear allocator | 5, 7 | Mostra reserve/commit com números e armadilhas. |
| Bitsquid (Niklas Frykholm), "Custom Memory Allocation in C++" e "Building a data-oriented entity system" [F22, F23] | As duas postagens | 4, 5, 6 | Relato de quem construiu a engine. |
| MIT 6.172 *Performance Engineering of Software Systems* (OCW, 2018) [F5] | Calendário: L10 Measurement and Timing, L11 e L12 Storage Allocation, L14 e L15 Caching | 1, 5, 9 | Curso inteiro de desempenho com projetos; sugiro usá-lo como roteiro de laboratórios. |

## Fontes

Todas com (lida), salvo indicação.

- **F1.** Plano de curso INF709 "Concepts spécialisés de programmation en jeu vidéo", Patrice Roy, versão de 18/12/2023, Université de Sherbrooke (CeFTI). URL original: https://www.USherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF709.pdf. Li o texto transcrito em `pesquisa-curriculos/sherbrooke.md`, não a URL (lida pela cópia do repositório). Tirei: conteúdos (otimização em tempo e espaço, organização de dados, acesso eficiente a cache, type erasure, tipos soma e produto, estruturas híbridas), cronograma (organização, tamanho e alinhamento, AoS vs SoA, SOO e SSO, cache e cache-oblivious, data-invariant, bit a bit e bitfields, pooling) e avaliação.
- **F2.** DigiPen, catálogo de CS 315 Low-Level Programming e CS 391 Code Analysis and Optimization, via `pesquisa-curriculos/digipen.md` (lida pela cópia do repositório). Tirei: assembly para análise e otimização, caches e padrões de acesso a memória.
- **F3.** USC ITP/TAC 485 Game Engine Architecture, Spring 2025 (Matt Whiting), via `pesquisa-curriculos/nav-usc-syllabi-programacao.md` (lida pela cópia do repositório). Tirei: atividades de assembly, cache, pool e profiling no cronograma; uso do Gregory 3ª ed.
- **F4.** Abertay University, CMP208 e CMP316, via `pesquisa-curriculos/nav-abertay-modulos.md` (lida pela cópia do repositório). Tirei: CMP208 trata cache, localidade, alinhamento, memória virtual, branch prediction e NUMA em hardware de console; CMP316 lista Memory Management e Object Management. Não é citado individualmente nos tópicos.
- **F5.** MIT OCW 6.172 Performance Engineering of Software Systems, Fall 2018: https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/pages/syllabus/ e .../pages/calendar/ (lida). Tirei: calendário com Measurement and Timing, Storage Allocation, Parallel Storage Allocation, Caching, Cache-Oblivious, labs de profiling e Cachegrind, projetos 1 a 4.
- **F6.** CMU 15-213 Introduction to Computer Systems, cronograma: https://www.cs.cmu.edu/~213/schedule.html (lida). Tirei: aulas The Memory Hierarchy, Cache Memories, Virtual Memory, Dynamic Memory Allocation (Basic e Advanced), Code Optimization; labs cachelab e malloclab. Observação: a página mostrava o cronograma de um semestre de outono sem indicar o ano na resposta.
- **F7.** CS:APP labs: https://csapp.cs.cmu.edu/3e/labs.html (lida). Tirei: descrição do Cache Lab e do Malloc Lab.
- **F8.** CS:APP 3ª ed., página inicial: https://csapp.cs.cmu.edu/3e/home.html (lida). Tirei apenas a lista de assuntos; o sumário numerado está em PDF separado que não abri.
- **F9.** Richard Fabian, *Data-Oriented Design*, versão online reduzida (2018-10-08): https://www.dataorienteddesign.com/dodbook/ (lida). Tirei o sumário completo.
- **F10.** Richard Fabian, versão beta online do mesmo livro: https://www.dataorienteddesign.com/dodmain/node8.html (State machines), node14 ("In Practice"), node16 ("Design Patterns") e a página "What's wrong?" que abri ao tentar node17 (lida). Tirei casos Outsider, Broadsword, Max Payne 3, GODUS; custo de virtual; `restrict`. Nota: esta versão tem numeração de capítulos diferente da F9.
- **F11.** Robert Nystrom, *Game Programming Patterns*, "Data Locality": https://gameprogrammingpatterns.com/data-locality.html (lida).
- **F12.** Mike Acton, "Data-Oriented Design and C++", CppCon 2014, slides em PDF (cópia de terceiros): https://neil3d.github.io/assets/img/ecs/DOD-Cpp.pdf (lida, texto extraído com `pdftotext`). A página oficial dos slides não foi aberta; a cópia pode diferir.
- **F13.** Cal Poly CSC 476, Lecture 9: Data-Oriented Design: https://calpoly-iandunn.github.io/csc476/lectures/09-data-oriented-design (lida).
- **F14.** Ulrich Drepper, *What Every Programmer Should Know About Memory*, versão 1.0: https://www.akkadia.org/drepper/cpumemory.pdf (lida pelo PDF baixado e extraído; li o sumário e trechos, não o documento inteiro).
- **F15.** Agner Fog, *Optimizing software in C++* (PDF, direitos 2004 a 2026): https://www.agner.org/optimize/optimizing_cpp.pdf (lida, sumário e seções 10.1 a 10.10 em parte).
- **F16.** Jason Gregory, *Game Engine Architecture* (4ª edição), sumário: https://www.gameenginebook.com/toc.html (lida).
- **F17.** Arpaci-Dusseau, *Operating Systems: Three Easy Pieces*, índice: https://pages.cs.wisc.edu/~remzi/OSTEP/ (lida, só lista de capítulos).
- **F18.** Casey Muratori, *Performance-Aware Programming*, índice: https://www.computerenhance.com/p/table-of-contents (lida, só títulos de lições).
- **F19.** gingerBill, "Memory Allocation Strategies", partes 1 a 4: https://www.gingerbill.org/article/2019/02/01/memory-allocation-strategies-001/ e as de 08, 15 e 16/02/2019 (lidas).
- **F20.** Ryan Fleury, "Untangling Lifetimes: The Arena Allocator": http://www.dgtlgrove.com/p/untangling-lifetimes-the-arena-allocator (lida, após redirecionamento do domínio rfleury.com).
- **F21.** Nicolas Frechette, "Linear Allocator" (2015-05-21) e "Virtual Memory Aware Linear Allocator" (2015-06-11): https://nfrechette.github.io/2015/05/21/linear_allocator e .../2015/06/11/vmem_linear_allocator/ (lidas).
- **F22.** Bitsquid, "Custom Memory Allocation in C++" (2010): https://bitsquid.blogspot.com/2010/09/custom-memory-allocation-in-c.html (lida, os primeiros 100 mil caracteres).
- **F23.** Bitsquid, "Building a Data-Oriented Entity System (Part 1)": https://bitsquid.blogspot.com/2014/08/building-data-oriented-entity-system.html (lida).
- **F24.** Andre Weissflog, "Handles are the better pointers": https://floooh.github.io/2018/06/17/handles-vs-pointers.html (lida).
- **F25.** Andreas Fredriksson, "Optimizable code": https://deplinenoise.wordpress.com/2013/12/28/optimizable-code/ (lida; cita os números de Albrecht, cuja apresentação original não abri).
- **F26.** Valgrind, manual do Cachegrind: https://valgrind.org/docs/manual/cg-manual.html (lida).
- **F27.** Brendan Gregg, página do `perf`: https://www.brendangregg.com/perf.html (lida, primeiros 100 mil caracteres).
- **F28.** Tracy Profiler, README do repositório: https://github.com/wolfpld/tracy (lida; o manual em PDF não abriu).
- **F29.** Leijen, Zorn e de Moura, "Mimalloc: Free List Sharding in Action", MSR-TR-2019-18: https://www.microsoft.com/en-us/research/uploads/prod/2019/06/mimalloc-tr-v1.pdf (lida, introdução e seção 2).
- **F30.** Sander Mertens, ECS FAQ: https://github.com/SanderMertens/ecs-faq (lida).
- **F31.** Stoyan Nikolov, "OOP Is Dead, Long Live Data-oriented Design", CppCon 2018. (só citada) Apareceu em resultado de busca com resumo e links de slides; não abri slides nem vídeo, por isso não há número tirado dela.

## Sem fonte conferida

- Remover item por troca com o último e atualização do mapa de handles: o mecanismo é o de "packed data" de Nystrom (F11), mas não abri uma fonte que o descreva por inteiro para entidades.
- Alinhamento com `aligned_alloc`, `posix_memalign` e `_aligned_malloc` em C: a necessidade aparece em F15 e F19, mas não li documentação da libc nem do padrão C.
- Uso de `pahole`, `-Wpadded` ou equivalentes para inspecionar layout de struct: a página de Eric Raymond sobre structure packing não abriu (erro de certificado).
- Leitura de contadores de hardware no Windows (ETW, VTune, Intel PCM, Visual Studio): só abri `perf` (Linux). O dono do plano usa Windows.
- Valores de latência por nível (L1, L2, L3, RAM) em máquinas atuais: as fontes dão números de hardware antigo (consoles, Pentium 4, Piledriver).
- Estrutura de AoSoA como meio-termo entre AoS e SoA: não encontrei fonte aberta que a descreva.
- Allocator de slab/size classes e arenas por thread em alocadores reais (jemalloc, tcmalloc) além do mimalloc: só F29.

## Lacunas

- **Albrecht, "Pitfalls of Object Oriented Programming" (GCAP 09)**: o servidor `research.scee.net` recusou a conexão. Os números dele aparecem aqui só via Fredriksson (F25).
- **CMU 15-213 de outono de 2024** (`/afs/.../15213-f24/`): redirecionou para login. Usei a página pública `/~213/schedule.html`, de um semestre não identificado.
- **Sumário numerado do CS:APP 3ª ed.**: está em PDF de prefácio que não abri. Os capítulos de otimização, memória e VM são citados só por assunto.
- **Manual do Tracy (`tracy.pdf`)**: o download redirecionou para um endereço longo que não busquei; só li o README.
- **Slides de Acton**: li uma cópia de terceiros do PDF, não o repositório oficial do CppCon. O vídeo não foi visto, então a argumentação oral não entra.
- **Nikolov (Coherent)**: só resultados de busca; sem números.
- **Molecular Musings (série de alocadores)**: não achei a série; usei gingerBill, Fleury, Frechette e Bitsquid no lugar.
- **Syllabus do Cornell CS 3152** (citado no mapa): a página de leituras não traz nada de memória ou desempenho; não houve aula ou laboratório relacionado a B2 nas páginas que abri. O mapa cita Cornell para B2, mas não consegui confirmar o motivo.
- **ISART e Sherbrooke INF709**: ISART só aparece nos arquivos do repositório como "profiling e otimização sob UE5 e Unity 6", de pouco uso para o dono do plano; INF709 foi lido pela cópia do repositório.
- **Discordâncias**: Drepper e o Cachegrind descrevem hardware antigo (a linha de cache de 64 bytes é a mesma, os tamanhos e latências não); Nystrom diz 64 a 128 bytes por linha, Acton e Agner usam 64. Fabian e Acton discordam em estilo (Fabian modela com tabelas relacionais, Acton com transformações e conta de cache), não em substância.
- **gingerBill** chama de "mau modelo mental" a divisão em stack e heap, enquanto os cursos de sistemas (CMU, A7) a usam; tratei os dois como complementares.
- **Material de coleta de lixo e de alocação em linguagens gerenciadas**: fora do alvo; não pesquisei.
