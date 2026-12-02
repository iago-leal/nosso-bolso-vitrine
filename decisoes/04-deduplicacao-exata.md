# 04. Repetido é repetido pela chave exata, nunca por semelhança

- **Status:** aceita
- **Data:** 2026-10

## Contexto

Importar o mesmo extrato duas vezes, ou dois extratos que se sobrepõem, não pode duplicar despesa. A tentação é achar «parecidos» por heurística, mas heurística erra nos dois sentidos: apaga uma compra legítima ou deixa passar uma repetida.

## Decisão

Cada linha importada recebe uma chave de texto, e a comparação é de igualdade exata. Quando o arquivo traz um identificador próprio da operação, a chave combina esse identificador com a data e o valor; quando não traz, usa um resumo (hash) de data, valor e descrição normalizada. A chave é escopada pela conta de origem, e o índice do banco a reforça, de modo que o erro apareça alto se o código falhar. Uma mesma chave nunca mistura os dois regimes. Um caso real de produção, em que duas linhas distintas compartilhavam identificador, levou a incluir data e valor na chave.

## Consequências

- Reimportar é seguro: o relatório da importação diz o que entrou e o que já existia.
- A receita da chave existe em um lugar só, para que duas cópias não divirjam em silêncio.
- A sincronização automática das contas passa pelo mesmo caminho de gravação, com uma data de corte por conta para que a mesma transação não entre pelos dois canais.
