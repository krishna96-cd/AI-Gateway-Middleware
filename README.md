# AI-Gateway-Middleware
utilizing the AI efficiently by reducing the token
# AI Gateway

Cost-efficient AI middleware between your app and Anthropic. It classifies prompts, routes them to the right model, caches responses, and can inject relevant repo context.

The Node gateway is the primary implementation (Express). A FastAPI gateway is planned for parity.

---

## Quick Start

### 1. Clone and configure

```bash
git clone <your-repo-url>
cd Ai_gateway
cp .env.example .env
# edit .env: set ANTHROPIC_API_KEY; optional: GATEWAY_PORT (default 3000)
```

### 2. Run the Node.js gateway

```bash
cd gateway/node
npm install
npm start
# default: http://localhost:3000  (or http://localhost:$GATEWAY_PORT)
```

### 3. (Optional) Run the Python gateway

```bash
cd gateway/python
pip install -r requirements.txt
uvicorn src.main:app --port 8000 --reload
# http://localhost:8000
```

### 4. Cost dashboard (local)

Open `dashboard/index.html` in a browser (or serve the `dashboard/` folder with any static server). The page polls the gateway for analytics and shows live cost, trends, and cache savings. It uses **Chart.js** from a CDN.

- Set the gateway base URL in `dashboard/index.html` (`API_BASE`, default `http://localhost:3001`) so it matches where you run the Node gateway.
- The dashboard refreshes about every **5 seconds** and shows a **Gateway offline** state if `GET /health` or analytics requests fail.

---

## API

Replace `3000` with your `GATEWAY_PORT` in the examples below.

### POST /prompt

```bash
curl -X POST http://localhost:3000/prompt \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Explain what a REST API is in one sentence.",
    "context": {},
    "options": {}
  }'
```

Example response:

```json
{
  "response": "A REST API is...",
  "meta": {
    "model_used": "claude-sonnet-4-6",
    "category": "unclassified",
    "cache_hit": false,
    "tokens_in": 24,
    "tokens_out": 31,
    "cost_usd": 0.000537,
    "latency_ms": 843
  }
}
```

Force a model:

```bash
curl -X POST http://localhost:3000/prompt \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "What does this function do?",
    "context": { "files": ["src/auth.js"] },
    "options": { "force_model": "claude-haiku-4-5" }
  }'
```

### GET /health

```bash
curl http://localhost:3000/health
# { "status": "ok", "version": "1.0.0", "uptime_seconds": 42 }
```

### GET /stats

```bash
curl http://localhost:3000/stats
# { "total_calls": 7, "total_cost_usd": 0.003241, ... }
```

### Analytics (read-only, for the dashboard and tooling)

All return JSON shaped as `{ "data": ..., "generated_at": "...", "period": "..." }` (data from `logs/gateway.log` NDJSON unless noted).

| Method | Path | Summary |
|--------|------|--------|
| GET | `/analytics/summary` | Totals, cache rate, top model |
| GET | `/analytics/trend?days=7` | Per-day cost and request counts |
| GET | `/analytics/models` | Per-model usage and cost |
| GET | `/analytics/categories` | Per category requests and cost |
| GET | `/analytics/savings` | Actual cost vs estimated cache savings |
| GET | `/analytics/live` | Last 20 log events (requests, cache, bypass) |

Persistent request rows are also written to `analytics/gateway-analytics.db` (SQLite) via the analytics logger for reporting and future APIs.

---

## Integrate Into Your App

Point your app at the gateway instead of calling Anthropic directly:

```bash
AI_GATEWAY_URL=http://localhost:3000
```

```js
const res = await fetch(process.env.AI_GATEWAY_URL + '/prompt', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ prompt: userMessage, context: {}, options: {} }),
});
const data = await res.json();
// data.response — text; data.meta — model, cost, tokens, etc.
```

---

## Project Structure

```
Ai_gateway/
├── PLAN.md            — architecture and roadmap
├── MEMORY.md          — persistent state (read first for agents)
├── SESSION.md         — current session context
├── PROMPTS.md         — agent prompts
├── AGENTS.md          — multi-agent rules
├── .env.example       — config template
├── dashboard/         — static cost dashboard (index.html, etc.)
├── analytics/         — SQLite logger, reports, cost utilities
├── gateway/
│   ├── node/          — Express gateway
│   └── python/        — FastAPI gateway (in progress)
├── templates/         — prompt templates by category
├── cache/             — pluggable cache (memory / SQLite / Redis)
├── knowledge-graph/   — repo / impact utilities
└── logs/              — gateway NDJSON log (e.g. gateway.log)
```

---

## Roadmap

| Phase | Status | What |
|------|--------|------|
| 1 | In progress | Gateway skeleton, Anthropic path, logging |
| 2 | In progress | Classifier + prompt templates |
| 3 | Done (Node) | Cache layer (memory / SQLite / Redis) |
| 4 | In progress | Knowledge graph + git watcher |
| 5 | Planned | App integration + SDK-style helpers |
| 6 | In progress | Observability — analytics API + cost dashboard |

---

## For Claude Code Agents

Read `PROMPTS.md` for phase prompts. Read `AGENTS.md` for coordination rules. Always read `MEMORY.md` first.
