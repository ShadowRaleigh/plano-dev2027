# Critérios da tarefa de nível 6 de A1 (entrega)

Arquivo de gabarito. Não abrir antes da entrega.

Verificação, pela tabela de entregas de código: (1) roda e cumpre o pedido fora do caso feliz, pelos casos abaixo; (2) ele explica uma decisão e uma alternativa que descartou; (3) faz ao vivo uma alteração pequena pedida na hora (candidatas: acrescentar um tipo de item; mudar o limite do nome; acrescentar um sexto campo opcional).

Conferência do formato: cada erro é comparado pelo par "linha N" e campo; o texto do motivo é livre. Confere-se também a ordem dos erros, as duas linhas de resumo e o código de saída.

Casos de teste (um arquivo por caso):
1. Arquivo todo válido, 5 itens: nenhum erro; `itens validos: 5`; `linhas com erro: 0`; saída 0.
2. Arquivo só com o cabeçalho: 0 e 0; saída 0.
3. Arquivo inexistente: mensagem de erro de abertura; saída 2.
4. Cabeçalho errado (campo trocado ou faltando): `linha 1: cabecalho`; saída 2; nada mais é processado.
5. Linha com 4 campos e linha com 6 campos: `linha N: campos` em cada uma, e só esse erro na linha.
6. id: zero, negativo, texto, vazio, repetido (erro na segunda ocorrência).
7. nome: vazio; 30 caracteres (válido); 31 caracteres (erro).
8. tipo: valor fora da lista; com maiúscula ("Arma", erro); vazio.
9. preco: negativo, decimal ("10.5", erro), texto, zero (válido).
10. peso: negativo, texto, "2.5" (válido), "0" (válido), "2,5" (vira 6 campos, erro de campos).
11. Linha com dois campos errados: dois erros, na ordem dos campos (id antes de tipo, por exemplo).
12. Linhas em branco no meio e no fim: ignoradas, mas a numeração das linhas seguintes conta as em branco.
13. Campo numérico com espaço (" 10"): erro, porque não há remoção de espaços.
14. Resumo com mistura: 3 válidos e 2 linhas com erro; saída 1.
15. Restrição de organização: nenhuma função com mais de 40 linhas; nenhuma biblioteca de CSV. Conferido por leitura.

Leitura: passa se os casos 1 a 14 dão o resultado certo, com tolerância para uma falha em caso fino (7, 12 ou 13) que ele corrija na hora ao ser mostrada, se a restrição 15 for cumprida e se as verificações (2) e (3) forem feitas sem ajuda.
