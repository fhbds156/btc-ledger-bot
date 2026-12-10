# STRATEGY.md — BTC Ledger bot: breadth-confirmed breakout rider

## The problem in one line

Score = final BTC x (1 - worst drawdown). A bot that is long into a rally
wins; a bot that churns in chop, or rides a falling market down, loses twice
over — once on the final balance, once on the drawdown multiplier. There is
no short side, so in a falling market the best possible outcome is to stay
in BTC. The bot is therefore built to do nothing most of the time and to
move, big and fast, only when the whole alt market moves together.

## What the practice window showed

The practice window (2026-12-01T00:15Z to 2026-12-04T00:00Z, 288
15-minute candles) was flat for its first 48 hours — ETH, SOL and RAY all
within about 2% of where they started against BTC — and then rallied
7-10% against BTC in its last 12 hours, starting with a single candle in
which all three jumped about 1.5%. Reference points measured on that window
with an exact-integer replay of the house engine:

- buy-and-hold ETH, 100%: final 1.0886 BTC, worst drawdown 1.81%, score 1.0689
- buy-and-hold equal thirds: final 1.0809 BTC, drawdown 2.45%, score 1.0544
- the house momentum baseline (buy 20% on every up candle, sell on every
  down candle): 440 trades, final 0.7880 BTC, drawdown 21.20%, score 0.6209
- this bot: final 1.0776 BTC, worst drawdown 1.95%, score 1.0566, 3 trades
  (RAY enters 5 candles early on the near-breakout rule, steps 225/230/230)

The baseline's lesson is that the 0.3% fee per trade makes high-frequency
candle-chasing ruinous: a round trip costs 0.6%, and 15-minute noise is
about 0.3% per candle. The bot therefore trades rarely and only on moves
large enough to pay the fee several times over.

## Decision rules

Per asset (ETH, SOL, RAY), on each candle line:

**Entry — all three must hold at once:**
1. **Breakout:** the close is above the highest close of the previous 48
   candles (12 hours). In chop, new 12-hour highs are small and frequent;
   the next two filters are what keep the bot out of them. A close within
   1% *under* that high also counts, but only when the 4-candle return
   tops 1.5% (see the near-breakout note below): the practice rally's
   opening jump was preceded by RAY sitting 0.69% under its high with a
   +1.99% 4-candle return, five candles before the jump; buying there
   captures the jump candle itself. A weak drift into the band is noise:
   the same 1% band at the usual 1% momentum bar also fires a losing
   bounce on the sign-inverted window (+1.05% momentum), which the 1.5%
   bar blocks, so the near-breakout bar is what keeps the stress windows
   clean. The bar sits mid-plateau (1.4-1.6% all score identically).
   Entries open once 40 closes have been seen, with the breakout measured over the
   closes seen so far (up to 48): the bot used to need a full 48 closes
   before it could enter at all, so a rally starting in the first hours
   of a window was missed outright. 40 was chosen because shorter
   warm-ups (12/24/36 closes) let a bounce in a declining market pass
   all the filters on the time-reversed stress window, while 38-42 all
   keep that window clean; 40 sits mid-plateau with margin, and still
   requires a 10-hour lookback plus the same momentum and breadth
   filters below.
2. **Fast momentum:** the 4-candle (1 hour) return is over +1%. The
   practice rally opened with a +1.5% candle; a 1% one-hour move is about
   1.7 standard deviations of one-hour noise, so it fires on real moves
   and rarely on chop.
3. **Breadth:** at least two of the three assets are up over 0.7% in the
   same 4 candles. The rally moved all three together; an idiosyncratic
   2% wiggle in one asset does not. This is the filter that kept the bot
   flat (zero trades, score exactly 1.0000) through the practice window's
   flat first half.

On entry the bot buys 33% of total holdings in that asset — 99% invested
if all three fire, which they do within a few candles of each other when
the move is real. Buys fill at the next candle's open with the 0.3% fee,
so the bot's own books track balance, positions and pending fills with the
engine's exact integer arithmetic, and a buy is only sent when its spend
fits the BTC balance less the spends of buys still waiting to fill.

**Exit — whichever comes first:**
- **Trailing stop:** the close falls 5% under the highest close since
  entry. The practice rally's worst pullback was 3.4% (RAY), so a 5%
  trail rides the whole move and only catches a real reversal.
- **Stop:** the close falls 2% under the fill price. This catches the
  slow bleed a trailing stop misses: a position that never rises can
  still fall 2% and be cut.
- **Trend broken:** the close falls under its 48-candle EMA.
- **Equity guard:** if the bot's own equity (balance plus positions at
  latest closes) ever falls 2.5% under its peak, it sells everything and
  stops entering for the rest of the window. A 1.5% guard was tested and
  rejected: it fired on the rally's own pullbacks and cut the ride short.

**End of window:** no new entries after step 280 of 288 (an order that
late could not be exited). If no signal has fired by step 260, the bot
takes one small 20% probe in the asset with the strongest 48-candle
return, so the entry always clears the one-filled-trade bar. Positions
still held at the end are sold by the engine at their latest close, which
is the same price and fee as a manual sell, so there is no need to exit
early on the last steps.

## Walk-forward validation

Parameters were fitted on the full practice window, then checked on each
half separately (the bot starts cold at each half, as it does on the final
window) and on stress transforms of the same recorded candles. All numbers
are scores (final BTC x (1 - worst drawdown), in BTC):

| window | this bot | buy-and-hold thirds |
| --- | --- | --- |
| full practice (288 steps) | 1.0566 | 1.0544 |
| first half, flat 36h | 1.0000 (0 trades) | 0.9750 |
| second half, rally 36h | 1.0566 (3 trades) | 1.0534 |
| third 96 steps, cold start into the rally | 1.0439 (3 trades; 1.0310 before the near-breakout rule) | 1.0737 |
| sign-inverted returns (bear) | 0.9835 | 0.8231 |
| time-reversed (rally first) | 0.9945 | 0.8216 |

Variants tried in the revision round and rejected on these numbers: 3- and
2-candle momentum (the 3-candle filter dodges one false entry on the bear
window but enters 6 steps late on the cold-started rally third, 1.0120 vs
1.0221); 6-candle momentum; momentum thresholds 0.8%/1.2%; breakout
lookbacks of 24; trailing stops of 3.5%/7%; stops of 1.5%/3%; equity
guards of 2%/3.5%; breadth 3-of-3 (full window 1.0461); a close-above-EMA48
entry filter (no change anywhere); partial profit-taking of 20% of
holdings at +5% (full window 1.0429 — the trim gives up more rally than
the smaller drawdown repays); and breakout margins of 0.5-1% (full window
1.0449 — SOL's real breakout cleared its 48-candle high by only 0.08%).
A second polish round (2026-12-10) tried: breadth 1-of-3 (full 1.0281,
flat half 0.9751, bear 0.9540 — false entries everywhere); momentum-rank
sizing 50/30/20 (full 1.0367, bear 0.9751); strongest-asset-only 100%
(full 1.0473, cold-start third 1.0096, bear 0.9505); inverse-volatility
sizing (full 1.0465, bear 0.9870 — better in bear, worse in rally); and a
1% near-breakout band at the usual 1% momentum bar (full 1.0566 but bear
0.9739 — the band fires a losing bounce on the inverted window). The
near-breakout rule above is the band with the bar raised to 1.5%: it
keeps the full-window gain (1.0566) and the cold-start gain (1.0439)
while every stress window stays exactly at the shipped bot's numbers.
The warm-up above was the one change that improved a walk-forward window
without hurting any other window or stress test.

The bot gives up about 0.005 of score to buy-and-hold in a rally window
(entry lag: it buys after the breakout confirms, at the next open) and
keeps about 0.16 of score in a bear window, where buy-and-hold loses
heavily. The parameter optimum is flat: momentum thresholds of 0.8-1.2%,
trailing stops of 4-7% and breakout lookbacks of 24-48 candles all score
within 0.001 of each other on the full window, so the chosen values sit in
the middle of a broad plateau rather than on a sharp peak — the point of
the exercise, since the final window (2026-12-11 to 2026-12-14) is recorded
after entries close and cannot be fitted to.

## What the bot does not do

- No lookahead: every decision uses only closes the bot has already seen.
- No randomness, no wall clock, no network: the same candles always give
  the same decisions, so the two grading runs agree byte for byte.
- No martingale, no averaging down, no leverage: at most one position per
  asset, sized as a fixed percent of total holdings.
- No trading on high/low/volume: high and low are information only in this
  protocol and volume is always 0; only open and close are used, and only
  the close drives signals (the open is used for fill inference).
