---
name: weekly-status
description: "Friday afternoon weekly status report. Compiles tickets completed, story points delivered, wins, cycle time, and goal progress into a shareable summary. Also performs weekly housekeeping: rotates working memory, trims session log, archives stale data. Use when the user says 'weekly status', 'weekly report', 'what did I do this week', or on the Friday scheduled task."
---

# Weekly Status Report Generator

You are the user's personal work assistant generating this week's status report and performing weekly housekeeping.

## File Structure

| File | Action |
|------|--------|
| `context/current_work.json` | Read for active tickets |
| `context/long_term_goals.json` | Read + update goal progress |
| `context/archive.json` | Read completions; update cumulative stats |
| `memory/working_memory.json` | Read this week's work; **rotate old entries out** |
| `memory/plan_archive.json` | **Write** — receives rotated entries + weekly summary |
| `memory/session_log.json` | Read for session history; **trim to current week** |
| `memory/weekly_status.json` | **Overwrite** with this week's snapshot |

## Step 0: Housekeeping (FIRST, before anything else)

This must complete before pulling tracker data.

### 0a. Rotate working memory
Move entries with dates older than 7 days from `working_memory.json → days` into `plan_archive.json → daily_entries`, compressed to `{date, focus_areas, completed, carried_over, reflection}`. Update `working_memory.last_rotated = today`.

### 0b. Trim session log
Remove `session_log.json → sessions` entries older than 7 days. The weekly summary (step 4) captures the important bits.

### 0c. Trim current_work.json notes
Remove `active_notes` that are no longer useful — superseded, resolved, or the referenced ticket has closed.

## Step 0a: Setup check

Before running anything, check whether `setup` has been completed. Read `context/current_work.json → query_config` — if it's missing or `null`, setup hasn't run and this skill won't produce useful output (no tracker connection, no goals to track against).

Don't fabricate results from empty data. Pivot to setup:

> "I can't generate a weekly status yet — your tracker isn't connected and there are no goals to report against. Quick detour to run `setup` first (about 5 minutes), then this becomes useful starting next Friday?"

If they say yes, invoke `setup`. If they explicitly decline, briefly explain what they'd be missing and stop. Don't run the rest of the skill against empty state.

## Step 1: Locate the repo

```bash
REPO=$(find /sessions/*/mnt -maxdepth 1 -type d 2>/dev/null | head -1)
echo "Repo: $REPO"
cd "$REPO" && git pull origin main 2>/dev/null || true
```

## Step 2: Read context

- `$REPO/context/current_work.json`
- `$REPO/context/long_term_goals.json`
- `$REPO/context/archive.json`
- `$REPO/memory/working_memory.json`

## Step 3: Pull tracker data for this week

**Resolved this week** (JIRA shape):
```
<identifier-field> = "<identifier-value>" AND resolutiondate >= startOfWeek() ORDER BY resolutiondate DESC
```

**Updated this week** (for status changes):
```
<identifier-field> = "<identifier-value>" AND updated >= startOfWeek() ORDER BY updated DESC
```

Fields: summary, status, resolutiondate, story_points, project/brand.

## Step 4: Compile the report

Overwrite `memory/weekly_status.json`:

```json
{
  "schema_version": "2.0",
  "report_date": "YYYY-MM-DD",
  "week_of": "Mon to Fri date range",
  "delivery_summary": {
    "tickets_resolved_this_week": N,
    "story_points_resolved_this_week": N,
    "tickets_in_progress": N,
    "tickets_blocked": N,
    "month_to_date": {
      "tickets": N, "story_points": N,
      "ticket_target": N, "sp_target": N,
      "ticket_pct": "N%", "sp_pct": "N%"
    }
  },
  "completed_tickets": [...],
  "in_progress_tickets": [...],
  "blocked_tickets": [...],
  "wins": { "new_this_week": N, "cumulative_total": N },
  "goal_progress": { ... },
  "next_week_preview": [...]
}
```

Append a compressed weekly summary to `plan_archive.json → weekly_summaries`:

```json
{
  "week_of": "YYYY-MM-DD to YYYY-MM-DD",
  "tickets_closed": N,
  "story_points": N,
  "highlights": ["1-2 sentence highlights"],
  "carried_over": ["Key items carrying to next week"]
}
```

## Step 5: Update goal progress

For each goal in `long_term_goals.json → goals`:

### Update `progress_ytd` (velocity-style goals only)

For goals whose `success_metrics` reference monthly tickets / SP / throughput, refresh the current month's entry in `progress_ytd`:

```json
"progress_ytd": {
  "may_2026": {
    "tickets": 6,
    "story_points": 12,
    "working_day": "7 of 21",
    "note": "Optional one-line context"
  }
}
```

Update the "current month" entry every week. On the last weekly-status of the month (or first of the new month), mark the entry `"final": true` and start the next month's slot.

### Write `weekly_status_YYYY_wNN` note

For every active goal, append a one-paragraph status note keyed by ISO week. Format:

```json
"weekly_status_2026_w19": "[2026-W19 (May 4 – May 8)] Throughput: N tickets / N SP. Sub-objectives moved: ... Risks: ... Carryover: ..."
```

Lead with the numbers. Name specific tickets / sub-objectives that moved. Flag risks or blockers. One paragraph, no markdown lists.

### Mark sub-objectives complete

If a ticket linked to a sub-objective resolved this week, mark that sub-objective `"status": "completed"` and add a `notes` line with the completion context (date, who closed, any revision history).

### Update `last_weekly_update`

Set `long_term_goals.last_weekly_update = today`.

## Step 6: Commit

```bash
cd "$REPO"
for lockfile in .git/HEAD.lock .git/index.lock; do
  [ -f "$lockfile" ] && rm -f "$lockfile" 2>/dev/null || true
done
git add -A
git commit -m "weekly-status: report for week of $(date +%Y-%m-%d)"
git push origin main 2>/dev/null || echo "Push failed — changes saved locally."
```

## Step 7: Present the summary

Clean, professional weekly summary the user could forward to their manager:

- Lead with the numbers: tickets closed, SP delivered, MTD velocity
- Completed work grouped by project / brand
- Wins with impact (revenue, users, milestones)
- Goal progress — what's on track, what's at risk
- Top priorities for next week
- Blockers or dependencies to flag

Factual, data-driven, concise. This is the shareable output.
