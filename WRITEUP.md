# Write-up: Trader Performance vs Market Sentiment

## Methodology

Two datasets were aligned on **date**: the Bitcoin Fear/Greed classification (daily) and
Hyperliquid fill-level trade history (`Timestamp IST` parsed to date). 211,218 of 211,224 trades
(99.997%) matched to a sentiment day, over the overlapping range 2023-05-01 to 2025-05-01. Neither
dataset had missing values or duplicate rows.

Because the trade data is at the individual-fill level, it was aggregated to **daily
per-account metrics**: daily PnL (sum of `Closed PnL`), trade count, win rate (share of
PnL-closing fills that were positive), average position size (`Size USD`), long/short ratio
(buy fills ÷ sell fills), and a running drawdown proxy (cumulative PnL vs. its running peak).
Sentiment was collapsed to Fear / Greed / Neutral; Neutral days were excluded from the
Fear-vs-Greed comparison per the assignment brief, giving 790 Fear trader-days and 1,174 Greed
trader-days across 32 accounts.

**Note on leverage:** the brief lists `leverage` as an example field, but it isn't present in
the actual trade data. Average notional trade size was used as a position-size / risk-appetite
proxy for the "high vs low leverage" segment instead — this is called out explicitly rather than
silently substituted.

Three account-level segments were built (median splits): position-size tier, trade-frequency
tier, and a consistency label (consistent winner / inconsistent winner / net loser, based on
total PnL and win-rate variability).

## Key insights

1. **Greed days are more consistently profitable than Fear days**, even though mean PnL looks
   higher on Fear days (an artifact of a few large outlier trades). Median daily PnL is ~2.2x
   higher on Greed days ($265 vs $123), and 64.3% of trader-days are profitable in Greed vs.
   60.4% in Fear. A Mann-Whitney test on the PnL difference is borderline (p≈0.06) — the mean
   isn't statistically distinguishable, but the consistency metrics are a clearer signal.
2. **Traders size up and trade more on Fear days** — ~37% more trades/day and ~43% larger
   average position size than on Greed days, with a more long-biased posture (buy/sell ratio
   2.24 vs 1.63), consistent with contrarian dip-buying. This runs opposite to insight #1: traders
   are taking on more exposure exactly when outcomes are less consistently favorable.
3. **Position size is the most sentiment-sensitive segment.** High-size traders' median PnL on
   Greed days is near $0 while still positive ($319) on Fear days — their edge, such as it is,
   is concentrated in Fear regimes. Low-size traders show the more expected pattern: a much
   larger Greed-day advantage ($389 vs $90 median).
4. **Trade frequency dampens sentiment sensitivity.** Frequent traders' Fear-vs-Greed gap in
   median PnL is narrower than Infrequent traders' — consistent with frequent trading
   diversifying exposure within a sentiment regime rather than concentrating it.

## Strategy recommendations

**Rule 1 — Cap position size on Fear days for the High-size segment.** This segment already
shows an inconsistent edge that vanishes in Greed regimes; letting size drift up further during
Fear (as currently observed) compounds that risk rather than offsetting it. A ~25–30% notional
cap versus normal sizing when sentiment reads Fear is a simple, testable rule.

**Rule 2 — Scale trade frequency up in Greed, not Fear, for Low-size/Infrequent accounts.**
This segment shows the cleanest, largest Greed-day advantage and the widest Fear-vs-Greed gap.
Increasing allocation/frequency specifically on Greed days (and staying conservative on Fear
days) would align behavior with the segment's actual edge — currently the opposite of what
traders in this segment appear to do.

## Bonus

A KMeans clustering (4 standardized features: trade frequency, position size, win rate, PnL
volatility) separates accounts into a large moderate-activity group, a smaller high-notional
group, and one outlier high-frequency account — see the notebook's cluster table for exact
cluster means. A simple logistic-regression baseline predicting next-day profitability from
sentiment + trailing 7-day behavior achieves ROC-AUC ≈ 0.55 — better than chance but a floor, not
a target; it's intended to demonstrate the pipeline rather than be production-ready (a real
version would need more lagged/sentiment-trend features, per-account effects, and walk-forward
cross-validation instead of a single split).
