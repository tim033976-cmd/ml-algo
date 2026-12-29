# Daily picks — 2026-12-28

Goal: **+20% (or +10%) before a -10% loss**, daily chart, buy near the close, exit after 63 trading days at the latest.
Model trained on 535,502 past snapshots of 1483 stocks. Probabilities are in %.

**Probabilities are calibrated out-of-sample** (model trained before 2023, checked on 2023-today). On those held-out years: all stocks hit +20% before -10% 24% of the time; the model's top 10% 35% (avg +1.4% net per trade; break-even ~33%). +10% before -10%: 50% vs 51% (break-even ~50%).

Columns: p_b20 / p_b10 = chance (%) of +20% / +10% before -10%. `setups_last_3_days` = setups that fired recently (e.g. ep_gap10 = episodic pivot, falling_wedge, desc_triangle). Not financial advice; paper trade first.

## Leaders (your style): RS in the top 30%, within 25% of the 52-week high, above the 50-day

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days                             | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:-----------------------------------------------|:-----------------------|
| P        |  137.76 |   35.80 |   52.00 |      123.98 |        151.54 |        165.31 |      4.80 |     98.80 |          -12.60 |         3.00 | donchian_20                                    | Information Technology |
| LSCC     |  180.11 |   35.80 |   51.40 |      162.10 |        198.12 |        216.13 |      7.00 |     99.10 |           -5.60 |         1.00 |                                                | Information Technology |
| FFIV     |  448.74 |   35.80 |   52.00 |      403.87 |        493.61 |        538.49 |      5.30 |     88.80 |           -7.20 |         1.00 |                                                | Information Technology |
| PRG      |   46.21 |   35.80 |   52.20 |       41.59 |         50.83 |         55.45 |      3.40 |     94.30 |           -2.50 |         2.00 |                                                | Financials             |
| PI       |  201.83 |   35.80 |   50.60 |      181.65 |        222.01 |        242.20 |      5.10 |     88.50 |           -7.20 |         1.00 |                                                | Information Technology |
| TENB     |   57.96 |   35.80 |   52.20 |       52.16 |         63.76 |         69.55 |      5.80 |     99.80 |           -1.30 |         3.00 |                                                | Information Technology |
| PANW     |  500.11 |   35.80 |   51.40 |      450.10 |        550.12 |        600.13 |      4.80 |     99.50 |           -1.30 |         5.00 |                                                | Information Technology |
| GKOS     |  278.36 |   35.80 |   50.10 |      250.52 |        306.20 |        334.03 |      3.70 |     99.90 |           -1.10 |         4.00 | donchian_20, donchian_55, high52, wf_scan_base | Health Care            |
| CRWD     |  259.28 |   35.80 |   52.20 |      233.35 |        285.21 |        311.14 |      5.20 |     97.40 |           -9.70 |         4.00 | wf_scan_pullback                               | Information Technology |
| AZTA     |   50.07 |   35.80 |   51.40 |       45.06 |         55.08 |         60.08 |      4.10 |     98.70 |           -3.70 |         2.00 |                                                | Health Care            |
| CDW      |  188.68 |   35.80 |   52.20 |      169.81 |        207.55 |        226.42 |      3.80 |     96.20 |           -1.40 |         1.00 |                                                | Information Technology |
| ENOV     |   28.88 |   35.80 |   52.00 |       25.99 |         31.77 |         34.66 |      4.50 |     94.60 |           -8.80 |         0.00 |                                                | Health Care            |
| ENTG     |  147.53 |   35.80 |   51.10 |      132.78 |        162.28 |        177.04 |      5.70 |     79.20 |          -21.00 |         0.00 |                                                | Information Technology |
| ANF      |  193.04 |   35.80 |   51.40 |      173.74 |        212.34 |        231.65 |      4.30 |     99.10 |           -2.30 |         4.00 | qull_breakout                                  | Consumer Discretionary |
| ATEN     |   46.30 |   35.10 |   51.10 |       41.67 |         50.93 |         55.56 |      5.70 |     99.70 |           -2.80 |         2.00 | donchian_20, donchian_55, high52               | Information Technology |
| FTNT     |  202.79 |   35.10 |   52.20 |      182.51 |        223.07 |        243.35 |      5.10 |     98.70 |           -0.80 |         1.00 | donchian_55, high52                            | Information Technology |
| EXTR     |   33.26 |   35.10 |   50.60 |       29.93 |         36.59 |         39.91 |      4.80 |     98.30 |           -3.00 |         2.00 |                                                | Information Technology |
| ANET     |  234.69 |   35.10 |   52.00 |      211.22 |        258.16 |        281.63 |      4.40 |     96.50 |           -0.70 |         1.00 |                                                | Information Technology |
| OKTA     |  230.97 |   35.10 |   51.40 |      207.87 |        254.07 |        277.16 |      6.40 |     99.60 |           -5.70 |         4.00 |                                                | Information Technology |
| XNCR     |   35.86 |   35.00 |   48.40 |       32.27 |         39.45 |         43.03 |      5.30 |     99.90 |          -17.20 |         3.00 |                                                | Health Care            |
| QLYS     |  242.76 |   35.00 |   52.20 |      218.48 |        267.04 |        291.31 |      6.00 |     99.00 |           -5.20 |         5.00 |                                                | Information Technology |
| CVLT     |  187.38 |   35.00 |   51.10 |      168.64 |        206.12 |        224.86 |      4.00 |     94.00 |           -0.50 |         4.00 | donchian_20, donchian_55, high52               | Information Technology |
| SEI      |   71.64 |   35.00 |   50.10 |       64.48 |         78.80 |         85.97 |      5.80 |     78.90 |          -16.60 |         0.00 |                                                | Energy                 |
| ATI      |  223.07 |   35.00 |   50.60 |      200.76 |        245.38 |        267.68 |      3.20 |     96.20 |           -8.40 |         1.00 |                                                | Industrials            |
| MPWR     | 1444.68 |   35.00 |   51.50 |     1300.21 |       1589.15 |       1733.62 |      5.10 |     85.20 |          -15.50 |         1.00 |                                                | Information Technology |
| GNRC     |  242.21 |   35.00 |   51.40 |      217.99 |        266.43 |        290.65 |      4.00 |     87.90 |          -18.30 |         1.00 | donchian_20, donchian_55                       | Industrials            |
| RELY     |   27.06 |   35.00 |   51.50 |       24.35 |         29.77 |         32.47 |      4.60 |     96.40 |           -4.70 |         1.00 |                                                | Financials             |
| TLN      |  444.70 |   35.00 |   51.40 |      400.23 |        489.17 |        533.64 |      3.60 |     90.00 |           -1.10 |         2.00 |                                                | Utilities              |
| TRUP     |   39.71 |   35.00 |   52.20 |       35.74 |         43.68 |         47.65 |      3.30 |     97.30 |           -3.10 |         2.00 |                                                | Financials             |
| CLF      |   13.70 |   35.00 |   52.00 |       12.33 |         15.07 |         16.44 |      5.30 |     86.00 |          -10.70 |         1.00 |                                                | Materials              |

## All stocks (the model's overall favourites; often beaten-down, volatile names)

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| ACMR     |   37.20 |   35.80 |   51.50 |       33.48 |         40.92 |         44.64 |      5.10 |      1.60 |          -70.80 |         0.00 |                      | Information Technology |
| KLIC     |   56.79 |   35.80 |   52.00 |       51.11 |         62.47 |         68.15 |      4.00 |      8.30 |          -57.90 |         0.00 |                      | Information Technology |
| IESC     |  175.27 |   35.80 |   51.40 |      157.74 |        192.80 |        210.32 |      4.10 |      2.60 |          -57.10 |         0.00 |                      | Industrials            |
| KALU     |  106.44 |   35.80 |   52.20 |       95.80 |        117.08 |        127.73 |      3.10 |      7.10 |          -46.40 |         0.00 |                      | Materials              |
| SMCI     |   26.73 |   35.80 |   52.00 |       24.06 |         29.40 |         32.08 |      5.50 |     11.90 |          -48.00 |         0.00 | donchian_20          | Information Technology |
| STRL     |  290.32 |   35.80 |   51.50 |      261.29 |        319.35 |        348.38 |      5.60 |      2.30 |          -71.10 |         0.00 |                      | Industrials            |
| ENPH     |   22.45 |   35.80 |   52.00 |       20.21 |         24.70 |         26.94 |      4.90 |      2.90 |          -69.60 |         0.00 |                      | Information Technology |
| MKSI     |  190.71 |   35.80 |   51.40 |      171.64 |        209.78 |        228.85 |      4.20 |     10.20 |          -57.30 |         0.00 |                      | Information Technology |
| VECO     |   36.86 |   35.80 |   52.20 |       33.17 |         40.55 |         44.23 |      4.80 |     15.70 |          -57.50 |         0.00 |                      | Information Technology |
| SNDK     |   87.70 |   35.80 |   52.00 |       78.93 |         96.47 |        105.24 |      7.70 |     68.40 |          -70.20 |         0.00 |                      | Information Technology |
| IPGP     |   65.63 |   35.80 |   50.60 |       59.07 |         72.19 |         78.76 |      3.70 |     10.00 |          -57.90 |         0.00 |                      | Information Technology |
| ACLS     |   96.85 |   35.80 |   52.20 |       87.16 |        106.53 |        116.22 |      5.00 |     14.80 |          -50.00 |         0.00 |                      | Information Technology |
| WING     |  162.68 |   35.80 |   51.90 |      146.41 |        178.95 |        195.22 |      5.50 |     72.60 |          -45.80 |         0.00 |                      | Consumer Discretionary |
| PDFS     |   34.61 |   35.80 |   51.10 |       31.15 |         38.07 |         41.53 |      4.90 |     11.40 |          -51.70 |         0.00 |                      | Information Technology |
| SMTC     |  109.57 |   35.80 |   51.10 |       98.61 |        120.53 |        131.48 |      5.70 |     25.80 |          -45.80 |         0.00 |                      | Information Technology |
| RUN      |    8.32 |   35.80 |   51.40 |        7.49 |          9.15 |          9.98 |      5.60 |      7.70 |          -62.10 |         0.00 |                      | Industrials            |
| AEIS     |  220.10 |   35.80 |   52.20 |      198.09 |        242.11 |        264.12 |      3.90 |     12.80 |          -44.60 |         0.00 |                      | Information Technology |
| P        |  137.76 |   35.80 |   52.00 |      123.98 |        151.54 |        165.31 |      4.80 |     98.80 |          -12.60 |         3.00 | donchian_20          | Information Technology |
| ADEA     |   17.70 |   35.80 |   51.10 |       15.93 |         19.47 |         21.24 |      4.00 |      8.60 |          -48.10 |         0.00 |                      | Information Technology |
| VRT      |  187.58 |   35.80 |   50.10 |      168.82 |        206.34 |        225.10 |      4.40 |     14.80 |          -50.60 |         0.00 |                      | Industrials            |
| MTRN     |  209.00 |   35.80 |   51.40 |      188.10 |        229.90 |        250.80 |      4.30 |     50.80 |          -35.60 |         0.00 |                      | Materials              |
| DY       |  176.66 |   35.80 |   50.60 |      158.99 |        194.33 |        211.99 |      4.10 |      1.30 |          -68.80 |         0.00 |                      | Industrials            |
| POWL     |  166.14 |   35.80 |   52.20 |      149.53 |        182.75 |        199.37 |      4.90 |     40.50 |          -49.30 |         0.00 |                      | Industrials            |
| FICO     |  640.40 |   35.80 |   52.20 |      576.36 |        704.44 |        768.48 |      3.90 |      1.70 |          -64.00 |         0.00 |                      | Information Technology |
| KTOS     |   32.87 |   35.80 |   51.40 |       29.58 |         36.16 |         39.44 |      4.20 |      2.80 |          -75.50 |         0.00 |                      | Industrials            |
| AXON     |  432.00 |   35.80 |   51.50 |      388.80 |        475.20 |        518.40 |      4.90 |     23.10 |          -35.00 |         0.00 |                      | Industrials            |
| PENG     |   39.13 |   35.80 |   49.20 |       35.22 |         43.04 |         46.96 |      6.00 |     52.80 |          -56.50 |         0.00 |                      | Information Technology |
| FLEX     |   85.35 |   35.80 |   51.50 |       76.81 |         93.88 |        102.42 |      4.90 |     20.30 |          -48.80 |         0.00 |                      | Information Technology |
| CENX     |   27.69 |   35.80 |   50.10 |       24.92 |         30.46 |         33.23 |      4.00 |      4.50 |          -60.70 |         0.00 |                      | Materials              |
| ALGM     |   33.37 |   35.80 |   51.50 |       30.03 |         36.71 |         40.04 |      5.30 |     23.50 |          -53.50 |         0.00 |                      | Information Technology |