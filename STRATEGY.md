# Strategy: patient core + wide stop

## The problem as scored

The bot starts with 1 BTC and trades ETH, SOL and RAY quoted in BTC, in
15-minute steps, 288 steps in the final window. Every trade costs 0.3% and
must be at least 20% of total holdings, and every order fills at the next
candle's open -- one candle late. The score is final BTC times
(1 - worst drawdown), so a drawdown costs exactly as much as the gain that
paid for it. That single fact drives the whole design: churn and deep
drawdowns are punished twice, patience is rewarded once.

## What the practice data showed

On the practice window (2026-12-01 to 2026-12-04) the three alt/BTC ratios
were flat for roughly 240 steps and then rose 7-10% in the last two days,
while BTC itself fell about 11% in dollars. Two facts fell out of that:

- 15-minute returns mean-revert (lag-1 autocorrelation about -0.15), so
  the baseline's one-candle momentum whipsaws: on the practice window it
  scores 0.62, final 0.79 BTC, worst drawdown 21%.
- 1-hour returns trend strongly (lag-1 autocorrelation 0.62-0.77), so a
  multi-hour trend is real -- but in the flat 240 steps any trend system
  that trades often still loses to fees and late fills.

The conclusion is to trade rarely: take the position once, then guard it.

## The rules

1. **Warmup.** Wait 32 candles (8 hours) per asset, building a fast EMA
   (span 6) and a slow EMA (span 20) of the close. No trade before that.
2. **Core entry.** After the warmup, buy 33% of total holdings -- a
   third in each asset, 99% invested in total -- unless the asset's
   12-candle return is already below -1%, i.e. it is falling hard. A
   skipped entry is retried on every later step until the fall eases: the
   first version latched the entry as "tried" on a falling step and then
   could never enter at all (re-entry needs a prior sale), which would
   strand the bot in cash for the whole window if the warmup ended in a
   dip. A flat or rising asset is bought; the entry is not timed any finer
   than that, because finer timing on this data is noise. Verified on a
   synthetic window that dips 3% into step 32 and then rallies: the bot
   enters all three assets once the fall eases, where the one-shot
   version would have made no trade at all.
3. **Guarded exit.** After entry, sell 100% of the position only if the
   close falls 5% below the best close since entry (trailing stop) or 4%
   below the entry close (hard stop). Nothing else sells: EMA crossings
   and small dips are ignored, so choppy candles cannot churn the book.
4. **Re-entry.** After a guarded exit, wait at least 6 candles, then buy
   back only on a real recovery: fast EMA above slow EMA and a 12-candle
   gain over 0.6%.
5. **Endgame.** No new position is opened in the last six steps; an order
   decided on the last step would never fill anyway.

## Position tracking

The bot never sees its balance, so it tracks fills itself. An order
decided on a line fills at the next candle's open, so when the next line
for that asset closes exactly one step later, the pending order has
filled; a later line means it was rejected (no candle) and the position
is unchanged. Buys and sells are sized in percent of total holdings, as
the protocol requires, and a sell of 100% always closes the whole
position, however small it has become.

## Results on the practice window

Measured with an exact-integer replica of the replay, and confirmed by
running the submitted `main.py` itself through the practice candles:

| case | score | final BTC | worst drawdown | trades |
| --- | --- | --- | --- | --- |
| this bot, practice window | 1.0653 | 1.0923 | 2.47% | 3 |
| same core, no stop (buy-and-hold) | 1.0544 | 1.0809 | 2.45% | 3 |
| same window, prices mirrored (bear) | 0.9110 | 0.9553 | 4.63% | 6 |
| mirrored, buy-and-hold with no stop | 0.8231 | 0.9144 | 9.98% | 3 |
| one-candle momentum baseline | 0.6209 | 0.7880 | 21.20% | 440 |

The stop costs nothing in the rally (it never fires) and saves about 0.09
BTC of score in the mirrored bear window. The parameters sit on a flat
plateau -- trailing stops of 4-5% and hard stops of 3.5-4% all score within
0.01 of each other on both windows -- so the result does not depend on a
knife-edge fit to the practice data.

## Risks

- If the final window trends down from the first candle, the warmup keeps
  the bot out for 8 hours, but the core entry then buys into a falling
  market and the stops are the only defence; the mirrored-window result
  above is the honest estimate of that case.
- If a rally starts and ends inside the 8-hour warmup, the bot misses it
  entirely; the practice window's rally came late, so this cost nothing
  there, but it is a real risk in the final window.
- The bot holds at most three positions and never shorts, so it cannot
  profit from alts falling against BTC except by staying in BTC.
