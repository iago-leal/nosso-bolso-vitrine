# 08. Todo banco diz o que é, e o desconhecido não se apaga

- **Status:** aceita
- **Data:** 2026-09

## Contexto

O projeto tem três bancos com o mesmo esquema: o de trabalho, o de teste e o de produção. Comandos de limpar tabelas, popular dados de exemplo e migrar são seguros num e desastrosos em outro. O endereço de conexão não distingue os três, porque um túnel pode fazer o banco de produção aparecer como se fosse local.

## Decisão

Cada banco carrega no próprio banco uma marca de ambiente, e uma única função pura decide, para cada operação, se ela pode seguir diante daquela marca. As guardas são fechadas por padrão: banco sem marca é tratado como desconhecido, e desconhecido nunca é destrutível. Operações de risco exigem confirmação explícita do destino, e a migração de produção exige uma cópia de segurança recente. A função tem cobertura total no núcleo.

## Consequências

- Existia a mesma regra em três versões divergentes; agora há uma tabela só.
- Nenhum comando troca uma marca existente, e o dado real da casa nunca é alvo de um teste ou de uma demonstração.
- O custo é um passo a mais, de confirmação, em operações raras.
