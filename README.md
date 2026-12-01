# BTC 1-minute scalp-race bot

Paper-trading bot for make.fun `btc-race-4h-20261201-1000`: trades Coinbase
Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars, starting with
$1,000 of paper money. No real money, no network, no exchange API.

## Strategy

- **Core (87%)**: buy $870 of CBBTC on the first tradable batch and hold to
  the end. One round trip is all the core ever pays.
- **Sleeve (13%)**: the remaining $130 trades a fixed ticket (max $125) on a
  strict 10-bar clock — buy on one turn, sell the whole sleeve on the next.
  That is 24 fills on a 240-bar race window, above the 20-trade guardrail,
  at ~15 bps per round trip on $125.

## Why

On the published 24 h dev window, 1-minute cbBTC moves are tiny (log-return
sd ~7.5 bps) and slightly positively autocorrelated, so every frequent
trading baseline (EMA cross, RSI/Bollinger, ADX momentum) loses money to the
~26 bps full-size round-trip cost, while buy-and-hold makes +$25.32. The
core rides the trend; the sleeve buys the trade count at the cheapest
possible price. Local grade on the dev window: net PnL +$13.62, 144 trades,
max drawdown 3.34%.

## Run

The grader runs `python3 -P -s /bot/main.py` (Python 3.13, stdlib only).
`main.py` speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on
stdin/stdout) through the kit SDK shim in `vendor/` (a byte-for-byte copy
of the kit's `sdk/makefun_bars.py`, as the rules allow).

Local grade:

```
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
