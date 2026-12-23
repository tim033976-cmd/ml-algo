# Daily picks — 2026-12-22

Goal: **+20% (or +10%) before a -10% loss**, daily chart, buy near the close, exit after 63 trading days at the latest.
Model trained on 536,540 past snapshots of 1484 stocks. Probabilities are in %.

**Probabilities are calibrated out-of-sample** (model trained before 2023, checked on 2023-today). On those held-out years: all stocks hit +20% before -10% 24% of the time; the model's top 10% 35% (avg +1.2% net per trade; break-even ~33%). +10% before -10%: 50% vs 50% (break-even ~50%).

Columns: p_b20 / p_b10 = chance (%) of +20% / +10% before -10%. `setups_last_3_days` = setups that fired recently (e.g. ep_gap10 = episodic pivot, falling_wedge, desc_triangle). Not financial advice; paper trade first.

## Leaders (your style): RS in the top 30%, within 25% of the 52-week high, above the 50-day

_No leaders today._

## All stocks (the model's overall favourites; often beaten-down, volatile names)

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| ADEA     |   17.69 |   34.90 |   49.00 |       15.93 |         19.46 |         21.23 |      4.80 |     60.00 |          -48.10 |         0.00 | donchian_20          | Information Technology |
| WLY      |   46.15 |   34.40 |   49.00 |       41.54 |         50.77 |         55.38 |      4.00 |    100.00 |          -19.10 |         0.00 |                      | Communication Services |
| TXCP     |   82.82 |   32.90 |   50.60 |       74.54 |         91.10 |         99.38 |      3.60 |     40.00 |          -23.50 |         0.00 |                      | Financials             |
| HUBB     |  432.31 |   30.00 |   50.60 |      389.08 |        475.54 |        518.77 |      2.80 |     80.00 |          -22.80 |         0.00 |                      | Industrials            |