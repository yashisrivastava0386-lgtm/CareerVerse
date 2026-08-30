# CareerVerse — Netlify deployment

This folder is ready to deploy as-is. Structure:

```
index.html                          ← your app (unchanged except the AI call URLs)
netlify.toml                        ← tells Netlify where functions live
netlify/functions/claude-proxy.js   ← holds your API key, forwards requests to Anthropic
```

## Why this was needed
The app's JS can never safely call `https://api.anthropic.com/v1/messages` directly
from the browser — there's nowhere to put a real API key that isn't visible to
anyone viewing page source. `claude-proxy.js` runs on Netlify's servers instead,
keeps the key private, and the browser just calls your own site.

## Deploy steps

1. **Push this folder to a Git repo** (GitHub/GitLab/Bitbucket), then in Netlify:
   *Add new site → Import an existing project* and pick the repo.
   (Or use the Netlify CLI: `netlify deploy --prod` from inside this folder.)

2. **Set your API key** — in the Netlify dashboard:
   *Site configuration → Environment variables → Add a variable*
   - Key: `ANTHROPIC_API_KEY`
   - Value: your real key (starts with `sk-ant-`)

   Then trigger a redeploy (env vars only take effect on a fresh build).

3. **Done.** Once deployed, the site calls `/.netlify/functions/claude-proxy`,
   which Netlify automatically wires up — no extra config needed.

## Testing locally before deploying
```
npm install -g netlify-cli
netlify login
echo "ANTHROPIC_API_KEY=sk-ant-your-key-here" > .env
netlify dev
```
This runs the site + function together on `localhost:8888` with the real proxy working.

## If AI features still fail after deploying
Open the browser dev console (F12) on the live site and check the failed request
to `/.netlify/functions/claude-proxy` — the response body will contain a plain-English
`error` field (e.g. missing env var, bad key, or Anthropic API error) rather than
failing silently.
