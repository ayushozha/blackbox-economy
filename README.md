# BlackBox Economy

> A real-time adversarial training gym for financial agents — built for the Weights & Biases Hackathon 2026.

![Status](https://img.shields.io/badge/status-hackathon--demo-orange)
![Stack](https://img.shields.io/badge/stack-Next.js%20%7C%20LangGraph%20%7C%20W%26B%20Weave%20%7C%20Redis-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## What Is This?

**BlackBox Economy** is a synthetic financial civilization where autonomous agents transact in real time. Some agents are normal consumers, merchants, banks, and wallets. Others are **red team fraud agents** trying to exploit the economy. A **blue team** of defense agents watches the transaction stream, detects suspicious patterns, and continuously improves using W&B Weave's self-improvement loop.

### The Demo Story

```
Can fraud agents beat a self-improving financial immune system?
```

1. Start a synthetic economy — consumers, merchants, wallets, banks, lenders, and payment processors transact over Redis Streams.
2. **Release the Red Team** — fraud agents inject synthetic suspicious behavior (fake merchants, refund abuse, mule networks, synthetic identity clusters, marketplace collusion).
3. Blue team agents detect risky clusters using velocity, graph, merchant, and identity signals.
4. **Round 1 misses some fraud** — W&B Weave captures every missed case as a trace.
5. The **Evolution Agent** reads those traces, generates new eval cases, proposes a detection policy patch.
6. **Round 2 reruns the same fraud wave** with the updated policy.
7. Detection rate jumps from ~45% → ~80%, synthetic loss drops, false positives fall.

Every failure becomes a Weave eval. Every eval makes the defense stronger.

---

## Architecture

```
Synthetic Financial Network
         │
         ▼
   Redis Streams  ─────────────────────────────────────────────────────────┐
         │                                                                  │
         ▼                                                                  │
Transaction Graph Builder                                                   │
         │                                                                  │
   ┌─────┴─────┐                                                            │
   │           │                                                            │
   ▼           ▼                                                            │
Red Team    Blue Team Defense Agents                                        │
Agents      (Graph Risk · Velocity · Identity · Merchant · Investigator)   │
   │           │                                                            │
   └─────┬─────┘                                                            │
         ▼                                                                  │
    Judge Agent                                                             │
         │                                                                  │
         ▼                                                                  │
W&B Weave (Traces · Evals · Scorecards · Policy Versions)                  │
         │                                                                  │
         ▼                                                                  │
  Evolution Agent ──► Updated Defense Policy ──────────────────────────────┘
         │
         ▼
CopilotKit Control Room (Live UI)
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 · React 19 · Tailwind CSS 4 · CopilotKit v2 |
| Agent UI | CopilotKit A2UI (declarative generative components) |
| Backend agents | LangGraph · Python 3.12 · FastAPI · OpenAI |
| Tracing & evals | **W&B Weave** — traces every agent call, scores rounds, drives self-improvement |
| Real-time state | **Redis Streams** — transaction events, alert queues, agent memory, scoreboard |
| Visualization | Recharts · React Flow (financial graph) |
| Infrastructure | Docker Compose |

---

## Repository Layout

```
blackbox-economy/           ← main project
  src/                      ← Next.js frontend (TypeScript)
    app/
      page.tsx              ← CopilotKit control room
      api/copilotkit/       ← CopilotKit API route
    components/
      example-canvas/       ← Todo demo (bidirectional agent state)
      example-layout/       ← Chat + canvas layout
      generative-ui/        ← A2UI chart & picker renderers
      threads-drawer/       ← Thread/conversation persistence UI
      ui/                   ← shadcn/ui component library
    hooks/                  ← React hooks for agent state
  agent/                    ← LangGraph Python agent backend
    main.py                 ← Agent entry point (tools, middleware, state)
    src/
      todos.py              ← Shared todo state (bidirectional sync demo)
      query.py              ← Data query tool
      a2ui_fixed_schema.py  ← Fixed-schema A2UI (flight search demo)
      a2ui_dynamic_schema.py← Dynamic dashboard A2UI
      a2ui/schemas/         ← A2UI JSON schema definitions
  scripts/                  ← setup-agent, run-agent (sh + bat)
  docker/                   ← Dockerfiles for agent and app
  docker-compose.yml        ← Full stack: UI + agent + Redis
  blackbox_economy_spec.md  ← Full project specification
  .env.example              ← Required env vars (copy → .env and fill in)
```

---

## Quick Start

### Prerequisites

- **Node.js** 18+
- **Python** 3.12+
- [**uv**](https://docs.astral.sh/uv/) — Python package manager
- **Docker + Docker Compose** (for Redis and full-stack local run)
- API keys: OpenAI, W&B

### 1. Clone & install

```bash
git clone https://github.com/ayushozha/blackbox-economy.git
cd blackbox-economy/blackbox-economy

npm install          # installs JS deps and runs uv sync for the Python agent
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and fill in:

```env
OPENAI_API_KEY=sk-...
WANDB_API_KEY=...
WANDB_PROJECT=blackbox-economy
WANDB_ENTITY=your-wandb-username
REDIS_URL=redis://localhost:6379
AGENT_URL=http://localhost:8123
NEXT_PUBLIC_API_URL=http://localhost:8000
```

> `.env` is git-ignored. Never commit secrets.

### 3. Start the stack

**With Docker Compose (recommended):**

```bash
docker compose up
```

Starts: Redis + FastAPI agent (port 8123) + Next.js UI (port 3000).

**Without Docker (dev mode):**

```bash
# Terminal 1 — start Redis separately (or use a local Redis)
docker run -p 6379:6379 redis:7-alpine

# Terminal 2 — frontend + agent concurrently
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) for the control room.

---

## Available Scripts

| Script | What it does |
|---|---|
| `npm run dev` | Start UI + agent concurrently (ports 3000 + 8123) |
| `npm run dev:ui` | Next.js only (turbopack) |
| `npm run dev:agent` | LangGraph agent only |
| `npm run build` | Production Next.js build |
| `npm run start` | Production server |
| `npm run install:agent` | Re-run `uv sync` for the Python agent |

---

## Agent Roster

### Red Team (attackers)

| Agent | Synthetic Pattern |
|---|---|
| Fake Merchant Agent | New merchant with abnormal early volume + shared device cluster |
| Refund Abuse Agent | Repeated buy-then-refund cycles, short time-to-refund |
| Mule Network Agent | Multi-hop wallet transfers, circular paths, low account age |
| Synthetic Identity Agent | Accounts sharing device/IP clusters, thin history |
| Collusion Agent | Coordinated buyer-seller marketplace volume inflation |

### Blue Team (defenders)

| Agent | Role |
|---|---|
| Graph Risk Agent | Detects suspicious clusters in the transaction graph |
| Velocity Agent | Detects sudden spikes in volume, count, refund rate |
| Identity Risk Agent | Detects shared devices/IPs, account age anomalies |
| Merchant Risk Agent | Detects abnormal refund/dispute/ticket size patterns |
| Investigator Agent | Writes human-readable evidence packets per alert |
| Judge Agent | Scores blue team decisions against simulator ground truth |
| Evolution Agent | Reads Weave traces of misses → generates evals → proposes policy patch |

---

## W&B Weave Integration

Every core function is traced with `@weave.op()`:

```python
@weave.op()
def generate_attack_wave(economy_state, policy_version, allowed_patterns):
    ...

@weave.op()
def score_transaction(event, features, policy):
    ...

@weave.op()
def judge_round(alerts, ground_truth, policy_version):
    ...
```

Weave stores: transactions, agent decisions, alerts, investigation reports, policy versions, eval cases, and round scorecards. The Evolution Agent queries Weave for false negatives → generates new eval cases → proposes a policy patch JSON.

**Round comparison example:**

| Metric | Round 1 (v1 policy) | Round 2 (v2 policy) |
|---|---|---|
| Detection rate | ~45% | ~80% |
| False positives | 5 | 2 |
| Synthetic loss | 4,200 credits | 900 credits |
| Trust score | 0.51 | 0.82 |

---

## Risk Score Formula

```
risk_score =
  0.25 × velocity_score
+ 0.25 × graph_score
+ 0.20 × merchant_score
+ 0.20 × identity_score
+ 0.10 × historical_trust_penalty
```

The Evolution Agent proposes updated weights after each round based on which features most often failed to catch real fraud.

---

## A2UI — Agent-to-User Interface

The frontend uses CopilotKit's [A2UI](https://a2ui.org/specification/) pattern — the LangGraph agent returns declarative JSON describing the UI it wants to render, and the frontend renders it as real React components.

Two patterns are implemented:

| Pattern | Description | Agent tool |
|---|---|---|
| Fixed schema | Pre-defined layout, data changes per call | `search_flights` |
| Dynamic schema | Secondary LLM generates both layout + data | `generate_a2ui` |

---

## Safety & Ethics

BlackBox Economy is a **defensive, synthetic-only** simulation.

- No real financial data, payment rails, or real user accounts are used.
- Red team agents generate abstract simulation patterns — no real-world fraud instructions.
- All amounts are in synthetic `CREDITS`, not real currency.
- The purpose is to train and evaluate defensive AI systems, not to teach evasion.

---

## Environment Variables Reference

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | Yes | Powers all LLM agents |
| `WANDB_API_KEY` | Yes | W&B Weave tracing & evals |
| `WANDB_PROJECT` | Yes | W&B project name (e.g. `blackbox-economy`) |
| `WANDB_ENTITY` | Yes | W&B username or team |
| `REDIS_URL` | Yes | Redis connection (default: `redis://localhost:6379`) |
| `AGENT_URL` | Yes | LangGraph agent URL (default: `http://localhost:8123`) |
| `NEXT_PUBLIC_API_URL` | Yes | Backend API URL (default: `http://localhost:8000`) |
| `COPILOTKIT_LICENSE_TOKEN` | No | Enables CopilotKit thread persistence |

---

## Roadmap / Stretch Goals

- [ ] W&B MCP integration — query traces directly from the Evolution Agent
- [ ] Human-in-the-loop approval before policy promotion
- [ ] Multiple defense strategies running side-by-side
- [ ] Red team adaptation based on previous round catches
- [ ] Replay mode for any suspicious transaction cluster
- [ ] Agent memory browser in the UI
- [ ] Defense policy leaderboard across versions

---

## Contributing

Issues and PRs are welcome. When extending the simulation:

1. Keep all data synthetic — no real financial entities.
2. Decorate new agent functions with `@weave.op()` to maintain trace coverage.
3. Add eval cases for any new fraud pattern before shipping.
4. Keep red team behaviors abstract — focus on signals, not operational tactics.

---

## License

MIT — see [LICENSE](blackbox-economy/LICENSE).

---

*Built at the Weights & Biases Hackathon · June 2026*
