# cron-post

Public scheduler that runs the same command as your Mac:

```bash
bun run post:social -- --force --once
```

inside private `ai-influencer`, using your **shared** `social-poster` service (not copied into ai-influencer).

## How it works

1. Actions checks out **ai-influencer** (PAT).
2. Actions checks out shared **social-poster** (`SOCIAL_POSTER_REPO`).
3. Writes Buffer / Cloudinary / platforms from secrets.
4. Runs `bun run post:social -- --ci --force --once --push-posted` with `SOCIAL_POSTER_DIR` pointed at the checked-out service (same as local `moduleDir`, just a CI path).
5. On success, moves to `storage/posted/` and pushes back to ai-influencer.

## Required secrets

| Secret | Description |
|--------|-------------|
| `AI_INFLUENCER_TOKEN` | PAT with **Contents: Read and write** on `ai-influencer`, and **Contents: Read** on `social-poster` |
| `SOCIAL_POSTER_REPO` | `owner/repo` of the shared social-poster GitHub repo |
| `BUFFER_API_KEY` | Buffer API key |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `PLATFORMS_JSON` | Full JSON of ai-influencer `config/platforms.json` |

Optional: `SOCIAL_POSTER_TOKEN` if the main PAT cannot read social-poster.

Local helpers: `.env` / `.env.example` (`.env` is gitignored).

## Local posting (Mac)

Uses `config/social-posting.json` → `moduleDir: /Users/big-hermes/Desktop/services/social-poster`:

```bash
cd /path/to/ai-influencer
bun run post:social -- --force --once
```
