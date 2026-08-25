# Claude Personal Assistant

A starting scaffold for building your own AI work assistant on top of Claude. Comes with a few useful-from-day-one skills — a morning plan, an evening review, a weekly status report — and a simple file structure for keeping your goals, your current work, and your history organized. From there it's yours to grow.

## The idea

This isn't a polished productivity app. It's a *starting point* you'll build out over time.

Out of the box, it can run a basic weekday cycle: pull your tickets in the morning, capture what you got done in the evening, generate a shareable status report on Friday. That's the floor — enough to be useful from day one if you have a ticket tracker and a few minutes to set it up.

The ceiling is whatever you grow it into: more connectors as you bring more of your tools in, custom skills shaped to your specific work, deeper context about how you operate. Most people who stick with this expand it well past the starter skills within their first month.

If you've never used an AI assistant for work before, this is a low-stakes way to start. Three weeks in, the assistant will know your goals, your velocity, your habits — and it'll be doing things you didn't think to ask it to do on day one.

### Not just tracking — building

Claude isn't only the bookkeeper here. It's a build partner inside this same repo. When a ticket calls for code — an A/B test script, a quick automation, a UI component, a data pull, a script to clean up a spreadsheet — Claude writes it directly into the repo, iterates with you on it, and links the file to the ticket. The daily skills tie the tracking and the building together: morning-pull surfaces what to build today, the build happens in the repo (you can see the diff, push to git, hand off to a teammate), and evening-push captures what shipped along with the file path. Over weeks, the repo becomes both your work-log *and* the actual artifacts you produced.

**Partner, not pipeline — and that's a deliberate choice.** It's tempting to go further and hand the whole job to an agent chain: read the ticket, write the code, check its own work, ship it. That has been tried, and the common failure isn't the engineering — those systems get built and they run. It's that generated output isn't reliably correct, so a human still has to review every result. Reviewing code you didn't scope is *slower* than writing it with the assistant in the first place, and the savings evaporate.

The reason is that the building was never the bottleneck. Deciding **what** to build, and judging **whether the output is actually right**, is — and that part doesn't delegate. So this scaffold keeps you in the loop by design: Claude drafts, you steer, and the conventions you write into `CLAUDE.md` act as guardrails on a human-driven loop rather than instructions to an unattended one. Encode your standards there; that knowledge keeps paying off no matter how good the models get.

## Getting started

### 1. Download Claude

Get the Claude desktop app from **[claude.com/download](https://claude.com/download)**.

**Recommended: use Cowork mode.** Cowork is the mode that gives Claude folder access, skill execution, and connectors (JIRA / GitHub / Slack / etc.) — basically everything this template assumes. You can run a lot of this template in regular chat mode too (pasting in goals, asking for plan summaries), but Cowork is where it really clicks. Switch via the mode selector at the top of the Claude app and look for the workspace / folder icon in the sidebar.

If you prefer terminal, [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) has the same capabilities without the GUI.

### 2. Make your own copy — *create a new repository, not a branch*

This is the only step where order matters. At the top of this repo on GitHub:

1. Click **"Use this template"** → **"Create a new repository"** *(not "Open in a codespace," not "Create a new branch," and **do not commit to this repo directly**)*.
2. Set yourself as the owner. Pick a name like `my-work-assistant` or `<your-name>-work`. Make it **private** if your goals or notes might end up containing anything sensitive — you can always flip to public later.
3. Click **Create repository**. GitHub copies the template into your own brand-new repo with a clean commit history.

Then clone *your new repo* (not the template) locally:

```bash
git clone https://github.com/<your-username>/<your-new-repo>.git
cd <your-new-repo>
```

**Why this matters:** the template repo is shared — if you somehow push commits into it, you'd be modifying everyone's starting point. Using "Use this template" gives you a completely separate repo with its own history, owner, and access controls. Your daily plans and goals go into your repo, not anyone else's.

If you don't see the "Use this template" button, fork the repo instead — same end result, just a slightly noisier history (the fork remembers it came from the template).

### 3. Open the folder in Claude

In Cowork mode, click the folder/workspace icon in the sidebar, hit **"Open Folder"**, and pick the folder you just cloned. Claude reads `CLAUDE.md` and the `skills/` folder automatically. A quick "what files are in this folder?" confirms folder access is wired up.

Not in Cowork? You can still paste sections of files into chat and walk through setup that way — slower, but it works.

### 4. Start a chat — Claude will greet you

On your first message (anything, even just "hi"), Claude detects this is a fresh setup and offers to walk you through onboarding. Say yes and it runs the `setup` skill.

### 5. Connect your tracker

The setup skill leads with JIRA but adapts to whatever you use. When prompted:

- **JIRA** — go to **Claude Settings → Connectors → Add connector → Atlassian (JIRA)**, sign in, return to the chat.
- **GitHub** — offered next as an optional add-on for engineering context (PRs, issues, repo activity). Same settings path.
- **Don't use JIRA?** Tell Claude. Linear, GitHub Issues, Asana, Monday, ClickUp all work via their own connectors. Setup adapts.

### 6. Tell Claude your goals

Claude asks for 3-5 specific goals for the year or quarter. Be concrete: "ship 15 tickets a month" or "publish 4 case studies by Q2 end" — not "be more productive."

### 7. First-dive analysis

Claude pulls your last 12 months of resolved tickets, computes your real velocity (monthly average, trend, cycle time), and reality-checks your goals against the data. You'll get a briefing covering who you are, where your work goes, whether your goals match your throughput, and what's currently on your plate.

End-to-end: ~5 minutes plus the tracker pull.

### 8. Use it daily from there

- **Mornings** — "morning pull" or "what's on my plate today" → focused daily plan.
- **Evenings** — "evening review" or "wrap up my day" → captures what shipped, sets up tomorrow.
- **Fridays** — "weekly status" → shareable report + weekly housekeeping.

Skill descriptions trigger on natural language — you don't have to memorize commands.

## Where it grows from here

The starter skills are the seed, not the whole tree. Some directions people take this:

**Connect the tools you actually use.** Claude has connectors for most workplace software — full catalog in **Settings → Connectors**. Each new connector becomes data your skills can use:

- **Trackers** — JIRA, Linear, GitHub Issues, Asana, Monday, ClickUp
- **Communication** — Slack, Microsoft Teams, Gmail
- **Knowledge / docs** — Notion, Confluence, Google Drive, Microsoft 365
- **Engineering** — GitHub PRs, Sentry, Datadog
- **Experimentation / analytics** — VWO, Optimizely, Mixpanel, Amplitude
- **Design** — Figma
- **Calendar** — Google Calendar
- **Anything else** — custom MCPs work too

All auth flows through your Claude client. The repo never sees credentials.

**Write your own skills.** Add a folder `skills/<your-skill-name>/SKILL.md` with frontmatter describing when it triggers. Some examples real people have built:

- `prep-1-1` — pulls last week's discussion, open commitments, and recent Slack threads into a one-pager before a 1:1.
- `review-my-pr` — reads your PR's diff and runs it against your team's review checklist before you request review.
- `draft-status-update` — composes a Slack message with the day's wins, ready to paste.
- `quarterly-planning` — pulls 90-day archive, summarizes time-by-project, surfaces what's been quietly slipping.

**Add a work directory.** Point Claude at your actual code, docs, or experiments. Just add a folder (`src/`, `docs/`, `experiments/`), tell your skills where to look, and Claude can read and reason about it.

**Capture habits + preferences in `memory/`.** Files for "how I like code reviewed," "my one-on-one structure," "rituals I follow each quarter." Future Claude sessions read them automatically.

The scaffold doesn't care what you stack on it. Start with the starter skills, see where the assistant feels useful, see where it doesn't, and build the next skill toward the gap.

## What's in the box

```
.
├── context/                       # Live state — read every session
│   ├── current_work.json          # Active tickets, statuses, working notes
│   ├── long_term_goals.json       # Annual / quarterly goals with sub-objectives
│   └── archive.json               # Completed tickets, wins, learnings (append-only)
├── memory/                        # Rolling working memory
│   ├── working_memory.json        # Last 7 days of daily plans + reviews (hot)
│   ├── plan_archive.json          # Older plans + weekly summaries (cold)
│   ├── session_log.json           # Current week's session entries
│   └── weekly_status.json         # Latest Friday snapshot (overwritten weekly)
├── skills/                        # On-demand routines
│   ├── setup/SKILL.md             # First-time onboarding + first-dive analysis
│   ├── morning-pull/SKILL.md      # Morning: pull tracker → generate daily plan
│   ├── evening-push/SKILL.md      # Evening: capture work → update context
│   ├── weekly-status/SKILL.md     # Friday: weekly report + housekeeping
│   └── cycle-time/SKILL.md        # On demand: how fast work actually moves
├── METHODOLOGY.md                 # North star — what the work is for, how you judge it
├── ROADMAP.md                     # Sequenced backlog tied to your goals
├── TOOLING.md                     # Running log of reusable tooling you build
├── CLAUDE.md                      # Working instructions for Claude
├── LICENSE                        # MIT
└── README.md                      # This file
```

**The starter skills:**

- **`setup`** — one-time onboarding + first-dive analysis (12-month velocity baseline, goal reality check).
- **`morning-pull`** — daily plan generator. 30-second briefing.
- **`evening-push`** — end-of-day capture. Updates context, queues tomorrow.
- **`weekly-status`** — Friday report. Shareable summary + weekly housekeeping.
- **`cycle-time`** — on-demand read on how fast work actually moves. Separates *your* work time from *waiting on someone else* time, which is usually where the calendar really goes.

**The three docs you fill in over time:**

These start as skeletons of prompts, not blank files. You can't write them cold — they come from noticing what you keep asking the assistant for. Leave them alone for the first couple of weeks; Claude reads the prompts and will ask about the gaps as they come up.

- **`METHODOLOGY.md`** — what your work is *for* and how you judge it. The highest-leverage file in the repo once it's filled in: it's what lets the assistant prioritize the way you would instead of asking every time.
- **`ROADMAP.md`** — the sequenced backlog. Carries intent that a ticket list doesn't.
- **`TOOLING.md`** — dated log of reusable things you build. Doubles as the evidence trail when a goal says "improve process and tooling."

**The file structure:**

`context/` holds live state — read every session. `memory/` holds rolling history — hot (this week) read every session, cold (older) read only when reviewing. The split is the architectural insight: a new Claude session only needs two small JSON files to know what's happening this week. Everything else is supplemental.

## What's not included

- **No credentials.** All auth goes through your Claude client's connector flow. The repo never sees API keys.
- **No personal data.** Context and memory files start empty.
- **No tracker-specific schema lock-in.** Skills reference your tracker via `query_config` captured during setup.

## License

MIT. Use it however you want.
