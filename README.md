# Nosso Bolso

**Fechar o mês das finanças de uma casa com duas pessoas, e saber, sem refazer a conta, quanto um deve ao outro.** O Nosso Bolso importa extratos e faturas, separa o que é pessoal do que é conjunto, e mostra o acerto do mês com a base do cálculo à vista. Um assistente de IA ajuda a categorizar, mas só propõe: quem decide é a pessoa.

> Vitrine do projeto. O código é privado e todos os direitos são reservados ao autor; veja o
> [aviso de direitos](AVISO-DE-DIREITOS.md). Todo exemplo e todo número de exemplo deste texto são inventados.

## O problema

Duas pessoas que dividem despesas costumam fechar o mês numa planilha. Cada uma exporta o extrato do seu banco, alguém marca à mão o que é de um, o que é do outro e o que é da casa, e a conta final só vale enquanto ninguém erra uma linha. O pior erro é o silencioso: uma compra contada duas vezes, uma parcela de cartão no mês errado, uma cobrança tratada como paga antes de ser paga. O resultado é um número em que ninguém confia e uma conversa desconfortável no fim do mês.

## A solução

O Nosso Bolso faz esse fechamento num lugar só, pensado para o celular, onde as duas pessoas passam a maior parte do tempo.

- **Importação de extrato e fatura** em formatos comuns de banco (OFX e CSV), com lançamento à mão para o que não passa pelo extrato, e leitura automática das contas bancárias por Open Finance (a sincronização que o próprio banco autoriza), com a data a partir da qual ela substitui o arquivo.
- **Três naturezas para cada lançamento:** compartilhado, pessoal ou transferência. A transferência entre as duas pessoas não vira despesa.
- **Competência por fatura.** A compra no cartão pertence ao mês do vencimento da fatura, e a tela explica por que ela caiu naquele mês.
- **O acerto se explica sozinho.** Todo valor remete às transações que o compõem, e a regra de divisão fica visível. Ao quitar, o histórico guarda o que foi pago.
- **Regime de divisão por mês:** metade para cada um, proporcional à renda, percentual combinado ou «tudo junto», sem divisão nem acerto, com troca a partir de um mês escolhido.
- **Contas a pagar e a receber**, com baixa e comprovante. A cobrança só pesa no mês quando recebe baixa, e a baixa da fatura do cartão não conta a despesa de novo.
- **Categorias com regras automáticas**, aplicadas sem nunca desfazer uma escolha manual.
- **Assistente de IA**, liberado só depois do consentimento das duas pessoas (veja «Como o assistente trata os dados»).
- **Tema claro e escuro**, e uma interface em português claro, em que toda mensagem de erro diz o que houve e o que fazer.

## Telas

As imagens estão **em preparação**: serão geradas depois, com uma casa fictícia, nomes e valores inventados. A lista, com o que cada tela mostrará, está em [`imagens/PENDENTE.md`](imagens/PENDENTE.md).

| Tela | O que vai mostrar | Situação |
|------|-------------------|----------|
| Visão conjunta | O mês da casa, o total compartilhado e a situação do acerto | em preparação |
| Acerto | Quem deve a quem, com a base do cálculo e a quitação | em preparação |
| Importação | O relatório de um extrato: o que entrou e o que foi reconhecido como repetido | em preparação |
| Assistente | Uma conversa e o quadro de aprovação das categorias propostas | em preparação |
| Celular | A visão conjunta na largura de um telefone, nos dois temas | em preparação |

## Como o assistente trata os dados

O assistente usa o Claude, da Anthropic, pelo Claude Agent SDK, de modo que o texto das perguntas e os dados que as operações devolvem são processados por esse provedor. Por isso:

- **Consentimento de cada pessoa, na própria conta.** Sem os dois consentimentos, o assistente não responde. Cada consentimento e cada retirada ficam registrados, com data, num histórico que o banco recusa alterar.
- **Só leitura.** O assistente enxerga o dado por um conjunto fechado de operações de consulta, que não devolvem chave de pagamento nem e-mail, e por um papel de banco que só consegue ler. Ele não acessa arquivos, rede nem comandos.
- **Revisão humana.** Ao categorizar, ele registra uma proposta. Nada é gravado até que a pessoa aprove, item a item, num quadro de aprovação.
- **Valores vêm prontos.** Os totais e a formatação do dinheiro são calculados pela aplicação, e o assistente os cita como vieram, sem somar por conta própria.
- **Conversa sem arquivo.** O conteúdo das conversas não é gravado: ela vive na página aberta e some ao fechá-la.

## Como foi feito

```mermaid
flowchart LR
  U[Navegador<br/>celular ou computador] --> P[Porteiro<br/>confere a identidade de cada requisição]
  P --> A[Aplicação web<br/>Next.js e TypeScript]
  A --> N[Núcleo de cálculo puro<br/>acerto, rateio, competência, deduplicação]
  A --> R[Repositórios<br/>uma função por operação]
  R --> B[(PostgreSQL<br/>valores em centavos)]
  A --> S[Serviço do assistente<br/>isolado, banco só leitura]
```

- **TypeScript** de ponta a ponta, com Next.js e PostgreSQL. Cerca de 125 mil linhas de TypeScript, das quais cerca de 55 mil de produção e 69 mil de testes e suas fixtures.
- **Mais de 3.200 casos de teste de unidade e de integração** declarados, e mais de 300 percursos de navegador (Playwright), no computador e na largura de um celular.
- **Cobertura de 100% exigida no núcleo de cálculo**, conferida pelo próprio executor de testes: a suíte falha se cair abaixo.
- **22 migrações de banco**, numeradas, só para a frente, cada uma numa transação.
- **Desenvolvimento guiado pela especificação:** requisitos numerados, decisões e cenários de teste escritos antes do código, em nove funcionalidades entregues em sequência.

## Decisões de arquitetura

O raciocínio por trás do produto, reescrito para leitura de fora (seleção):

| Nº | Decisão |
|----|---------|
| 01 | [Dinheiro é sempre um número inteiro de centavos](decisoes/01-dinheiro-em-centavos.md) |
| 02 | [O cálculo não sabe que existe banco, tela ou relógio](decisoes/02-nucleo-de-calculo-puro.md) |
| 03 | [O acerto em aberto nunca é gravado, e a quitação recalcula](decisoes/03-acerto-recalculado-na-quitacao.md) |
| 04 | [Repetido é repetido pela chave exata, nunca por semelhança](decisoes/04-deduplicacao-exata.md) |
| 05 | [O regime de divisão vale a partir de um mês](decisoes/05-regime-de-divisao-por-mes.md) |
| 06 | [O assistente não tem ação a tomar](decisoes/06-assistente-sem-acao.md) |
| 07 | [O consentimento é um histórico, não um interruptor](decisoes/07-consentimento-em-historico.md) |
| 08 | [Todo banco diz o que é, e o desconhecido não se apaga](decisoes/08-banco-com-marca-de-ambiente.md) |

## Autor

Iago Leal, médico. Para conversar sobre o projeto, uso, parceria ou acesso ao código, abra uma *issue* neste repositório.

Copyright © 2026 Iago Leal. Todos os direitos reservados.
