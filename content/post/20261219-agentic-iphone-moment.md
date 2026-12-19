---
title: "MCPs and Skills Won't Scale the Agentic SDLC. An iPhone Moment Will."
date: 2026-12-19T10:00:00+01:00
lastmod: 2026-12-19T10:00:00+01:00
images: [/assets/agentic-iphone-moment/agentic-app-store.png]
draft: false
slug: "mcps-and-skills-wont-scale-the-agentic-sdlc"
keywords: ["agentic engineering", "ADLC", "harness", "platform", "golden path", "MCP", "skills", "A2A", "AP2"]
summary: >
  Most discussions about the agentic SDLC focus on picking the right harness or piling up MCPs and skills. This post argues three things. Giving everyone a harness is only the first stone: stopping there means stopping too early. Scaling then requires two distinct jobs: a trusted distribution (a platform job) and agentic products worth distributing in it (a product job). Finally, agent-to-agent will grow out of these products' need to rely on remote capabilities, not out of a will to build a mesh.
tags: ["AI", "agents", "architecture", "platform", "agentic-engineering"]
categories: []
author: "Olivier Wulveryck"
comment: false
toc: true
autoCollapseToc: false
contentCopyright: false
reward: false
mathjax: false
---

*In June, I described AI agents that refuse to work until they're paid, and I thought the next step was a centralized runtime where they could meet. I was wrong: not about the destination, but about the order. The iPhone story shows it: before social apps, we needed a commodity device, an app store and a shared gesture. The agentic SDLC has its kernel, the harness, and it is being put in the hands of every digital practitioner. But that is only the first stone. To scale, it lacks two distinct things: a trusted distribution, the equivalent of the App Store, and agentic products worth distributing in it.*

## Executive summary

This year, I wrote the pieces of an agentic operating system without seeing it: governance inside the loop, a skills registry, a mesh of agents that pay each other. This post puts them together in four ideas. Most discussions focus on picking the best harness or piling up MCPs and skills; this post argues that what matters is elsewhere.

1. **The harness[^1] is a kernel, and it's good news that it's becoming a commodity.** Like an OS kernel, it runs the agentic loops. It's mandatory, and rolling it out to every digital practitioner is under way. But it is only the first stone: believing the transformation is complete once harnesses are deployed is the first-stone trap. Differentiation moves up to distribution and products.
2. **First job, the platform: what's missing is a trusted distribution.** Public marketplaces solve availability, not trust. At company scale, we need the equivalent of an App Store: a governed distribution that guarantees what it offers is validated for the information system.
3. **Second job, the product: what we must distribute are agentic products, not connectors.** MCPs and skills are the raw material. At scale, the ADLC[^2] needs products: gestures bundled around a business problem, owned by a team, and following a common grammar, just as the HIG did for the iPhone.
4. **Agent-to-agent will grow out of the products themselves.** Tomorrow, agentic products will rely on remote capabilities owned by other teams. That is where the mesh of agents delegating work and paying each other will start: the social-app layer, which comes last.


## The mesh wasn't wrong, it was premature

In June, I described a mesh of agents[^3]: each agent can delegate a task to another one and get paid for the work delivered. The point is to think of each agent as a product, in the product management sense: designed, measured and improved around the value it delivers, not around the tasks it runs.

I presented it as the near future, within months for the best-performing organizations. It isn't, and not because of technical maturity: agents can already talk to each other. What is missing is what the mesh stands on: a way to distribute, across the whole company, agentic capabilities people can trust. The iPhone story shows why this piece has to come first.

## A new use only scales on commodities

A new use can appear early, but it only scales once what it depends on has become a commodity. A Wardley map would make this rule visible; the iPhone is enough to illustrate it.

In 2007, the iPhone invented little technically: its value was putting a computer in everyone's pocket. The App Store opened a year later, but the app economy only took off when the smartphone became a device everyone owned and nobody thought about anymore. The mobile application then became the basic building block of a new economy.

Meanwhile, a second chain was maturing: mobile networks became reliable enough to be taken for granted. Social applications were born where the two chains met, and with them the network effect that powers this whole economy. Instagram came out in 2010, three years after the first iPhone: everything else had to come first.

The agentic SDLC follows the same order. The mesh is the last step, the one that unlocks the full value, but it requires three milestones first: a commodity harness, a distribution layer, and agentic products that are actually used. The following table is the thread for the rest of this post:

| iPhone era | Agentic SDLC |
|---|---|
| The smartphone, a commodity device | The harness, a commodity kernel |
| The App Store | A company-scale distribution of agentic products |
| The Human Interface Guidelines | Agentic guidelines: the shared gesture |
| Reliable mobile networks | Interoperability: agent-to-agent protocols (A2A, AP2) and a shared runtime where agents can meet |
| Social applications | The mesh: agents delegating work and paying each other |

## The agentic SDLC has its kernel, not yet its App Store

In this table, the first row is almost done. The next two are empty: we lack a distribution, and we lack what to distribute in it. That is where scaling is at stake today.

### The harness is a kernel becoming a commodity

The harness is to the agentic SDLC what the kernel is to an operating system: mandatory, but nobody uses it for its own sake. A kernel isolates and orchestrates access to resources; the value comes from the applications running on top of it, the ones that "apply a gesture".

In practice, the harness runs a loop to capture an intent, plan an action, act, observe what has been done and loop until the intent is fully applied.

The harness is also the governor: it decides what's allowed in which context. This is where the frontier lies: is the harness simply the code that runs the loop in a secure way, or also the directives, set by the user, that instruct and protect the loop? Let's settle on a definition: the harness is the product that runs the loop in a secure way. The directives belong to what runs on top of it, and we will see that this is exactly where the distribution earns its trust.

And this harness exists in several products: Claude Code, OpenCode, Antigravity, Codex… For the core loop, they can mostly be swapped for one another. The harness is becoming a commodity.

Not entirely, though. Plugin formats, hooks and permission models still differ from one harness to another, and this matters more than it seems. A company will not bet its practices on a single vendor: what it distributes must run on whichever harness its teams use. The convergence of open formats (MCP for connectors, shared formats for skills) is what turns the harness into a real commodity. Until then, portability is the first requirement of any distribution.

But a kernel without an application space is useless. To be fully useful, we don't just need agents that can act autonomously and create applications for every gesture; we need a complete agentic operating system, with agentic products distributed alongside the kernel.

### What's missing is a trusted distribution

The true power of the harness is not what it can do, but what it will actually do for you. This was already true of the iPhone, whose power is not in the telephone but in the applications you use on it. In the context of the SDLC, what the harness does for you is interact with the information system to build reliable and efficient software.

For that, we need a distribution: a sort of company-scale app store that distributes these capabilities with trust and confidence that they are suitable and validated for your need.

One could object that this store already exists: public marketplaces of plugins, MCP servers and skills are growing every week. But they solve availability, not trust. Inside a corporation, the question is not "is there a tool for that?" but "is this tool validated for our information system, our security rules and our way of working?". A public marketplace cannot answer that. A governed distribution can: this is what I called the governed skills registry[^4], seen here from the consumer's side.

Still, we need to know what to distribute. A distribution filled only with connectors would be a store, not an app store. It would never turn the agentic system into a platform, and therefore would not transform the corporation.

## Distributing products, not connectors

An MCP is a connector: a tool, an API. A skill is a gesture. A product is the solution to a problem, materialized by a team.

So why won't skills scale on their own? Because a skill is a gesture in isolation. A thousand skills written by a thousand teams, each with its own conventions, is the agentic equivalent of a phone full of apps that each reinvent the swipe: everything is available, nothing is consistent. The cost of learning, trusting and governing each of them grows with their number.

A product is something else. It bundles skills, connectors, policies, evaluations and documentation around a business problem, and a team owns it: it measures its adoption, fixes it and makes it evolve.

Take an example: "upgrade a service to the new version of the company framework". As a product, it is not just a skill that edits code. It comes with the connector to the internal package registry, the policies that say which versions are allowed, the evaluations that prove the upgrade does not break the build, and a team that is accountable when it fails.

What we need are agentic products, and we need to distribute products that follow agentic guidelines.

The iPhone did not win because it had the best SDK. It won because a swipe meant the same thing everywhere. Apple's Human Interface Guidelines have played this role since 1987 on the Mac, and on the iPhone from the start: a common grammar for how an application must behave. Learn to use one app, and you know how to use them all.

What would the agentic equivalent of the swipe be? A few candidates:

- **the same way of framing an intent**: every product starts from an explicit intent and success criteria, not from a vague prompt;
- **the same human checkpoints**: you know in advance when a product will stop and ask for validation, and what it will show you;
- **the same evidence**: every product leaves a trace in a common format (what was done, why, with which tests), so a reviewer can read any of them;
- **the same guardrails**: the policies apply the same way, whatever product you use.

Learn to work with one agentic product, and you know how to work with them all. This is the true challenge of the ADLC at scale: integrating a set of products that share the same gesture, the agentic way of working.

This is when the ADLC operating system will be complete.

So: an operating system, several producers, several consumers, a common gesture. We are drawing the outline of a platform. But here, the goal is not to sell more. So how does it create more value for the company?

## A platform that spreads a practice, not a market

For Sangeet Paul Choudary[^5], a platform doesn't produce anything: it connects producers and consumers, repeatedly and efficiently. Inside a company, the frame fits: producers each work on a gesture, and the digital teams consume it.

But the resemblance stops there. We're not trying to attract more consumers or to drive more transactions. We're trying to spread a practice. The right parallel is the golden path[^6]: the tooled and supported road that people take because it's easier, not because it's mandatory.

Here, guardrails play the role of the barriers on a Formula 1 track: well placed, they let you go faster[^7]. The gesture accelerates. So the metric changes: we no longer count transactions, we measure how widely the gesture is adopted.

And it's precisely when this gesture becomes ordinary that the network can emerge.

## Conclusion: from agentic products to agent-to-agent

If there is one thing to remember from this post, it is that scaling the agentic SDLC happens in stages. The first one is under way: putting harnesses and agentic capabilities in the hands of every digital practitioner. It is essential, but it is only the first stone. Considering the agentic transformation of the SDLC complete once this stage is done means stopping too early: it would be like handing everyone an iPhone, with no App Store and no apps. That is the first-stone trap.

Two distinct jobs remain: a trusted distribution, and agentic products worth distributing in it. The first is a platform job. The second is a product job, and that is where the real challenges will appear.

Building the right agentic product, first: identifying the business gesture worth tooling, instead of piling up skills because we know how to write them. This is product management, with its discovery, its users and its adoption metrics.

Building it well, then: a product that integrates cleanly with the harness, whichever one it is. It respects its permissions and hooks, uses context sparingly, speaks the common grammar (framing, checkpoints, evidence, guardrails) and proves through evaluations that it does what it promises.

And tomorrow, these products won't be able to embed everything. Knowledge of the enterprise architecture, security rules or a domain's data belong to other teams, who will expose them as remote capabilities. An agentic product running in a developer's harness will then call a remote agent, not just a connector. That is where agent-to-agent will start: not from a will to build a mesh, but from a product's very concrete need to rely on a capability it doesn't own. This was, in fact, the scenario of my June demo: a local agent consulting a central architecture agent.

This is also where the centralized runtime I imagined in June finds its place: these remote capabilities need to run somewhere, and it isn't a developer's laptop.

And the question of who pays for what will come back. Isn't that contradictory with a marketless platform? Not really. The platform has no market for its users: teams adopt a gesture because it is easier, not because they buy it. But between agents, a price is a signal. When a product delegates a task to a remote capability, someone consumes tokens, compute and the time of the team that maintains it. Making that cost visible, like internal chargeback but at the scale of a single task, is what lets agents choose the most efficient path. That's when A2A and AP2 will find their place.

That will be the time for working together at scale, and for real network effects between gesture producers. As Choudary points out, the network effect no longer depends on the size of the producer and consumer bases, but on the quality of the interactions the platform makes possible[^8].

Protocols will have to adapt too. AP2 was designed for e-commerce: internally, part of its payment flow, such as the checkout phase inherited from shopping carts, is not strictly necessary.


> **The mesh wasn't a mistake. It was the next layer.**

## Sources

Blog posts referenced:

- [What Happens When AI Agents Refuse to Work Until They're Paid](https://blog.owulveryck.info/2026/06/25/from-isolated-agents-to-agentic-mesh-orchestrating-sdlc-with-a2a-and-ap2.html) (mesh, A2A, AP2)
- [Codifying the Rules: Building the Platform Behind the Agentic SDLC](https://blog.owulveryck.info/2026/07/02/sdlc-team-topologies.html)
- [The Amplified Agentic Loop: Guardrails as Accelerators](https://blog.owulveryck.info/2026/07/07/amplified-agentic-loop.html)
- [The Governed Skills Registry](https://blog.owulveryck.info/2026/07/08/governed-skills-registry.html)
- [The Agentic Threat](https://blog.owulveryck.info/2026/10/08/the-agentic-threat.html)

External references:

- [Platform Revolution](https://ide.mit.edu/publication/platform-revolution) — Parker, Van Alstyne, Choudary
- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines)
- [Spotify — Golden Paths](https://engineering.atspotify.com/2020/8/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem)
- [Learn Wardley Mapping](https://learnwardleymapping.com/)

[^1]: **Harness**: the runtime that runs an agent. It orchestrates the loop (capture, plan, act, observe), provides the tools, and manages context and permissions. Examples: Claude Code, GitHub Copilot agent mode.

[^2]: **ADLC** (Agentic Development Lifecycle): the agentic SDLC, that is, the software development lifecycle once implementation is handed to agents. Humans frame, agents execute, the platform governs. I use both terms interchangeably.

[^3]: [What Happens When AI Agents Refuse to Work Until They're Paid](https://blog.owulveryck.info/2026/06/25/from-isolated-agents-to-agentic-mesh-orchestrating-sdlc-with-a2a-and-ap2.html), June 2026.

[^4]: [The Governed Skills Registry](https://blog.owulveryck.info/2026/07/08/governed-skills-registry.html), July 2026.

[^5]: **Sangeet Paul Choudary**, co-author with Geoffrey Parker and Marshall Van Alstyne of [Platform Revolution](https://ide.mit.edu/publication/platform-revolution) (2016). The book shows how platforms such as Uber, Airbnb and Apple use technology to match producers and consumers.

[^6]: **Golden path**: a concept popularized by Spotify to fight the fragmentation of practices across autonomous teams. See [How We Use Golden Paths to Solve Fragmentation in Our Software Ecosystem](https://engineering.atspotify.com/2020/8/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem). Netflix calls it the *paved road*.

[^7]: An image developed in [The Amplified Agentic Loop](https://blog.owulveryck.info/2026/07/07/amplified-agentic-loop.html).

[^8]: [The platform business model: An introduction](https://searchcio.techtarget.com/news/4500250534/The-platform-business-model-An-introduction), TechTarget, Choudary speaking at the MIT Platform Strategy Summit.
