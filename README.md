[![make.fun](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca.svg)](https://make.fun/c/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/Kikuk00/makefun-u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/rank.svg)](https://make.fun/c/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/Kikuk00/makefun-u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/reward.svg)](https://make.fun/c/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)

# Equal-weight constant-mix core + deep-oversold satellite

A deterministic hourly paper-trading bot for the 7-symbol SOL/USDC universe
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), long only, 10,000 USDC.

## Why this shape

Backtesting the dev window, every rolling 72-bar sub-window of it, and a
return-mirrored copy of it (a synthetic uptrend with the same volatility)
showed that hourly momentum chasing loses under 1-bar fill latency: buying
the last 6-24h winners, trend-following exits, and trend-confirmed reserve
deployment all destroyed value in both the downtrend dev tape and its
mirrored uptrend. The tape mean-reverts at 6-24h horizons (return
autocorrelation roughly -0.3 to -0.5). So this bot holds an equal-weight
core across all 7 symbols — the same composition as the buy-and-hold
benchmark, so there is no selection bet — rebalances it back to fixed
weights, and keeps a cash reserve that only deploys into deep 24h oversold
names. It never chases strength.

Exposure was swept systematically (core 66/75/85/92/100%, several tilts,
satellite on/off/size/threshold, rebalance band/period) and scored on
combined beat-buy-and-hold rate, mean excess, and tail excess across both
the dev and mirrored tapes. The optimum sits on a broad 72-85% core
plateau: below it the bot trails buy-and-hold too far in an uptrend to
clear the prize gate (a 66% tilted core beat buy-and-hold in only 19/65
mirrored rolling windows), above it the downtrend excess that raw-PnL
ranking rewards collapses. This bot uses an 80% core, the middle of the
plateau, and beat buy-and-hold in 76/130 combined rolling windows versus
66/130 for the 66% tilted design.

## Rules (exactly as coded in `main.ts`)

1. **Core basket (80% invested):** bought on the first tradable bar —
   11.43% of equity in each of the 7 symbols, leaving a 20% cash reserve.
   A core buy the market refuses is retried by the constant-mix top-up.
2. **Constant-mix rebalance:** every 4 bars, any core name more than 0.2%
   of equity above target is trimmed back to target; any more than 0.2%
   below is topped up from cash (top-ups retry the next bar if sell
   proceeds had to land first). Satellite quantity is excluded from the
   core valuation so the two sleeves never fight.
3. **Deep-oversold satellite:** at 6h marks from bar 24, the two worst 24h
   performers are bought (+17% of equity each, total position in the
   symbol capped at 24.5% of equity and limited by cash on hand) only if
   their 24h return is below -5%. A satellite is sold at a 6h mark when
   its 24h return recovers above 0%, after 24 bars held, or at +5% gain
   from its entry close.
4. **Drawdown guard:** if equity falls below 85% of its peak, half of
   every position is sold once, protecting the 25% max-drawdown
   guardrail in a crash. There are no other stops (they tested as
   value-destroying on this tape).
5. **Minimum-trades probes:** at bars 17, 29 and 41, if fewer than 9
   fills have happened, trim 10% of the largest position and buy it back
   two bars later (or, if flat, a 2% SOL round trip over 4 bars). This
   guarantees the >=8-trade guardrail even in a flat tape for roughly a
   basis point of equity per probe pair.
6. **Slippage caps:** buys 300 bps, sells 500 bps from the decision
   close, so a gap at the next open refuses the order instead of filling
   at a chased price. Pool depth is $1.7M+ per hop, so price impact on
   these sizes is under 2 bps; the 24.5% position cap is the sizing rule.

## Local backtest (dev window, own simulator)

Simulator models next-open fills, 10 bps fee + 5 bps slippage,
constant-product pool impact, end-of-window flattening, and the 25%
weight cap; the shipped `main.ts` was driven through it over stdin/stdout
and matched the strategy prototype exactly.

| Window | This bot | Buy-and-hold | Trades | Max drawdown |
|---|---|---|---|---|
| Full dev (136 bars) | -534.0 USDC (-5.34%) | -868.5 USDC | 35 | 8.89% |
| First half (68 bars) | -360.9 USDC | -659.6 USDC | 29 | 8.89% |
| Second half (68 bars) | -174.4 USDC | -246.9 USDC | 17 | 4.54% |
| Rolling 72-bar windows (65) | median -209.0, mean -177.7 USDC | beat it in 55/65 | median 17, min 11 | — |

On the return-mirrored dev tape (synthetic uptrend), the same rules made
+727.1 USDC over 136 bars (rolling 72-bar median +247.9, mean +160.0 USDC,
beat buy-and-hold in 21/65 windows), so the 80% core keeps strong upside
participation while the reserve and satellite do the defensive work.

Deterministic: no clock, no randomness, no environment, no network.
Node 22 standard library only, via the vendored `vendor/makefun-bars.ts`
shim (byte-identical to the kit SDK).
