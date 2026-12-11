# Architecture deep dive (sanitized)

This document describes the *patterns* of the OpenClaw × Eve platform. Ports are illustrative loopback values;
paths use `$HOME`; no real configuration is included.

## 1. Request path

```
Gateway (OpenClaw) ──► Decision Controller ──► strong tier: GPU-lease proxy ──► llama.cpp router (1 resident model)
   │                         │                                                        └─► child llama-server (dynamic port)
   │                         └──► small tier: CPU-only 0.8B llama-server
   └─► Voice loop ──► dedicated resident 4B llama-server (bypasses the controller and the proxy on purpose)
```

* **Providers point at the controller**, not at a model. Pins for "primary", "compaction", "sub-agents" etc. all resolve to
  the same daily-driver model id, with a configured fallback only.
* **Only the proxy changes model state.** Agents never load, unload or swap models themselves; the proxy holds an exclusive GPU
  lease and exposes a read-only state endpoint.
* The router keeps **exactly one** large model resident (`--models-max 1`, no autoload) so VRAM is predictable.
* Everything is a systemd **user** unit bound to loopback; remote access is limited to health endpoints.

### VRAM budget (RTX 5090, 32 GB)

| Resident | Approx. VRAM |
|---|---|
| Daily driver (35B-A3B Q4 + vision + KV) | ~25 GB |
| Dedicated voice LLM (4B Q4_K_M, 16k ctx, q8 KV, flash-attn) | ~3.6 GB |
| Embedding model | small |
| 0.8B small tier | **0** (CPU, GPU hidden from the process) |

The design rule: *the voice path must never contend for the main slot*, so it gets its own process instead of a priority hack.

## 2. Decision Controller (priority admission)

Responsibilities: tier routing (small/strong), priority admission, bounded retries, structured errors, reasoning-effort clamping
per model family.

* **Priority resolution order:** explicit `X-…-Priority` header → agent-identity header → payload metadata → default `P0`
  (interactive).
* **PriorityGate:** per-tier `max_inflight`, a bounded queue, a min-heap keyed by `(priority, arrival)`. Slots are released between
  retry attempts so a higher priority can overtake a retrying low-priority request.
* **Budgets** (illustrative defaults): queue wait P0 240 s / P1 300 s / P2 360 s; transient-retry wait 45 / 60 / 90 s; exponential
  backoff 1 s → 8 s; queue cap 24.
* **Failure contract:** `503` + `Retry-After` with a machine-readable body; never an unstructured `502`; no hidden cross-backend fallback.

## 3. Orchestration: `eve_self_delegate`

```mermaid
sequenceDiagram
  participant O as Owner
  participant M as main agent (gateway)
  participant P as self-delegate plugin
  participant C as Eve-Core orchestrator
  participant S as Specialists (coder / researcher / trader)
  O->>M: multi-part goal
  M->>P: eve_self_delegate(goal, subgoals[])
  P->>P: validate (2–5 subgoals, allowed agents, no live-trading language)
  P->>C: POST /delegation/run (loopback only)
  C->>C: read KILL_SWITCH (read-only) → refuse if present
  loop dependency waves
    C->>S: run ready subgoals (≤4 parallel, depth 1)
    S-->>C: structured result (empty/raw tool-call output = failed)
  end
  C-->>M: compact summary + plan id (full report on disk)
  M-->>O: synthesized answer
```

Guarantees enforced **in code**, not in prompts:

* `coder`/`researcher` receive read-only toolsets; `trader` is forced to `paper_only` / dry-run and cannot be weakened by options.
* Briefs that request real money, live trading or `dry_run=false` are rejected with `paper_only_violation`.
* A failed dependency fails its dependents; budgets bound steps and wall-clock per sub-goal and per plan.
* The GPU-busy guard is never bypassed (only a short bounded wait after the agent's own generation).
* One tool, one path: a unit test asserts plugin allow-list = orchestrator delegates, `trader` is *not* a gateway agent, and the
  rules file names both paths.

## 4. Trading corridor internals

Stages and their contracts:

| # | Stage | Contract |
|---|---|---|
| 1 | **analyse** | Pure function of candles + quote: freshness, completeness (session-aware gap handling for equities), spread/liquidity, ATR %, regime classification; emits a hashed `AnalysisReport`. |
| 2 | **signal** | Deterministic scoring of fast/slow SMA and EMA relations, close vs. slow SMA, etc. → `BUY` / `SELL` / `HOLD` with stop-loss, take-profit, confidence, reward/risk. `HOLD` records reasons and never trades. |
| 3 | **risk filter** | Evaluates **all 20 rules** (no short-circuit) and returns an immutable, HMAC-sealed `RiskDecision` with the complete checked/failed lists and a short TTL. |
| 4 | **execution** | Paper executor: re-verifies seal, signal binding, expiry, limits hash, `paper_only`, kill-switch; simulates slippage + fees; appends to the ledger. |

**The 20 rules:** `R1_PAPER_ONLY`, `R2_KILL_SWITCH_ABSENT`, `R0_SIGNAL_INTEGRITY`, `R0_SIGNAL_ACTIONABLE`, `R3_SYMBOL_ALLOWLIST`,
`R3_SIDE_ALLOWED`, `R7_STOP_LOSS_VALID`, `R7_TAKE_PROFIT_VALID`, `R7_MIN_RR`, `R7_MAX_SPREAD`, `R7_MAX_VOLATILITY`, `R7_SIGNAL_QUALITY`,
`R4_MAX_RISK_PER_TRADE`, `R4_POSITION_SIZE`, `R5_MAX_OPEN_POSITIONS`, `R5_MAX_SYMBOL_EXPOSURE`, `R6_DAILY_LOSS_LIMIT`,
`R6_MAX_TRADES_PER_DAY`, `R8_SIGNAL_FRESH`, `R8_NOT_DUPLICATE`.

**Ledger:** append-only JSONL where every record carries `prev_hash` → `hash`; the chain is verifiable end-to-end
(`verify_chain()`). It logs `SIGNAL_HOLD`, `RISK_DECISION` (approved *and* rejected), `PAPER_FILL`, `EXECUTION_REJECTED`, `PAPER_EXIT`.
The sealing key is generated locally (file mode `0600`) and never leaves the machine.

**Hard ceilings vs. policy:** the code contains maximum values (risk per trade, position %, notional, daily loss, spread, ATR, SL/TP
distance, decision TTL, …). A policy file may only be *stricter*; exceeding a cap makes policy loading fail (fail-closed).

**Operations:** a `oneshot` service runs one corridor cycle per watchlist symbol; a timer fires it hourly just after the bar close.
The unit has `ConditionPathExists=!…/KILL_SWITCH` (layer 1) and the script re-checks the kill switch and policy (layer 2).
The timer is installed **disabled**.

## 5. Observability & self-healing

* A self-heal timer restarts failed units with a rate limit (e.g. ≤3 restarts / 10 min).
* An alert watcher tails structured JSONL event logs (fallback sentinel, trader events, guard events) with per-event cooldowns
  and pushes to desktop and optionally a phone topic.
* A fallback sentinel classifies model fallbacks (infra vs. model vs. critical) and measures daily-driver downtime — measure and report only.
* A platform verification script (service states, ports, guards, VRAM residency) plus a config validator and a doctor command
  are run after every change; a change is only "done" when they are green.

## 6. Change management

Every system-level change follows: **backup → minimal diff → runtime verification → rollback path documented**. Examples of
rollbacks used in practice: delete a systemd drop-in + `daemon-reload` + restart one unit. Services are restarted individually;
the resident daily driver, router and gateway are not touched unless required.
