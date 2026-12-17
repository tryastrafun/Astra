<img width="1672" height="941" alt="750db69a-a15c-4dba-a178-d7201290a13f" src="https://github.com/user-attachments/assets/7c9f7328-2157-4a44-ad98-caee2a7c7733" />


# Astra (tryastra.fun)

Next.js App Router frontend for Astra 6.3.

## Local

```bash
cp .env.example .env.local
# set OPENAI_API_KEY + HELIUS_API_KEY
npm install
npm run dev
```

## Deploy on Netlify (important)

Do **not** drag-and-drop this source folder as a static upload. Next.js needs a real build (App Router + `/api/*`).

### Option A — Git (recommended)
1. Push `astra/frontend` (or the repo) to GitHub/GitLab.
2. Netlify → Add new site → Import from Git.
3. **Base directory:** leave blank if the repo root *is* this folder; otherwise set it to `astra/frontend`.
4. Build command: `npm run build` (from `netlify.toml`).
5. Publish directory: `.next` (adapter handles the rest).
6. Add env vars from `.env.example` in Site settings → Environment variables.
7. Deploy.

### Option B — CLI
```bash
npm i -g netlify-cli
netlify login
netlify init
netlify env:set OPENAI_API_KEY "..."
netlify env:set HELIUS_API_KEY "..."
netlify deploy --build --prod
```

Site: https://tryastra.fun · X: https://x.com/tryastrafun
