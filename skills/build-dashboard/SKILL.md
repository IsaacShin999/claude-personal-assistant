---
name: build-dashboard
description: "Builds an adaptive live dashboard artifact that visualizes whatever the user has — velocity, goal progress, current work, project breakdown, design reviews, PR queues, etc. Reads context + memory + connected MCPs to decide the layout, then assembles a single-file HTML artifact via mcp__cowork__create_artifact. Use when the user says 'build dashboard', 'show me my dashboard', 'visualize my goals', 'goal progress chart', or as part of setup's step 7."
---

# Build Dashboard — Adaptive, Data-Driven Visualization

This skill assembles a Cowork artifact dashboard tailored to the user's actual data and role. The dashboard should feel global — usable by an engineer, a designer, a PM, or someone non-technical — because *what's on the dashboard* depends on what data the user has and what their role suggests they care about.

The skill is **opinionated about the principle** (adapt to the data), not the layout. You're building a custom dashboard each time, not filling in a fixed template.

## Step 0: Setup check

Before reading anything, check whether `setup` has been completed. Peek at `context/current_work.json → query_config` and `context/long_term_goals.json → goals`. If `query_config` is missing or `goals` is an empty array, setup hasn't run yet — there's nothing meaningful to visualize.

Don't try to render an empty dashboard. Pivot to setup:

> "I can't build a useful dashboard yet — no tracker connection, no goals to chart. Quick detour to run `setup` (about 5 minutes), then we'll come back here and build the dashboard against your real data?"

If they say yes, invoke `setup`, then resume. If they explicitly decline, briefly explain what they'd be missing and stop.

## Step 1: Read state + role

```bash
REPO=$(find /sessions/*/mnt -maxdepth 1 -type d 2>/dev/null | head -1)
```

Read:
- `$REPO/context/long_term_goals.json` — goals (structure + content varies — could be tight one-liners, could be paragraphs)
- `$REPO/context/current_work.json` — open tickets, `query_config`
- `$REPO/context/archive.json` — wins, completed history, velocity if populated
- `$REPO/memory/working_memory.json` — recent days, evening reviews
- `$REPO/memory/weekly_status.json` — latest weekly snapshot
- `$REPO/memory/user_profile.md` — name, role, connected tools

## Step 2: Decide what to show

This is the critical step. Don't reach for a template — look at what's actually there.

**Inventory the available data.** For each potential dashboard section, check whether the underlying data exists:

| Section candidate | Data needed | Skip if missing |
|---|---|---|
| Velocity over time | `archive.json` has resolved tickets with dates, OR tracker can query | yes — show nothing rather than fake numbers |
| Currently open | tracker `query_config` set + connector available | yes |
| Goal progress | `goals` array is non-empty | yes |
| Project breakdown | tickets carry `project` / `brand` field | yes — falls back to plain ticket list |
| Cycle time | tickets have both `created` and `resolutiondate` | yes |
| A/B test / experiment wins | `archive.json → wins` populated | yes |
| Today's focus | `working_memory.json` has a recent daily plan | yes |
| Recent reflection | most recent `evening_review.reflection` exists | yes |
| Latest weekly snapshot | `weekly_status.json` is populated | yes |
| PR queue | GitHub connector is wired up | yes |
| Design reviews | Figma connector is wired up | yes |
| Meetings today | Google Calendar connector is wired up | yes |

**Use the user's role as a tiebreaker** for what to lead with:

- **Engineer** → lead with velocity + current sprint + PR queue. Cycle time matters.
- **Designer** → lead with design reviews + Figma activity + project timeline. Less ticket-throughput emphasis.
- **PM / Manager** → lead with goal portfolio + team-wide velocity + risk flags (blocked tickets, overdue items). Less individual-ticket detail.
- **Marketer / Experimenter** → lead with experiment wins + active tests + revenue / lift impact.
- **Generalist or unknown role** → lead with goals + today's focus + open tasks.

The role determines emphasis, not content. If a section's data exists, include it; if it doesn't, drop it.

**Pick a layout that matches the data density.** A user with 8 goals + 50 open tickets + 3 connectors needs a multi-column grid with cards. A user with 2 goals + 5 tickets + no connectors needs a clean single-column flow. Don't pad with empty cards.

## Step 3: Ask the user to confirm before building

Use `AskUserQuestion` (single-select) to confirm the section list you came up with. Show them what you'd include and offer one or two alternative emphases. Example phrasing:

> "Based on your data + role, I'd build a dashboard with these sections: velocity, current sprint, goal progress, project breakdown, recent wins. Sound good, or want to emphasize something else?"

Options:
- **Looks good — build it**
- **Replace some sections** (then ask in chat what to swap)
- **Simpler — fewer sections**
- **Different role emphasis** (then ask which)

This is a check, not an interrogation. Keep it to one question.

## Step 4: Build the artifact

Use `mcp__cowork__create_artifact` with a single self-contained HTML page. Technical choices:

- **Chart.js** from CDN for any charts (velocity bars, cycle-time trend, breakdown pie).
- **Vanilla HTML/CSS** for everything else — no React, no Vue, no bundlers.
- **CSS custom properties** for theming so the dashboard matches Cowork's color palette. Reference variables: `--cowork-bg`, `--cowork-fg`, `--cowork-accent`. Provide fallbacks for standalone viewing.
- **`window.cowork.callMcpTool`** for any live tracker pulls — call on page load, cache results in module-level variables. Don't re-pull on every render.
- **`window.cowork.askClaude`** for narrative summaries ("explain this trend in plain language") — use sparingly; only where prose is genuinely more useful than a number.
- **`localStorage`** to persist user preferences (selected time range, expanded cards) across visits.
- **Goals: auto-tracked vs manual.** For each goal, decide whether it can be measured from tracker data (e.g., "ship 15 tickets/month" → live JQL count) or whether it's manual (e.g., "build a strong working relationship with the design team" → progress is sub-objective completion, baked in at build time). Auto goals refresh on every open; manual goals are baked plus a button that prompts Claude to update.

### Skeleton

```html
<style>
  :root {
    --bg: var(--cowork-bg, #0f1117);
    --surface: rgba(255,255,255,0.04);
    --surface2: rgba(255,255,255,0.08);
    --border: rgba(255,255,255,0.08);
    --text: var(--cowork-fg, #e1e4ed);
    --text2: rgba(225,228,237,0.6);
    --accent: var(--cowork-accent, #6c8aff);
    --green: #4ade80; --yellow: #fbbf24; --red: #f87171;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; background: transparent; color: var(--text); line-height: 1.5; }
  h1 { font-size: 20px; margin-bottom: 4px; }
  h2 { font-size: 13px; color: var(--text2); text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 12px; }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 16px; }
  .card { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 20px; }
  .stat { font-size: 26px; font-weight: 700; }
  .stat-label { font-size: 11px; color: var(--text2); text-transform: uppercase; margin-top: 2px; }
  .progress-bar { height: 6px; background: var(--surface2); border-radius: 3px; overflow: hidden; margin-top: 8px; }
  .progress-fill { height: 100%; background: var(--accent); transition: width 200ms ease; }
  .badge { font-size: 11px; padding: 2px 8px; border-radius: 4px; font-weight: 500; white-space: nowrap; }
  .badge-green { background: rgba(74,222,128,0.15); color: var(--green); }
  .badge-yellow { background: rgba(251,191,36,0.15); color: var(--yellow); }
  .badge-red { background: rgba(248,113,113,0.15); color: var(--red); }
  /* ... add more as needed for the chosen layout ... */
</style>

<h1 id="title">Dashboard</h1>
<div class="grid" id="root"></div>

<script type="module">
  // Baked data — manual goals, snapshot info from local JSONs read at build time
  const GOALS = /* baked from long_term_goals.json — preserve user's free-form prose if that's how they wrote them */;
  const RECENT_REFLECTION = /* baked from most recent working_memory.json evening_review.reflection */;

  // Live data — refreshed on every artifact open
  async function loadLive() {
    const [tickets, wins] = await Promise.all([
      window.cowork.callMcpTool('mcp__...searchJiraIssuesUsingJql', { jql: '<resolved JQL from query_config>', maxResults: 100 }),
      // ...other connector calls as needed...
    ]);
    return { tickets, wins };
  }

  function renderGoals(container) {
    container.innerHTML = GOALS.map(g => {
      const pct = computeProgress(g);
      return `<div class="goal">
        <div class="goal-header">${escapeHtml(g.title)}</div>
        <div class="goal-meta">${escapeHtml(g.description || '')}</div>
        <div class="progress-bar"><div class="progress-fill" style="width:${pct}%"></div></div>
      </div>`;
    }).join('');
  }

  // ... other render functions per section ...

  loadLive().then(data => {
    renderVelocity(document.getElementById('velocity-card'), data);
    renderCurrent(document.getElementById('current-card'), data);
    renderGoals(document.getElementById('goals-card'));
    // ... etc
  });
</script>
```

### Important — handling free-form goals

Some users will have entered goals as **multiple paragraphs of prose** (copy-pasted from a performance review or a planning doc). When rendering goals on the dashboard:

- **Don't try to parse the prose into a single sentence.** Show the full description (paragraphs intact) with a progress bar / status pill above or below it.
- **Use `sub_objectives` for the progress denominator** when the goal text doesn't yield a clean metric.
- If `progress_ytd` is populated (velocity-style goals), use it for the auto-tracked numbers and *also* show the prose as context.
- Prefer truthful representation over forcing structure. A goal that reads "Lead the customer-feedback initiative with engineering and design partners, ensuring monthly readouts and quarterly insights" should display that whole sentence, plus whatever progress markers exist.

## Step 5: Save and confirm

`mcp__cowork__create_artifact` with:
- `title`: snake_case identifier like `goal_velocity_dashboard` or `engineering_ops_dashboard` — make it specific so it shows up cleanly in artifact history.
- `loading_messages`: 2-3 short messages in the user's voice ("Pulling 12 months of ticket history" / "Crunching the numbers" / "Putting it together").
- `widget_code`: full HTML.

After it renders, tell the user how to come back to it (artifact header Reload button refreshes live data) and ask if any section needs adjusting. Use `mcp__cowork__update_artifact` for tweaks — preserves the artifact URL and any localStorage state.

## Step 6: Build, not just track

The dashboard is read-only by design. If the user wants to *change* what's on it (mark a goal sub-objective complete, log a new win, update a manual goal's progress), they can:

- Ask Claude in chat — "mark sub-objective N on goal 3 as complete" — and Claude edits the JSON, then re-renders the dashboard.
- Use the artifact's built-in "Update" buttons (sendPrompt calls) where you've wired them.

Both paths flow through chat. The dashboard is the **view**; chat is the **edit**.

## Notes

- **No fixed templates.** Each user gets a dashboard shaped by their data. Trust the role + data inventory in step 2.
- **No empty cards.** If a section's data isn't there, drop it. The dashboard should feel earned.
- **Adaptive layouts:** a one-goal user with no tracker connected should still get something useful (a clean goal-progress block + manual focus notes). A heavy power user should get a dense multi-section grid.
- **Free-form respect:** if the user wrote goals as paragraphs, show paragraphs. Don't squeeze prose into bullet points unless they asked for it.
- **Reload from inside** — the artifact's built-in Reload button re-runs the page, which re-pulls live data via `window.cowork.callMcpTool`. Encourage users to come back daily; it's a living view.
- **Connector failures** — if a connector call fails mid-render, show a clear inline error in that one card. Don't blow up the whole dashboard. Partial signal beats no signal.
