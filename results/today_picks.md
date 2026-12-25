# Daily picks — 2026-12-24

Goal: **+20% (or +10%) before a -10% loss**, daily chart, buy near the close, exit after 63 trading days at the latest.
Model trained on 536,115 past snapshots of 1484 stocks. Probabilities are in %.

**Probabilities are calibrated out-of-sample** (model trained before 2023, checked on 2023-today). On those held-out years: all stocks hit +20% before -10% 24% of the time; the model's top 10% 35% (avg +1.4% net per trade; break-even ~33%). +10% before -10%: 50% vs 49% (break-even ~50%).

Columns: p_b20 / p_b10 = chance (%) of +20% / +10% before -10%. `setups_last_3_days` = setups that fired recently (e.g. ep_gap10 = episodic pivot, falling_wedge, desc_triangle). Not financial advice; paper trade first.

## Leaders (your style): RS in the top 30%, within 25% of the 52-week high, above the 50-day

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days               | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------------------|:-----------------------|
| P        |  140.69 |   35.80 |   52.00 |      126.62 |        154.76 |        168.83 |      4.90 |     99.10 |          -10.70 |         3.00 | donchian_20                      | Information Technology |
| FTNT     |  202.14 |   34.80 |   52.00 |      181.93 |        222.35 |        242.57 |      5.20 |     98.70 |           -1.20 |         1.00 | donchian_55, high52              | Information Technology |
| NTAP     |  206.18 |   34.80 |   50.60 |      185.56 |        226.80 |        247.42 |      4.50 |     95.80 |          -14.40 |         4.00 |                                  | Information Technology |
| TENB     |   56.62 |   34.80 |   52.40 |       50.96 |         62.28 |         67.94 |      5.80 |     99.80 |           -3.60 |         3.00 |                                  | Information Technology |
| PI       |  202.38 |   34.80 |   52.00 |      182.14 |        222.62 |        242.86 |      5.20 |     89.80 |           -7.00 |         1.00 |                                  | Information Technology |
| ATEN     |   46.05 |   34.80 |   52.40 |       41.44 |         50.65 |         55.26 |      5.80 |     99.70 |           -3.30 |         2.00 | donchian_20, donchian_55, high52 | Information Technology |
| ANET     |  234.54 |   34.80 |   52.00 |      211.09 |        257.99 |        281.45 |      4.60 |     96.50 |           -0.70 |         1.00 |                                  | Information Technology |
| EXTR     |   32.99 |   34.80 |   52.70 |       29.69 |         36.29 |         39.59 |      5.00 |     98.00 |           -3.80 |         2.00 |                                  | Information Technology |
| PWR      |  667.85 |   34.80 |   52.00 |      601.06 |        734.63 |        801.42 |      3.90 |     78.70 |          -15.30 |         0.00 |                                  | Industrials            |
| OKTA     |  230.47 |   34.80 |   52.00 |      207.42 |        253.52 |        276.56 |      6.50 |     99.50 |           -5.90 |         4.00 |                                  | Information Technology |
| CRWD     |  259.64 |   34.80 |   52.00 |      233.68 |        285.60 |        311.57 |      5.40 |     97.70 |           -9.50 |         4.00 | wf_scan_pullback                 | Information Technology |
| CVLT     |  184.79 |   34.80 |   49.30 |      166.31 |        203.27 |        221.75 |      4.10 |     94.20 |           -0.70 |         4.00 |                                  | Information Technology |
| PANW     |  500.95 |   34.80 |   50.60 |      450.86 |        551.05 |        601.14 |      5.10 |     99.60 |           -1.20 |         5.00 |                                  | Information Technology |
| SNX      |  241.83 |   34.80 |   52.70 |      217.65 |        266.01 |        290.20 |      3.40 |     71.30 |          -18.90 |         0.00 |                                  | Information Technology |
| ATI      |  224.32 |   33.90 |   52.70 |      201.89 |        246.75 |        269.18 |      3.30 |     96.20 |           -7.90 |         1.00 |                                  | Industrials            |
| GNRC     |  239.55 |   33.90 |   52.00 |      215.60 |        263.51 |        287.46 |      4.20 |     87.00 |          -19.20 |         1.00 |                                  | Industrials            |
| LSCC     |  185.40 |   33.90 |   52.00 |      166.86 |        203.94 |        222.48 |      7.10 |     99.30 |           -2.80 |         1.00 |                                  | Information Technology |
| PTEN     |   11.02 |   33.90 |   52.40 |        9.92 |         12.12 |         13.22 |      4.20 |     94.30 |          -16.90 |         0.00 |                                  | Energy                 |
| HURN     |  180.03 |   33.90 |   52.40 |      162.03 |        198.03 |        216.04 |      2.90 |     92.30 |          -11.50 |         1.00 |                                  | Industrials            |
| PLTR     |  208.16 |   33.90 |   52.40 |      187.34 |        228.98 |        249.79 |      4.00 |     93.10 |           -2.20 |         1.00 |                                  | Information Technology |
| HPQ      |   32.94 |   33.90 |   49.30 |       29.65 |         36.23 |         39.53 |      4.50 |     93.40 |           -8.20 |         4.00 |                                  | Information Technology |
| FFIV     |  450.10 |   33.90 |   52.70 |      405.09 |        495.11 |        540.12 |      5.30 |     90.00 |           -6.90 |         1.00 |                                  | Information Technology |
| AZTA     |   50.76 |   33.90 |   52.40 |       45.68 |         55.84 |         60.91 |      4.30 |     98.90 |           -2.30 |         2.00 |                                  | Health Care            |
| NE       |   41.84 |   33.90 |   52.40 |       37.66 |         46.02 |         50.21 |      3.20 |     83.40 |          -21.20 |         0.00 |                                  | Energy                 |
| CDW      |  188.06 |   33.90 |   53.00 |      169.25 |        206.87 |        225.67 |      3.80 |     96.00 |           -1.70 |         1.00 |                                  | Information Technology |
| SEI      |   71.05 |   33.90 |   52.00 |       63.95 |         78.16 |         85.26 |      5.90 |     78.00 |          -17.30 |         0.00 |                                  | Energy                 |
| GEN      |   32.82 |   33.90 |   52.00 |       29.54 |         36.10 |         39.38 |      3.20 |     95.60 |           -0.80 |         2.00 |                                  | Information Technology |
| TLN      |  439.32 |   33.90 |   52.00 |      395.39 |        483.25 |        527.18 |      3.60 |     88.30 |           -2.30 |         2.00 |                                  | Utilities              |
| BAH      |  107.17 |   33.90 |   50.70 |       96.45 |        117.89 |        128.60 |      3.50 |     97.80 |           -4.80 |         2.00 |                                  | Industrials            |
| DOCU     |   80.84 |   33.90 |   52.00 |       72.76 |         88.92 |         97.01 |      4.10 |     95.00 |          -13.40 |         3.00 |                                  | Information Technology |

## All stocks (the model's overall favourites; often beaten-down, volatile names)

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| UCTT     |   36.01 |   35.80 |   48.20 |       32.41 |         39.61 |         43.21 |      5.70 |      4.90 |          -75.00 |         0.00 |                      | Information Technology |
| KLIC     |   56.21 |   35.80 |   53.00 |       50.59 |         61.83 |         67.45 |      4.10 |      8.60 |          -58.40 |         0.00 |                      | Information Technology |
| PRIM     |   75.56 |   35.80 |   49.20 |       68.00 |         83.12 |         90.67 |      5.30 |     16.00 |          -63.20 |         0.00 |                      | Industrials            |
| FORM     |   73.40 |   35.80 |   53.00 |       66.06 |         80.74 |         88.08 |      5.40 |      9.80 |          -54.20 |         0.00 |                      | Information Technology |
| MKSI     |  189.89 |   35.80 |   49.20 |      170.90 |        208.88 |        227.87 |      4.20 |     10.80 |          -57.50 |         0.00 |                      | Information Technology |
| ONTO     |  168.72 |   35.80 |   49.20 |      151.85 |        185.59 |        202.46 |      5.00 |      5.50 |          -56.30 |         0.00 |                      | Information Technology |
| P        |  140.69 |   35.80 |   52.00 |      126.62 |        154.76 |        168.83 |      4.90 |     99.10 |          -10.70 |         3.00 | donchian_20          | Information Technology |
| ACMR     |   36.59 |   35.80 |   53.00 |       32.93 |         40.25 |         43.91 |      5.20 |      1.70 |          -71.20 |         0.00 |                      | Information Technology |
| AMAT     |  297.52 |   35.80 |   53.00 |      267.77 |        327.27 |        357.02 |      4.60 |      6.90 |          -59.70 |         0.00 |                      | Information Technology |
| KRMN     |   37.99 |   35.80 |   50.70 |       34.19 |         41.79 |         45.59 |      6.60 |     13.50 |          -67.90 |         0.00 |                      | Industrials            |
| AVAV     |  135.39 |   35.80 |   49.20 |      121.85 |        148.93 |        162.47 |      6.20 |     12.50 |          -66.80 |         0.00 |                      | Industrials            |
| TTMI     |   68.74 |   35.80 |   53.00 |       61.87 |         75.61 |         82.49 |      5.80 |      2.40 |          -69.30 |         0.00 |                      | Information Technology |
| ACLS     |   96.24 |   35.80 |   49.20 |       86.62 |        105.86 |        115.49 |      5.10 |     14.50 |          -50.30 |         0.00 |                      | Information Technology |
| COHU     |   38.79 |   35.80 |   50.70 |       34.91 |         42.67 |         46.55 |      5.20 |     27.70 |          -48.80 |         0.00 |                      | Information Technology |
| ICHR     |   28.33 |   35.80 |   52.70 |       25.50 |         31.16 |         34.00 |      6.20 |      8.10 |          -75.10 |         0.00 |                      | Information Technology |
| VICR     |  130.57 |   35.80 |   49.20 |      117.51 |        143.63 |        156.68 |      6.00 |      3.80 |          -65.90 |         0.00 |                      | Industrials            |
| LRCX     |  179.05 |   35.80 |   52.00 |      161.15 |        196.96 |        214.86 |      4.70 |      4.40 |          -59.10 |         0.00 |                      | Information Technology |
| PDFS     |   34.20 |   35.80 |   52.00 |       30.78 |         37.62 |         41.04 |      5.10 |     11.30 |          -52.30 |         0.00 |                      | Information Technology |
| SNDK     |   87.46 |   35.80 |   52.70 |       78.71 |         96.21 |        104.95 |      7.90 |     69.90 |          -70.30 |         0.00 |                      | Information Technology |
| FN       |  348.47 |   35.80 |   52.40 |      313.62 |        383.32 |        418.16 |      6.30 |      8.50 |          -53.50 |         0.00 |                      | Information Technology |
| MTZ      |  190.04 |   35.80 |   53.00 |      171.04 |        209.04 |        228.05 |      5.20 |      8.80 |          -56.90 |         0.00 |                      | Industrials            |
| INTC     |   57.07 |   35.80 |   48.20 |       51.36 |         62.78 |         68.48 |      5.10 |     10.80 |          -59.90 |         0.00 |                      | Information Technology |
| BE       |  212.42 |   35.80 |   52.00 |      191.18 |        233.66 |        254.90 |      6.90 |     88.00 |          -39.50 |         0.00 |                      | Industrials            |
| WDC      |  359.77 |   35.80 |   52.40 |      323.79 |        395.75 |        431.72 |      5.50 |     68.50 |          -55.00 |         0.00 |                      | Information Technology |
| GLW      |  107.11 |   35.80 |   52.00 |       96.40 |        117.82 |        128.53 |      4.10 |     10.20 |          -60.40 |         0.00 |                      | Information Technology |
| VSH      |   25.78 |   35.80 |   53.00 |       23.20 |         28.36 |         30.94 |      4.70 |     41.70 |          -62.60 |         0.00 |                      | Information Technology |
| MRVL     |  160.61 |   35.80 |   52.70 |      144.55 |        176.67 |        192.73 |      5.70 |     40.60 |          -51.30 |         0.00 |                      | Information Technology |
| TER      |  220.35 |   35.80 |   52.00 |      198.32 |        242.39 |        264.42 |      5.50 |      5.60 |          -54.80 |         0.00 |                      | Information Technology |
| BHE      |   59.83 |   35.80 |   48.20 |       53.85 |         65.81 |         71.80 |      3.20 |     25.90 |          -40.30 |         0.00 |                      | Information Technology |
| FIX      | 1191.33 |   35.80 |   48.20 |     1072.20 |       1310.46 |       1429.60 |      3.40 |     18.40 |          -42.50 |         0.00 |                      | Industrials            |