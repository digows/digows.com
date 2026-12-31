---
title: "On ne peut pas battre les agents"
seoTitle: "On ne peut pas battre les agents"
description: "J'ai demandé à un agent de faire tourner sur mon Mac un jeu DOS de 1992. Ce qu'il a mieux fait que moi, et là où j'ai encore servi."
permalink: "2026/12/31/on-ne-peut-pas-battre-les-agents"
publishedAt: "2026-12-31T12:00:00.000Z"
reviewedAt: "2026-12-29"
language: "fr"
categories: ["Agents IA", "Ingénierie logicielle"]
tags: ["agents de code", "Claude", "MS-DOS", "jeux rétro"]
draft: false
translationKey: "2026/12/31/you-cant-beat-the-agents"
translationOf: "2026/12/31/you-cant-beat-the-agents"
featuredImage: "/media/posts/cosmo/shared/sound-card-on-wooden-desk.webp"
legacy: false
editorial:
  quickSummary: "Un agent a fait tourner sur mon Mac le jeu DOS de mon enfance et corrigé des erreurs qui étaient là depuis 1992. Pour lire du vieux code et trouver la cause d'une erreur, on ne peut pas le battre. Mon rôle : vouloir retrouver ce jeu, y jouer pour de vrai et dire ce qui n'allait pas encore."
  keyTakeaways:
    - "Le jeu tournait sur mon Mac deux heures après ma demande, à partir du code reconstitué par Scott Smitelli."
    - "Les ordinateurs actuels plantent sur des erreurs que DOS laissait passer."
    - "L'agent disait que c'était prêt ; jouer montrait ce qui manquait."
    - "Un nouveau niveau a tourné en 15 minutes, mais ce n'était pas un épisode qui donne envie de jouer."
  strongestCounterargument: "L'agent ne l'a pas fait seul, ni en partant de rien. Sans la reconstitution du code, qui existait déjà et reste très fidèle à l'original, le résultat aurait pu être bien différent. C'est un seul cas, avec un petit jeu."
  appliesWhen:
    - "Il existe du code, même ancien, que l'agent peut lire et tester."
    - "On peut savoir si ça marche en utilisant le programme."
  doesNotApplyWhen:
    - "Il reste à décider ce qui est amusant, beau ou bon."
    - "Personne n'utilisera le résultat avant de le déclarer prêt."
  discussionPrompt:
    key: "cosmo.v1"
    text: "Quel vieux programme demanderiez-vous à un agent de faire revivre ?"
  glossary:
    - term: "Portage"
      definition: "Adapter un programme pour qu'il tourne sur un système pour lequel il n'a pas été conçu."
    - term: "Patch"
      definition: "Fichier qui contient une modification du code, séparée de l'original."
  relatedTranslationKeys:
    - "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
    - "2026/08/04/the-next-generation-of-software-engineering-wont-happen-inside-a-chat"
    - "2026/05/20/the-high-individual-contributor-in-the-age-of-ai-agents"
  copyReviewed: true
---

<img src="/media/posts/cosmo/shared/sound-card-on-wooden-desk.webp" alt="Une vieille carte son de PC, verte, posée sur un bureau en bois rayé, à côté d’un boîtier ouvert et de quelques vis." width="1344" height="756" loading="eager" fetchpriority="high" />

Quand j'avais 5 ans, je jouais à *Cosmo's Cosmic Adventure*, un jeu MS-DOS de 1992.

Une nuit de juillet, la veille de mon anniversaire, j'ai demandé à Claude de le faire tourner sur mon Mac. Il était 2 h 19. À 4 h 16, le jeu tournait déjà. Encore sans le son et avec un saut cassé, mais c'était bien Cosmo, qui marchait sur mon écran.

J'étais ému. Et un peu effrayé.

## Il a trouvé des erreurs de 1992

L'agent n'est pas parti de zéro. Un programmeur, Scott Smitelli, avait déjà reconstitué le code du jeu, un travail énorme. Il restait à le faire marcher sur un ordinateur d'aujourd'hui.

En chemin, des erreurs présentes depuis 1992 sont apparues. Le jeu essayait de jouer un son avant d'avoir chargé les sons. Il écrivait aussi dans une zone de la mémoire qui aurait dû être en lecture seule. DOS laissait passer. Un ordinateur moderne fait planter le jeu aussitôt.

L'agent a trouvé la cause, corrigé et rangé chaque modification dans un fichier à part, en expliquant ce que c'était et pourquoi il l'avait changé. Il y en a neuf. Je n'aurais pas eu la patience de le faire aussi bien.

## La musique que je n'avais jamais entendue

Quand le son est arrivé, quelque chose m'a surpris : je ne connaissais pas cette musique.

L'agent m'a expliqué. La bande-son demandait une carte son, et la plupart des PC familiaux n'en avaient pas. Le mien non plus, apparemment. J'ai entendu la musique du jeu de mon enfance pour la première fois plus de trente ans après.

## Là où j'ai encore servi

À tester.

L'agent disait que c'était prêt, et j'allais jouer. Le saut ne marchait pas en même temps que les flèches. La première version à télécharger ne s'ouvrait ni sur Mac ni sur Windows. La deuxième ne s'ouvrait pas non plus sur mon Mac. Il a tout corrigé, mais il a fallu que quelqu'un essaie de jouer pour s'en apercevoir.

Ensuite, j'ai cherché la limite : j'ai demandé un nouvel épisode, qui n'avait jamais existé, avec la même idée et le même aspect que le jeu.

En 15 minutes, un niveau tournait, avec un sol, un escalier, des plateformes et des objets à ramasser. Ça marchait, mais ce n'était pas un épisode. C'était une démonstration. L'agent lui-même a reconnu qu'il manquait l'essentiel : concevoir des niveaux qui donnent envie de jouer.

Cette partie reste ouverte dans le projet.

## Alors, peut-on les battre ?

Pour lire du vieux code, trouver la cause d'une erreur et la corriger sans se fatiguer, non. Moi, je n'essaie plus.

Ce qui m'est resté, c'est vouloir retrouver ce jeu, y jouer pour de vrai et dire : « ce n'est pas encore ça ».

Cette limite date de juillet. Je ne sais pas si elle est toujours au même endroit.

Le jeu est sur [github.com/digows/cosmo](https://github.com/digows/cosmo), avec le premier épisode inclus, pour Mac, Windows et Linux.

Il manque maintenant une version web. C'est la mode du moment : on fait déjà tourner CS et GTA directement dans le navigateur. Le code de Cosmo est ouvert. Qui fera sa version web ? :)
