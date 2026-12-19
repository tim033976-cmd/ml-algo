# Forward test (paper trading record) — updated 2026-12-18

Every day the top 10 of each picks list is logged and scored as real prices arrive: bought at that day's close, +20% (or +10%) target vs -10% stop, 63 trading days max. This is the only fully out-of-sample test there is.

Logged picks: 862; finished (+20/-10): 549; still open: 307.

Finished trades, +20% before -10%:

| list    |       n |   hit_target |   stopped |   avg_return |
|:--------|--------:|-------------:|----------:|-------------:|
| all     | 298.000 |        0.218 |     0.782 |       -0.037 |
| leaders | 251.000 |        0.195 |     0.805 |       -0.048 |

Most recent picks and their status so far:

| date       | ticker   | list    |   close |   p_b20 | b20_result   |   b20_ret |
|:-----------|:---------|:--------|--------:|--------:|:-------------|----------:|
| 2026-12-14 | PD       | all     |  16.740 |   0.345 | stop         |    -0.102 |
| 2026-12-14 | LSCC     | all     | 153.720 |   0.345 | target       |     0.198 |
| 2026-12-14 | DVA      | all     | 161.130 |   0.345 | open         |     0.011 |
| 2026-12-14 | PBF      | all     |  55.150 |   0.333 | open         |     0.061 |
| 2026-12-14 | FICO     | all     | 623.300 |   0.333 | open         |     0.016 |
| 2026-12-14 | FTNT     | leaders | 168.370 |   0.355 | open         |     0.066 |
| 2026-12-14 | PD       | leaders |  16.740 |   0.345 | stop         |    -0.102 |
| 2026-12-14 | LSCC     | leaders | 153.720 |   0.345 | target       |     0.198 |
| 2026-12-14 | PANW     | leaders | 430.130 |   0.333 | open         |     0.083 |
| 2026-12-14 | FFIV     | leaders | 394.220 |   0.333 | open         |     0.121 |
| 2026-12-14 | ATI      | leaders | 204.920 |   0.310 | open         |     0.023 |
| 2026-12-14 | AZTA     | leaders |  46.160 |   0.310 | open         |     0.082 |
| 2026-12-14 | LFST     | leaders |  14.670 |   0.310 | open         |     0.001 |
| 2026-12-14 | CVLT     | leaders | 163.810 |   0.310 | open         |     0.054 |
| 2026-12-14 | SPHR     | leaders | 144.950 |   0.310 | open         |    -0.041 |
| 2026-12-15 | WLY      | all     |  45.360 |   0.353 | open         |    -0.002 |
| 2026-12-15 | ADEA     | all     |  16.130 |   0.353 | open         |     0.072 |
| 2026-12-15 | HUBB     | all     | 411.920 |   0.353 | open         |     0.039 |
| 2026-12-16 | CENX     | all     |  25.780 |   0.361 | open         |     0.043 |
| 2026-12-16 | CDE      | all     |  12.100 |   0.361 | open         |     0.026 |
| 2026-12-16 | PBF      | all     |  54.740 |   0.361 | open         |     0.069 |
| 2026-12-16 | IESC     | all     | 177.790 |   0.361 | open         |     0.031 |
| 2026-12-16 | PARR     | all     |  59.920 |   0.361 | open         |     0.058 |
| 2026-12-16 | AMR      | all     | 131.520 |   0.361 | open         |     0.004 |
| 2026-12-16 | HL       | all     |  11.360 |   0.361 | open         |     0.015 |
| 2026-12-16 | BTU      | all     |  14.760 |   0.361 | open         |     0.006 |
| 2026-12-16 | ONTO     | all     | 175.660 |   0.361 | open         |     0.106 |
| 2026-12-16 | HOOD     | all     |  64.600 |   0.361 | open         |     0.121 |
| 2026-12-16 | PI       | leaders | 194.160 |   0.361 | open         |     0.071 |
| 2026-12-16 | P        | leaders | 121.160 |   0.361 | open         |     0.048 |
| 2026-12-16 | GEN      | leaders |  30.370 |   0.361 | open         |     0.016 |
| 2026-12-16 | FTNT     | leaders | 174.130 |   0.361 | open         |     0.031 |
| 2026-12-16 | GEO      | leaders |  32.910 |   0.361 | open         |     0.049 |
| 2026-12-16 | TGTX     | leaders |  62.910 |   0.361 | open         |     0.042 |
| 2026-12-16 | OKTA     | leaders | 209.540 |   0.361 | open         |     0.015 |
| 2026-12-16 | NEO      | leaders |  17.980 |   0.361 | open         |     0.013 |
| 2026-12-16 | QLYS     | leaders | 224.290 |   0.361 | open         |     0.007 |
| 2026-12-16 | FTRE     | leaders |  21.470 |   0.361 | open         |     0.024 |
| 2026-12-17 | TXCP     | all     |  82.650 |   0.363 | open         |     0.006 |
| 2026-12-18 | TXCP     | all     |  83.140 |   0.358 | open         |     0.000 |