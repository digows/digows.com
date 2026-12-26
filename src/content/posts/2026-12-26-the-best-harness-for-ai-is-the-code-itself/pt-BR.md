---
title: "O melhor harness para a IA é o próprio código"
seoTitle: "O melhor harness para a IA é o próprio código"
description: "Texto é pedido. Teste não. Como uso código para cobrar as regras de engenharia do projeto."
permalink: "2026/12/26/o-melhor-harness-para-a-ia-e-o-proprio-codigo"
publishedAt: "2026-12-26T22:00:00.000Z"
reviewedAt: "2026-12-26"
language: "pt-BR"
categories: ["Engenharia de Software", "Agentes de IA"]
tags: ["agentes de código", "harness", "testes de arquitetura", "arquitetura de software"]
draft: false
translationKey: "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
translationOf: "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
featuredImage: "/media/posts/executable-architecture/shared/bridle-on-stable-wall.webp"
legacy: false
editorial:
  quickSummary: "Uma regra escrita num arquivo é só um pedido: a IA pode ler e esquecer. Um teste que falha não depende disso. Como ficou barato escrever código e testes, vale ter um programa só para cobrar as regras do projeto."
  keyTakeaways:
    - "Texto é pedido; teste ou passa, ou não passa."
    - "Escrever código para vigiar as regras do projeto ficou rápido e barato."
    - "Em código antigo, guarde os erros atuais numa lista e não deixe entrar erro novo."
    - "O harness não sabe se a ideia é boa. Essa parte continua sendo nossa."
  strongestCounterargument: "Nem toda regra vira teste, e o teste também precisa de cuidado. Num projeto pequeno, com uma pessoa revisando com atenção, um documento curto pode bastar."
  appliesWhen:
    - "A IA ou várias pessoas mexem no mesmo código todos os dias."
    - "Você já corrigiu a mesma coisa mais de uma vez."
    - "Dá para saber se a regra foi quebrada só olhando o código."
  doesNotApplyWhen:
    - "A regra depende de contexto ou de gosto."
    - "O projeto é um teste rápido e ainda está mudando muito."
  discussionPrompt:
    key: "executable-architecture.v1"
    text: "Qual \"nunca\" do seu AGENTS.md já poderia ser um teste?"
  glossary:
    - term: "Harness"
      definition: "Tudo o que você põe em volta da IA para ela não sair do caminho."
    - term: "Harness arquitetural"
      definition: "Código que existe só para cobrar as regras de engenharia do projeto."
    - term: "AGENTS.md"
      definition: "Arquivo com instruções do projeto para agentes de IA."
  relatedTranslationKeys:
    - "2026/08/04/the-next-generation-of-software-engineering-wont-happen-inside-a-chat"
    - "2026/07/15/i-spent-hours-specifying-a-feature-with-agents-and-changed-the-requirement"
    - "2025/09/02/the-ifless-principle-designing-apis-without-hidden-decisions"
  copyReviewed: true
---

<img src="/media/posts/executable-architecture/shared/bridle-on-stable-wall.webp" alt="Rédea e cabeçada de couro gastas, penduradas num prego enferrujado na parede de tábuas de um estábulo." width="1344" height="756" loading="eager" fetchpriority="high" />

"Você não tá lendo o AGENTS.md."

Escrevi isso para um agente em agosto, já sem paciência. A regra estava lá, escrita. Ele fez do jeito dele mesmo assim.

Dá vontade de escrever mais uma regra no arquivo. Só que o problema é outro: texto é pedido. A IA pode ler, esquecer ou entender errado.

Código não pede. Ou passa, ou não passa.

Por isso, para mim, não existe harness melhor que o próprio código para domar o que uma IA pode fazer numa base de código.

## Harness é rédea

Harness é tudo o que você põe em volta da IA para ela não sair do caminho. Muita gente tenta fazer isso só com prompt e arquivo de instrução. Ajuda, mas depende da boa vontade do modelo.

Um teste que falha não depende. A IA recebe o erro, vê onde errou, corrige e tenta de novo. E você não precisou repetir nada.

## Ficou barato fazer isso

Antes, escrever um programa só para vigiar as regras do projeto era luxo. Dava trabalho e quase sempre ficava para depois.

Agora a própria IA escreve código e testes, rápido e barato. Então por que não usar isso a nosso favor?

É o que eu chamo de **harness arquitetural**: código que existe só para cobrar as regras de engenharia do projeto. Ele não entrega nada para o usuário. Ele olha o resto do código e diz: "isso aqui não pode".

## Um caso real

O Keuron, produto que estou construindo, nasceu na saúde, mas a base precisa servir para outros ramos. A regra é simples: *a base não pode conhecer nada de saúde*.

Num documento, todo mundo concorda com ela. Quando virou teste, apareceram **835 pontos** fora da regra. Um deles era um arquivo de busca de exame clínico, bem no meio do código que deveria servir para qualquer negócio.

Não dava para parar tudo e corrigir. Então guardamos esses 835 numa lista e combinamos com o teste: erro novo não entra, e erro corrigido sai da lista.

Em menos de três dias, a lista zerou. Uma parte saiu porque a própria regra estava exagerada, e nós a ajustamos. O resto foi código corrigido, com o teste cobrando a cada passo. Eu não precisei ficar lembrando ninguém.

## O que ele não faz

O harness não sabe se a ideia é boa. A IA pode passar em todas as regras e ainda assim criar algo que ninguém precisava. Essa parte continua sendo nossa.

E ele também erra. Vale quebrar a regra de propósito, de vez em quando, para ver se o teste reclama mesmo.

## Comece por uma regra

Abra o seu `AGENTS.md` e procure uma frase com "nunca" ou "sempre". Peça para a IA escrever um teste que falha quando alguém desrespeitar essa frase.

Pronto. A regra deixou de ser um pedido :)
