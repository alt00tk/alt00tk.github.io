---
title: "November 2026 in Review"
description: "Reflections on verifying behavior, how knowledge and responsibilities are organized, opportunities to learn during development, and the relationship between local efficiency gains and overall productivity."
publishedAt: "2026-12-01T08:00:00+09:00"
---

I look back at the articles and other material I read in November 2026, noting what stayed with me and what I wondered about.

## What I read

- [仕様駆動開発をする前に押さえておくべき「振る舞い仕様」のこと](https://blog.kuniwak.com/entry/2026/05/23/143148) [What to Know About Behavioral Specifications Before Starting Spec-Driven Development]
- [AI開発時代だからこそ、テストの役割を見つめ直す](https://zenn.dev/ababup1192/articles/77b844dcfc1529) [Why the Age of AI-Assisted Development Is a Good Time to Rethink the Role of Tests]
- [マジックナンバーとデータ抽象 - kawasima](https://scrapbox.io/kawasima/%E3%83%9E%E3%82%B8%E3%83%83%E3%82%AF%E3%83%8A%E3%83%B3%E3%83%90%E3%83%BC%E3%81%A8%E3%83%87%E3%83%BC%E3%82%BF%E6%8A%BD%E8%B1%A1) [Magic Numbers and Data Abstraction]
- [今更考える「単一責任原則」 /  Thinking about the Single Responsibility Principle - Speaker Deck](https://speakerdeck.com/tooppoo/thinking-about-the-single-responsibility-principle) [Revisiting the Single Responsibility Principle]
- [生成AIで軽くなる見積りとスプリント —— チームの学ぶ機会をどう残すか - SmartHR Tech Blog](https://tech.smarthr.jp/entry/2026/11/04/131031) [As Generative AI Simplifies Estimation and Sprints, How Can Teams Preserve Opportunities to Learn?]
- [理解をあきらめないAI駆動開発 ——開発の流れに「理解の工程」を織り込む6つの実践｜株式会社アシュアード](https://note.com/assuredjp/n/n6ec5f6544e0c?sub_rt=share_pw) [AI-Driven Development Without Giving Up on Understanding — Six Practices to Build It Into the Workflow]
- [How we make AI coding more cost efficient without sacrificing task quality - The GitHub Blog](https://github.blog/ai-and-ml/github-copilot/how-we-make-ai-coding-more-cost-efficient-without-sacrificing-task-quality/)
- [AI時代の開発生産性は、個人技からチーム設計へ - Speaker Deck](https://speakerdeck.com/moongift/aishi-dai-nokai-fa-sheng-chan-xing-ha-ge-ren-ji-karatimushe-ji-he) [Development Productivity in the AI Era Shifts From Individual Skill to Team Design]

## What stayed with me

Writing a more detailed specification does not necessarily make it more precise. Prescribing how something must be implemented can rule out changes that would otherwise be acceptable, and specifying only representative behaviors can still leave room for an incorrect implementation. The right approach to testing also depends on what needs to be verified. Types can prevent invalid states, fast tests can check invariants, and E2E tests can be reserved for checking integration and how the system behaves in its actual environment.

Replacing a magic number with a constant leaves knowledge duplicated if decisions based on that value are still scattered throughout the code. The Single Responsibility Principle likewise focuses on reasons for change rather than on the number of features. Thinking about what knowledge is scattered through the code and whose requirements would drive changes to that knowledge might make it easier to decide whether to separate responsibilities. Magic numbers and conditionals can also point to domain concepts that have yet to be made explicit in the code.

When using AI to simplify estimation and sprints, we also need to consider the role these practices played beyond estimating effort. Breaking work down, reaching a shared understanding, and holding retrospectives all give the team opportunities to learn. Explaining and reviewing plans might help preserve those opportunities without having to retain the existing procedures. Having AI write the code and having people understand the system are separate matters. The development process can include opportunities for people to gain the understanding they need.

Compressing the information given to an AI agent may fail to reduce the overall cost of the task if the agent ends up retrieving the same information more often. Something similar seems to apply to a development team’s productivity. People might implement changes faster even as waits for review get longer and rework increases. In addition to measuring how much time or processing each step saves, we probably need to assess cost and quality across the whole task or development process.

## What I wondered about

Having people review an AI-generated plan seems like one way to preserve opportunities to break down the work and reach a shared understanding. Still, understanding the plan may not give them what they need to know to respond to future incidents. What people need to understand will likely depend on the decisions they are responsible for and what responding to incidents requires of them.
