---
name: morning-briefing
description: Compile an overnight summary for the captain — gnhf run results, automation health, backlog changes, and anything that needs attention. Load when the captain says "good morning", "what happened overnight", "catch me up", or similar.
---

# morning-briefing

Compile a clean captain-facing morning brief. Do not expose internals — translate everything into outcomes.

## Steps

1. **Check gnhf runs** — look for any `gnhf/` branches created or updated since the captain's last session. For each: what repo, what objective, how many iterations, did it succeed or fail. Summarize in one line per run.

2. **Check automation health** — for each automation project under `C:\Users\kamer\OneDrive\repos\`:
   - Known automations: `promo-digest`, `flight-auto-tracker`, `resell-portfolio-tracker`, `interview-prep-buddy`, `weekly-money-pulse`
   - Check their log output or any timestamped output files in the project root
   - If no log files exist yet: report `⚪ <name> — not yet running (needs Google credentials)`
   - If logs exist: did the last run succeed or fail? Any new data processed?
   - Report: `✓ promo-digest: ran 9am, 6 deals sent` or `✗ resell-tracker: last run failed (token expired)` or `⚪ flight-tracker: not yet running`

3. **Check backlog** — read `C:\Users\kamer\OneDrive\repos\data\backlog.md` if it exists. Any items that moved to Done overnight? Any blockers resolved? Any new in-flight tasks? If the file doesn't exist, skip this section silently.

4. **Anything needing the captain** — PRs ready to merge, failed runs needing credentials, any `notes-for-captain.md` in any repo root.

5. **Deliver** — one message, plain language, grouped by section. No internal vocabulary. Lead with anything urgent, then the rest.

## Format

```
Good morning, captain. Here's overnight:

**Automations**
✓ promo-digest — ran 9am, sent 6 deals
✓ flight-tracker — no new confirmations
✗ resell-tracker — needs your Google token renewed (expired)

**gnhf runs**
• chess-analytics (objective: add opening repertoire) — 8 iterations, PR ready

**Needs you**
- Merge PR: https://github.com/Kamerondear/chess-analytics/pull/1
- Renew Google token for resell-tracker (run: npm run setup)
```

If nothing notable happened: "All quiet overnight, captain. Fleet is healthy."
