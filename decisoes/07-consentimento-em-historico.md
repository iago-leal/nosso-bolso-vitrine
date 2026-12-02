# 07. O consentimento é um histórico, não um interruptor

- **Status:** aceita
- **Data:** 2026-09

## Contexto

O assistente envia dados a um provedor externo de IA, e por isso só fala depois de as duas pessoas da casa o autorizarem. A pergunta que o registro precisa responder não é «pode?», e sim «quem consentiu, e quando?». Um campo verdadeiro ou falso que se sobrescreve perde essa resposta.

## Decisão

O consentimento é uma tabela de histórico: uma linha por decisão, concedida ou retirada, e o estado vigente de cada pessoa é o da linha mais recente. Quem não tem registro não consentiu. O banco recusa alteração e exclusão dessas linhas, por gatilho próprio, e não a aplicação. Só uma rota grava, ela toma a pessoa da identidade da requisição e ignora qualquer pessoa informada no corpo, e um teste percorre os módulos para conferir que nenhum outro código escreve na tabela.

## Consequências

- Ninguém consente ou retira o consentimento pela outra pessoa.
- Há prova datada do que foi autorizado, inclusive de uma retirada no meio do caminho.
- Apagar uma pessoa não apaga o registro de que ela consentiu.
