# Welcome to the RouteWise wiki

RouteWise is a cost-aware LLM router. It scores every request for difficulty,
sends easy work to a cheap model and hard work to a frontier model, and keeps
the routing decision visible.

This wiki is a map. The canonical documentation lives in the repository, so if
anything here disagrees with the repo, the repo wins.

## Start here

| Topic | Where |
|---|---|
| Product, pricing and measured results | [README](https://github.com/Ishan-5/llm-router/blob/main/README.md) |
| System map, request flow, database and API | [Architecture](https://github.com/Ishan-5/llm-router/blob/main/docs/ARCHITECTURE.md) |
| Hard rules and product invariants | [Constraints](https://github.com/Ishan-5/llm-router/blob/main/docs/CONSTRAINTS.md) |
| Current state and local quirks | [Handover](https://github.com/Ishan-5/llm-router/blob/main/docs/HANDOVER.md) |
| Near-term work | [Roadmap](https://github.com/Ishan-5/llm-router/blob/main/docs/ROADMAP.md) |
| Difficulty model details | [Model card](https://github.com/Ishan-5/llm-router/blob/main/docs/MODEL_CARD.md) |
| Why a design was chosen | [ADRs](https://github.com/Ishan-5/llm-router/blob/main/docs/adr/README.md) |
| Setup, tests and commit conventions | [Contributing](https://github.com/Ishan-5/llm-router/blob/main/CONTRIBUTING.md) |

## How a request flows

1. Security screening rejects disallowed input before it reaches a model.
2. Time-sensitive queries go to live web search.
3. Everything else is scored locally by a LightGBM ensemble.
4. The score picks a tier: cheap, mid or frontier.
5. On a provider failure, ordered failover steps toward cheaper tiers, with
   Gemini as the independent last resort.
6. The response, cost, latency and routing reason are logged.

## Key numbers

| What | Value |
|---|---|
| Cost vs frontier-only | **~50% cheaper** at our measured traffic mix |
| Exact-tier accuracy | **77.5%** on held-out Claude-gold data |
| Routing decision | **<20 ms**, local, no API call to decide |
| Training labels | **8,200** Claude-verified |
| Catalog | **109 models** across **10 providers** |
| Policies | **emma** (generic), **lisa** (3-tier support), **kate** (2-tier support) |

Savings depend on how much of your traffic is genuinely hard. The dashboard
shows your own number from your logged requests; the 50% headline is our
benchmark mix.

## Live surfaces

- Dashboard: <https://llm-router-nine-eta.vercel.app/>
- API: <https://llm-router-d2b2.onrender.com>

## Run it locally

```bash
# backend
cd backend
python -m pytest -q

# frontend
cd frontend
npm ci
npm run build

# CLI
cd cli
npm ci
npm test
```

Windows users can use `..\venv\Scripts\python.exe` instead of `python`.

## Rules to remember

- Never commit or paste secrets.
- Budget exhaustion downgrades to the cheap tier; it never hard-stops a request.
- Keep the policy names `emma`, `lisa` and `kate`.
- One feature at a time. Report before pushing.


