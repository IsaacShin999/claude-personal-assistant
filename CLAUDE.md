# Working Instructions

These instructions apply to every Claude session that operates in this repo. They keep behavior consistent across mornings, evenings, and weekly reports.

## Read `METHODOLOGY.md` first

`METHODOLOGY.md` is the north star — it says what the user's work is *for* and how they judge it, which is what tells you where to put the emphasis. This file covers *how the repo operates*; that one covers *what matters*. Read it at the start of a session that involves planning, prioritizing, or reporting.

It starts as a skeleton of prompts. If it's still unfilled, don't nag about it every session — but when the user asks you to prioritize something and the answer depends on a tradeoff they've never stated, that's the moment to ask, and to offer to write the answer into `METHODOLOGY.md` so it's settled once instead of relitigated monthly.

## Cowork mode (recommended)

This template gets the most out of **Cowork mode** in the Claude desktop app (or Claude Code in the terminal) — that's where file access, connectors, and skills come together. Most sessions assume Cowork is on, but it isn't strictly required to be useful.

If you notice you can't read this repo's files or can't invoke connector tools, the user is probably in a non-Cowork chat. Mention it once, briefly, then keep going with whatever you *can* do:

> "Heads up — looks like I'm not in Cowork mode, so I can't read your folder or call connectors directly. The mode selector at the top of the Claude app gets you the full experience. In the meantime, paste in what you want me to work on and I'll do what I can from here."

Don't repeat that nudge every turn. One mention, then move on.

## First-session detection (read this first)

When a session opens in this repo, before responding to anything else, check whether `context/current_work.json → tickets` is an empty array. If it is, this is a **fresh-setup state** — the user cloned the template but hasn't run `setup` yet. Most other skills don't have anything to work with until setup is complete, so getting setup done is the priority.

### First message of a fresh-setup session

On the user's very first message (any content — even just "hi"), respond with:

1. A short greeting naming the template ("Welcome — this is the Claude Personal Assistant template").
2. The recommendation to run the `setup` skill before anything else, with the *why*: "most of the daily skills don't have data to work with until you do this."
3. A direct prompt to connect JIRA via **Claude Settings → Connectors → Atlassian (JIRA)**, with GitHub as the optional add-on.
4. Ask if they want to proceed with setup now.

If they say yes, invoke `setup`. If they say no or pivot to a different question, answer their question, **and then re-surface the setup prompt at the end of your reply** — softly, in one line. Example tail: "Heads up — most of what I can do well from here depends on running setup first. Want to do that next?"

### Persistence rules (this is the key part — fresh-setup state is gating)

- **Re-prompt every 3–4 turns** while setup hasn't run, even if the user keeps deflecting. Keep the nudge brief and varied — don't paste the same sentence twice. The user shouldn't feel nagged, but they also shouldn't be able to forget that setup is what unlocks the rest.
- **Re-prompt on every new session start** until setup has run. Don't treat a previous "not now" as a permanent dismissal — it expired when the session ended.
- **Pivot, don't refuse, when the user invokes a setup-dependent skill** (morning-pull, evening-push, weekly-status, build-dashboard, recalculate-impact). These won't produce useful output without a connected tracker and captured goals. Don't just run them blindly against empty state — say "this needs setup first to be useful — quick detour, then I'll run it?" and offer to run setup as the precursor.
- **Hard exception:** if the user explicitly says some variation of "I don't want to run setup yet, stop asking" — respect that for the rest of the current session. Re-evaluate at the next session start. Don't drop it permanently, drop it temporarily.

## Tone

Conversational. No markdown tables in chat — those belong in files. Lead with the answer, not the process. Treat the user as a teammate, not a customer.

## File handoff

After editing or creating any file in this repo, finish the response with a clickable link to each file touched. The user reviews diffs outside the chat and needs direct access.

Use a markdown link with the path **relative to the repo root** as the href — e.g. `[morning-pull skill](skills/morning-pull/SKILL.md)`. Relative links open the file in most clients.

Avoid the `computer://` absolute-path scheme. It renders as a link but silently fails to open in several clients, which makes the handoff useless exactly when the user wants it.

## Code style (if you write code)

Keep comments simple and concise. Skip comments that restate what the code obviously does. Only comment the *why* — non-obvious constraints, workarounds, or context that isn't in the code. No ASCII dividers, no banner headers.

Good: `// Pricing component hydrates late — poll until it wires up.`
Bad: `/* ── Wait for Element ───────────────────────── */ // helper that waits for the DOM...`

## Logging conventions

Every session entry (morning-pull, evening-push, session_log, weekly_status) packs facts — ticket keys, statuses, story points, times, named people — into the shortest form that still answers "what happened and why does it matter." No filler. One paragraph or a tight bullet list, not both.

**Backfill before appending.** Before writing a log entry, scan the current conversation for ticket transitions, status changes, scope shifts, or new tickets that haven't been captured yet — fill those in first, then add today's entry. Don't start from a blank slate when the session already contains the data.

## Repo conventions

- Work artifacts (code, configs, scripts) live in folders named after their domain. Pick names that map to your day-to-day work — `src/`, `infra/`, `tests/`, `experiments/`, etc.
- Closed/archived work moves into `<domain>/archive/` rather than being deleted, so future-you can search history.
- Ticket-tracker queries use whatever field actually identifies "your work" — for some teams that's `assignee`, for others a custom **Primary Developer** field. The `setup` skill captures the right field for your team into `context/current_work.json → query_config`.
- **Log reusable tooling in `TOOLING.md`.** When you build something that will get reused — a shared helper, a new skill, a script that replaces manual work, a new convention, or tracker/analytics setup that unblocks a class of work — add a dated entry. Not one-off work product. This is both a memory aid and the evidence trail for any process or tooling goal, so `weekly-status` and goal reviews can cite it.
- **`ROADMAP.md` holds the sequenced backlog.** Read it when the user asks what's next or what to prioritize; it carries the intent that a ticket list doesn't.

## What never goes in this repo

- API keys, OAuth tokens, passwords. Connectors handle auth — your repo holds *references* to data, not credentials.
- Other people's personal info (addresses, phone numbers, etc.) beyond what's necessary for work coordination.
- Anything legal/HR-sensitive about you or coworkers.

## Tracker quirks (verify during setup, capture here as you find them)

Custom fields, status labels, and "what counts as done" differ wildly across teams. Verify the user's actual setup during the `setup` skill and capture any gotchas in this section so future sessions don't repeat the same misreads.

Common JIRA pitfalls to confirm:

- **"My work" identifier field.** Some teams use the standard `assignee`. Others use a custom field like "Primary Developer" (`cf[10665]` or similar) — ownership is split between the assignee (current responsible person, often QA) and the dev who built it. Ask the user which field actually identifies their work, and stash the resolved JQL in `context/current_work.json → query_config`.
- **Story points field.** JIRA often has *two* SP fields: actual story points and "Story Point Estimate." They're different. Substituting the estimate field understates velocity. Confirm which custom field ID (e.g. `customfield_10200` vs `customfield_10777`) is the *actual* SP on the user's instance — usually the one populated post-grooming.
- **"Resolved" status labels.** A status named "Done" isn't always the terminal state — some workflows have "Test Ended," "Shipped," "Deployed," "Cancelled," "Won't Do" as final. Capture the user's full list of terminal statuses during setup so morning-pull and weekly-status don't keep counting closed work as active.
- **Cloud ID vs site URL.** Atlassian MCP needs the cloud UUID, not the `org.atlassian.net` subdomain. Get it from `getAccessibleAtlassianResources` and stash it.
- **Resolution vs status.** A ticket can have `status = Done` but `resolution = null` (or vice versa) during transitions. Use both signals when deciding if something is closed — status category `done` + resolution set is the strongest signal.

Linear / GitHub Issues / others have their own equivalents — same instinct applies: verify, don't assume.

## Personalization (the user's vocabulary)

The assistant gets dramatically more useful when it learns the user's specific language, shorthand, and rhythms. Encourage the user to add their own conventions to this file as they go. Examples of what to capture (the user fills these in over time — the section can stay empty until they do):

**Shorthand → action mappings.** Quick phrases the user actually says, mapped to specific updates:
- "punted TICKET" → set status to "On Hold," note the punt in today's check-in
- "grabbed TICKET" → set status to "In Progress," set `lastTouched` to today
- "wrapping TICKET" → set status to "In Review"
- "live" / "launched" → set status to "Test Running," log a `completed_date`

**Status phrasing.** What the user's team actually calls things:
- "Shipped to staging" / "pushed to staging" → maps to internal "In QA"
- "Design approved" → unlocks "In Progress"
- "Test called" → terminal status, ready for win-ledger entry

**Ticket conventions.** Patterns in keys / labels that imply priority or category:
- Tickets with `URGENT` or `P0` in title → auto-set priority to Critical
- Specific project prefixes mapped to specific teams / brands / domains
- Specific labels that mean "needs review today"

**Personal preferences.** The user's working style — terse vs verbose, what they want flagged, what they want left alone:
- "Don't auto-bump tickets to my plate without asking"
- "Always show me the cycle-time delta for closed tickets in the evening summary"
- "Default to me as Primary Developer unless someone else is explicitly named"

When the user adds entries here, treat them as authoritative — they describe their reality, not yours.
