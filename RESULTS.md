# Paper trading: 1:00-1:15am New York range breakout (fake money)

Each row is a separate fake $1,000 account. Same rules on every market; 0.5R target, stop on the other side of the range.

| Market | Filter | Closed trades | Wins | P/L $ | Balance $ | Today |
|---|---|---|---|---|---|---|
| MNQ | 0 none | 23 | 18 | 475.25 | 1,475.25 |  |
| MNQ | 2 range/ATR | 16 | 13 | 461.25 | 1,461.25 |  |
| MES | 0 none | 34 | 22 | -252.88 | 747.12 |  |
| MES | 2 range/ATR | 20 | 9 | -363.12 | 636.88 |  |
| MYM | 0 none | 34 | 22 | -127.75 | 872.25 |  |
| MYM | 2 range/ATR | 20 | 12 | -125.00 | 875.00 |  |
| M2K | 0 none | 34 | 25 | -12.00 | 988.00 |  |
| M2K | 2 range/ATR | 14 | 10 | 3.25 | 1,003.25 |  |
| MCL | 0 none | 34 | 21 | -76.00 | 924.00 |  |
| MCL | 2 range/ATR | 29 | 20 | -8.00 | 992.00 |  |
| MGC | 0 none | 28 | 21 | 335.00 | 1,335.00 |  |
| MGC | 2 range/ATR | 28 | 21 | 335.00 | 1,335.00 |  |
| XYZ100 | 0 none | 156 | 103 | -153.47 | 846.53 | no trade yet |
| XYZ100 | 2 range/ATR | 122 | 83 | -135.55 | 864.45 | no trade yet |
| SP500 | 0 none | 156 | 89 | -223.59 | 776.41 | no trade yet |
| SP500 | 2 range/ATR | 114 | 71 | -177.22 | 822.78 | no trade yet |
| GOLD | 0 none | 156 | 25 | -1,017.35 | -17.35 | no trade yet |
| GOLD | 2 range/ATR | 140 | 19 | -966.64 | 33.36 | no trade yet |
| WTIOIL | 0 none | 155 | 108 | -16.40 | 983.60 | Original: short 80.62, stop 80.67, target 80.61: closed (target) $-0.34 |
| WTIOIL | 2 range/ATR | 129 | 92 | -27.09 | 972.91 | no trade yet |
| BRENTOIL | 0 none | 157 | 107 | -22.66 | 977.34 | Original: short 90.09, stop 90.13, target 90.1: closed (target) $-0.82 |
| BRENTOIL | 2 range/ATR | 130 | 96 | 49.84 | 1,049.84 | no trade yet |
| LT_US100 | 0 none | 156 | 103 | -123.74 | 876.26 | no trade yet |
| LT_US100 | 2 range/ATR | 122 | 82 | -106.80 | 893.20 | no trade yet |
| LT_US500 | 0 none | 156 | 83 | -212.54 | 787.46 | no trade yet |
| LT_US500 | 2 range/ATR | 113 | 68 | -200.66 | 799.34 | no trade yet |
| LT_XAU | 0 none | 156 | 96 | -235.16 | 764.84 | Original: long 3583, stop 3582, target 3582: open |
| LT_XAU | 2 range/ATR | 138 | 87 | -233.65 | 766.35 | no trade yet |
| LT_WTI | 0 none | 155 | 110 | 38.36 | 1,038.36 | Original: short 80.62, stop 80.69, target 80.62: closed (target) $-0.06 |
| LT_WTI | 2 range/ATR | 128 | 93 | 24.66 | 1,024.66 | no trade yet |
| LT_BRENT | 0 none | 157 | 98 | -132.04 | 867.96 | Original: short 90.05, stop 90.09, target 90.07: closed (target) $-0.73 |
| LT_BRENT | 2 range/ATR | 116 | 80 | -75.31 | 924.69 | no trade yet |

**Total P/L across all accounts: $-3,302.02**

## Data problems

- **M2K**: price data failed: no Yahoo 5m data for ('M2K=F',)
- **MCL**: price data failed: no Yahoo 5m data for ('MCL=F', 'CL=F')
- **MES**: price data failed: no Yahoo 5m data for ('MES=F',)
- **MGC**: price data failed: no Yahoo 5m data for ('MGC=F', 'GC=F')
- **MNQ**: price data failed: no Yahoo 5m data for ('MNQ=F',)
- **MYM**: price data failed: no Yahoo 5m data for ('MYM=F',)

## Recent trades

| Date | Market | Filter | Session | Side | Size | Entry | Stop | Target | Exit | Result | P/L $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2027-01-01 | LT_WTI | 0 | Original | short | 37.1991 | 80.62 | 80.69 | 80.62 | 80.62 | target | -0.06 |
| 2027-01-01 | BRENTOIL | 0 | Original | short | 33.2922 | 90.09 | 90.13 | 90.1 | 90.1 | target | -0.82 |
| 2027-01-01 | LT_BRENT | 0 | Original | short | 33.3037 | 90.05 | 90.09 | 90.07 | 90.07 | target | -0.73 |
| 2027-01-01 | LT_XAU | 0 | Original | long | 0.8374 | 3583 | 3582 | 3582 | open | open |  |
| 2027-01-01 | WTIOIL | 0 | Original | short | 37.206 | 80.62 | 80.67 | 80.61 | 80.61 | target | -0.34 |
| 2026-12-31 | XYZ100 | 0 | Asia | short | 0.1102 | 2.721e+04 | 2.724e+04 | 2.72e+04 | 2.724e+04 | stop | -4.49 |
| 2026-12-31 | XYZ100 | 0 | Original | short | 0.1091 | 2.749e+04 | 2.752e+04 | 2.748e+04 | 2.748e+04 | target | 0.44 |
| 2026-12-31 | XYZ100 | 0 | London | long | 0.1092 | 2.747e+04 | 2.742e+04 | 2.749e+04 | 2.741e+04 | stop | -6.54 |
| 2026-12-31 | XYZ100 | 0 | NY | short | 0.0826 | 2.727e+04 | 2.751e+04 | 2.715e+04 | 2.715e+04 | target | 9.14 |
| 2026-12-31 | LT_WTI | 0 | Asia | short | 37.2106 | 80.6 | 81.01 | 80.43 | 80.77 | time | -6.41 |
| 2026-12-31 | LT_WTI | 0 | Original | long | 37.7154 | 79.57 | 79.36 | 79.63 | 79.63 | target | 2.51 |
| 2026-12-31 | LT_WTI | 0 | London | long | 37.413 | 80.21 | 79.74 | 80.41 | 80.41 | target | 7.37 |
| 2026-12-31 | LT_WTI | 0 | NY | long | 37.0228 | 81.06 | 80.55 | 81.27 | 81.27 | target | 8.06 |
| 2026-12-31 | LT_US500 | 0 | Asia | short | 0.414 | 7244 | 7250 | 7244 | 7244 | target | -0.03 |
| 2026-12-31 | LT_US500 | 0 | Original | short | 0.4102 | 7311 | 7317 | 7311 | 7311 | target | -0.06 |
| 2026-12-31 | LT_US500 | 0 | London | short | 0.4111 | 7295 | 7305 | 7293 | 7293 | target | 0.68 |
| 2026-12-31 | LT_US500 | 0 | NY | short | 0.4125 | 7270 | 7316 | 7250 | 7250 | target | 8.11 |
| 2026-12-31 | GOLD | 2 | Original | short | 0.8413 | 3565 | 3572 | 3562 | 3573 | stop | -12.41 |
| 2026-12-31 | GOLD | 2 | London | long | 0.8407 | 3569 | 3562 | 3571 | 3561 | stop | -11.89 |
| 2026-12-31 | GOLD | 2 | NY | short | 0.8385 | 3577 | 3589 | 3572 | 3590 | stop | -16.00 |
| 2026-12-31 | LT_BRENT | 2 | Asia | short | 33.2778 | 90.12 | 90.44 | 90.01 | 90.15 | time | -0.80 |
| 2026-12-31 | LT_BRENT | 2 | London | long | 34.0328 | 88.18 | 87.79 | 88.33 | 88.33 | target | 5.23 |
| 2026-12-31 | LT_BRENT | 2 | NY | long | 33.542 | 89.47 | 89.25 | 89.53 | 89.53 | target | 2.29 |
| 2026-12-31 | SP500 | 2 | Asia | short | 0.4141 | 7243 | 7250 | 7241 | 7252 | stop | -4.18 |
| 2026-12-31 | SP500 | 2 | Original | short | 0.4102 | 7311 | 7317 | 7311 | 7311 | target | -0.34 |
| 2026-12-31 | SP500 | 2 | London | short | 0.4111 | 7295 | 7306 | 7292 | 7292 | target | 0.75 |
| 2026-12-31 | LT_WTI | 2 | Asia | short | 37.2106 | 80.6 | 81.01 | 80.43 | 80.77 | time | -6.41 |
| 2026-12-31 | LT_WTI | 2 | Original | long | 37.7154 | 79.57 | 79.36 | 79.63 | 79.63 | target | 2.51 |
| 2026-12-31 | LT_WTI | 2 | London | long | 37.413 | 80.21 | 79.74 | 80.41 | 80.41 | target | 7.37 |
| 2026-12-31 | LT_WTI | 2 | NY | long | 37.0228 | 81.06 | 80.55 | 81.27 | 81.27 | target | 8.06 |
| 2026-12-31 | BRENTOIL | 0 | Asia | short | 33.2686 | 90.16 | 90.48 | 90.02 | 90.02 | target | 3.98 |
| 2026-12-31 | BRENTOIL | 0 | Original | short | 34.2814 | 87.49 | 87.62 | 87.46 | 87.64 | stop | -5.51 |
| 2026-12-31 | BRENTOIL | 0 | London | long | 34.017 | 88.21 | 87.78 | 88.39 | 88.39 | target | 5.78 |
| 2026-12-31 | BRENTOIL | 0 | NY | long | 33.4914 | 89.59 | 89.19 | 89.77 | 89.77 | target | 5.36 |
| 2026-12-31 | BRENTOIL | 2 | Asia | short | 33.2686 | 90.16 | 90.48 | 90.02 | 90.02 | target | 3.98 |
| 2026-12-31 | BRENTOIL | 2 | Original | short | 34.2814 | 87.49 | 87.62 | 87.46 | 87.64 | stop | -5.51 |
| 2026-12-31 | BRENTOIL | 2 | London | long | 34.017 | 88.21 | 87.78 | 88.39 | 88.39 | target | 5.78 |
| 2026-12-31 | BRENTOIL | 2 | NY | long | 33.4914 | 89.59 | 89.19 | 89.77 | 89.77 | target | 5.36 |
| 2026-12-31 | LT_BRENT | 0 | Asia | short | 33.2778 | 90.12 | 90.44 | 90.01 | 90.15 | time | -0.80 |
| 2026-12-31 | LT_BRENT | 0 | Original | short | 34.3053 | 87.42 | 87.57 | 87.39 | 87.6 | stop | -5.92 |
| 2026-12-31 | LT_BRENT | 0 | London | long | 34.0328 | 88.18 | 87.79 | 88.33 | 88.33 | target | 5.23 |
| 2026-12-31 | LT_BRENT | 0 | NY | long | 33.542 | 89.47 | 89.25 | 89.53 | 89.53 | target | 2.29 |
| 2026-12-31 | LT_US500 | 2 | Asia | short | 0.414 | 7244 | 7250 | 7244 | 7244 | target | -0.03 |
| 2026-12-31 | LT_US500 | 2 | Original | short | 0.4102 | 7311 | 7317 | 7311 | 7311 | target | -0.06 |
| 2026-12-31 | LT_US500 | 2 | London | short | 0.4111 | 7295 | 7305 | 7293 | 7293 | target | 0.68 |
| 2026-12-31 | LT_XAU | 0 | Asia | short | 0.8377 | 3580 | 3582 | 3580 | 3580 | target | -0.31 |
| 2026-12-31 | LT_XAU | 0 | Original | long | 0.8395 | 3575 | 3566 | 3577 | 3565 | stop | -8.04 |
| 2026-12-31 | LT_XAU | 0 | London | long | 0.8408 | 3569 | 3562 | 3571 | 3561 | stop | -6.95 |
| 2026-12-31 | LT_XAU | 0 | NY | short | 0.8385 | 3577 | 3591 | 3571 | 3592 | stop | -12.80 |
| 2026-12-31 | GOLD | 0 | Asia | short | 0.8377 | 3580 | 3582 | 3580 | 3580 | target | -5.37 |
| 2026-12-31 | GOLD | 0 | Original | short | 0.8413 | 3565 | 3572 | 3562 | 3573 | stop | -12.41 |
| 2026-12-31 | GOLD | 0 | London | long | 0.8407 | 3569 | 3562 | 3571 | 3561 | stop | -11.89 |
| 2026-12-31 | GOLD | 0 | NY | short | 0.8385 | 3577 | 3589 | 3572 | 3590 | stop | -16.00 |
| 2026-12-31 | WTIOIL | 2 | Asia | short | 37.2397 | 80.54 | 81.01 | 80.33 | 80.75 | time | -8.37 |
| 2026-12-31 | WTIOIL | 2 | Original | long | 37.7031 | 79.58 | 79.39 | 79.66 | 79.66 | target | 2.33 |
| 2026-12-31 | WTIOIL | 2 | London | long | 37.4018 | 80.23 | 79.78 | 80.42 | 80.42 | target | 6.86 |
| 2026-12-31 | WTIOIL | 2 | NY | long | 37.0228 | 81.05 | 80.57 | 81.26 | 81.26 | target | 7.47 |
| 2026-12-31 | LT_US100 | 2 | Asia | short | 0.1102 | 2.721e+04 | 2.724e+04 | 2.72e+04 | 2.72e+04 | target | 0.37 |
| 2026-12-31 | LT_US100 | 2 | Original | short | 0.109 | 2.749e+04 | 2.753e+04 | 2.748e+04 | 2.748e+04 | target | 0.63 |
| 2026-12-31 | LT_US100 | 2 | London | long | 0.1092 | 2.747e+04 | 2.741e+04 | 2.749e+04 | 2.741e+04 | stop | -7.15 |

_Free data can be late and fills are idealised, so treat this as a rough test. Not financial advice._
