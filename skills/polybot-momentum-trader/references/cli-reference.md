# polybot-momentum-trader — CLI Reference

## Pre-flight

```bash
onchainos --version                                 # ensure >= 3.1.3
onchainos wallet status                             # must show loggedIn: true
onchainos wallet addresses                          # cache per-chain address map
```

## Candles & price

### `market kline`

```bash
onchainos market kline \
  --chain <chain> \
  --pair <pair_address> \
  --timeframe <m> \
  --limit <n>
```

Returns OHLCV bars. Skill consumes `closes[]`, `volumes[]`, `timestamps[]`.

### `market price`

```bash
onchainos market price --chain <chain> --address <token>
```

Used for the quote-freshness and spread checks.

### `market price-info`

```bash
onchainos market price-info --chain <chain> --address <token>
```

Returns mid / bid / ask / lastTrade timestamps. Skill computes
`spread_bps = (ask - bid) / mid * 10000` and `quote_age_ms = now - lastTrade`.

## Risk gate

### `token advanced-info`

```bash
onchainos token advanced-info --address <token> --chain <chain>
```

If `tags[]` includes `honeypot|rugPull|scam|proxyContract|mintable`, the cycle
is skipped regardless of signal strength.

### `token liquidity`

```bash
onchainos token liquidity --address <token> --chain <chain>
```

If pool's `liquidityUsd < minLiquidityUsd`, skip — the size budget cannot be
filled without unacceptable slippage.

## Sizing & balance

### `wallet balance`

```bash
onchainos wallet balance --account <id> --chain <chain>
```

Skill verifies the from-token balance is at least `perTradeCapUsd × 1.05`
before issuing a swap quote.

## Execution

### `swap quote`

```bash
onchainos swap quote \
  --from <from_token> --to <to_token> \
  --chain <chain> \
  --readable-amount <usd_amount>
```

Verifies a route exists and the implied slippage is within budget BEFORE
broadcasting.

### `swap execute`

```bash
onchainos swap execute \
  --from <from_token> --to <to_token> \
  --chain <chain> --wallet <addr> \
  --readable-amount <usd_amount> \
  --slippage <pct> \
  --gas-level <slow|average|fast>
```

Atomic quote → approve (if needed) → swap → broadcast. Returns `txHash`.

## Recovery

### `gateway orders`

```bash
onchainos gateway orders --address <wallet> --chain <chain>
```

Used after a perceived stuck transaction — pulls in-flight order status.

### `gateway broadcast`

```bash
onchainos gateway broadcast --chain <chain> --raw-tx <hex>
```

Manual-only fallback for re-broadcasting a known-good signed tx that didn't
propagate. The skill never auto-broadcasts; this is documented for operators
debugging stuck txs.

## Observability surfaces

```bash
polybot-momentum-trader --status                    # current state, halts, today's PnL
polybot-momentum-trader --ledger --since 24h        # decisions in the last day
polybot-momentum-trader --ledger --advisor-only     # only entries that hit the advisor
polybot-momentum-trader --halts                     # list any halts in effect
```

## Halt management (operator-only)

Halts are filesystem-based to make accidental auto-resume impossible.

```bash
ls ~/.polybot-momentum/halts/                       # see active halts
rm ~/.polybot-momentum/halts/consecutive-loss.lock  # clear after manual review
```

## Error code handling

| Code | Source | Skill response |
|------|--------|---------------|
| `82000` | `swap quote/execute` | Liquidity gone — abort cycle, log, retry next cycle |
| `82105/82106` | `cross-chain *` | Pair unsupported — fall back to single-chain swap |
| `81362` | broadcast risk | Risk warning — STOP, log, do NOT pass `--force` |
| `Session expired` | wallet auth | Halt with `auth_expired` halt token; needs operator |
| RPC failures | `gateway *` | Retry up to 3 times with backoff; on persistent failure log and exit clean |
| Quote staleness | computed locally | Skip cycle |
