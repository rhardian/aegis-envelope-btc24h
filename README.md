# aegis-envelope-btc24h

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/rhardian/aegis-envelope-btc24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/rhardian/aegis-envelope-btc24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Aegis Envelope is a deterministic, orthogonal dual-regime cbBTC/USDC trading bot for 24-hour Orca Whirlpool 1-minute bars. It combines a lower-envelope capitulation reversal engine anchored at `min(session_open, EMA_360)`, an upper-envelope breakout trend rider with failed-breakout time decay and smooth parabolic trailing stops, and a pool-depth-adaptive multi-bar execution slicer to cut constant-product price impact.

## Run it

```sh
node ../btc-race-24h-20261201-1800-kit/cli/makefun.mjs grade-local --kit ../btc-race-24h-20261201-1800-kit --bot . --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=ah7rkz39&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
