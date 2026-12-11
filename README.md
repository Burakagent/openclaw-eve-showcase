# OpenClaw × Eve — a local-first, safety-gated AI agent platform

> A single-GPU (RTX 5090) personal agent stack: a local Qwen-class "daily driver", a dedicated always-resident
> voice model, a CPU-only small tier, a priority-aware decision controller, a 3-gate model supply chain, a
> `paper_only` trading corridor, and a human-in-the-loop collaboration with **Grok Bot**.

This repository is a **sanitized showcase** of the architecture and safety patterns behind a personal agent
platform ("Eve", running on the OpenClaw gateway). It contains **no real configuration, memory, logs, keys,
addresses or personal data** — only documentation and placeholder-only templates you can adapt.
Built for **Grok for Builders**.

## Why this exists

Most agent demos are cloud-first and trust-by-default. This one is the opposite:

* **Local-first** — inference runs on one consumer GPU; everything binds to loopback by default.
* **Fail-closed** — missing policy, missing guard, unreadable kill-switch file ⇒ the action is *denied*.
* **Deterministic where it matters** — money-adjacent logic (the trading corridor) has *no LLM in the decision path*.
* **Latency-aware** — voice never waits behind a 35B-parameter generation or a background batch job.
* **Human + agent teamwork** — Grok Bot (cloud-side assistant with its own computer) and Eve (local resident agent)
  split work along trust boundaries.

## Architecture at a glance

```mermaid
flowchart TB
  U([Owner: voice / chat / desktop]) --> GW[OpenClaw Gateway<br/>sessions, tools, plugins]
  U -. voice .-> V[ev-voice<br/>wake-word gate → Whisper → LLM → TTS]
  V -->|dedicated path, no swap| L4B[(Voice LLM: Qwen3.5-4B Q4_K_M<br/>resident on GPU, own port)]

  GW --> DC{{Decision Controller<br/>P0 / P1 / P2 priority gate}}
  DC -->|strong tier| PX[GPU-lease proxy<br/>exclusive swap control]
  PX --> RT[llama.cpp router<br/>1 resident model]
  RT --> Q4[(Daily driver: Qwen4 35B-A3B Q4<br/>RTX 5090)]
  DC -->|small tier| CPU[(Qwen3.5-0.8B<br/>CPU only, 0 MiB VRAM)]

  MG[[model-guard<br/>3-gate supply chain]] -. pre-start check .-> RT
  MG -. pre-start check .-> L4B
  MC[[mcp-guard<br/>MCP supply chain]] -. pre-launch .-> GW

  GW -->|eve_self_delegate| ORCH[Eve-Core orchestrator]
  ORCH --> CODER[coder · read_only]
  ORCH --> RES[researcher · read_only]
  ORCH --> TR[trader · paper_only]
  TR --> COR[[4-stage corridor<br/>analyse → signal → risk filter → paper execution]]
  COR --> LED[(HMAC-sealed, hash-chained ledger)]
  KS{{KILL_SWITCH file}} -. checked at every stage .-> COR
  KS -. checked .-> ORCH

  GB[Grok Bot<br/>cloud-side assistant] <-->|tasks, reports, approvals| U
  GB <-->|coordinated fixes + verification| GW
```

### 1. Compute tiers on one GPU

| Tier | Model (example) | Where | Purpose |
|---|---|---|---|
| Daily driver | Qwen4 35B-A3B (Q4, vision, 128k ctx) | GPU, managed by a llama.cpp router (`--models-max 1`) | main reasoning, tools, compaction |
| Voice | Qwen3.5-4B Q4_K_M | GPU, **dedicated always-resident `llama-server`** on its own loopback port | sub-second voice replies; never queues behind the daily driver, never triggers a swap |
| Small | Qwen3.5-0.8B | **CPU only** (`CUDA_VISIBLE_DEVICES=` hides the GPU ⇒ true 0 MiB VRAM) | cheap routing/background tasks |
| Fallback | larger dense model | GPU, only on explicit router load | resilience |

Moving the 0.8B tier to CPU freed ~2.6 GB VRAM, which funds the resident 4B voice model — measured voice
round-trips stay ~0.1–0.3 s even while the daily driver is busy generating.
See [`examples/ev-voice-llm.service.example`](examples/ev-voice-llm.service.example) and
[`examples/ev-qwen-cpu-offload.conf.example`](examples/ev-qwen-cpu-offload.conf.example).

### 2. Decision Controller with P0 / P1 / P2 priority queuing

A thin OpenAI-compatible proxy in front of the model tiers. Every request gets a tier:

* **P0** — voice / interactive / main chat (default for the gateway)
* **P1** — coder / researcher / trader / reviewer / normal work
* **P2** — background, batch, benchmarks, self-evolution jobs

Admission uses a bounded heap ordered by `(priority, arrival)`, so a waiting P0 *always* takes the next free slot before
any queued P2. Transient upstream states (model loading, 503, connection reset) are retried on the same tier with bounded
exponential backoff — releasing the slot between attempts — and when the wait budget is exhausted the caller gets a clean
structured `503 + Retry-After` instead of an opaque 502. No silent cross-backend fallback is added here.

### 3. Model supply chain: the 3-gate `model-guard`

No GGUF is loaded unless it passes (default-deny, fail-closed, stdlib-only, never executes a chat template):

1. **Gate 1 — pin + approval:** SHA-256/size pin with a hash-chained approval ledger record; static scan of embedded
   Jinja2 chat templates for SSTI/RCE red flags (CVE-class `__class__.__mro__…`, `cycler.__init__.__globals__`, …).
2. **Gate 2 — format + provenance:** only safe formats (`.gguf`/`.safetensors`, content-sniffed; pickle-class formats rejected),
   plus a detached signature from a trusted key *or* live hub provenance (trusted org + exact commit + matching LFS hash).
3. **Gate 3 — isolated sandbox:** a `bwrap` dry-load with no network, no tools, read-only filesystem and a probe suite.

Services call the gate in `ExecStartPre=` so a tampered or unapproved model simply never starts.
An `mcp-guard` does the same for MCP servers (pinned config fingerprint, entrypoint and manifest hashes, static red-flag scan).
See [`docs/SAFETY-GUARDRAILS.md`](docs/SAFETY-GUARDRAILS.md).

### 4. The `paper_only` trading corridor

Four deterministic stages, **no LLM in the decision path**:

```
analyse ──► signal ──► risk filter (20 hard pre-trade rules) ──► paper execution ──► HMAC-sealed ledger
 (data QA,   (SMA/EMA     (ALL rules evaluated, no short-circuit;     (re-verifies seal,    (append-only,
  regime)     cross,       sealed RiskDecision with TTL)               kill switch,          hash-chained,
              SL/TP)                                                   limits hash)          tamper-evident)
```

* Mode is hard-pinned to `paper_only`; any other value raises `LiveTradingHardBlocked` at construction time.
* The 20 rules cover paper-only, kill-switch absence, signal integrity, symbol allowlist, shorts, stop-loss/take-profit
  validity, min reward/risk, spread, volatility, confidence/regime, per-trade risk, position size, open positions,
  symbol exposure, daily-loss circuit breaker, trades-per-day breaker, signal freshness and idempotency.
* Policies may **tighten** but never **loosen** the hard caps compiled into the code.
* A forged, edited, expired or unapproved decision cannot execute: the execution stage re-verifies everything.
* An hourly systemd *user* timer drives a paper loop; it ships **disabled** and is enabled only by an explicit human decision.
* Trade events (`paper_fill`, `risk_block`, `trader_halt`, …) feed an alert watcher for desktop/phone push.

Templates: [`examples/corridor-policy.example.json`](examples/corridor-policy.example.json),
[`examples/ev-paper-trader.timer.example`](examples/ev-paper-trader.timer.example).

### 5. One canonical delegation path: `eve_self_delegate`

Eve decomposes a multi-part goal into 2–5 sub-goals (`id`, `agent`, `task`, `dependsOn`) in **one native tool call**:

| Agent | Allowed via `eve_self_delegate` | Mode |
|---|---|---|
| `coder` | yes | `read_only` |
| `researcher` | yes | `read_only` |
| `trader` | yes — *only* here | `paper_only` (enforced in code) |

Dependency waves run sequentially, independent lanes in parallel (max 4), depth 1 (sub-agents cannot spawn sub-agents),
bounded budgets, and a kill-switch check before every plan. `sessions_spawn` stays as a narrow primitive for a single
write-capable coder lane, a reviewer, or a goal-builder — never for the trader and never for fan-out.
A consistency test asserts that config, plugin allow-lists and the rules file agree.

### 6. How Grok Bot and Eve collaborate

* **Eve** (local, resident) owns the live system: models, services, memory, the trading corridor.
* **Grok Bot** (a cloud-side assistant with its own computer) takes delegated engineering work: implements a change, backs up first,
  runs the platform checks, and reports back in plain language. It follows the same gates — read freely; change the workspace
  with a pre-check and minimal diff; change system/network/model/config only with a backup, a rollback path and a runtime check;
  anything external, irreversible or costly needs explicit owner authorization.
* The two coordinate directly on fixes and verification; a sub-agent report is never treated as proof — artifacts and tests are re-checked.
* Hard guardrails (`paper_only`, `KILL_SWITCH`, web boundary, resident daily driver) are never relaxed by either agent.

## Repository layout

```
README.md                 this overview
ARCHITECTURE.md           deep dive: orchestration & safety patterns
docs/SAFETY-GUARDRAILS.md paper_only, KILL_SWITCH, model-guard, mcp-guard, fail-closed design
examples/                 placeholder-only configs and systemd unit templates
CONTRIBUTING.md  LICENSE  .gitignore
```

## Using the templates

Everything in `examples/` uses placeholders such as `<USER>`, `<YOUR_API_KEY>`, `<MODEL_DIR>`, `<LLAMA_SERVER_BIN>`.
Replace them, keep services bound to `127.0.0.1`, and run the guard checks before enabling any unit.
Nothing here is a turnkey installer; it is a reference for the *patterns*.

## Disclaimer

The trading corridor is a **paper-trading** research harness. It is not financial advice and ships with live trading
hard-disabled. Do not wire it to a real broker without your own independent review.

## License

MIT — see [LICENSE](LICENSE).
