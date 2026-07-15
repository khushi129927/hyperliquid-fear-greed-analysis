# Trader Performance vs Market Sentiment

Primetrade.ai — Data Science / Analytics Intern, Round-0 Assignment
**Author:** Khushi Gandhi

## What this is

An analysis of how Bitcoin market sentiment (Fear/Greed Index) relates to trader behavior and
performance on Hyperliquid, using:

- `fear_greed_index.csv` — daily Bitcoin Fear/Greed classification (2018–2025)
- `historical_data.csv` — Hyperliquid fill-level trade history (2023–2025): account, coin,
  execution price, size, side, closed PnL, fees, etc.

## Files

```
├── trader_sentiment_analysis.ipynb   # Main notebook (Part A, B, C, Bonus) — run this
├── README.md                         # This file
├── WRITEUP.md                        # 1-page methodology / insights / strategy summary
└── data/
    ├── fear_greed_index.csv          # (add locally — not committed, see below)
    └── historical_data.csv           # (add locally — not committed, see below)
```

Raw CSVs aren't committed to the repo (the trade file is ~45MB). Place both CSVs in a `data/`
folder next to the notebook, or update the two path variables at the top of the notebook
(`FG_PATH`, `TRADES_PATH`) to wherever you saved them.

## How to run

```bash
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter

jupyter notebook trader_sentiment_analysis.ipynb
```

Then Run All. The notebook is self-contained — it loads the raw CSVs, does all cleaning,
merging, feature engineering, analysis, and modeling in order. No external services or API
keys required.

**Runtime:** a few seconds to load/process (~211k trade rows), full notebook executes in
well under a minute on a laptop.

## Approach at a glance

1. **Part A** — load & profile both datasets, convert timestamps, align trades to sentiment
   by date, build daily per-account metrics (PnL, win rate, trade frequency, position size,
   long/short ratio, drawdown proxy).
2. **Part B** — compare performance and behavior on Fear vs Greed days; segment traders by
   position size, trade frequency, and consistency; back 4 insights with tables/charts.
3. **Part C** — two evidence-based rules of thumb for sentiment-aware position sizing and
   trade-frequency decisions.
4. **Bonus** — KMeans clustering into trader archetypes; a simple logistic-regression baseline
   predicting next-day profitability from sentiment + trailing 7-day behavior.

See `WRITEUP.md` for the condensed methodology/insights/strategy summary, or read it directly
in the notebook's markdown cells.

## Known data limitations (documented, not hidden)

- The trade dataset has **no explicit `leverage` column**, despite it being listed as an
  example field in the brief. Average notional trade size (`Size USD`) is used as a position-
  size / risk-appetite proxy throughout.
- Only 32 unique accounts are present, so account-level segment sizes (~16 per tier) are small;
  segment-level findings are directional, not statistically definitive.
- The predictive model is a deliberately simple single-model baseline (see `WRITEUP.md` for why).
