# polybot-yield-rotator — CLI Reference

This document exhaustively maps every onchainOS CLI call the skill makes, its
required arguments, expected output shape, and what the skill does with the
result.

## Pre-flight

```bash
onchainos --version                                 # ensure >= 3.1.3
onchainos wallet status                             # must show loggedIn: true
onchainos wallet addresses                          # cache per-chain address map
```

## Discovery

### `defi list`

```bash
onchainos defi list --chain <chain>                 # e.g. bsc, polygon, solana
```

Returns top yield products on a chain. Skill consumes:
- `investmentId` — primary key for all subsequent calls
- `name` — display
- `apr` — float (the candidate metric)
- `tvl` — float USD
- `productGroup` — `SINGLE_EARN | DEX_POOL | LENDING`
- `platform.name`, `platform.id`

### `defi search`

```bash
onchainos defi search --token <symbol> --chain <chain> [--platform <names>] [--product-group <g>]
```

Used to bias toward stablecoin-paired pools. Same return shape as `defi list`.

### `defi detail`

```bash
onchainos defi detail --investment-id <id>
```

Required before any `invest` / `withdraw`. Skill consumes:
- `underlyingToken[].tokenAddress` (to look up decimals)
- `poolCreatedAt` (age check)
- `feePercent`
- `slippageRange.min/max`

## Risk enrichment

### `token advanced-info`

```bash
onchainos token advanced-info --address <token> --chain <chain>
```

Skill consumes:
- `riskScore` (1..3+)
- `tags[]` — flag any of `honeypot`, `rugPull`, `scam`, `proxyContract`, `mintable`
- `top10HoldPercent`
- `verifiedContract: bool`

### `token holders`

```bash
onchainos token holders --address <token> --chain <chain>
```

Cross-checks top-10 concentration when `advanced-info` doesn't carry it.

### `token liquidity`

```bash
onchainos token liquidity --address <token> --chain <chain>
```

Provides up-to-the-minute pool depth used for slippage budgeting.

## Execution

### `defi invest`

```bash
onchainos defi invest \
  --investment-id <id> \
  --address <wallet> \
  --token <symbol_or_addr> \
  --amount <minimal_units> \
  [--chain <chain>] \
  [--slippage <pct>]
```

Atomic: CLI handles approve + deposit. Returns tx hashes for both.

### `defi withdraw`

```bash
onchainos defi withdraw \
  --investment-id <id> \
  --address <wallet> \
  --chain <chain> \
  [--ratio 1.0]
```

Skill always passes `--ratio 1.0` for full exit; partial exits are reserved for
the `rotate` action where part of the position remains while a new one is
opened (currently unimplemented — the skill exits-then-re-enters).

### `defi collect`

```bash
onchainos defi collect \
  --address <wallet> \
  --chain <chain> \
  --reward-type all \
  [--investment-id <id>]
```

Called once per cycle while HOLDING to harvest accrued rewards into stables.

### `swap execute`

```bash
onchainos swap execute \
  --from <token_addr> \
  --to <token_addr> \
  --chain <chain> \
  --readable-amount <n> \
  --wallet <addr> \
  --slippage <pct>
```

Used during rotation to convert the withdrawn LP tokens into the new pool's
required deposit asset.

## Position tracking

### `defi positions`

```bash
onchainos defi positions \
  --address <wallet> \
  --chains <chain1>,<chain2>,...
```

Emitted in `--status`. Cross-checks the skill's in-memory state against on-chain
ground truth — divergence triggers a halt.

### `defi position-detail`

```bash
onchainos defi position-detail \
  --address <wallet> \
  --chain <chain> \
  --platform-id <pid>
```

MUST be called immediately before every `defi withdraw` (skill never reuses
stale position-detail data).

## Charts (optional, observability only)

### `defi rate-chart`

```bash
onchainos defi rate-chart --investment-id <id> --time-range 7d
```

Skill uses 7d APR slope as a tiebreaker between two pools with similar current
APR — prefers the one with rising APR.

### `defi tvl-chart`

```bash
onchainos defi tvl-chart --investment-id <id> --time-range 24h
```

Skill flags pools whose TVL has dropped > 30% in 24h as `tvl_collapsing` and
de-prioritises them even if they pass the static `--min-liquidity` gate.

## Error code handling

| Code | Source | Skill response |
|------|--------|---------------|
| `82000` | `swap quote/execute` | "Insufficient liquidity" — abort that swap, re-rank, retry |
| `82104/82105/82106` | `cross-chain *` | Permanently unsupported pair — mark and skip |
| `81362` | broadcast risk | Honeypot warning — STOP, surface to operator, do NOT pass `--force` |
| `50125` | regional | Switch proxy or surface "service unavailable in region" |
| `Session expired` | `defi *` requiring auth | Halt, persist state, prompt re-login |
| `403 / -32051 (RPC disabled)` | gateway broadcast | Switch to backup RPC if configured, else halt |

## Configurable verbosity

```bash
polybot-yield-rotator --log-level debug | info | warn | error
```

`debug` includes raw onchainOS responses; `info` is the default and includes one
structured event per phase per cycle.
