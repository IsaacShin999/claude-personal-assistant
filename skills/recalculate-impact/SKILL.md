---
name: recalculate-impact
description: "Refreshes cumulative impact metrics across the wins archive — re-pulls source data from your connectors (analytics, experiment tool, revenue dashboard, etc.) and updates cumulative_stats in archive.json. Run after adding new wins, updating existing entries, or whenever the numbers need a refresh. Triggers: 'recalculate impact', 'refresh metrics', 'recalc wins', 'update revenue / conversion numbers'."
---

# Recalculate Impact

Re-pulls the source data for every entry in `archive.json → wins`, recomputes per-win and cumulative metrics, and writes the updated totals to `archive.json → cumulative_stats`.

This skill is generic — it adapts to whatever metric your wins are measured in (revenue, conversion lift, engagement, retention, etc.) based on what's in `wins[*].metric_type` and the connector available for source data.

## Step 0: Setup check

Before running anything, check whether `setup` has been completed. Read `context/current_work.json → query_config` — if it's missing or `null`, setup hasn't run yet. The user might also reach for this skill before they've logged any wins.

Two empty-state cases to handle distinctly:

1. **Setup not done.** Pivot: "Setup needs to run first — I need a tracker connection before I can refresh source metrics. Quick detour, then this comes back useful?" Offer to invoke `setup`. If declined, stop.
2. **Setup done but no wins logged yet.** Different empty-state. Don't push setup — instead say: "There's nothing in `archive.json → wins` yet to recalculate. Log a win first (via evening-push or directly), then come back here." No skill body runs.

## Step 1: Locate the repo and read current wins

```bash
REPO=$(find /sessions/*/mnt -maxdepth 1 -type d 2>/dev/null | head -1)
echo "Repo: $REPO"
```

Read `$REPO/context/archive.json → wins`.

## Step 2: Identify the source connector

Each win should carry a `source` field telling you which connector / API to pull from. Common shapes:

- `"source": {"type": "vwo", "campaign_id": "..."}`
- `"source": {"type": "optimizely", "experiment_id": "..."}`
- `"source": {"type": "mixpanel", "report_id": "..."}`
- `"source": {"type": "stripe", "metric": "mrr", "period": "..."}`
- `"source": {"type": "manual", "computed_at": "YYYY-MM-DD"}` — no live source, skip refresh

Group wins by source type. For each non-manual group, confirm the matching MCP connector is available.

## Step 3: Re-pull source data per win

For each win with a live source, call the connector to fetch fresh metric data. The exact call depends on the connector:

- **VWO** — `fetch_campaign_report_tool` with the campaign ID, extract metric of interest (RPV, CVR, etc.)
- **Optimizely** — equivalent report fetch
- **Analytics tools** — fetch the relevant metric for the win's time window
- **Stripe / payments** — fetch MRR / revenue figures

Capture into a working struct per win:

```json
{
  "win_id": "...",
  "source_data": { /* raw connector response */ },
  "metric_value": <number>,
  "metric_lift": <number, vs control or baseline>,
  "sample_size": <number>,
  "fetched_at": "<today>"
}
```

If a connector call fails or returns insufficient data (e.g., <100 samples for a stat-sig metric), mark the win `"insufficient_data": true` and exclude from totals.

## Step 4: Categorize and compute per-win impact

For each win, categorize and compute downstream metrics. Generic pattern:

- **Positive impact** — metric_lift > 0 (contributes to cumulative)
- **Negative impact** — metric_lift < 0 (counted separately)
- **Flat / no data** — excluded from positive cumulative, included in totals

For revenue / value-style metrics, compute a projected period impact:

```
period_impact = metric_lift * traffic_or_volume * period_length
conservative_estimate = period_impact * 0.70  (30% haircut for noise / seasonality)
```

For percentage-lift metrics (CVR, engagement), keep the lift as-is — no extrapolation, just track the value.

## Step 5: Update each win's metrics inline

For each win in `archive.json → wins`, write back the fresh values:

```json
{
  "id": "win_NNN",
  "title": "...",
  "source": {...},
  "metric_type": "revenue | cvr | engagement | retention | ...",
  "metric_value": <fresh number>,
  "metric_lift": <fresh number>,
  "sample_size": <fresh number>,
  "fetched_at": "<today>",
  "notes": "..."
}
```

Don't blow away `notes` — those are author-written context. Just refresh the numeric fields.

## Step 6: Compute cumulative stats

Write to `archive.json → cumulative_stats`:

```json
{
  "cumulative_stats": {
    "total_wins": N,
    "positive_impact_count": N,
    "negative_impact_count": N,
    "flat_or_no_data_count": N,
    "by_metric_type": {
      "revenue": {"sum_period_impact": N, "sum_conservative": N},
      "cvr": {"average_lift_pct": N},
      "engagement": {"average_lift_pct": N}
    },
    "by_source_type": {
      "vwo": N,
      "optimizely": N,
      "manual": N
    },
    "calculation_method": "Short description of the formula used",
    "last_recalculated": "<today>"
  }
}
```

Strip stale fields from prior runs that no longer apply.

## Step 7: Commit

```bash
cd "$REPO"
git add context/archive.json
git commit -m "recalculate-impact: refresh metrics for $(date +%Y-%m-%d)"
git push origin main 2>/dev/null || echo "Push failed — changes saved locally."
```

## Step 8: Present the summary

Conversational summary:

- How many wins were refreshed, how many had insufficient data
- Top 3 wins by impact (sorted desc by metric_value or period_impact)
- Anything that changed materially since last recalculation
- Cumulative totals (with the calculation method so the user understands the number)

Skip raw data dumps. The detail lives in `archive.json` — surface what's interesting and let the user dig in if they want.

## Notes

- If your wins don't have a `source` field yet (early days), this skill will still produce cumulative_stats from whatever static metric_value / metric_lift fields are already in the wins. Useful for hand-logged wins before you've wired up an analytics MCP.
- Each connector has its own quirks (sample-size thresholds, sig-test methods, etc.). Capture connector-specific logic in `memory/user_profile.md → metric_notes` so this skill behaves consistently across runs.
