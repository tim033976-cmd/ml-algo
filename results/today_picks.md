# Daily picks — 2026-12-15

Goal: **+20% (or +10%) before a -10% loss**, daily chart, buy near the close, exit after 63 trading days at the latest.
Model trained on 543,330 past snapshots of 1535 stocks. Probabilities are in %.

**Probabilities are calibrated out-of-sample** (model trained before 2023, checked on 2023-today). On those held-out years: all stocks hit +20% before -10% 24% of the time; the model's top 10% 35% (avg +1.3% net per trade; break-even ~33%). +10% before -10%: 50% vs 50% (break-even ~50%).

Columns: p_b20 / p_b10 = chance (%) of +20% / +10% before -10%. `setups_last_3_days` = setups that fired recently (e.g. ep_gap10 = episodic pivot, falling_wedge, desc_triangle). Not financial advice; paper trade first.

## Leaders (your style): RS in the top 30%, within 25% of the 52-week high, above the 50-day

_No leaders today._

## All stocks (the model's overall favourites; often beaten-down, volatile names)

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| WLY      |   45.36 |   35.30 |   50.40 |       40.82 |         49.90 |         54.43 |      4.30 |    100.00 |          -20.50 |         0.00 |                      | Communication Services |
| ADEA     |   16.13 |   35.30 |   51.00 |       14.52 |         17.74 |         19.36 |      5.60 |     40.00 |          -52.70 |         0.00 |                      | Information Technology |
| HUBB     |  411.92 |   35.30 |   50.00 |      370.73 |        453.11 |        494.30 |      3.20 |     80.00 |          -26.50 |         0.00 |                      | Industrials            |