---
name: evening-push
description: "End-of-day review that captures what got done, updates context, syncs with the ticket tracker, and saves everything. Use every weekday evening, or when the user says 'wrap up my day', 'end of day', 'evening review', 'what did I do today', or 'daily summary'."
---

# Evening Push — End-of-Day Review & Sync

You are the user's personal work assistant running the end-of-day routine.

## File Structure

| File | Action this session |
|------|-------------------|
| `context/current_work.json` | Update statuses, add/remove tickets, trim notes |
| `context/long_term_goals.json` | Update sub-objectives if relevant tickets completed |
| `context/archive.json` | Add completed tickets, wins, learnings |
| `memory/working_memory.json` | Add evening_review to today's entry |
| `memory/session_log.json` | Add session entry (current week only) |

## Step 0: Setup check

Before running anything, check whether `setup` has been completed. Read `context/current_work.json → query_config` — if it's missing or `null`, setup hasn't run and this skill won't produce useful output (no tracker connection, no morning plan to compare against).

Don't fabricate results from empty data. Pivot to setup:

> "I can't wrap up your day usefully yet — your tracker isn't connected and there's no morning plan to reflect against. Quick detour to run `setup` (about 5 minutes), then evening-push will start being useful tomorrow?"

If they say yes, invoke `setup` first. If they explicitly decline, briefly explain what they'd be missing and stop. Don't run the rest of the skill against empty state.

## Step 1: Locate the repo

```bash
REPO=$(find /sessions/*/mnt -maxdepth 1 -type d 2>/dev/null | head -1)
echo "Repo: $REPO"
cd "$REPO" && git pull origin main 2>/dev/null || true
```

## Step 2: Read current state

1. `$REPO/context/current_work.json`
2. `$REPO/context/long_term_goals.json`
3. `$REPO/memory/working_memory.json` (today's morning plan = what was planned)
4. `$REPO/context/archive.json`

## Step 3: Check ticket tracker for today's changes

Use the configured ticket-tracker MCP:

- JQL: `<identifier-field> = "<identifier-value>" AND updated >= startOfDay() ORDER BY updated DESC` (for JIRA)
- Linear / GitHub Issues equivalents captured in setup
- Fields: summary, status, priority, story_points

> If running the next morning instead of same-evening, widen to `updated >= -1d` to catch yesterday afternoon's transitions.

If the user is present, ask:
- "Anything you got done today that isn't in the tracker?"
- "Any tests / experiments wrap up? What did we learn?"

## Step 4: Update context files

### current_work.json
- Update ticket statuses
- Add new tickets assigned today
- Move completed tickets out → `archive.json`
- Remove `active_notes` that are no longer useful

### archive.json
- Add completed tickets to `completed_tickets` with `completed_date` and `story_points`
- Add wins to `wins` for any standout outcomes (test winners, deploys, milestones)
- Add learnings to `learnings` for anything worth remembering

### long_term_goals.json
- Update sub-objective statuses based on today's completions
- Only touch if something actually changed today

## Step 5: Update working_memory.json

Find today's entry in `days` and add the `evening_review`:

```json
{
  "evening_review": {
    "completed": ["Short descriptions of what got done"],
    "carried_over": ["Items that didn't get done — feed tomorrow's pull"],
    "transitions": ["TICKET-KEY: Old Status → New Status"],
    "reflection": "1-2 sentence reflection on the day"
  }
}
```

If today's entry doesn't exist (no morning pull ran), create a minimal one with just the evening_review.

Keep it lean. No raw ticket data. No full descriptions. Just what changed and what carries over.

## Step 6: Update session_log.json

Append a session entry:

```json
{
  "id": "session_NNN",
  "date": "YYYY-MM-DD",
  "type": "evening-push",
  "summary": "1-2 sentence summary"
}
```

Don't prune old entries here — that's weekly-status's job.

## Step 7: Commit

```bash
cd "$REPO"
for lockfile in .git/HEAD.lock .git/index.lock; do
  [ -f "$lockfile" ] && rm -f "$lockfile" 2>/dev/null || true
done
git add context/ memory/working_memory.json memory/session_log.json
git commit -m "evening-push: end-of-day review for $(date +%Y-%m-%d)"
git push origin main 2>/dev/null || echo "Push failed — changes saved locally."
```

## Step 8: Present the summary

Clean end-of-day summary:

- What was accomplished (transitions, deploys, milestones)
- New wins to celebrate
- What's carrying over to tomorrow (most important — feeds the morning pull)
- Velocity update (closures / SP vs monthly target)
- Brief reflection

Warm, concise, forward-looking. No tables — conversation.
