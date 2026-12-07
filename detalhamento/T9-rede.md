# T9 Rede

Alvo: Noção. Precisa antes: G2. Detalhado em 04/12/2026.

## Escopo

T9 is about where networking lives inside a game engine, not about how to make a game networked. It covers the boundary of the network module (what it owns and what it asks the rest of the engine for), the two entry points a server needs — a connectionless control plane and a sequenced game channel —, the transport interface that hides Winsock and swaps for a loopback or a console backend, the call order of the network step inside the frame and its own clock, the difference between a server build and a client build, the connection state machine that outlives any socket, the memory the module is allowed to take, and the rules that decide which engine systems may know about the network at all. It ends with how the subsystem is injected with faults and how it is measured.

The neighbours draw the line. G1 owns the socket: bytes, addresses, ports, blocking and WSA errors, the byte-level header and fragmentation. G2 owns what travels and how much: the network model, replication policy, delta compression, prediction and reconciliation, the tick-rate versus bandwidth trade, and the choice of hosting. T9 owns where the module sits, when it runs, in which order, what it is permitted to touch, how much memory it may hold and how the build differs between server and client. T1 owns the fixed timestep and the loop; here only the attachment of the network step to that loop matters. T2 and D2 own the object model the netcode reads and writes; T7 owns the serialized formats, the resource manager and what may be downloaded; B3 owns the threads the transport may be given; T8 owns the script surface that RPCs may expose. Matchmaking services, NAT traversal and back-end belong to G2 and U.

The courses treat the subject as an optional, scoped subsystem, and that shapes the target. Cornell's networking lecture keeps to a centralized authority, says "distributed authority is beyond scope of this class" and sends the algorithms to a distributed systems course; Pomona lists Networking as one optional feature among dozens; NC State teaches it as one block; USP puts "conexão via rede" beside debugging tools and asynchronous programming; CMU gives it one lesson and a two-week multiplayer small game [F2, F12, F10, F13, F20]. In practice, Noção means being able to: draw the frame with a network step in it and say who calls it, in what order and at what rate; name the single transport entry point and what a loopback implementation must provide; list what a server build strips and why; say which systems need a network hook and defend the rest as local; explain why joining needs a baseline of the world and a content check; and read loss, ping and disconnect-reason counters to tell an engine bug from a route problem. It does not require writing a replication layer, a prediction system or a tick-rate policy. Numbers quoted from documentation and code are valid on the date of checking, 04/12/2026, and move with engine versions and platform SDKs.

## Tópicos

### Unit 1: Two services and one seam

- **Matchmaking and the game session are two different services, and the engine owns only the second.** Cornell splits "networking" into matchmaking — a service that finds players, groups them into a session and "does not run session" — and the game session, which runs the core game, synchronizes player state and tolerates minor adds and drops. Third-party matchmaking is common (Apple GameCenter, Google OpenMatch), while session code "must tailor to your game"; the placement consequence is that the engine consumes a peer (address plus credential) and an account system or lobby stays outside it. [F2]

- **There are two entry points: a connectionless control plane and the sequenced game channel.** Quake III's `SV_PacketEvent` checks the `0xffffffff` marker first and handles `getstatus`, `getinfo`, `getchallenge`, `connect`, `rcon` and the master-server heartbeat before any session, sequence number or qport exists; only what survives that path is matched to a client's netchan. The control plane is also where the engine advertises itself: `SVC_Info` publishes protocol version, hostname, map, client and slot counts, gametype and the pure flag. An engine that folds these into the in-session handler loses the ability to answer a server browser or a handshake without allocating a client. [F6]

- **The transport sits behind one interface the rest of the engine never sees past.** Godot's `MultiplayerPeer` is a mid-level object "designed so that several C++ implementations can provide it", abstracting network layers, topologies and libraries, with ENet, WebRTC and WebSocket behind it and room for console-specific APIs. Quake III does the same at a lower level: `NET_SendPacket` classifies the destination as loopback, bot or bad and only then calls the platform's `Sys_SendPacket`. For a C engine on Windows that is one header (send, receive, address, poll), one Winsock implementation, and a loopback in front so local play never needs a second code path. [F8, F5, F19]

- **The library's contract is per-connection configuration, and both builds must agree.** yojimbo requires the same `ClientServerConfig`, channels and message factory on client and server or "they won't be able to communicate"; channels share each packet in order, and a channel with the default `packetBudget = -1` may consume what earlier channels left, so a busy reliable channel can starve the unreliable state updates unless each gets a positive byte budget. Two derived values bite: `maxPacketFragments` is computed from `maxPacketSize` in the constructor and must be updated by hand when the size grows, and debug builds validate the config while release builds compile the validation away. Protocol identity is a separate build artifact — Quake III advertises `PROTOCOL_VERSION`, Godot checksums every RPC signature in a script. [F7, F16, F6, F8]

- **The module's memory is a fixed, per-client budget decided before the match.** In yojimbo the config carries connection timeout and "memory used", each client gets its own message factory ("a message created for one client cannot be sent to another"), the receive window is `messageReceiveQueueSize` messages wide, and an undersized `serverPerClientMemory` surfaces as a disconnect whose reason is `OUT_OF_MEMORY`; debug builds print and assert on leaked messages at shutdown. That is the shape a C engine with its own allocators has to mirror: slots and queues sized up front, failures reported as disconnect reasons rather than as allocation in the middle of a tick. [F16]

### Unit 2: The pump in the loop

- **The network step is a loop citizen with its own rate, not a call inside gameplay.** Cornell draws the core loop as a local `Update` plus a `Draw`, fed by a separate `Network Update` annotated "possibly slower tick rate (10 fps)", while the authority's own update is annotated "should match the client rate". Gregory gives the subject its own subsection of the loop chapter in the second edition (§7.7, "Networked Multiplayer Game Loops", p. 375); the third edition dropped it. [F2, F1]

- **The server tick runs at a rate nobody's renderer controls.** Quake III's `SV_Frame` computes `frameMsec = 1000 / sv_fps`, accumulates elapsed time in `sv.timeResidual` and calls the game's frame entry in a `while` loop until less than one server frame remains, forcing `sv_fps` to 10 if it is below 1. Overwatch fixes simulation at 60 Hz, so a renderer that falls to 30 fps runs two simulation ticks in that frame, and a server that cannot keep up enters "a death spiral" where each late frame forces more ticks. The loop therefore has to be able to run zero, one or several simulation steps per iteration and to survive being behind. [F6, F9]

- **The pump has a fixed call order and a context, and both are engine decisions.** yojimbo's server update is `AdvanceTime`, `ReceivePackets`, process messages and inputs, update the game, then `SendPackets`, and the documentation says the order "is very important" because another order "might add a couple frames of delay to your server's latency"; it also requires draining every channel's queue every tick, since a receive window that fills without being drained fails the connection with `CHANNEL_ERROR_DESYNC`. In Godot the `SceneTree` polls the `MultiplayerAPI` for you, and `poll()` "results in RPCs being called, so they will be executed in the same context of this function (e.g. `_process`, `physics`, `Thread`)" — where the poll sits decides whether remote input mutates the world before or after physics. [F16, F17]

- **A server is a build, not a runtime flag.** yojimbo opens by saying "the first thing you will need is a way to run your game headless (with no window / rendering context) for the server". Unreal reaches the same place from the other side: `NM_DedicatedServer` "discards graphics, sound, input, and other player-oriented features to run more efficiently", and the build target differs in `UE_SERVER` and `WITH_SERVER_CODE` (`UE_SERVER` is 1 only in the server target; `WITH_SERVER_CODE` is 1 in the game and server targets and 0 in the client target). The concrete decision is which subsystems the server build does not initialize, or does not link. [F16, F3]

- **The netcode needs a simulation clock, not wall-clock time.** Quake III advances `svs.time` in fixed `frameMsec` steps and drives timeouts from that server time — the code says "server time is used instead of realtime to avoid dropping the local client while debugging" — which is why pausing at a breakpoint does not disconnect the host. Overwatch's fixed 60 Hz is the same commitment from the other direction, and it is what makes a replayed input sequence reproduce a state; any claim of bit-exact reproduction is then a property of the build, since Cornell notes that "not all architectures treat floats the same". [F6, F9, F2]

### Unit 3: What the netcode may touch

- **Single-player is the server path with no peers, not a second path.** Unreal calls `NM_Standalone` "still considered a server because it has all the server functionality, but does not accept connections"; Quake III routes local play through a loopback transport with 16 message slots and marks bots as an address type; yojimbo's `ConnectLoopback` joins a server slot and goes straight to CONNECTED, skipping the handshake. Three engines, one decision: gameplay always talks to the session API, and offline is a peer count of one. [F3, F5, F19]

- **Each client owns a copy of the world, and the server owns the only true one.** Unreal describes a networked game as several worlds — the "authoritative world on the server" plus one per client — each with its own player controllers, pawns, weapons and projectiles, and the engine's job is to "selectively send information to each client". That is an entity allocation and lifetime problem for the engine, not only a protocol problem. [F3]

- **Only a thin slice of the engine is network-aware, and the rest must be provably local.** Overwatch's production code has about 46 client-side systems and 103 component types, and only three systems — movement, weapon and state script — do gameplay netcode. Unreal lists what does not replicate and instead runs on every client: skeletal meshes, static meshes, materials, animation blueprints, particle systems, sound emitters and physics objects, with only the variables driving them replicated. [F9, F3]

- **Joining is a world transfer with a content check, not just a handshake.** Quake III's `svc_gamestate` wipes the local state, then sends every configstring and a baseline per entity before any snapshot, and the client reads a checksum feed, conditionally restarts its filesystem if the game directory changed, and receives the pure-server pak list; missing files can be pulled through `svc_download` blocks that are renamed into place at the end. Join-in-progress therefore forces two engine capabilities: a serializable baseline of the world and an answer to "is this content and build the same?". [F18]

- **History is a fixed-size ring, and falling out of it has a name.** The Quake III client keeps a ring of snapshots indexed by `PACKET_MASK` and a circular buffer of parsed entities; a snapshot whose delta base has left the ring is discarded with "Delta frame too old" or "Delta parseEntitiesNum too old" and the client asks for an uncompressed one. The same storage is what rewind needs — Overwatch keeps roughly the last half-second of movement to rewind hit detection — but the size of the ring is an engine memory decision and the rewind policy is G2's. [F18, F9]

- **Connection lifetime is an engine-driven state machine, and it advances only when the loop runs it.** yojimbo has four client states (ERROR, DISCONNECTED, CONNECTING, CONNECTED, with negative meaning failure), derived on every `AdvanceTime` by projecting netcode's ten states; "a client that is never updated never changes state, never times out, and never completes a handshake", messages may be sent only in CONNECTED, and the failure reason is recorded separately from the state. Quake III keeps clients from `CS_FREE` through `CS_ACTIVE` to `CS_ZOMBIE`, drops them after `sv_timeout` seconds without a packet, keeps a zombie for `sv_zombietime` so a final reliable message can be resent, and rate-limits reconnects. [F19, F6]

### Unit 4: Proving it works

- **Loss and latency must be injectable from inside the engine.** Unreal's Network Emulation is a first-class feature with `PktLoss`, `PktLag`, `PktLagVariance`, `PktJitter`, `PktDup` and `PktOrder`, settable through editor profiles, `DefaultEngine.ini`, console and command line, and Epic's own recommendation is to test at 500 ms round-trip and 10% loss or worse. A clean LAN test passes because the conditions are ideal, not because the netcode is right. [F4]

- **Netcode is diagnosed from engine counters, not from the socket.** Quake III exposes `showpackets` and `showdrop`, derives each client's ping from the ring of acknowledged frames and counts drops from the sequence gap; yojimbo reports per-connection estimates of latency, jitter, loss and bandwidth sent, received and acknowledged, and records why each slot last dropped a client (`TIMED_OUT`, `KICKED`, `FAILED_TO_SERIALIZE` for a protocol mismatch, `OUT_OF_MEMORY` for an undersized budget). The documentation's argument is the one that matters: routing those reasons into metrics is how you learn whether a disconnect is your bug, your config, or the network. [F5, F6, F7, F16]

## Como aparece na prática

- **Quake III dedicated server** → one binary, two frame policies: the dedicated build yields with `NET_Sleep` when no server frame is due, the listen build never does. [F6]
- **Quake III client matching** → address-translating routers rewrite the UDP source port mid-session, so the server identifies a client by qport, matches on the base address and repairs the stored port when it changes. [F6]
- **Quake III join** → gamestate with configstrings and per-entity baselines first, checksum feed and pure-pak list second, block download of missing files third. [F18]
- **Quake III local play** → a loopback transport with 16 message slots keeps offline play on the same network code path; bots are another address type. [F5]
- **yojimbo** → a fixed 60 Hz loop that sleeps until the next tick, then `AdvanceTime`, `ReceivePackets`, game update, `SendPackets`; the same repository ships `ConnectLoopback` for local sessions. [F16, F19]
- **Unreal Engine** → the dedicated server strips rendering, audio and input at runtime and differs at compile time through `UE_SERVER` and `WITH_SERVER_CODE`. [F3]
- **Godot** → the `MultiplayerAPI` is polled by the `SceneTree` and can be overridden per `NodePath`, so client and server run in one scene and RPCs execute in the poll's context. [F17, F8]
- **Overwatch** → 3 netcode systems out of 46 client systems shows what a data-oriented engine buys: the network touches a named set of systems over a named set of components, and the rest of the engine does not know it exists. [F9, F15]
- **CMU 15-466** → networking is one lesson plus a two-week multiplayer small game (out September 23, due October 7), and the ECS lecture comes three weeks later, so the engine surface exists before the data-oriented architecture is taught. [F20]
- **Cornell CUGL** → session logic runs over a library that gives reliable-ordered messages over UDP, so the course teaches synchronization without teaching a transport. [F2]

## Armadilhas e erros comuns

- **Adding networking after the gameplay is written.** Unreal states that retrofitting requires combing through the project and rewriting large sections of gameplay, and that network constraints may force design changes. [F3]
- **Testing only on one machine or on a LAN.** Such tests run under ideal conditions and will not show the bugs that appear when deployed. [F4]
- **Calling the pump in the wrong order.** yojimbo's three calls in the wrong order add "a couple frames" of latency, and not draining a channel's queue each tick closes the receive window and fails the connection with `CHANNEL_ERROR_DESYNC`. [F16]
- **Leaving channel budgets at the default.** With `packetBudget = -1`, a reliable channel may consume the whole packet and starve unreliable state traffic. [F16]
- **Assuming the config is validated.** Validation asserts in debug and compiles away in release, and `maxPacketFragments` must be updated by hand when `maxPacketSize` changes. [F16]
- **Sending outside CONNECTED.** yojimbo treats it as a programming error, not a queued operation. [F19]
- **Letting the two builds diverge.** yojimbo's config and message factory must match, Godot's RPC checksum produces errors that look unrelated, and yojimbo reports a protocol mismatch only as a `FAILED_TO_SERIALIZE` disconnect. [F7, F8, F16]
- **Treating `IP:port` as the identity of a connection.** Translating routers change UDP port assignments, which is why qport exists. [F6, F5]
- **Overrunning the server tick.** Overwatch's death spiral: late frames force more simulation ticks, which make the next frame later. [F9]
- **Binding reliable RPCs to player input.** Unreal warns that rapid button presses overflow the reliable RPC queue and recommends rate limiting. [F3]
- **Assuming float determinism.** Architectures treat floats differently, so a replay that reproduces state on one build may not on another. [F2]
- **Letting architecture rules be discovered late.** Overwatch's team took about a year and a half to settle the rules, and code predating them stayed the main source of bugs. [F9]

## Fora do alvo

- **Socket API, blocking, WSA error codes, TCP versus UDP choice, byte-level header, fragmentation and sequence filtering** — G1. Quake's netchan appears here only as evidence of where the boundary sits.
- **Replication policy, delta compression, prediction, reconciliation, lag compensation and rewind policy** — G2; T9 keeps only the storage and the hooks the loop must expose.
- **Tick-rate economics** — the 16 ms versus 7 ms command frames, the CPU and bandwidth cost that scales with rate, and the resulting hosting bill are a trade between G2 and T1, not an architecture decision here.
- **Hosting topology and fairness** — listen versus dedicated versus relay, host advantage, NAT traversal deployment and matchmaking services belong to G2 and U.
- **Content policy** — which files a client may download, patching and store rules belong to T7 and U; here only the seam (checksum, pure list, download stream) is noted.
- **Object model and ECS design, and the fixed-timestep loop itself** — T2, D2, T1 and D1; T9 only says how the network attaches to them.
- **Distributed-systems theory** — consistency models and conflict resolution; Cornell sends that to a distributed systems course.
- **Console SDK networking specifics** — out of the owner's path; only the reason the transport needs an interface.

## Livros e materiais para fichar

| Obra | Capítulos ou partes que servem | Unidades do nó que cobre | Por que esta e não outra |
|---|---|---|---|
| Gregory, *Game Engine Architecture*, 2ª ed. (2014) e 3ª ed. (2018) | 2ª ed.: §7.7 "Networked Multiplayer Game Loops", p. 375. 3ª ed.: nenhum capítulo de rede; 17.1 "Some Engine Systems We Didn't Cover" é a única seção candidata. Corpos não abertos | 2 | Os dois índices mostram que o assunto foi tratado uma vez, como subseção do capítulo do loop, e que a 3ª edição a removeu; quem for fichar deve procurar a 2ª edição, não a atual. |
| yojimbo, `USAGE.md` e `STATE-MACHINE.md` (2026) | Guia de integração inteiro e documento de máquina de estados inteiro | 1, 2 e 3 | É a única documentação aberta que mostra a ordem do pump, o orçamento de memória por cliente, os canais e os estados de conexão; é C++ sobre UDP, então o valor está no contrato, não no código. |
| Cornell CS/INFO 5152, Lecture 8 "Networking" (slides, 2026) | Slides 2 a 57: fases, lobby e NAT, autoridade, loop desacoplado, sincronização | 1, 2 e 4 | Única sequência didática aberta que trata a rede como fase de sessão e passo do loop, com vocabulário que se transporta para uma engine própria. |

## Fontes

F1. Sumários e índices de Gregory, *Game Engine Architecture*, 2ª ed. (2014) e 3ª ed. (2018), A K Peters/CRC Press — O'Reilly (`https://www.oreilly.com/library/view/game-engine-architecture/9781351974271/contents.xhtml`), índice da 3ª ed. (`https://www.gbv.de/dms/ilmenau/toc/1011775867.PDF`) e índice da 2ª ed. (`https://www.gbv.de/dms/weimar/toc/772354677_toc.pdf`). (lida) Os três índices inteiros; a 2ª edição tem §7.7 "Networked Multiplayer Game Loops" na p. 375, a 3ª não tem seção equivalente. Corpos não lidos.

F2. Cornell CS/INFO 5152, *Lecture 8: Networking*, slides, Spring 2026 — `https://www.cs.cornell.edu/courses/cs5152/2026sp/lectures/lecture8/slides-08.pdf`. (lida) Todos os 57 slides: duas fases, lobby/STUN/TURN, autoridade, loop desacoplado, sincronização, garantias do CUGL.

F3. Epic Games, *Networking Overview for Unreal Engine*, documentação UE 5.9 — `https://dev.epicgames.com/documentation/unreal-engine/networking-overview-for-unreal-engine?lang=en-US`. (lida) Página inteira: modos de rede, tipos de servidor, mundos separados por cliente, o que não replica, sistemas de replicação, dicas.

F4. Epic Games, *Using Network Emulation in Unreal Engine*, documentação UE 5.9 — `https://dev.epicgames.com/documentation/unreal-engine/using-network-emulation-in-unreal-engine?lang=en-US`. (lida) Página inteira: perfis, tabela de `PktLoss`/`PktLag`/`PktJitter`/`PktOrder`, e a recomendação de 500 ms de RTT com 10% de perda.

F5. Id Software, *Quake III Arena* source, `code/qcommon/net_chan.c` — `https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/qcommon/net_chan.c`. (lida) Arquivo inteiro: `MAX_PACKETLEN` 1400, `FRAGMENT_SIZE` 1300, cabeçalho de 10 bytes, qport, descarte de fora de ordem, `NET_SendPacket` e o loopback de 16 mensagens.

F6. Id Software, *Quake III Arena* source, `code/server/sv_main.c` — `https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/server/sv_main.c`. (lida) Arquivo inteiro: `SV_Frame` com `sv_fps` e `sv.timeResidual`, `NET_Sleep` só no dedicado, pacotes sem conexão, info pública do servidor, estados do cliente, timeouts por tempo de servidor, ping, heartbeat de 300 s.

F7. Glenn Fiedler, *yojimbo* README — `https://raw.githubusercontent.com/networkprotocol/yojimbo/master/README.md`. (lida) Arquivo inteiro: premissas (100 jogadores, config idêntica nos dois lados, single-thread), lista de recursos e métricas por conexão.

F8. Godot Engine, *High-level multiplayer*, documentação estável — `https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html`. (lida) Página inteira: `MultiplayerPeer` como abstração mid-level, backends ENet/WebRTC/WebSocket, `MultiplayerAPI` por `NodePath`, canais, checksum de assinatura de RPC, exportação para servidor dedicado, autenticação.

F9. Edgegap, *Game Backend Deep Dive — Overwatch*, artigo de 17/03/2026, revisto em 30/11/2026, sobre a palestra de Tim Ford na GDC 2017 — `https://edgegap.com/blog/game-backend-deep-dive-overwatch-2016-netcode-architecture-rollback`. (lida) Artigo inteiro: 46 sistemas de cliente e 103 tipos de componente com 3 sistemas de netcode, command frames de 16 ms e 7 ms, 60 Hz de simulação, death spiral, rewind com volume dos últimos 0,5 s, corte em ~220 ms. Fonte secundária; os números são do artigo.

F10. NC State University, *CSC 481 — Game Engine Foundations*, página de disciplina — `https://csc.ncsu.edu/academics/ugrad-courses/csc-481-game-engine-foundations/`. (lida) Página inteira: ementa, livro-texto (*Game Engine Architecture*), lista de tópicos com "Networking, Networked Game Loop Architectures".

F11. Carnegie Mellon University, *15-466 Computer Game Programming*, catálogo do CSD, Fall 2024 — `https://csd.cmu.edu/course/15466/f24`. (lida) Página inteira: descrição com "runtime systems -- e.g., AI, sound, physics, rendering, and networking", pré-requisitos e avaliação.

F12. Pomona College, *CSCI 181G PO — Game Engine Development*, syllabus — `https://cs.pomona.edu/classes/cs181g/syllabus.html`. (lida) Página inteira: formato do curso e lista de "Feature Ideas", em que "Networking" aparece como um item opcional.

F13. Universidade de São Paulo, *MAC0346 Programação para Jogos Digitais*, JupiterWeb — `https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=MAC0346&codcur=45052&codhab=0`. (lida) Página inteira: créditos, ementa, conteúdo programático com "Sistemas avançados: conexão via rede, ferramentas de desenvolvimento e depuração, programação assíncrona", e bibliografia.

F14. Cópias do repositório: `pesquisa-curriculos/engines.md`, `cmu-etc.md`, `00-mapa-de-requisitos.md` e `lista-de-requisitos.md`. (lida pela cópia do repositório) Seções sobre 15-466, Cornell 5152, NCSU 481, USP MAC0346 e a linha T9, usadas para localizar as escolas e para a nota de que CUGL é descrito ali como engine C++ sobre SDL.

F15. Timothy Ford (Blizzard), *Overwatch Gameplay Architecture and Netcode*, palestra, GDC 2017 — `https://www.gdcvault.com/play/1024001/`. (só citada) Não assisti à palestra; todos os dados de Overwatch neste arquivo vêm de F9, que a resume.

F16. Glenn Fiedler e Rowan Claude, *yojimbo* — `USAGE.md`, `https://raw.githubusercontent.com/mas-bandwidth/yojimbo/main/USAGE.md`. (lida) Guia inteiro: servidor headless, loop fixo de 60 Hz, ordem `AdvanceTime`/`ReceivePackets`/`SendPackets`, config idêntica, `packetBudget`, `maxPacketFragments`, `messageReceiveQueueSize` e desync, memória por cliente, razões de desconexão como métrica.

F17. Godot Engine, *MultiplayerAPI*, referência de classe, documentação estável — `https://docs.godotengine.org/en/stable/classes/class_multiplayerapi.html`. (lida) Página inteira: `poll()` e a nota de que RPCs executam no contexto da chamada, `SceneTree` faz o poll por padrão, override por `NodePath`, `multiplayer_peer` e sinais de conexão.

F18. Id Software, *Quake III Arena* source, `code/client/cl_parse.c` — `https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/client/cl_parse.c`. (lida) Arquivo inteiro: `svc_gamestate` com configstrings e baselines, checksum feed e reinício condicional do filesystem, pure-server paks, `svc_download` em blocos, anel de snapshots e descarte de delta velho.

F19. Rowan Claude, *yojimbo client state machine* — `https://raw.githubusercontent.com/mas-bandwidth/yojimbo/main/STATE-MACHINE.md`. (lida) Documento inteiro: quatro estados, transições, projeção dos dez estados do netcode, `AdvanceTime` como único motor, envio só em CONNECTED, `ConnectLoopback`.

F20. Carnegie Mellon University, *15-466/666 Computer Game Programming*, cronograma Fall 2025 — `http://graphics.cs.cmu.edu/courses/15-466-f25/`. (lida) Página inteira: lição de Networking em 23/09 com aquecimento de sockets, Game5 "Multiplayer" de 23/09 a 07/10, aula de ECS em 21/10.

## Sem fonte conferida

Nenhum item. O antigo tópico sobre orçamento de memória do módulo passou a ter fonte no mecanismo (F16 e F18); o que continua sem número é a dimensão em bytes, registrada em "Lacunas".

## Lacunas

- **Gregory, corpos não lidos:** sei pelos índices que a 2ª edição trata do assunto em §7.7 (p. 375) e que a 3ª removeu a seção, mas não li nem uma linha do texto. Não sei o que o autor recomenda nem se ele cobre servidor dedicado.
- **Valve Developer Community, "Source Multiplayer Networking":** a página e o endpoint `api.php?action=parse` retornaram a proteção Anubis com prova de trabalho. É a descrição de engine mais citada para tick, interpolação e lag compensation, e continua de fora.
- **CMU 15-466, lição `lesson/network`:** a página deu 504 em duas tentativas com timeout maior; o cronograma (F20) confirma que a lição existe em 23/09, mas o conteúdo não foi lido.
- **Sem número em bytes:** nenhuma fonte aberta diz quantos bytes por cliente ou quantas entradas de histórico cabem num orçamento; só há os nomes dos parâmetros (F16) e os nomes dos anéis (F18).
- **Divergência entre fontes sobre o CUGL:** F14 descreve o CUGL como engine C++ sobre SDL; os slides de 2026 (F2) dizem que ele é construído sobre WebRTC com UDP confiável. Não resolvi; os dois ficam registrados.
- **Overwatch:** os números vêm de um artigo que resume a palestra, não da palestra. O vídeo não foi assistido, então taxas e limites podem ter sido arredondados por quem escreveu o resumo.
- **Nenhuma fonte aberta trata do módulo de rede de uma engine em C com design orientado a dados.** O que existe é documentação em C++ (yojimbo, Unreal), uma engine de nós (Godot) e código em C dos anos 2000 (Quake III); a tradução para arrays e sistemas é minha.
- **Postmortem de estúdio pequeno sobre adicionar rede a uma engine já em produção:** a busca devolveu um post de fórum e blogs de marketing, nenhum aberto como fonte. A única orientação sobre chegar tarde é a da Unreal (F3).
- **Nenhum arquivo foi baixado.** Todas as fontes abriram como texto ou PDF convertido pela ferramenta de leitura; não usei `pdftotext` nem pasta temporária.
