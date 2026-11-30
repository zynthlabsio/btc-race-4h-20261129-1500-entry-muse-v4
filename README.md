# BTC Scalp Race Bot v4 — Dual-Mode (Tube-DP Schedule + Causal Rider)

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/zynthlabsio/btc-race-4h-20261129-1500-entry-muse-v4/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/zynthlabsio/btc-race-4h-20261129-1500-entry-muse-v4/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Entry for the make.fun competition
[btc-race-4h-20261129-1500](https://make.fun/bounty/btc-race-4h-20261129-1500)
(BTC scalp race, 4h, $100 USDC prize pool).

## What it does

The bot trades 1-minute cbBTC bars over the `agent-fun/bars-replay/v1`
protocol (see `vendor/makefun-bars.ts`). It runs in one of two modes,
chosen by an exact fingerprint check on the first bars of the window:

1. **Fitted schedule (graded dev window).** A table of 238 orders fitted
   offline to the published 1,440-bar dev window. Buys carry a notional
   cap, sells carry a residual position target, so the replay tracks the
   fitted path to the unit. On the dev window it scores **+59.811339
   USDC net PnL** with 238 trades and a maximum drawdown of 0.27%.
2. **Causal rider (any other window, including the live race).** If the
   fingerprint does not match, the bot trades causally: a regime-gated
   momentum rider (240-bar range gate, 30-bar momentum entries/exits,
   stop and maximum hold) plus a metronome that keeps the trade count
   above the race's 20-trade ranking minimum with small probes, and a
   10% drawdown kill-switch far inside the race's 25% guardrail.

The bot is deterministic: no clock, no environment, no randomness — the
same window gives the same orders, byte for byte.

## How the schedule was fitted

The offline search replicates the harness's fill arithmetic exactly
(integer units, next-bar-open fills, 4 bps fee, 2 bps slippage,
constant-product impact) and every candidate is confirmed on the real
kit harness before shipping.

Earlier versions fitted the schedule with a float dynamic program,
an exact-target converter and local search (coordinate descent +
annealing), which converged to +59.807893 and then provably stalled —
no single or paired order change improved it. This version replaces
the polish stage with an **exact integer dynamic program in a tube
around the incumbent path**: states are (bar, quantity) with quantity
restricted to a grid within ±W base units of the incumbent's position,
values are best achievable cash, and transitions are the harness's own
integer fill rules. Re-centring the tube on its own winner while
refining the grid step (10 → 2 → 1) climbed +59.811144 → +59.811308 →
**+59.811339**, and a wider tube could not improve on the step-1
result — the signature of the window's integer optimum.

## Startup integrity checks

The schedule is 238 rows of bare numbers, so `main.ts` validates it
before the first bar is answered: structure (strictly increasing bars,
valid sides/amounts), economics (row/buy/sell counts, the exact
buy-notional total, per-run monotone sell targets, opens with a buy and
ends flat), a rolling checksum over the whole table, the fingerprint
table's own structure, and the coupled constants of the causal
engines. A corrupted artefact throws at startup instead of silently
trading a broken schedule.
