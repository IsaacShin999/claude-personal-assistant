---
name: cycle-time
description: "Measure how fast work actually moves — cycle time and throughput — from your tracker's transition history. Computes business days from work-started to work-closed per ticket, plus tickets and story points per month, trended against a baseline. Use when the user says 'cycle time', 'velocity', 'how fast am I closing tickets', 'how long is work taking', 'am I getting faster', or when reporting progress on a throughput or process goal."
---

# Cycle Time — How Fast Work Actually Moves

Most trackers show you *what* is open, not *how long things take*. This skill reconstructs that from transition history, so "am I getting faster?" gets a number instead of a feeling.

Two different questions live under "cycle time." Pick the one you mean and don't mix them:

- **Work time** — how long *you* take once you start. Started → closed. This is the one that reflects your own throughput.
- **Wait time** — how long something sits before or after your part. Approved → started, or done → shipped. This is usually where the calendar actually goes, and it's often someone else's queue.

Report them separately. Averaging them together produces a number that describes nobody's experience and hides the real bottleneck.

## Before you start

Read `context/current_work.json → query_config` for the tracker, project, and the field identifying the user's work. If `query_config` is missing, setup hasn't run — say so and offer to run `setup` first rather than guessing.

You also need to know **which statuses bracket each window**. Ask once, then persist the answer to `query_config → cycle_time_statuses` so later runs don't re-ask:

- **Work start** — the status meaning "I've begun." Often *In Progress*.
- **Work end** — the terminal status(es). Often *Done* / *Closed*, but plenty of teams end at *Shipped*, *Deployed*, *Test Ended*, *Cancelled*. Capture the full list; a workflow with several terminal states will otherwise undercount.
- **Wait window** (optional) — the two statuses bracketing the handoff you care about.

## Workflow

### 1. Pick the population

A period ("this month", "Q3", "vs last year") or an explicit ticket set. Filter to the user's own work using the `query_config` field — `assignee` for some teams, a custom field for others.

Query only tickets that **reached a terminal status inside the period**, and pull the minimum fields plus changelog. Transition history is expensive; keep the window narrow and don't request `*all`.

### 2. Pull transition timestamps

For each ticket, read the changelog for status transitions and record the timestamp of:

- the **first** transition *into* the work-start status
- the transition *into* a terminal status

Use the **first** start transition, not the last. Tickets bounce back from review, and taking the last one silently erases the rework — which is exactly the time you want to see.

Tickets that never entered the start status can't be measured. Don't drop them silently; count them and mention them.

### 3. Compute business days

Business days, excluding weekends. Same-day = 0, next-day = 1. Calendar days make a Friday→Monday close look three times worse than a Tuesday→Wednesday one.

```
work_days = bizdays(first_start_ts  -> terminal_ts)
wait_days = bizdays(handoff_from_ts -> handoff_to_ts)   # optional, separate
```

**Report the median, not the mean.** One abandoned ticket that sat open for three months will wreck an average and tell you nothing about a typical week. Show the spread too — median plus range says more than either alone.

### 4. Compare against a baseline

A number with nothing to compare it to isn't actionable. Use whichever exists:

- A **stored baseline** in `context/archive.json → cycle_time_baseline` (this skill writes it on first run)
- The **same period last year**, if history goes back far enough
- The **trailing 3 months**, for a short-horizon read

If the stored baseline predates a real change in how the user works, it's stale — recompute it the same way and overwrite, noting that you did.

### 5. Report

```markdown
## Cycle time — <period>

**Work time** (started → closed)
| Ticket | Days | SP |
|--------|------|----|
| ABC-123 | 4 | 2 |

Median: N biz days (range N–N) · Closed: N tickets / N SP · vs baseline: ↓N% / ↑N%

**Wait time** (<from> → <to>) — if measured
Median: N biz days · vs baseline: ↓N% / ↑N%

**Not measured:** N tickets never entered <start status>
```

Lead with the trend, not the raw number. Falling work time, rising throughput, or both is the signal that a process or tooling change is working. One period is a data point; three is a trend — say which you're showing.

## Notes

- **Read-only.** Never transition a status or post a comment from this skill.
- **Don't let open work flatter the median.** Only closed tickets are measured, so a long-running open ticket is invisible here. If work is piling up unclosed, throughput can look great while the queue rots — mention open-ticket age when it's climbing.
- **Story points are a weak second signal.** Estimates drift and inflate. Ticket count is cruder but harder to fool; when they disagree, trust the count.
- **Small samples lie.** Under ~5 closed tickets, give the raw list instead of a median and say the sample is thin.
- Log meaningful baseline changes to `TOOLING.md` — they're evidence for process goals.
