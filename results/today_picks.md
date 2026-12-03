# Daily picks — 2026-12-03

Goal: **+20% (or +10%) before a -10% loss**, daily chart, buy near the close, exit after 63 trading days at the latest.
Model trained on 542,078 past snapshots of 1529 stocks. Probabilities are in %.

**Probabilities are calibrated out-of-sample** (model trained before 2023, checked on 2023-today). On those held-out years: all stocks hit +20% before -10% 24% of the time; the model's top 10% 35% (avg +1.3% net per trade; break-even ~33%). +10% before -10%: 50% vs 48% (break-even ~50%).

Columns: p_b20 / p_b10 = chance (%) of +20% / +10% before -10%. `setups_last_3_days` = setups that fired recently (e.g. ep_gap10 = episodic pivot, falling_wedge, desc_triangle). Not financial advice; paper trade first.

## Leaders (your style): RS in the top 30%, within 25% of the 52-week high, above the 50-day

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| FA       |   22.05 |   35.80 |   50.80 |       19.84 |         24.25 |         26.46 |      3.80 |     92.40 |          -12.30 |         5.00 |                      | Industrials            |
| CXW      |   32.47 |   35.80 |   51.30 |       29.22 |         35.72 |         38.96 |      5.30 |     93.00 |          -11.20 |         3.00 |                      | Industrials            |
| OKTA     |  232.17 |   35.80 |   53.00 |      208.95 |        255.39 |        278.60 |      7.40 |     99.60 |           -5.20 |         4.00 | pocket_pivot         | Information Technology |
| LSCC     |  143.97 |   35.80 |   49.30 |      129.57 |        158.37 |        172.76 |      7.60 |     95.20 |           -8.30 |         1.00 |                      | Information Technology |
| BLKB     |   51.23 |   35.80 |   52.30 |       46.11 |         56.35 |         61.48 |      3.80 |     82.90 |          -21.00 |         1.00 |                      | Information Technology |
| QNST     |   18.83 |   35.80 |   52.30 |       16.95 |         20.71 |         22.60 |      4.70 |     89.40 |          -15.50 |         1.00 |                      | Communication Services |
| AZTA     |   49.32 |   35.80 |   46.40 |       44.39 |         54.25 |         59.18 |      6.00 |     99.00 |           -4.20 |         2.00 |                      | Health Care            |
| CBRL     |   72.26 |   35.80 |   51.80 |       65.03 |         79.49 |         86.71 |      4.40 |     99.70 |           -6.40 |         4.00 |                      | Consumer Discretionary |
| ATEN     |   34.35 |   35.80 |   52.80 |       30.91 |         37.78 |         41.22 |      5.90 |     96.90 |          -10.40 |         1.00 |                      | Information Technology |
| PANW     |  461.91 |   35.80 |   52.80 |      415.72 |        508.10 |        554.29 |      5.90 |     99.50 |           -2.60 |         4.00 |                      | Information Technology |
| ELF      |  125.23 |   35.80 |   50.10 |      112.71 |        137.75 |        150.28 |      5.70 |     99.10 |           -0.30 |         3.00 |                      | Consumer Staples       |
| MRNA     |  245.96 |   35.80 |   53.00 |      221.36 |        270.56 |        295.15 |      7.60 |    100.00 |          -12.40 |         6.00 |                      | Health Care            |
| PI       |  195.73 |   35.80 |   52.30 |      176.16 |        215.30 |        234.88 |      6.60 |     84.10 |           -9.10 |         1.00 |                      | Information Technology |
| GNRC     |  234.77 |   35.80 |   51.80 |      211.29 |        258.25 |        281.72 |      5.60 |     83.00 |          -20.80 |         0.00 |                      | Industrials            |
| ARCB     |  141.90 |   35.80 |   52.30 |      127.71 |        156.09 |        170.28 |      4.50 |     94.00 |          -19.50 |         0.00 |                      | Industrials            |
| ENTG     |  170.78 |   35.80 |   50.20 |      153.70 |        187.86 |        204.94 |      8.20 |     97.70 |           -8.50 |         1.00 |                      | Information Technology |
| ATI      |  201.75 |   35.80 |   52.30 |      181.58 |        221.93 |        242.10 |      5.80 |     93.00 |          -17.20 |         1.00 |                      | nan                    |
| FBIN     |   49.41 |   35.80 |   52.30 |       44.47 |         54.35 |         59.29 |      3.80 |     71.80 |          -22.00 |         0.00 |                      | Industrials            |
| CVLT     |  174.48 |   35.80 |   53.00 |      157.03 |        191.93 |        209.38 |      5.10 |     93.80 |           -2.10 |         3.00 |                      | Information Technology |
| TRUP     |   37.70 |   35.80 |   51.90 |       33.93 |         41.47 |         45.24 |      5.20 |     94.20 |           -4.20 |         1.00 |                      | Financials             |
| DOCU     |   76.72 |   35.80 |   51.80 |       69.05 |         84.39 |         92.06 |      4.00 |     86.60 |          -10.70 |         2.00 | wf_scan_pullback     | Information Technology |
| SAIC     |  169.18 |   35.80 |   51.80 |      152.26 |        186.10 |        203.02 |      3.80 |     98.00 |           -4.20 |         4.00 | pocket_pivot         | Industrials            |
| TGTX     |   70.48 |   35.80 |   50.10 |       63.43 |         77.53 |         84.58 |      6.00 |     99.10 |           -1.60 |         3.00 | wf_scan_pullback     | Health Care            |
| FOSL     |    9.47 |   35.80 |   52.80 |        8.52 |         10.42 |         11.36 |      8.00 |     99.90 |          -10.20 |         7.00 |                      | nan                    |
| DFIN     |   64.73 |   35.80 |   53.00 |       58.26 |         71.20 |         77.68 |      3.30 |     96.20 |          -10.10 |         1.00 |                      | Financials             |
| FTRE     |   21.92 |   35.80 |   49.20 |       19.73 |         24.11 |         26.30 |      6.50 |     94.20 |          -16.20 |         5.00 |                      | Health Care            |
| EAT      |  213.70 |   35.80 |   51.30 |      192.33 |        235.07 |        256.44 |      4.40 |     88.30 |          -16.20 |         2.00 |                      | Consumer Discretionary |
| SEZL     |  156.67 |   35.80 |   52.30 |      141.00 |        172.34 |        188.00 |      7.40 |     98.80 |          -19.90 |         3.00 |                      | Financials             |
| UPBD     |   29.62 |   35.80 |   51.30 |       26.66 |         32.58 |         35.54 |      4.60 |     99.00 |           -1.00 |         0.00 |                      | Consumer Discretionary |
| CDW      |  181.21 |   35.80 |   51.80 |      163.09 |        199.33 |        217.45 |      5.00 |     86.50 |           -2.40 |         1.00 |                      | Information Technology |

## All stocks (the model's overall favourites; often beaten-down, volatile names)

| ticker   |   close |   p_b20 |   p_b10 |   stop_-10% |   target_+10% |   target_+20% |   adr_pct |   rs_rank |   dist_52w_high |   base_count | setups_last_3_days   | sector                 |
|:---------|--------:|--------:|--------:|------------:|--------------:|--------------:|----------:|----------:|----------------:|-------------:|:---------------------|:-----------------------|
| MBC      |    6.80 |   35.80 |   51.90 |        6.12 |          7.48 |          8.16 |      6.60 |      8.60 |          -51.30 |         0.00 |                      | Industrials            |
| FA       |   22.05 |   35.80 |   50.80 |       19.84 |         24.25 |         26.46 |      3.80 |     92.40 |          -12.30 |         5.00 |                      | Industrials            |
| PRIM     |   71.15 |   35.80 |   47.60 |       64.04 |         78.27 |         85.38 |      7.20 |      7.00 |          -65.30 |         0.00 |                      | Industrials            |
| AMKR     |   36.24 |   35.80 |   48.60 |       32.62 |         39.86 |         43.49 |      6.90 |      7.00 |          -62.40 |         0.00 |                      | Information Technology |
| ROL      |   36.86 |   35.80 |   50.80 |       33.17 |         40.55 |         44.23 |      2.50 |     14.40 |          -43.30 |         0.00 |                      | Industrials            |
| DXPE     |  161.97 |   35.80 |   52.30 |      145.77 |        178.17 |        194.36 |      4.70 |     74.40 |          -22.10 |         0.00 | tc_supertrend_ema    | Industrials            |
| CELH     |   33.58 |   35.80 |   52.30 |       30.22 |         36.94 |         40.30 |      6.60 |     50.80 |          -43.40 |         0.00 |                      | Consumer Staples       |
| VLO      |  356.86 |   35.80 |   51.90 |      321.17 |        392.55 |        428.23 |      3.60 |     95.70 |          -22.40 |        11.00 |                      | Energy                 |
| BL       |   26.39 |   35.80 |   50.20 |       23.75 |         29.03 |         31.67 |      5.80 |      7.20 |          -55.70 |         0.00 |                      | Information Technology |
| MPC      |  375.78 |   35.80 |   51.30 |      338.20 |        413.36 |        450.94 |      3.90 |     95.50 |          -23.70 |         6.00 |                      | Energy                 |
| CXW      |   32.47 |   35.80 |   51.30 |       29.22 |         35.72 |         38.96 |      5.30 |     93.00 |          -11.20 |         3.00 |                      | Industrials            |
| PATH     |   11.41 |   35.80 |   51.90 |       10.27 |         12.55 |         13.69 |      4.60 |     10.20 |          -42.50 |         0.00 |                      | Information Technology |
| ON       |   71.55 |   35.80 |   49.30 |       64.40 |         78.71 |         85.86 |      6.20 |     34.00 |          -47.00 |         0.00 |                      | Information Technology |
| PDFS     |   38.28 |   35.80 |   48.60 |       34.45 |         42.11 |         45.94 |      7.60 |     33.20 |          -46.60 |         0.00 |                      | Information Technology |
| OKTA     |  232.17 |   35.80 |   53.00 |      208.95 |        255.39 |        278.60 |      7.40 |     99.60 |           -5.20 |         4.00 | pocket_pivot         | Information Technology |
| ROCK     |   30.97 |   35.80 |   51.30 |       27.87 |         34.07 |         37.16 |      7.90 |      5.60 |          -47.10 |         0.00 |                      | Industrials            |
| AKAM     |  101.44 |   35.80 |   47.60 |       91.30 |        111.58 |        121.73 |      5.50 |     25.70 |          -38.70 |         0.00 | donchian_20          | Information Technology |
| PEGA     |   29.14 |   35.80 |   50.20 |       26.23 |         32.05 |         34.97 |      4.30 |      6.30 |          -53.70 |         0.00 |                      | Information Technology |
| ALGM     |   33.57 |   35.80 |   48.60 |       30.21 |         36.93 |         40.28 |      7.20 |     29.10 |          -53.20 |         0.00 |                      | Information Technology |
| ORCL     |  107.69 |   35.80 |   51.80 |       96.92 |        118.46 |        129.23 |      5.60 |      2.70 |          -56.70 |         0.00 |                      | Information Technology |
| CNXC     |   32.97 |   35.80 |   51.90 |       29.67 |         36.27 |         39.56 |      5.70 |     53.70 |          -22.60 |         2.00 |                      | Industrials            |
| CRSR     |   12.24 |   35.80 |   51.80 |       11.02 |         13.46 |         14.69 |      6.20 |     92.00 |          -18.30 |         2.00 |                      | Information Technology |
| KLIC     |   64.81 |   35.80 |   47.60 |       58.33 |         71.29 |         77.77 |      6.40 |     29.50 |          -52.20 |         0.00 |                      | Information Technology |
| NXRT     |   15.02 |   35.80 |   48.60 |       13.52 |         16.52 |         18.02 |      4.30 |      2.60 |          -49.90 |         0.00 |                      | Real Estate            |
| POWI     |   44.76 |   35.80 |   48.60 |       40.28 |         49.24 |         53.71 |      6.70 |     23.40 |          -50.50 |         0.00 |                      | Information Technology |
| DBD      |   52.30 |   35.80 |   51.90 |       47.07 |         57.53 |         62.76 |      4.30 |      7.50 |          -43.20 |         0.00 |                      | Information Technology |
| INTU     |  272.51 |   35.80 |   51.90 |      245.26 |        299.76 |        327.01 |      4.10 |      6.70 |          -59.40 |         0.00 |                      | Information Technology |
| LSCC     |  143.97 |   35.80 |   49.30 |      129.57 |        158.37 |        172.76 |      7.60 |     95.20 |           -8.30 |         1.00 |                      | Information Technology |
| BLKB     |   51.23 |   35.80 |   52.30 |       46.11 |         56.35 |         61.48 |      3.80 |     82.90 |          -21.00 |         1.00 |                      | Information Technology |
| KTOS     |   32.15 |   35.80 |   51.30 |       28.94 |         35.37 |         38.58 |      6.30 |      2.30 |          -76.00 |         0.00 |                      | Industrials            |