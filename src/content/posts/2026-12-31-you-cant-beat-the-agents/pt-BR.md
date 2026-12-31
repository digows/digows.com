---
title: "Não tem como vencer os agentes"
seoTitle: "Não tem como vencer os agentes"
description: "Pedi a um agente para trazer um jogo de DOS de 1992 para o meu Mac. O que ele fez melhor do que eu, e onde eu ainda entrei."
permalink: "2026/12/31/nao-tem-como-vencer-os-agentes"
publishedAt: "2026-12-31T12:00:00.000Z"
reviewedAt: "2026-12-29"
language: "pt-BR"
categories: ["Agentes de IA", "Engenharia de Software"]
tags: ["agentes de código", "Claude", "MS-DOS", "jogos antigos"]
draft: false
translationKey: "2026/12/31/you-cant-beat-the-agents"
translationOf: "2026/12/31/you-cant-beat-the-agents"
featuredImage: "/media/posts/cosmo/shared/sound-card-on-wooden-desk.webp"
legacy: false
editorial:
  quickSummary: "Um agente trouxe para o Mac o jogo de DOS da minha infância e corrigiu erros que estavam lá desde 1992. Em ler código antigo e achar a causa de um erro, não dá para vencer. O meu papel foi querer o jogo, jogar de verdade e dizer o que ainda não estava bom."
  keyTakeaways:
    - "O jogo já rodava no Mac duas horas depois do pedido, em cima da reconstrução do código feita por Scott Smitelli."
    - "Computadores de hoje derrubam o jogo por erros que o DOS deixava passar."
    - "O agente dizia que estava pronto; jogar mostrava o que faltava."
    - "Uma fase nova rodou em 15 minutos, mas não era um episódio que valesse a pena jogar."
  strongestCounterargument: "O agente não fez isso sozinho nem do zero. Sem a reconstrução do código, que já existia e era muito fiel ao original, o resultado poderia ser bem diferente. É um caso só, com um jogo pequeno."
  appliesWhen:
    - "Existe código, mesmo antigo, para o agente ler e testar."
    - "Dá para saber se funcionou usando o programa."
  doesNotApplyWhen:
    - "O que falta é decidir o que é divertido, bonito ou bom."
    - "Ninguém vai usar o resultado antes de dizer que está pronto."
  discussionPrompt:
    key: "cosmo.v1"
    text: "Que programa antigo você pediria para um agente trazer de volta?"
  glossary:
    - term: "Porte"
      definition: "Adaptar um programa para rodar num sistema diferente daquele para o qual foi feito."
    - term: "Patch"
      definition: "Arquivo que guarda uma mudança no código, separada do original."
  relatedTranslationKeys:
    - "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
    - "2026/08/04/the-next-generation-of-software-engineering-wont-happen-inside-a-chat"
    - "2026/05/20/the-high-individual-contributor-in-the-age-of-ai-agents"
  copyReviewed: true
---

<img src="/media/posts/cosmo/shared/sound-card-on-wooden-desk.webp" alt="Placa de som antiga de PC, verde, sobre uma mesa de madeira riscada, ao lado de um gabinete aberto e de alguns parafusos soltos." width="1344" height="756" loading="eager" fetchpriority="high" />

Quando eu tinha 5 anos, jogava *Cosmo's Cosmic Adventure*, um jogo de MS-DOS de 1992.

Numa madrugada de julho, véspera do meu aniversário, pedi para o Claude fazer ele abrir no meu Mac. Eram 2h19. Às 4h16 o jogo já rodava. Ainda sem som e com o pulo quebrado, mas era o Cosmo, andando na minha tela.

Fiquei emocionado. E um pouco assustado.

## Ele achou erro de 1992

O agente não partiu do zero. Um programador chamado Scott Smitelli já tinha reconstruído o código do jogo, um trabalho enorme. Faltava fazer aquilo funcionar num computador de hoje.

No caminho, apareceram erros que estavam lá desde 1992. O jogo tentava tocar um som antes de carregar os sons. Também escrevia num pedaço da memória que deveria ser só de leitura. O DOS deixava passar. Um computador moderno derruba o jogo na hora.

O agente achou a causa, corrigiu e guardou cada mudança num arquivo separado, com a explicação do que era e por que mudou. São nove. Eu não teria paciência para fazer isso tão bem.

## A música que eu nunca tinha ouvido

Quando o som entrou, estranhei: eu não conhecia aquela música.

O agente explicou. A trilha precisava de uma placa de som, e a maioria dos PCs de casa não tinha. O meu, pelo jeito, também não. Ouvi a música do jogo da minha infância pela primeira vez mais de trinta anos depois.

## Onde eu ainda entrei

Testando.

O agente dizia que estava pronto, e eu ia jogar. O pulo não funcionava junto com as setas. A primeira versão para baixar não abriu no Mac nem no Windows. A segunda também não abriu no meu Mac. Ele corrigiu tudo, mas alguém precisou tentar jogar para descobrir.

Depois fui procurar o limite: pedi um episódio novo, que nunca existiu, com a mesma ideia e o mesmo visual do jogo.

Em 15 minutos tinha uma fase rodando, com chão, escada, plataformas e itens para pegar. Funcionava, mas não era um episódio. Era uma demonstração. O próprio agente reconheceu que faltava o principal: desenhar fases que valham a pena jogar.

Ficou em aberto no projeto.

## Então, dá para vencer?

Em ler código antigo, achar a causa de um erro e corrigir sem cansar, não. Eu não tento mais.

O que sobrou para mim foi querer o jogo de volta, jogar de verdade e dizer "isso ainda não está bom".

Aquele limite é de julho. Não sei se ainda está no mesmo lugar.

O jogo está em [github.com/digows/cosmo](https://github.com/digows/cosmo), com o primeiro episódio incluído, para Mac, Windows e Linux.

Agora falta a versão web. É a modinha da vez: já tem gente rodando CS e GTA direto no navegador. O código do Cosmo está aberto. Quem faz a versão web dele? :)
