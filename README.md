[![make.fun · u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![rank](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/oy-builds/pump-fun-paper-sprint-01/rank.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![reward](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/oy-builds/pump-fun-paper-sprint-01/reward.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)

# Pump.fun Paper Sprint — Pullback Momentum Bot

Entry for the make.fun bounty
[u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05):
a conservative paper-trading bot for pump.fun bonding curves on the
agent-fun/replay/v2 harness.

## Strategy

Buy the dip on coins with real momentum, never chase the top:

- A coin qualifies only after its price has risen at least 6% over a
  60-slot window on genuine buy flow (net SOL inflow, at least 5 buy
  trades from at least 4 distinct wallets) — then it must have pulled
  back at least 3% from the window high before we enter.
- No vertical spikes: coins already up more than 200% inside the window
  are skipped, as are coins younger than 300 slots (bundled launches)
  and curves outside 2–80 SOL of real reserves.
- One small stake per coin (0.10 SOL, capped at 1% of the curve's real
  SOL reserve and by free cash), at most 5 open positions, at most 2
  entries per coin, 300-slot cooldown after an exit.
- Exits are mechanical: take profit at +18% over cost, hard stop-loss
  at −10%, a 20% trailing stop once the position is up 10%, a 3000-slot
  time limit, an exit on heavy net selling, and an exit on any single
  sell of 2 SOL or more.
- Coverage fallback: once 2 hours of block time have passed and fewer
  than 20 coins have been traded, the entry bar relaxes (3% rise, no
  pullback requirement) so the 20-coin minimum bar is still met.

Fully deterministic: no clock reads, no environment reads, no
randomness — the only inputs are the harness batches, so two runs on
the same window produce byte-identical action logs.

## Run it

The grader runs `node main.ts` (Node 22, stdlib only, no install).
`main.ts` is a thin entrypoint; the strategy lives in `strategy.ts`
and the wire shim is vendored at `vendor/makefun-bot.ts`.

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
