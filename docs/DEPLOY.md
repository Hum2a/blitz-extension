# Deploy commands

All deploy scripts run from `blitz-extension/`. One-time Cloudflare login:

```bash
npx wrangler login
```

## Cloudflare Git builds (Workers connected to GitHub)

If Cloudflare runs `npm ci` on push, **`package-lock.json` must be committed** whenever `package.json` changes (e.g. after adding `wrangler`). Locally run `npm install`, then commit and push the updated lockfile.

The connected `blitz-license` Worker uses Cloudflare root directory `/` (this Git repository). Locally that is the clone root. The header above calls the same folder `blitz-extension/` because that is the directory name after clone. Dashboard commands do not pass `--config` or `--env`, so they read `wrangler.toml` in that root (`main` is `license-worker/src/index.js`, plus the production route and `LICENSE_KEYS` binding). `npm run deploy:license` uses that same file.

| Setting | Value |
|---------|--------|
| Root directory | `/` |
| Pull requests (not `master`) | Build `npm run build`, then `npx wrangler versions upload` |
| `master` | Build `npm run build`, then `npx wrangler deploy` |

`npm run build` is the extension popup build. It does not produce the license worker. Wrangler bundles `license-worker/src/index.js` in the deploy command. The dashboard still runs the extension build first, so a Vite failure fails this Worker check. `versions upload` uploads a Worker version and does not promote it onto `license.blitzai.online`.

**Admin / web** static sites use `deploy:admin` or `deploy:web` (build + upload assets) with their own `--config` paths.

## Cloudflare (Workers + static assets)

| Command | What it deploys | URL |
|---------|-----------------|-----|
| `npm run deploy:marketing` | Public landing page (`marketing-dist/`) | `https://blitzai.online` |
| `npm run deploy:license` | License validation API | `https://license.blitzai.online` |
| `npm run deploy:admin` | Admin dashboard (`admin-dist/`) | `https://admin.blitzai.online` |
| `npm run deploy:web` | Web workspace (`web-dist/`) | `https://app.blitzai.online` |
| `npm run deploy:cloudflare` | All of the above (license → marketing → admin → web) | — |

`deploy:admin` and `deploy:web` run a Vite build first. Admin needs `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in `.env` at build time.

## Supabase Edge Functions

| Command | Functions |
|---------|-----------|
| `npm run deploy:supabase` | `link-license`, `delete-account`, `admin-delete-user`, `admin-revoke-sessions`, `lemonsqueezy-webhook` |

Set secrets in the Supabase dashboard or via `npx supabase secrets set` (see [SYNC_AND_AUTH.md](SYNC_AND_AUTH.md)).

## Chrome extension

| Command | Output |
|---------|--------|
| `npm run pack` | Validated build + zip for Chrome Web Store |

Load unpacked from this folder at `chrome://extensions` during development (`npm run build`).

## Full stack refresh

```bash
npm run deploy:all
```

Runs `build:check` (extension) then `deploy:cloudflare`.

## Local dev (not deploy)

| Command | URL |
|---------|-----|
| `npm run marketing:dev` | http://localhost:3788 |
| `npm run admin:dev` | http://localhost:3790 |
| `npm run web:dev` | http://localhost:3789 |
| `npm run dev` | Extension watch build |

## Legacy aliases

These still work and point at the commands above:

- `deploy:worker`, `worker:deploy` → `deploy:license`
- `admin:deploy:cloudflare-workers` → `deploy:admin`
- `web:deploy:cloudflare-workers` → `deploy:web`
