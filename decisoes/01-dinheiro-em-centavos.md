# 01. Dinheiro é sempre um número inteiro de centavos

- **Status:** aceita
- **Data:** 2026-06

## Contexto

O ponto flutuante, forma comum de guardar decimais no computador, é aproximado: 0,1 + 0,2 resulta em 0,30000000000000004. Num acerto entre duas pessoas, uma diferença de um centavo que ninguém consegue explicar basta para desfazer a confiança no número.

## Decisão

Todo valor monetário viaja como inteiro em centavos, do leitor de arquivo ao banco de dados, e é guardado como inteiro grande no PostgreSQL. A formatação em reais acontece num único módulo, na hora de mostrar. Percentuais de divisão também são inteiros, em pontos-base (10.000 equivalem a 100%). Usar ponto flutuante em valor monetário é tratado como defeito, não como estilo.

## Consequências

- As somas e as comparações são exatas, e os testes comparam igualdade, sem tolerância.
- Dividir exige regra: quando a divisão não é exata, um dos lados fecha por diferença, de modo que o dinheiro sempre feche (veja a decisão 03).
- A margem de segurança do inteiro comum do JavaScript é muito superior a qualquer valor doméstico real.
