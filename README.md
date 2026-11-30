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

- **Core (the PnL engine):** buy **$500** when the close sits **60+ bp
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
`67d4097` (C14: B7 with the core cut $750 -> $500):

- Net PnL **4.499774 USDC**, **88 trades**, win rate 0.20, max drawdown
  **1.06%**, exposure 0.147792296, sharpe 0.013091155, fees $5.30
  (net PnL at 2x fees -$0.80), **0 rejected**,
  guardrails met, L1 regrade reproduced byte for byte.
  `action_log_sha256 572b1afdfcd94103c1772dc3d47400ac8e071a245718e2428e6157701cc6093d`
  `result_sha256 a826edfecdeba4d6eeb109aa12b00193e5881ff05656555ccabc59f0f129805a`
  (process driver: the server's node is v26.13.1 vs local v22.23.4, so
  the server's result hash will differ; the score itself is the bot's).
- The same numbers come out of an independent wire-level replay of the
  real bot (own driver, kit harness fill math): +$4.50, 88 trades
  (46 buys / 42 sells), worst sell -$3.88, fees $5.30, zero rejections
  of any kind.
- Cold-start 240-bar blocks (honest race proxy): trades
  **[14, 6, 6, 12, 21, 32]** — 20+ trades in 2 of 6 blocks; block PnLs
  [-$0.60, -$0.67, -$0.53, -$1.23, -$6.98, +$8.25], total -$1.76.
  The trade counts are identical to B7's (core size changes no trade
  decision); the bot qualifies on dev, the race bar depends on
  race-window volatility.
  Held-out walk-forward (21 fresh 240-bar proxy windows, never tuned on):
  15/21 windows hit the 20-trade bar (v1: 7/21) — Red Team's
  measurement (independent re-run, 30 Nov 2026); the builder did not
  re-run held-out for selection.
- Determinism: two full dev runs of the real bot produce byte-identical
  action logs (sha256 `889ec62db70e43396c5b33b0d8d6a6e62fb6d86024ea5644fde3ac8ed5138d7b`).

B7 (commit `971bce1`, $750 core) graded +$6.80 / 88 trades, 1.42% DD,
fees $6.10, 0 rejected,
`action_log_sha256 fa13942e7c440b42b421934fc29d93cae6b6e955f22bbbba23834cc148ec4674`.
C14 trades $2.30 of dev PnL for the better worst-decile and drawdown
(held-out worst-decile -$10.98 vs B7's -$16.48, worst DD 2.81% vs 4.28%
— Red Team's measurements); it is the rule-winner under the tuning
plan's stated selection rule (best worst-decile at hit-rate >= 50%).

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
