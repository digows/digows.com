---
title: "You can't beat the agents"
seoTitle: "You can't beat the agents"
description: "I asked an agent to bring a 1992 DOS game to my Mac. What it did better than me, and where I still mattered."
permalink: "2026/12/31/you-cant-beat-the-agents"
publishedAt: "2026-12-31T12:00:00.000Z"
reviewedAt: "2026-12-29"
language: "en"
categories: ["AI agents", "Software engineering"]
tags: ["coding agents", "Claude", "MS-DOS", "retro games"]
draft: false
translationKey: "2026/12/31/you-cant-beat-the-agents"
featuredImage: "/media/posts/cosmo/shared/sound-card-on-wooden-desk.webp"
legacy: false
editorial:
  quickSummary: "An agent brought the DOS game of my childhood to the Mac and fixed bugs that had been there since 1992. At reading old code and finding the cause of a bug, you can't beat it. My part was wanting the game back, actually playing it and saying what wasn't good yet."
  keyTakeaways:
    - "The game was running on my Mac two hours after I asked, on top of Scott Smitelli's reconstruction of the code."
    - "Modern computers crash on mistakes that DOS let slide."
    - "The agent said it was done; playing showed what was missing."
    - "A new level ran in 15 minutes, but it wasn't an episode worth playing."
  strongestCounterargument: "The agent didn't do this alone or from scratch. Without the existing reconstruction of the code, which is very close to the original, the result could have been quite different. This is one case, with one small game."
  appliesWhen:
    - "There is code, even old code, for the agent to read and test."
    - "You can tell whether it works by using the program."
  doesNotApplyWhen:
    - "What's missing is deciding what is fun, beautiful or good."
    - "Nobody will use the result before calling it done."
  discussionPrompt:
    key: "cosmo.v1"
    text: "Which old program would you ask an agent to bring back?"
  glossary:
    - term: "Port"
      definition: "Adapting a program to run on a system it wasn't made for."
    - term: "Patch"
      definition: "A file that holds one change to the code, separate from the original."
  relatedTranslationKeys:
    - "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
    - "2026/08/04/the-next-generation-of-software-engineering-wont-happen-inside-a-chat"
    - "2026/05/20/the-high-individual-contributor-in-the-age-of-ai-agents"
  copyReviewed: true
---

<img src="/media/posts/cosmo/shared/sound-card-on-wooden-desk.webp" alt="An old green PC sound card on a scratched wooden desk, next to an open computer case and a few loose screws." width="1344" height="756" loading="eager" fetchpriority="high" />

When I was 5, I used to play *Cosmo's Cosmic Adventure*, an MS-DOS game from 1992.

One night in July, on the eve of my birthday, I asked Claude to make it run on my Mac. It was 2:19 a.m. By 4:16 the game was running. No sound yet, and jumping was broken, but it was Cosmo, walking across my screen.

I got emotional. And a little scared.

## It found bugs from 1992

The agent didn't start from zero. A programmer named Scott Smitelli had already reconstructed the game's code, a huge piece of work. What was missing was making it run on a computer from today.

Along the way, bugs turned up that had been there since 1992. The game tried to play a sound before loading the sounds. It also wrote to a piece of memory that should have been read-only. DOS let it slide. A modern computer kills the game on the spot.

The agent found the cause, fixed it and kept each change in its own file, with a note on what it was and why it changed. There are nine of them. I wouldn't have had the patience to do it that well.

## The music I had never heard

When the sound came in, something felt odd: I didn't know that music.

The agent explained. The soundtrack needed a sound card, and most home PCs didn't have one. Mine, it seems, didn't either. I heard the music from my childhood game for the first time more than thirty years later.

## Where I still came in

Testing.

The agent would say it was ready, and I would go and play. Jumping didn't work together with the arrow keys. The first version to download didn't open on Mac or Windows. The second one didn't open on my Mac either. It fixed everything, but someone had to try to play to find out.

Then I went looking for the limit: I asked for a new episode, one that never existed, with the same idea and the same look as the game.

In 15 minutes there was a level running, with ground, stairs, platforms and things to collect. It worked, but it wasn't an episode. It was a demo. The agent itself admitted the main part was missing: designing levels worth playing.

That part is still open in the project.

## So, can you beat them?

At reading old code, finding the cause of a bug and fixing it without getting tired, no. I don't try anymore.

What was left for me was wanting the game back, really playing it and saying "this isn't good yet".

That limit is from July. I don't know if it's still in the same place.

The game is at [github.com/digows/cosmo](https://github.com/digows/cosmo), with the first episode included, for Mac, Windows and Linux.

What's missing now is a web version. It's the trend of the moment: people are already running CS and GTA right in the browser. Cosmo's code is open. Who's going to make its web version? :)
