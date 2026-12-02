# 03. O acerto em aberto nunca é gravado, e a quitação recalcula

- **Status:** aceita
- **Data:** 2026-06

## Contexto

O acerto diz quem deve quanto a quem. Se ele fosse gravado enquanto o mês está aberto, qualquer importação ou correção posterior o deixaria desatualizado, e duas abas abertas ao mesmo tempo poderiam gravar dois acertos diferentes. Há ainda uma janela entre abrir a tela de quitação e confirmar, em que o número pode ter mudado.

## Decisão

O acerto do mês aberto é sempre calculado na hora, a partir das transações. Só a quitação grava uma linha, e o banco impede duas quitações do mesmo mês. Ao confirmar, o servidor recalcula tudo dentro de uma transação e compara com o valor que a pessoa estava vendo; se divergirem, recusa a gravação e pede que a tela seja revista. No rateio, a primeira pessoa arredonda e a segunda fecha por diferença, por posição e não por renda, para que o centavo sobrante nunca dependa do dado.

## Consequências

- Ninguém quita um valor desatualizado sem perceber.
- A corrida entre duas abas converge para uma quitação só, sem trava na aplicação.
- O custo é recalcular a cada leitura, aceitável no volume de uma casa.
