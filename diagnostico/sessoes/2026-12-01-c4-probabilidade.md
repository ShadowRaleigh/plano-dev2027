# Sessão de diagnóstico: triagem dos ramos restantes e C4, 01/12/2026

## Triagem dos quatro ramos restantes (autodeclaração, registrada em `registro.md`)

Matemática e física: C1, nunca estudou álgebra linear propriamente; C2, cerca de 3 (já girou objeto com quaternion em engine; não sabe o que é spline); C3, cerca de 2 (não usa cálculo há um ano e meio); C6, 3 ou talvez 2 (sabe a física, não o motor). Pediu teste em C4 (espera estar alto, pensando em probabilidade de ensino médio) e em C5 (acha estar acima do 4).

Programação de jogos e gráficos: em game loop, programação de gameplay, câmera e controle, diz saber fazer dentro da Godot, que entrega a maior parte pronta, e nunca ter implementado fora de engine. IA: cerca de 2 (nunca implementou máquina de estados nem pathfinding). Redes: já fez multiplayer em rede local na Godot. Gráficos: não saberia montar pipeline 2D ou 3D; shaders, cerca de 2; animação, abaixo de 3.

Engine própria e linguagens próprias: nada; abaixo de 3, talvez abaixo de 2, em todos.

Produção, negócio, marketing e arte: cerca de 2 na maioria (contato com os assuntos, pouca experiência, nenhum estudo formal); nada do que envolve publicar, financiar, regras de loja, contratos e tributos.

Ficaram para teste: C4, C5, J4, H1 (engine comercial, que ele não declarou à parte) e B1 C++ (decisão pendente).

Hora e cansaço: fim de uma sessão longa; ele disse não estar tão cansado e quis adiantar.

## C4 Probabilidade e estatística · piso 6, testado no nível 5

### Pergunta 1 · nível 5 · subtópico distribuição de somas de dados

- Pergunta: num RPG, um ataque acerta quando a rolagem mais o bônus do personagem chega ao número-alvo. O objetivo de design é que personagens habilidosos acertem com regularidade e que resultados extremos sejam raros. Dois sistemas de rolagem: (A) 1d20; (B) 3d6 somados. Em até dez linhas, com as contas: (1) qual é a chance de tirar 11 ou mais em cada sistema, sem bônus; (2) partindo dessa situação, quanto um bônus de +2 muda a chance de acerto em cada sistema; (3) qual dos dois você escolhe para o objetivo dado, e o que essa escolha custa.
- Confiança dele: 100% (padrão; não sinalizou dúvida).
- Resposta (resumo fiel, com os erros; ditada, depois de uma pausa para descansar): (1) 1d20: exatamente 50%. 3d6: disse não saber fazer a conta de cabeça e não estar a fim de usar papel ou calculadora; argumentou que a média de cada dado é 3,5, a de três é 10,5, igual à do d20, e que, sendo 11 o corte do meio e a distribuição simétrica nos extremos (um só jeito de dar 3, um só de dar 18), a chance deve ser parecida, "talvez até equivalente". (2) No d20, +2 vale exatamente 10 pontos, porque todos os resultados têm a mesma chance. No 3d6 o aumento é "mais significativo", porque os resultados se concentram no meio; não soube dizer quanto. (3) Escolhe o 3d6, para evitar os resultados extremos. Não disse o que a escolha custa. Contestou a forma: acha que dá para testá-lo sem exigir essas contas.
- Sondagem: esclarecimento, por dois pedidos do enunciado terem ficado sem resposta (o valor no 3d6 e o custo da escolha). Pergunta enviada: "Faltaram duas partes: quanto, em número, o +2 muda a chance no 3d6, e o que a escolha do 3d6 custa. Para o número não precisa de papel: vale escrever um script de poucas linhas que conte os casos ou simule." Resposta: não houve. Ele pediu para ouvir de novo o que é o nó, disse estar muito cansado e preferiu se autodeclarar.
- Nota e justificativa: sem nota. A pergunta foi encerrada sem a resposta à sondagem e não conta como evidência, nem a favor nem contra.
- Gabarito, aberto porque o nó fechou: 1d20 vai de 50% a 60% (+10 pontos); 3d6 vai de 50% (108 de 216) a cerca de 74% (160 de 216, +24 pontos). Custos aceitáveis do 3d6: o bônus pesa muito perto do meio e pouco nas pontas, a faixa útil de bônus é estreita, a conta é difícil de fazer de cabeça, os extremos quase somem. Os critérios completos estão em `2026-12-01-c4-probabilidade.criterios.md`.
- Ocorrências: ele contestou a exigência de conta. Respondido que neste nó a conta faz parte do que se mede (o critério de graduação da árvore é calcular a distribuição de uma mecânica e simular quando a conta não fecha), e que simular por script vale.

### Fechamento de C4: autodeclaração

Ele se autodeclarou no nível 4, "bem longe" do 5 ou do 6. Nas palavras dele: conhece algumas coisas de estatística e mexeu com elas, mas, apesar do tempo no sistema de RPG, quase não calculou nada ele mesmo; via quais técnicas usar e pedia a uma IA para rodar os números e montar o simulador. Registrado como "abaixo de 5 (estima 4)", fechado por autodeclaração, sem medição.

## Pendências

- C5 (nível 4), J4 (nível 4), H1 (nível 4) e a decisão sobre B1 C++.

