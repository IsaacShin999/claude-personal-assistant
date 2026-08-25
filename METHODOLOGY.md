# Methodology — What I'm Optimizing For

> **This file is the north star.** `CLAUDE.md` says *how the repo works*. This says *what the work is for* and *how to judge it*. When the two seem to conflict, this one wins — and the conflict is worth fixing.
>
> **Fill this in once you've used the assistant for a couple of weeks.** You can't write it cold; it comes from noticing what you actually keep asking for. Until then, leave the prompts in place — Claude will read them and ask about the gaps.

Last reviewed: _(date)_

## Purpose

*One paragraph: what are you actually trying to accomplish this year, and what role does this repo play in it?*

Be specific about the mechanism, not just the outcome. "Ship more" is an outcome. "Ship more **by** moving repetitive build work to the assistant so my time goes to the parts that need judgment" is a mechanism — and a mechanism is something you can check up on.

## Core emphasis

*Numbered list. What matters most, and — just as importantly — what's secondary.*

The value here is the ranking. Everything feels important in isolation; this is where you say what gets sacrificed when two things compete. Some prompts:

1. **What's the single most important kind of work?** The thing that, if it slipped, would matter most.
2. **What's explicitly secondary?** Useful, but not worth trading against #1. Naming this stops well-intentioned drift.
3. **Where are you strict, and where are you pragmatic?** These usually differ by phase — many people are pragmatic when *deciding* and strict when *reporting*. If that's you, say so plainly; it isn't a contradiction, and writing it down stops it reading like one.
4. **What's a tool vs. what's a gate?** Rigor you apply when the stakes call for it, versus rigor required every time. Confusing the two is how process turns into ceremony.

## Operating model

*How work actually moves — the real path, not the official one.*

Describe the decision rule you truly use. If the documented process says one thing and you do another because the official version is too slow, **write down what you actually do.** An assistant working from the official version will give you advice you'll ignore.

Then note the **consequences** of that model, because they're what trips up analysis later. Fast-moving models tend to have effects like: a baseline that keeps shifting, wins that get absorbed and stop being individually visible, or a metric that looks flat for a reason that isn't failure. Whatever yours are, say them here — this is the section that stops you misreading your own numbers six months out.

## How I measure

*The lens for looking back. What numbers, from where, compared against what?*

For each measure worth tracking:

- **The metric** — precisely enough to compute the same way twice. "Cycle time" is ambiguous; "business days from first *In Progress* transition to terminal status" is not.
- **The source** — which tracker field, which query, which file.
- **The baseline** — what you're comparing against, and when it was last recomputed.
- **The honest label** — what this number can and can't support. Directional vs. confirmed, sampled vs. complete.

Keep this list short. Three measures you actually check beat ten you don't.

## What this is NOT

*The anti-goals. What would look like progress but isn't?*

Every set of metrics can be gamed, usually by accident. Write down the failure modes you want to avoid — volume for its own sake, optimizing the number instead of the thing, treating a noisy read as proven. This section is what you'll want when a metric looks great and something feels off.

## See also

- `ROADMAP.md` — the sequenced backlog this methodology prioritizes
- `TOOLING.md` — what's been built toward it
- `context/long_term_goals.json` — the canonical goals
- `CLAUDE.md` — how the repo operates day to day
