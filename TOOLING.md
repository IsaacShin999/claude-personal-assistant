# Tooling & Process Log

A running log of the **reusable** things you build in this repo — shared helpers, scripts, new skills, conventions, tracker/analytics setup. Not one-off work product.

Add an entry whenever you ship something reusable. Each entry answers four questions: **when**, **what it does**, **where it lives**, and **which goal it serves**.

## Why bother

Two reasons, and the second is the one people underestimate:

1. **You stop rebuilding things you already built.** Six weeks later you won't remember that you already solved the login-state check, or where you put it.
2. **It's evidence.** When review season comes and a goal says "improve process and tooling," this file *is* the answer. A dated list of shipped tooling beats trying to reconstruct the year from memory. Skills like `weekly-status` can cite it directly.

## Format

Newest first. Keep entries short — a few lines each.

```markdown
## YYYY-MM-DD — Short name of the thing · <ticket ref, if any>
**What:** What it does and the problem it solves. Include the non-obvious gotcha if there was one —
that's the part worth remembering.
**Where:** Path in this repo, or where it lives if it's external (a dashboard, a tracker field, a saved query).
**Goal:** Which of your goals this serves.
```

## What counts

**Log it:**
- A shared helper other work will reuse
- A new skill, or a meaningful rewrite of one
- A script that automates something you were doing by hand
- A convention you've decided to follow from now on
- Analytics/tracker setup that unblocks a class of work — a new event, metric, custom field, or API access

**Skip it:**
- Routine work product (the ticket itself is the record)
- One-off scripts you won't run twice
- Anything already obvious from the file tree

---

<!-- Newest entries at the top. Delete this line and the example below once you have real entries. -->

## YYYY-MM-DD — (example) Shared login-state helper
**What:** One canonical `isLoggedIn()` check, replacing four slightly-different copy-pasted cookie reads
across the codebase — one of which had a substring-matching bug that misread the cookie. Exact-name
match now, with the cookie name as a parameter since it differs per environment.
**Where:** `src/_shared/is-logged-in.js`
**Goal:** Throughput — fewer copy-paste bugs, one place to fix.
