[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/kriptmwan/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/kriptmwan/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# Northstar Hold — BTC scalp race bot

Entry for make.fun competition `btc-race-4h-20261201-1000`: a bot that trades
Coinbase Wrapped BTC (cbBTC) minute by minute on Solana, $1,000 of paper money,
for the highest net PnL on the 4 hours after entries close.

## Design

Two sleeves, one position:

- **Core — buy and hold.** The bot buys (nearly) all cash on the first tradable
  batch and holds to the end. The published 24h dev window has no exploitable
  short-horizon edge (1-min return std 7.5 bps, lag-1 autocorr +0.108,
  conditional returns after 5/10/15-min moves ≈ 0 beyond the background drift),
  and every active strategy tested on it lost money (EMA cross −$29…−$123,
  Donchian breakout −$10…−$77, momentum burst −$11…−$103, SMA240 regime
  filter −$519, trailing stops −$4…−$11 vs buy-and-hold). The core captures the
  drift and pays a single round trip.
- **Satellite — a $115 mean-reversion sleeve.** Its job is the race guardrail:
  an entry needs ≥ 20 trades on the 4h race window or it ranks below every
  entry that meets the bar and takes no prize. Buy-and-hold alone scores
  +$25.32 on dev but makes 1 trade, so it would take nothing. The satellite
  sells the slice on a 5-min rise of ≥ 25 bps (or a 10-minute timer) and buys
  it back on a 5-min fall of ≥ 25 bps (or the timer), so legs are at most
  10 minutes apart — ≥ 24 trades per 4h even in a dead market. It is a priced,
  bounded cost of eligibility (~$15 per 24h in a flat market).

Backtest on the published dev window (fill-model backtester calibrated exactly
against the kit's official grade of the buy-and-hold baseline, $25.315108):
**net PnL +$11.21, 166 trades (~27.7 per 4h), max drawdown 3.46%.**

## How it runs

`main.ts` speaks `agent-fun/bars-replay/v1` through the kit SDK shim
(`vendor/makefun-bars.ts`, byte-identical copy). Deterministic: no clock, no
randomness, no environment — every decision is a pure function of the bars
seen so far plus integer counters. Every state transition waits for the batch
that reports the fill, so a rejected order never flips the state machine.

## Files

- `main.ts` — the bot (entrypoint)
- `vendor/makefun-bars.ts` — kit SDK shim, byte-identical copy
- `README.md` — this file
- `LICENSE` — MIT

## License

MIT — see `LICENSE`.
