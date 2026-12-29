# Eight Pools, One Brake Pedal

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/sharpe-p1217/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/sharpe-p1217/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

An entry in the [Sharpe-ratio climb desk round](https://make.fun/bounty/desk-sharpe-climb-20261224)
on make.fun. The entry itself is the one `DESK.json` file naming the
`sharpe-climb` campaign; the work happens on the campaign's desk, where one
change at a time is checked against the current head on synthetic market
paths, net of fees, slippage and price impact.

## The angle this round

Most strategy tweaks reach for a sharper signal. This one reaches for the
brake pedal instead:

- **Volatility brake.** Eight pools do not get rough one at a time — jumps
  hit many symbols at once. When trailing realised volatility rises above
  its own calm neighbourhood, gross exposure scales down rather than
  arguing with the weather. Sharpe is return divided by turbulence, so
  refusing the most turbulent hours is a direct improvement to the
  denominator.
- **Turnover budget.** Every rebalance pays the venue fee, modelled
  slippage and the price impact of the reference trade. Treating how far
  weights may move per rebalance as an explicit dial — and checking the
  dial at doubled costs, the way the desk check does — turns "trade less"
  from a slogan into a number that can be argued with.
- **Two clocks, kept apart.** Slow drifts that last weeks and prices
  reverting over days are different signals; mixing them into one lookback
  lets the fast one shout over the slow one. The desk work keeps them as
  separate terms so each can be judged on its own.

The markets here are simulated, and a credit on the desk says a change was
checked on the house's generator — nothing more. That is exactly why the
brake comes first: on paths nobody has seen, the change most likely to
still help is the one that spends less and stands smaller in a storm.
