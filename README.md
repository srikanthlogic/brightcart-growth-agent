> **TEST REPO — scheduled for deletion (2026-12-13).** This was a PlayPulse demo customer agent used for a one-off live showcase. The showcase is preserved in the PlayPulse repo (docs/demo.html) and the agent source in examples/agents/. This repository will be deleted; do not fork or depend on it.

# BrightCart Growth — Competitor Benchmark

A sample customer agent built on [PlayPulse](https://github.com/srikanthlogic/PlayPulse) (the Google Play sentiment API). Demo customer org: `brightcart-growth` — this repository is that customer's agent codebase, with its own OpenCode session (see `opencode.json` / `AGENTS.md`) and a live showcase at <https://srikanthlogic.github.io/brightcart-growth-agent/>.

## What it does

Benchmarks Flipkart against its top similar apps (Meesho, PhonePe, JioHotstar): streams each app's newest reviews via the export endpoint (5 credits flat per app) and computes score distributions and low-star complaint themes locally.

Calls made per run: GET /v2/me/credits · GET /v2/apps/com.flipkart.android/similar · app details ×4 · reviews export ×4 — about 25 credits per run for 40,000 streamed reviews.

The API returns review text, scores and listing metadata; any sentiment interpretation happens in this repo's code. Reviewer names are never written to reports.

## Run it

No dependencies — Node >= 22 built-ins only (`fetch`, no install step).

```bash
export PLAYPULSE_API_KEY=gpa_<prefix>_<secret>   # never commit this
node agent.mjs --dry-run   # prints the plan, makes no API calls
node agent.mjs             # live run; writes showcase/competitor-benchmark-brightcart.md + appends telemetry.jsonl
```

Behaviour contract (from PlayPulse's agent guide at https://gplayapiv2.fly.dev/llms.txt): check `GET /v2/me/credits` first; on 402 stop and report the balance (never retry-loop); on 429/504 honour `Retry-After` with backoff; errors are never charged by the ledger.

## Outputs

- `showcase/competitor-benchmark-brightcart.md` — the agent's live run report (also rendered as the GitHub Pages showcase in `index.html` at the repo root; regenerate with PlayPulse's `examples/agents/build-showcase.mjs`)
- `showcase/telemetry.jsonl` — per-call telemetry: path, status, latency, credits charged (from `X-Credits-Charged`), attempt number. No keys or reviewer identity.

## License

MIT (this customer agent code). The PlayPulse API service it calls is AGPL-3.0-only; see its repository for terms.
