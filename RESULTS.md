# RESULTS: U.S. Consumer Sentiment vs. Personal Spending Tracker

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-01 to 2026-10-01** (34 months).

## Data cleaning log

- Frequency: **monthly** (warm-up from `2023-01-01`)
- Rows loaded (incl. warm-up): **46**
- Holiday / all-missing rows dropped: **0**
- Partial rows after common end date dropped: **0**
- Single-series gap values forward-filled: **0**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **34**

## Period summary (2024-01-01 to 2026-10-01)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| Consumer Sentiment Index (`UMCSENT`) | 69.70 | 48.00 | -31.13% | 44.80 (2026-05-01) | 79.40 (2024-03-01) | 3 | Downtrend |
| Personal Consumption (Nominal) (`PCE`) | 19,213.0 | 22,562.2 | +17.43% | 19,239.6 (2024-01-01) | 22,562.2 (2026-10-01) | 14 | Uptrend |
| Real Personal Consumption (`PCEC96`) | 15,780.4 | 17,003.0 | +7.75% | 15,744.7 (2024-01-01) | 17,008.8 (2026-09-01) | 10 | Uptrend |
| Real Disposable Personal Income (`DSPIC96`) | 17,589.4 | 18,460.3 | +4.95% | 17,679.6 (2024-01-01) | 18,460.3 (2026-10-01) | 5 | Uptrend |
| Personal Saving Rate (`PSAVERT`) | 6.60% | 4.10% | -2.50 pp | 3.60% (2026-09-01) | 7.20% (2024-01-01) | 6 | Downtrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| Consumer Sentiment Index | 2024 | 12 | 69.70 | 74.00 | +6.17% | 0 | 0 | 0 |
| Consumer Sentiment Index | 2025 | 12 | 74.00 | 52.90 | -28.51% | 3 | 1 | 2 |
| Consumer Sentiment Index | 2026 | 10 | 52.90 | 48.00 | -9.26% | 0 | 0 | 0 |
| Personal Consumption (Nominal) | 2024 | 12 | 19,213.0 | 20,458.7 | +6.48% | 8 | 8 | 0 |
| Personal Consumption (Nominal) | 2025 | 12 | 20,458.7 | 21,336.0 | +4.29% | 1 | 1 | 0 |
| Personal Consumption (Nominal) | 2026 | 10 | 21,336.0 | 22,562.2 | +5.75% | 5 | 5 | 0 |
| Real Personal Consumption | 2024 | 12 | 15,780.4 | 16,370.1 | +3.74% | 4 | 3 | 1 |
| Real Personal Consumption | 2025 | 12 | 16,370.1 | 16,610.6 | +1.47% | 1 | 0 | 1 |
| Real Personal Consumption | 2026 | 10 | 16,610.6 | 17,003.0 | +2.36% | 5 | 5 | 0 |
| Real Disposable Personal Income | 2024 | 12 | 17,589.4 | 17,963.9 | +2.13% | 1 | 1 | 0 |
| Real Disposable Personal Income | 2025 | 12 | 17,963.9 | 18,208.6 | +1.36% | 3 | 2 | 1 |
| Real Disposable Personal Income | 2026 | 10 | 18,208.6 | 18,460.3 | +1.38% | 1 | 1 | 0 |
| Personal Saving Rate | 2024 | 12 | 6.60% | 5.10% | -1.50 pp | 3 | 1 | 2 |
| Personal Saving Rate | 2025 | 12 | 5.10% | 5.00% | -0.10 pp | 1 | 1 | 0 |
| Personal Saving Rate | 2026 | 10 | 5.00% | 4.10% | -0.90 pp | 2 | 1 | 1 |

## Regime analysis (Consumer Sentiment terciles)

Tercile cut points computed from `UMCSENT` over the analysis window: Low <= **53.6**, Medium, High > **67.9**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| Consumer Sentiment Index | Low | 12 | 50.59 | -3.14% | +5.51% | 0 | 0.0% |
| Consumer Sentiment Index | Medium | 11 | 59.99 | +0.31% | +6.73% | 3 | 27.3% |
| Consumer Sentiment Index | High | 11 | 73.45 | +0.45% | +4.15% | 0 | 0.0% |
| Personal Consumption (Nominal) | Low | 12 | 21,685.1 | +0.49% | +0.49% | 5 | 41.7% |
| Personal Consumption (Nominal) | Medium | 11 | 20,883.7 | +0.44% | +0.44% | 2 | 18.2% |
| Personal Consumption (Nominal) | High | 11 | 19,863.4 | +0.49% | +0.54% | 7 | 63.6% |
| Real Personal Consumption | Low | 12 | 16,714.8 | +0.19% | +0.22% | 5 | 41.7% |
| Real Personal Consumption | Medium | 11 | 16,440.7 | +0.23% | +0.26% | 0 | 0.0% |
| Real Personal Consumption | High | 11 | 16,044.6 | +0.24% | +0.40% | 5 | 45.5% |
| Real Disposable Personal Income | Low | 12 | 18,266.9 | +0.06% | +0.29% | 2 | 16.7% |
| Real Disposable Personal Income | Medium | 11 | 18,123.6 | +0.18% | +0.23% | 2 | 18.2% |
| Real Disposable Personal Income | High | 11 | 17,832.9 | +0.19% | +0.20% | 1 | 9.1% |
| Personal Saving Rate | Low | 12 | 4.69% | -0.12 pp | +0.31 pp | 1 | 8.3% |
| Personal Saving Rate | Medium | 11 | 5.47% | -0.05 pp | +0.19 pp | 1 | 9.1% |
| Personal Saving Rate | High | 11 | 6.25% | -0.05 pp | +0.28 pp | 4 | 36.4% |
