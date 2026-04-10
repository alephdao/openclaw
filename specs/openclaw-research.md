# OpenClaw Research Notes

## Overview

OpenClaw (formerly Moltbot, formerly Clawdbot) is an open-source (MIT), self-hosted personal AI assistant built in TypeScript/Node.js (requires Node >= 22). It acts as a multi-channel AI gateway — a single control plane that connects messaging platforms and routes conversations through AI models.

- **Repo:** https://github.com/openclaw/openclaw
- **Version scheme:** Date-based (e.g. `2026.2.19`)
- **Package manager:** pnpm (monorepo with pnpm workspaces)
- **License:** MIT

## Supported Channels

WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage (via BlueBubbles), Microsoft Teams, WebChat, Matrix, Zalo, and more.

## Supported AI Models

Anthropic Claude (Pro/Max/Opus 4.6), OpenAI (GPT/Codex), Google, and others via API keys or OAuth subscriptions. The project recommends Anthropic models.

## Architecture

```
Messaging Channels (WhatsApp/Telegram/Slack/Discord/etc.)
               |
               v
    +--------------------------+
    |       Gateway            |  <-- Node.js process, WebSocket control plane
    |   ws://127.0.0.1:18789   |
    +--------------------------+
               |
               +-- Pi agent (RPC)
               +-- CLI (openclaw ...)
               +-- WebChat UI
               +-- macOS/iOS/Android companion apps (nodes)
```

The Gateway is the core — it manages sessions, channels, tools, events, cron jobs, webhooks, and serves the Control UI. "Nodes" are companion device agents (macOS, iOS, Android) that provide local capabilities like camera, screen recording, and voice.

## Key Features

- **Multi-agent routing** — different agents for different channels/contacts
- **Voice Wake + Talk Mode** — always-on speech via ElevenLabs
- **Live Canvas** — agent-driven visual workspace
- **Browser automation** — Playwright/Chromium via CDP
- **Skills platform** — bundled, managed, workspace-level skills
- **Agent sandboxing** — via Docker containers
- **Cron jobs, webhooks, Gmail Pub/Sub automation**

---

## Deployment Options

All deployment methods run the same Node.js Gateway process — they differ only in hosting environment.

### 1. Local Machine (macOS / Linux / Windows WSL2)

- Install: `npm install -g openclaw@latest` or `pnpm add -g openclaw@latest`
- Run: `openclaw onboard --install-daemon` sets up as launchd (macOS) or systemd user service
- Gateway binds to `127.0.0.1:18789` by default
- State stored in `~/.openclaw/`

### 2. Docker (any host)

- `Dockerfile` in repo root, based on `node:22-bookworm`
- `docker-compose.yml` with two services: `openclaw-gateway` and `openclaw-cli`
- Quick start: `./docker-setup.sh` (builds, runs wizard, starts gateway)
- Security: runs as non-root `node` user (uid 1000)
- Config doc: `/docs/install/docker.md`

### 3. Hetzner VPS

- Detailed guide at `/docs/install/hetzner.md`
- Docker on a Hetzner VPS (~$5/month for smallest Debian/Ubuntu instance)
- Host-mounted volumes at `/root/.openclaw` for persistent state
- Access via SSH tunnel: `ssh -N -L 18789:127.0.0.1:18789 root@VPS_IP`
- Community Terraform modules: `openclaw-terraform-hetzner`, `openclaw-docker-config`

### 4. Cloudflare Sandbox (via cloudflare/moltworker)

See dedicated section below.

### 5. Fly.io

- Config: `/fly.toml` in repo root
- Persistent volume mounted at `/data`
- Recommended: `shared-cpu-2x`, 2GB RAM (~$10-15/month)
- Automatic HTTPS via Fly's proxy
- Supports private deployment (no public IP) with `fly.private.toml`
- Config doc: `/docs/install/fly.md`

### 6. Railway (one-click)

- One-click deploy template
- Web-based setup wizard at `/setup` (no terminal needed)
- Volume at `/data`, port 8080
- Config doc: `/docs/install/railway.mdx`

### 7. Other Platforms

- **Northflank** — one-click + browser setup
- **Render** — `render.yaml` blueprint in repo root
- **Oracle Cloud** — Always Free tier, ARM instances
- **GCP Compute Engine**
- **AWS EC2/Lightsail**
- **Podman** — rootless container alternative
- **Nix** — declarative install
- **Ansible** — automated fleet provisioning

### Remote Access Methods

When running on a VPS/cloud, access the Gateway via:

- **SSH tunnel** (most secure, simplest)
- **Tailscale Serve** (tailnet-only HTTPS) or **Tailscale Funnel** (public HTTPS)
- **Direct port exposure** with token/password auth (least recommended)

---

## Cloudflare Sandbox Deployment (moltworker)

**Repo:** https://github.com/cloudflare/moltworker

This is a separate, **experimental/unsupported** project that packages OpenClaw to run in a Cloudflare Sandbox container. It is NOT running on Workers/edge directly — it uses Cloudflare Sandbox, which is a managed container runtime behind a Worker proxy.

### How It Works

- A Cloudflare Worker acts as the proxy/orchestrator
- The actual OpenClaw Node.js process runs inside a `standard-1` container (1/2 vCPU, 4 GiB RAM, 8 GB disk)
- Cold starts take 1-2 minutes
- Persistence is ephemeral — requires R2 backup (cron every 5 min) for data survival across restarts

### Cost Breakdown (always-on)

| Resource | Approx. Cost |
|----------|-------------|
| Memory (4 GiB, 24/7) | ~$26/mo |
| CPU (~10% utilization) | ~$2/mo |
| Disk (8 GB) | ~$1.50/mo |
| Workers Paid plan | $5/mo |
| **Total** | **~$34.50/mo** |

With `SANDBOX_SLEEP_AFTER=10m` and ~4 hours/day usage: ~$10-11/mo.

### Requirements

- Workers Paid plan ($5/month)
- Anthropic API key (or AI Gateway Unified Billing)
- Free tiers available for: Cloudflare Access, Browser Rendering, AI Gateway, R2 Storage

### Quick Start

```bash
npm install
npx wrangler secret put ANTHROPIC_API_KEY
export MOLTBOT_GATEWAY_TOKEN=$(openssl rand -hex 32)
echo "$MOLTBOT_GATEWAY_TOKEN" | npx wrangler secret put MOLTBOT_GATEWAY_TOKEN
npm run deploy
```

Access at: `https://your-worker.workers.dev/?token=YOUR_GATEWAY_TOKEN`

### Auth Layers

1. **Cloudflare Access** — protects admin routes (`/_admin/`, `/api/*`, `/debug/*`)
2. **Gateway Token** — required for Control UI access
3. **Device Pairing** — each device must be explicitly approved via admin UI

### Persistent Storage (R2)

Without R2: data lost on container restart.
With R2: backup/restore approach — cron syncs config to R2 every 5 minutes, restores on startup.

### Browser Automation

Uses a CDP shim that routes through Cloudflare Browser Rendering instead of running Chromium directly.

### AI Gateway Integration

Routes API calls through Cloudflare AI Gateway for caching, rate limiting, and analytics. Supports Anthropic, OpenAI, Workers AI, Groq, and others.

---

## Cloudflare Sandbox vs Hetzner VPS — Comparison

| | Cloudflare Sandbox | Hetzner VPS |
|---|---|---|
| **What runs** | Same OpenClaw Node.js gateway, in a managed container | Same OpenClaw, Docker or bare metal |
| **Always-on cost** | ~$34.50/mo | ~$5/mo |
| **With idle sleep** | ~$10-11/mo | $5/mo flat |
| **Persistence** | Ephemeral disk + R2 backup (5 min cron) | Host-mounted volumes, persistent |
| **Cold start** | 1-2 minutes after sleep | None (always running) |
| **Auth** | Cloudflare Access (Zero Trust) built in | SSH tunnel or Tailscale |
| **Browser automation** | CDP shim via CF Browser Rendering | Playwright/Chromium directly |
| **Setup** | `npm run deploy` + wrangler secrets | Docker + SSH/Tailscale |
| **Server management** | None | OS updates, Docker updates, firewall |
| **Status** | Experimental, unsupported | Official deployment target |

### Cloudflare wins on

- Zero infrastructure management
- Built-in auth via Cloudflare Access (email OTP, Google, GitHub SSO)
- One-click deploy
- Browser automation without managing Chromium

### Hetzner wins on

- Cost: $5/mo vs $34.50/mo (or ~$10/mo with aggressive sleep)
- Persistence: real disk, no R2 backup dance
- No cold starts
- Full control over the environment
- Official/supported deployment path

---

## Secure Hetzner Deployment (Isolated from Host)

If running on a Hetzner VPS that also hosts other services (e.g. Postgres), OpenClaw should be fully isolated to prevent any compromise from reaching host services.

### Docker Compose (locked down)

```yaml
version: "3.8"

services:
  openclaw:
    build: .
    container_name: openclaw
    restart: unless-stopped
    ports:
      - "127.0.0.1:18789:18789"  # localhost only, no public exposure
    volumes:
      - openclaw-data:/root/.openclaw  # named volume, NOT host bind mount
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    read_only: true
    tmpfs:
      - /tmp:size=512M
      - /run:size=64M
    mem_limit: 2g
    cpus: 1.0
    pids_limit: 256
    networks:
      - openclaw-net

volumes:
  openclaw-data:

networks:
  openclaw-net:
    driver: bridge
```

### Firewall Rules (protect Postgres)

```bash
# Block Docker containers from reaching Postgres
iptables -I DOCKER-USER -p tcp --dport 5432 -j DROP
iptables -I DOCKER-USER -p tcp --dport 22 -j DROP

# Or via ufw — add to /etc/ufw/after.rules before COMMIT:
-A DOCKER-USER -p tcp --dport 5432 -j REJECT
-A DOCKER-USER -p tcp --dport 5433 -j REJECT
```

### Access via Tailscale only

```bash
ufw deny 18789
tailscale serve --bg 18789
```

### Threat Model Coverage

| Attack vector | Mitigation |
|---|---|
| Container escapes to host filesystem | `read_only`, named volumes, `cap_drop: ALL` |
| Container reaches Postgres | `iptables DOCKER-USER` rules block port 5432 |
| Container exposed to internet | Binds to `127.0.0.1`, access via Tailscale |
| Resource exhaustion (DoS) | `mem_limit`, `cpus`, `pids_limit` |
| Privilege escalation | `no-new-privileges`, `cap_drop: ALL` |
| AI-generated code runs wild | Sandboxed inside container, resource-limited |

---

## Key Files in the Repo

| File | Purpose |
|------|---------|
| `Dockerfile` | Main Docker image (node:22-bookworm + pnpm build) |
| `Dockerfile.sandbox` | Agent sandbox image |
| `Dockerfile.sandbox-browser` | Sandbox with Chromium |
| `docker-compose.yml` | Gateway + CLI services |
| `docker-setup.sh` | Automated Docker setup script |
| `fly.toml` | Fly.io deployment config |
| `fly.private.toml` | Fly.io private (no public IP) config |
| `render.yaml` | Render.com blueprint |
| `docs/install/docker.md` | Docker deployment guide |
| `docs/install/hetzner.md` | Hetzner VPS guide |
| `docs/install/fly.md` | Fly.io guide |
| `docs/install/railway.mdx` | Railway one-click guide |
| `docs/vps.md` | VPS hosting hub |
| `src/agents/cloudflare-ai-gateway.ts` | Cloudflare AI Gateway integration |
