---
title: "The best harness for AI is the code itself"
seoTitle: "The best harness for AI is the code itself"
description: "Text is a request. A test is not. How I use code to enforce a project's engineering rules."
permalink: "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
publishedAt: "2026-12-26T22:00:00.000Z"
reviewedAt: "2026-12-26"
language: "en"
categories: ["Software engineering", "AI agents"]
tags: ["coding agents", "harness", "architecture tests", "software architecture"]
draft: false
translationKey: "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
featuredImage: "/media/posts/executable-architecture/shared/bridle-on-stable-wall.webp"
legacy: false
editorial:
  quickSummary: "A rule written in a file is only a request: AI can read it and forget it. A failing test doesn't depend on that. Now that code and tests are cheap to write, it pays to have a program that only enforces the project's rules."
  keyTakeaways:
    - "Text is a request; a test either passes or it doesn't."
    - "Writing code to guard a project's rules is now fast and cheap."
    - "In existing code, put today's errors on a list and let no new ones in."
    - "The harness can't tell whether an idea is good. That part is still ours."
  strongestCounterargument: "Not every rule can become a test, and tests need care too. In a small project with one careful reviewer, a short document may be enough."
  appliesWhen:
    - "AI or several people change the same code every day."
    - "You have corrected the same thing more than once."
    - "You can tell the rule was broken just by looking at the code."
  doesNotApplyWhen:
    - "The rule depends on context or taste."
    - "The project is a quick experiment and still changing a lot."
  discussionPrompt:
    key: "executable-architecture.v1"
    text: "Which \"never\" in your AGENTS.md could already be a test?"
  glossary:
    - term: "Harness"
      definition: "Everything you put around AI to keep it on track."
    - term: "Architectural harness"
      definition: "Code whose only job is to enforce the project's engineering rules."
    - term: "AGENTS.md"
      definition: "A file with project instructions for AI agents."
  relatedTranslationKeys:
    - "2026/08/04/the-next-generation-of-software-engineering-wont-happen-inside-a-chat"
    - "2026/07/15/i-spent-hours-specifying-a-feature-with-agents-and-changed-the-requirement"
    - "2025/09/02/the-ifless-principle-designing-apis-without-hidden-decisions"
  copyReviewed: true
---

<img src="/media/posts/executable-architecture/shared/bridle-on-stable-wall.webp" alt="A worn leather bridle and reins hanging from a rusty nail on the plank wall of a stable." width="1344" height="756" loading="eager" fetchpriority="high" />

"You're not reading AGENTS.md."

I wrote that to an agent in August, in Portuguese and already out of patience. The rule was there, in writing. It did things its own way anyway.

It's tempting to add one more rule to the file. But the problem is something else: text is a request. AI can read it, forget it or get it wrong.

Code doesn't ask. It either passes or it doesn't.

That's why, for me, there is no better harness than the code itself to tame what AI can do in a codebase.

## A harness is a set of reins

A harness is everything you put around AI to keep it on track. Many people try to do that with prompts and instruction files alone. It helps, but it depends on the model's goodwill.

A failing test doesn't. The AI gets the error, sees where it went wrong, fixes it and tries again. And you didn't have to repeat anything.

## Doing this got cheap

Writing a program just to watch over a project's rules used to be a luxury. It took work and was almost always left for later.

Now AI itself writes code and tests, fast and cheap. So why not use that in our favor?

That's what I call an **architectural harness**: code that exists only to enforce the project's engineering rules. It delivers nothing to the user. It looks at the rest of the code and says: "you can't do that here".

## A real case

Keuron, a product I'm building, was born in healthcare, but its base has to work for other industries. The rule is simple: *the base can't know anything about healthcare*.

In a document, everyone agrees with it. When it became a test, **835 places** turned out to break the rule. One of them was a clinical exam search file, right in the middle of code that was supposed to work for any business.

We couldn't stop everything and fix them. So we put those 835 on a list and made a deal with the test: no new error gets in, and a fixed error leaves the list.

In less than three days, the list was empty. Some entries left because the rule itself was too strict, and we adjusted it. The rest was fixed code, with the test checking every step. I didn't have to keep reminding anyone.

## What it doesn't do

The harness doesn't know whether the idea is good. AI can pass every rule and still create something nobody needed. That part is still ours.

It also gets things wrong. Break the rule on purpose now and then, to see if the test really complains.

## Start with one rule

Open your `AGENTS.md` and look for a sentence with "never" or "always". Ask AI to write a test that fails when someone breaks it.

Done. The rule is no longer a request :)
