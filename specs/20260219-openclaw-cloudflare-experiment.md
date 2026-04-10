# PRD: OpenClaw on Cloudflare Sandbox — Experiment Setup

**Date:** 2026-02-19
**Goal:** Get OpenClaw running on Cloudflare Sandbox to evaluate the product, with easy on/off to minimize cost.

---

## Context

- OpenClaw is a personal AI assistant gateway (multi-channel: Telegram, Discord, Slack, etc.)
- `cloudflare/moltworker` packages it to run in Cloudflare Sandbox (managed container behind a Worker)
- This is experimental/proof-of-concept — perfect for a trial run
- Hetzner is off the table for now due to recurring security issues on that server

## Success Criteria

1. OpenClaw running on Cloudflare, accessible via browser (Control UI)
2. At least one chat channel connected (Telegram or Discord)
3. Can turn it off when not using it — zero cost when idle
4. Can fully tear down when done experimenting

---

## Cost Control Strategy

### How billing works

- **Workers Paid plan:** $5/mo flat (required, can't avoid this while subscribed)
- **Container compute:** Billed only while the container is running
- **Sleep mode:** `SANDBOX_SLEEP_AFTER=10m` — container auto-sleeps after 10 min of no requests

### Cost scenarios

| Usage pattern | Approx. monthly cost |
|---|---|
| Always on (24/7) | ~$34.50/mo |
| 4 hours/day | ~$10-11/mo |
| 1 hour/day (experimenting) | ~$7-8/mo |
| Container sleeping (no usage) | $5/mo (just the plan) |
| Fully deleted | $0/mo (after canceling Workers Paid) |

### How to turn it on and off

**Option A: Auto-sleep (recommended for experimenting)**
```bash
# Set container to sleep after 10 minutes of inactivity
npx wrangler secret put SANDBOX_SLEEP_AFTER
# Enter: 10m
npm run deploy
```
- Container wakes on next request (1-2 min cold start)
- You pay nothing for compute while it sleeps
- Still pay $5/mo Workers plan

**Option B: Delete the worker entirely (zero cost)**
```bash
# Remove the worker — stops all billing except the plan
npx wrangler delete moltbot-sandbox
```
To bring it back: `npm run deploy` (re-deploys everything, but you lose data unless R2 was configured)

**Option C: Cancel Workers Paid plan (fully done)**
1. Delete the worker: `npx wrangler delete moltbot-sandbox`
2. Go to Cloudflare Dashboard > Workers & Pages > Plans > Downgrade to Free
3. Total cost: $0

---

## Implementation Steps

### Phase 1: Prerequisites

- [ ] Cloudflare account with Workers Paid plan ($5/mo)
- [ ] Anthropic API key (you already have this)
- [ ] Node.js installed locally (for wrangler CLI)
- [ ] Clone moltworker repo

### Phase 2: Deploy

```bash
# Clone the moltworker repo (NOT openclaw — this is the Cloudflare wrapper)
git clone https://github.com/cloudflare/moltworker.git
cd moltworker

# Install deps
npm install

# Set Anthropic API key
npx wrangler secret put ANTHROPIC_API_KEY

# Generate gateway token (save this somewhere)
export MOLTBOT_GATEWAY_TOKEN=$(openssl rand -hex 32)
echo "Your gateway token: $MOLTBOT_GATEWAY_TOKEN"
echo "$MOLTBOT_GATEWAY_TOKEN" | npx wrangler secret put MOLTBOT_GATEWAY_TOKEN

# Set sleep timeout so you're not paying when idle
npx wrangler secret put SANDBOX_SLEEP_AFTER
# Enter: 10m

# Deploy
npm run deploy
```

### Phase 3: Secure the Admin UI

```bash
# Set up Cloudflare Access (protects /_admin/ routes)
# 1. Go to Workers dashboard > your worker > Settings > Domains & Routes
# 2. Enable Cloudflare Access on workers.dev
# 3. Configure allow list (your email) in Zero Trust dashboard
# 4. Copy the AUD tag, then:

npx wrangler secret put CF_ACCESS_TEAM_DOMAIN
# Enter: yourteam.cloudflareaccess.com

npx wrangler secret put CF_ACCESS_AUD
# Enter: the AUD tag from Access application

npm run deploy
```

### Phase 4: First Access

1. Open `https://your-worker.workers.dev/?token=YOUR_GATEWAY_TOKEN`
2. Wait 1-2 min for cold start
3. Go to `/_admin/` — authenticate via Cloudflare Access
4. Approve your browser as a paired device

### Phase 5: Connect a Chat Channel (optional)

**Telegram:**
```bash
npx wrangler secret put TELEGRAM_BOT_TOKEN
npm run deploy
```

**Discord:**
```bash
npx wrangler secret put DISCORD_BOT_TOKEN
npm run deploy
```

### Phase 6: Optional — Enable R2 Persistence

Without R2, conversation history and paired devices are lost on container restart. For casual experimenting this is fine — you can re-pair in 30 seconds. If you want persistence:

```bash
npx wrangler secret put R2_ACCESS_KEY_ID
npx wrangler secret put R2_SECRET_ACCESS_KEY
npx wrangler secret put CF_ACCOUNT_ID
npm run deploy
```

Skip this for initial experimentation. Add it later if you decide to keep using it.

---

## Daily Workflow

### Start experimenting
Just open the URL — the container wakes up automatically (1-2 min).

### Done for the day
Close the tab. Container auto-sleeps after 10 minutes. No action needed.

### Done experimenting entirely
```bash
cd moltworker
npx wrangler delete moltbot-sandbox   # kills the worker
# Then downgrade Workers plan in dashboard if you want
```

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Forget about it, keeps billing | `SANDBOX_SLEEP_AFTER=10m` — sleeps when idle, minimal cost |
| Lose data on restart | Expected for experiment. Add R2 later if needed |
| Cold start is slow (1-2 min) | Acceptable for experimentation |
| Project is experimental/unsupported | Fine for eval — not running production workloads |
| Need to remember gateway token | Save it in a password manager or local file |

---

## Decision: When to Move to Hetzner

If after experimenting you decide OpenClaw is worth running long-term:
- Hetzner is $5/mo flat vs $10-34/mo on Cloudflare
- Hetzner has no cold starts, real persistence, full control
- Use the isolated Docker setup from `openclaw-research.md` to protect your PG database
- Migrate when you're ready to commit to running it always-on
