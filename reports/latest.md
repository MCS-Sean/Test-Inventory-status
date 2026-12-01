# Synthetic Inventory Health

**Simulation date: 2026-12-01**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 22 |
| Healthy | 103 |
| Lead-time risk | 8 |
| Reorder | 2 |
| Stockout | 3 |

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
| ITEM-0001 | B - Core Products | Healthy | 201 | 597 | 30 | 15.0 | 141 | 556 | 836 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 319 | 0 | 7 | 39.4 | 103 | 168 | 338 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 263 | 1107 | 60 | 17.3 | 392 | 1318 | 1531 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1699 | 0 | 45 | 412.2 | 67 | 257 | 344 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 195 | 0 | 14 | 28.0 | 41 | 146 | 292 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 52 | 46 | 45 | 33.2 | 20 | 93 | 140 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 61 | 130 | 14 | 10.0 | 45 | 137 | 222 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 141 | 0 | 60 | 94.7 | 25 | 116 | 161 | 0 | — |
| ITEM-0010 | B - Core Products | Excess | 408 | 0 | 90 | 219.9 | 58 | 227 | 266 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1422 | 765 | 60 | 97.7 | 802 | 1690 | 1894 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1111 | 0 | 7 | 98.3 | 269 | 360 | 518 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 215 | 175 | 90 | 79.0 | 64 | 312 | 394 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 154 | 0 | 7 | 11.5 | 34 | 141 | 422 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 101 | 0 | 7 | 49.1 | 24 | 41 | 103 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 227 | 0 | 45 | 88.4 | 75 | 194 | 271 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 141 | 300 | 45 | 22.6 | 98 | 386 | 517 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 972 | 0 | 30 | 325.2 | 34 | 127 | 190 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2406 | 0 | 60 | 235.4 | 213 | 837 | 1052 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 44 | 135 | 14 | 7.8 | 33 | 118 | 236 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 514 | 0 | 60 | 564.1 | 16 | 72 | 99 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 2084 | 0 | 90 | 132.6 | 602 | 2032 | 2252 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 9 | 20 | 30 | 16.5 | 7 | 24 | 41 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 330 | 1938 | 60 | 17.0 | 1030 | 2214 | 2485 | 0 | 31 |
| ITEM-0028 | C - Slow Moving | Healthy | 112 | 0 | 30 | 57.6 | 17 | 78 | 136 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 899 | 0 | 90 | 181.8 | 151 | 601 | 705 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 29 | 0 | 7 | 45.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 984 | 0 | 14 | 209.4 | 28 | 99 | 198 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 119 | 265 | 60 | 27.7 | 69 | 331 | 460 | 0 | — |
| ITEM-0033 | B - Core Products | Healthy | 141 | 75 | 45 | 43.0 | 53 | 204 | 273 | 0 | — |
| ITEM-0034 | C - Slow Moving | Excess | 598 | 0 | 60 | 356.4 | 62 | 165 | 215 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 239 | 0 | 14 | 21.5 | 64 | 231 | 465 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 32.2 | 108 | 162 | 303 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 100 | 0 | 14 | 26.5 | 23 | 80 | 159 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 78 | 364 | 30 | 9.0 | 92 | 360 | 541 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 533 | 320 | 30 | 36.1 | 156 | 614 | 924 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 4054 | 0 | 60 | 551.1 | 190 | 639 | 742 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 46.1 | 232 | 416 | 674 | 0 | — |
| ITEM-0042 | B - Core Products | Lead-time risk | 88 | 0 | 14 | 18.7 | 29 | 100 | 199 | 111 | 19 |
| ITEM-0043 | B - Core Products | Healthy | 169 | 1745 | 90 | 19.7 | 496 | 1276 | 1456 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 551 | 0 | 45 | 168.7 | 40 | 191 | 289 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 80.8 | 132 | 428 | 525 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 83.0 | 117 | 282 | 363 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 320 | 765 | 60 | 40.4 | 299 | 782 | 948 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 371 | 0 | 14 | 81.6 | 117 | 186 | 281 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 51 | 0 | 45 | 76.5 | 10 | 41 | 61 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 269 | 633 | 60 | 38.9 | 276 | 699 | 844 | 0 | 39 |
| ITEM-0052 | B - Core Products | Healthy | 153 | 0 | 7 | 15.7 | 23 | 101 | 306 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 65 | 160 | 7 | 9.0 | 20 | 78 | 230 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 4003 | 0 | 60 | 493.5 | 207 | 702 | 816 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 121 | 115 | 14 | 16.3 | 57 | 169 | 273 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 452 | 1960 | 90 | 25.0 | 687 | 2335 | 2588 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 851 | 305 | 30 | 75.8 | 410 | 758 | 994 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 365 | 0 | 45 | 98.4 | 59 | 230 | 308 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 82 | 110 | 14 | 16.1 | 29 | 106 | 213 | 0 | — |
| ITEM-0062 | C - Slow Moving | Stockout | 0 | 92 | 30 | 0.0 | 15 | 66 | 116 | 0 | 1 |
| ITEM-0063 | B - Core Products | Healthy | 344 | 0 | 14 | 59.1 | 34 | 122 | 244 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 457 | 160 | 60 | 91.8 | 207 | 511 | 616 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 212 | 1065 | 60 | 16.1 | 270 | 1074 | 1351 | 0 | — |
| ITEM-0066 | B - Core Products | Reorder | 113 | 252 | 45 | 18.8 | 94 | 371 | 497 | 132 | — |
| ITEM-0067 | A - Top Movers | Healthy | 222 | 245 | 14 | 13.3 | 122 | 373 | 607 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 179 | 0 | 30 | 43.3 | 46 | 175 | 261 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 74 | 0 | 7 | 27.6 | 7 | 29 | 109 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 132.7 | 69 | 170 | 235 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 26 | 0 | 7 | 42.5 | 3 | 8 | 27 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 662 | 510 | 60 | 56.4 | 243 | 959 | 1206 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3290 | 0 | 90 | 796.0 | 127 | 504 | 590 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 58 | 0 | 14 | 28.5 | 10 | 41 | 102 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 35 | 28 | 45 | 37.5 | 13 | 56 | 84 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 441 | 909 | 90 | 49.0 | 406 | 1225 | 1495 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 255 | 0 | 7 | 141.7 | 5 | 20 | 74 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 131 | 399 | 488 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 293 | 495 | 45 | 26.2 | 176 | 690 | 925 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 429 | 0 | 45 | 183.9 | 29 | 137 | 207 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 478 | 464 | 90 | 68.7 | 214 | 847 | 994 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 259 | 0 | 7 | 22.2 | 30 | 124 | 369 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 494 | 0 | 14 | 48.4 | 59 | 212 | 427 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 255 | 0 | 60 | 102.9 | 52 | 204 | 256 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 635 | 0 | 14 | 48.5 | 257 | 454 | 729 | 0 | — |
| ITEM-0086 | C - Slow Moving | Lead-time risk | 1 | 30 | 14 | 0.9 | 6 | 22 | 54 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 199 | 137 | 45 | 42.9 | 57 | 271 | 410 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 669 | 379 | 14 | 33.7 | 472 | 770 | 1048 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 22 | 45 | 30 | 14.9 | 13 | 59 | 104 | 0 | 15 |
| ITEM-0092 | B - Core Products | Healthy | 640 | 853 | 90 | 52.4 | 372 | 1485 | 1741 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 679 | 0 | 7 | 38.3 | 263 | 405 | 778 | 0 | — |
| ITEM-0094 | B - Core Products | Reorder | 45 | 0 | 7 | 9.6 | 12 | 50 | 148 | 103 | — |
| ITEM-0095 | A - Top Movers | Excess | 6204 | 0 | 90 | 360.5 | 653 | 2220 | 2461 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 3115 | 0 | 60 | 219.4 | 364 | 1231 | 1429 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 196 | 0 | 7 | 49.6 | 72 | 104 | 187 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 105 | 0 | 7 | 20.9 | 15 | 56 | 161 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 71 | 0 | 14 | 23.5 | 18 | 64 | 127 | 0 | — |
| ITEM-0101 | A - Top Movers | Healthy | 1046 | 675 | 60 | 86.5 | 586 | 1324 | 1493 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 119 | 0 | 45 | 63.4 | 24 | 111 | 167 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 183.4 | 276 | 758 | 869 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 293 | 160 | 45 | 41.5 | 114 | 439 | 587 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 797 | 1568 | 90 | 47.2 | 647 | 2185 | 2422 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 295 | 757 | 60 | 27.3 | 222 | 882 | 1109 | 0 | 28 |
| ITEM-0108 | C - Slow Moving | Excess | 433 | 0 | 30 | 232.0 | 53 | 111 | 167 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 866 | 185 | 90 | 103.1 | 256 | 1021 | 1197 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 157.7 | 100 | 284 | 375 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 1054 | 890 | 90 | 71.1 | 564 | 1914 | 2122 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 266 | 1576 | 60 | 13.9 | 488 | 1657 | 1925 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 118.0 | 556 | 1003 | 1138 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 31 | 0 | 14 | 22.7 | 7 | 28 | 69 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 277 | 205 | 14 | 33.8 | 186 | 309 | 481 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 61 | 50 | 45 | 39.8 | 19 | 90 | 136 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 557 | 257 | 90 | 94.8 | 180 | 715 | 839 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 97 | 255 | 30 | 16.2 | 65 | 251 | 377 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 32 | 58 | 30 | 17.2 | 16 | 74 | 130 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 233 | 0 | 7 | 20.1 | 30 | 123 | 367 | 0 | — |
| ITEM-0122 | B - Core Products | Lead-time risk | 110 | 1013 | 45 | 10.1 | 390 | 893 | 1123 | 0 | 11 |
| ITEM-0123 | B - Core Products | Healthy | 224 | 0 | 14 | 43.0 | 128 | 207 | 316 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 158 | 209 | 14 | 16.9 | 56 | 196 | 392 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 105 | 0 | 7 | 17.0 | 17 | 67 | 197 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Excess | 748 | 0 | 30 | 171.3 | 202 | 338 | 430 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 266 | 374 | 45 | 30.3 | 138 | 543 | 727 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1621 | 623 | 90 | 191.5 | 542 | 1313 | 1491 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 322 | 0 | 14 | 54.9 | 34 | 122 | 246 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 144 | 255 | 60 | 36.7 | 64 | 304 | 421 | 0 | — |
| ITEM-0134 | C - Slow Moving | Stockout | 0 | 175 | 90 | 0.0 | 30 | 140 | 176 | 0 | 1 |
| ITEM-0135 | A - Top Movers | Excess | 3199 | 0 | 60 | 232.7 | 352 | 1191 | 1383 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 51 | 43 | 45 | 51.6 | 27 | 73 | 103 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Lead-time risk | 23 | 245 | 14 | 2.9 | 60 | 180 | 292 | 0 | 3 |
| ITEM-0139 | A - Top Movers | Healthy | 297 | 449 | 30 | 19.8 | 198 | 663 | 872 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 627 | 1087 | 60 | 34.1 | 470 | 1594 | 1851 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1768 | 0 | 45 | 178.4 | 155 | 611 | 820 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1080 | 655 | 60 | 80.1 | 628 | 1451 | 1734 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 401 | 455 | 45 | 38.5 | 164 | 644 | 863 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 277 | 0 | 7 | 23.0 | 34 | 131 | 384 | 0 | — |
| ITEM-0145 | B - Core Products | Excess | 723 | 0 | 60 | 156.8 | 96 | 378 | 475 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Excess | 643 | 0 | 90 | 218.4 | 91 | 359 | 421 | 0 | — |
| ITEM-0148 | B - Core Products | Healthy | 921 | 0 | 14 | 77.5 | 272 | 451 | 700 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 655 | 0 | 14 | 58.4 | 232 | 401 | 636 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 452 | 0 | 60 | 112.7 | 84 | 329 | 413 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 150 | 0 | 60 | 108.0 | 24 | 109 | 151 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 236 | 0 | 14 | 31.4 | 43 | 156 | 314 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 264 | 782 | 30 | 14.5 | 240 | 804 | 1059 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 475 | 371 | 7 | 22.3 | 315 | 486 | 784 | 0 | — |
