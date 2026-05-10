---
name: polybot-momentum-trader
description: "Short-window momentum trader for Agentic Wallet that detects directional drift on configurable timeframes (default 5-minute) and trades through OKX OnchainOS swap execute. Combines a price-delta signal with volume z-score gating, an LLM advisory layer (advisory or hard-gate), and circuit breakers (consecutive losses, daily loss cap, per-trade size cap). Paper-mode by default. Designed for autonomous cron-driven invocation. Triggers: 'trade BTC momentum', 'trade ETH momentum', 'short-term directional bot', 'auto-trade signals', 'momentum strategy', 'trend-following bot', 'breakout detector', 'auto trade with circuit breakers', '动量交易', '短线突破', '趋势策略'. Do NOT use for: passive yield (use polybot-yield-rotator), one-shot manual swaps (use okx-dex-swap), copy-trading (use okx-dex-trenches), or arbitrage scanning (use signal-driven arb skills)."
license: MIT
metadata:
  author: packrvnner
  version: "1.0.0"
  homepage: "https://github.com/packrvnner/polybot-onchainos-skills"
  upstream: "https://github.com/okx/onchainos-skills"
  category: "trading analysis"
---

# Polybot Momentum Trader

A short-window momentum strategy that respects three things most retail bots
ignore: **circuit breakers**, **paper-mode by default**, and **an honest
record of every decision, win OR loss**.

CLI arguments and full machine-readable invocation are in
[`references/cli-reference.md`](references/cli-reference.md).

## What the strategy actually does

For a configured `(symbol, timeframe)` pair (e.g. `BTC/USDC, 5min`), each
decision cycle:

1. Pull the last `lookbackBars` candles via `onchainos market kline`.
2. Compute three signals:
   - **Δ price** over the lookback window in basis points
   - **Volume z-score** vs the trailing 30-bar mean
   - **Volatility regime** via realized stdev (used to size, not gate)
3. Combine into a single `signal_strength ∈ [-1, +1]`. Long-only by default;
   `--short-allowed` enables shorts (where the chain has a perp venue mapped).
4. Apply gates:
   - `|signal_strength| >= --min-strength`
   - All circuit breakers pass
   - Spread on the target market is below `--max-spread-bps`
   - Quote freshness is within `--quote-staleness-ms`
5. (Optional) Consult the LLM advisor (Claude / GPT) for second opinion in
   `gate` mode (LLM must agree) or `advisory` mode (logged but not blocking).
6. Size the trade with risk-parity vs realized vol, capped by
   `--per-trade-cap-usd` and total exposure capped by `--max-exposure-usd`.
7. Execute via `onchainos swap execute` (or paper-trade if `--paper`).
8. Record outcome to the **decision ledger** for the auto-tuner.

## Why circuit breakers come first

Every retail strategy looks great until it doesn't. The skill enforces THREE
brakes that fire automatically and cannot be disabled at runtime:

| Brake | Condition | Effect |
|-------|-----------|--------|
| `consecutive-loss-halt` | N losing trades in a row (default 3) | Strategy pauses for the rest of the day |
| `daily-loss-cap` | Cumulative day-of P&L falls below $-X (default $-3) | Pauses until UTC day rollover |
| `weekly-drawdown-halt` | Trailing 7-day P&L falls below $-Y | Pauses until human ack |

The skill writes a halt token to `~/.polybot-momentum/halts/<reason>.lock`.
Operators clear halts manually — the skill refuses to self-clear because most
auto-resume code is the bug.

## Configuration matrix

```
core
  --pair <token-pair>           e.g. BTC-USDC; resolved on the configured chain
  --chain <chain>               default: solana
  --timeframe <m>               candle width: 1, 5, 15, 60 (minutes)
  --lookback-bars <n>           default: 6  (so 5m × 6 = 30 minutes of memory)

signal
  --min-delta-bps <n>           default: 5
  --min-volume-z <n>            default: 1.5
  --min-strength <0..1>         default: 0.4

risk
  --per-trade-cap-usd <n>       default: 1.05
  --max-exposure-usd <n>        default: 6
  --consecutive-loss-halt <n>   default: 3
  --daily-loss-cap-usd <n>      default: 3
  --weekly-drawdown-cap-usd <n> default: 12

market microstructure
  --max-spread-bps <n>          default: 30
  --quote-staleness-ms <n>      default: 1500
  --min-liquidity-usd <n>       default: 800

llm advisor
  --llm-mode <gate|advisory|off>  default: advisory
  --llm-min-confidence <0..100>   default: 75

execution
  --paper                       default: TRUE — must explicitly pass --live
  --slippage-pct <n>            default: 0.5
  --gas-priority <slow|avg|fast> default: avg
```

## Step 0 — Pre-flight

Same as polybot-yield-rotator's pre-flight: read shared preflight, verify CLI
version, confirm `wallet status` shows `loggedIn: true`. Cache addresses.

If the pair's quote chain has no Agentic Wallet address (e.g. user asks for
Solana but only has EVM accounts), abort with a clear error.

## Step 1 — Pull candles

```bash
onchainos market kline \
  --chain <chain> \
  --pair <pair_address> \
  --timeframe <m> \
  --limit <lookbackBars + 30>      # extra 30 for volume/vol baselines
```

Validate: response timestamps are monotonic, no gaps > 1.5× the timeframe (gap
indicates a thin venue — abort this cycle).

## Step 2 — Compute signals

```python
delta_bps = (close[-1] - close[-lookbackBars]) / close[-lookbackBars] * 10_000

vol_window  = volumes[-30:]
vol_zscore  = (volumes[-1] - mean(vol_window)) / stdev(vol_window)

returns     = log_returns(closes[-30:])
realized_vol = stdev(returns) * sqrt(timeframeBarsPerDay)

# Compose
direction = sign(delta_bps)
strength  = clip(
              abs(delta_bps) / (10 * minDeltaBps)        # how far past threshold
              * tanh(vol_zscore / minVolumeZ)             # volume confirmation
              * (1 / (1 + abs(realized_vol - 0.02)))      # prefer normal-vol regimes
            , 0, 1)
```

## Step 3 — Gates

In order; failing any one short-circuits the cycle:

1. `strength >= minStrength`
2. None of the circuit-breaker locks are present
3. `spread_bps <= maxSpreadBps` (read from `onchainos market price`)
4. `quote_age_ms <= quoteStalenessMs`
5. Pair `liquidityUsd >= minLiquidityUsd`
6. (If `llmMode=gate`) advisor returns `confidence >= llmMinConfidence` AND its
   directional verdict matches `direction`
7. Wallet has at least `perTradeCapUsd × 1.05` of the from-token (5% buffer
   for slippage, gas, and rounding)

## Step 4 — LLM advisor (optional)

If `llmMode != off`, send the advisor:
```json
{
  "pair": "BTC-USDC",
  "timeframe": "5m",
  "now_ts": 1778370000,
  "candles_tail": [...last 6 closes/volumes...],
  "delta_bps": 17.4,
  "vol_zscore": 2.1,
  "realized_vol": 0.025,
  "proposed_action": "long",
  "proposed_size_usd": 0.95
}
```

The advisor must respond with `{ direction, confidence, rationale }`. The skill
logs the rationale verbatim regardless of `gate`/`advisory` mode — no silent
overrides.

## Step 5 — Sizing

```
target = min(perTradeCapUsd, currentExposureRoom)
sizeUsd = target * strength * (1 - clamp(realized_vol/0.05, 0, 0.5))
```

The `(1 - …)` term scales DOWN size during high-vol regimes — exactly opposite
to what overconfident operators do. Capped between `[$1.05, perTradeCapUsd]`
because OKX enforces a $1 marketable-order minimum.

## Step 6 — Execute

```bash
# Long entry
onchainos swap execute \
  --from <stable> --to <volatile> \
  --chain <chain> --wallet <addr> \
  --readable-amount <sizeUsd> \
  --slippage <slippagePct> --gas-level <gasPriority>

# Exit at next cycle's reverse signal, or on time-stop / take-profit / stop-loss
```

Time-stop default = 3 × timeframe. Take-profit default = 2 × `delta_bps`-equivalent.
Stop-loss default = `-1 × delta_bps`-equivalent.

In `--paper` mode the skill computes the same trade plan but logs it instead of
broadcasting. Paper trades are tagged in the decision ledger so the auto-tuner
can include them in its training set without polluting realized P&L.

## Step 7 — Score & feed auto-tuner

After the position closes (signal flip / time-stop / TP / SL), append to the
ledger:

```json
{
  "ts_open":  1778370000,
  "ts_close": 1778370900,
  "side":     "long",
  "size_usd": 0.95,
  "entry":    62810.4,
  "exit":     62847.1,
  "pnl_usd":  +0.0055,
  "fees_usd": -0.0002,
  "net_usd":  +0.0053,
  "signal": {
    "delta_bps":  17.4,
    "vol_zscore": 2.1,
    "strength":   0.62
  },
  "advisor": { "direction":"long", "confidence":78, "agreed":true },
  "exit_reason": "tp"
}
```

The auto-tuner (a separate offline script in this repo) reads the last 7 days of
ledger entries and re-fits the gate thresholds (`minDeltaBps`, `minVolumeZ`,
`minStrength`) by maximizing **net P&L per executed trade subject to a max
drawdown constraint**. It then writes a new `tuned-config.json` which the live
skill picks up at the next cycle boundary.

## Risk Controls (summary)

| Layer | Mechanism |
|-------|-----------|
| Default mode | Paper — must explicitly pass `--live` |
| Per-trade cap | `--per-trade-cap-usd` (default $1.05) |
| Total exposure cap | `--max-exposure-usd` (default $6) |
| Three independent halts | consecutive-loss, daily-loss, weekly-drawdown |
| Spread + staleness gates | reject illiquid or stale-quote markets |
| LLM advisor | optional second opinion, with audit trail |
| Auto-tuner | adapts gates from realized outcomes (offline, not live) |
| Halt tokens | filesystem locks; humans clear them, never the skill |

## Observability

Each cycle emits one structured event:

```json
{
  "ts": 1778370000,
  "skill": "polybot-momentum-trader",
  "phase": "decide",
  "pair": "BTC-USDC",
  "delta_bps": 17.4,
  "vol_z": 2.1,
  "strength": 0.62,
  "gates": {"strength":true,"halts":true,"spread":true,"freshness":true,"liquidity":true,"llm":true,"balance":true},
  "decision": "open_long",
  "size_usd": 0.95,
  "paper": false,
  "tx_hash": "0x..."
}
```

`--status` prints the live picture:

```
state:        OPEN_LONG
pair:         BTC-USDC on solana
size:         $0.95
entry:        62810.4 (12s ago)
unrealized:   +$0.005 (+0.5%)
halts:        none
last_signal:  Δ +17.4bp · vol-z 2.1 · strength 0.62
todays_pnl:   +$0.07 over 4 trades (3W/1L)
```

## Test plan

1. `--paper --pair BTC-USDC --chain solana --timeframe 5m` for 24h → verify the
   ledger has plausible entries (Δ-bps within historical bounds, sizes within
   caps, no halts triggered absent real losses).
2. Force consecutive-loss halt by manually editing 3 entries to negative P&L
   → next cycle must skip with `halt:consecutive-loss`.
3. Set `--llm-mode gate --llm-min-confidence 99` → expect zero entries (advisor
   rarely hits 99 confidence) — exercises the gate path without false positives.
4. Restart mid-position → state must rehydrate from the ledger; the open
   position must continue to be monitored, not duplicated.
5. With `--live` and a tiny `--per-trade-cap-usd 1.05`, run for 1 hour → at
   most one or two real entries should appear (signal is rare); verify all
   ledger fields are populated, including `tx_hash`.

## Mapping to onchainOS commands

| Step | onchainOS subcommand |
|------|---------------------|
| Candles | `market kline`, `market candlesticks-history` |
| Quote / spread | `market price`, `market price-info` |
| Pair info | `token search`, `token liquidity` |
| Risk gate | `token advanced-info` (skip if blacklist tag) |
| Execute | `swap quote`, `swap execute` |
| Confirm tx | `gateway orders`, `gateway broadcast` (only when manually re-broadcasting a stuck tx) |
| Wallet | `wallet status`, `wallet addresses`, `wallet balance` |

## License

MIT — see [LICENSE](../../LICENSE).
