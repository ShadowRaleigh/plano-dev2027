# O2 Produção de assets

Alvo: Noção. Precisa antes: nada. Detalhado em 04/12/2026.

## Escopo

This node covers the authoring side of the two asset families a solo developer or small team actually ships: 2D sprites and tilesets, and a 3D mesh with its UVs, texture set and skeleton. It covers what a handover package must contain (UV set, second UV set for baking, PBR map set, rest pose, clips, collision proxy, LODs), how each of those items is produced well enough to be usable, and how to estimate what an asset costs before it exists — bytes of VRAM, number of draw calls, minutes of lightmap bake, texture size implied by texel density. It ends where the file leaves the DCC tool and becomes a named entry in an asset list.

Boundary. Artistic judgement — style, palette direction, reference boards, refusing an asset that does not fit — is O1, and so is the critique vocabulary that goes with it. The other row the tree also labels O2 (Integração de assets, Competência, CMU 15-466) owns the runtime side: authoring-format-to-runtime-format code beyond the export script, chunk-based file layout, load order, resolving paths relative to the executable, and packing an atlas at build time. Skinning math, clip blending, state machines and IK are E5; here rigging appears only as hierarchy, pivots and rest pose. Shader authoring and lighting technique are the rendering nodes (T3/E3): from this side only channel layout, colour space and the UV2/texel-size data the baker needs. Audio assets are O3, visual scripting H2, licence terms of bought assets U5, and the mechanics of Git for binary files H3 — here only the rule of what must be committed survives.

For Noção the person must be able to: make one small sprite and one small 3D prop from blockout to textured, hand both over with the data listed above, and attach a number to each — texture size derived from texel density and viewing distance, VRAM after block compression, material count, and whether the asset needs a lightmap or a LOD at all. On the plan owner's path — C, Windows, data-oriented, own engine — every item reads as data: a sprite is a texture plus a rect table, a mesh is an index buffer plus vertex streams, a material is a set of slots with channel meanings, and cost is bytes and state changes. Tools follow from that: Blender and Aseprite on Windows, glTF as interchange, BC-compressed DDS at the end. Numeric values here were checked on 04/12/2026 against Godot 4.7, Unity 6000.6 and the Direct3D 11 documentation, and move with engine versions and hardware.

## Tópicos

### Unit 1: What an asset is, and what it costs

- **An asset is a bundle, and the pipeline has two layers.** The production unit is the mesh or sprite plus its material and texture set, its collision proxy, its LODs and — for characters — skeleton and clips; Sheridan's first asset course gives a module item to "Assets Lists and effectiveness" next to the import into the engine, and the Utah catalogue describes the subject as interdependencies "at two meta levels — the asset production pipeline, and the team pipeline", that is, what each file must contain versus who owes it to whom. What delays a build is a missing entry on the list, not an ugly one. [F1, F2, F21]
- **Texture memory arithmetic.** For an RGBA8 texture with mipmaps, 1024² costs 5.33 MiB uncompressed, 2048² costs 21.33 MiB and 4096² costs 85.33 MiB; block compression brings those to 1.33 / 5.33 / 21.33 MiB, a 4–6× reduction. Mipmaps add about 33%, dropping alpha saves 25%, and disabling mipmaps saves another 25% — so one 4K albedo is a budget decision, not a detail. [F6]
- **The BC family on Windows and what it buys.** Direct3D expresses block compression per 4×4 pixel block: BC1 is 8 bytes (0.5 byte per pixel, 1-bit alpha), while BC2/BC3/BC5/BC6H/BC7 are 16 bytes (1 byte per pixel); BC1–BC3 are supported from feature level 9.1, BC4/BC5 from 10, and BC6H/BC7 need 11, carried in DDS containers. Because texture compression differs per platform and GPU, the asset set is platform-specific by nature — the CMU pipeline lesson makes exactly this point when asking what a Windows/Direct3D, macOS/Metal and Linux/Vulkan build would each ship. [F8, F19]
- **Draw calls follow unique materials, not triangle count.** Godot notes that raising the number of *unique* materials has a performance cost of its own, and Sheridan's optimisation module names "draw calls and UV atlas generation" as the lever; on the engine side, Godot can import an image as a TextureAtlas of several textures, supported in 2D only. Fewer, larger textures with fewer materials is the whole trick. [F14, F2, F6]

### Unit 2: 2D — sprites and tilesheets

- **Sprite resolution decides what a pixel can mean.** A 96×96 character still behaves like drawing, while at 32×32 every pixel carries a feature — Mario's eye and ear are two pixels and the moustache exists to separate nose from face. Fixing the grid before drawing sets how much detail the entire game can afford. [F10]
- **Line craft: jaggies, anti-aliasing, selective outlining, dithering.** Jaggies cannot be eliminated, only minimised, and on curves they appear when segment lengths do not grow or shrink consistently; AA must stay inside the silhouette because AA painted against a guessed background breaks on a different one; selective outlining replaces black contour with lit or shadow colours; dithering bridges two shades and avoids the banding that flat gradients produce. These are named, checkable techniques, not taste. [F10]
- **Palette and lossless delivery.** Working palettes are typically 16 or 32 colours; PNG is the lossless format for static sprites and animated GIF for loops, while JPG destroys the palette irreversibly. The engine side must agree: pixel art needs lossless import with VRAM compression off, and an automatic "detect 3D" switch can silently move a texture to block compression and ruin it. [F10, F6]
- **A 2D asset ships as pixels plus a rect table.** A tilesheet needs one uniform tile size set *before* the atlas is created, margins and separation exist for sheets that carry gutters or attribution borders, and a 1-pixel transparent padding around each tile prevents bleeding under filtering; scene-based tiles cost one instance per placed tile, so plain atlases are the default, with terrain peering bits choosing edge variants automatically. The CMU sprite pipeline makes the deliverable explicit: the authoring file (layered GIMP XCF) is extracted by a script and packed into a `.png` plus an `.atlas` file that records where each sprite sits, so the runtime never guesses frames from a grid. [F12, F19]

### Unit 3: 3D — mesh authoring

- **Prop from blockout to polish, with pivots that survive.** The graded unit in the first asset course is a simple multi-part prop modelled from blocking to polish, given a UV layout and a basic texture, then rigged through an explicit skeleton hierarchy, grouping and pivots — the course teaches grouping and pivots as rigging topics, not as modelling afterthoughts. [F1]
- **Topology and export hygiene.** GPUs draw triangles, so quads and n-gons are triangulated somewhere; doing it in the DCC before export gives consistent results because importer triangulation of n-gons is unpredictable. Also before export: apply object transforms, which editor selection depends on, and reset the skeleton to its rest or T-pose, since the mesh must not be deformed by bones when it is exported. [F7, F3]
- **Modular kits and a collision proxy.** Environment work is built as modular 3D tiles and panels on a grid, with mesh optimisation, a separate collision model and LOD creation as named steps. Ahearn's texture book, optional reading in the same course, has a chapter on "Low-Polygon, High-Texture Detail", which is the polygon-versus-texture budget decision seen from the texture side. [F2, F16]

### Unit 4: UVs, textures, baking

- **Unwrap order, seams and the distortion test.** Unwrapping is recommended once only minor geometry changes remain, because faces added afterwards need remapping; the workflow is mark seams, select faces, choose an unwrap method, adjust, then apply a test image to check distortion before editing islands. Distortion found after texturing is a redo. [F9, F1]
- **Texel density is a game-wide number.** It is measured in pixels per centimetre or per metre — the reference opens with 2.56 px/cm, i.e. 256 px/m, and recommends about 20.48 px/cm for personal work — and it is set by viewing distance: first-person games carry the highest density, third-person lower, top-down lowest, with deliberate exceptions for weapons, cutscene props and inspectable items. Trim sheets accept roughly 25% deviation up or down to fit a layout, and some in-house engines block object scaling (or the submission of scaled objects) precisely to keep density from drifting. [F18, F6]
- **Estimating an asset before modelling it.** Take the rough dimensions of the object, or box it with a proxy model, and divide by the chosen texel density to get the texture size the asset will need — the reference's technique for pricing a texture before any geometry exists; tiling counts on tileable surfaces and UV island rescaling for partially visible parts are the two levers afterwards. This is the concrete way to answer "how much does this prop cost" before building it. [F18]
- **Bake high-poly detail into a normal map, and get the convention right.** Artists generate normal maps from very high resolution source models and map them onto a game-ready low-poly version; in Unity's format the neutral value is the colour #8080FF, because RGB stores direction halved and offset by 0.5, and Unity uses Y+ maps, "sometimes known as OpenGL format", while Godot expects X+, Y+, Z+ and needs the Y channel inverted for DirectX-style maps. Two-channel RGTC preserves normal detail at RGBA-sized memory with the blue channel ignored, and roughness filtered against the normal map at import reduces specular aliasing. [F20, F6, F2]
- **PBR sets, channel packing and alpha edges.** A PBR material ships either as separate maps or as one ORM texture carrying ambient occlusion, roughness and metallic; packing channels is how the map count stays inside the texture budget. Transparent edges need explicit handling — filling colour under transparent pixels, or premultiplied alpha with the matching blend mode — or bilinear filtering produces a fringe. [F15, F6]

### Unit 5: Handover — rig, clips, lighting data, LODs, contract

- **Rig and clips as deliverables.** A prop or character leaves the DCC with a skeleton hierarchy, pivots and a rest pose, plus clips authored from blocking to polish; timing is prototyped before 3D with a storyboard and an animatic, which is cheap to change and is itself a graded assignment in the first asset course. [F1, F7]
- **LOD authoring, manual and automatic.** Manual LODs are authored as progressively lighter meshes; automatic decimation happens on import for glTF, .blend, Collada and FBX but not for OBJ unless it is imported as a scene, with a default threshold of 1 pixel tuned to look perceptually lossless and a per-node LOD bias trading quality for performance. Decimation can break skinned meshes, and hierarchical LOD can swap a group of houses for one batched mesh or a distant tree for a Sprite3D impostor — cheaper materials at distance, with normal maps and other per-pixel features off, matter as much as fewer vertices. [F13, F14]
- **Lightmap UV2 and the numbers attached to it.** Baked lighting needs a second UV set in which no two faces share pixels, generated on import with a texel size of 0.2 by default and 0.5 or more for large scenes; a mesh reused at wildly different scales gets inefficient lightmaps because UV2 is generated for the first instance, and the unwrap cache files must be committed so reimports stay consistent. Bake time runs from minutes to hours and can exhaust video memory, so quality is raised only for the final bake. [F11]
- **The handover contract: authoring format in, runtime format out, generated files committed.** The pipeline lesson's core claim is that authoring and processing are separated from use: the converter, exporter and authoring file may be slow, hacky and machine-specific because they run only in the studio, while the runtime format and code ship — and "if your runtime format requires parsing in any sophisticated sense, it isn't a good runtime format", so the parsing belongs in the pipeline. From the production side this fixes the contract: a style-guide session opens the pipeline course before topology or UVs, standardisation and version control are graded outcomes, and generated assets are checked in as a deliberate exception to "never commit binaries", which also surfaces non-deterministic export scripts. [F19, F3, F11]

## Como aparece na prática

- CMU's sprite pipeline authors sprites as layers inside one XCF, extracts them with a script, packs them into a PNG plus an `.atlas` rect table, and orchestrates the whole thing with a Makefile — with a separate Python script added only for Windows → the pipeline is a build step, and Windows support is a bolt-on nobody is proud of. [F19]
- The same lesson's room format starts from runtime usage, goes out to GIMP as PNG authoring with channel meanings (red = door index, blue = tile index) and comes back as a chunked binary → design runs from both ends inward, and the authoring format is chosen for the tool that exists. [F19]
- Sheridan's optimisation module lists "Modifying purchased models" next to draw calls and UV atlas generation, graded as the "Asset Optimization" assignment (10%) → for a small studio, buying and re-authoring is a legitimate pipeline stage. [F2]
- Sheridan's second course adds a lightmap and lighting module after optimisation (lightmap UVs in the DCC versus the engine, GI, probes, generation) → lighting data is authored as part of the asset, then baked as a batch. [F2]
- Godot's texture import table prices the same asset five ways (lossless, lossy, VRAM compressed, uncompressed, Basis Universal) → one PNG can be 85 MiB or 21 MiB of VRAM at 4096², and only one of those is defensible for an albedo. [F6]
- Godot's RGTC example keeps more normal-map detail than standard block compression at identical memory → the format choice, not the resolution, is often what saves a normal map. [F6]
- Unity documents the neutral normal map as the flat colour #8080FF, i.e. the vector (0,0,1) after the halve-and-offset encoding → a flat normal map is a checkable constant, which is how a handover can be validated automatically. [F20]
- Lightmap baking "can take several minutes if not more" while voxel GI bakes in seconds, and only 8 lightmap instances render at once → lighting data is a schedule item, not a button. [F11]
- Visibility ranges replace four house meshes with one batched mesh at distance, children pointing at it as their visibility parent → HLOD is authored by deciding what the far version looks like. [F14]
- Automatic LOD does not run on OBJ files unless the import type is changed to Scene → a file format choice silently removes an optimisation. [F13]
- A DigiPen CG 125 submission breaks unless the accompanying `targas` folder is copied with the project → external texture references are the common "it worked on my machine" failure in handover. [F5]
- Utah's asset pipeline course spends one week on topology, one on UVs, two on character and one on version control → the character is the expensive item and the one that overruns. [F3]
- The Kenney tilesheet used in the TileSet guide is a uniform 64×64 grid, and the guide recommends leaving the 1-pixel texture padding enabled → the tile grid and the padding are decided before any tile is painted. [F12]

## Armadilhas e erros comuns

- Exporting quads or n-gons and letting the importer triangulate them → unpredictable or visibly wrong triangulation; triangulate in the DCC and apply the modifier. [F7]
- Exporting a mesh still deformed by its armature, or with unapplied object transforms → the rest pose is baked in and editor selection misbehaves. [F7]
- Leaving pixel art on automatic 3D detection or VRAM compression → the art is destroyed and, at low resolution, performance does not improve enough to justify it. [F6]
- Saving sprite work as JPG, or letting a platform convert the PNG → palette and hard edges are gone permanently. [F10]
- Anti-aliasing the outer edge of a sprite against a guessed background colour → a halo appears on every other background. [F10]
- Importing a DirectX-style normal map into an OpenGL-style engine without inverting Y → lighting reads inverted on one axis and looks like a modelling mistake. [F6, F20]
- Ignoring alpha fringing on cut-out textures → dark outlines under bilinear filtering. [F6]
- Reusing one mesh at very different scales in a lightmapped scene → UV2 comes from the first instance and the lightmap is inefficient. [F11]
- Ignoring `*.unwrap_cache` in version control → UV2 reimports differ across machines and platforms. [F11]
- Building a tilesheet without margins, separation or padding → tiles bleed into each other, or attribution borders become tiles. [F12]
- Using scene tiles for ordinary decoration → one instance per placed tile, far heavier than an atlas. [F12]
- Enabling automatic LOD on skinned meshes without checking → decimation can visibly break deformation. [F13]
- Baking lightmaps at maximum quality while iterating → minutes to hours per bake, and the bake can exhaust video memory and crash. [F11]
- Letting the runtime format need real parsing, and then reaching for a regex in the loader → the parsing belongs in the export script, where it can be thrown away. [F19]
- Writing an exporter and not committing its output → the pipeline has to be reproduced on every machine, and non-determinism in the script stays invisible until it bites. [F19]
- Scaling objects to fake a bigger asset → texel density drifts against everything else in the scene; in-house engines sometimes reject the scaled object outright. [F18]
- Mirroring UVs on a face or other recognisable feature to double texel density → Godot warns that mirrored UVs can look unnatural on human faces; mirror only where symmetry will not be noticed. [F6]
- Spending hours polishing one sprite → pixel art rewards perfectionism and the schedule does not. [F10]
- Enabling 2D mipmaps by habit → about 33% more memory for no visible benefit when the camera never zooms out. [F6]

## Fora do alvo

- Style direction, palette choice as art direction, reference boards and critique vocabulary: O1; here the palette is only a constraint with a colour count.
- Shader authoring and node-based shader systems (a week pair in the pipeline course, a chapter in Ahearn): T3/E3; only channel layout and colour space matter here.
- Visual scripting and blueprints (two weeks in the same course): H2.
- Runtime asset code — chunked file layout, `Load<T>`-style load order, locating data relative to the executable, and the platform-specific compressed-texture set actually shipped: the tree's other O2 row (Integração de assets, CMU 15-466).
- Skinning math, clip blending, animation state machines, IK and retargeting: E5; rigging here stops at hierarchy, pivots and rest pose.
- Weight-painting craft and control-rig building: beyond Noção, and its runtime consequences are E5.
- Lighting design, GI technique selection, denoisers and probe placement: the rendering nodes; this node only supplies UV2 and texel size.
- Sound effects, music and middleware: O3.
- Licence terms, resale rights and contracts for purchased assets: U5.
- Particles, VFX and UI art: M1 and the rendering nodes.

## Livros e materiais para fichar

| Obra | Capítulos ou partes que servem | Unidades do nó que cobre | Por que esta e não outra |
|---|---|---|---|
| Ahearn, Luke. *3D Game Textures: Create Professional Game Art Using Photoshop*, 4th ed., A K Peters/CRC Press, 2016 | Cap. 2 "The Basics of Computer Graphic Technology" (power of two and the grid, UV mapping, game optimisations); cap. 5 (determining texture needs); cap. 6 (low-polygon, high-texture detail); cap. 10 (normal maps) — sumário aberto, capítulos não lidos | 1, 3, 4 | Citado como bibliografia opcional nas duas disciplinas de asset da Sheridan; é o único livro de textura que aparece nas duas |
| Ahearn, Luke. *3D Game Environments*, CRC Press, 2017 | sumário não aberto | — | Bibliografia opcional em F1 e F2; índice não aberto |
| Derakhshani, Dariush. *Introducing Autodesk Maya 2016*, Sybex, 2015 | sumário não aberto | — | Bibliografia opcional em F1; serve ao caminho Maya da USC, não ao caminho Blender do dono do plano |
| Blender Manual 5.x, "UV Unwrapping — Introduction" (documentação oficial) | página inteira | 4 | Gratuito, atual e no sistema operacional do dono do plano; fonte do fluxo seams → unwrap → test image |
| Documentação do Godot 4.7: Importing images; Model export considerations; Mesh LOD; Visibility ranges; LightmapGI; Using TileSets; ORMMaterial3D | páginas inteiras | 1–5 | Define os números citados (memória, mipmaps, formatos BC, texel size, threshold de LOD, UV2); factos de pipeline, botões do Godot |
| Documentação da Unity 6000.6, "Introduction to normal maps (bump mapping)" | página inteira | 4 | Segunda engine a confirmar a convenção Y+ e a codificação do normal map; o par com a Godot elimina a ambiguidade |
| Dries, Timothy. "Texel Density", Beyond Extent, atualizado em 03/04/2026 | página inteira | 4 | Única fonte de arte aberta com números de densidade, regra de distância de câmara e tolerância de trim sheet; autor é diretor criativo de estúdio |
| Yu, Derek. "Pixel Art Tutorial: Basics", 2019–2021 | página inteira | 2 | Escrito por quem publica jogos (UFO 50), não por um curso; cobre as técnicas com nome que um syllabus não detalha |
| CMU 15-466, lição "Assets" (Jim McCann), captura de 23/10/2022 | página inteira | 1, 2, 5 | Único material aberto que trata o pipeline como código de estúdio: formato de autoria contra formato de runtime, scripts de conversão, commit do gerado |

## Fontes

F1. Course outline — Sheridan College, GAME10561 "Game Asset Creation 1: Art, Animation and Integration", versão 20200106, effective Winter 2020. https://ulysses.sheridanc.on.ca/coutline/coutlineview_sal.jsp?appver=sal&subjectCode=GAME&courseCode=10561&version=2020010601&sec=0 — (lida) página inteira: descrição, resultados de aprendizagem, avaliação por trabalho, módulos 1–5 (concept art, prop multi-part, UV layout, textura, rigging com skeleton hierarchy/grouping/pivots, animação blocking to polish, animatic, asset lists, importação com textura/rig/animação) e bibliografia.

F2. Course outline — Sheridan College, GAME25490 "Game Asset Creation 2: Modelling, Texturing & Animation", versão 20200914, effective Fall 2020. https://ulysses.sheridanc.on.ca/coutline/coutlineview_sal.jsp?appver=sal&subjectCode=GAME&courseCode=25490&version=2020091400&sec=0 — (lida) página inteira: tilemaps e sprites animados, modelagem modular (3D tiles and panels, mesh optimization, collision models, LOD creation), UV avançado, sculpt e bake de high poly para normal map, PBR, modificação de modelos comprados, draw calls e UV atlas, lightmap UVs e light probes; pesos dos 7 assignments.

F3. Syllabus — University of Utah, GAMES 3010 "Asset Pipeline", Spring 2026, seção 301. https://class-tools.app.utah.edu/syllabus/1264/18927/GAMES+3010+Spring+2026+-+Core+syllabus.pdf — (lida) PDF convertido em texto e lido inteiro: outcomes (organização de projeto, padronização, version control; workflows de implementação; documentação técnica; avaliação do pipeline), pesos (60% assignments, 30% projeto final, 10% presença) e cronograma semanal (semana 1 style guides, 2 topology, 3 UVs, 4 shaders, 5 complex shaders, 6 pipeline research, 7–8 blueprints, 9–10 character, 12 version control).

F4. Catálogo — University of Southern California, CTAN 452 "Introduction to 3-D Computer Animation", 2 unidades, oferta Fa/Sp. Descrição transcrita em `pesquisa-curriculos/usc.md`. — (lida pela cópia do repositório) parágrafo de ementa: geometric modeling, motion specification, lighting, texture mapping, rendering, compositing, production techniques, em Maya.

F5. Descrição da disciplina — DigiPen, CG 125 "Introduction to 3D Production" (3 créditos), transcrita no ePortfolio de uma estudante (Fall 2022). https://sites.google.com/view/claireandrewseportfolio/academics-digipen/computer-graphics/intro-to-3d-production — (lida) página inteira: interface organization, equipment options, production elements, e técnicas de texture mapping, modeling, rigging, lighting, cameras e animation; nota da aluna de que o projeto quebra sem a pasta `targas`. Não é a página oficial da DigiPen.

F6. Documentação — Godot Engine 4.7, "Importing images". https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_images.html — (lida) página inteira: formatos, modos de compressão, tabela de memória por resolução com/sem mipmap e por modo, mipmaps (+33%), RGTC para normal maps, convenção OpenGL/DirectX, fix alpha border e premultiplied alpha, densidade de texel e tamanhos em 3D, UVs espelhadas, vertex colours, TextureAtlas em 2D.

F7. Documentação — Godot Engine 4.7, "Model export considerations". https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/model_export_considerations.html — (lida) página inteira: eixos (Y up, +Z como frente do asset, o que isso significa no Blender), triangulação antes do export e imprevisibilidade com n-gons, aplicar transforms, exportar em rest/T-pose, materiais PBR separados, luzes montadas na engine.

F8. Documentação — Microsoft Learn, "Texture Block Compression in Direct3D 11", atualizada em 2026-09-08. https://learn.microsoft.com/en-us/windows/win32/direct3d11/texture-block-compression-in-direct3d-11 — (lida) página inteira: formatos BC com source data, bytes por bloco 4×4 (BC1 e BC4: 8; BC2, BC3, BC5, BC6H, BC7: 16), feature level mínimo, DDS como contêiner de BC6H/BC7.

F9. Documentação — Blender Manual 5.3, "UV Unwrapping — Introduction". https://docs.blender.org/manual/en/latest/modeling/meshes/uv/unwrapping/introduction.html — (lida) corpo da página: relação UV/vértice, UV islands, recomendação de desembrulhar com a geometria quase final, fluxo em 6 passos com seams, método de unwrap e imagem de teste.

F10. Artigo — Derek Yu, "Pixel Art Tutorial: Basics", 2019, atualizado em 28/01/2020. https://www.derekyu.com/makegames/pixelart.html — (lida) página inteira: paletas de 16/32 cores, jaggies, AA e o problema de AA contra fundo desconhecido, selective outlining, dithering e banding, 96×96 contra 32×32 (olho e bigode do Mario), PNG contra JPG, aviso sobre custo real de pixel art e sobre polir demais.

F11. Documentação — Godot Engine 4.7, "Using Lightmap global illumination". https://docs.godotengine.org/en/stable/tutorials/3d/global_illumination/using_lightmap_gi.html — (lida) página inteira: UV2 sem pixels compartilhados, unwrap no import com texel size 0.2 por padrão e 0.5+ para cenas grandes, UV2 da primeira instância e o problema de escalas, `*.unwrap_cache` no version control, tempos de bake, risco de crash, limite de 8 LightmapGI, denoisers.

F12. Documentação — Godot Engine 4.7, "Using TileSets". https://docs.godotengine.org/en/stable/tutorials/2d/using_tilesets.html — (lida) página inteira: tile size uniforme definido antes do atlas, margens e separação, padding de 1 pixel contra bleeding, scene tiles com custo por instância, camadas de física/navegação/oclusão, terrain sets e peering bits, alternative tiles.

F13. Documentação — Godot Engine 4.7, "Mesh level of detail (LOD)". https://docs.godotengine.org/en/stable/tutorials/3d/mesh_lod.html — (lida) página inteira: geração automática no import para glTF/.blend/Collada/FBX e ausência dela em OBJ, meshoptimizer, threshold padrão de 1 pixel, LOD Bias por nó, risco em malhas com skin.

F14. Documentação — Godot Engine 4.7, "Visibility ranges (HLOD)". https://docs.godotengine.org/en/stable/tutorials/3d/visibility_ranges.html — (lida) página inteira: Begin/End medidos do centro da AABB, margens como histerese, modos de fade, Visibility Parent com o lote de casas, Sprite3D impostor, materiais mais simples na distância, dithering no lugar do alpha, custo de materiais únicos.

F15. Documentação — Godot Engine 4.7, classe `ORMMaterial3D`. https://docs.godotengine.org/en/stable/classes/class_ormmaterial3d.html — (lida) página inteira: uma única textura ORM para ambient occlusion, roughness e metallic.

F16. Sumário de livro — Luke Ahearn, *3D Game Textures: Create Professional Game Art Using Photoshop*, 4th ed., A K Peters/CRC Press, 2016. https://www.oreilly.com/library/view/3d-game-textures/9781351859769/xhtml/06_Contents.xhtml e https://www.routledge.com/3D-Game-Textures-Create-Professional-Game-Art-Using-Photoshop/Ahearn/p/book/9781138920064 — (lida) só o sumário: capítulos 1–10 com subtítulos, incluindo "The Power of Two and the Grid", "UV Mapping", "Game Optimizations", "Determining Texture Needs", "Low-Polygon, High-Texture Detail", "Normal Maps and Multipass Shaders"; texto dos capítulos não lido.

F17. Página de disciplina — CMU 15-466, Fall 2024, transcrita em `pesquisa-curriculos/nav-cmu-15466.md`. — (lida pela cópia do repositório) só a estrutura do cronograma: leituras "Asset Pipelines (pt 1 e 2)", "Meshes", aula "From Blender to your game", "PPU466 sprite pipeline". Usada para a fronteira, não como fonte de tópico.

F18. Artigo — Timothy Dries, "Texel Density", Beyond Extent, atualizado em 03/04/2026. https://www.beyondextent.com/deep-dives/deepdive-texeldensity — (lida) página inteira: definição e unidades (px/cm, px/m; exemplo 2,56 px/cm = 256 px/m), alvo de 20,48 px/cm para projetos pessoais, relação com distância de câmara (first-person mais alta, third-person menor, top-down mais baixa), trim sheets com ±25% de tolerância, estimativa por proxy model, motores internos que bloqueiam escala de objetos para preservar densidade.

F19. Lição de curso — CMU 15-466, "Assets" (Jim McCann), captura do Wayback Machine de 23/10/2022. https://web.archive.org/web/20221023022110/https://15466.courses.cs.cmu.edu/lesson/assets — (lida) página inteira: definição de asset, pipeline como código que constrói assets, separação entre autoria e uso, formato de autoria contra formato de runtime, "se o formato de runtime precisa de parsing sofisticado, não é um bom formato de runtime", formatos de textura por plataforma, pipeline de sprites (XCF → script → `.png` + `.atlas`), commit dos assets gerados.

F20. Documentação — Unity 6000.6, "Introduction to normal maps (bump mapping)". https://docs.unity.com/en-us/engine/6000.6/manual/materials-and-shaders/built-in/shader-built-in-configure-properties/standard-shader-texture-maps/material-parameter-normal-map/map — (lida) página inteira: Unity usa normal maps Y+ ("OpenGL format"), codificação RGB com metade e offset de 0,5, cor neutra #8080FF, bake de high poly para malha game-ready.

F21. Catálogo — University of Utah, GAMES3010 "Asset Pipeline" (3 cr), página de curso. https://catalog.utah.edu/courses/0166591 — (lida) página inteira: descrição com "interdependencies at two meta levels--the asset production pipeline, and the team pipeline", curso baseado em projeto de equipe, pré-requisitos e oferta Fall/Spring.

## Sem fonte conferida

- A per-asset time figure (hours per prop, per character, per environment kit) that a studio actually plans with. Course schedules and marketing price lists were the only numbers found; neither is a production estimate, so no hour figure is asserted here.
- A pixels-per-unit convention for a custom 2D engine (how many texels correspond to one world unit). The CMU lesson names a "PPU466 sprite pipeline" but the ppu lesson itself was not opened, and no source read states the value.

## Lacunas

- The tree and the requirements list carry two different rows with code O2 ("Produção de assets", Noção, and "Integração de assets", Competência). This file details the Noção row; the other is treated as a neighbour throughout. One of the two codes needs changing, and that decision is not mine.
- No verified studio-side cost data in hours. Searches for GDC talks and postmortems on art budgeting returned only the GDC Vault index and SEO pricing pages; the numbers on those pages are unverifiable and were not used. The route left open is a written postmortem with an art schedule, which was not found.
- The CMU lesson pages answered 504 on the live domain on three attempts, and were finally read through a Wayback capture of 23/10/2022; the 2024/2025 revisions of the same notes were not compared, so any change since 2022 is unknown. In the 07/12/2026 audit the live domain refused the connection and the Wayback capture could not be fetched, so the F19 claims (parsing quote, sprite pipeline, room format) were not re-checked.
- Polycount wiki `Normal_Map_Technical_Details` returned 524 again; the cross-engine table was replaced by reading the Godot and Unity pages directly, which covers two engines and not the whole table.
- DigiPen's official course search renders the catalogue through JavaScript and returned no course text; CG 125's description is still second-hand from a student portfolio.
- Sheridan's outlines are the 2020 versions (the current program page lists the same course codes); the 2025–26 outlines are not public, so assignment weights may have changed.
- GAME22243 "Game Asset Creation 3: Game Feel and Aesthetics" was not opened — no public outline URL resolved — so the boundary between this node and O1/M3 may still be missing a topic.
- F18 gives two numbers eight times apart: 2,56 px/cm (256 px/m) appears only as an example of how density is written, while 20,48 px/cm (2048 px/m) is the value it calls "more than enough" for personal projects. Only the second is a recommendation; F18 gives no separate target per camera type.
- Divergence on LOD: Sheridan puts LOD creation and collision models in the students' hands, while Godot makes LOD automatic on import with a 1-pixel threshold. Both hold in context; the conservative planning reading is that LOD must be authored and checked, because automatic decimation can break skinned meshes.
- Texture-memory figures are Godot's table for RGBA8 with mipmaps; other importers may report slightly different totals for the same file, so treat them as order-of-magnitude.
