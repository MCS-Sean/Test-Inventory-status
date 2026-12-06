# Synthetic Inventory Health

**Simulation date: 2026-12-06**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 18 |
| Healthy | 107 |
| Lead-time risk | 6 |
| Reorder | 3 |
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
| ITEM-0001 | B - Core Products | Healthy | 454 | 295 | 30 | 34.0 | 140 | 554 | 834 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 258 | 0 | 7 | 29.4 | 106 | 177 | 361 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Reorder | 413 | 887 | 60 | 27.5 | 387 | 1305 | 1516 | 216 | — |
| ITEM-0005 | B - Core Products | Excess | 1663 | 0 | 45 | 388.8 | 69 | 266 | 356 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 165 | 0 | 14 | 23.9 | 41 | 145 | 290 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 44 | 95 | 45 | 27.5 | 20 | 94 | 142 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 22 | 130 | 14 | 3.5 | 46 | 140 | 227 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 132 | 0 | 60 | 89.3 | 25 | 116 | 160 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 395 | 0 | 90 | 207.9 | 59 | 232 | 272 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1308 | 765 | 60 | 82.7 | 833 | 1799 | 2020 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1111 | 0 | 7 | 130.2 | 226 | 295 | 414 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 197 | 175 | 90 | 71.5 | 65 | 316 | 399 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 77 | 310 | 7 | 5.8 | 35 | 142 | 423 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 92 | 0 | 7 | 42.7 | 24 | 42 | 106 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 69.8 | 79 | 211 | 297 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 264 | 145 | 45 | 42.0 | 99 | 389 | 521 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 941 | 0 | 30 | 289.0 | 37 | 138 | 207 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2345 | 0 | 60 | 230.2 | 212 | 834 | 1048 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 126 | 0 | 14 | 21.2 | 36 | 125 | 250 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 509 | 0 | 60 | 551.9 | 17 | 74 | 101 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1979 | 235 | 90 | 124.6 | 608 | 2053 | 2276 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 26 | 0 | 30 | 45.0 | 7 | 25 | 43 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 193 | 2443 | 60 | 9.2 | 1066 | 2343 | 2636 | 0 | 10 |
| ITEM-0028 | C - Slow Moving | Healthy | 97 | 0 | 30 | 47.7 | 18 | 82 | 143 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 860 | 0 | 90 | 168.3 | 157 | 623 | 730 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 12 | 30 | 7 | 15.4 | 9 | 16 | 39 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 937 | 0 | 14 | 191.7 | 30 | 104 | 206 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 99 | 265 | 60 | 22.9 | 69 | 333 | 463 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 114 | 155 | 45 | 33.5 | 56 | 213 | 284 | 0 | 34 |
| ITEM-0034 | C - Slow Moving | Excess | 574 | 0 | 60 | 349.1 | 61 | 162 | 211 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 195 | 245 | 14 | 17.6 | 64 | 231 | 464 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 39.9 | 98 | 142 | 255 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 72 | 80 | 14 | 18.9 | 23 | 81 | 161 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 220 | 181 | 30 | 25.2 | 93 | 364 | 548 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 467 | 320 | 30 | 31.4 | 157 | 619 | 931 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3979 | 0 | 60 | 512.3 | 203 | 677 | 786 | 0 | — |
| ITEM-0041 | A - Top Movers | Healthy | 565 | 0 | 14 | 48.2 | 286 | 462 | 627 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 50 | 111 | 14 | 10.2 | 29 | 103 | 205 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 169 | 1745 | 90 | 19.7 | 496 | 1276 | 1456 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 537 | 0 | 45 | 167.2 | 40 | 188 | 285 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 80.8 | 132 | 428 | 525 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 83.0 | 117 | 282 | 363 | 0 | — |
| ITEM-0047 | C - Slow Moving | Healthy | 319 | 765 | 60 | 41.8 | 229 | 695 | 924 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 310 | 0 | 14 | 67.7 | 115 | 184 | 280 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 45 | 0 | 45 | 63.3 | 11 | 44 | 66 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 213 | 633 | 60 | 28.4 | 290 | 747 | 905 | 0 | 29 |
| ITEM-0052 | B - Core Products | Healthy | 109 | 0 | 7 | 11.2 | 23 | 101 | 304 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 39 | 160 | 7 | 5.4 | 20 | 79 | 232 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3934 | 0 | 60 | 467.7 | 215 | 729 | 846 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 72 | 115 | 14 | 9.4 | 58 | 173 | 280 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 364 | 1960 | 90 | 20.3 | 681 | 2313 | 2564 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 56.5 | 410 | 758 | 993 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 336 | 0 | 45 | 88.2 | 61 | 237 | 317 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 59 | 110 | 14 | 11.8 | 29 | 104 | 209 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 35 | 49 | 30 | 20.7 | 15 | 68 | 119 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 307 | 0 | 14 | 51.6 | 35 | 125 | 249 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 359 | 325 | 60 | 62.1 | 233 | 586 | 707 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 153 | 1065 | 60 | 11.7 | 267 | 1063 | 1336 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 213 | 253 | 45 | 35.9 | 93 | 366 | 491 | 0 | — |
| ITEM-0067 | A - Top Movers | Reorder | 125 | 245 | 14 | 7.5 | 122 | 372 | 606 | 240 | — |
| ITEM-0068 | B - Core Products | Healthy | 148 | 95 | 30 | 34.4 | 47 | 181 | 271 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 63 | 0 | 7 | 24.1 | 6 | 27 | 106 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 132.7 | 69 | 170 | 235 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 25 | 0 | 7 | 41.7 | 3 | 8 | 26 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 615 | 510 | 60 | 53.0 | 241 | 949 | 1193 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3259 | 0 | 90 | 767.8 | 131 | 518 | 607 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 51 | 0 | 14 | 25.5 | 10 | 40 | 100 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 33 | 28 | 45 | 37.1 | 13 | 54 | 81 | 0 | — |
| ITEM-0076 | B - Core Products | Healthy | 441 | 909 | 90 | 49.0 | 523 | 1342 | 1531 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 241 | 0 | 7 | 130.7 | 5 | 20 | 76 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 142 | 446 | 546 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 256 | 495 | 45 | 23.6 | 171 | 670 | 897 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 416 | 0 | 45 | 175.8 | 29 | 138 | 209 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 435 | 464 | 90 | 63.7 | 210 | 832 | 976 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 192 | 0 | 7 | 16.4 | 30 | 124 | 369 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 431 | 0 | 14 | 41.8 | 60 | 215 | 431 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 233 | 0 | 60 | 88.5 | 56 | 217 | 272 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 548 | 0 | 14 | 41.5 | 258 | 456 | 734 | 0 | — |
| ITEM-0086 | C - Slow Moving | Stockout | 0 | 30 | 14 | 0.0 | 6 | 23 | 55 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 173 | 137 | 45 | 36.8 | 58 | 275 | 416 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 490 | 379 | 14 | 22.4 | 493 | 821 | 1127 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 18 | 45 | 30 | 12.6 | 13 | 58 | 101 | 0 | 13 |
| ITEM-0092 | B - Core Products | Healthy | 587 | 1118 | 90 | 48.8 | 366 | 1462 | 1714 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 646 | 0 | 7 | 38.8 | 257 | 391 | 741 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 99 | 0 | 7 | 20.2 | 14 | 54 | 157 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 6102 | 0 | 90 | 351.4 | 658 | 2239 | 2482 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 3041 | 0 | 60 | 212.8 | 366 | 1238 | 1438 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 115 | 110 | 7 | 23.7 | 81 | 120 | 222 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Reorder | 53 | 0 | 7 | 9.8 | 17 | 61 | 175 | 125 | — |
| ITEM-0100 | B - Core Products | Healthy | 51 | 72 | 14 | 16.5 | 19 | 66 | 131 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 90.1 | 465 | 1174 | 1418 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 105 | 59 | 45 | 53.4 | 25 | 116 | 175 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 213.4 | 243 | 657 | 752 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 248 | 310 | 45 | 34.4 | 115 | 447 | 598 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 680 | 1568 | 90 | 40.4 | 645 | 2175 | 2411 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 249 | 757 | 60 | 23.6 | 217 | 861 | 1082 | 0 | 24 |
| ITEM-0108 | C - Slow Moving | Excess | 409 | 0 | 30 | 191.7 | 56 | 123 | 187 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 815 | 365 | 90 | 96.6 | 258 | 1026 | 1203 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 178.9 | 92 | 254 | 334 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 985 | 1105 | 90 | 68.2 | 550 | 1865 | 2067 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 188 | 1576 | 60 | 9.8 | 488 | 1656 | 1923 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 128.2 | 545 | 956 | 1081 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 22 | 45 | 14 | 16.1 | 7 | 28 | 69 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 277 | 205 | 14 | 34.3 | 186 | 308 | 477 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 55 | 50 | 45 | 36.1 | 19 | 90 | 135 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 527 | 257 | 90 | 89.8 | 180 | 714 | 838 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 66 | 255 | 30 | 10.9 | 66 | 255 | 383 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 23 | 58 | 30 | 12.3 | 16 | 74 | 130 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 160 | 0 | 7 | 13.8 | 31 | 124 | 368 | 0 | — |
| ITEM-0122 | B - Core Products | Lead-time risk | 110 | 1013 | 45 | 10.1 | 390 | 893 | 1123 | 0 | 11 |
| ITEM-0123 | B - Core Products | Healthy | 193 | 136 | 14 | 34.7 | 129 | 213 | 329 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 111 | 209 | 14 | 11.7 | 56 | 199 | 398 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 52 | 139 | 7 | 7.9 | 18 | 71 | 209 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 408 | 183 | 45 | 46.2 | 139 | 545 | 731 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1621 | 623 | 90 | 260.1 | 450 | 1018 | 1149 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 291 | 0 | 14 | 49.1 | 34 | 123 | 248 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 252 | 125 | 60 | 64.1 | 64 | 304 | 422 | 0 | — |
| ITEM-0134 | C - Slow Moving | Stockout | 0 | 175 | 90 | 0.0 | 30 | 141 | 177 | 0 | 1 |
| ITEM-0135 | A - Top Movers | Excess | 3132 | 0 | 60 | 228.4 | 351 | 1188 | 1380 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 51 | 43 | 45 | 51.6 | 27 | 73 | 103 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Stockout | 0 | 245 | 14 | 0.0 | 61 | 186 | 303 | 0 | 1 |
| ITEM-0139 | A - Top Movers | Healthy | 483 | 211 | 30 | 32.8 | 196 | 654 | 860 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 564 | 1087 | 60 | 31.4 | 459 | 1556 | 1808 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1715 | 0 | 45 | 172.7 | 155 | 612 | 821 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 116.6 | 593 | 1323 | 1575 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 355 | 455 | 45 | 34.7 | 162 | 634 | 849 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 217 | 0 | 7 | 18.1 | 33 | 129 | 381 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 681 | 0 | 60 | 139.6 | 102 | 400 | 502 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 625 | 0 | 90 | 209.9 | 92 | 363 | 426 | 0 | — |
| ITEM-0148 | B - Core Products | Healthy | 921 | 0 | 14 | 86.2 | 263 | 424 | 648 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 655 | 0 | 14 | 68.3 | 212 | 356 | 558 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 425 | 0 | 60 | 104.2 | 86 | 335 | 421 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 138 | 0 | 60 | 97.0 | 24 | 111 | 154 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 203 | 0 | 14 | 27.2 | 42 | 154 | 311 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 182 | 782 | 30 | 10.3 | 232 | 778 | 1025 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 656 | 0 | 7 | 30.4 | 309 | 482 | 785 | 0 | — |
