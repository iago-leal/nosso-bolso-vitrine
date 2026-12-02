# 05. O regime de divisão vale a partir de um mês

- **Status:** aceita
- **Data:** 2026-10

## Contexto

A forma de dividir as despesas muda na vida de uma casa: metade para cada um, proporcional à renda, percentual combinado, ou um período em que tudo é da casa. Mudar a regra não pode reescrever o acerto de meses já quitados.

## Decisão

Cada troca é uma linha nova, com o mês a partir do qual vale; a tabela só recebe inserções. Para um mês, vale a linha mais recente entre as que começam até ele. Sem nenhuma linha, vale metade para cada um. O regime «tudo junto» não tem acerto. A regra de quando um lançamento retroativo pesa no acerto do mês corrente é uma função pura, coberta pelos testes do núcleo.

## Consequências

- O histórico de regimes é auditável, e uma troca agendada para o futuro convive com as anteriores.
- Um lançamento antigo importado depois continua coberto pelo regime da sua época.
- A regra tem casos de borda (por exemplo, um mês «tudo junto» no meio do caminho) que ficaram escritos e testados, em vez de resolvidos na tela.
