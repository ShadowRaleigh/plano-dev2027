# Roteiro de detalhamento de um nó

Este arquivo diz como detalhar um nó da árvore de habilidades em conteúdos e tópicos. Cada nó ganha um arquivo próprio nesta pasta, com o nome `<código>-<nome-curto>.md` (por exemplo, `B2-memoria-e-desempenho.md`).

## Para que serve o detalhamento

1. Orientar a montagem de testes e perguntas do diagnóstico.
2. Servir de referência quando o dono do plano for estudar ou tiver dúvida.
3. Indicar que livros vale buscar e fichar para cada conjunto de tópicos.

## O problema a evitar

Uma lista de tópicos tirada da cabeça repete o senso comum do assunto: os títulos de capítulo que qualquer introdução traz. Isso não serve. O detalhamento precisa do conhecimento que os cursos de verdade cobram e que quem trabalha na área usa: os casos específicos, os números, as armadilhas, as técnicas com nome, as decisões que aparecem em código real.

Por isso, todo tópico tem de sair de uma fonte que você abriu durante este trabalho. Tópico sem fonte lida não entra na lista principal; se você o considera importante mesmo assim, ponha em "Sem fonte conferida", no fim.

## Onde buscar

Comece pelo que já está no repositório, depois vá para fora.

1. **No repositório:** a linha do nó em `arvore-de-habilidades.md` (alvo, pré-requisitos, critério de graduação, material), o item correspondente em `lista-de-requisitos.md`, a evidência em `pesquisa-curriculos/00-mapa-de-requisitos.md` e os arquivos de `pesquisa-curriculos/` das escolas e cursos citados para o nó.
2. **Syllabi e ementas** dos cursos que o mapa cita para o nó e de cursos equivalentes de outras universidades: cronograma semana a semana, lista de laboratórios e trabalhos, bibliografia.
3. **Sumários de livros-texto** da área (índice de capítulos e seções, na página da editora ou do autor), para ver o que o livro cobre e em que ordem.
4. **Prática:** documentação oficial, código aberto de engines e bibliotecas, palestras técnicas (GDC, CppCon, SIGGRAPH e semelhantes), postmortems, artigos de quem construiu o sistema. Para negócio e marketing: documentação das lojas, relatórios com dados, textos de quem publicou jogos.
5. **Normas e especificações**, quando o assunto tem (padrão da linguagem, ABI, formato de arquivo, termos da loja, lei).

Leia sumários, índices e descrições; não copie trechos longos de obra nenhuma. Cada tópico é escrito com palavras suas.

## Calibração

- **Pelo alvo do nó.** Noção pede aplicar, Competência pede analisar, Proficiência pede avaliar, Domínio pede criar. Um nó em Noção tem poucos tópicos, os que bastam para usar o assunto sem travar. Um nó em Domínio vai até o que é preciso para projetar e construir a coisa do zero e defender as decisões.
- **Pelo dono do plano.** Ele programa em C, trabalha em Windows, adota design orientado a dados e ECS em vez de orientação a objetos, quer engine e linguagens próprias, faz 2D e 3D, e quer fundar um estúdio pequeno no Brasil. Quando a fonte só cobre ferramenta de outro sistema operacional, procure a equivalente em Windows. Quando a fonte ensina o assunto em C++ orientado a objetos ou numa engine comercial, registre o conceito e diga o que muda no caminho dele.
- **Pela fronteira com os vizinhos.** Vários nós se tocam (B2 e D7, C6 e T4, S5 e T8). Diga o que fica neste nó e o que pertence a outro, pelo código.

## Formato do arquivo

Use exatamente estas seções, nesta ordem.

```markdown
# <código> <nome do nó>

Alvo: <Noção | Competência | Proficiência | Domínio>. Precisa antes: <códigos>. Detalhado em <data>.

## Escopo

Dois ou três parágrafos: o que o nó cobre, onde ele termina e o que fica para qual nó vizinho. Diga também o que o alvo exige na prática (o que a pessoa precisa conseguir fazer).

## Tópicos

### <Unidade 1: nome>

- **<Tópico>.** O que a pessoa precisa saber ou conseguir fazer, com o detalhe técnico que o distingue do senso comum (o caso, o número, a técnica com nome, a decisão). Uma a quatro frases. [F3, F7]
- ...

### <Unidade 2: nome>

...

## Como aparece na prática

Lista de casos reais ligados aos tópicos: como uma engine, uma biblioteca, um jogo ou um estúdio resolve aquilo, com a fonte. Cada item: caso → o que ele mostra. [Fn]

## Armadilhas e erros comuns

O que costuma dar errado, tirado das fontes (notas de curso, palestras, postmortems). [Fn]

## Fora do alvo

O que as fontes cobrem e este nó deixa de fora por causa do alvo ou do caminho dele, com uma linha de motivo.

## Livros e materiais para fichar

Tabela: obra (autor, título, edição ou ano) | capítulos ou partes que servem | unidades do nó que cobre | por que esta e não outra. Só obras que você viu citadas em syllabus ou cujo sumário você abriu.

## Fontes

Lista numerada F1, F2... Cada uma: o que é (syllabus, sumário de livro, documentação, palestra, código, artigo), instituição ou autor, ano, URL, e o que você tirou dela. Marque com (lida) o que você abriu de fato e com (só citada) o que apareceu em outra fonte e você não conseguiu abrir.

## Sem fonte conferida

Tópicos que você considera necessários e para os quais não achou fonte. Pode ficar vazio.

## Lacunas

O que você procurou e não achou, páginas que não abriram, pontos em que as fontes discordam.
```

## Regras

- Texto em pt-BR, em frases completas. Termo técnico fica em inglês, sem tradução (stack, heap, cache line, vertical slice).
- Sem perguntas de teste e sem plano de estudo: isso é feito depois, a partir deste arquivo.
- Não repita a tabela da árvore. O detalhamento começa onde ela termina.
- Tamanho: o que o alvo pedir. Como referência, um nó em Noção fica em torno de 10 a 20 tópicos e um nó em Domínio em torno de 40 a 80, em quatro a dez unidades.
- Não invente fonte, URL, número de capítulo nem código de disciplina. O que não foi conferido vai para "Lacunas".
- Marque cada fonte com um de três estados: (lida) para o que você abriu na web agora, (lida pela cópia do repositório) para o que você leu só em `pesquisa-curriculos/`, e (só citada) para o que apareceu em outra fonte e não abriu. Diga também quanto leu: a página inteira, só o sumário, só o índice de aulas.
- A ferramenta de leitura de páginas pode devolver um resumo em vez do texto bruto. Valor, prazo, limite e medida que você tirar de uma página entram com a fonte ao lado, e as fontes de onde saíram números levam a data em que você conferiu.
- A mesma ferramenta às vezes completa a resposta com conhecimento geral que não está na página. Só vale o que a página traz; se a resposta mistura as duas coisas, peça de novo só o que está escrito na página ou descarte o trecho.
- PDF que chega como binário pode ser baixado só para converter em texto e ler. O dono do plano já autorizou isso em 04/12/2026; você não precisa pedir de novo. A autorização vale para PDFs de universidades, editoras, autores, sociedades científicas, órgãos de padrão e documentação oficial, e para nenhum outro tipo de arquivo. Um PDF que a ferramenta de leitura salvou sozinha na pasta de resultados da sessão pode ser convertido do mesmo jeito.
- Como converter: baixe para uma pasta temporária nova e vazia fora do repositório, guarde os seus scripts em outra pasta e prefira a ferramenta de linha de comando `pdftotext`. Se usar Python, rode com `-I`; se a biblioteca de PDF não carregar com `-I`, não troque por outra opção: use `pdftotext` ou registre o PDF em "Lacunas". Nunca abra, execute nem extraia o arquivo como código. Não deixe nada disso no repositório. Diga no relatório final quais arquivos baixou.
- Quando duas fontes dão valores diferentes para a mesma coisa, registre os dois no tópico, cada um com a sua fonte, diga qual é o mais conservador e repita a divergência em "Lacunas". Não escolha um em silêncio.
- Em assunto que muda com o tempo (regras de loja, preços, leis, versões de ferramenta), escreva no Escopo que os valores valem na data da conferência.
- Em "Livros e materiais para fichar", se você não abriu o sumário da obra, escreva "sumário não aberto" na coluna de capítulos em vez de estimar. Documentação, curso aberto, série de artigos e palestra também entram na tabela quando são a melhor fonte de uma unidade.
- Não escreva caminho de pasta com nome de usuário do Windows; use caminhos relativos ao repositório.
- Não abra arquivos que terminam em `.criterios.md` nem a pasta `diagnostico/sessoes/`.
- Grave só o arquivo do seu nó. Não altere nenhum outro arquivo do repositório e não faça commit.
