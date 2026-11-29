# btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/meongs123/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/meongs123/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Bot for make.fun ["BTC scalp race on 1-minute bars"](https://make.fun/bounty/btc-race-4h-20261129-1500)
(btc-race-4h-20261129-1500): trades cbBTC/USDC on 1-minute bars, $1,000 paper,
orders fill at the next bar's open, 4 bps fee + 2 bps slippage + pool impact.

## Strategy: DipCore-VolScalp

The dev window is flat-then-volatile (1,440 1-minute bars, 30.6% flat,
+1.04% end to end, median non-zero 1-minute move 1.9 bp against a ~15 bp
round-trip cost at $110). Scalping every minute dies on cost; the money is
in dip-riding with a long-enough hold plus a volatility-gated scalp for
trade count. Two layers share one long-only position, at most one order
per batch:

- **Core (the PnL engine):** buy **$750** when the close sits **60+ bp
  below the trailing 60-bar high** (max close over the last 61 closes).
  Exit the whole position at **+100 bp** take-profit, **-80 bp**
  stop-loss, or a **120-bar** time stop, all measured from the entry
  decision's close.
- **Scalp (the trade-count engine):** only when the trailing 30-bar
  high-low range (last 31 bars) is **>= 40 bp** (tier 1). While the gate is open,
  buy a **$110** tranche when the close prints **above the previous
  bar's high**. Exit that tranche alone at **+25 bp** take-profit,
  **-20 bp** stop-loss, or a **15-bar** time stop.
- **Quiet-window tier (v2):** when the 30-bar range sits in **[20, 40) bp**
  AND the close breaks the previous bar's high by **>= 2 bp**, the gate
  opens for a quick scalp instead — same $110 tranche, tighter exits
  (**+20 bp / -15 bp / 10-bar** stop). Every scalp entry, either tier,
  additionally requires the close to clear the previous bar's high by
  **>= 3 bp** (noise-breakout filter). Walk-forward tuning (70 candidates
  over 63 training windows + 21 held-out windows): the two-tier gate
  lifts the held-out trade-bar hit-rate from 33% to 71% at essentially
  unchanged dev PnL; pacing and dynamic sizing were tested and rejected
  (pacing bled dev PnL, dynamic sizing went negative on dev).
- **Why $110, not $100:** a $100 tranche that falls 15 bp is worth
  $99.85, under the $100 minimum notional, so its stop-loss sell is
  rejected and the tranche gets stuck long. $110 exits stay above
  $108.60 on every dev move, so every exit actually fills (verified:
  zero `below_min_notional` rejections on the dev replay).
- Priority per batch: core exit, scalp exit, scalp entry, core entry.
  Every order carries `max_slippage_bps` 100. Fills are reconciled from
  the next batch's fill reports — an order is never assumed filled; a
  rejected buy clears its pending tranche, a rejected sell keeps its
  tranche for a retry next bar.

All integer math, no floats, no randomness, no wall clock, no network,
no files. Deterministic: two runs on the same data produce byte-identical
replies.

## Local grade (dev window, 1,440 bars)

`grade-local --driver process` on the kit (Python 3.13.18), commit
`971bce1` (v2):

- Net PnL **6.801153 USDC**, **88 trades**, win rate 0.20, max drawdown
  **1.42%**, exposure 0.205167394, sharpe 0.013651623, fees $6.10
  (net PnL at 2x fees still +$0.70), **0 rejected**,
  guardrails met, L1 regrade reproduced byte for byte.
  `action_log_sha256 fa13942e7c440b42b421934fc29d93cae6b6e955f22bbbba23834cc148ec4674`
  `result_sha256 810730ff1717ec7f95d53f78d2fcfb10d5d6c2c963e43888ba3cbeed0a699ae1`
  (process driver: the server's node is v26.13.1 vs local v22.23.4, so
  the server's result hash will differ; the score itself is the bot's).
- The same numbers come out of an independent wire-level replay of the
  real bot (own driver, kit harness fill math): +$6.80, 88 trades
  (46 buys / 42 sells), worst sell -$6.51, fees $6.10, zero rejections
  of any kind.
- Cold-start 240-bar blocks (honest race proxy): trades
  **[14, 6, 6, 12, 21, 32]** — 20+ trades in 2 of 6 blocks; the bot
  qualifies on dev, the race bar depends on race-window volatility.
  Held-out walk-forward (21 fresh 240-bar proxy windows, never tuned on):
  15/21 windows hit the 20-trade bar (v1: 7/21).
- Determinism: two full dev runs of the real bot produce byte-identical
  action logs (sha256 `f753a0a88127f7ae3c81370aaaf971e12f3f4802bdf63bc71538da3ebfdeaa04`).

v1 (commit `b6ae1f5`, single 40 bp gate, no break filter) graded
+$7.02 / 78 trades, 1.30% DD, fees $5.66, 0 rejected,
`action_log_sha256 f1c86668a9e7ec08e9840cb13841ffa53781339a3b1b5aa83383617229195d97`.
v2 trades $0.22 of dev PnL for the higher trade-bar hit-rate above.

## Verification note — the quant's +$2.60 does not reproduce, and why

The quant report quotes dev **+$2.60 / 93 trades** for this design. That
number is not reproducible by the design as described: the quant's
backtest (`validate_final.py` / `final.py`) stores the previous-bar high
in dollars (`h / 1e5`, ~$59,000) but compares it against closes in raw
price-scale integers (~5,900,000,000), so `close > previous high` is
always true and the scalp buys on *every* volatility-gated bar. Fixing
only that units mismatch in the backtest reproduces the v1 bot exactly:
+$7.02, 78 trades, 32% win, 1.30% DD, worst -$6.51, fees $5.66; the v2
backtest likewise reproduces the v2 bot exactly (+$6.80, 88 trades,
26% win, 1.42% DD). This bot implements the design as written
(consistent units throughout), which beats the buggy-backtest numbers on
dev PnL (+$6.80 vs +$2.60) and drawdown (1.42% vs 1.55%) with identical
race-bar compliance (2 of 6 cold blocks >= 20 trades). A fill-price exit
reference was also tested (+$6.46 / 80 trades) and not used: exits are
measured from the entry decision's close, exactly as the backtest codes them.

## Files

- `main.py` — the bot (Python 3.13, stdlib only, single file)
- `.makefun/owner.json` — payout wallet claim file
