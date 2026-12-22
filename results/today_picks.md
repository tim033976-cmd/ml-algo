# Daily picks — 2026-12-21

Goal: **+20% (or +10%) before a -10% loss**, daily chart, buy near the close, exit after 63 trading days at the latest.
Model trained on 535,965 past snapshots of 1481 stocks. Probabilities are in %.

**Probabilities are calibrated out-of-sample** (model trained before 2023, checked on 2023-today). On those held-out years: all stocks hit +20% before -10% 24% of the time; the model's top 10% 35% (avg +1.3% net per trade; break-even ~33%). +10% before -10%: 50% vs 49% (break-even ~50%).

Columns: p_b20 / p_b10 = chance (%) of +20% / +10% before -10%. `setups_last_3_days` = setups that fired recently (e.g. ep_gap10 = episodic pivot, falling_wedge, desc_triangle). Not financial advice; paper trade first.

## Leaders (your style): RS in the top 30%, within 25% of the 52-week high, above the 50-day

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days                | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:----------------------------------|:-----------------------|
| AMD      |  504.94 |   35.10 |   48.30 |      454.45 |        555.43 |        605.93 |      6.40 |     94.90 |          -23.30 |         0.00 |                                   | Information Technology |
| SDGR     |   26.72 |   35.10 |   52.30 |       24.05 |         29.39 |         32.06 |      6.50 |     94.40 |          -21.40 |         3.00 |                                   | Health Care            |
| NTAP     |  198.40 |   35.10 |   52.80 |      178.56 |        218.24 |        238.08 |      4.90 |     93.90 |          -17.60 |         4.00 | donchian_20                       | Information Technology |
| ILMN     |  237.82 |   35.10 |   52.30 |      214.04 |        261.60 |        285.38 |      4.70 |     94.80 |          -23.10 |        10.00 |                                   | Health Care            |
| LFUS     |  396.77 |   34.90 |   48.80 |      357.09 |        436.45 |        476.12 |      3.60 |     71.00 |          -20.40 |         0.00 | tc_supertrend_ema                 | Information Technology |
| OKTA     |  224.23 |   34.90 |   52.30 |      201.81 |        246.65 |        269.08 |      7.10 |     99.40 |           -8.50 |         4.00 | wf_scan_pullback                  | Information Technology |
| TENB     |   55.64 |   34.90 |   52.30 |       50.08 |         61.20 |         66.77 |      6.20 |     99.80 |           -5.20 |         3.00 |                                   | Information Technology |
| SEZL     |  150.15 |   34.90 |   51.40 |      135.13 |        165.16 |        180.18 |      7.60 |     97.20 |          -23.30 |         3.00 |                                   | Financials             |
| KEYS     |  329.13 |   34.90 |   51.40 |      296.22 |        362.04 |        394.96 |      3.50 |     78.30 |          -15.60 |         1.00 |                                   | Information Technology |
| PSN      |   56.99 |   34.90 |   48.30 |       51.29 |         62.69 |         68.39 |      3.50 |     77.00 |          -23.60 |         1.00 |                                   | Industrials            |
| GEO      |   33.93 |   34.90 |   52.30 |       30.54 |         37.32 |         40.72 |      3.90 |     96.10 |           -3.60 |         6.00 | pocket_pivot, wf_scan_pullback    | Industrials            |
| FTNT     |  195.13 |   34.90 |   52.80 |      175.62 |        214.64 |        234.16 |      5.50 |     98.40 |           -1.00 |         1.00 | donchian_20                       | Information Technology |
| ANF      |  179.52 |   34.90 |   52.10 |      161.57 |        197.47 |        215.42 |      5.20 |     98.80 |           -7.20 |         4.00 |                                   | Consumer Discretionary |
| P        |  137.17 |   34.90 |   51.40 |      123.45 |        150.89 |        164.60 |      5.90 |     99.10 |          -12.90 |         3.00 |                                   | Information Technology |
| ACHC     |   36.32 |   34.90 |   51.80 |       32.69 |         39.95 |         43.58 |      4.70 |     99.10 |           -8.50 |         4.00 | pocket_pivot, wf_scan_pullback    | Health Care            |
| INSW     |  103.97 |   34.90 |   52.30 |       93.57 |        114.37 |        124.76 |      3.70 |     98.40 |          -13.70 |        12.00 | flag_30_early, tc_supertrend_ema  | Energy                 |
| ATEN     |   45.69 |   34.90 |   52.30 |       41.12 |         50.26 |         54.83 |      6.00 |     99.70 |           -0.20 |         2.00 | flag_30_early                     | Information Technology |
| TRUP     |   40.36 |   34.90 |   52.30 |       36.32 |         44.40 |         48.43 |      3.80 |     97.90 |           -0.90 |         2.00 | pocket_pivot, wf_scan_pullback    | Financials             |
| GEN      |   32.26 |   34.90 |   52.10 |       29.03 |         35.49 |         38.71 |      3.60 |     88.50 |           -2.40 |         2.00 | pocket_pivot, wf_scan_pullback    | Information Technology |
| AZTA     |   51.35 |   34.90 |   52.10 |       46.21 |         56.48 |         61.62 |      4.60 |     99.30 |           -1.20 |         2.00 |                                   | Health Care            |
| SEI      |   71.93 |   34.50 |   52.80 |       64.74 |         79.12 |         86.32 |      6.90 |     86.40 |          -16.20 |         0.00 |                                   | Energy                 |
| PWR      |  662.64 |   34.50 |   51.40 |      596.38 |        728.90 |        795.17 |      4.30 |     80.40 |          -16.00 |         0.00 | tc_supertrend_ema                 | Industrials            |
| ATI      |  216.01 |   34.50 |   51.40 |      194.41 |        237.61 |        259.21 |      4.00 |     95.30 |          -11.30 |         1.00 | donchian_20, donchian_55, flag_30 | Industrials            |
| NE       |   41.81 |   34.50 |   48.30 |       37.63 |         45.99 |         50.17 |      3.60 |     77.40 |          -21.30 |         0.00 |                                   | Energy                 |
| PI       |  211.89 |   34.50 |   51.40 |      190.70 |        233.08 |        254.27 |      5.90 |     94.30 |           -2.60 |         1.00 | donchian_55, base_50              | Information Technology |
| CRWD     |  256.12 |   34.50 |   52.80 |      230.51 |        281.73 |        307.34 |      6.20 |     97.70 |          -10.80 |         4.00 |                                   | Information Technology |
| CXW      |   32.11 |   34.50 |   51.40 |       28.90 |         35.32 |         38.53 |      4.10 |     86.40 |          -12.10 |         3.00 | wf_scan_pullback                  | Industrials            |
| RELY     |   27.49 |   34.50 |   52.30 |       24.74 |         30.24 |         32.99 |      4.80 |     97.60 |           -1.80 |         1.00 |                                   | Financials             |
| CERT     |   11.00 |   34.50 |   52.10 |        9.90 |         12.10 |         13.20 |      4.50 |     97.40 |          -12.80 |         4.00 |                                   | Health Care            |
| CVLT     |  180.92 |   34.50 |   52.80 |      162.83 |        199.01 |        217.10 |      4.40 |     94.70 |           -1.70 |         3.00 |                                   | Information Technology |

## All stocks (the model's overall favourites; often beaten-down, volatile names)

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| ROCK     |   24.97 |   35.10 |   50.60 |       22.47 |         27.47 |         29.96 |      7.50 |      1.70 |          -57.30 |         0.00 |                      | Industrials            |
| COIN     |   96.83 |   35.10 |   50.60 |       87.15 |        106.51 |        116.20 |      6.00 |      1.00 |          -63.20 |         0.00 |                      | Financials             |
| HIMS     |   13.50 |   35.10 |   48.80 |       12.15 |         14.85 |         16.20 |      5.40 |      0.50 |          -65.40 |         0.00 |                      | Health Care            |
| CLSK     |    5.11 |   35.10 |   50.60 |        4.60 |          5.62 |          6.13 |     11.00 |      0.30 |          -73.30 |         0.00 |                      | Information Technology |
| UPWK     |    7.18 |   35.10 |   48.80 |        6.46 |          7.90 |          8.62 |      4.70 |      6.10 |          -68.60 |         0.00 |                      | Industrials            |
| SNDK     |   91.85 |   35.10 |   48.30 |       82.66 |        101.03 |        110.22 |      9.00 |     90.40 |          -68.80 |         0.00 |                      | Information Technology |
| ICHR     |   30.65 |   35.10 |   50.60 |       27.58 |         33.71 |         36.78 |      7.40 |     17.80 |          -73.00 |         0.00 |                      | Information Technology |
| LRCX     |  191.13 |   35.10 |   48.80 |      172.02 |        210.24 |        229.36 |      5.30 |      8.40 |          -56.30 |         0.00 |                      | Information Technology |
| MKSI     |  207.19 |   35.10 |   48.30 |      186.47 |        227.91 |        248.63 |      4.70 |     23.80 |          -53.60 |         0.00 |                      | Information Technology |
| ACMR     |   39.53 |   35.10 |   48.30 |       35.58 |         43.48 |         47.44 |      6.30 |      3.20 |          -68.90 |         0.00 |                      | Information Technology |
| AESI     |    6.09 |   35.10 |   50.60 |        5.48 |          6.70 |          7.31 |      9.80 |      1.10 |          -69.70 |         0.00 |                      | Energy                 |
| TPL      |  276.13 |   35.10 |   50.60 |      248.52 |        303.74 |        331.36 |      4.80 |     13.60 |          -49.20 |         0.00 |                      | Energy                 |
| CRK      |   10.32 |   35.10 |   50.60 |        9.29 |         11.35 |         12.38 |      5.00 |      4.90 |          -60.10 |         0.00 |                      | Energy                 |
| MTZ      |  191.11 |   35.10 |   48.30 |      172.00 |        210.22 |        229.33 |      5.50 |      9.30 |          -56.70 |         0.00 |                      | Industrials            |
| BTU      |   16.36 |   35.10 |   48.30 |       14.72 |         18.00 |         19.63 |      4.50 |      2.40 |          -59.80 |         0.00 |                      | Energy                 |
| AVAV     |  143.27 |   35.10 |   50.60 |      128.94 |        157.60 |        171.92 |      6.70 |     17.30 |          -64.90 |         0.00 |                      | Industrials            |
| ONTO     |  183.84 |   35.10 |   50.60 |      165.46 |        202.22 |        220.61 |      5.80 |     11.30 |          -52.40 |         0.00 |                      | Information Technology |
| SNEX     |   36.76 |   35.10 |   48.30 |       33.08 |         40.44 |         44.11 |      4.50 |      2.00 |          -61.20 |         0.00 |                      | Financials             |
| AMKR     |   32.41 |   35.10 |   48.30 |       29.17 |         35.65 |         38.89 |      5.30 |      2.20 |          -66.30 |         0.00 |                      | Information Technology |
| TTMI     |   74.77 |   35.10 |   50.60 |       67.29 |         82.25 |         89.72 |      6.90 |      4.50 |          -66.60 |         0.00 |                      | Information Technology |
| NKE      |   32.39 |   35.10 |   48.30 |       29.15 |         35.63 |         38.87 |      3.30 |      8.30 |          -50.90 |         0.00 |                      | Consumer Discretionary |
| ROAD     |   74.23 |   35.10 |   48.30 |       66.81 |         81.65 |         89.08 |      4.90 |      5.10 |          -50.80 |         0.00 |                      | Industrials            |
| POWL     |  168.35 |   35.10 |   48.30 |      151.52 |        185.19 |        202.02 |      5.50 |     45.10 |          -48.60 |         0.00 |                      | Industrials            |
| FIX      | 1217.41 |   35.10 |   50.60 |     1095.67 |       1339.15 |       1460.89 |      4.10 |     25.90 |          -41.20 |         0.00 |                      | Industrials            |
| HUBG     |   20.18 |   35.10 |   50.60 |       18.16 |         22.20 |         24.22 |      6.00 |      1.30 |          -61.50 |         0.00 |                      | Industrials            |
| WERN     |   26.20 |   35.10 |   48.30 |       23.58 |         28.82 |         31.44 |      3.60 |      8.60 |          -44.60 |         0.00 | tc_supertrend_ema    | Industrials            |
| GBX      |   32.17 |   35.10 |   48.30 |       28.95 |         35.39 |         38.60 |      3.50 |      5.90 |          -44.40 |         0.00 |                      | Industrials            |
| BE       |  210.72 |   35.10 |   48.30 |      189.65 |        231.79 |        252.86 |      7.50 |     91.40 |          -40.00 |         0.00 |                      | Industrials            |
| WLK      |   56.75 |   35.10 |   48.30 |       51.08 |         62.43 |         68.10 |      3.60 |     11.10 |          -53.30 |         0.00 |                      | Materials              |
| INTC     |   59.20 |   35.10 |   50.60 |       53.28 |         65.12 |         71.04 |      5.80 |     13.30 |          -58.40 |         0.00 |                      | Information Technology |