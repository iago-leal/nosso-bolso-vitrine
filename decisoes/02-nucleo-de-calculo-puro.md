# 02. O cálculo não sabe que existe banco, tela ou relógio

- **Status:** aceita
- **Data:** 2026-06

## Contexto

Regras como rateio, competência de fatura, deduplicação e acerto são o coração do produto, e é nelas que um erro custa dinheiro. Se cada uma misturasse consulta a banco, leitura da hora e formato de tela, testá-las exigiria montar tudo isso, e os testes ficariam lentos e raros.

## Decisão

As regras vivem em módulos de TypeScript puros: recebem dados, devolvem dados, e a data corrente entra por parâmetro. Quem lê o banco ou monta a tela são camadas separadas, finas, que apenas chamam o núcleo. O executor de testes exige 100% de cobertura de declarações, ramos, funções e linhas nesse núcleo, e falha a suíte se a meta cair.

## Consequências

- A suíte do núcleo roda sem banco e em segundos.
- Um teste de «mês corrente» é determinístico, porque o relógio é um valor.
- Trocar de framework web ou de biblioteca de banco não toca uma linha de regra de negócio.
- A meta de 100% só vale para o núcleo: o custo de exigi-la em tudo não compensaria.
