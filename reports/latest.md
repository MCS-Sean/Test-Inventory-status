# Synthetic Inventory Health

**Simulation date: 2026-12-04**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 19 |
| Healthy | 103 |
| Lead-time risk | 7 |
| Reorder | 5 |
| Stockout | 4 |

## Movement classes

| Class | Items |
|---|---:|
| A - Top Movers | 25 |
| B - Core Products | 75 |
| C - Slow Moving | 38 |
| Dead Inv | 22 |

## Stocking detail

Longer lead times increase demand exposure and stock targets. Incoming orders count toward inventory position, but late receipts can still create a stockout risk.

| Item | Class | Health | On hand | On order | Lead days | Cover days | Safety | Reorder | Target | New order | Gap in days |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ITEM-0001 | B - Core Products | Healthy | 472 | 295 | 30 | 35.1 | 141 | 559 | 841 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 258 | 0 | 7 | 29.4 | 106 | 177 | 361 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 442 | 887 | 60 | 29.4 | 386 | 1303 | 1513 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1680 | 0 | 45 | 397.9 | 68 | 263 | 351 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 176 | 0 | 14 | 25.3 | 41 | 146 | 292 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 46 | 95 | 45 | 29.2 | 20 | 93 | 140 | 0 | — |
| ITEM-0008 | A - Top Movers | Lead-time risk | 29 | 130 | 14 | 4.6 | 47 | 142 | 230 | 0 | 5 |
| ITEM-0009 | C - Slow Moving | Healthy | 136 | 0 | 60 | 92.7 | 25 | 115 | 159 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 401 | 0 | 90 | 213.6 | 59 | 230 | 270 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1308 | 765 | 60 | 82.7 | 833 | 1799 | 2020 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1111 | 0 | 7 | 98.3 | 269 | 360 | 518 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 203 | 175 | 90 | 74.0 | 65 | 315 | 398 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 106 | 310 | 7 | 7.9 | 35 | 143 | 425 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 101 | 0 | 7 | 49.1 | 24 | 41 | 103 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 69.8 | 79 | 211 | 297 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 272 | 145 | 45 | 43.2 | 99 | 389 | 522 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 951 | 0 | 30 | 299.3 | 36 | 135 | 202 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2371 | 0 | 60 | 230.9 | 214 | 841 | 1056 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 18 | 135 | 14 | 3.1 | 35 | 122 | 243 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 510 | 0 | 60 | 546.4 | 17 | 74 | 102 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 2015 | 235 | 90 | 127.5 | 605 | 2043 | 2264 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 28 | 0 | 30 | 50.4 | 7 | 25 | 41 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 193 | 1938 | 60 | 9.2 | 1066 | 2343 | 2636 | 505 | 10 |
| ITEM-0028 | C - Slow Moving | Healthy | 105 | 0 | 30 | 53.1 | 17 | 79 | 138 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 875 | 0 | 90 | 173.5 | 154 | 614 | 719 | 0 | — |
| ITEM-0030 | C - Slow Moving | Reorder | 12 | 0 | 7 | 15.4 | 9 | 16 | 39 | 30 | — |
| ITEM-0031 | B - Core Products | Excess | 958 | 0 | 14 | 200.5 | 29 | 101 | 201 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 104 | 265 | 60 | 23.9 | 70 | 336 | 467 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 127 | 75 | 45 | 38.1 | 54 | 208 | 278 | 80 | 39 |
| ITEM-0034 | C - Slow Moving | Excess | 598 | 0 | 60 | 434.0 | 54 | 139 | 180 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 211 | 245 | 14 | 18.9 | 64 | 232 | 467 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 33.5 | 107 | 159 | 294 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 84 | 0 | 14 | 22.4 | 23 | 80 | 158 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 232 | 181 | 30 | 26.6 | 93 | 364 | 548 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 494 | 320 | 30 | 33.4 | 156 | 615 | 925 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 4021 | 0 | 60 | 538.5 | 193 | 649 | 753 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 48.2 | 230 | 406 | 653 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 65 | 111 | 14 | 13.5 | 29 | 102 | 203 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 169 | 1745 | 90 | 19.7 | 496 | 1276 | 1456 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 538 | 0 | 45 | 163.0 | 40 | 192 | 291 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 80.8 | 132 | 428 | 525 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 83.0 | 117 | 282 | 363 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 319 | 765 | 60 | 41.4 | 296 | 766 | 928 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 310 | 0 | 14 | 67.7 | 115 | 184 | 280 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 47 | 0 | 45 | 67.1 | 11 | 44 | 65 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 269 | 633 | 60 | 39.2 | 276 | 695 | 840 | 0 | 40 |
| ITEM-0052 | B - Core Products | Healthy | 129 | 0 | 7 | 13.4 | 23 | 101 | 303 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 42 | 160 | 7 | 5.7 | 19 | 78 | 232 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3957 | 0 | 60 | 471.7 | 215 | 727 | 845 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 90 | 115 | 14 | 12.0 | 58 | 171 | 276 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 415 | 1960 | 90 | 23.2 | 679 | 2306 | 2557 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 56.5 | 410 | 758 | 993 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 346 | 0 | 45 | 91.1 | 61 | 236 | 316 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 68 | 110 | 14 | 13.5 | 29 | 105 | 211 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 40 | 49 | 30 | 24.0 | 15 | 67 | 117 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 320 | 0 | 14 | 54.1 | 35 | 124 | 248 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 385 | 325 | 60 | 66.6 | 233 | 586 | 707 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 182 | 1065 | 60 | 13.9 | 269 | 1069 | 1344 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 227 | 253 | 45 | 38.1 | 93 | 367 | 493 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 166 | 245 | 14 | 10.0 | 122 | 371 | 604 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 159 | 95 | 30 | 37.6 | 47 | 179 | 268 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 68 | 0 | 7 | 25.8 | 7 | 29 | 108 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 132.7 | 69 | 170 | 235 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 26 | 0 | 7 | 43.3 | 3 | 8 | 26 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 628 | 510 | 60 | 53.7 | 242 | 956 | 1202 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3272 | 0 | 90 | 779.0 | 129 | 512 | 600 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 53 | 0 | 14 | 26.4 | 10 | 41 | 101 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 34 | 28 | 45 | 37.3 | 13 | 55 | 83 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 441 | 909 | 90 | 49.0 | 406 | 1225 | 1495 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 249 | 0 | 7 | 137.5 | 5 | 20 | 74 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 131 | 399 | 488 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 281 | 495 | 45 | 26.0 | 171 | 668 | 895 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 421 | 0 | 45 | 177.9 | 29 | 138 | 209 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 451 | 464 | 90 | 65.3 | 213 | 842 | 988 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 217 | 0 | 7 | 18.6 | 30 | 124 | 368 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 459 | 0 | 14 | 45.0 | 59 | 213 | 427 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 240 | 0 | 60 | 92.3 | 55 | 214 | 269 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 548 | 0 | 14 | 41.5 | 258 | 456 | 734 | 0 | — |
| ITEM-0086 | C - Slow Moving | Stockout | 0 | 30 | 14 | 0.0 | 6 | 23 | 55 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 186 | 137 | 45 | 40.0 | 58 | 273 | 412 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 669 | 379 | 14 | 33.7 | 472 | 770 | 1048 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 20 | 45 | 30 | 13.7 | 13 | 59 | 102 | 0 | 14 |
| ITEM-0092 | B - Core Products | Healthy | 610 | 1118 | 90 | 50.6 | 367 | 1466 | 1719 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 679 | 0 | 7 | 41.7 | 257 | 388 | 730 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 17 | 103 | 7 | 3.5 | 13 | 52 | 153 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 6156 | 0 | 90 | 354.7 | 658 | 2238 | 2481 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 3073 | 0 | 60 | 214.4 | 367 | 1242 | 1442 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 115 | 110 | 7 | 23.7 | 81 | 120 | 222 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 70 | 0 | 7 | 13.2 | 16 | 59 | 171 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 56 | 72 | 14 | 18.1 | 18 | 65 | 130 | 0 | — |
| ITEM-0101 | A - Top Movers | Healthy | 1046 | 675 | 60 | 86.5 | 586 | 1324 | 1493 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 111 | 59 | 45 | 57.7 | 24 | 113 | 171 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 183.4 | 276 | 758 | 869 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 259 | 310 | 45 | 36.0 | 115 | 446 | 597 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 737 | 1568 | 90 | 44.3 | 637 | 2152 | 2385 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 276 | 757 | 60 | 26.3 | 216 | 858 | 1078 | 0 | 27 |
| ITEM-0108 | C - Slow Moving | Excess | 433 | 0 | 30 | 232.0 | 53 | 111 | 167 | 0 | — |
| ITEM-0109 | B - Core Products | Reorder | 836 | 185 | 90 | 99.3 | 257 | 1024 | 1201 | 180 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 157.7 | 100 | 284 | 375 | 0 | — |
| ITEM-0111 | A - Top Movers | Reorder | 1010 | 890 | 90 | 68.4 | 562 | 1906 | 2113 | 215 | — |
| ITEM-0112 | A - Top Movers | Healthy | 223 | 1576 | 60 | 11.6 | 488 | 1656 | 1924 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 128.2 | 545 | 956 | 1081 | 0 | — |
| ITEM-0114 | C - Slow Moving | Reorder | 26 | 0 | 14 | 19.2 | 7 | 28 | 68 | 45 | — |
| ITEM-0115 | B - Core Products | Healthy | 277 | 205 | 14 | 34.3 | 186 | 308 | 477 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 56 | 50 | 45 | 36.3 | 19 | 91 | 137 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 539 | 257 | 90 | 91.5 | 180 | 716 | 840 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 79 | 255 | 30 | 13.0 | 66 | 255 | 383 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 26 | 58 | 30 | 13.9 | 16 | 74 | 130 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 194 | 0 | 7 | 16.9 | 30 | 123 | 364 | 0 | — |
| ITEM-0122 | B - Core Products | Lead-time risk | 110 | 1013 | 45 | 10.1 | 390 | 893 | 1123 | 0 | 11 |
| ITEM-0123 | B - Core Products | Reorder | 193 | 0 | 14 | 34.7 | 129 | 213 | 329 | 136 | — |
| ITEM-0124 | B - Core Products | Healthy | 127 | 209 | 14 | 13.3 | 56 | 200 | 400 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 73 | 0 | 7 | 11.4 | 18 | 70 | 204 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Excess | 748 | 0 | 30 | 171.3 | 202 | 338 | 430 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 423 | 183 | 45 | 47.4 | 140 | 551 | 738 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1621 | 623 | 90 | 239.2 | 462 | 1079 | 1222 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 301 | 0 | 14 | 50.6 | 34 | 124 | 248 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 262 | 125 | 60 | 67.2 | 64 | 302 | 419 | 0 | — |
| ITEM-0134 | C - Slow Moving | Stockout | 0 | 175 | 90 | 0.0 | 31 | 144 | 181 | 0 | 1 |
| ITEM-0135 | A - Top Movers | Excess | 3159 | 0 | 60 | 229.8 | 352 | 1191 | 1383 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 51 | 43 | 45 | 51.6 | 27 | 73 | 103 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Stockout | 0 | 245 | 14 | 0.0 | 61 | 183 | 297 | 0 | 1 |
| ITEM-0139 | A - Top Movers | Healthy | 263 | 449 | 30 | 17.8 | 196 | 655 | 861 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 591 | 1087 | 60 | 32.6 | 462 | 1567 | 1821 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1732 | 0 | 45 | 173.4 | 156 | 616 | 826 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1080 | 655 | 60 | 90.3 | 593 | 1323 | 1575 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 371 | 455 | 45 | 35.7 | 164 | 643 | 861 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 239 | 0 | 7 | 19.7 | 34 | 131 | 386 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 694 | 0 | 60 | 144.2 | 100 | 394 | 495 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 631 | 0 | 90 | 211.9 | 92 | 363 | 426 | 0 | — |
| ITEM-0148 | B - Core Products | Healthy | 921 | 0 | 14 | 77.5 | 272 | 451 | 700 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 655 | 0 | 14 | 58.4 | 232 | 401 | 636 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 437 | 0 | 60 | 107.5 | 86 | 335 | 420 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 143 | 0 | 60 | 100.5 | 24 | 111 | 154 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 217 | 0 | 14 | 29.1 | 42 | 154 | 311 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 218 | 782 | 30 | 12.2 | 236 | 790 | 1040 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 656 | 0 | 7 | 30.4 | 309 | 482 | 785 | 0 | — |
