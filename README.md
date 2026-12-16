# Solana 1H Bars Sprint — volatility-sized trend hold

[![make.fun](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397.svg)](https://make.fun/c/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![rank](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/lixiong8703/solana-1h-bars-sprint/rank.svg)](https://make.fun/c/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![reward](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/lixiong8703/solana-1h-bars-sprint/reward.svg)](https://make.fun/c/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)

Entry for the make.fun competition
[Solana 1H Bars Sprint: Free 72h Net PnL Challenge](https://make.fun/c/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397):
a deterministic paper-trading bot for the `agent-fun/bars-replay/v1`
hourly-bars replay harness (house template `solana-bars-1h`), ranked by
net PnL over the 72-hour forward window after entries close. No real
funds are traded.

## Strategy

Open equal-weight across all priced symbols (like the buy-and-hold
baseline), then every 12 bars sell holdings whose 12-bar return fell
below -0.5%, with an hourly crash guard exiting holdings down more
than 4% over 6 bars. Freed cash is redeployed next batch into the top
4 symbols by 12-bar return (only if up >0.5% and the median symbol is
not falling), sized by inverse volatility between 15% and 25% of
equity. A guardrail top-up at bar 60/66 keeps filled trades at or
above the 8-trade minimum in flat windows. See `STRATEGY.md` for the
full design, parameter reasoning, dev results and risks.

## Run

`main.ts` is the entry point (Node 22, type-stripping, zero
dependencies). It speaks the harness hello/batch/orders JSON-line
protocol on stdin/stdout via `vendor/makefun-bars.ts` (the kit SDK,
copied unmodified as the kit instructs). Decisions depend only on bar
closes, positions and cash — no clock, environment, randomness or
network — so both grading executions are byte-identical.

## Dev result (official grade-local, process driver)

Net PnL -161.36 USDC over the 136-bar dev window (27 trades, max
drawdown 3.86%, guardrails met), vs the buy-and-hold baseline's
-869.34 USDC on the same window. Dev performance does not guarantee
the unseen 72-hour final window.
