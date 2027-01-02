# Daily picks — 2026-12-31

Goal: **+20% (or +10%) before a -10% loss**, daily chart, buy near the close, exit after 63 trading days at the latest.
Model trained on 536,558 past snapshots of 1484 stocks. Probabilities are in %.

**Probabilities are calibrated out-of-sample** (model trained before 2023, checked on 2023-today). On those held-out years: all stocks hit +20% before -10% 24% of the time; the model's top 10% 36% (avg +1.5% net per trade; break-even ~33%). +10% before -10%: 50% vs 49% (break-even ~50%).

Columns: p_b20 / p_b10 = chance (%) of +20% / +10% before -10%. `setups_last_3_days` = setups that fired recently (e.g. ep_gap10 = episodic pivot, falling_wedge, desc_triangle). Not financial advice; paper trade first.

## Leaders (your style): RS in the top 30%, within 25% of the 52-week high, above the 50-day

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days                                                                  | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:------------------------------------------------------------------------------------|:-----------------------|
| PI       |  191.54 |   36.20 |   52.00 |      172.39 |        210.69 |        229.85 |      4.30 |     81.30 |          -11.90 |         1.00 |                                                                                     | Information Technology |
| P        |  136.02 |   36.20 |   53.60 |      122.42 |        149.62 |        163.22 |      4.70 |     98.50 |          -13.70 |         3.00 |                                                                                     | Information Technology |
| CRWD     |  269.57 |   36.20 |   53.60 |      242.61 |        296.53 |        323.48 |      4.90 |     97.80 |           -6.10 |         4.00 | qull_breakout                                                                       | Information Technology |
| MPWR     | 1383.47 |   36.20 |   53.60 |     1245.12 |       1521.82 |       1660.16 |      4.70 |     84.80 |          -18.90 |         1.00 |                                                                                     | Information Technology |
| CXW      |   31.28 |   36.10 |   52.60 |       28.15 |         34.41 |         37.54 |      3.70 |     84.00 |          -14.40 |         3.00 |                                                                                     | Industrials            |
| SNX      |  242.57 |   36.10 |   52.60 |      218.31 |        266.83 |        291.08 |      3.30 |     77.90 |          -18.70 |         0.00 |                                                                                     | Information Technology |
| CVLT     |  200.12 |   36.10 |   51.00 |      180.11 |        220.13 |        240.14 |      4.10 |     96.70 |           -1.50 |         4.00 |                                                                                     | Information Technology |
| ANF      |  185.14 |   36.10 |   52.00 |      166.63 |        203.65 |        222.17 |      4.10 |     98.60 |           -6.30 |         4.00 |                                                                                     | Consumer Discretionary |
| HPQ      |   31.83 |   36.10 |   53.60 |       28.65 |         35.01 |         38.20 |      3.90 |     92.40 |          -11.30 |         4.00 |                                                                                     | Information Technology |
| TENB     |   61.83 |   36.10 |   48.60 |       55.65 |         68.01 |         74.20 |      5.60 |     99.90 |           -3.30 |         4.00 | donchian_20, donchian_55, high52                                                    | Information Technology |
| DUOL     |  173.78 |   36.10 |   51.00 |      156.40 |        191.16 |        208.54 |      4.80 |     84.80 |           -9.90 |         3.00 | pocket_pivot                                                                        | Consumer Discretionary |
| EXTR     |   34.49 |   36.10 |   48.80 |       31.04 |         37.94 |         41.39 |      4.90 |     98.70 |           -3.70 |         2.00 | donchian_20, donchian_55, high52                                                    | Information Technology |
| LSCC     |  175.84 |   36.10 |   48.80 |      158.26 |        193.42 |        211.01 |      6.50 |     99.00 |           -7.80 |         1.00 |                                                                                     | Information Technology |
| EAT      |  213.09 |   36.10 |   51.00 |      191.78 |        234.40 |        255.71 |      4.40 |     90.00 |          -16.40 |         2.00 |                                                                                     | Consumer Discretionary |
| FFIV     |  466.28 |   36.10 |   48.80 |      419.65 |        512.91 |        559.54 |      5.30 |     93.30 |           -3.50 |         1.00 | qull_breakout                                                                       | Information Technology |
| RAL      |   78.41 |   36.10 |   48.60 |       70.57 |         86.25 |         94.09 |      3.30 |     90.30 |           -4.30 |         6.00 |                                                                                     | Information Technology |
| AVGO     |  386.85 |   36.10 |   51.00 |      348.17 |        425.54 |        464.22 |      3.80 |     73.20 |          -21.40 |         1.00 |                                                                                     | Information Technology |
| ARLO     |   14.46 |   36.10 |   48.80 |       13.01 |         15.91 |         17.35 |      3.80 |     71.20 |          -14.40 |         1.00 |                                                                                     | Information Technology |
| PAYC     |  251.19 |   36.10 |   50.70 |      226.07 |        276.31 |        301.43 |      2.90 |     97.10 |           -8.60 |         1.00 |                                                                                     | Industrials            |
| GEO      |   32.32 |   35.80 |   52.80 |       29.09 |         35.55 |         38.78 |      3.50 |     95.10 |           -8.10 |         6.00 |                                                                                     | Industrials            |
| ACHC     |   35.22 |   35.80 |   48.60 |       31.70 |         38.74 |         42.26 |      4.40 |     98.50 |          -11.30 |         4.00 |                                                                                     | Health Care            |
| NTAP     |  202.35 |   35.80 |   52.00 |      182.12 |        222.59 |        242.82 |      3.90 |     95.00 |          -16.00 |         4.00 |                                                                                     | Information Technology |
| UPBD     |   30.05 |   35.80 |   53.60 |       27.04 |         33.05 |         36.06 |      5.00 |     99.60 |          -10.60 |         0.00 |                                                                                     | Consumer Discretionary |
| FTNT     |  213.67 |   35.80 |   52.00 |      192.30 |        235.04 |        256.40 |      5.00 |     99.30 |           -2.40 |         1.00 |                                                                                     | Information Technology |
| OKTA     |  248.97 |   35.80 |   48.60 |      224.07 |        273.87 |        298.76 |      5.90 |     99.70 |           -5.70 |         5.00 | donchian_20, donchian_55, high52, flag_30, qull_breakout                            | Information Technology |
| ANET     |  228.02 |   35.80 |   48.60 |      205.22 |        250.82 |        273.62 |      4.20 |     96.40 |           -4.30 |         1.00 |                                                                                     | Information Technology |
| ATEN     |   47.98 |   35.80 |   51.00 |       43.18 |         52.78 |         57.58 |      5.60 |     99.70 |           -4.30 |         2.00 |                                                                                     | Information Technology |
| ATI      |  215.17 |   35.80 |   52.00 |      193.65 |        236.69 |        258.20 |      3.10 |     95.30 |          -11.70 |         1.00 |                                                                                     | Industrials            |
| PANW     |  514.17 |   35.80 |   52.00 |      462.75 |        565.59 |        617.00 |      4.40 |     99.50 |           -4.00 |         5.00 |                                                                                     | Information Technology |
| QLYS     |  250.96 |   35.80 |   48.80 |      225.86 |        276.06 |        301.15 |      5.80 |     98.80 |           -4.80 |         6.00 | donchian_20, donchian_55, high52, flag_30, flag_60, qull_breakout, qull_breakout_60 | Information Technology |

## All stocks (the model's overall favourites; often beaten-down, volatile names)

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| INTC     |   55.52 |   36.20 |   48.60 |       49.97 |         61.07 |         66.62 |      4.70 |     11.50 |          -61.00 |         0.00 |                      | Information Technology |
| GLW      |  102.44 |   36.20 |   48.60 |       92.20 |        112.68 |        122.93 |      3.70 |     10.40 |          -62.10 |         0.00 |                      | Information Technology |
| MKSI     |  184.49 |   36.20 |   51.30 |      166.04 |        202.94 |        221.39 |      3.80 |     11.20 |          -58.70 |         0.00 |                      | Information Technology |
| AEIS     |  214.83 |   36.20 |   51.30 |      193.35 |        236.31 |        257.80 |      3.70 |     14.00 |          -45.90 |         0.00 |                      | Information Technology |
| KLIC     |   54.13 |   36.20 |   51.30 |       48.72 |         59.54 |         64.96 |      3.90 |      7.30 |          -59.90 |         0.00 |                      | Information Technology |
| MXL      |   42.98 |   36.20 |   53.20 |       38.68 |         47.28 |         51.58 |      6.40 |     61.90 |          -66.50 |         0.00 |                      | Information Technology |
| AMAT     |  286.24 |   36.20 |   51.30 |      257.62 |        314.86 |        343.49 |      4.40 |      6.10 |          -61.20 |         0.00 |                      | Information Technology |
| CBRL     |   62.27 |   36.20 |   51.00 |       56.04 |         68.50 |         74.72 |      4.70 |     98.70 |          -19.40 |         4.00 |                      | Consumer Discretionary |
| CRSR     |   10.88 |   36.20 |   53.20 |        9.79 |         11.97 |         13.06 |      4.00 |     88.50 |          -27.40 |         2.00 |                      | Information Technology |
| KLAC     |  134.24 |   36.20 |   50.90 |      120.82 |        147.66 |        161.09 |      4.30 |     10.90 |          -56.20 |         0.00 |                      | Information Technology |
| VECO     |   35.81 |   36.20 |   48.60 |       32.23 |         39.39 |         42.97 |      4.60 |     16.60 |          -58.70 |         0.00 |                      | Information Technology |
| ON       |   65.46 |   36.20 |   50.90 |       58.91 |         72.01 |         78.55 |      4.10 |     31.10 |          -51.50 |         0.00 |                      | Information Technology |
| COHU     |   37.12 |   36.20 |   50.90 |       33.41 |         40.83 |         44.54 |      4.70 |     23.70 |          -51.00 |         0.00 |                      | Information Technology |
| PDFS     |   32.62 |   36.20 |   52.80 |       29.36 |         35.88 |         39.14 |      4.90 |      8.60 |          -54.50 |         0.00 |                      | Information Technology |
| FORM     |   69.60 |   36.20 |   51.30 |       62.64 |         76.56 |         83.52 |      4.70 |      7.70 |          -56.60 |         0.00 |                      | Information Technology |
| TWLO     |  174.38 |   36.20 |   50.00 |      156.94 |        191.82 |        209.26 |      4.20 |     19.40 |          -43.50 |         0.00 |                      | Information Technology |
| SANM     |  166.32 |   36.20 |   52.80 |      149.69 |        182.95 |        199.58 |      4.40 |     21.50 |          -42.40 |         0.00 |                      | Information Technology |
| MAN      |   43.42 |   36.20 |   50.90 |       39.08 |         47.76 |         52.10 |      3.20 |     71.80 |          -31.00 |         1.00 |                      | Industrials            |
| MU       |  680.03 |   36.20 |   53.20 |      612.03 |        748.03 |        816.04 |      5.50 |     80.00 |          -45.80 |         0.00 |                      | Information Technology |
| PENG     |   36.10 |   36.20 |   50.90 |       32.49 |         39.71 |         43.32 |      6.00 |     45.40 |          -59.80 |         0.00 |                      | Information Technology |
| MRVL     |  155.54 |   36.20 |   52.80 |      139.99 |        171.09 |        186.65 |      5.00 |     41.60 |          -52.80 |         0.00 |                      | Information Technology |
| ACLS     |   93.37 |   36.20 |   50.90 |       84.03 |        102.71 |        112.04 |      4.80 |     14.70 |          -51.80 |         0.00 |                      | Information Technology |
| QCOM     |  158.28 |   36.20 |   50.90 |      142.45 |        174.11 |        189.94 |      3.50 |     30.70 |          -38.20 |         0.00 |                      | Information Technology |
| ICHR     |   26.41 |   36.20 |   52.80 |       23.77 |         29.05 |         31.69 |      5.80 |      5.10 |          -76.70 |         0.00 |                      | Information Technology |
| LITE     |  605.44 |   36.20 |   53.20 |      544.90 |        665.98 |        726.53 |      5.20 |     43.70 |          -47.00 |         0.00 |                      | Information Technology |
| KEYS     |  295.01 |   36.20 |   50.90 |      265.51 |        324.51 |        354.01 |      3.00 |     56.50 |          -24.30 |         0.00 |                      | Information Technology |
| HPE      |   48.69 |   36.20 |   48.80 |       43.82 |         53.56 |         58.43 |      4.30 |     92.00 |          -33.60 |         1.00 |                      | Information Technology |
| ONTO     |  164.49 |   36.20 |   50.90 |      148.04 |        180.94 |        197.39 |      4.80 |      5.70 |          -57.40 |         0.00 |                      | Information Technology |
| DIOD     |   78.72 |   36.20 |   51.30 |       70.85 |         86.59 |         94.46 |      3.80 |     59.50 |          -37.50 |         0.00 |                      | Information Technology |
| PI       |  191.54 |   36.20 |   52.00 |      172.39 |        210.69 |        229.85 |      4.30 |     81.30 |          -11.90 |         1.00 |                      | Information Technology |