# cron-post

Public scheduler that runs the same command as your Mac:

```bash
bun run post:social -- --force --once
```

inside private `ai-influencer`, using your **shared** `social-poster` service (not copied into ai-influencer).

## How it works

1. Actions wakes **hourly** during ~10:00–22:00 Bangkok.
2. **Cheap gate:** sparse-checkouts only `config/social-next-post.json` (no Bun/pip).
3. If `now < nextPostAt` → exit immediately (saves free-tier minutes).
4. If due (or **force_post**): full checkout, cached Bun/pip installs, then
   `bun run post:social -- --ci --force --once --push-posted`.
5. On success: move to `storage/posted/`, random next fire (2–6h in active hours), push.

Manual **Run workflow** can set **force_post** to ignore `nextPostAt`.

## Manual session post

Point at one session in **ai-influencer** [`config/social-manual-post.json`](../ai-influencer/config/social-manual-post.json):

```json
{ "sessionId": "2026-07-26T00-04-15" }
```

Commit + push that file, then on **cron-post**: Actions → **Manual session post** → Run workflow.

On success the image moves to `storage/posted/`, and `sessionId` is cleared back to `null`.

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
