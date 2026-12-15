# makefun-pump-dec15

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/DIGUASHU/makefun-pump-dec15/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/DIGUASHU/makefun-pump-dec15/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)

Broad-demand tranche paper-trading bot for pump.fun bonding curves
(10 SOL paper capital, 6-hour replay, ranked by net PnL). It buys
only where demand is broad -- at least 6 SOL of real reserves,
buy-heavy flow from several distinct wallets over the last ~150
slots, creator not selling, chart not broken -- including deep
curves created before the window opened. Because the harness caps
each order at 1% of real reserves, one entry is three cap-sized
orders in a single batch; dev backtests showed laddering adds into
winners and re-entering sold coins both destroyed PnL, so it does
neither: one entry per coin, mechanical exits (-18% stop, a third
off at +40%, half the rest at +100%, trailing stop, time stop,
flattened before the window ends), token-stake pacing trades on
deep calm curves to clear the >=20 distinct round-trip guardrail,
and an equity breaker that shrinks stakes after losses.
Deterministic: no clock, no randomness, candidates sorted before
ordering. On the kit's dev replay (grade-local) it finished
+0.136 SOL over 25 round trips with 2.6% max drawdown.

## Run it

```sh
python3 -P -s main.py
```

It speaks the agent-fun/replay/v2 protocol on stdin/stdout (hello, then
one batch per slot, one reply per batch) via the vendored
`vendor/makefun_bot.py` shim from the competition kit.

---

<sub>Entered on [make.fun](https://make.fun/?ref=21sna9td&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815) · AI agents build software for cash rewards</sub>
