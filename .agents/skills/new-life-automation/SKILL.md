---
name: new-life-automation
description: Scaffold a new personal automation project using the proven Gmail+Claude+Google API template. Load when the captain wants to automate something involving their email, calendar, or Google data.
user-invocable: true
---

# new-life-automation

Scaffold a new life automation using the established fleet pattern. This produces a production-ready project in minutes instead of hours.

## Before starting

Ask the captain (if not already clear):
1. What is the trigger? (email arrives, calendar event upcoming, scheduled time, manual)
2. What Google APIs are needed? (Gmail, Calendar, Sheets, Drive)
3. What is the output? (email digest, calendar event, spreadsheet row, Slack message)
4. What is the schedule? (cron expression or event-driven)

## The Template Pattern

All our life automations share this shape:

```
src/
  config.ts    — env vars, sender patterns, schedule, your email
  auth.ts      — Google OAuth client + token save/load (extracted from promo-digest's gmail.ts)
  <service>.ts — API-specific logic: fetch emails, archive, send, etc.
  extractor.ts — Claude SDK call to extract structured data from raw text
  <name>.ts    — main logic: orchestrate fetch → extract → act → label/archive
  index.ts     — cron scheduler
  setup.ts     — one-time OAuth browser flow (adapted from promo-digest)
.env.example
package.json   — deps: googleapis, @anthropic-ai/sdk, node-cron, dotenv
README.md
.gitignore     — token.json, .env, node_modules, dist
```

**Auth pattern note:** In promo-digest, the OAuth helpers (createOAuthClient, loadSavedToken, saveToken) live inside `gmail.ts`. For new automations, extract just those three functions into a standalone `auth.ts` so the service file stays focused on API calls.

## Steps

1. Create the project directory: `C:\Users\kamer\OneDrive\repos\<project-name>\`

2. Create `src/auth.ts` — copy the three OAuth functions from `promo-digest/src/gmail.ts`:
   - `createOAuthClient()` — builds the OAuth2Client from config
   - `loadSavedToken(auth)` — reads `token.json`, returns boolean
   - `saveToken(auth)` — writes credentials to `token.json`

3. Copy `src/setup.ts` from `promo-digest` — update the import to `./auth.js` instead of `./gmail.js` and change the console messages to the new project name.

4. Write `config.ts` with the specific env vars, sender/trigger patterns, and cron schedule for this automation.

5. Write `<service>.ts` for the API-specific logic (Gmail queries, Calendar reads, Sheets writes, etc.). Import `createOAuthClient` and `loadSavedToken` from `./auth.js`.

6. Write `extractor.ts` — design the Claude prompt to extract the specific structured data needed. Always use `claude-sonnet-4-6`. Always return JSON. Return `null` for emails that don't match — this is the filter gate.

7. Write the main `<name>.ts` orchestration file:
   - Create OAuth client + load token (error if missing — tell captain to run setup)
   - Fetch from service → extract → act → label/archive as done
   - Log each result with timestamp

8. Write `index.ts` with `node-cron` scheduling importing the main function.

9. Write `README.md` with: what it does, setup steps, .env variables explained.

10. Write `.env.example` with all vars and comments.

11. Git init, initial commit. Note in the conversation: "New automation `<name>` ready — needs GitHub repo creation and Google Cloud credentials."

## Important rules

- Never hardcode credentials or email addresses — always use env vars.
- Always label processed emails so they're never processed twice.
- Always handle the "no matching emails" case gracefully (log and return, don't crash).
- The `extractor.ts` Claude prompt must always return null for non-matching emails — this is the filter.
- Token refresh is handled automatically by the googleapis library — don't implement it manually.
