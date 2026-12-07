# Diagnóstico: matemática e física

Regras em `00-como-funciona.md`.

## C1 Álgebra linear e geometria · alvo Domínio

- **Lembrar.** O que o produto escalar e o produto vetorial de dois vetores devolvem?
- **Entender.** Explique geometricamente o que significa multiplicar um vetor por uma matriz e por que a ordem das matrizes importa.
- **Aplicar.** Um inimigo está na posição P olhando na direção D. Escreva o teste que diz se o jogador, em J, está dentro de um cone de visão de 60 graus.
- **Analisar.** Um objeto filho gira em torno do ponto errado quando o pai se move. Qual é o erro provável na composição das transformações?
- **Avaliar.** Compare representar a transformação de um objeto 2D como matriz 3x3, como posição mais ângulo mais escala, e como matriz 2x2 mais translação. Qual você guardaria e qual calcularia?
- **Criar.** Escreva uma biblioteca mínima de vetores e matrizes 4x4 com translação, rotação, escala, câmera "look at" e projeção em perspectiva, e um teste que projete um cubo na tela.

## C2 Quaternions, interpolação e splines · alvo Competência

- **Lembrar.** O que é o travamento de eixos (gimbal lock)?
- **Entender.** Explique por que interpolar ângulos de Euler entre duas orientações dá um movimento estranho e o que a interpolação esférica faz de diferente.
- **Aplicar.** Escreva a interpolação linear entre dois pontos e, a partir dela, uma curva de Bézier quadrática.
- **Analisar.** Uma câmera em primeira pessoa inclina sozinha para o lado depois de muitos movimentos do mouse. De onde vem o desvio e como se evita?

## C3 Cálculo I · alvo Noção

- **Lembrar.** O que é a derivada de uma função num ponto?
- **Entender.** Explique por que velocidade é a derivada da posição e posição é a integral da velocidade, e o que um passo de simulação faz com isso.
- **Aplicar.** Dada a posição x(t) = 3t² + 2t, calcule a velocidade em t = 2 e escreva o passo de Euler que aproxima x(t + dt).

## C4 Probabilidade e estatística · alvo Domínio

- **Lembrar.** O que são valor esperado e variância?
- **Entender.** Explique por que a soma de dois dados de seis faces não tem a mesma distribuição que um dado de doze.
- **Aplicar.** Num ataque, rola-se 3d6 e escolhem-se os dois maiores. Calcule a probabilidade de a soma ser 10 ou mais.
- **Analisar.** Jogadores reclamam que uma chance de acerto de 90% "erra demais". Separe o que pode ser percepção, o que pode ser gerador de números ruim e o que pode ser erro de implementação, e diga como distinguir.
- **Avaliar.** Para um drop raro, compare chance fixa por tentativa, chance que cresce a cada falha e sorteio sem reposição num saco. Qual você usaria num jogo cooperativo e por quê?
- **Criar.** Desenhe um sistema de resolução de ações para RPG com três graus de sucesso, calcule a distribuição para personagens fraco, médio e forte, e mostre a planilha ou a simulação.

## C5 Física · alvo Competência

- **Lembrar.** Enuncie as três leis de Newton.
- **Entender.** Explique a diferença entre momento linear e energia cinética e qual dos dois se conserva numa colisão inelástica.
- **Aplicar.** Um projétil sai com velocidade v num ângulo a, sob gravidade g. Calcule alcance e tempo de voo e escreva o passo de atualização por quadro.
- **Analisar.** Uma simulação de mola explode depois de alguns segundos com passo de tempo grande. Por quê, e o que muda se você trocar o método de integração?

## C6 Simulação física e colisão · alvo Proficiência

- **Lembrar.** O que são fase ampla e fase estreita na detecção de colisão?
- **Entender.** Explique o teorema do eixo separador para dois polígonos convexos.
- **Aplicar.** Escreva o teste de colisão entre um círculo e um retângulo alinhado aos eixos, devolvendo a normal e a profundidade de penetração.
- **Analisar.** Numa pilha de caixas, as de baixo tremem e afundam umas nas outras. Quais partes do resolvedor você investigaria e em que ordem?
- **Avaliar.** Compare escrever a própria colisão 2D com integrar uma biblioteca pronta, para um jogo de plataforma e para um jogo de física com empilhamento. Onde você traça a linha?
