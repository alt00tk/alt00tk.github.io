---
title: "December 2026 in Review"
description: "Reflections on which decisions to delegate to AI, understanding software and assuring its quality, making decisions under uncertainty, and reusing design knowledge."
publishedAt: "2027-01-01T20:21:34+09:00"
---

I look back at the articles and other material I read in December 2026, noting what stayed with me and what I wondered about.

## What I read

- [json-render と Jev で UI を組み立ててみた](https://azukiazusa.dev/blog/json-render-jev/) [I Tried Building a UI with json-render and Jev]
- [ZOZOTOWNフロントエンドのPR自動レビュー ── AIへの指示が守られない前提で、強制と指示を分ける設計 - ZOZO TECH BLOG](https://techblog.zozo.com/entry/zozotown-frontend-ai-review) [Automating PR Reviews for the ZOZOTOWN Frontend — Separating Enforcement From Instructions on the Assumption That AI Won’t Always Follow Them]
- [理解をどこまで手放すかは、リスク許容度と仕組みで決まる - カレーの恩返し](https://euglena1215.hatenablog.jp/entry/2026/09/27/113320) [How Much Understanding You Can Afford to Do Without Depends on Risk Tolerance and the Mechanisms in Place]
- [「AIのPRはレビューが大変」の正体を分解してラクになる](https://www.estie.jp/blog/entry/2026/02/12/094727) [Making AI-Generated PRs Easier to Review by Breaking Down What Makes Them Difficult]
- [失敗できる意思決定とソフトウェアとの正しい歩き方_-_変化と向き合う選択肢/ Designing for Reversible Decisions - Speaker Deck](https://speakerdeck.com/soudai/designing-for-reversible-decisions) [Making Decisions You Can Afford to Get Wrong and Finding the Right Way to Work with Software — Options for Responding to Change]
- [AIエージェントが再発見したサーバーレス #serverlessjp | ドクセル](https://www.docswell.com/s/nekoruri/ZDMVQV-serverlessdays2026) [Serverless, Rediscovered by AI Agents #serverlessjp]
- [SQLアンチパターン第2版 データベースプログラミングで陥りがちな失敗とその対策 / Intro to SQL Antipatterns 2nd - Speaker Deck](https://speakerdeck.com/twada/intro-to-sql-antipatterns-2nd) [SQL Antipatterns, Second Edition — Common Database Programming Pitfalls and How to Address Them]
- [不具合の知見を、次のレビューへ —— レビュー観点を蓄積・活用する3層構造の運用 - SmartHR Tech Blog](https://tech.smarthr.jp/entry/2026/10/28/112702) [Bringing Lessons From Defects Into the Next Review — A Three-Tier System for Recording and Using What to Look for in Reviews]

## What stayed with me

Sometimes there’s no need to have AI generate the artifact itself. If we can define the options and how each behaves in advance, we can delegate just the context-dependent choice to AI. Constraints on the artifact’s structure and behavior can be enforced programmatically, though this does not guarantee that the choice is appropriate. Before refining the instructions we give AI, it’s worth considering where we need to allow nondeterminism.

How much we need to understand about a software system’s implementation depends on the risks we can tolerate and what means of verification and recovery are available. There’s a distinction between understanding the implementation at all times and being able to understand it when the need arises. When reviewing AI-generated code, a person’s ability to understand the code is only one factor. What stayed with me was the idea that one aspect of assessing code quality is how easy the implementation makes it for people to understand the intent of a change and judge whether it’s sound.

In uncertain situations, there are limits to how well we can judge a choice in advance. By limiting losses and making the outcome observable, we can revisit the choice in light of what we learn. When choosing technologies, a change in assumptions can also affect what we choose to own and what we leave to an external platform. When evaluating a design, we can consider both how sound a choice is at the time and whether we can make a different choice later.

To apply lessons from individual failures in other contexts, we need to make explicit the structure in which the problem arose and the conditions under which the approach used would be acceptable. Naming antipatterns can also help people and AI share this knowledge. We can be selective about when to consult the knowledge we’ve accumulated. Treating the accumulation and application of that knowledge as separate concerns can also reduce the cost of consulting it.

## What I wondered about

I wondered how much understanding of a software system we can afford to do without. Verification and monitoring can compensate for gaps in our understanding of the implementation. Even then, we need some understanding to judge whether those mechanisms are adequate. What interested me was the relationship between understanding the implementation and assessing the soundness of the approach to quality assurance.
