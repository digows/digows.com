---
title: "你赢不了智能体"
seoTitle: "你赢不了智能体"
description: "我让一个智能体把 1992 年的 DOS 游戏搬到我的 Mac 上。它哪里比我强，我又在哪里还有用。"
permalink: "2026/12/31/ni-ying-bu-liao-zhinengti"
publishedAt: "2026-12-31T12:00:00.000Z"
reviewedAt: "2026-12-29"
language: "zh-Hans"
categories: ["AI 智能体", "软件工程"]
tags: ["编程智能体", "Claude", "MS-DOS", "老游戏"]
draft: false
translationKey: "2026/12/31/you-cant-beat-the-agents"
translationOf: "2026/12/31/you-cant-beat-the-agents"
featuredImage: "/media/posts/cosmo/shared/sound-card-on-wooden-desk.webp"
legacy: false
editorial:
  quickSummary: "一个智能体把我童年的 DOS 游戏搬到了 Mac 上，还修好了从 1992 年就存在的错误。读老代码、找错误的原因，你赢不了它。我做的是想把这个游戏找回来，真的去玩，然后说出哪里还不够好。"
  keyTakeaways:
    - "提出要求两个小时后，游戏就在我的 Mac 上跑起来了，基础是 Scott Smitelli 重建的代码。"
    - "DOS 放过的错误，会让现在的电脑直接关掉游戏。"
    - "智能体说做好了，真正去玩才知道还缺什么。"
    - "新关卡 15 分钟就能运行，但还不是一个值得玩的章节。"
  strongestCounterargument: "这不是智能体独自完成的，也不是从零开始。如果没有早已存在、而且非常接近原版的重建代码，结果可能完全不同。这也只是一个小游戏的个例，不能说明所有老软件都能这样处理。"
  appliesWhen:
    - "有代码可以让智能体阅读和测试，哪怕代码很老。"
    - "只要用一用这个程序，就能知道它有没有做对。"
  doesNotApplyWhen:
    - "剩下的问题是判断什么好玩、什么好看、什么才算好。"
    - "在宣布完成之前，没有人会真正去用这个结果。"
  discussionPrompt:
    key: "cosmo.v1"
    text: "如果可以让智能体复活一个老程序，你会选哪一个？为什么是它？"
  glossary:
    - term: "移植"
      definition: "修改一个程序，让它能在原本不支持的系统上运行。"
    - term: "补丁"
      definition: "单独保存一处代码修改的文件，不直接改动原来的代码。"
  relatedTranslationKeys:
    - "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
    - "2026/08/04/the-next-generation-of-software-engineering-wont-happen-inside-a-chat"
    - "2026/05/20/the-high-individual-contributor-in-the-age-of-ai-agents"
  copyReviewed: true
---

<img src="/media/posts/cosmo/shared/sound-card-on-wooden-desk.webp" alt="一块老式的绿色电脑声卡，放在有划痕的木桌上，旁边是打开的机箱和几颗散落的螺丝。" width="1344" height="756" loading="eager" fetchpriority="high" />

我 5 岁的时候常玩 *Cosmo's Cosmic Adventure*，一款 1992 年的 MS-DOS 游戏。

七月的一个凌晨，正好是我生日的前一天，我让 Claude 想办法让它在我的 Mac 上运行。当时是 2 点 19 分。到 4 点 16 分，游戏已经跑起来了。还没有声音，跳跃也是坏的，但那就是 Cosmo，在我的屏幕上走来走去。

我很激动，也有一点害怕。

## 它找到了 1992 年的错误

智能体不是从零开始的。一位名叫 Scott Smitelli 的程序员早就重建了这个游戏的代码，那是一项巨大的工作。剩下的，是让它在今天的电脑上运行。

过程中冒出了一些从 1992 年就存在的错误。游戏会在声音还没加载的时候就去播放声音，还会往一块本来应该只读的内存里写东西。DOS 对此睁一只眼闭一只眼，现在的电脑则会当场让游戏崩溃。

智能体找到了原因，修好了，还把每一处修改单独存成一个文件，写明改了什么、为什么改。一共九个。换成我，没有耐心做得这么好。

## 我从没听过的音乐

有了声音以后，我觉得奇怪：这段音乐我根本不认识。

智能体给了我解释。游戏的配乐需要声卡，而当时大多数家用电脑都没有。看来我家那台也没有。三十多年以后，我才第一次听到童年那个游戏的音乐。

## 我还能做什么

测试。

智能体说做好了，我就去玩。跳跃不能和方向键一起用。第一个可以下载的版本，在 Mac 和 Windows 上都打不开。第二个版本在我的 Mac 上还是打不开。它把这些都修好了，但总得有人真的去玩，才会发现这些问题。

后来我想看看它的极限在哪里：我让它做一个从来没有存在过的新章节，思路和画面都要和原来的游戏一样。

15 分钟后，一个关卡就能运行了，有地面、台阶、平台，还有可以收集的东西。它能玩，但算不上一个章节，只是一个演示。智能体自己也承认，最重要的部分还没有：设计出值得玩的关卡。

这件事在项目里至今还没有完成。

## 那么，能赢吗？

读老代码，找到错误的原因，然后不知疲倦地修好它，这些赢不了。我已经不去比了。

留给我的，是想把这个游戏找回来，真的去玩，然后说一句：“这样还不够好。”

这个极限是七月时的。我不知道它现在是不是还在原来的地方。

游戏在 [github.com/digows/cosmo](https://github.com/digows/cosmo)，自带第一章，支持 Mac、Windows 和 Linux。

现在还缺一个网页版。这正是眼下的潮流：已经有人直接在浏览器里跑 CS 和 GTA 了。Cosmo 的代码是开放的，谁来做它的网页版？:)
