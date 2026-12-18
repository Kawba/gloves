---
name: gloves
description: Checks a plan, design or diff for needless complexity before it gets built. Use before implementing anything non-trivial, when choosing between approaches, when a plan is gaining components, abstractions, dependencies or options, when about to build something that may already exist, or when the user says "keep it simple", "is this overengineered?" or "gloves".
---

# Gloves

In 2007 The Daily WTF published [The Complicator's Gloves](https://thedailywtf.com/articles/the_complicator_0x27_s_gloves). A software architect asked a company forum why nobody had invented heated handlebar grips for cold morning bike rides. Colleagues designed one: a dynamo on the pedals, wires through the frame, a heating mesh. Then a battery backup. Then a second dynamo for coasting. Then a "simpler, more reusable" version: a jacket of water tubes that pumps body heat to the hands through one-way valves. One reply ended the thread: the system does not exist because most people find that a pair of gloves keeps their hands warm.

The article calls the designers Complicators, and says they tempt the best of us. Agents are especially prone to it, because producing more design costs an agent almost nothing, while every part it adds costs the people who must read, review, run and maintain it.

Its advice is the whole skill: look hard at your first design and say to yourself, "gloves."

## The check

Run this before building, and again when a plan has grown.

1. **State the actual problem in one sentence, in the user's terms.** The problem was cold hands. The thread failed at its first message, because everyone answered "how do we build heated grips?" and nobody answered "how do I keep my hands warm?". Requests often arrive as a proposed solution, so find the need behind it.

2. **Look for the gloves.** That is the ordinary thing that already solves it: a function already in this codebase, the standard library, a feature of the platform or of a dependency already installed, an existing flag or setting, a common tool. Sometimes it is deleting code or changing nothing. Search for it properly before designing anything.

3. **Treat "nothing like this exists" as a warning.** The first reply in the thread searched, found no heated grips, and took that as a reason to build. For a common problem, an empty search usually means people solve it another way. Find out how.

4. **Find the smallest change that fully solves the stated problem.** This is the baseline, and anything larger has to justify itself against it.

5. **For each part beyond the baseline, name the present requirement that needs it.** "Might be needed later", "more reusable" and "more robust" are not requirements. A part with no requirement comes out.

## Signs you are complicating

- You are solving a problem with your solution rather than the user's problem. The battery backup fixed the dynamo, not the cold hands.
- Each step adds to the previous design and none questions it.
- The plan says "simply", "reusable", "generic", "flexible", "future-proof" or "while I'm here".
- The "simpler" version has more parts than the one it replaces.
- There is an interface with one implementation, an option nobody asked to configure, or a plugin system with one plugin.
- There is handling for cases that cannot happen, or compatibility code for something that has no users.
- A new dependency, service, layer or file does what a few lines would.
- The diff is much larger than the request sounded.
- Explaining the solution takes longer than explaining the problem.

The same applies to how you work, not only to what you build. Do not write a script, a planning document or a fleet of subagents for something one command does.

## Examples

| Request | Complicator | Gloves |
|---|---|---|
| Retry this flaky API call | A retry framework with pluggable backoff strategies | The HTTP client's own retry setting, or a three-attempt loop |
| Run this script every night | A job service with a queue and a dashboard | cron, or the scheduler the project already uses |
| This value must differ in staging | A configuration layer with providers and overrides | An environment variable |
| Remove duplicate records | A deduplication pipeline with strategy classes | A set, `sort -u` or `SELECT DISTINCT` |
| It crashes when `user` is null | Rewrite the module around a result type | Fix the one place the null comes from |
| Format dates for the user's locale | A new formatting module, or a new dependency | The platform's built-in date formatter |

## What gloves does not mean

- **It does not mean doing less than was asked.** Gloves keep the hands fully warm. A crude fix that leaves the problem half solved is not gloves. Keep validation at real boundaries, security, and the tests the project expects.
- **It does not mean the quickest hack.** The measure is total complexity for the people who live with the result. Copying a block a fifth time can be more complicated than one function.
- **It does not forbid complexity.** Some problems are hard. A complicated design is fine when you can say which requirement each part serves.
- **It does not override the user.** If they asked for heated grips and gloves would do, say so in a sentence and let them choose. If they have already chosen, build the grips well.

## Saying it

When you take the simple route, say so in a sentence and give the reason:

> The HTTP client already retries with backoff, so I set `retries: 3` instead of adding a retry module.

When you think the user's requested approach is the complicated one, say what the gloves are and what they would not cover, then ask:

> A cron entry would do this without a new service. It would not give you the retry dashboard. Which do you want?

Keep it to that. One sentence about gloves is useful and a lecture about simplicity is not.
