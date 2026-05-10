---
name: polybot-yield-rotator
description: "Autonomous on-chain stablecoin yield rotator for Agentic Wallet. Continuously scans aggregated DeFi pools via OKX OnchainOS, ranks them by safety-weighted APR, enters the best pool, and rotates capital ONLY when a meaningfully better opportunity appears. Multi-layer risk filter (top-holder concentration, OKX honeypot/risk score, pool age, liquidity floor, blacklist tags) plus stop-loss on the volatile token leg and a hard max-hold timer that forces re-evaluation. Designed to be invoked on a schedule. Triggers: 'rotate my stablecoin yield', 'chase highest APR safely', 'auto-yield USDC', 'find best DeFi pool with stop-loss', 'autonomous yield strategy', 'farm stables', 'auto-compound DeFi', 'safe yield farming', 'idle stables to work', '稳定币挖矿轮换', '寻找最高收益池', '自动收益策略'. Do NOT use for: single one-shot deposits (use okx-defi-invest directly), DEX swaps (okx-dex-swap), price queries (okx-dex-market), or DApp-named flows like 'stake on Lido' / 'deposit to Aave' (use okx-dapp-discovery)."
license: MIT
metadata:
  author: packrvnner
  version: "1.0.0"
  homepage: "https://github.com/packrvnner/polybot-onchainos-skills"
  upstream: "https://github.com/okx/onchainos-skills"
  category: "on-chain autonomous yield strategy"
---

# Polybot Yield Rotator

A defensive, opinionated stablecoin yield bot that prioritises **survival** over
peak APR. It treats yield as a tournament: never go all-in, never stay too long,
and always check the exits before checking the upside.

The full pre-execution decision tree, command index, and abort matrix live in
[`references/cli-reference.md`](references/cli-reference.md).

## Why this exists

OnchainOS already exposes the deposit/withdraw plumbing. What it does **not**
do is decide *when* to enter, *when* to leave, and *whether the pool you're
about to enter is a trap*. This skill plugs that decision layer in.

Most yield-trap deaths come from the same four causes:

1. Concentration risk — one wallet holds 40%+ of the LP, can rug at any moment.
2. Inflated APR — derived from mercenary volume that disappears in hours.
3. Volatile-leg drawdown — APR was 200%, but the volatile token dropped 30%.
4. Stale parameters — the pool you entered yesterday is no longer the best.

The skill addresses each one with a hard, configurable gate, NOT with vibes.

## Operator-facing summary

```
status        → idle | scanning | entered <pool> | rotating | exiting
position      → { pool, entryTime, entryPrice, entryBalance, lpTokens, harvestedUsd }
risk score    → realtime, computed every cycle
last decision → { action, pool, reason }
```

## Prerequisites

- `onchainos` CLI ≥ 3.1.3 installed and `wallet login` completed
- An Agentic Wallet account with USDC/USDT on at least one supported chain
  (Solana, BSC, Polygon, Base, Arbitrum, Ethereum, X Layer)
- Native gas on the target chain (auto-swap from stables is supported but adds
  a hop; skill warns when gas falls below `MIN_GAS_RUNS` operations worth)

## Configuration

The skill reads its constraints from CLI flags or environment variables. ALL
values have sane defaults — pass nothing to use the defensive preset.

| Knob | Env var | Default | Meaning |
|------|---------|---------|---------|
| `--min-apr` | `YR_MIN_APR` | `25` | Skip pools below this APR |
| `--min-liquidity` | `YR_MIN_LIQUIDITY` | `500000` | USD floor on pool TVL |
| `--max-top-10` | `YR_MAX_TOP_10` | `60` | Reject if top-10 holders own > X% of LP |
| `--max-risk-level` | `YR_MAX_RISK` | `2` | OKX risk score cap (1=low, 2=med, 3=high) |
| `--stop-loss-pct` | `YR_STOP_LOSS_PCT` | `5` | Exit if volatile-token side drops > X% from entry |
| `--max-hold-hours` | `YR_MAX_HOLD_H` | `4` | Force re-evaluation after X hours regardless |
| `--rotation-improvement` | `YR_ROTATE_PCT` | `20` | Only rotate if next pool's APR is > X% better |
| `--reserve-pct` | `YR_RESERVE_PCT` | `0.20` | Keep this % of stables uninvested as buffer |
| `--chains` | `YR_CHAINS` | `bsc,polygon,base` | Comma-separated chain shortnames |
| `--scan-interval-sec` | `YR_SCAN_SEC` | `60` | How often to evaluate |
| `--dry-run` | `YR_DRY_RUN` | `false` | Log decisions, never broadcast |

> **Defaults are deliberately conservative.** Aggressive operators can override,
> but the skill will refuse to disable safety gates entirely (e.g.
> `--max-top-10 100` is rejected — you may set it as high as 90).

## Step 0 — Pre-flight

Run `../okx-agentic-wallet/_shared/preflight.md` (CLI version + checksum). Then:

1. `onchainos wallet status` → must show `loggedIn: true`. If not, instruct the
   user to run `onchainos wallet login <email>` then `onchainos wallet verify <code>`.
   The skill itself never collects emails or codes.
2. `onchainos wallet addresses` → cache the per-chain address map in memory.

## Step 1 — Discover candidates

For each configured chain, fetch DeFi product candidates:

```bash
onchainos defi list --chain <chain>                  # top APY products
onchainos defi search --token usdc --chain <chain>   # USDC-paired products
onchainos defi search --token usdt --chain <chain>   # USDT-paired products
```

Merge results, deduplicate by `investmentId`.

For each candidate, enrich with risk metrics:

```bash
onchainos token advanced-info --address <token> --chain <chain>
onchainos token holders     --address <token> --chain <chain>
onchainos token liquidity   --address <token> --chain <chain>
```

Hold these joined records in a working set; do NOT persist to disk (they grow
stale within minutes).

## Step 2 — Filter

Drop any candidate that fails ANY of the following:

| Gate | Source field | Rule |
|------|-------------|------|
| APR | `defi.list.apr` | `>= min-apr` |
| Liquidity | `defi.list.tvl` | `>= min-liquidity` |
| Holder concentration | `token.holders.top10Percent` | `<= max-top-10` |
| OKX risk score | `token.advanced-info.riskScore` | `<= max-risk-level` |
| Has stable leg | `defi.detail.underlyingToken[]` | At least one address ∈ {USDC, USDT, USD1, DAI} for that chain |
| Blacklist tags | `token.advanced-info.tags` | None of `honeypot`, `rugPull`, `scam`, `proxyContract`, `mintable` |
| Pool age | `defi.detail.poolCreatedAt` | `>= 24h` (no day-zero rugs) |

Sort survivors by `apr` descending. Tie-break by `tvl` descending.

## Step 3 — Decide

State machine:

```
                         scan
            ┌────────────► IDLE ◄──────────────┐
            │              │                   │
            │      enter   │   no candidates   │
            │              ▼                   │
   exit ────┤          HOLDING ────► ROTATE ───┤
            │              │                   │
            │   stop-loss  │  max-hold         │
            │              ▼                   │
            └─────────► EXITING ───────────────┘
```

Decision rules in order of precedence (later rules cannot override earlier):

1. **Stop-loss trigger** — if `currentTokenPrice / entryTokenPrice - 1 < -stopLossPct/100` → `EXITING`.
2. **Max-hold timeout** — if `now - entryTime > maxHoldHours * 3600 * 1000` → re-rank everything and either `ROTATE` to best survivor or `EXITING` if best is the same pool but APR has fallen below `minApr`.
3. **APR collapse** — if current pool's `apr < minApr` → `EXITING`.
4. **Better pool available** — if `bestSurvivor.apr / currentPool.apr - 1 > rotationImprovement/100` AND `bestSurvivor != currentPool` → `ROTATE`.
5. **Default** — `HOLDING`.

When IDLE and survivors exist → action = `enter` with `bestSurvivor`.

When IDLE and no survivors exist → action = `wait`. **Do NOT enter** a marginal
pool just to be invested.

## Step 4 — Execute

For each non-`HOLDING`/`wait` action, the skill emits an executable plan
**before** broadcasting:

```yaml
decision: rotate
from:
  pool: 0xabc...def (USDC/CAKE on PancakeV3)
  apr: 38.2
to:
  pool: 0x123...456 (USDT/MERL on Thena)
  apr: 71.4
sequence:
  - withdraw_lp:    onchainos defi withdraw --investment-id 9876 --address $ADDR --chain 56 --ratio 1
  - swap_to_stable: onchainos swap execute --from $TOKEN_OUT --to usdt --chain 56 --readable-amount $AMT
  - approve_target: onchainos defi invest --investment-id 8765 --address $ADDR --token usdt --amount $MIN_UNITS  # CLI handles approve+deposit atomically
slippage_budget: 0.5%
gas_budget_usd: 0.40
abort_if:
  - quote_slippage_exceeds: 1.5%
  - swap_quote_returns_no_route
  - balance_dropped_during_dry_run
```

If `--dry-run` is set, log this plan and exit with code 0. Otherwise execute
each step, capturing tx hashes. Steps are sequential; a failure aborts the
remaining steps and the skill calls back to `EXITING` rules — partial state is
explicitly tracked.

## Step 5 — Monitor & Loop

After execution (or wait), update internal state and either:
- Sleep `scanIntervalSec` seconds and loop, OR
- Exit with code 0 (when invoked from cron / pm2 — the caller handles the loop).

Persist nothing private to disk. The only persisted artifact is the public
decision log: `~/.polybot-yield-rotator/decisions.ndjson`. Each line:

```json
{"ts":1778370000,"action":"rotate","from":"0xabc","to":"0x123","reason":"+87% APR","gasUsd":0.40}
```

This decisions log is the **observability spine** of the skill — judges, the
operator, and post-hoc backtesters can all read it without privileged access.

## Risk Controls (summary)

| Layer | Mechanism | Configurable |
|-------|-----------|--------------|
| **Discovery** | Only OKX-aggregated products from `defi list/search` (vetted protocols) | No |
| **Filter** | 7 hard gates — APR, TVL, holder concentration, OKX risk, stable leg, tags, age | Yes (within bounds) |
| **Sizing** | `reservePct` always held back as cash; never deploy 100% | Yes (≥10%) |
| **Hold** | Max-hold timer forces re-evaluation regardless of P&L | Yes |
| **Stop-loss** | Volatile-leg drawdown > threshold → exit | Yes |
| **Slippage** | Per-trade and per-rotation slippage budgets, abort on breach | Yes |
| **Idempotency** | Decision log persisted; never re-execute the same plan | No |
| **Dry-run** | Full plan emitted, zero broadcast | Yes |

## Failure modes the skill explicitly handles

| Symptom | Skill response |
|---------|---------------|
| `defi search` returns 0 candidates | Action = `wait`. Sleep one cycle, do NOT loosen filters. |
| `defi invest` returns 503 / RPC error | Retry with exponential backoff (3 attempts). On final failure, action = `EXITING`. |
| Cross-chain swap quote unavailable | Skip rotations that require swap; remain HOLDING. |
| Wallet session expired mid-run | Halt with a clear "re-login required" message; persist current position so the next run resumes correctly. |
| Pool's `riskScore` jumps to 3+ between cycles | Force `EXITING` regardless of P&L — safety overrides yield. |

## Observability hooks

Every decision call emits a structured event consumable by any log shipper:

```json
{
  "ts": 1778370000,
  "skill": "polybot-yield-rotator",
  "phase": "decide",
  "candidates": 7,
  "survivors": 3,
  "winner": {"pool": "0x123", "apr": 71.4, "tvl": 1840000},
  "current": {"pool": "0xabc", "apr": 38.2, "holdMins": 92},
  "decision": "rotate",
  "reason": "+87% APR vs current"
}
```

A single `--status` invocation prints the latest snapshot:

```bash
$ polybot-yield-rotator --status
state:        HOLDING
chain:        bsc
pool:         USDC/CAKE on PancakeV3 (0xabc...def)
apr_at_entry: 38.2%
apr_now:      35.8%
hold_time:    92 min
tokenA_pnl:   +0.3%
unrealized:   +$0.42
next_check:   54s
```

## Test plan

Reproducible from a fresh wallet:

1. `polybot-yield-rotator --dry-run --chains bsc --min-liquidity 100000` → must emit a non-empty decision plan within one cycle.
2. Force a stop-loss by overriding `--stop-loss-pct 0.001` mid-run → must transition to `EXITING` on next cycle.
3. Set `--rotation-improvement 1000` (impossible threshold) → must stay `HOLDING` indefinitely.
4. Kill the process mid-rotation → on restart with no flags, must resume the in-flight plan from the persisted state file (or emit a `restart aborted partial rotation` warning if the in-flight tx already landed).

## Mapping to onchainOS commands

| Step | onchainOS subcommand |
|------|---------------------|
| Discover | `defi list`, `defi search`, `defi support-platforms` |
| Filter | `token advanced-info`, `token holders`, `token liquidity` |
| Detail | `defi detail`, `defi rate-chart`, `defi tvl-chart` |
| Enter | `defi invest` |
| Track | `defi positions`, `defi position-detail` |
| Rotate | `defi withdraw` → `swap execute` → `defi invest` |
| Exit | `defi withdraw`, `defi collect` |

## License

MIT — see [LICENSE](../../LICENSE).
