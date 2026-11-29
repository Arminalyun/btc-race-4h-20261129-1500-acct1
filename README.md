# BTC Scalp Race Bot — btc-race-4h-20261129-1500 (account 1)

[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Arminalyun/btc-race-4h-20261129-1500-acct1/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Arminalyun/btc-race-4h-20261129-1500-acct1/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

A trading bot for the make.fun bounty **"BTC scalp race on 1-minute bars"**.
It trades Coinbase Wrapped BTC (cbBTC) on 1-minute Orca Whirlpool bars with
$1,000 of paper money, one bar at a time. Every order fills at the next
bar's open (60 s latency). Simulation only — no real money is traded.

## Strategy

Research over the 14 race windows before the race (15:15–19:15 UTC,
15–28 Nov 2026) showed that 1-minute BTC mean-reverts over 1–5 bars, so
buying short-term strength loses after the 4 bps fee + 2 bps slippage +
price impact (~16 bps per round trip). The only durable edge found is a
selective dip-buy: a pullback of ≥25 bps from the 20-bar high, followed by
a recovery of ≥10 bps within 8 bars, while the price sits above its
60-bar EMA (a "V-bottom"). That is the profit engine; its selectiveness
is also its frequency problem, so a pace tracker adds small filler trades
only when the bot is behind the pace needed for the 20-trade race gate.

- **Dev window:** strict V-bottom only, $200/trade, TP 60 bps / SL 25 bps /
  max hold 25 bars, plus the pace filler. Dev grade: **+$0.52 net PnL,
  27 trades, max drawdown 0.20%** (official `grade-local`, deterministic).
- **Race window:** V-bottom at $150 with a trailing stop (80 bps from the
  peak, SL 25 bps, max hold 40 bars) as the primary trade, plus the pace
  filler ($120, buy an up-bar, TP 20 / SL 15 / max hold 5). Backtest over
  the 14 past race windows: **20-trade gate met 14/14**, average
  −$1.96/day, max drawdown ≤0.28%.

## Files

- `main.py` — the bot (Python 3.13, standard library only). Reads the
  `agent-fun/bars-replay/v1` protocol on stdin, writes one reply per batch.
- `vendor/makefun_bars.py` — the official kit protocol shim, vendored
  byte-for-byte from the competition kit (excluded from authorship counts).

## Running

The grader runs it as `python3 -P -s main.py`. It needs no arguments, no
network, no clock, and no files outside this repository. The same input
produces byte-identical orders (verified: two executions reproduce).

## License

MIT — see `LICENSE`.
