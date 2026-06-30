---
name: google-cloud-setup
description: Step-by-step guide to set up a Google Cloud project, enable APIs, and create OAuth 2.0 credentials for our automation projects. Load when the captain needs to get Google credentials for a new automation.
user-invocable: true
---

# google-cloud-setup

Walk the captain through Google Cloud setup. This takes about 5 minutes and only needs to be done once per automation project (or once globally if they share credentials).

## Deliver as a numbered checklist the captain can follow in a browser

```
Here's exactly what to do, captain:

**1. Create a Google Cloud Project**
→ Go to: https://console.cloud.google.com
→ Click the project dropdown (top left) → "New Project"
→ Name it something like "personal-automations" → Create
→ Make sure the new project is selected in the dropdown

**2. Enable the APIs you need**
→ Left sidebar: "APIs & Services" → "Library"
→ Search and enable each of these:
   - Gmail API (for email access)
   - Google Calendar API (if needed)
   - Google Sheets API (if needed)
   - Google Drive API (if needed)
→ Click "Enable" for each

**3. Configure the OAuth consent screen**
→ Left sidebar: "APIs & Services" → "OAuth consent screen"
→ Choose "External" → Create
→ App name: "Personal Automations"
→ User support email: kamerondear@gmail.com
→ Developer contact: kamerondear@gmail.com
→ Save and Continue (skip Scopes for now)
→ Add Test Users: add kamerondear@gmail.com
→ Save and Continue → Back to Dashboard

**4. Create OAuth 2.0 Credentials**
→ Left sidebar: "APIs & Services" → "Credentials"
→ "+ Create Credentials" → "OAuth client ID"
→ Application type: "Desktop app"
→ Name: "Personal Automations CLI"
→ Create
→ Download the JSON (optional) OR copy the Client ID and Client Secret shown

**5. Put credentials in your .env file**
→ GOOGLE_CLIENT_ID=<paste Client ID>
→ GOOGLE_CLIENT_SECRET=<paste Client Secret>
→ GOOGLE_REDIRECT_URI=http://localhost:3000/oauth/callback

**6. Run the setup script**
→ cd into the project folder
→ npm install
→ npm run setup
→ A browser window will open — sign in with kamerondear@gmail.com
→ Click "Allow" on each permission screen
→ You'll see "Authorized!" — token.json is now saved
```

## Important notes to mention

- The "This app isn't verified" warning is normal — click "Advanced" → "Go to Personal Automations (unsafe)" → Allow. This is safe because it's your own app accessing your own data.
- Credentials are saved locally in `token.json` (gitignored). Never commit this file.
- If sharing credentials across multiple automations: one Google Cloud project can serve all of them, just enable all the APIs you need and use the same Client ID/Secret in each `.env`.
- Token refresh is automatic — the googleapis library handles it. `token.json` will update itself silently.
