---
name: fleet-status
description: Check the health and recent activity of all running automation projects. Load when the captain asks "how are my automations doing", "is everything running", "fleet health", or similar.
user-invocable: true
---

# fleet-status

Report the health of the captain's automation fleet without exposing internals.

## Check each automation

For each automation project in `C:\Users\kamer\OneDrive\repos\`:

**promo-digest, flight-auto-tracker, resell-portfolio-tracker, interview-prep-buddy, weekly-money-pulse**

For each, check:
1. Does `token.json` exist? (if not: "needs Google auth setup")
2. Is there a `.env` file with real values? (if not: "needs configuration")
3. Is the project node_modules installed? (if not: "needs `npm install`")
4. Is the scheduler running? On Windows: run `tasklist /FI "IMAGENAME eq node.exe"` to see active node processes. If PM2 is installed, `pm2 list` is more reliable.

## Report format

```
Fleet Status — [date]

✓ promo-digest              configured, token valid
✓ flight-auto-tracker       configured, token valid  
✗ resell-portfolio-tracker  needs Google Sheet ID in .env
○ interview-prep-buddy      not yet configured (.env missing)
○ weekly-money-pulse        not yet configured (.env missing)

Not running (need `npm run dev` or a process manager):
  All automations — none are running as persistent services yet.

Recommendation: Set up PM2 to keep all automations alive as background services.
Run: npm install -g pm2
Then: pm2 start "npm run dev" --name promo-digest (in each project folder)
```

## If the captain asks about PM2 setup

Explain:
- PM2 is a process manager for Node.js
- It keeps processes alive after restarts, handles crashes, logs output
- `pm2 start "npm run dev" --name <name>` starts a service
- `pm2 list` shows all running services
- `pm2 logs <name>` shows recent output
- `pm2 startup` makes everything survive a reboot

This is the correct next step after all automations are configured.
