# Moltworker Deployment Anatomy — What Exactly Gets Deployed

## Two Pieces

### 1. Cloudflare Worker (edge proxy layer)

A small TypeScript app (~200KB) in the `src/` directory of `cloudflare/moltworker`. Built with Hono + React (Vite). Runs on Cloudflare's edge.

**What it does:**
- Routes HTTP/WebSocket requests into the container
- Serves the admin UI (React SPA)
- Handles Cloudflare Access JWT auth
- Manages device pairing approval
- Provides a CDP shim for browser automation (proxies to Cloudflare Browser Rendering)
- Manages R2 backup status display

**Cost:** Essentially nothing — included in Workers plan.

### 2. Docker Container (the actual OpenClaw runtime)

Built from `cloudflare/sandbox:0.7.0` base image. This is the heavy part.

**What's installed inside:**
- Node.js 22 (replaces base image's Node 20)
- pnpm (package manager)
- OpenClaw v2026.2.3 (`npm install -g openclaw`) — the full AI gateway
- rclone (for R2 backup/restore)
- One bundled skill: `cloudflare-browser` (CDP-based screenshots/video)

**Instance type:** `standard-1` — 1/2 vCPU, 4 GiB RAM, 8 GB disk

**Startup sequence (`start-openclaw.sh`):**
1. Restore config/workspace/skills from R2 via rclone (if R2 configured)
2. Run `openclaw onboard --non-interactive` to configure from env vars
3. Patch config with channel tokens, gateway auth, trusted proxies
4. Start background sync loop (rclone watches for file changes, syncs to R2 every 30s)
5. Start the gateway: `openclaw gateway --port 18789`

### What it does NOT include
- No Postgres or any database server
- No Chromium (uses Cloudflare Browser Rendering instead)
- No custom application code
- No access to Hetzner or any other server

---

## Cloudflare Services Used

| Service | Purpose | Cost |
|---------|---------|------|
| Workers Paid plan | Required for Sandbox containers | $5/mo flat |
| Sandbox (Container) | Runs the OpenClaw Node.js process | Metered (see below) |
| R2 Storage | Optional persistence across container restarts | Free tier usually sufficient |
| Cloudflare Access | Auth for admin UI | Free tier |
| Browser Rendering | Headless browser for CDP shim | Free tier |
| AI Gateway | Optional API proxy for analytics/caching | Free tier |

---

## Cost Control — How to Turn It On and Off

### Auto-sleep (recommended for experimenting)

Set once:
```bash
npx wrangler secret put SANDBOX_SLEEP_AFTER
# Enter: 10m
```

- Container sleeps after 10 min of no requests
- Wakes on next request (1-2 min cold start)
- Pay only for time container is actually running
- Without R2: data lost on sleep. With R2: data persists.

### Cost by usage pattern

| Usage | Approx. monthly cost |
|---|---|
| Always on (24/7) | ~$34.50/mo |
| 4 hours/day | ~$10-11/mo |
| 1 hour/day | ~$7-8/mo |
| Container sleeping (no usage) | $5/mo (just the plan) |
| Worker deleted | $0 (after downgrading plan) |

### Manual controls

```bash
# Delete the worker entirely (no compute cost)
npx wrangler delete moltbot-sandbox

# Re-deploy when you want it back
npm run deploy

# Nuclear: delete worker + downgrade Workers plan in dashboard = $0/mo
```

---

## Key Config Files in moltworker Repo

| File | Purpose |
|------|---------|
| `wrangler.jsonc` | Worker config — defines container type, R2 bucket, browser binding, Durable Object |
| `Dockerfile` | Container image — Node 22, pnpm, OpenClaw, rclone |
| `start-openclaw.sh` | Container entrypoint — R2 restore, onboard, config patching, sync loop, gateway start |
| `src/index.ts` | Worker entrypoint — request routing |
| `src/routes/` | HTTP route handlers (admin, API, CDP, debug) |
| `src/client/` | React admin UI |
| `src/gateway/` | WebSocket proxy to container |
| `src/auth/` | Cloudflare Access JWT validation, device pairing |
| `skills/cloudflare-browser/` | Bundled CDP browser automation skill |

---

## Secrets Reference (minimum for experimenting)

**Required:**
```bash
npx wrangler secret put ANTHROPIC_API_KEY        # Your Anthropic key
npx wrangler secret put MOLTBOT_GATEWAY_TOKEN     # openssl rand -hex 32
npx wrangler secret put SANDBOX_SLEEP_AFTER       # 10m
```

**Optional — chat channels:**
```bash
npx wrangler secret put TELEGRAM_BOT_TOKEN
npx wrangler secret put DISCORD_BOT_TOKEN
```

**Optional — admin UI auth (recommended):**
```bash
npx wrangler secret put CF_ACCESS_TEAM_DOMAIN
npx wrangler secret put CF_ACCESS_AUD
```

**Optional — persistence:**
```bash
npx wrangler secret put R2_ACCESS_KEY_ID
npx wrangler secret put R2_SECRET_ACCESS_KEY
npx wrangler secret put CF_ACCOUNT_ID
```
