---
title: "Le meilleur harness pour l'IA, c'est le code lui-même"
seoTitle: "Le meilleur harness pour l'IA, c'est le code lui-même"
description: "Un texte est une demande. Un test, non. Comment j'utilise le code pour faire respecter les règles d'ingénierie du projet."
permalink: "2026/12/26/le-meilleur-harness-pour-l-ia-c-est-le-code-lui-meme"
publishedAt: "2026-12-26T22:00:00.000Z"
reviewedAt: "2026-12-26"
language: "fr"
categories: ["Ingénierie logicielle", "Agents IA"]
tags: ["agents de code", "harness", "tests d'architecture", "architecture logicielle"]
draft: false
translationKey: "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
translationOf: "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
featuredImage: "/media/posts/executable-architecture/shared/bridle-on-stable-wall.webp"
legacy: false
editorial:
  quickSummary: "Une règle écrite dans un fichier n'est qu'une demande : l'IA peut la lire et l'oublier. Un test qui échoue ne dépend pas de ça. Maintenant que le code et les tests coûtent peu à écrire, un programme dédié aux règles du projet vaut le coup."
  keyTakeaways:
    - "Un texte est une demande ; un test passe ou ne passe pas."
    - "Écrire du code pour surveiller les règles du projet est devenu rapide et bon marché."
    - "Dans du code existant, mettez les erreurs actuelles dans une liste et n'en laissez entrer aucune nouvelle."
    - "Le harness ne sait pas si l'idée est bonne. Cette partie reste la nôtre."
  strongestCounterargument: "Toutes les règles ne peuvent pas devenir un test, et les tests aussi demandent du soin. Dans un petit projet, avec une personne qui relit attentivement, un document court peut suffire."
  appliesWhen:
    - "L'IA ou plusieurs personnes modifient le même code tous les jours."
    - "Vous avez déjà corrigé la même chose plus d'une fois."
    - "Il suffit de regarder le code pour savoir si la règle est enfreinte."
  doesNotApplyWhen:
    - "La règle dépend du contexte ou des goûts."
    - "Le projet est un essai rapide qui change encore beaucoup."
  discussionPrompt:
    key: "executable-architecture.v1"
    text: "Quel « jamais » de votre AGENTS.md pourrait déjà être un test ?"
  glossary:
    - term: "Harness"
      definition: "Tout ce que l'on met autour de l'IA pour qu'elle ne sorte pas du chemin."
    - term: "Harness architectural"
      definition: "Du code qui existe uniquement pour faire respecter les règles d'ingénierie du projet."
    - term: "AGENTS.md"
      definition: "Fichier d'instructions du projet pour les agents IA."
  relatedTranslationKeys:
    - "2026/08/04/the-next-generation-of-software-engineering-wont-happen-inside-a-chat"
    - "2026/07/15/i-spent-hours-specifying-a-feature-with-agents-and-changed-the-requirement"
    - "2025/09/02/the-ifless-principle-designing-apis-without-hidden-decisions"
  copyReviewed: true
---

<img src="/media/posts/executable-architecture/shared/bridle-on-stable-wall.webp" alt="Une bride en cuir usée et ses rênes, suspendues à un clou rouillé sur le mur en planches d'une écurie." width="1344" height="756" loading="eager" fetchpriority="high" />

« Tu ne lis pas le AGENTS.md. »

J'ai écrit ça à un agent en août, en portugais et déjà à bout de patience. La règle était là, par écrit. Il a quand même fait à sa façon.

On a envie d'ajouter une règle de plus au fichier. Mais le problème est ailleurs : un texte est une demande. L'IA peut le lire, l'oublier ou mal le comprendre.

Le code ne demande pas. Ça passe ou ça ne passe pas.

C'est pourquoi, pour moi, il n'y a pas de meilleur harness que le code lui-même pour dompter ce qu'une IA peut faire dans une base de code.

## Un harness, ce sont des rênes

Le harness, c'est tout ce que l'on met autour de l'IA pour qu'elle ne sorte pas du chemin. Beaucoup essaient de le faire uniquement avec des prompts et des fichiers d'instructions. Ça aide, mais ça dépend de la bonne volonté du modèle.

Un test qui échoue n'en dépend pas. L'IA reçoit l'erreur, voit où elle s'est trompée, corrige et réessaie. Et vous n'avez rien eu à répéter.

## C'est devenu bon marché

Avant, écrire un programme juste pour surveiller les règles du projet était un luxe. Ça demandait du travail et c'était presque toujours remis à plus tard.

Aujourd'hui, l'IA écrit elle-même du code et des tests, vite et pour pas cher. Alors pourquoi ne pas en profiter ?

C'est ce que j'appelle un **harness architectural** : du code qui existe uniquement pour faire respecter les règles d'ingénierie du projet. Il n'apporte rien directement à l'utilisateur. Il regarde le reste du code et dit : « ça, ici, c'est interdit ».

## Un cas réel

Keuron, un produit que je construis, est né dans la santé, mais sa base doit servir à d'autres secteurs. La règle est simple : *la base ne doit rien savoir de la santé*.

Dans un document, tout le monde est d'accord. Une fois la règle transformée en test, **835 endroits** se sont révélés hors des clous. L'un d'eux était un fichier de recherche d'examens cliniques, en plein milieu du code censé servir à n'importe quelle activité.

Impossible de tout arrêter pour corriger. Nous avons donc mis ces 835 points dans une liste et passé un accord avec le test : aucune nouvelle erreur n'entre, et une erreur corrigée sort de la liste.

En moins de trois jours, la liste était vide. Une partie est sortie parce que la règle elle-même était trop stricte, et nous l'avons ajustée. Le reste, c'était du code corrigé, avec le test pour vérifier chaque étape. Je n'ai pas eu à le rappeler sans cesse à qui que ce soit.

## Ce qu'il ne fait pas

Le harness ne sait pas si l'idée est bonne. L'IA peut respecter toutes les règles et créer quand même quelque chose dont personne n'avait besoin. Cette partie reste la nôtre.

Et il se trompe aussi. De temps en temps, enfreignez la règle exprès, pour voir si le test proteste vraiment.

## Commencez par une règle

Ouvrez votre `AGENTS.md` et cherchez une phrase avec « jamais » ou « toujours ». Demandez à l'IA d'écrire un test qui échoue quand quelqu'un ne la respecte pas.

Voilà. La règle n'est plus une simple demande :)
