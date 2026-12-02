# 06. O assistente não tem ação a tomar

- **Status:** aceita
- **Data:** 2026-09

## Contexto

Um assistente de IA que lê dados financeiros pode ser induzido por texto malicioso: a descrição de uma transação, ou o conteúdo de uma imagem, pode conter uma frase que pareça uma ordem. Pedir ao modelo que resista a isso é um pedido, não um controle de acesso.

## Decisão

A defesa é estrutural: o assistente não tem ação disponível. Nenhuma ferramenta escreve; as de shell, arquivo e rede são negadas; as operações de consulta formam um conjunto fechado e não devolvem dado de pagamento nem e-mail. Ele roda num serviço isolado, sem privilégios e com disco só de leitura, e acessa o banco por um papel que só consegue ler. Para categorizar, ele registra uma proposta, e a pessoa a aprova num quadro; quem grava é a aplicação, ao receber a aprovação. Os totais chegam prontos e formatados, e o assistente os cita como vieram. As instruções ao modelo existem e são versionadas, mas nenhum teste de segurança depende de o modelo obedecê-las.

## Consequências

- Mesmo que o modelo seja enganado, não há ação para executar além de propor.
- A conversa não é gravada: o serviço guarda apenas o nome das operações, o desfecho e a duração.
- O custo é um assistente menos autônomo, escolha deliberada para dado financeiro.
