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
| XYZ100 | 0 none | 159 | 104 | -157.20 | 842.80 | no trade yet |
| XYZ100 | 2 range/ATR | 124 | 84 | -137.00 | 863.00 | no trade yet |
| SP500 | 0 none | 159 | 89 | -228.48 | 771.52 | no trade yet |
| SP500 | 2 range/ATR | 115 | 71 | -178.34 | 821.66 | no trade yet |
| GOLD | 0 none | 159 | 25 | -1,038.47 | -38.47 | no trade yet |
| GOLD | 2 range/ATR | 140 | 19 | -966.64 | 33.36 | no trade yet |
| WTIOIL | 0 none | 157 | 109 | -15.32 | 984.68 | no trade yet |
| WTIOIL | 2 range/ATR | 130 | 93 | -25.34 | 974.66 | no trade yet |
| BRENTOIL | 0 none | 159 | 108 | -23.28 | 976.72 | no trade yet |
| BRENTOIL | 2 range/ATR | 131 | 97 | 52.06 | 1,052.06 | no trade yet |
| LT_US100 | 0 none | 159 | 104 | -127.75 | 872.25 | no trade yet |
| LT_US100 | 2 range/ATR | 124 | 83 | -107.91 | 892.09 | no trade yet |
| LT_US500 | 0 none | 159 | 83 | -217.15 | 782.85 | no trade yet |
| LT_US500 | 2 range/ATR | 114 | 68 | -201.80 | 798.20 | no trade yet |
| LT_XAU | 0 none | 159 | 96 | -242.15 | 757.85 | no trade yet |
| LT_XAU | 2 range/ATR | 138 | 87 | -233.65 | 766.35 | no trade yet |
| LT_WTI | 0 none | 157 | 111 | 39.95 | 1,039.95 | no trade yet |
| LT_WTI | 2 range/ATR | 129 | 94 | 26.61 | 1,026.61 | no trade yet |
| LT_BRENT | 0 none | 159 | 99 | -130.33 | 869.67 | no trade yet |
| LT_BRENT | 2 range/ATR | 117 | 81 | -73.20 | 926.80 | no trade yet |

**Total P/L across all accounts: $-3,340.39**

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
| 2027-01-01 | XYZ100 | 0 | Original | short | 0.1101 | 2.723e+04 | 2.728e+04 | 2.722e+04 | 2.722e+04 | target | 0.95 |
| 2027-01-01 | XYZ100 | 0 | London | short | 0.1101 | 2.723e+04 | 2.724e+04 | 2.723e+04 | 2.724e+04 | stop | -2.29 |
| 2027-01-01 | XYZ100 | 0 | NY | long | 0.1101 | 2.723e+04 | 2.716e+04 | 2.726e+04 | 2.721e+04 | time | -2.40 |
| 2027-01-01 | LT_WTI | 0 | Original | short | 37.1991 | 80.62 | 80.69 | 80.62 | 80.62 | target | -0.06 |
| 2027-01-01 | LT_WTI | 0 | London | short | 37.1664 | 80.69 | 80.75 | 80.7 | 80.7 | target | -0.36 |
| 2027-01-01 | LT_WTI | 0 | NY | long | 37.3069 | 80.44 | 80.26 | 80.49 | 80.49 | target | 1.95 |
| 2027-01-01 | LT_US500 | 0 | Original | long | 0.4132 | 7262 | 7257 | 7261 | 7255 | stop | -2.87 |
| 2027-01-01 | LT_US500 | 0 | London | short | 0.4136 | 7251 | 7255 | 7253 | 7253 | target | -0.59 |
| 2027-01-01 | LT_US500 | 0 | NY | long | 0.4135 | 7256 | 7247 | 7257 | 7253 | time | -1.14 |
| 2027-01-01 | LT_BRENT | 2 | NY | long | 33.4299 | 89.77 | 89.56 | 89.83 | 89.83 | target | 2.11 |
| 2027-01-01 | SP500 | 2 | NY | long | 0.4135 | 7256 | 7248 | 7258 | 7255 | time | -1.12 |
| 2027-01-01 | LT_WTI | 2 | NY | long | 37.3069 | 80.44 | 80.26 | 80.49 | 80.49 | target | 1.95 |
| 2027-01-01 | BRENTOIL | 0 | Original | short | 33.2922 | 90.09 | 90.13 | 90.1 | 90.1 | target | -0.82 |
| 2027-01-01 | BRENTOIL | 0 | London | long | 33.2804 | 90.16 | 90.11 | 90.16 | 90.09 | stop | -2.84 |
| 2027-01-01 | BRENTOIL | 0 | NY | long | 33.4165 | 89.79 | 89.58 | 89.88 | 89.88 | target | 2.22 |
| 2027-01-01 | BRENTOIL | 2 | NY | long | 33.4165 | 89.79 | 89.58 | 89.88 | 89.88 | target | 2.22 |
| 2027-01-01 | LT_BRENT | 0 | Original | short | 33.3037 | 90.05 | 90.09 | 90.07 | 90.07 | target | -0.73 |
| 2027-01-01 | LT_BRENT | 0 | London | short | 33.3111 | 90.03 | 90.09 | 90.05 | 90.05 | target | -0.40 |
| 2027-01-01 | LT_BRENT | 0 | NY | long | 33.4299 | 89.77 | 89.56 | 89.83 | 89.83 | target | 2.11 |
| 2027-01-01 | LT_US500 | 2 | NY | long | 0.4135 | 7256 | 7247 | 7257 | 7253 | time | -1.14 |
| 2027-01-01 | LT_XAU | 0 | Original | long | 0.8374 | 3583 | 3582 | 3582 | 3581 | stop | -2.11 |
| 2027-01-01 | LT_XAU | 0 | London | long | 0.8376 | 3582 | 3580 | 3582 | 3579 | stop | -2.60 |
| 2027-01-01 | LT_XAU | 0 | NY | long | 0.8377 | 3582 | 3579 | 3582 | 3579 | time | -2.29 |
| 2027-01-01 | GOLD | 0 | Original | short | 0.8377 | 3580 | 3582 | 3581 | 3581 | target | -5.83 |
| 2027-01-01 | GOLD | 0 | London | long | 0.8377 | 3582 | 3581 | 3581 | 3580 | stop | -6.77 |
| 2027-01-01 | GOLD | 0 | NY | long | 0.8379 | 3581 | 3578 | 3581 | 3577 | stop | -8.53 |
| 2027-01-01 | WTIOIL | 2 | NY | long | 37.2995 | 80.45 | 80.28 | 80.51 | 80.51 | target | 1.75 |
| 2027-01-01 | LT_US100 | 2 | Original | short | 0.1101 | 2.723e+04 | 2.728e+04 | 2.722e+04 | 2.722e+04 | target | 1.14 |
| 2027-01-01 | LT_US100 | 2 | NY | long | 0.1102 | 2.723e+04 | 2.716e+04 | 2.725e+04 | 2.721e+04 | time | -2.24 |
| 2027-01-01 | SP500 | 0 | Original | long | 0.4131 | 7262 | 7258 | 7262 | 7256 | stop | -2.98 |
| 2027-01-01 | SP500 | 0 | London | short | 0.4135 | 7252 | 7256 | 7253 | 7253 | target | -0.79 |
| 2027-01-01 | SP500 | 0 | NY | long | 0.4135 | 7256 | 7248 | 7258 | 7255 | time | -1.12 |
| 2027-01-01 | LT_US100 | 0 | Original | short | 0.1101 | 2.723e+04 | 2.728e+04 | 2.722e+04 | 2.722e+04 | target | 1.14 |
| 2027-01-01 | LT_US100 | 0 | London | short | 0.1101 | 2.722e+04 | 2.724e+04 | 2.722e+04 | 2.724e+04 | stop | -2.90 |
| 2027-01-01 | LT_US100 | 0 | NY | long | 0.1102 | 2.723e+04 | 2.716e+04 | 2.725e+04 | 2.721e+04 | time | -2.24 |
| 2027-01-01 | WTIOIL | 0 | Original | short | 37.206 | 80.62 | 80.67 | 80.61 | 80.61 | target | -0.34 |
| 2027-01-01 | WTIOIL | 0 | London | short | 37.1691 | 80.7 | 80.74 | 80.7 | 80.7 | target | -0.68 |
| 2027-01-01 | WTIOIL | 0 | NY | long | 37.2995 | 80.45 | 80.28 | 80.51 | 80.51 | target | 1.75 |
| 2027-01-01 | XYZ100 | 2 | Original | short | 0.1101 | 2.723e+04 | 2.728e+04 | 2.722e+04 | 2.722e+04 | target | 0.95 |
| 2027-01-01 | XYZ100 | 2 | NY | long | 0.1101 | 2.723e+04 | 2.716e+04 | 2.726e+04 | 2.721e+04 | time | -2.40 |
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

_Free data can be late and fills are idealised, so treat this as a rough test. Not financial advice._
