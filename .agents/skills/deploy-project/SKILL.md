---
name: deploy-project
description: Deploy a Node.js or Next.js project from the fleet to Railway or Render for persistent hosting. Load when the captain wants to "deploy", "host", or "put online" one of the projects.
user-invocable: true
---

# deploy-project

Help the captain deploy a project from the fleet to a cloud host.

## Determine what kind of project

- **Life automation (Node.js cron daemon):** promo-digest, flight-auto-tracker, resell-tracker, etc. → Deploy to Railway (persistent background process)
- **Web app (Next.js):** cocktail-meal-pairing, pokemon-battle-analyzer, etc. → Deploy to Vercel (zero config for Next.js)
- **Full-stack with database:** trivia-arena, game-deal-tracker, chess-analytics → Deploy to Railway (supports Postgres + Redis add-ons)

## For Railway (automations + full-stack)

Tell the captain:
```
1. Go to railway.app → sign in with GitHub
2. "New Project" → "Deploy from GitHub repo" → select <repo-name>
3. Railway auto-detects Node.js and runs `npm start`
4. Go to "Variables" tab → add all vars from your .env file
   (GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, ANTHROPIC_API_KEY, etc.)
5. For the Google token: you need to run `npm run setup` locally first,
   then copy the contents of token.json into a GOOGLE_TOKEN env var,
   and update the auth file to read from that var when token.json doesn't exist.
   (The auth file is `auth.ts` in most projects, `gmail.ts` in promo-digest.)
6. Click "Deploy" — Railway gives you a URL and keeps the process alive 24/7.
```

## For Vercel (Next.js web apps)

Tell the captain:
```
1. Go to vercel.com → sign in with GitHub
2. "New Project" → import <repo-name>
3. Vercel auto-detects Next.js — click Deploy
4. Add env vars in Project Settings → Environment Variables
5. Your app is live at <name>.vercel.app
```

## Important note about Google OAuth in production

The automations use a local `token.json` for Google auth. In production (Railway):
- The token can't be stored as a file (ephemeral filesystem)
- It needs to be stored as an environment variable or in a database
- Before deploying, flag this to the captain: "The Google token setup needs a small code change for production hosting. Want me to add that to a crewmate brief?"

This is a known pre-deploy step — create a ship task for it rather than doing it inline.
