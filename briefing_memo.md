# Market Briefing Memo: U.S. Consumer Sentiment vs. Personal Spending Tracker

**As of 2026-10-01**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-10-01**, **Consumer Sentiment Index (`UMCSENT`)** stood at **48.00**, a move of **-31.13%** since the end of 2023. Its moving-average trend currently reads **Downtrend**, with **3** unusual-move alerts flagged across the 34-month window.

## Current dashboard snapshot

- **Consumer Sentiment Index (`UMCSENT`)**: latest **48.00** (-31.13% since end-2023), range 44.80 to 79.40, currently in **Downtrend** (MA3: 49.27, MA6: 49.55).
- **Personal Consumption (Nominal) (`PCE`)**: latest **22,562.2** (+17.43% since end-2023), range 19,239.6 to 22,562.2, currently in **Uptrend** (MA3: 22,473.9, MA6: 22,282.0).
- **Real Personal Consumption (`PCEC96`)**: latest **17,003.0** (+7.75% since end-2023), range 15,744.7 to 17,008.8, currently in **Uptrend** (MA3: 17,000.5, MA6: 16,920.6).
- **Real Disposable Personal Income (`DSPIC96`)**: latest **18,460.3** (+4.95% since end-2023), range 17,679.6 to 18,460.3, currently in **Uptrend** (MA3: 18,409.8, MA6: 18,372.2).
- **Personal Saving Rate (`PSAVERT`)**: latest **4.10%** (-2.50 pp since end-2023), range 3.60% to 7.20%, currently in **Downtrend** (MA3: 3.87%, MA6: 4.08%).

## Extremes and risk alerts

- **Consumer Sentiment Index period low**: 44.80 on **2026-05-01**.
- **Consumer Sentiment Index period high**: 79.40 on **2024-03-01**.
- **Regime thresholds (Consumer Sentiment)**: Low <= **53.6**, High > **67.9**.

## What to watch

- Whether soft consumer sentiment eventually slows real personal consumption expenditures.
- Whether the personal saving rate stabilizes or falls further as households fund spending.

*Data: Federal Reserve Bank of St. Louis (FRED) series UMCSENT, PCE, PCEC96, DSPIC96, PSAVERT. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*
