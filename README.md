# FitMatch SG

A static demo site for a Singapore personal-trainer marketplace: a landing page, an explore/listing page with tabs, search and an onboarding flow, and a login page. Plain HTML/CSS/JS — no build tooling required.

## Project structure

```
.
├── index.html                    Landing page
├── trainers.html                 Explore Personal Trainers (tabs, search, onboarding modal)
├── login.html                    Sign-in flow
├── vercel.json                   Clean URLs (/trainers, /login instead of *.html)
├── package.json                  Metadata only — there is no build step
├── .gitignore
└── .github/workflows/deploy.yml  Optional CI deploy via GitHub Actions
```

## Option A — Deploy with Vercel's Git integration (recommended, zero config)

This is the simplest path and needs no GitHub Actions at all:

1. Push this folder to a new GitHub repository:
   ```bash
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git branch -M main
   git push -u origin main
   ```
   (If you unzipped this project, a git repo with an initial commit is already set up — you only need to add the remote and push.)
2. Go to [vercel.com/new](https://vercel.com/new) and import the GitHub repository.
3. Vercel auto-detects it as a static site — no framework preset or build command needed. Click **Deploy**.
4. Every future push to `main` auto-deploys to production; every pull request gets its own preview URL. No secrets or extra setup required.

## Option B — Deploy via the included GitHub Actions workflow

Use this if you specifically want the deploy to run as a GitHub Actions workflow (e.g. to add checks before deploying, or keep deploys out of Vercel's own Git integration).

1. Create a Vercel project once, locally, so you have IDs to reuse:
   ```bash
   npm install --global vercel
   vercel login
   vercel link
   ```
   This creates a `.vercel/project.json` file containing `orgId` and `projectId`.
2. In **Vercel → Account Settings → Tokens**, create a token.
3. In your GitHub repo, go to **Settings → Secrets and variables → Actions** and add:
   - `VERCEL_TOKEN` — the token from step 2
   - `VERCEL_ORG_ID` — `orgId` from `.vercel/project.json`
   - `VERCEL_PROJECT_ID` — `projectId` from `.vercel/project.json`
4. If you used Option A's Git integration too, turn it off in **Vercel → Project Settings → Git** so you don't get duplicate deploys from both Vercel and the Action.
5. Push to `main` — the workflow in `.github/workflows/deploy.yml` builds and deploys to production automatically. Pull requests get a preview deployment.

## Local preview

No build step is needed; any static file server works:

```bash
npx serve .
```

Then open the printed local URL.

## Notes

- Trainer "photos" on the cards are hotlinked from `randomuser.me` for demo purposes. Swap `seedPhoto()` in `index.html` / `trainers.html` for real photos before using this in production.
- All content (trainer names, rates, stats) is placeholder copy for a fictional business and should be replaced with real data.
