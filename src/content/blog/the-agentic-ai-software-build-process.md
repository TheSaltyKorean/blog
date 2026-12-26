---
title: "The Agentic AI Software Build Process"
date: 2026-12-04
categories: [building, ai]
tags: [claude-code, agentic-ai, methodology, salty-poker]
author: "Randy Walker"
meta_description: "How a group of AI sessions turns my requests into tested changes on salty.poker, and the rules that keep me in charge."
post_image: /assets/images/blog/the-agentic-ai-software-build-process.webp
permalink: "/the-agentic-ai-software-build-process/"
---

When I started building [salty.poker](https://salty.poker), I had a 100+ page spec in 23 token-optimized modules and [two AI tools](/spec-driven-development-needed-a-rewrite/): one to think with, one to build with, and me as the bridge between them. I ran the build one session at a time, and [it produced a lot of code fast](/i-let-ai-write-my-code-for-a-week/). Then testing reminded me that [the iteration loop is still the job](/the-iteration-loop-is-still-the-job/). Where I've landed looks more like a small department: a driver that plans, builders that build, reviewers that argue with the code, and me deciding what ships. I got there by taking the places where I was the courier, the traffic cop, or the memory, and turning each one into a role or a rule. Now the only limits are tokens and money.

What makes this agentic is that I'm no longer asking questions and pasting in answers. I hand a job to a Claude session that has a role and the tools to carry it out, including its own copy of the code when it's building. I ask for an outcome, and the work gets planned, sliced, written, tested, reviewed, and merged without me carrying messages between steps. It comes back to me as something to try. The agents execute. I still decide what gets built, what it looks like, and whether it passes.

## How a Request Moves

![Flow chart: my request goes to a driver session, builder agents, a pull request, review, automated checks, merge and the dev environment, then comes back to me to test](/assets/images/blog/ai-build-process.svg)

1. I ask for something and make the rulings.
2. A Claude driver session plans the work, files the issues, keeps a task board, and sweeps through it every 30 minutes.
3. Claude builder agents each take one small slice, in their own copy of the code. They write the failing test first, then open a pull request of no more than 600 changed lines.
4. Anything that looks different stays a draft until I approve pictures of it.
5. Product and money changes enter the bot review loop: a first AI review of the whole change, then a second, separate one.
6. Findings go to an AI fixer, and the new version is reviewed again from the start.
7. The loop ends with an all clear on that exact version. Change the pull request's own code afterward and it needs a new one.
8. Automated checks run with the latest main branch included, and changes merge one at a time.
9. The dev environment is updated about every two hours. The driver checks the change there, I test it, and what I find starts the next request.

The driver, the builders, and the specialist sessions all run on Claude Code, from Anthropic. Other sessions have narrower jobs: one runs the review bot, one keeps the specification, one handles the support site, and one looks after the build computer.

## Inside the Review Loop

![Flow chart of the review loop: two separate AI reviews, an AI fixer that sends each new version back to the start, then all clear, automated checks and merge](/assets/images/blog/ai-review-loop.svg)

Every new version starts over from the top. No credit for the last round.

Loops can wander, so after cycles 3, 7, 11 and so on, a reassessment checks the scope. The driver rules on design questions and anything stuck. Small items outside the change get filed for later.

## The Rules Matter More Than the Roles

- At least four working pull requests stay open, and never more than twelve. Idle is waste. A pile is worse.
- No pushing straight to the main branch, and no overriding merge protection.
- A denied permission is not a puzzle to solve. No working around it, and no passing it to another session.
- One AI telling another that I approved something is not my approval.
- Anything a player sees needs approved pictures.
- Secrets never go into a chat or the code.
- Merged is not done. Done means it was checked on dev.

The approval rule sounds obvious until you have several sessions talking to each other. A message that says "the owner wants this" is a claim. It is not a signature.

## What's Left for Me

The AI executes. I architect. I decide what gets built, what it should look like, and whether it works when I put my hands on it. As I wrote before, [you still have to test](/you-still-have-to-test/).

The org chart got bigger. The buck stops at the same desk.

— Randy
