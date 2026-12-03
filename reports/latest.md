# Synthetic Inventory Health

**Simulation date: 2026-12-03**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 97 |
| Lead-time risk | 10 |
| Reorder | 7 |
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
| ITEM-0001 | B - Core Products | Healthy | 485 | 295 | 30 | 36.3 | 141 | 556 | 837 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 258 | 0 | 7 | 29.4 | 106 | 177 | 361 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 456 | 887 | 60 | 29.9 | 393 | 1323 | 1537 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1688 | 0 | 45 | 406.2 | 67 | 259 | 346 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 184 | 0 | 14 | 26.5 | 41 | 146 | 292 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 47 | 95 | 45 | 29.8 | 20 | 93 | 140 | 0 | — |
| ITEM-0008 | A - Top Movers | Lead-time risk | 33 | 130 | 14 | 5.2 | 47 | 142 | 231 | 0 | 6 |
| ITEM-0009 | C - Slow Moving | Healthy | 138 | 0 | 60 | 93.4 | 25 | 116 | 160 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 403 | 0 | 90 | 214.6 | 59 | 230 | 270 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1308 | 765 | 60 | 82.7 | 833 | 1799 | 2020 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1111 | 0 | 7 | 98.3 | 269 | 360 | 518 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 207 | 175 | 90 | 75.1 | 65 | 316 | 399 | 0 | — |
| ITEM-0014 | B - Core Products | Lead-time risk | 119 | 0 | 7 | 8.9 | 35 | 143 | 425 | 310 | 9 |
| ITEM-0015 | C - Slow Moving | Healthy | 101 | 0 | 7 | 49.1 | 24 | 41 | 103 | 0 | — |
| ITEM-0016 | C - Slow Moving | Reorder | 200 | 0 | 45 | 69.8 | 79 | 211 | 297 | 100 | — |
| ITEM-0017 | B - Core Products | Healthy | 281 | 145 | 45 | 44.8 | 98 | 387 | 518 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 961 | 0 | 30 | 313.4 | 35 | 131 | 195 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2377 | 0 | 60 | 230.3 | 215 | 845 | 1062 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 35 | 135 | 14 | 6.2 | 33 | 118 | 236 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 512 | 0 | 60 | 562.0 | 16 | 72 | 99 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Reorder | 2031 | 0 | 90 | 128.5 | 605 | 2043 | 2264 | 235 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 9 | 20 | 30 | 16.5 | 7 | 24 | 41 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 330 | 1938 | 60 | 17.0 | 1030 | 2214 | 2485 | 0 | 31 |
| ITEM-0028 | C - Slow Moving | Healthy | 106 | 0 | 30 | 53.6 | 17 | 79 | 138 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 889 | 0 | 90 | 179.0 | 152 | 604 | 709 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 24 | 0 | 7 | 37.2 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 964 | 0 | 14 | 201.3 | 29 | 101 | 202 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 107 | 265 | 60 | 24.6 | 69 | 335 | 465 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 135 | 75 | 45 | 40.8 | 54 | 207 | 276 | 0 | 41 |
| ITEM-0034 | C - Slow Moving | Excess | 598 | 0 | 60 | 356.4 | 62 | 165 | 215 | 0 | — |
| ITEM-0035 | B - Core Products | Reorder | 222 | 0 | 14 | 19.9 | 64 | 232 | 466 | 245 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 33.2 | 107 | 159 | 296 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 90 | 0 | 14 | 24.3 | 22 | 78 | 156 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 240 | 181 | 30 | 27.5 | 93 | 364 | 547 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 510 | 320 | 30 | 34.6 | 156 | 614 | 923 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 4030 | 0 | 60 | 540.5 | 192 | 647 | 752 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 48.2 | 230 | 406 | 653 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 73 | 111 | 14 | 15.2 | 29 | 102 | 203 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 169 | 1745 | 90 | 19.7 | 496 | 1276 | 1456 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 543 | 0 | 45 | 166.2 | 40 | 191 | 289 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 80.8 | 132 | 428 | 525 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 83.0 | 117 | 282 | 363 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 319 | 765 | 60 | 40.3 | 299 | 783 | 949 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 358 | 0 | 14 | 88.5 | 111 | 172 | 257 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 50 | 0 | 45 | 75.0 | 10 | 41 | 61 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 269 | 633 | 60 | 39.2 | 276 | 695 | 840 | 0 | 40 |
| ITEM-0052 | B - Core Products | Healthy | 144 | 0 | 7 | 15.0 | 23 | 100 | 301 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 53 | 160 | 7 | 7.3 | 19 | 77 | 229 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3972 | 0 | 60 | 481.1 | 211 | 715 | 831 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 95 | 115 | 14 | 12.6 | 58 | 171 | 276 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 431 | 1960 | 90 | 24.1 | 680 | 2310 | 2561 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 56.5 | 410 | 758 | 993 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 354 | 0 | 45 | 94.8 | 60 | 232 | 311 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 70 | 110 | 14 | 13.8 | 29 | 106 | 212 | 0 | — |
| ITEM-0062 | C - Slow Moving | Stockout | 0 | 92 | 30 | 0.0 | 15 | 67 | 117 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 330 | 0 | 14 | 56.3 | 34 | 122 | 246 | 0 | — |
| ITEM-0064 | B - Core Products | Reorder | 385 | 160 | 60 | 66.6 | 233 | 586 | 707 | 165 | — |
| ITEM-0065 | B - Core Products | Healthy | 190 | 1065 | 60 | 14.4 | 270 | 1073 | 1349 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 232 | 253 | 45 | 38.9 | 93 | 368 | 493 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 180 | 245 | 14 | 10.8 | 122 | 372 | 604 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 166 | 95 | 30 | 39.5 | 46 | 177 | 265 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 69 | 0 | 7 | 25.8 | 7 | 29 | 109 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 132.7 | 69 | 170 | 235 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 26 | 0 | 7 | 43.3 | 3 | 8 | 26 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 636 | 510 | 60 | 54.2 | 243 | 959 | 1206 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3278 | 0 | 90 | 784.6 | 129 | 510 | 597 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 55 | 0 | 14 | 27.3 | 10 | 41 | 101 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 34 | 28 | 45 | 36.4 | 13 | 56 | 84 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 441 | 909 | 90 | 49.0 | 406 | 1225 | 1495 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 252 | 0 | 7 | 140.9 | 5 | 20 | 73 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 131 | 399 | 488 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 281 | 495 | 45 | 25.7 | 172 | 675 | 904 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 424 | 0 | 45 | 180.9 | 29 | 137 | 208 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 459 | 464 | 90 | 66.0 | 214 | 847 | 994 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 225 | 0 | 7 | 19.3 | 30 | 124 | 369 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 467 | 0 | 14 | 45.7 | 59 | 213 | 427 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 246 | 0 | 60 | 96.7 | 54 | 210 | 263 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 635 | 0 | 14 | 51.9 | 252 | 436 | 693 | 0 | — |
| ITEM-0086 | C - Slow Moving | Stockout | 0 | 30 | 14 | 0.0 | 6 | 23 | 55 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 192 | 137 | 45 | 41.5 | 57 | 270 | 409 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 669 | 379 | 14 | 33.7 | 472 | 770 | 1048 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 21 | 45 | 30 | 14.3 | 13 | 59 | 103 | 0 | 15 |
| ITEM-0092 | B - Core Products | Healthy | 622 | 1118 | 90 | 51.3 | 369 | 1474 | 1728 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 679 | 0 | 7 | 38.3 | 263 | 405 | 778 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 29 | 103 | 7 | 6.1 | 13 | 51 | 150 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 6178 | 0 | 90 | 358.7 | 653 | 2221 | 2462 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 3084 | 0 | 60 | 214.5 | 368 | 1246 | 1447 | 0 | — |
| ITEM-0097 | B - Core Products | Reorder | 115 | 0 | 7 | 23.7 | 81 | 120 | 222 | 110 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 82 | 0 | 7 | 15.8 | 16 | 58 | 167 | 0 | — |
| ITEM-0100 | B - Core Products | Lead-time risk | 58 | 0 | 14 | 18.6 | 18 | 65 | 130 | 72 | 19 |
| ITEM-0101 | A - Top Movers | Healthy | 1046 | 675 | 60 | 86.5 | 586 | 1324 | 1493 | 0 | — |
| ITEM-0102 | C - Slow Moving | Reorder | 112 | 0 | 45 | 58.3 | 24 | 113 | 171 | 59 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 183.4 | 276 | 758 | 869 | 0 | — |
| ITEM-0105 | B - Core Products | Reorder | 275 | 160 | 45 | 39.2 | 113 | 436 | 583 | 150 | — |
| ITEM-0106 | A - Top Movers | Healthy | 760 | 1568 | 90 | 45.2 | 644 | 2174 | 2410 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 279 | 757 | 60 | 26.2 | 218 | 868 | 1091 | 0 | 27 |
| ITEM-0108 | C - Slow Moving | Excess | 433 | 0 | 30 | 232.0 | 53 | 111 | 167 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 853 | 185 | 90 | 102.9 | 253 | 1008 | 1182 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 157.7 | 100 | 284 | 375 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 1032 | 890 | 90 | 70.0 | 561 | 1903 | 2110 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 231 | 1576 | 60 | 12.1 | 488 | 1656 | 1923 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 128.2 | 545 | 956 | 1081 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 29 | 0 | 14 | 21.6 | 7 | 28 | 68 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 277 | 205 | 14 | 34.2 | 186 | 308 | 478 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 58 | 50 | 45 | 37.6 | 19 | 91 | 137 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 544 | 257 | 90 | 92.9 | 180 | 713 | 836 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 86 | 255 | 30 | 14.2 | 65 | 253 | 380 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 28 | 58 | 30 | 15.0 | 16 | 74 | 130 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 217 | 0 | 7 | 18.9 | 30 | 122 | 364 | 0 | — |
| ITEM-0122 | B - Core Products | Lead-time risk | 110 | 1013 | 45 | 10.1 | 390 | 893 | 1123 | 0 | 11 |
| ITEM-0123 | B - Core Products | Healthy | 224 | 0 | 14 | 43.0 | 128 | 207 | 316 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 141 | 209 | 14 | 14.9 | 56 | 199 | 398 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 83 | 0 | 7 | 13.1 | 18 | 69 | 202 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Excess | 748 | 0 | 30 | 171.3 | 202 | 338 | 430 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 433 | 183 | 45 | 48.9 | 139 | 547 | 733 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1621 | 623 | 90 | 191.5 | 542 | 1313 | 1491 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 308 | 0 | 14 | 51.9 | 34 | 123 | 248 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 265 | 125 | 60 | 67.4 | 64 | 304 | 422 | 0 | — |
| ITEM-0134 | C - Slow Moving | Stockout | 0 | 175 | 90 | 0.0 | 30 | 141 | 177 | 0 | 1 |
| ITEM-0135 | A - Top Movers | Excess | 3174 | 0 | 60 | 231.3 | 351 | 1189 | 1381 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 51 | 43 | 45 | 51.6 | 27 | 73 | 103 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Lead-time risk | 6 | 245 | 14 | 0.7 | 60 | 181 | 294 | 0 | 1 |
| ITEM-0139 | A - Top Movers | Healthy | 277 | 449 | 30 | 18.7 | 196 | 655 | 862 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 592 | 1087 | 60 | 32.0 | 471 | 1599 | 1858 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1742 | 0 | 45 | 175.0 | 156 | 614 | 824 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1080 | 655 | 60 | 90.3 | 593 | 1323 | 1575 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 385 | 455 | 45 | 37.3 | 163 | 639 | 856 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 259 | 0 | 7 | 21.6 | 34 | 131 | 383 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 705 | 0 | 60 | 150.0 | 98 | 385 | 484 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Excess | 636 | 0 | 90 | 216.0 | 91 | 359 | 421 | 0 | — |
| ITEM-0148 | B - Core Products | Healthy | 921 | 0 | 14 | 77.5 | 272 | 451 | 700 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 655 | 0 | 14 | 58.4 | 232 | 401 | 636 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 443 | 0 | 60 | 109.8 | 85 | 332 | 416 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 145 | 0 | 60 | 102.0 | 24 | 111 | 154 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 225 | 0 | 14 | 30.5 | 42 | 153 | 308 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 239 | 782 | 30 | 13.3 | 237 | 793 | 1044 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 758 | 0 | 7 | 37.0 | 305 | 469 | 756 | 0 | — |
