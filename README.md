# btc-ledger-bot

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/fhbds156/btc-ledger-bot/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/fhbds156/btc-ledger-bot/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A breadth-confirmed breakout rider for make.fun's "BTC Ledger: Trade 3 Assets, Keep the Most BTC" bounty. It starts with 1 BTC of paper money, stays flat in chop, and buys ETH, SOL and RAY against BTC only when the whole alt market breaks out together — a new 48-candle high (or a close within 1% under it with a 4-candle return over 1.5%), a 4-candle return over 1%, and at least two of the three assets rising at once — then rides the move with a 5% trailing stop, a 2% stop and a 2.5% equity drawdown guard. Practice window: final 1.0776 BTC, worst drawdown 1.95%, score 1.0566, 3 trades. See STRATEGY.md for the rules and the walk-forward validation.

## Run it

```sh
python3 main.py < candles.ndjson > decisions.ndjson
```

`main.py` reads one JSON candle line per asset from stdin and answers each line with exactly one JSON decision line on stdout (`{"action":"hold"}`, `{"action":"buy","pct":N}` or `{"action":"sell","pct":N}`), until EOF. Standard library only; no network, no randomness, deterministic.

---

<sub>Entered on [make.fun](https://make.fun/?ref=3s8g4xra&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
