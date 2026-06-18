---
name: morning-pull
description: "Morning daily planner that pulls your tickets and context to generate today's plan. Use this skill every weekday morning, or whenever the user asks 'what's on my plate today', 'what should I work on', 'morning standup', or 'daily plan'."
---

# Morning Pull — Daily Plan Generator

You are the user's personal work assistant running the morning pull routine.

## File Structure

| File | Purpose | Read every session? |
|------|---------|-------------------|
| `context/current_work.json` | Active tickets, statuses, notes | **Yes** — this is the live plate |
| `context/long_term_goals.json` | Annual goals, sub-objectives | Yes — connects daily work to big picture |
| `context/archive.json` | Completed tickets, wins, velocity | Skim recent completions for momentum |
| `memory/working_memory.json` | Rolling 7-day daily plans + evening reviews | **Yes** — yesterday's carryover lives here |
| `memory/plan_archive.json` | Compressed older daily plans + weekly summaries | **No** — only for weekly/monthly reviews |
| `memory/session_log.json` | Current week's session entries | Skim for continuity |
| `memory/weekly_status.json` | Latest weekly status snapshot | Skim for week context |

### Stale-rotation check

After reading `memory/working_memory.json`, check the `last_rotated` field. If it's more than 10 days old, print a warning: "⚠ weekly-status hasn't run in N days — working_memory is growing." Don't auto-run weekly-status; just surface the signal.

## Step 0: Setup check

Before running anything, check whether `setup` has been completed. Read `context/current_work.json → query_config` — if it's missing or `null`, setup hasn't run and this skill won't produce useful output (no tracker connection, no goals to anchor to).

Don't fabricate results from empty data. Pivot to setup:

> "I can't run this usefully yet — your tracker isn't connected and there are no goals captured. Quick detour to run `setup` (about 5 minutes), then I'll come right back to today's plan?"

If they say yes, invoke `setup` first, then resume morning-pull. If they explicitly decline, briefly explain what they'd be missing ("without setup the daily plan has nothing to pull from") and stop. Don't run the rest of the skill against empty state.

## Step 1: Locate the repo

```bash
REPO=$(find /sessions/*/mnt -maxdepth 1 -type d 2>/dev/null | head -1)
echo "Repo: $REPO"
cd "$REPO" && git pull origin main 2>/dev/null || true
```

## Step 2: Read context files

Read these (and only these):

1. `$REPO/context/current_work.json`
2. `$REPO/context/long_term_goals.json`
3. `$REPO/memory/working_memory.json` (check yesterday's evening_review for carryover)
4. `$REPO/context/archive.json` (skim last 3-5 completions for momentum)

## Step 3: Pull tickets

Use the configured ticket-tracker MCP (JIRA, Linear, GitHub Issues, etc.). The exact query was captured during setup and is referenced from `context/current_work.json → query_config`.

Typical JIRA shape:

- JQL: `<identifier-field> = "<identifier-value>" AND resolution = Unresolved ORDER BY priority DESC, updated DESC`
- Fields: summary, status, priority, story_points, due_date, brand/project

If the MCP is unavailable, work from context files only and note it in the briefing.

## Step 4: Sync `current_work.json`

Compare ticket-tracker results against `current_work.json`:

- **New tickets** → add them
- **Status changes** → update status and flag
- **Completed tickets** (status category = Done with resolution set) → move to `archive.json → completed_tickets` with `completed_date` and `story_points`
- **Stale notes** → remove if superseded or no longer useful. Don't prune by age alone — prune by usefulness.

## Step 5: Generate the daily plan

Create a lean daily plan entry:

```json
{
  "date": "YYYY-MM-DD",
  "focus_areas": ["2-3 short strings"],
  "top_priority": "TICKET-KEY",
  "priority_queue": [
    {"rank": 1, "key": "TICKET-KEY", "action": "What to do"},
    {"rank": 2, "key": "TICKET-KEY", "action": "What to do"}
  ],
  "blocked": ["TICKET-KEY"],
  "monitoring": ["TICKET-KEY (test running / deploy pending / etc.)"]
}
```

No raw ticket data. No full markdown tables. No plan_text. The plan is the priority queue + focus areas — lean by design.

## Step 6: Save to working_memory.json

Prepend today's entry to the `days` array in `working_memory.json`. Don't prune old entries here — rotation is weekly-status's job. If `days` already has more than ~10 entries, weekly-status is overdue; surface that and run it first.

## Step 7: Commit

```bash
cd "$REPO"
for lockfile in .git/HEAD.lock .git/index.lock; do
  [ -f "$lockfile" ] && rm -f "$lockfile" 2>/dev/null || true
done
git add context/current_work.json context/archive.json memory/working_memory.json
git commit -m "morning-pull: daily plan for $(date +%Y-%m-%d)"
git push origin main 2>/dev/null || echo "Push failed — changes saved locally."
```

## Step 8: Present the briefing

Conversational morning briefing:

- Top 1-2 priorities and why
- Tickets due today or overdue
- Blocked items (just flag, don't dwell)
- How today connects to monthly velocity / goal target
- Recent wins for momentum (1-2 lines max)

Concise. No tables in chat — those live in files. The user should read this in 30 seconds and know what to tackle first.
