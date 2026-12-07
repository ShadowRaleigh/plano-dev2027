# B2 Memória e desempenho

Alvo: Domínio. Precisa antes: B1, A7, A3. Detalhado em 2026-12-04.

## Escopo

B2 cobre o projeto de sistemas de memória e desempenho para engine e ferramentas próprias: representar dados conforme os acessos reais, entender custos de hierarquia de memória e código de máquina, medir CPU e memória com repetibilidade, e implementar alocadores de arena e pool. O alvo Domínio pede criar essas soluções, explicar suas restrições e defender ganhos com números, não apenas conhecer nomes de técnicas. O ponto de partida é C em Windows; material de C++ e de engines comerciais fornece conceitos e contrapontos, não uma obrigação de reproduzir essas APIs.

B2 inclui método de profiling e otimização de sistemas, mas não toma para si a otimização de um nível, jogo ou gargalo de gameplay concreto, que fica em D7. O modelo de dados e a organização eficiente de coleções para gameplay ficam aqui como fundamentos; o desenho da arquitetura de gameplay, dos componentes e dos sistemas que percorrem entidades fica em D2, e o modelo de objetos da engine em T2. Sincronização, filas de tarefas e desenho de paralelismo pertencem a B3; aqui só entram seus efeitos mensuráveis na memória, como false sharing. Memória específica de GPU/renderização e orçamento de assets de um jogo ficam nos nós próprios desses sistemas. Valores de ferramentas e versões citados foram conferidos em 2026-12-04 e devem ser revistos antes de uso.

## Tópicos

### Medição, hipótese e prova

- **Definir o sintoma antes da causa.** Formular o problema em observáveis — tempo, bytes ou variação — sem assumir antecipadamente que alocar, usar ponteiros ou um layout específico é a causa; Fabian separa definição do problema de análise. [F13]
- **Fixar critério de sucesso.** Relacionar o limite ao comportamento esperado do programa (p.ex. tempo de frame ou carga) e declarar a configuração de teste; não chamar de melhoria algo que não responde ao requisito. [F13, F5]
- **Escolher métrica pertinente.** Distinguir tempo por frame, CPU consumida, memória reservada, memória utilizada e alocação por operação; média de FPS não representa sozinha picos ou pressão de memória. [F13, F17, F18]
- **Reproduzir baseline.** Executar o cenário várias vezes sem alteração e registrar dispersão para saber se uma diferença posterior excede o ruído da medição. [F13]
- **Isolar a janela de captura.** Usar marcadores, gravação delimitada ou snapshots antes/depois da operação para não misturar inicialização e trabalho alheio ao trecho analisado. [F14, F15]
- **Separar tempo próprio de tempo inclusivo.** Ler Self CPU e Total CPU / caller-callee para distinguir custo na função do custo de seus descendentes e não otimizar o chamador por engano. [F16]
- **Definir orçamento por subsistema.** Expressar limites de tempo ou memória por parte do sistema e registrar violações, em vez de investigar apenas uma impressão subjetiva de lentidão. [F13]
- **Prever e confirmar o ganho.** Fazer uma hipótese quantitativa antes da mudança, aplicar a variante e repetir o mesmo teste; relatar resultado, condições e regressões, inclusive quando a previsão falhar. [F13]

### Profiling de CPU e memória no Windows

- **Escolher ferramenta pela pergunta.** CPU Usage de Visual Studio mostra atividade e caminhos de chamadas; Memory Usage coleta snapshots nativos/gerenciados; Tracy instrumenta CPU, GPU, alocações, locks e context switches para telemetria de aplicações. [F16, F17, F18]
- **Capturar build Release representativo.** Usar execução otimizada para avaliar custo de produção; comparar com Debug apenas para diagnosticar diferenças, sem assumir que as medidas são intercambiáveis. [F17]
- **Localizar hot path em árvore ou flame graph.** Descer por chamadas e comparar Self/Total CPU para localizar código de usuário que domina o intervalo, sem confundir o percentual da CPU com tempo total de frame. [F17]
- **Filtrar threads e intervalos.** Selecionar a thread relevante e restringir a janela à operação problemática; uma thread ociosa ou trabalho de background pode mascarar a leitura do caminho crítico. [F17]
- **Instrumentar regiões nomeadas.** Registrar fronteiras de sistemas e etapas recorrentes para relacionar picos do timeline às funções executadas; manter instrumentação suficiente para localizar, mas considerar seu custo. [F16]
- **Comparar snapshots de heap.** Capturar baseline e estado após o cenário e inspecionar diferença de contagem, tamanho e call stack de alocação para investigar crescimento ou alocação inesperada em código nativo. [F18]
- **Declarar alocadores próprios ao profiler.** No profiler nativo de Visual Studio, decorar funções de alocação customizadas com `__declspec(allocator)` para permitir coleta dos eventos ETW reconhecidos por essa ferramenta. [F18]
- **Medir fora do Editor quando aplicável.** Em Unity, a própria documentação alerta que o Editor acrescenta consumo e cópias de textura; confirmar medidas no Player e sistema-alvo antes de concluir sobre orçamento. [F19]

### Vida útil e construção de alocadores

- **Classificar vida útil de alocação.** Separar memória que atravessa frames da memória temporária interna ao frame; Cornell ensina estratégias distintas para inter-frame e intra-frame, embora usando Java. [F15]
- **Projetar reset por região.** Implementar arena com região contígua e cursor de avanço para conjuntos cuja vida termina juntos, reservando reset/liberação em lote em vez de liberar cada elemento. [F20]
- **Definir semântica de crescimento e falha.** Decidir se a arena cresce, fica limitada ou se liga a buffer existente; expor capacidade, falha e política de liberação claramente. [F20]
- **Honrar alinhamento.** Alinhar o início e cada avanço ao requisito do tipo, verificando overflow no cálculo de tamanho e padding antes de retornar um ponteiro. [F20]
- **Separar arena permanente e temporária.** Usar arenas distintas para estados com vidas diferentes e resetar apenas a temporária, como ilustra o exemplo C da implementação aberta. [F20]
- **Documentar invalidação de ponteiros.** Tornar explícito que reset ou destruição invalida todas as referências da região; associar o reset ao fim da fase/escopo para evitar use-after-reset. [F20, F14]
- **Construir pool de objetos homogêneos.** Pré-alocar slots de tamanho uniforme e uma free list, com alocação/liberação de slot e política definida para pool cheia; Cornell disponibiliza demo de MemoryPool e INF709 inclui pooling. [F5, F15]
- **Gerir slots ativos sem compactação acidental.** Ao remover elemento, definir se o pool usa tombstone, free list ou troca com o último slot; atualizar IDs/handles e validar referências afetadas. [F12]

### Layout de dados e tráfego de memória

- **Escolher AoS ou SoA pelo padrão de acesso.** AoS mantém junto campos que são consumidos juntos; SoA percorre eficientemente uma coluna usada em massa. Comparar os dois na transformação real, não convertê-los como regra automática. [F5, F11]
- **Separar hot e cold por frequência de uso.** Mover campos raramente lidos para armazenamento separado quando a operação quente lê apenas parte do registro; evitar trazer dados irrelevantes para o cache. [F11]
- **Manter juntos campos co-acessados.** Se uma operação sempre precisa de x, y e z do mesmo elemento, separar cada coordenada em arrays pode aumentar linhas carregadas; testar também o vetor agrupado. [F11]
- **Contabilizar bytes úteis por linha.** Avaliar quantos bytes transferidos são realmente consumidos pelo algoritmo; o livro de Fabian usa 64 bytes como hipótese ilustrativa e indica que a linha efetiva depende do hardware. [F11, F12]
- **Preferir percurso contíguo quando compatível.** Comparar varredura sequencial de arrays com cadeias de ponteiros; os saltos dependentes podem impedir antecipação de cargas e causar espera por memória. [F11, F12]
- **Reduzir indirections no caminho quente.** Medir o custo de IDs/ponteiros encadeados e eliminar saltos que dependem da leitura anterior, sem sacrificar a semântica necessária de referência. [F12]
- **Controlar densidade e capacidade de tabelas.** Dimensionar arrays dinâmicos com crescimento previsível e observar custo de realocação, bytes reservados versus usados e efeito de capacidade sobrando. [F11, F19]
- **Processar dados em lotes compatíveis com o cache.** Agrupar transformações lineares e operações sobre conjuntos, usando blocos quando isso reduz recarga de dados; testar tamanho no alvo em vez de assumir bloco universal. [F11, F12]

### Cache, CPU e geração de código

- **Relacionar latência ao caminho de dependências.** Diferenciar falta de dados disponíveis de cadeia de endereços em lista/árvore, na qual a próxima leitura depende da anterior e limita paralelismo de memória. [F12]
- **Entender cache-line utilization.** Uma carga transfere uma linha, não só o campo solicitado; registrar linha desperdiçada quando um objeto grande é lido parcialmente e redesenhar o layout a partir dos campos usados juntos. [F12]
- **Evitar cache pollution por streaming.** Para fluxos grandes sem reutilização próxima, avaliar instruções não temporais apenas após medir se evitar ocupar cache melhora o restante do programa. [F12]
- **Organizar escrita contígua.** Agrupar gravações sequenciais e evitar intercalar escrita em campos adjacentes a dados somente lidos quando isso prejudica o padrão de acesso. [F11, F12]
- **Reconhecer false sharing.** Threads que escrevem variáveis distintas na mesma cache line podem invalidar cópias entre núcleos; inspecionar apenas após observar escalabilidade ruim e confirmar com medida, sem confundir com data race. [F5, F12]
- **Avaliar padding e alinhamento com evidência.** Aplicar alinhamento a buffers ou dados frequentemente acessados só quando inspeção e perfil justificarem o custo extra de memória e possíveis mudanças de layout. [F12]
- **Inspecionar código de máquina gerado.** Comparar fonte C com assembly para confirmar loads/stores, chamadas, spills e vetorização que expliquem um perfil; número de instruções isolado não prova que o código é mais rápido. [F4, F10, F17]
- **Entender aliasing como obstáculo à otimização.** Ponteiros possivelmente sobrepostos podem impedir reordenação ou vetorização; projetar contratos e APIs de dados que expressem independência real sem declarar garantias falsas. [F12]

### Otimização de loops e estrutura computacional

- **Permitir auto-vectorization em loops simples.** Loops regulares, sem saídas condicionais que interrompam a iteração e com dependências compreensíveis dão ao compilador oportunidade de vetorização; confirmar assembly e perfil. [F12]
- **Usar SIMD sobre conjuntos, não só valores isolados.** Escolher layout e quantidade de trabalho para operar vários elementos por instrução; a vantagem depende do volume, alinhamento, compilador e alvo. [F11, F12]
- **Reduzir branches imprevisíveis apenas quando forem gargalo.** Dados agrupados por condição podem melhorar previsibilidade, mas ordenar ou substituir branches também custa; medir o workload completo. [F12]
- **Não trocar cálculo barato por estado caro sem prova.** Cache local, dirty flags e pré-cálculo adicionam leituras, escritas e estados inválidos; comparar com recalcular no uso real. [F11]
- **Comparar busca linear, binária e estrutura de índice.** O custo assintótico não basta para conjuntos pequenos residentes em cache; medir padrão e tamanho típicos antes de substituir uma busca simples. [F11]
- **Escolher árvore versus tabela pelo acesso.** Estruturas com nós largos/contíguos ou tabela podem reduzir saltos comparadas a árvores com ponteiros; preservar as operações que o sistema realmente requer. [F12]
- **Evitar joins quadráticos involuntários.** Ao relacionar tabelas por chaves, evitar varrer toda tabela interna para cada linha quando o tamanho cresce; ordenar, indexar ou juntar por chave e medir custo de manter o índice. [F11]
- **Aplicar reduce paralelo apenas quando compensa.** Operações associativas podem ser particionadas, mas sincronização, custo de lançamento e sequência de dependências podem tornar uma passagem serial mais simples e rápida. [F11]

### Sistemas de engine, restrições e resultados

- **Distribuir medição entre subsistemas.** Medir por partes e também no conjunto; INF709 alerta que otimizações locais e equilíbrio sistêmico podem conflitar, e propõe visão arquitetural além da função isolada. [F5]
- **Avaliar custo de tempo e de espaço em conjunto.** Comparar throughput, memória reservada e usada, fragmentação e custo de alocação; reduzir um eixo pode piorar outro. [F5, F18]
- **Tratar prazos de frame como tempo real.** Distinguir duração média de cumprimento consistente do prazo e inspecionar picos; comparar com o orçamento de frame definido pelo projeto, não com um valor universal. [F5, F13]
- **Distinguir paralelismo de otimização de memória.** B2 mede contenção e false sharing, mas particionar trabalho, sincronizar ou desenhar filas/job systems é B3; não atribuir ganhos de concorrência ao layout sem controle experimental. [F5, F7]
- **Separar carregamento/streaming de assets de layout de gameplay.** O curso Cornell inclui gestão de assets junto a memória, mas decisões de pipeline, formato e carga de recursos pertencem ao sistema de recursos; neste nó entram seus lifetimes, picos e medições. [F15, F9]
- **Comparar dados do Editor e do alvo final.** Para ferramentas comerciais, controlar build, plataforma e configuração; a documentação Unity recomenda perfil antes/depois e alerta para diferenças do Editor. [F18, F19]
- **Registrar hardware e configuração do compilador.** Anotar CPU, build, flags, dados de entrada e ferramenta para que comparações de cache, assembly e tempo sejam reproduzíveis. [F12, F13]
- **Entregar prova do ganho e custo.** Documentar baseline, variante, repetições, métrica, resultado e impacto em memória/manutenção; isso satisfaz a graduação de B2 sem transformar um microbenchmark em alegação sobre o jogo. [F1, F13]

## Como aparece na prática

- INF709 da Sherbrooke → calendário de programação percorre organização/alinhamento, AoS versus SoA, otimização de cache, cache-oblivious e pooling; exige tanto uso quanto implementação dos mecanismos, mas o material é C++ e parte do paralelismo permanece em B3. [F5]
- DigiPen CS 315 → a ementa liga arquitetura de microprocessador, instruções, assembly, análise/debug/otimização, caches e padrões de acesso à memória; CS 391 adiciona análise de código, compilador e linguagem para problemas de performance, sem publicar syllabus semanal. [F4]
- Cornell CS3152 → aula de Memory Management diferencia memória inter-frame e intra-frame e inclui estratégias de asset loading/management; a página apresenta demo intitulada `MemoryPool.zip`, com exemplos em Java/LibGDX, não um alocador C para copiar diretamente. [F15]
- Cornell CS5152 → o arquivo de aulas Spring 2026 reserva sessão de multithreading porque restrições de desempenho podem motivar uma segunda thread; serve de fronteira entre medição em B2 e concorrência em B3, não de syllabus profundo de memória. [F8]
- Visual Studio CPU Usage → captura em Release, organiza CPU por Self/Total, funções e call tree; é caminho diretamente aplicável ao ambiente Windows, embora a página seja focada no ecossistema Visual Studio. [F16]
- Visual Studio Memory Usage → snapshots nativos antes/depois expõem tipos, diferenças de heap e call stacks de alocação; alocadores próprios exigem anotação reconhecida pelo profiler. [F17]
- Tracy → profiler aberto com suporte C/C++, GPU em APIs principais, alocações, locks e context switches; combina timeline/instrumentação com telemetria para jogos e aplicações de desempenho crítico. [F18]
- Fabian, *Data-Oriented Design* → exemplos contrapõem AoS/SoA e alertam que SoA só ajuda sob certos padrões; detalha false sharing, cache-line utilization, alinhamento, auto-vectorization e ciclo de otimização com medição/confirmação. [F10, F11, F12]
- Arena em C de tsoding → a demonstração usa arenas distintas para alocações permanentes e temporárias e libera cada região em lote; é referência de código aberto para construir e revisar uma implementação em C. [F19]
- Unity Memory Profiler → separa memória total, reservada, usada e por categorias; explica que o Editor pode reportar valores diferentes do Player, inclusive por cópias de texturas. Usar como caso de ferramenta comercial, não como API-alvo obrigatório. [F20]
- Unity allocator customization → configura blocos de main/thread/temp/bucket allocators, com padrões variáveis entre Editor e Player; documenta comparação antes/depois, mas opções nem sempre suportadas em todas plataformas. [F21]

## Armadilhas e erros comuns

- Otimizar por intuição sem perfil, sem critério de sucesso ou sem medida repetível; o ganho alegado pode ser ruído ou irrelevante. [F11]
- Olhar só FPS médio e ocultar picos de frame ou uma fase específica; medir o intervalo e as métricas que o sintoma realmente exige. [F11]
- Perfilar Editor/Debug e extrapolar para build Release no dispositivo-alvo; overhead, dados carregados e cópias internas distorcem a comparação. [F16, F19]
- Declarar SoA sempre superior, ou separar x/y/z mesmo quando cada operação consome o vetor inteiro; layouts dependem do padrão de leitura/escrita e devem ser comparados. [F11]
- Tratar números de cache-line (como 64 bytes nos exemplos do livro) como constantes de qualquer CPU; verificar documentação/target e não fazer otimização portátil baseada em um único tamanho. [F12]
- Aplicar padding para curar false sharing antes de confirmar o problema; pode aumentar footprint, e a fonte recomenda confirmar a causa com workload otimizado. [F12]
- Interpretar maior heap reservado como vazamento; pools e allocators podem manter memória reservada para reutilização. Distinguir reservado, usado e tendência entre snapshots. [F17, F19]
- Usar arena para objetos com vidas independentes ou esquecer que reset invalida todos os ponteiros da região; a simplificação de liberação em lote tem contrapartida em lifetime. [F19]
- Usar pool sem tratar slot reutilizado, remoção e identidade; um índice reaproveitado não deve ser aceito como referência válida a um objeto anterior. [F12]
- Assumir que poucas instruções de assembly significam menor tempo, que SIMD vence sempre, ou que microbenchmark isolado representa a engine; validar no workload e na build real. [F12]
- Confundir hot path de CPU com gargalo de GPU, I/O ou espera de thread; cada ferramenta mede uma dimensão e o perfil deve incluir o subsistema correto. [F16, F18]
- Somar a este nó todo uso de multithreading, ECS, streaming de assets ou otimização de gameplay; B3, D2/T2, sistema de recursos e D7 preservam fronteiras distintas. [F1, F7, F9]

## Fora do alvo

- Sincronização, filas de trabalho, arquitetura de jobs e correção de data races: B3; B2 mede efeitos associados à memória, sem ensinar o sistema concorrente completo.
- Arquitetura de gameplay, componentes, entidades, atualização e eventos: D2 e T2; B2 fornece critérios de layout e perfil sem prescrever o modelo de objetos inteiro.
- Profiling de um jogo/nível concreto e remoção de seu gargalo: D7; B2 ensina o método reutilizável e a construção de alocadores.
- Cache CPU/GPU, perfil de shaders e transferência de recursos de renderização: nós de gráficos/renderização; B2 aborda cache de CPU e desempenho de código/sistemas.
- Formato de assets, carregamento assíncrono, streaming de mundo e gestão de recursos: subsistema de recursos da engine; B2 só aborda lifetime, consumo e medida de memória na fronteira com esses sistemas.
- Garbage collection de runtime e VM: S8; alocação manual, arena e pool em C ficam aqui, GC é outro modelo e outra implementação.
- Criar allocator geral de propósito universal, replacement de CRT ou estratégia multiplataforma completa: não é exigência de graduação; o alvo exige arena e pool próprios com invariantes e medições, não um heap industrial.

## Livros e materiais para fichar

| Obra (autor, título, edição ou ano) | Capítulos ou partes que servem | Unidades do nó que cobre | Por que esta e não outra |
|---|---|---|---|
| Richard Fabian, *Data-Oriented Design*, edição impressa 2018; versão online reduzida | Sumário aberto: “Optimisations and Implementations”, “Helping the compiler”, “Maintenance and reuse”; capítulos 9–11 na versão online | Medição, layout, cache, codegen, lifetimes e validação | É o material nomeado na árvore e combina decisões de dados com medições e exemplos específicos; o autor avisa que a versão online exclui capítulos. |
| Jason Gregory, *Game Engine Architecture*, 3ª ed., 2018 | Sumário aberto: cap. 2 (ferramentas/profiling), cap. 3 (layout e arquiteturas de memória), cap. 6 (memory management), cap. 10 (profiling e memory stats), caps. 15–16 (dados e runtime gameplay) | Profiling, alocadores, cache e contexto de engine | Está nomeado na árvore e organiza os conceitos dentro de sistemas reais de engine, não só como micro-otimizações. |
| Randal E. Bryant e David R. O’Hallaron, *Computer Systems: A Programmer’s Perspective*, 3ª ed., 2016 | Sumário não aberto; a obra aparece como livro do curso CMU 15-213 e como material da árvore para A7 | Assembly, hierarquia de memória e fundamentos de medição | Complementa a leitura de máquina que o nó pressupõe; Gregory e Fabian são mais diretamente focados em engine/DOD. |
| Patrice Roy, *INF709 – Concepts spécialisés de programmation*, plano de curso Hiver 2024 | Plano aberto integral; seções Contenu e Planification, em particular organização de dados, acesso à cache e pooling | Layout, cache, otimização, alocadores e custo sistêmico | Melhor fonte aplicada semanal de curso equivalente; é C++ e precisa ser traduzida para C, não copiada como idiomatismo obrigatório. |
| Visual Studio, documentação “CPU profiling in the Performance Profiler” e “Measure memory usage in Visual Studio” | Páginas abertas integralmente | Profiling no Windows | Melhor correspondência ao sistema operacional e ferramenta do caminho; ensina captura e análise nativas em vez de abstrações de outra engine. |
| wolfpld, repositório *Tracy Profiler* | README do projeto aberto | Instrumentação de CPU/GPU/memória e telemetria | Ferramenta aberta com suporte C/C++, relevante para jogo/engine própria e alternativa a depender de Unity. |
| tsoding, repositório *Arena Allocator* | README aberto; código-fonte listado no repositório, não aberto nesta coleta | Arena e lifetime temporário | Implementação declarada em C puro e exemplo explícito de regiões permanentes/temporárias; mais aderente ao idioma-alvo do que capítulo C++ geral. |
| Cornell CS3152, aula “Memory Management”, Spring 2026 | Página e índice da aula abertos; slides não baixados nem abertos | Vida útil inter/intra-frame, pool e contexto de asset memory | Caso didático claro do ciclo de vida em jogos; adaptar os exemplos de Java/LibGDX ao modelo manual em C. |

## Fontes

1. **F1 — Árvore de habilidades, repositório PlanoDev, 2026 (lida pela cópia do repositório; linha B2 e fronteiras).** `arvore-de-habilidades.md`. Define alvo, pré-requisitos, evidência de graduação, material e relações com D2/T2/D7/B3.
2. **F2 — Lista de requisitos, repositório PlanoDev, 2026 (lida pela cópia do repositório; item B2).** `lista-de-requisitos.md`. Define cache, layout, profiling, linguagem C e design orientado a dados.
3. **F3 — Mapa de requisitos, repositório PlanoDev, 2026 (lida pela cópia do repositório; linha B2).** `pesquisa-curriculos/00-mapa-de-requisitos.md`. Identifica DigiPen CS315/391, Sherbrooke INF709, ISART e Cornell.
4. **F4 — DigiPen Institute of Technology, *Course Catalog 2025–2026* (lida pela cópia do repositório; ementas CS315/CS391 e ausência de syllabus semanal).** `pesquisa-curriculos/digipen.md`. [URL](https://www.digipen.edu/sites/default/files/public/docs/digipen-course-catalog-2025-2026.pdf)
5. **F5 — Patrice Roy / Université de Sherbrooke, INF709, plano de curso Hiver 2024 (lida pela cópia do repositório e PDF aberto na web agora; leitura integral, 8 páginas).** [PDF](https://www.usherbrooke.ca/cefti/fileadmin/sites/cefti/documents/Plan_de_cours/PDC_INF709.pdf). Conteúdo, objetivos, práticas e calendário ilustrativo semanal; calibra C++ como fonte conceitual.
6. **F6 — ISART Digital, páginas Game Programming e Game Design & Programming (lida pela cópia do repositório; resumo coletado anteriormente, página não reaberta nesta sessão).** `pesquisa-curriculos/isart.md`. Aparece como citação contextual do mapa, não fundamenta tópicos principais.
7. **F7 — Cornell University, CS/INFO 5152/4152, site Spring 2026 (lida pela cópia do repositório e página aberta agora; descrição integral).** [Curso](https://www.cs.cornell.edu/courses/cs5152/2026sp/). Projeto em equipe e tópicos avançados; pré-requisito institucional relevante como contraponto.
8. **F8 — Cornell University, CS/INFO 5152/4152, Lecture Archive Spring 2026 (lida pela cópia do repositório e página aberta agora; índice integral de 17 aulas).** [Arquivo](https://www.cs.cornell.edu/courses/cs5152/2026sp/lectures/archive). A aula 10 trata multithreading por restrições de desempenho; usada só para marcar fronteira B2/B3.
9. **F9 — Cornell University, CS3152, “Memory Management”, Spring 2026 (página aberta integralmente; texto da aula e descrição de demo, slides não lidos).** [Aula](https://www.cs.cornell.edu/courses/cs3152/2026sp/lectures/15/). Inter/intra-frame, asset loading/management e arquivo de demo `MemoryPool.zip`; exemplos em Java/LibGDX.
10. **F10 — Richard Fabian, *Data-Oriented Design*, conteúdo online reduzido, página Contents (aberta integralmente em 2026-12-04).** [Conteúdo](https://www.dataorienteddesign.com/dodbook/node1.html). Sumário dos capítulos e seções de otimização, SoA, cache-line use e false sharing.
11. **F11 — Richard Fabian, *Data-Oriented Design*, capítulo “Optimisations and Implementations” (página aberta integralmente em 2026-12-04).** [Capítulo](https://www.dataorienteddesign.com/dodbook/node9.html). Estratégia de medir/analisar/implementar/confirmar, orçamento, arrays, SoA, processamento e SIMD; traz ressalvas sobre layouts e exemplos numéricos contextualizados.
12. **F12 — Richard Fabian, *Data-Oriented Design*, capítulo “Helping the compiler” (página aberta integralmente em 2026-12-04).** [Capítulo](https://www.dataorienteddesign.com/dodbook/node10.html). Dependências de memória, cache-line utilization, false sharing, aliasing, branch prediction e auto-vectorization; tamanhos de linha são dependentes da época/hardware.
13. **F13 — Richard Fabian, *Data-Oriented Design*, capítulo “Maintenance and reuse”, seção Lifetimes (página aberta integralmente em 2026-12-04).** [Capítulo](https://www.dataorienteddesign.com/dodbook/node11.html). Efeitos da vida útil, remoção de pointers e depuração de estado em tabelas/transformações.
14. **F14 — Jason Gregory, *Game Engine Architecture*, 3ª ed., A K Peters/CRC Press, 2018, contents.xhtml da O’Reilly (sumário aberto integralmente em 2026-12-04).** [Sumário](https://www.oreilly.com/library/view/game-engine-architecture/9781351974271/contents.xhtml). Capítulos e seções sobre ferramentas, layout/memória, profiling, alocação, runtime e estatísticas de memória.
15. **F15 — Cornell University, CS3152, curso Spring 2025, página principal (aberta integralmente em 2026-12-04).** [Curso](https://www.cs.cornell.edu/courses/cs3152/2025sp/). Confirma curso baseado em projeto, foco técnico e requisitos de programação; a referência de cronograma é a cópia local descrita em F6/F7? Não sustenta sequência de tópicos detalhada.
16. **F16 — Microsoft Learn, “CPU profiling in the Performance Profiler” (página aberta integralmente em 2026-12-04; atualização da página indicada como 2026-03-18).** [Documentação](https://learn.microsoft.com/en-us/visualstudio/profiling/cpu-usage?view=visualstudio). Release build, CPU timeline, Self/Total CPU, seleção de threads, call tree, functions e flame graph.
17. **F17 — Microsoft Learn, “Measure memory usage in Visual Studio” (página aberta integralmente em 2026-12-04; atualização não visível na captura).** [Documentação](https://learn.microsoft.com/en-us/visualstudio/profiling/memory-usage?view=visualstudio). Snapshots, diferenças de heap e tipos nativos, call stacks, ETW e anotação `__declspec(allocator)`.
18. **F18 — wolfpld, repositório GitHub *Tracy Profiler* (README aberto integralmente em 2026-12-04).** [Repositório](https://github.com/wolfpld/tracy). Profiler de frame e sampling com suporte a CPU em C/C++, GPU, alocações, locks e context switches; lista a documentação PDF, não baixada.
19. **F19 — tsoding, repositório GitHub *Arena Allocator* (README aberto integralmente em 2026-12-04; código-fonte não aberto).** [Repositório](https://github.com/tsoding/arena). Implementação single-file em C e demonstração de arena permanente/temporária com liberação por região.
20. **F20 — Unity Manual 2022.3, “Memory Profiler module” (página aberta integralmente em 2026-12-04).** [Documentação](https://docs.unity3d.com/2022.3/Documentation/Manual/ProfilerMemory.html). Categorias e counters, reservado/usado e diferenças entre Editor e Player.
21. **F21 — Unity Manual 2022.3, “Customize allocators” (página aberta integralmente em 2026-12-04).** [Documentação](https://docs.unity3d.com/2022.3/Documentation/Manual/memory-allocator-customization.html). Configuração e parâmetros de allocators; recomenda medir antes/depois e informa suporte variável entre plataformas.
22. **F22 — Richard Fabian, *Data-Oriented Design*, online release, página inicial e informação editorial (aberta em 2026-12-04).** [Livro](https://www.dataorienteddesign.com/dodbook/). Identifica autor, release online reduzida e limitações da edição Web; usada para qualificar o recurso da tabela.
23. **F23 — CMU, curso 15-213/15-513/14-513 Introduction to Computer Systems, site Fall 2026 (página aberta integralmente em 2026-12-04).** [Curso](https://www.cs.cmu.edu/~213/). Cita Bryant e O’Hallaron, *Computer Systems: A Programmer’s Perspective*, 3ª ed., Pearson, 2016, e cobre código de máquina, avaliação/otimização, organização/gestão de memória; sumário do livro não foi aberto.
24. **F24 — USC Viterbi, TAC Course Descriptions 400–498 (página aberta integralmente em 2026-12-04).** [Catálogo atual](https://tac.usc.edu/courses/400-498/). Lista TAC-485 Programming Game Engines, mas não o syllabus TAC 485, profiling, conteúdo específico de allocators nem calendário semanal; não usado como evidência de tópicos.
25. **F25 — CppCon, Mike Acton, “Data-Oriented Design and C++”, palestra 2014 (página/metadata do vídeo aberta em 2026-12-04; vídeo não assistido).** [Vídeo](https://www.youtube.com/watch?v=rX0ItVEVjHc). Material listado na árvore, mantido como referência para fichamento; nenhuma afirmação técnica específica depende desta fonte nesta coleta.

## Sem fonte conferida

- Detalhes de estratégia específica para implementar um pool em C com handle generation, bitset de ocupação e política de esgotamento — as fontes lidas sustentam pooling e arena, mas não abrem um syllabus/código de pool em C suficientemente detalhado.
- Estratégias completas de compactação, defragmentação e alocadores de frame para todas as plataformas de engine própria; a documentação Unity descreve parâmetros de sua implementação comercial, não um design portátil em C.

## Lacunas

- DigiPen publica catálogo com ementa breve de CS315 e CS391, mas não foi encontrado nem aberto um syllabus semanal ou bibliografia desses cursos; por isso não atribuí tópicos semanais específicos à DigiPen. O catálogo foi aberto como PDF Web, sem baixar arquivo local.
- Cornell CS3152 traz aula e demo de memória, mas os slides e `MemoryPool.zip` não foram abertos; o curso usa Java/LibGDX, então pool e lifetime precisam ser traduzidos para C e alocação manual. O cronograma semanal mais completo existe em cópia no repositório, sem reabrir páginas associadas nesta coleta.
- Cornell CS5152 é curso avançado com projeto e uma aula de multithreading; não fornece no arquivo de aulas material detalhado de allocators ou profiling. Não o usei para ampliar a lista de tópicos de memória.
- Sherbrooke INF709 chama a planificação de ilustrativa e ajustável; o PDF aberto não apresentou tabela completa de sessões no texto retornado, embora a cópia de pesquisa curricular contenha os tópicos resumidos. Mantive a evidência nominal que o plano publica, sem inventar datas/ordem das aulas.
- A página de Tracy em wolf.nereid.net não abriu (erro 525). O README primário do GitHub abriu e contém a descrição funcional usada; o manual PDF não foi baixado nem conferido.
- O endpoint de sumário `https://csapp.cs.cmu.edu/3e/toc.pdf` devolveu 404. O curso CMU aberto confirma a obra e sua cobertura geral, mas não conferi capítulos/seções do livro; por isso a tabela registra “sumário não aberto”.
- Páginas dos syllabi detalhados TAC 485 da USC não foram encontradas nesta busca; a descrição oficial de TAC-485 é genérica. A cópia do repositório cita classes, allocators e profiling em cursos USC, mas essas páginas/arquivos não foram abertos agora, então não fundamentam tópicos principais.
- As descrições de ISART e de Cornell existentes na pasta curricular foram produzidas na coleta anterior; marquei-as como lidas pela cópia e evitei usá-las como substituto de páginas abertas agora. A página ISART não foi reaberta nesta sessão.
- Alguns conceitos da literatura DOD aparecem junto de sistemas concorrentes ou de dados de jogo. Mantive false sharing como efeito de layout medido, mas excluí sincronização/jobs (B3), arquitetura ECS e gameplay (D2/T2) e otimização de jogo individual (D7).
- Nenhum arquivo externo foi baixado para conversão ou salvo no repositório durante este trabalho.
