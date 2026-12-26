---
title: "约束 AI 最好的 harness，就是代码本身"
seoTitle: "约束 AI 最好的 harness，就是代码本身"
description: "文字只是请求，测试不是。我如何用代码来守住项目的工程规则。"
permalink: "2026/12/26/yueshu-ai-zuihao-de-harness-jiushi-daima-benshen"
publishedAt: "2026-12-26T22:00:00.000Z"
reviewedAt: "2026-12-26"
language: "zh-Hans"
categories: ["软件工程", "AI 智能体"]
tags: ["编程智能体", "harness", "架构测试", "软件架构"]
draft: false
translationKey: "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
translationOf: "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
featuredImage: "/media/posts/executable-architecture/shared/bridle-on-stable-wall.webp"
legacy: false
editorial:
  quickSummary: "写在文件里的规则只是一个请求，AI 读过也可能忘掉。失败的测试不靠它的自觉。现在写代码、写测试都很便宜，值得专门写一个程序来守住项目的规则，让 AI 自己看到错误并改正。"
  keyTakeaways:
    - "文字只是请求；测试要么通过，要么不通过。"
    - "写代码来看住项目规则，现在又快又便宜。"
    - "对已有的代码，把现有的错误放进清单，不让新的错误进来。"
    - "harness 不知道想法好不好，这部分仍然要靠我们自己。"
  strongestCounterargument: "不是每条规则都能变成测试，测试本身也需要维护。如果项目很小，又有一个人认真审查代码，一份简短的文档可能就够了，不一定要专门写程序。"
  appliesWhen:
    - "AI 或者好几个人每天都在改同一份代码。"
    - "同一个问题你已经纠正过不止一次。"
    - "只看代码就能知道规则有没有被违反。"
  doesNotApplyWhen:
    - "规则取决于具体情况或个人喜好，没有标准答案。"
    - "项目只是一次快速试验，而且还在频繁变化。"
  discussionPrompt:
    key: "executable-architecture.v1"
    text: "你的 AGENTS.md 里，哪一句“绝不”现在就可以变成测试？为什么它还只是一句话？"
  glossary:
    - term: "harness"
      definition: "放在 AI 周围、让它不跑偏的一切东西，就像马的缰绳。"
    - term: "架构 harness"
      definition: "只为守住项目工程规则而存在的代码。"
    - term: "AGENTS.md"
      definition: "写给 AI 智能体看的项目说明文件。"
  relatedTranslationKeys:
    - "2026/08/04/the-next-generation-of-software-engineering-wont-happen-inside-a-chat"
    - "2026/07/15/i-spent-hours-specifying-a-feature-with-agents-and-changed-the-requirement"
    - "2025/09/02/the-ifless-principle-designing-apis-without-hidden-decisions"
  copyReviewed: true
---

<img src="/media/posts/executable-architecture/shared/bridle-on-stable-wall.webp" alt="一副磨旧的皮革马笼头和缰绳，挂在马厩木板墙上的一颗生锈钉子上。" width="1344" height="756" loading="eager" fetchpriority="high" />

“你根本没在读 AGENTS.md。”

八月的时候，我用葡萄牙语给一个智能体写了这句话，当时已经没什么耐心了。规则明明就写在那里，它还是按自己的想法做了。

这时很容易想再往文件里加一条规则。但问题不在这里：文字只是请求。AI 可能读了，也可能忘了，还可能理解错。

代码不会请求你。要么通过，要么不通过。

所以在我看来，要管住 AI 在代码库里能做的事，没有比代码本身更好的 harness。

## harness 就是缰绳

harness 是你放在 AI 周围、让它不跑偏的一切东西。很多人只靠提示词和说明文件来做这件事。这有帮助，但要看模型愿不愿意配合。

失败的测试不需要它配合。AI 收到错误，看到哪里错了，改好再试一次。你也不用重复说同样的话。

## 现在做这件事很便宜

以前，专门写一个程序来看住项目的规则，是一种奢侈。它费时费力，几乎总是被推到以后。

现在 AI 自己就能写代码、写测试，又快又便宜。那为什么不让它为我们所用呢？

这就是我所说的**架构 harness**：只为守住项目工程规则而存在的代码。它不给用户提供任何功能，只是看着其他代码，然后说：“这里不能这样做。”

## 一个真实的例子

Keuron 是我正在做的一个产品。它从医疗领域起步，但它的基础部分也要能用在其他行业。规则很简单：*基础部分不能知道任何和医疗有关的东西*。

写在文档里，大家都会同意。等它变成测试，一下子找出了 **835 处**不符合规则的地方。其中一处是搜索临床检查的文件，就放在本该适用于任何行业的代码中间。

我们不可能停下所有工作去改。于是我们把这 835 处放进一个清单，并和测试约定好：新的错误不能进来，改好的错误要从清单里去掉。

不到三天，清单就清空了。其中一部分是因为规则本身太严，我们做了调整。其余的都是改好的代码，每一步都有测试盯着。我不用一直提醒谁。

## 它做不到的事

harness 不知道一个想法好不好。AI 可以通过所有规则，却仍然做出一个没人需要的东西。这部分还是要靠我们自己。

它也会出错。不妨时不时故意违反一下规则，看看测试是不是真的会报错。

## 从一条规则开始

打开你的 `AGENTS.md`，找一句带有“绝不”或“始终”的话。让 AI 写一个测试，只要有人违反这句话，测试就会失败。

好了，这条规则不再只是一个请求 :)
