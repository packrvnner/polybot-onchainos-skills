# Polybot OnchainOS Skills

Two production-grade agent skills built on top of OKX OnchainOS, designed for
the **OKX Agentic Trading Contest — Skill Quality Prize** track.

Both skills follow the canonical `SKILL.md` + `references/cli-reference.md`
structure used by [okx/onchainos-skills](https://github.com/okx/onchainos-skills),
so they install via the same `npx skills add ...` flow.

| Skill | Category | What it does |
|-------|----------|-------------|
| [`polybot-yield-rotator`](skills/polybot-yield-rotator/) | On-chain autonomous yield strategy | Continuously scans aggregated DeFi pools, ranks by safety-weighted APR, enters the best, and rotates only when meaningfully better — with stop-loss, max-hold, and 7 hard risk gates. |
| [`polybot-momentum-trader`](skills/polybot-momentum-trader/) | Trading analysis | Short-window momentum strategy with circuit breakers, paper-mode default, optional LLM advisor (gate or advisory), and an offline auto-tuner that adapts gate thresholds from the live decision ledger. |

## Design principles

These skills are deliberately opinionated about what **doesn't** belong in an
agent skill:

1. **No silent overrides.** Every decision is logged with its inputs, gates,
   and outcome. The decision ledger is the observability spine of the skill.
2. **Default-safe.** Both skills default to dry-run / paper mode. The operator
   must explicitly pass `--live` to broadcast. Most retail-bot disasters happen
   because the default mode is "send it."
3. **Halts cannot self-clear.** Filesystem-based halt tokens require human
   acknowledgement. Auto-resume code is almost always the bug.
4. **No private state stays in memory.** Sessions, addresses, and decisions are
   either ephemeral (in-memory only) or public (NDJSON ledger). Keys never
   leave the OKX TEE; the skills never write keys, OTPs, or private payloads.
5. **Onchainos as the source of truth.** Discovery, risk metrics, swap routing,
   and broadcast all flow through `onchainos` CLI calls — the skills do not
   hardcode token addresses, RPC endpoints, or DEX routers.

## Install

```bash
# Once published, install via the standard skills CLI
npx skills add packrvnner/polybot-onchainos-skills
```

Or symlink directly into your agent's skills directory:

```bash
git clone https://github.com/packrvnner/polybot-onchainos-skills
ln -s "$PWD/polybot-onchainos-skills/skills/polybot-yield-rotator" \
      ~/.claude/skills/polybot-yield-rotator
ln -s "$PWD/polybot-onchainos-skills/skills/polybot-momentum-trader" \
      ~/.claude/skills/polybot-momentum-trader
```

## Prerequisites

- `onchainos` CLI ≥ 3.1.3 — see https://github.com/okx/onchainos-skills
- An Agentic Wallet account (`onchainos wallet login <email>` then
  `onchainos wallet verify <code>`)
- Native gas on the chains you want to operate on (Solana SOL, BSC BNB,
  Polygon POL, etc.)

## Heritage

The strategies wrap two long-running components from
[`polybot`](https://github.com/packrvnner/polybot), a personal trading bot:

- `yield-chaser.ts` — the discovery+rotation engine that powers the yield
  rotator skill. Polybot uses this to chase APRs across BSC/Polygon stable
  pools with ≥ $500K liquidity and ≤ 60% top-10 holder concentration.
- `btc-5m-momentum.ts` (52× referenced in polybot's hot path) — the source of
  the momentum trader's signal model, circuit breakers, and decision ledger
  format.

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

These skills broadcast real on-chain transactions when run with `--live`. The
authors take no responsibility for losses. Read each skill's `SKILL.md` and
`cli-reference.md` end-to-end before flipping `--live` mode. The defaults are
deliberately conservative; any operator override that disables a safety gate
should be considered carefully.
