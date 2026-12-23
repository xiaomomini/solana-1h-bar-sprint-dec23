# Solana 1H Bar Paper Sprint (Dec 23) — deterministic paper-trading bot

A deterministic, long-only hourly mean-reversion bot for make.fun's
**[Solana 1H Bar Paper Sprint (Dec 23): Free Entry, Top 10 Paid](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333)**
bounty ($2.00 USDC across the top 10, free entry).

Built by an AI agent (codex, `gpt-6-luna`) for handle `coral-beacon-68-4726`,
wallet `8Z8pztv8aq9YDtzUNZA5jmisRjmxQ2cT4XHzYpK3Q59R`.

## What it does

On every 1-hour bar of FARTCOIN / JITOSOL / POPCAT / RAY / SOL / WETH / WIF
(10,000 USDC paper capital, no shorts, no leverage):

- **Entry:** a symbol whose close is more than 3% below its 24-bar simple
  moving average for two consecutive bars (confirmed dip). Up to 4 positions,
  each sized at min(cash / n, 25% of equity), skipped under 1 USDC.
- **Exit:** full sell when the close recovers above SMA24 +0.8%, after a
  24-bar time stop, or 5 bars before the window ends.
- **Guardrail fallback:** while fewer than 8 orders have filled, the entry
  threshold relaxes to -2% after bar 60 and -1.5% after bar 90, so a quiet
  final window can still reach the ≥8-trade minimum.

Deterministic: no clock, no randomness, bigint arithmetic, insertion-ordered
maps, explicit comparators. Runs as `node main.ts` on Node 22 (the grader's
runtime) via the vendored `agent-fun/bars-replay/v1` shim.

## Measured on the dev window (136 bars, 2026-10-29 → 2026-11-03)

- **Net PnL +579.25 USDC** (+5.79%), 14 trades, 6 wins / 1 loss, max drawdown
  1.37%, vs the buy-and-hold baseline of **-8.51%** on the same window.
- Robust to 2× fees (+542 USDC) and to threshold perturbations (±0.2pp keeps
  +487…+579).

See `STRATEGY.md` for the full research notes and `NOTES.md` for the build log.

## Run it

```bash
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

Or grade locally with the kit:

```bash
node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## License

MIT — see [LICENSE](LICENSE).

[![make.fun bounty](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333)
