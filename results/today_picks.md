# Daily picks — 2026-12-30

Goal: **+20% (or +10%) before a -10% loss**, daily chart, buy near the close, exit after 63 trading days at the latest.
Model trained on 536,549 past snapshots of 1484 stocks. Probabilities are in %.

**Probabilities are calibrated out-of-sample** (model trained before 2023, checked on 2023-today). On those held-out years: all stocks hit +20% before -10% 24% of the time; the model's top 10% 35% (avg +1.4% net per trade; break-even ~33%). +10% before -10%: 50% vs 48% (break-even ~50%).

Columns: p_b20 / p_b10 = chance (%) of +20% / +10% before -10%. `setups_last_3_days` = setups that fired recently (e.g. ep_gap10 = episodic pivot, falling_wedge, desc_triangle). Not financial advice; paper trade first.

## Leaders (your style): RS in the top 30%, within 25% of the 52-week high, above the 50-day

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days                                                | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:------------------------------------------------------------------|:-----------------------|
| CRWD     |  272.10 |   35.30 |   49.90 |      244.89 |        299.31 |        326.52 |      5.10 |     97.80 |           -5.20 |         4.00 | qull_breakout                                                     | Information Technology |
| PI       |  196.91 |   33.20 |   49.90 |      177.22 |        216.60 |        236.29 |      4.90 |     83.80 |           -9.50 |         1.00 |                                                                   | Information Technology |
| PTEN     |   11.03 |   33.20 |   49.70 |        9.93 |         12.13 |         13.24 |      3.90 |     95.60 |          -16.80 |         0.00 |                                                                   | Energy                 |
| P        |  139.17 |   33.20 |   49.90 |      125.25 |        153.09 |        167.00 |      4.70 |     98.50 |          -11.70 |         3.00 |                                                                   | Information Technology |
| GEO      |   32.40 |   32.60 |   49.80 |       29.16 |         35.64 |         38.88 |      3.60 |     93.90 |           -7.90 |         6.00 |                                                                   | Industrials            |
| FTNT     |  214.82 |   32.60 |   49.80 |      193.34 |        236.30 |        257.78 |      5.10 |     99.30 |           -1.90 |         1.00 |                                                                   | Information Technology |
| ATEN     |   49.16 |   32.60 |   48.90 |       44.24 |         54.08 |         58.99 |      5.70 |     99.80 |           -1.90 |         2.00 |                                                                   | Information Technology |
| ANET     |  233.24 |   32.60 |   48.90 |      209.92 |        256.56 |        279.89 |      4.10 |     96.20 |           -2.10 |         1.00 |                                                                   | Information Technology |
| TENB     |   62.28 |   32.60 |   48.90 |       56.05 |         68.51 |         74.74 |      5.70 |     99.90 |           -2.60 |         4.00 | donchian_20, donchian_55, high52, qull_breakout, qull_breakout_60 | Information Technology |
| OKTA     |  254.05 |   32.60 |   49.90 |      228.65 |        279.46 |        304.86 |      6.40 |     99.70 |           -3.80 |         5.00 | qull_breakout                                                     | Information Technology |
| LSCC     |  179.83 |   32.60 |   49.90 |      161.85 |        197.81 |        215.80 |      6.60 |     99.10 |           -5.70 |         1.00 |                                                                   | Information Technology |
| DT       |   55.47 |   32.60 |   48.90 |       49.92 |         61.02 |         66.56 |      3.80 |     73.80 |          -16.30 |         2.00 |                                                                   | Information Technology |
| ENOV     |   27.78 |   32.60 |   48.60 |       25.00 |         30.56 |         33.34 |      4.40 |     93.70 |          -12.30 |         0.00 |                                                                   | Health Care            |
| DOCU     |   82.49 |   32.60 |   49.80 |       74.24 |         90.74 |         98.99 |      3.90 |     95.80 |          -11.60 |         3.00 | wf_scan_pullback                                                  | Information Technology |
| PLTR     |  212.92 |   32.60 |   50.20 |      191.63 |        234.21 |        255.50 |      3.60 |     92.80 |           -1.50 |         1.00 | qull_breakout                                                     | Information Technology |
| MPWR     | 1405.98 |   30.50 |   47.80 |     1265.38 |       1546.58 |       1687.18 |      4.70 |     83.20 |          -17.70 |         1.00 |                                                                   | Information Technology |
| HPQ      |   32.01 |   30.50 |   49.90 |       28.81 |         35.21 |         38.41 |      4.00 |     92.30 |          -10.80 |         4.00 |                                                                   | Information Technology |
| FFIV     |  465.82 |   30.50 |   50.20 |      419.24 |        512.40 |        558.98 |      5.30 |     91.20 |           -3.60 |         1.00 | qull_breakout                                                     | Information Technology |
| RELY     |   26.63 |   30.50 |   48.60 |       23.97 |         29.29 |         31.96 |      4.30 |     96.40 |           -6.30 |         1.00 |                                                                   | Financials             |
| NTAP     |  206.05 |   30.50 |   48.60 |      185.45 |        226.66 |        247.26 |      4.10 |     94.60 |          -14.50 |         4.00 |                                                                   | Information Technology |
| QLYS     |  256.69 |   30.50 |   49.90 |      231.02 |        282.36 |        308.03 |      5.90 |     99.00 |           -2.60 |         6.00 | qull_breakout, qull_breakout_60                                   | Information Technology |
| QNST     |   20.27 |   30.50 |   48.90 |       18.24 |         22.30 |         24.32 |      4.50 |     94.40 |          -10.50 |         2.00 |                                                                   | Communication Services |
| PANW     |  522.92 |   30.50 |   49.90 |      470.63 |        575.21 |        627.50 |      4.50 |     99.50 |           -2.40 |         5.00 |                                                                   | Information Technology |
| SAIC     |  152.47 |   30.50 |   50.20 |      137.22 |        167.72 |        182.96 |      3.70 |     94.70 |          -13.60 |         4.00 |                                                                   | Industrials            |
| CVLT     |  198.36 |   30.50 |   49.90 |      178.52 |        218.20 |        238.03 |      4.10 |     96.20 |           -1.40 |         4.00 |                                                                   | Information Technology |
| NSIT     |  177.01 |   30.50 |   50.20 |      159.31 |        194.71 |        212.41 |      4.90 |     98.00 |           -2.80 |         3.00 |                                                                   | Industrials            |
| CHYM     |   32.97 |   30.50 |   50.20 |       29.67 |         36.27 |         39.56 |      3.60 |     93.80 |          -10.70 |         4.00 |                                                                   | Financials             |
| PRG      |   46.21 |   30.50 |   48.90 |       41.59 |         50.83 |         55.45 |      3.30 |     95.20 |           -2.50 |         2.00 | pocket_pivot                                                      | Financials             |
| HURN     |  181.31 |   30.50 |   49.80 |      163.18 |        199.44 |        217.57 |      2.70 |     93.50 |          -10.80 |         1.00 |                                                                   | Industrials            |
| BOX      |   46.54 |   30.50 |   50.20 |       41.89 |         51.19 |         55.85 |      3.40 |     97.90 |           -8.90 |         4.00 |                                                                   | Information Technology |

## All stocks (the model's overall favourites; often beaten-down, volatile names)

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| MRVL     |  157.96 |   35.80 |   52.30 |      142.16 |        173.76 |        189.55 |      5.30 |     40.40 |          -52.10 |         0.00 |                      | Information Technology |
| ICHR     |   26.71 |   35.80 |   48.90 |       24.04 |         29.38 |         32.05 |      5.90 |      4.80 |          -76.50 |         0.00 |                      | Information Technology |
| SMTC     |  106.79 |   35.80 |   47.50 |       96.11 |        117.47 |        128.15 |      5.60 |     25.40 |          -47.10 |         0.00 |                      | Information Technology |
| VECO     |   36.42 |   35.80 |   52.20 |       32.78 |         40.06 |         43.70 |      4.70 |     13.90 |          -58.00 |         0.00 |                      | Information Technology |
| TTMI     |   67.01 |   35.80 |   50.20 |       60.31 |         73.71 |         80.41 |      5.40 |      2.60 |          -70.10 |         0.00 |                      | Information Technology |
| PENG     |   37.14 |   35.80 |   52.30 |       33.43 |         40.85 |         44.57 |      6.00 |     44.70 |          -58.70 |         0.00 |                      | Information Technology |
| ACLS     |   95.31 |   35.80 |   52.20 |       85.78 |        104.84 |        114.37 |      4.80 |     13.10 |          -50.80 |         0.00 |                      | Information Technology |
| VICR     |  123.23 |   35.80 |   49.80 |      110.91 |        135.55 |        147.88 |      5.40 |      2.50 |          -67.80 |         0.00 |                      | Industrials            |
| SITM     |  151.20 |   35.80 |   49.90 |      136.08 |        166.32 |        181.44 |      5.80 |     18.10 |          -49.70 |         0.00 |                      | Information Technology |
| CRSR     |   11.06 |   35.80 |   52.30 |        9.95 |         12.17 |         13.27 |      4.10 |     88.10 |          -26.20 |         2.00 |                      | Information Technology |
| DIOD     |   80.20 |   35.80 |   52.20 |       72.18 |         88.22 |         96.24 |      3.90 |     56.70 |          -36.30 |         0.00 |                      | Information Technology |
| VSH      |   25.51 |   35.80 |   53.50 |       22.96 |         28.06 |         30.61 |      4.30 |     44.10 |          -63.00 |         0.00 |                      | Information Technology |
| DELL     |  359.36 |   35.30 |   49.80 |      323.42 |        395.30 |        431.23 |      5.00 |     95.40 |          -39.60 |         0.00 |                      | Information Technology |
| SMCI     |   26.07 |   35.30 |   48.60 |       23.46 |         28.68 |         31.28 |      5.40 |     12.80 |          -49.30 |         0.00 |                      | Information Technology |
| HPE      |   49.44 |   35.30 |   49.70 |       44.50 |         54.38 |         59.33 |      4.30 |     90.10 |          -32.50 |         1.00 |                      | Information Technology |
| MKSI     |  186.99 |   35.30 |   49.80 |      168.29 |        205.69 |        224.39 |      3.90 |     10.20 |          -58.10 |         0.00 |                      | Information Technology |
| AMKR     |   29.83 |   35.30 |   49.70 |       26.85 |         32.81 |         35.80 |      4.40 |      1.80 |          -69.00 |         0.00 |                      | Information Technology |
| ACMR     |   35.36 |   35.30 |   49.70 |       31.82 |         38.90 |         42.43 |      4.90 |      1.50 |          -72.20 |         0.00 |                      | Information Technology |
| STRL     |  285.62 |   35.30 |   48.60 |      257.06 |        314.18 |        342.74 |      5.30 |      3.00 |          -71.60 |         0.00 |                      | Industrials            |
| FN       |  335.39 |   35.30 |   48.60 |      301.85 |        368.93 |        402.47 |      5.50 |      7.10 |          -55.20 |         0.00 |                      | Information Technology |
| DDOG     |  202.44 |   35.30 |   49.70 |      182.20 |        222.68 |        242.93 |      5.90 |     40.00 |          -32.70 |         0.00 |                      | Information Technology |
| VIAV     |   32.56 |   35.30 |   49.80 |       29.30 |         35.82 |         39.07 |      5.20 |     60.00 |          -46.10 |         0.00 |                      | Information Technology |
| SANM     |  171.99 |   35.30 |   48.90 |      154.79 |        189.19 |        206.39 |      4.30 |     22.30 |          -40.40 |         0.00 |                      | Information Technology |
| QCOM     |  160.38 |   35.30 |   47.80 |      144.34 |        176.42 |        192.46 |      3.50 |     29.20 |          -37.40 |         0.00 |                      | Information Technology |
| KTOS     |   32.31 |   35.30 |   48.60 |       29.08 |         35.54 |         38.77 |      4.30 |      2.60 |          -75.90 |         0.00 |                      | Industrials            |
| AVAV     |  128.67 |   35.30 |   48.60 |      115.80 |        141.54 |        154.40 |      6.50 |      8.60 |          -68.50 |         0.00 |                      | Industrials            |
| CRWD     |  272.10 |   35.30 |   49.90 |      244.89 |        299.31 |        326.52 |      5.10 |     97.80 |           -5.20 |         4.00 | qull_breakout        | Information Technology |
| COHR     |  244.52 |   35.30 |   47.80 |      220.07 |        268.97 |        293.42 |      6.70 |     34.20 |          -44.40 |         0.00 |                      | Information Technology |
| POWL     |  157.20 |   35.30 |   47.50 |      141.48 |        172.92 |        188.64 |      4.70 |     36.50 |          -52.00 |         0.00 |                      | Industrials            |
| MAN      |   44.00 |   35.30 |   52.60 |       39.60 |         48.40 |         52.80 |      3.30 |     75.60 |          -30.00 |         1.00 |                      | Industrials            |