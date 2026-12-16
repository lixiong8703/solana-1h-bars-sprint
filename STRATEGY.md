# STRATEGY.md — design, parameters, dev results, risks

Competition: u-vinzsenzo-solana-1h-bars-sprint-7b8f6397 (free entry,
72h forward hourly bars, net PnL ranking, paid places require beating
the house buy-and-hold baseline on the final window). Original design
written for this entry; `vendor/makefun-bars.ts` is the kit SDK copied
unmodified as the kit instructs.

## Market model facts the design leans on

- 10,000 USDC paper capital, 7 symbols (FARTCOIN/JITOSOL/POPCAT/RAY/
  SOL/WETH/WIF), hourly bars, orders decided on bar k fill at bar k+1's
  open (latency 1), fee 10 bps, modelled slippage 5 bps, plus
  constant-product pool-depth impact. Round-trip cost is roughly
  30 bps plus impact, so churn is the enemy.
- Caps: at most 10 open positions, 16 orders per bar, 25% of equity
  per symbol, no shorts, no leverage. Minimum notional 1 USDC.
- A sell's proceeds never fund a buy in the same reply, so rotation
  buys are scheduled for the next batch.
- Guardrails: at least 8 filled trades and max drawdown at most 25%,
  or the entry ranks below every compliant entry. Two executions must
  produce byte-identical action logs.

## Design

1. **Start invested, equal weight.** The first tradable batch buys an
   equal slice of every priced symbol, exactly like buy-and-hold. With
   no history there is no honest signal to do better, and sitting in
   cash waiting for a lookback forfeits a rising window — and the
   prize gate is beating buy-and-hold, so matching it at the open is
   the right anchor.
2. **Trend exits every 12 bars.** A holding whose 12-bar return is
   below -0.5% is sold in full (wide sell slippage bound: an exit
   must fill at the open).
3. **Hourly crash guard.** Between checks, a holding down more than
   4% over 6 bars exits immediately instead of waiting up to 11 more
   bars. The threshold is deliberately extreme so ordinary dips that
   recover do not trigger it; the 12-bar cooldown still applies.
4. **Winner redeployment, volatility-sized.** Freed cash goes next
   batch to the top 4 symbols by 12-bar return, only if up more than
   +0.5% and the median symbol's 12-bar return is non-negative
   (breadth filter). Target weight is inverse-volatility: 25% of
   equity scaled by median-vol/own-vol (hourly log-return stdev over
   the lookback), clamped to [15%, 25%]. Calmer winners carry more;
   jumpy ones cannot dominate the book. A stale-signal guard skips a
   scheduled buy whose symbol has since turned down.
5. **Churn control.** 12-bar per-symbol cooldown, top-ups only when
   the target exceeds the current holding by >20% and >50 USDC, buy
   slippage bound 500 bps so a gapping open is not chased.
6. **Guardrail insurance.** In a flat window no trend check fires and
   only the 7 opening buys would fill, below the 8-trade minimum.
   The bot counts filled trades and at bar 60 (retry bar 66) tops up
   with a ~10 USDC partial sell of its deepest-pool holding.

## Parameter reasoning

Few, round parameters, chosen for robustness on an unseen 72h window
rather than fit to the 136-bar dev window. The first version used a
16-bar lookback, 8-bar checks, a -1% exit, top-5 and a 20% base
weight; it exited too slowly on dev (-695.85 USDC, 27 trades, max
drawdown 7.86%). The shipped version tightens to 12/12/-0.5%/+0.5%,
top-4, 25% base weight volatility-scaled down to 15%, keeping the
crash guard. That is one coarse correction from one dev observation,
disclosed as such — not a parameter sweep.

## Measured dev results (official grade-local, process driver)

| | net PnL | trades | max DD | 2x-fee PnL |
|---|---|---|---|---|
| This bot (v2) | -161.36 USDC | 27 | 3.86% | -217.66 USDC |
| This bot (v1, superseded) | -695.85 USDC | 27 | 7.86% | -737.27 USDC |
| Buy-and-hold baseline | -869.34 USDC | 7 | 10.92% | -887.60 USDC |

Dev margin over the baseline: +707.98 USDC, with 0 rejected orders
and guardrails met. The dev window is a downtrend, which flatters
any trend-exit design; a rising final window is the harder case,
where exits and the breadth filter can lag buy-and-hold.

## Risks, plainly

- 72 final bars is a tiny sample: one symbol's idiosyncratic jump
  can decide the ranking regardless of design. Concentration into
  top-4 at up to 25% cuts both ways; volatility sizing only softens
  it.
- Trend filters whipsaw in sideways chop: each false exit/re-entry
  costs ~30 bps of the rotated amount. Dev fees were 56.61 USDC.
- The crash guard can sell a dip that recovers before the next
  check; the -4%/6-bar bar is set high to make that rare, not
  impossible.
- Exposure on dev was only ~28% on average after exits; in a
  V-shaped recovery the bot re-enters late and underweight.
- Nothing here guarantees beating buy-and-hold, placing, or profit.
  It is a paper-trading competition entry; no real funds move.
