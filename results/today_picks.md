# Daily picks — 2026-12-31

Goal: **+20% (or +10%) before a -10% loss**, daily chart, buy near the close, exit after 63 trading days at the latest.
Model trained on 536,558 past snapshots of 1484 stocks. Probabilities are in %.

**Probabilities are calibrated out-of-sample** (model trained before 2023, checked on 2023-today). On those held-out years: all stocks hit +20% before -10% 24% of the time; the model's top 10% 37% (avg +1.6% net per trade; break-even ~33%). +10% before -10%: 50% vs 46% (break-even ~50%).

Columns: p_b20 / p_b10 = chance (%) of +20% / +10% before -10%. `setups_last_3_days` = setups that fired recently (e.g. ep_gap10 = episodic pivot, falling_wedge, desc_triangle). Not financial advice; paper trade first.

## Leaders (your style): RS in the top 30%, within 25% of the 52-week high, above the 50-day

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days                                                                  | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:------------------------------------------------------------------------------------|:-----------------------|
| CRWD     |  269.57 |   37.30 |   52.00 |      242.61 |        296.53 |        323.48 |      4.90 |     97.80 |           -6.10 |         4.00 | qull_breakout                                                                       | Information Technology |
| PI       |  191.54 |   37.30 |   53.60 |      172.39 |        210.69 |        229.85 |      4.30 |     81.30 |          -11.90 |         1.00 |                                                                                     | Information Technology |
| MPWR     | 1383.47 |   37.30 |   54.10 |     1245.12 |       1521.82 |       1660.16 |      4.70 |     84.80 |          -18.90 |         1.00 |                                                                                     | Information Technology |
| P        |  136.02 |   37.30 |   50.80 |      122.42 |        149.62 |        163.22 |      4.70 |     98.50 |          -13.70 |         3.00 |                                                                                     | Information Technology |
| ACHC     |   35.22 |   37.30 |   51.50 |       31.70 |         38.74 |         42.26 |      4.40 |     98.50 |          -11.30 |         4.00 |                                                                                     | Health Care            |
| FTNT     |  213.67 |   37.30 |   51.50 |      192.30 |        235.04 |        256.40 |      5.00 |     99.30 |           -2.40 |         1.00 |                                                                                     | Information Technology |
| NSIT     |  172.43 |   37.30 |   54.30 |      155.19 |        189.67 |        206.92 |      4.70 |     98.00 |           -5.30 |         3.00 |                                                                                     | Industrials            |
| ANET     |  228.02 |   37.30 |   50.80 |      205.22 |        250.82 |        273.62 |      4.20 |     96.40 |           -4.30 |         1.00 |                                                                                     | Information Technology |
| OLLI     |   97.99 |   37.30 |   52.00 |       88.19 |        107.79 |        117.59 |      4.10 |     73.80 |          -19.00 |         2.00 |                                                                                     | Consumer Discretionary |
| GEO      |   32.32 |   36.00 |   52.40 |       29.09 |         35.55 |         38.78 |      3.50 |     95.10 |           -8.10 |         6.00 |                                                                                     | Industrials            |
| NTAP     |  202.35 |   36.00 |   54.10 |      182.12 |        222.59 |        242.82 |      3.90 |     95.00 |          -16.00 |         4.00 |                                                                                     | Information Technology |
| CHYM     |   32.75 |   36.00 |   54.30 |       29.48 |         36.03 |         39.30 |      3.60 |     94.50 |          -11.30 |         4.00 |                                                                                     | Financials             |
| ANF      |  185.14 |   36.00 |   54.10 |      166.63 |        203.65 |        222.17 |      4.10 |     98.60 |           -6.30 |         4.00 |                                                                                     | Consumer Discretionary |
| UPBD     |   30.05 |   36.00 |   54.30 |       27.04 |         33.05 |         36.06 |      5.00 |     99.60 |          -10.60 |         0.00 |                                                                                     | Consumer Discretionary |
| SNX      |  242.57 |   36.00 |   54.30 |      218.31 |        266.83 |        291.08 |      3.30 |     77.90 |          -18.70 |         0.00 |                                                                                     | Information Technology |
| ATEN     |   47.98 |   36.00 |   50.80 |       43.18 |         52.78 |         57.58 |      5.60 |     99.70 |           -4.30 |         2.00 |                                                                                     | Information Technology |
| CVLT     |  200.12 |   36.00 |   51.50 |      180.11 |        220.13 |        240.14 |      4.10 |     96.70 |           -1.50 |         4.00 |                                                                                     | Information Technology |
| SEI      |   70.34 |   36.00 |   54.30 |       63.31 |         77.37 |         84.41 |      5.30 |     82.80 |          -18.10 |         0.00 |                                                                                     | Energy                 |
| OKTA     |  248.97 |   36.00 |   52.00 |      224.07 |        273.87 |        298.76 |      5.90 |     99.70 |           -5.70 |         5.00 | donchian_20, donchian_55, high52, flag_30, qull_breakout                            | Information Technology |
| FFIV     |  466.28 |   36.00 |   52.00 |      419.65 |        512.91 |        559.54 |      5.30 |     93.30 |           -3.50 |         1.00 | qull_breakout                                                                       | Information Technology |
| GNRC     |  235.59 |   36.00 |   51.50 |      212.03 |        259.15 |        282.71 |      3.80 |     90.00 |          -20.50 |         1.00 |                                                                                     | Industrials            |
| ATI      |  215.17 |   36.00 |   54.30 |      193.65 |        236.69 |        258.20 |      3.10 |     95.30 |          -11.70 |         1.00 |                                                                                     | Industrials            |
| DUOL     |  173.78 |   36.00 |   53.60 |      156.40 |        191.16 |        208.54 |      4.80 |     84.80 |           -9.90 |         3.00 | pocket_pivot                                                                        | Consumer Discretionary |
| QLYS     |  250.96 |   36.00 |   52.00 |      225.86 |        276.06 |        301.15 |      5.80 |     98.80 |           -4.80 |         6.00 | donchian_20, donchian_55, high52, flag_30, flag_60, qull_breakout, qull_breakout_60 | Information Technology |
| VSTS     |   16.20 |   36.00 |   51.50 |       14.58 |         17.82 |         19.44 |      3.70 |     98.10 |           -6.70 |        10.00 |                                                                                     | Industrials            |
| DOCU     |   82.63 |   36.00 |   51.50 |       74.37 |         90.89 |         99.16 |      3.80 |     96.00 |          -11.50 |         3.00 | wf_scan_pullback                                                                    | Information Technology |
| PLTR     |  210.54 |   36.00 |   51.50 |      189.49 |        231.59 |        252.65 |      3.70 |     92.30 |           -2.60 |         1.00 | qull_breakout                                                                       | Information Technology |
| PANW     |  514.17 |   36.00 |   52.00 |      462.75 |        565.59 |        617.00 |      4.40 |     99.50 |           -4.00 |         5.00 |                                                                                     | Information Technology |
| AVGO     |  386.85 |   36.00 |   51.50 |      348.17 |        425.54 |        464.22 |      3.80 |     73.20 |          -21.40 |         1.00 |                                                                                     | Information Technology |
| DT       |   54.87 |   36.00 |   51.50 |       49.38 |         60.36 |         65.84 |      3.50 |     74.00 |          -17.20 |         2.00 |                                                                                     | Information Technology |

## All stocks (the model's overall favourites; often beaten-down, volatile names)

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| INTC     |   55.52 |   37.30 |   42.00 |       49.97 |         61.07 |         66.62 |      4.70 |     11.50 |          -61.00 |         0.00 |                      | Information Technology |
| MXL      |   42.98 |   37.30 |   52.60 |       38.68 |         47.28 |         51.58 |      6.40 |     61.90 |          -66.50 |         0.00 |                      | Information Technology |
| IPGP     |   61.60 |   37.30 |   51.50 |       55.44 |         67.76 |         73.92 |      3.50 |      7.90 |          -60.50 |         0.00 |                      | Information Technology |
| RSI      |   12.77 |   37.30 |   52.20 |       11.49 |         14.05 |         15.32 |      5.00 |      1.70 |          -63.00 |         0.00 |                      | Consumer Discretionary |
| ROAD     |   68.17 |   37.30 |   53.60 |       61.35 |         74.98 |         81.80 |      4.30 |      5.70 |          -54.90 |         0.00 |                      | Industrials            |
| DAVE     |  216.69 |   37.30 |   54.10 |      195.02 |        238.36 |        260.03 |      5.20 |      7.30 |          -52.70 |         0.00 |                      | Financials             |
| GLW      |  102.44 |   37.30 |   51.00 |       92.20 |        112.68 |        122.93 |      3.70 |     10.40 |          -62.10 |         0.00 |                      | Information Technology |
| MRVL     |  155.54 |   37.30 |   52.60 |      139.99 |        171.09 |        186.65 |      5.00 |     41.60 |          -52.80 |         0.00 |                      | Information Technology |
| SNDK     |   83.77 |   37.30 |   51.50 |       75.39 |         92.15 |        100.52 |      7.00 |     72.00 |          -71.50 |         0.00 |                      | Information Technology |
| COHU     |   37.12 |   37.30 |   52.20 |       33.41 |         40.83 |         44.54 |      4.70 |     23.70 |          -51.00 |         0.00 |                      | Information Technology |
| AMKR     |   29.33 |   37.30 |   52.40 |       26.40 |         32.26 |         35.20 |      4.30 |      1.80 |          -69.50 |         0.00 |                      | Information Technology |
| ON       |   65.46 |   37.30 |   52.60 |       58.91 |         72.01 |         78.55 |      4.10 |     31.10 |          -51.50 |         0.00 |                      | Information Technology |
| KLIC     |   54.13 |   37.30 |   52.40 |       48.72 |         59.54 |         64.96 |      3.90 |      7.30 |          -59.90 |         0.00 |                      | Information Technology |
| FICO     |  599.32 |   37.30 |   52.60 |      539.39 |        659.25 |        719.18 |      4.00 |      2.60 |          -65.70 |         0.00 |                      | Information Technology |
| AMAT     |  286.24 |   37.30 |   52.40 |      257.62 |        314.86 |        343.49 |      4.40 |      6.10 |          -61.20 |         0.00 |                      | Information Technology |
| SANM     |  166.32 |   37.30 |   52.20 |      149.69 |        182.95 |        199.58 |      4.40 |     21.50 |          -42.40 |         0.00 |                      | Information Technology |
| MTSI     |  226.23 |   37.30 |   52.60 |      203.61 |        248.85 |        271.48 |      5.30 |     30.10 |          -46.00 |         0.00 |                      | Information Technology |
| PDFS     |   32.62 |   37.30 |   52.20 |       29.36 |         35.88 |         39.14 |      4.90 |      8.60 |          -54.50 |         0.00 |                      | Information Technology |
| STRL     |  282.54 |   37.30 |   52.20 |      254.29 |        310.79 |        339.05 |      4.90 |      3.40 |          -71.90 |         0.00 |                      | Industrials            |
| DOCN     |   77.68 |   37.30 |   52.60 |       69.91 |         85.45 |         93.22 |      5.30 |     25.70 |          -58.60 |         0.00 |                      | Information Technology |
| LITE     |  605.44 |   37.30 |   53.60 |      544.90 |        665.98 |        726.53 |      5.20 |     43.70 |          -47.00 |         0.00 |                      | Information Technology |
| UCTT     |   34.45 |   37.30 |   52.40 |       31.01 |         37.90 |         41.34 |      5.20 |      5.50 |          -76.10 |         0.00 |                      | Information Technology |
| FORM     |   69.60 |   37.30 |   52.40 |       62.64 |         76.56 |         83.52 |      4.70 |      7.70 |          -56.60 |         0.00 |                      | Information Technology |
| TER      |  215.25 |   37.30 |   52.40 |      193.72 |        236.78 |        258.30 |      5.10 |      7.10 |          -55.80 |         0.00 |                      | Information Technology |
| LRCX     |  172.29 |   37.30 |   52.20 |      155.06 |        189.52 |        206.75 |      4.50 |      4.30 |          -60.60 |         0.00 |                      | Information Technology |
| MU       |  680.03 |   37.30 |   54.10 |      612.03 |        748.03 |        816.04 |      5.50 |     80.00 |          -45.80 |         0.00 |                      | Information Technology |
| STX      |  599.93 |   37.30 |   52.00 |      539.94 |        659.92 |        719.92 |      5.00 |     75.20 |          -47.50 |         0.00 |                      | Information Technology |
| SNEX     |   35.73 |   37.30 |   52.20 |       32.16 |         39.30 |         42.88 |      3.50 |      2.40 |          -62.30 |         0.00 |                      | Financials             |
| TWLO     |  174.38 |   37.30 |   42.00 |      156.94 |        191.82 |        209.26 |      4.20 |     19.40 |          -43.50 |         0.00 |                      | Information Technology |
| SXI      |  208.13 |   37.30 |   51.00 |      187.32 |        228.94 |        249.76 |      3.60 |     11.00 |          -42.70 |         0.00 |                      | Industrials            |