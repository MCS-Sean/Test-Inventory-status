# Synthetic Inventory Health

**Simulation date: 2026-12-02**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 21 |
| Healthy | 103 |
| Lead-time risk | 7 |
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
| ITEM-0001 | B - Core Products | Healthy | 496 | 295 | 30 | 37.1 | 141 | 556 | 837 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 319 | 0 | 7 | 39.4 | 103 | 168 | 338 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 249 | 1107 | 60 | 16.3 | 394 | 1327 | 1541 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1693 | 0 | 45 | 407.4 | 67 | 259 | 346 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 191 | 0 | 14 | 27.7 | 41 | 145 | 290 | 0 | — |
| ITEM-0007 | C - Slow Moving | Reorder | 48 | 46 | 45 | 30.0 | 21 | 95 | 143 | 49 | — |
| ITEM-0008 | A - Top Movers | Healthy | 46 | 130 | 14 | 7.4 | 46 | 140 | 227 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 139 | 0 | 60 | 93.4 | 25 | 116 | 161 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 405 | 0 | 90 | 215.7 | 59 | 230 | 270 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1308 | 765 | 60 | 82.7 | 833 | 1799 | 2020 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1111 | 0 | 7 | 98.3 | 269 | 360 | 518 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 211 | 175 | 90 | 77.2 | 65 | 314 | 396 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 146 | 0 | 7 | 11.0 | 34 | 141 | 420 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 101 | 0 | 7 | 49.1 | 24 | 41 | 103 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 227 | 0 | 45 | 88.4 | 75 | 194 | 271 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 290 | 145 | 45 | 46.5 | 98 | 385 | 516 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 968 | 0 | 30 | 320.3 | 34 | 128 | 192 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2394 | 0 | 60 | 234.7 | 212 | 835 | 1049 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 38 | 135 | 14 | 6.7 | 34 | 119 | 238 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 513 | 0 | 60 | 563.0 | 16 | 72 | 99 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 2054 | 0 | 90 | 130.6 | 602 | 2033 | 2253 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 9 | 20 | 30 | 16.5 | 7 | 24 | 41 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 330 | 1938 | 60 | 17.0 | 1030 | 2214 | 2485 | 0 | 31 |
| ITEM-0028 | C - Slow Moving | Healthy | 108 | 0 | 30 | 54.9 | 17 | 78 | 137 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 897 | 0 | 90 | 182.6 | 150 | 597 | 701 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 29 | 0 | 7 | 45.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 975 | 0 | 14 | 206.0 | 29 | 100 | 200 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 114 | 265 | 60 | 26.4 | 69 | 332 | 462 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 136 | 75 | 45 | 40.8 | 54 | 208 | 278 | 0 | 41 |
| ITEM-0034 | C - Slow Moving | Excess | 598 | 0 | 60 | 356.4 | 62 | 165 | 215 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 233 | 0 | 14 | 21.0 | 64 | 231 | 464 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 32.2 | 108 | 162 | 303 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 95 | 0 | 14 | 25.4 | 23 | 79 | 158 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 68 | 364 | 30 | 7.8 | 93 | 364 | 548 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 517 | 320 | 30 | 35.0 | 156 | 615 | 926 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 4043 | 0 | 60 | 544.7 | 192 | 645 | 749 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 48.2 | 230 | 406 | 653 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 79 | 111 | 14 | 16.5 | 29 | 101 | 202 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 169 | 1745 | 90 | 19.7 | 496 | 1276 | 1456 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 548 | 0 | 45 | 169.5 | 40 | 189 | 286 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 80.8 | 132 | 428 | 525 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 83.0 | 117 | 282 | 363 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 320 | 765 | 60 | 40.4 | 299 | 782 | 948 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 371 | 0 | 14 | 95.1 | 110 | 169 | 251 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 51 | 0 | 45 | 76.5 | 10 | 41 | 61 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 269 | 633 | 60 | 39.2 | 276 | 695 | 840 | 0 | 40 |
| ITEM-0052 | B - Core Products | Healthy | 144 | 0 | 7 | 14.8 | 23 | 101 | 305 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 59 | 160 | 7 | 8.2 | 19 | 77 | 228 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3989 | 0 | 60 | 490.5 | 208 | 705 | 818 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 111 | 115 | 14 | 14.9 | 57 | 169 | 274 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 435 | 1960 | 90 | 24.2 | 682 | 2317 | 2569 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 851 | 305 | 30 | 96.8 | 350 | 623 | 808 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 363 | 0 | 45 | 99.0 | 59 | 228 | 305 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 77 | 110 | 14 | 15.2 | 29 | 105 | 212 | 0 | — |
| ITEM-0062 | C - Slow Moving | Stockout | 0 | 92 | 30 | 0.0 | 15 | 67 | 117 | 0 | 1 |
| ITEM-0063 | B - Core Products | Healthy | 337 | 0 | 14 | 57.3 | 34 | 123 | 246 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 457 | 160 | 60 | 91.8 | 207 | 511 | 616 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 199 | 1065 | 60 | 15.0 | 271 | 1079 | 1357 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 238 | 253 | 45 | 39.7 | 94 | 370 | 496 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 208 | 245 | 14 | 12.5 | 122 | 372 | 605 | 0 | — |
| ITEM-0068 | B - Core Products | Reorder | 173 | 0 | 30 | 41.4 | 46 | 176 | 264 | 95 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 73 | 0 | 7 | 27.4 | 7 | 29 | 109 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 132.7 | 69 | 170 | 235 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 26 | 0 | 7 | 43.3 | 3 | 8 | 26 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 650 | 510 | 60 | 55.5 | 243 | 959 | 1205 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3280 | 0 | 90 | 778.9 | 130 | 514 | 602 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 56 | 0 | 14 | 27.7 | 10 | 41 | 101 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 35 | 28 | 45 | 37.5 | 13 | 56 | 84 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 441 | 909 | 90 | 49.0 | 406 | 1225 | 1495 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 253 | 0 | 7 | 140.6 | 5 | 20 | 74 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 131 | 399 | 488 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 285 | 495 | 45 | 25.7 | 175 | 687 | 920 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 426 | 0 | 45 | 181.7 | 29 | 137 | 208 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 471 | 464 | 90 | 67.7 | 214 | 847 | 994 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 241 | 0 | 7 | 20.6 | 30 | 124 | 369 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 482 | 0 | 14 | 47.4 | 59 | 212 | 425 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 249 | 0 | 60 | 97.9 | 54 | 210 | 263 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 635 | 0 | 14 | 51.9 | 252 | 436 | 693 | 0 | — |
| ITEM-0086 | C - Slow Moving | Stockout | 0 | 30 | 14 | 0.0 | 6 | 23 | 55 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 196 | 137 | 45 | 42.4 | 57 | 270 | 409 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 669 | 379 | 14 | 33.7 | 472 | 770 | 1048 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 21 | 45 | 30 | 14.3 | 13 | 59 | 103 | 0 | 15 |
| ITEM-0092 | B - Core Products | Reorder | 632 | 853 | 90 | 51.5 | 374 | 1492 | 1750 | 265 | — |
| ITEM-0093 | B - Core Products | Healthy | 679 | 0 | 7 | 38.3 | 263 | 405 | 778 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 35 | 103 | 7 | 7.4 | 13 | 51 | 150 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 6197 | 0 | 90 | 363.3 | 647 | 2200 | 2438 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 3096 | 0 | 60 | 216.2 | 367 | 1241 | 1442 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 196 | 0 | 7 | 49.6 | 72 | 104 | 187 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 92 | 0 | 7 | 18.0 | 16 | 57 | 165 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 65 | 0 | 14 | 21.3 | 18 | 64 | 128 | 0 | — |
| ITEM-0101 | A - Top Movers | Healthy | 1046 | 675 | 60 | 86.5 | 586 | 1324 | 1493 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 115 | 0 | 45 | 60.5 | 24 | 112 | 169 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 183.4 | 276 | 758 | 869 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 287 | 160 | 45 | 40.7 | 113 | 438 | 585 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 770 | 1568 | 90 | 45.6 | 647 | 2184 | 2421 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 286 | 757 | 60 | 26.8 | 219 | 869 | 1093 | 0 | 27 |
| ITEM-0108 | C - Slow Moving | Excess | 433 | 0 | 30 | 232.0 | 53 | 111 | 167 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 866 | 185 | 90 | 105.3 | 251 | 1000 | 1172 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 157.7 | 100 | 284 | 375 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 1042 | 890 | 90 | 70.4 | 564 | 1912 | 2120 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 249 | 1576 | 60 | 13.0 | 489 | 1659 | 1927 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 118.0 | 556 | 1003 | 1138 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 30 | 0 | 14 | 22.1 | 7 | 28 | 68 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 277 | 205 | 14 | 34.2 | 186 | 308 | 478 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 59 | 50 | 45 | 38.2 | 19 | 91 | 137 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 551 | 257 | 90 | 93.6 | 181 | 717 | 841 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 95 | 255 | 30 | 15.9 | 65 | 251 | 377 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 30 | 58 | 30 | 16.2 | 16 | 74 | 130 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 224 | 0 | 7 | 19.4 | 30 | 123 | 366 | 0 | — |
| ITEM-0122 | B - Core Products | Lead-time risk | 110 | 1013 | 45 | 10.1 | 390 | 893 | 1123 | 0 | 11 |
| ITEM-0123 | B - Core Products | Healthy | 224 | 0 | 14 | 43.0 | 128 | 207 | 316 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 153 | 209 | 14 | 16.3 | 56 | 197 | 394 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 92 | 0 | 7 | 14.6 | 18 | 69 | 202 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Excess | 748 | 0 | 30 | 171.3 | 202 | 338 | 430 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 256 | 374 | 45 | 29.1 | 138 | 543 | 728 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1621 | 623 | 90 | 191.5 | 542 | 1313 | 1491 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 316 | 0 | 14 | 53.5 | 34 | 123 | 247 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 268 | 125 | 60 | 67.9 | 64 | 305 | 423 | 0 | — |
| ITEM-0134 | C - Slow Moving | Stockout | 0 | 175 | 90 | 0.0 | 30 | 141 | 177 | 0 | 1 |
| ITEM-0135 | A - Top Movers | Excess | 3187 | 0 | 60 | 231.9 | 352 | 1191 | 1383 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 51 | 43 | 45 | 51.6 | 27 | 73 | 103 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Lead-time risk | 15 | 245 | 14 | 1.9 | 60 | 180 | 292 | 0 | 2 |
| ITEM-0139 | A - Top Movers | Healthy | 291 | 449 | 30 | 19.6 | 197 | 657 | 865 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 612 | 1087 | 60 | 33.4 | 467 | 1584 | 1841 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1754 | 0 | 45 | 176.4 | 156 | 614 | 823 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1080 | 655 | 60 | 90.3 | 593 | 1323 | 1575 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 393 | 455 | 45 | 37.8 | 164 | 642 | 861 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 269 | 0 | 7 | 22.4 | 34 | 131 | 383 | 0 | — |
| ITEM-0145 | B - Core Products | Excess | 716 | 0 | 60 | 154.5 | 96 | 379 | 476 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Excess | 638 | 0 | 90 | 215.1 | 92 | 362 | 425 | 0 | — |
| ITEM-0148 | B - Core Products | Healthy | 921 | 0 | 14 | 77.5 | 272 | 451 | 700 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 655 | 0 | 14 | 58.4 | 232 | 401 | 636 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 448 | 0 | 60 | 111.7 | 84 | 329 | 413 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 148 | 0 | 60 | 106.6 | 24 | 109 | 151 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 231 | 0 | 14 | 31.0 | 42 | 154 | 310 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 251 | 782 | 30 | 13.9 | 238 | 796 | 1048 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 846 | 0 | 7 | 39.7 | 315 | 486 | 784 | 0 | — |
