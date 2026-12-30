# Daily picks — 2026-12-29

Goal: **+20% (or +10%) before a -10% loss**, daily chart, buy near the close, exit after 63 trading days at the latest.
Model trained on 535,560 past snapshots of 1484 stocks. Probabilities are in %.

**Probabilities are calibrated out-of-sample** (model trained before 2023, checked on 2023-today). On those held-out years: all stocks hit +20% before -10% 24% of the time; the model's top 10% 36% (avg +1.5% net per trade; break-even ~33%). +10% before -10%: 50% vs 48% (break-even ~50%).

Columns: p_b20 / p_b10 = chance (%) of +20% / +10% before -10%. `setups_last_3_days` = setups that fired recently (e.g. ep_gap10 = episodic pivot, falling_wedge, desc_triangle). Not financial advice; paper trade first.

## Leaders (your style): RS in the top 30%, within 25% of the 52-week high, above the 50-day

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days               | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------------------|:-----------------------|
| CRWD     |  263.13 |   36.10 |   46.50 |      236.82 |        289.44 |        315.76 |      5.00 |     97.10 |           -8.30 |         4.00 |                                  | Information Technology |
| NTAP     |  201.59 |   36.10 |   49.40 |      181.43 |        221.75 |        241.91 |      4.30 |     93.50 |          -16.30 |         4.00 |                                  | Information Technology |
| FTNT     |  208.01 |   36.10 |   49.40 |      187.21 |        228.81 |        249.61 |      5.00 |     99.00 |           -0.80 |         1.00 |                                  | Information Technology |
| P        |  135.64 |   36.10 |   49.40 |      122.08 |        149.20 |        162.77 |      4.70 |     97.70 |          -13.90 |         3.00 |                                  | Information Technology |
| CVLT     |  188.42 |   36.10 |   49.40 |      169.58 |        207.26 |        226.10 |      4.00 |     94.20 |           -0.40 |         4.00 | donchian_20, donchian_55, high52 | Information Technology |
| ANET     |  232.72 |   36.10 |   49.40 |      209.45 |        255.99 |        279.26 |      4.40 |     95.90 |           -2.00 |         1.00 |                                  | Information Technology |
| PLTR     |  208.53 |   36.10 |   49.40 |      187.68 |        229.38 |        250.24 |      3.80 |     92.50 |           -2.10 |         1.00 |                                  | Information Technology |
| PRG      |   46.87 |   36.10 |   49.40 |       42.18 |         51.56 |         56.24 |      3.30 |     94.90 |           -1.10 |         2.00 |                                  | Financials             |
| PWR      |  669.21 |   36.10 |   46.50 |      602.29 |        736.13 |        803.05 |      3.70 |     76.80 |          -15.10 |         0.00 |                                  | Industrials            |
| CDW      |  188.50 |   36.10 |   49.40 |      169.65 |        207.35 |        226.20 |      3.50 |     96.10 |           -1.50 |         1.00 |                                  | Information Technology |
| OKTA     |  242.50 |   36.10 |   49.40 |      218.25 |        266.75 |        291.00 |      6.30 |     99.50 |           -1.00 |         4.00 |                                  | Information Technology |
| PI       |  199.99 |   36.10 |   46.50 |      179.99 |        219.99 |        239.99 |      5.00 |     85.00 |           -8.10 |         1.00 |                                  | Information Technology |
| LSCC     |  180.67 |   36.10 |   49.40 |      162.60 |        198.74 |        216.80 |      6.70 |     98.90 |           -5.30 |         1.00 |                                  | Information Technology |
| EXTR     |   34.62 |   36.10 |   49.40 |       31.16 |         38.08 |         41.54 |      4.90 |     98.60 |           -0.30 |         2.00 | qull_breakout, qull_breakout_60  | Information Technology |
| TXN      |  292.01 |   36.10 |   49.40 |      262.81 |        321.21 |        350.41 |      3.30 |     85.20 |          -11.70 |         0.00 |                                  | Information Technology |
| DOCU     |   80.95 |   36.10 |   46.50 |       72.85 |         89.04 |         97.14 |      3.90 |     94.90 |          -13.30 |         3.00 |                                  | Information Technology |
| MPWR     | 1426.06 |   36.10 |   49.40 |     1283.45 |       1568.67 |       1711.27 |      4.90 |     80.30 |          -16.60 |         1.00 |                                  | Information Technology |
| TENB     |   59.51 |   36.10 |   49.40 |       53.56 |         65.46 |         71.41 |      5.70 |     99.70 |           -0.80 |         4.00 | qull_breakout, qull_breakout_60  | Information Technology |
| TGTX     |   64.67 |   36.10 |   53.10 |       58.20 |         71.14 |         77.60 |      3.70 |     96.80 |           -9.80 |         3.00 |                                  | Health Care            |
| XNCR     |   35.40 |   36.10 |   53.10 |       31.86 |         38.94 |         42.48 |      5.30 |     99.90 |          -18.20 |         3.00 |                                  | Health Care            |
| NSIT     |  177.03 |   36.10 |   51.30 |      159.33 |        194.73 |        212.44 |      5.10 |     97.80 |           -2.80 |         3.00 |                                  | Industrials            |
| ACHC     |   36.91 |   36.10 |   52.50 |       33.22 |         40.60 |         44.29 |      4.40 |     99.10 |           -7.00 |         4.00 |                                  | Health Care            |
| YOU      |   59.76 |   36.10 |   51.30 |       53.78 |         65.74 |         71.71 |      6.20 |     96.40 |          -12.90 |         2.00 |                                  | Information Technology |
| PTEN     |   11.22 |   35.80 |   51.30 |       10.10 |         12.34 |         13.46 |      4.10 |     96.00 |          -15.40 |         0.00 |                                  | Energy                 |
| HPQ      |   32.68 |   35.80 |   49.40 |       29.41 |         35.95 |         39.22 |      4.00 |     93.20 |           -8.90 |         4.00 | donchian_20                      | Information Technology |
| INSW     |  118.14 |   35.80 |   52.60 |      106.33 |        129.95 |        141.77 |      3.70 |     99.60 |           -1.90 |        12.00 |                                  | Energy                 |
| NE       |   42.52 |   35.80 |   49.40 |       38.27 |         46.77 |         51.02 |      3.20 |     87.20 |          -19.90 |         0.00 |                                  | Energy                 |
| SNX      |  243.59 |   35.80 |   46.50 |      219.23 |        267.95 |        292.31 |      3.40 |     72.10 |          -18.30 |         0.00 |                                  | Information Technology |
| GNRC     |  239.06 |   35.80 |   49.40 |      215.15 |        262.97 |        286.87 |      4.00 |     83.70 |          -19.40 |         1.00 | donchian_20, donchian_55         | Industrials            |
| SEI      |   73.05 |   35.80 |   51.30 |       65.75 |         80.36 |         87.66 |      5.80 |     81.80 |          -14.90 |         0.00 |                                  | Energy                 |

## All stocks (the model's overall favourites; often beaten-down, volatile names)

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| INTC     |   57.50 |   36.10 |   46.50 |       51.75 |         63.25 |         69.00 |      4.90 |     12.40 |          -59.60 |         0.00 |                      | Information Technology |
| FORM     |   71.81 |   36.10 |   46.50 |       64.63 |         78.99 |         86.17 |      4.90 |      6.50 |          -55.20 |         0.00 |                      | Information Technology |
| TWLO     |  175.47 |   36.10 |   46.50 |      157.92 |        193.02 |        210.56 |      4.20 |     22.20 |          -43.10 |         0.00 |                      | Information Technology |
| IPGP     |   63.92 |   36.10 |   46.50 |       57.53 |         70.31 |         76.70 |      3.80 |      8.00 |          -59.00 |         0.00 |                      | Information Technology |
| MXL      |   45.10 |   36.10 |   46.50 |       40.59 |         49.61 |         54.12 |      6.60 |     59.40 |          -64.80 |         0.00 |                      | Information Technology |
| DOCN     |   80.68 |   36.10 |   46.50 |       72.61 |         88.75 |         96.82 |      5.60 |     24.00 |          -57.00 |         0.00 |                      | Information Technology |
| FICO     |  629.72 |   36.10 |   46.50 |      566.75 |        692.69 |        755.66 |      3.90 |      4.60 |          -64.60 |         0.00 |                      | Information Technology |
| TER      |  220.31 |   36.10 |   46.50 |      198.28 |        242.34 |        264.37 |      5.30 |      5.20 |          -54.80 |         0.00 |                      | Information Technology |
| UCTT     |   35.41 |   36.10 |   46.50 |       31.87 |         38.95 |         42.49 |      5.40 |      4.00 |          -75.40 |         0.00 |                      | Information Technology |
| MRVL     |  159.62 |   36.10 |   46.50 |      143.66 |        175.58 |        191.54 |      5.40 |     37.50 |          -51.60 |         0.00 |                      | Information Technology |
| COHU     |   38.25 |   36.10 |   46.50 |       34.43 |         42.08 |         45.90 |      5.00 |     23.00 |          -49.50 |         0.00 |                      | Information Technology |
| AMAT     |  298.04 |   36.10 |   46.50 |      268.24 |        327.84 |        357.65 |      4.40 |      5.80 |          -59.60 |         0.00 |                      | Information Technology |
| ACMR     |   36.13 |   36.10 |   46.50 |       32.52 |         39.74 |         43.36 |      5.10 |      1.40 |          -71.60 |         0.00 |                      | Information Technology |
| VICR     |  125.81 |   36.10 |   46.50 |      113.23 |        138.39 |        150.97 |      5.70 |      2.60 |          -67.10 |         0.00 |                      | Industrials            |
| ICHR     |   27.29 |   36.10 |   46.50 |       24.56 |         30.02 |         32.75 |      6.00 |      5.00 |          -76.00 |         0.00 |                      | Information Technology |
| IESC     |  172.72 |   36.10 |   46.50 |      155.45 |        189.99 |        207.26 |      4.00 |      2.30 |          -57.70 |         0.00 |                      | Industrials            |
| MKSI     |  188.70 |   36.10 |   46.50 |      169.83 |        207.57 |        226.44 |      4.00 |      9.30 |          -57.70 |         0.00 |                      | Information Technology |
| VECO     |   36.29 |   36.10 |   46.50 |       32.66 |         39.92 |         43.55 |      4.70 |     12.30 |          -58.10 |         0.00 |                      | Information Technology |
| KLIC     |   55.47 |   36.10 |   46.50 |       49.92 |         61.02 |         66.56 |      3.90 |      7.00 |          -58.90 |         0.00 |                      | Information Technology |
| ONTO     |  167.19 |   36.10 |   46.50 |      150.47 |        183.91 |        200.63 |      5.00 |      4.20 |          -56.70 |         0.00 |                      | Information Technology |
| PBF      |   64.79 |   36.10 |   51.30 |       58.31 |         71.27 |         77.75 |      4.20 |     98.20 |          -29.60 |         1.00 |                      | Energy                 |
| GLW      |  105.91 |   36.10 |   46.50 |       95.32 |        116.50 |        127.09 |      3.90 |      8.60 |          -60.90 |         0.00 |                      | Information Technology |
| LRCX     |  181.22 |   36.10 |   46.50 |      163.10 |        199.34 |        217.46 |      4.60 |      3.80 |          -58.60 |         0.00 |                      | Information Technology |
| KLAC     |  139.43 |   36.10 |   46.50 |      125.49 |        153.37 |        167.32 |      4.50 |      8.80 |          -54.50 |         0.00 |                      | Information Technology |
| SMTC     |  107.05 |   36.10 |   46.50 |       96.35 |        117.76 |        128.46 |      5.60 |     19.50 |          -47.00 |         0.00 |                      | Information Technology |
| AMKR     |   30.24 |   36.10 |   46.50 |       27.22 |         33.26 |         36.29 |      4.50 |      1.60 |          -68.60 |         0.00 |                      | Information Technology |
| DY       |  176.29 |   36.10 |   46.50 |      158.66 |        193.92 |        211.55 |      3.70 |      1.20 |          -68.90 |         0.00 |                      | Industrials            |
| TTMI     |   67.16 |   36.10 |   46.50 |       60.44 |         73.88 |         80.59 |      5.60 |      2.20 |          -70.00 |         0.00 |                      | Information Technology |
| BHE      |   59.40 |   36.10 |   46.50 |       53.46 |         65.34 |         71.28 |      3.10 |     21.50 |          -40.70 |         0.00 |                      | Information Technology |
| HOOD     |   72.07 |   36.10 |   46.50 |       64.86 |         79.28 |         86.48 |      4.80 |      3.40 |          -43.10 |         0.00 | donchian_20          | Financials             |