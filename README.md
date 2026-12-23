# SOQrates: Polymarket S&P 500 Open Predictor

<p align="center">
  <a href="https://x.com/tr4m0ryp"><img alt="Follow on X" src="https://img.shields.io/badge/X-@tr4m0ryp-000000?logo=x&logoColor=white"></a>
</p>

## Why I am publishing this

I published this simply because I no longer care about it. I found a game
that is potentially more profitable, with a much higher ceiling. This one has
a hard ceiling, and it is set by liquidity.

Polymarket's daily "SPX Opens Up or Down" market is small. You can only place
about **1% of a day's traded volume** before your own order starts moving the
price against you. Daily volume fell from about $664k in January 2026 to
$30-48k by July 2026, and the ceiling falls with it. At today's volume that
works out to **roughly $4-9k a year**:

```
1% of $30-48k daily volume                  =  $300-480 per trade
x $5.6-7.6 profit per $100 staked, per day  =  ~$17-36 per trading day
x 252 trading days                          =  ~$4-9k per year
```

And that is the best case: the trading edge below is promising, but not yet
statistically confirmed.

## Maybe it is fuel for someone else

Everything is here: the model, the data clients, the backtest, a strategy
simulator with a calibrated execution model, and a half-built replica of the
opening auction. The hard parts are measured, including the parts that did
not work out.

If you trade a bigger market, see a way around the liquidity limit, or want
to finish the auction replica, take it. I hope someone gets further with this
than I did, and that it helps you get there. The open work is listed under
[What is left to finish](#what-is-left-to-finish).

## The idea

Every trading day, Polymarket asks one question: **will the official S&P 500
open at 9:30 ET print above or below yesterday's close?**

Almost everyone answers it by watching the overnight futures. If the futures
are up 0.5%, they assume the open will be up 0.5% too. It is not. The official
open is not a traded price but a calculation: S&P recomputes the index about
every five seconds from the last price of each of its roughly 505 stocks, and
a stock that has not opened yet counts at yesterday's close. Nasdaq stocks
(57.5% of the index weight) open at exactly 9:30:00, but NYSE stocks open
seconds to minutes later, so the first tick still carries many of yesterday's
prices. That pulls the official open back
toward the prior close.

Measured over 200 trading days, **only about 80% of the overnight futures
move survives into the official open**. The crowd prices it as if 100% does.
That gap, plus knowing how uncertain to be at each hour of the night, is the
whole edge.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/research/figures/readme/pipeline-dark.png">
  <img alt="How SOQrates turns the overnight gap into a trade" src="docs/research/figures/readme/pipeline-light.png" width="100%">
</picture>

## The model in formulas

Everything is fitted once on the first half of the data and never refit on
the test half.

**The core: one line plus a clock.** $`g`$ is the overnight E-mini futures
gap in % of the prior close, $`\tau`$ the minutes left until 9:30 ET. The
crowd prices $`k = 1`$ and $`\sigma = 0`$; measured, $`k \approx 0.77\text{-}0.80`$
and $`a_0 \approx 0`$.

```math
\hat g = a_0 + k\,g, \qquad
P(\mathrm{up}) = \Phi\!\left(\frac{a_0 + k\,g}{\sigma(\tau)}\right), \qquad
\sigma(\tau)^2 \approx 0.0066 + 0.0002\,\tau
```

The width is not a guess: the measured error shrinks from about 0.344% at
midnight to 0.083% at 9:29, and the linear clock fits that schedule.
Version 1.2 conditions $`k`$ on the volatility regime (0.733 calm, 0.827
mid, 0.839 volatile), and version 1.3 widens $`\sigma`$ with the one-day
volatility index VIX1D and adds the Nasdaq futures spread.

**Combining signals.** The futures core, the news voices, and later the
auction replica each give a center $`\mu_i`$ and a width $`\sigma_i`$. They
are pooled by inverse variance, so a noisy signal gets little say. The news
layer and the replica are built, but neither is part of the production call
yet:

```math
\mu_F = \frac{\sum_i \mu_i / \sigma_i^2}{\sum_i 1/\sigma_i^2}, \qquad
\frac{1}{\sigma_F^2} = \sum_i \frac{1}{\sigma_i^2}, \qquad
P(\mathrm{up}) = \Phi\!\left(\frac{\mu_F}{\sigma_F}\right)
```

How much room is there for news? The overnight uncertainty that disappears
between midnight and 9:29 bounds it:

```math
\sigma_{\mathrm{news}} = \sqrt{\sigma_{00:00}^2 - \sigma_{9:29}^2} = \sqrt{0.34^2 - 0.09^2} \approx 0.33\%
```

**From probability to a trade.** With model probability $`p_m`$ and market
price $`q`$ of the UP side (in USDC):

```math
c = \max(p_m,\ 1 - p_m), \qquad
e_{\mathrm{up}} = p_m - q, \qquad
e_{\mathrm{down}} = q - p_m
```

A side is bought only when its edge is at least 0.05 and the confidence
$`c`$ clears the rule's gate (0.60 to 0.70). Every fill pays Polymarket's
taker fee, where $`n`$ is shares filled and $`p`$ the price paid:

```math
f = n\,r\,p\,(1-p), \qquad r = 0.04
```

**How much to stake.** The stake on day $`t`$ is capped three ways: half the
bankroll $`B_t`$, a hard 400 USDC, and 1% of the day's traded volume
$`V_t`$. The last term is the liquidity ceiling from the top of this page:

```math
s_t = \min\!\left(\tfrac{1}{2}\,B_t,\ 400,\ 0.01\,V_t\right)
```

**Flip risk.** For a position already open, the chance that the effective
gap changes sign before 9:30, with the center drifting about 0.014% per
square-root minute:

```math
P(\mathrm{flip}) = \Phi\!\left(\frac{-\,\lvert 0.83\,g\rvert}{0.014\%\,\sqrt{\tau}}\right)
```

**The auction replica.** Rebuild the first tick stock by stock: weight
$`w_i`$, predicted first print $`\hat P_i`$, prior close $`C_i`$, counted only
if the stock opens in time for the first tick:

```math
\mu_R = \sum_i w_i \left(\frac{\hat P_i}{C_i} - 1\right)\mathbf{1}[\,i \in \text{first tick}\,]
```

**How the results are scored.** Brier score for probability quality (lower
is better, 0.25 is a coin flip), Wilson intervals for every accuracy, and
White's reality check to price in that the best of $`K`$ strategies was
picked ($`\bar f_k`$ is strategy $`k`$'s mean daily excess return, $`*b`$ a
bootstrap resample):

```math
\mathrm{Brier} = \frac{1}{n}\sum_{t=1}^{n}(p_t - y_t)^2, \qquad
\mathrm{CI}_{95} = \frac{\hat p + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat p(1-\hat p)}{n} + \frac{z^2}{4n^2}}}{1 + z^2/n}
```

```math
V = \max_{k \le K} \sqrt{n}\,\bar f_k, \qquad
p_{\mathrm{adj}} = \frac{1}{B}\sum_{b=1}^{B}\mathbf{1}\!\left[\max_{k \le K}\sqrt{n}\left(\bar f^{\,*b}_k - \bar f_k\right) \ge V\right]
```

## How well it works

### Accuracy climbs toward the bell

<p align="center"><img src="docs/research/plots/spx_open_predictor.png" width="95%"></p>

Each line is one day's predicted probability that the open is UP, from
midnight to 9:29. Green days opened up, red days opened down. The closer to
9:30, the more the lines split toward the right answer.

Everything below was fitted on the first 100 days (2025-09-09 to 2026-02-11)
and scored on two sets of days it was not fitted on. The model structure was
chosen with the first set in view and fixed on 2026-07-14, so the second set
is the cleaner test.

| Prediction time (ET) | Test half, 2026-02-12 to 07-13 | 95% CI | Later days, 2026-07-14 to 11-25 | 95% CI |
|---|---|---|---|---|
| 00:00 | 77/100 (77.0%) | 67.8-84.2% | 70/95 (73.7%) | 64.0-81.5% |
| 04:00 | 79/100 (79.0%) | 70.0-85.8% | 77/95 (81.1%) | 72.0-87.7% |
| 07:00 | 89/100 (89.0%) | 81.4-93.7% | 78/95 (82.1%) | 73.2-88.5% |
| 09:00 | 92/100 (92.0%) | 85.0-95.9% | 86/95 (90.5%) | 83.0-94.9% |

The plain sign of the futures gets almost the same calls right: 76, 79, 89 and
92 of the 100 test days, and 73, 75, 78 and 86 of the 95 later days. The
model's gain is in its probabilities, and only before 05:00 (see
[below](#is-the-crowd-simply-wrong)).

Two older measurements used other samples: about 94% at 09:29 on 18 days
(95% CI 74.2-99.0%), and a ceiling of 96.3% with perfect 9:30 futures data on
81 days.

**Correction.** An earlier version of this page called 72.5% at midnight
(145 of 200 days) out-of-sample. That was wrong: 100 of those 200 days were
used for fitting. The same holds for the old 04:00, 07:00 and 09:00 rows.

The ceiling matters: even perfect futures data tops out at 96.3%. The rest is
decided inside the opening auction, which futures cannot see.

### Midnight calls, and knowing when to stand down

<p align="center"><img src="docs/research/plots/spx_open_predictor_0000_200d.png" width="95%"></p>

The charts here show all 200 days, including the 100 used for fitting, so they
illustrate the model and do not test it. An earlier model version got 145 of
these 200 midnight calls right (72.5%). Many of the wrong calls (red) start
close to 50/50: the model itself was not sure.

<p align="center"><img src="docs/research/plots/spx_open_predictor_0000_confident.png" width="95%"></p>

So the rule is simple: **no bet on coin-toss days**. On the 100 test days,
27 had a midnight confidence below 65%. Of the other 73 calls, 59 were right:
**80.8%** (95% CI 70.3-88.2%). On the 95 later days it was 57 of 66 (86.4%).

<p align="center"><img src="docs/research/plots/spx_open_predictor_0400_200d.png" width="95%"></p>

### The probabilities mean what they say

<p align="center"><img src="docs/research/plots/reliability_diagram.png" width="70%"></p>

On the 100 held-out test days at 9:00, the predicted probabilities line up
with how often the open actually went up (the dashed diagonal is perfect).
Most 9:00 calls are near-certain and right: 0 of 34 days opened up in the two
lowest bins, 34 of 34 in the two highest.

### Is the crowd simply wrong?

No, and this is the honest part. On the 96 test days with a midnight quote the
crowd calls 74 right and the model 73. The Brier scores (lower is better) are
0.178 and 0.171, a difference that can be chance. From 04:00 on the two are
also level. The edge is narrower than "we predict better":

- A sign rule that treats the futures gap as certain scores 0.240 at midnight
  against the model's 0.166 (100 test days). That is a weak opponent. A normal
  curve on the raw gap, fitted on the same first half, scores 0.181.
- Against that curve the model is better from 00:00 to 04:00 (mean Brier
  difference -0.009 on the test days, 95% CI -0.019 to -0.001, and -0.013 on
  the later days, -0.022 to -0.002). From 05:00 to 09:00 it is not better.
- On all six days where SPY and SPX opened on opposite sides of the prior
  close, the crowd held the losing side at 94-99 cents.
- So the strategy only trades when the model is confident **and** the quoted
  price is at least 5 cents off.

### Where it fails: auction quirk days

<p align="center"><img src="docs/research/plots/spx_open_predictor_misses.png" width="95%"></p>

About once a month the futures hold their direction and the official print
lands on the other side, or almost exactly flat. On 2026-06-22 the official
open was -0.14 points while every model version said +1.7 to +5.7. On
2026-07-10 the futures pointed down and the open printed +4.00 points. No
futures-based model can see these days. That is what the auction replica is
for.

### Trading it

<p align="center"><img src="docs/research/plots/strategy_bankroll_50.png" width="95%"></p>

Start with $100 and bet $50 a day, entering at 04:00 and holding to the open:
21 trades, 19 wins, 2 losses, and $100 becomes $264. The two losses are
marked: a news reversal on July 2 and a quirk day on July 10. A guarded
version that never stakes more than 20% of the bankroll ends at $176.

<p align="center"><img src="docs/research/plots/strategy_bankroll_50_band.png" width="95%"></p>

Fifteen strategy candidates were tested with fees, spread, and price impact
modeled. One family survives on the 58 test days (2026-04-16 to 2026-07-14):

- **Enter at the first confident hour, flat $50 stakes:** $100 becomes
  $321.53, 26 wins against 2 losses.
- **Enter at 04:00 and hold, 10% of bankroll per trade:** $100 becomes $135.92,
  19 wins against 2 losses, never below the $100 start.

The shaded bands come from 10,000 resamples of whole days. Both end values
sit at their bootstrap medians, but about one resample in twenty still ends
slightly below $100.

The catch: picking the best of 15 candidates inflates the result. White's
reality check, which corrects for that, gives an adjusted p of 0.26-0.36
against a naive 0.03. **This is a promising backtest, not a measured return.**
Only live trading over more months can confirm it.

### The liquidity ceiling

<p align="center"><img src="docs/research/plots/stake_sweep.png" width="95%"></p>

This is the chart that made me stop. Return per dollar staked is flat at
about 15.5% from $25 to $300 per trade. Above that, fills bend away from the
stake you intended and flatten out near **$1,000, about 1% of a day's
volume**. Doubling the stake from $1,000 to $2,000 adds only about 27% more
profit. With volume now at $30-48k a day, the flat part ends even sooner.

## The news layer: when the world moves overnight

After the first backtests I went through every wrong midnight call to see
what caused it. Nothing was unexplained, and the biggest group was not the
model or the auction. It was the news.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/research/figures/readme/misses-dark.png">
  <img alt="Why the midnight call misses" src="docs/research/figures/readme/misses-light.png" width="90%">
</picture>

Of the 55 wrong midnight calls, **51% were overnight news reversals**:
something happened after midnight and the futures gap flipped. The largest
mistake days read like a news archive: the Iran de-escalation on
2026-03-23, Meta and Microsoft earnings, a Russian doctrine change, CPI and
jobs mornings, and tariffs. A lot of tariffs. While labeling those days, one
name kept coming back. I will not say who, but he posts on Truth Social, and
a tariff post at 3 a.m. moves the S&P open more than any constant in this
model. His feed is literally on the to-do list as a news source.

So I added an LLM layer. The easy version would be to ask a model "is this
bullish?" and use the answer as a weight. That does not work here, for a
reason the data made very clear.

**News and the market move at the same moment.** The first Iran headline
was indexed in the same 15-minute window in which the futures swung 2%. By
the time an LLM reads a headline, the gap has usually already priced it in.
Adding the LLM's opinion on top would count the same news twice. Two design
rules follow from that:

1. **The LLM never sees market data**: not the futures gap, not the
   Polymarket price, not the model's position. That information already
   lives in the quant model, and showing it to the LLM would only anchor it.
2. **Market moves only trigger a run.** A 0.15% gap move within 15 minutes
   wakes the layer up; the LLM then reads the headlines, not the chart.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/research/figures/readme/news-dark.png">
  <img alt="The news layer: a bounded second voice" src="docs/research/figures/readme/news-light.png" width="100%">
</picture>

The layer has two voices, split by how fast their input changes:

| | Group A: midnight briefing | Group B: headline checkpoints |
|---|---|---|
| When | once, at 00:05 ET | 02:30, 04:30, 07:00, 08:00, 08:35, 09:15, plus triggers |
| Reads | release calendar, earnings, nowcast vs consensus, prediction-market odds | new GDELT and Alpaca headlines since the last run |
| Says | how uncertain tomorrow is | what happened, which direction, was it a shock |
| Becomes | a variance multiplier $`m_A \in [1, 2.5]`$, anchored at the fitted 1.29 for jobs mornings | only the fitted effects below |

Group A may only tilt the direction (by at most 0.3) when the nowcast
disagrees with the consensus; pre-event risk is otherwise symmetric.

Group B's direction is not trusted as an opinion. It only switches on the
two effects that survived in the data:

- **After a shock, widen.** After a gap move of at least 0.35% in one hour,
  the official open lands further from the prediction: residuals were about
  1.9 times wider over 76 shock days (1.32 when refit on the train half only).
- **On a conflicted day, follow the shock.** When a shock happened but the
  gap has come back under 0.15%, the market has not priced it. On those days
  the shock's sign predicted the official open 85.4% of the time (n = 41).
  With $`d_B`$ the LLM's direction, $`c`$ its confidence, and $`\sigma_m`$ the
  model width:

```math
\mu_B = 0.9\; d_B\, c\, \sigma_m \qquad \text{(zero on days the gap already repriced)}
```

**Guardrails.** Every LLM answer is JSON, validated and clamped to its fitted
range, so a misbehaving model cannot push the fusion outside the numbers the
data supports. Its own uncertainty has a floor of 0.25%, so in the
inverse-variance fusion it can nudge and widen the prediction but never
dominate it. The runner works with any OpenAI-compatible endpoint at
temperature 0.1, with a fallback chain, at about 12 calls a night, which
fits free tiers.

**The test harness.** A mistake inventory of every day where post-midnight
news mattered, 14 hand-verified labeled days, a replay that feeds the real
prompt the exact headlines available at each checkpoint (no hindsight), and
a benchmark of 8 labeled cases to pick a model. The full replay over all
news days is built but has not been run end to end yet.

**Status.** Built and bounded, but not yet part of the production call. The most room it can ever take is the overnight uncertainty
that disappears between midnight and 9:29, about 0.33% (see
[the formulas](#the-model-in-formulas)).

## The unfinished part: an auction replica

Futures cannot see the quirk days, but the exchanges publish their opening
auctions before 9:30: Nasdaq's order imbalance feed (NOII), NYSE's imbalance
messages, and the cross prints themselves. The replica rebuilds the official
first tick from that data, stock by stock, using Databento (LSEG and free
feeds as fallbacks).

First measurement, out of sample on the 12 quirk days in the sample:

| Signal | Quirk days called |
|---|---|
| Auction replica | 5 of 12 |
| Futures model v1.3 | 2 of 12 |
| Futures model (production) | 1 of 12 |

The two signals were right on **completely different days** (zero overlap),
which points to combining them rather than replacing one with the other. With
only 12 days this is not statistically significant (McNemar p = 0.45 and
0.22).

## What is left to finish

In order of value:

1. **Fuse the replica with the futures model** and test on the same 12 quirk
   days. The fusion code exists (`fused_p_up` in
   `open_predictor/forecast/auction/pipeline.py`) but has never been measured.
2. **More quirk days.** Twelve is too few. `scripts/data/backfill.py` pulls
   more Databento history under a hard spend cap.
3. **Imbalance-versus-print accuracy on real days.** The deviation code has
   only run on 2019 ITCH sample files.
4. **A live morning loop with real fills**, paper trading first. This is the
   only way to confirm the edge.
5. **The news layer.** Pick an LLM provider from the benchmark, wire its
   bounded voice into the fusion, and add the missing feeds (Truth Social,
   EDGAR 8-K filings).

The full plan with evidence is in `docs/tasks/complete-missing-gaps.md`, and
the questions the code alone cannot answer are in
`docs/build/system-guide/12-open-questions.md`.
