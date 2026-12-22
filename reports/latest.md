# Synthetic Inventory Health

**Simulation date: 2026-12-22**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 97 |
| Lead-time risk | 11 |
| Reorder | 6 |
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
| ITEM-0001 | B - Core Products | Reorder | 547 | 0 | 30 | 41.5 | 140 | 549 | 826 | 279 | — |
| ITEM-0002 | B - Core Products | Healthy | 357 | 0 | 7 | 43.8 | 105 | 171 | 342 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 631 | 870 | 60 | 42.5 | 381 | 1287 | 1495 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1541 | 0 | 45 | 308.2 | 81 | 311 | 416 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 171 | 0 | 14 | 23.1 | 43 | 155 | 310 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 18 | 95 | 45 | 11.1 | 21 | 96 | 145 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 106 | 155 | 14 | 15.6 | 51 | 153 | 248 | 0 | — |
| ITEM-0009 | C - Slow Moving | Lead-time risk | 91 | 47 | 60 | 53.2 | 29 | 134 | 185 | 0 | 54 |
| ITEM-0010 | B - Core Products | Healthy | 327 | 0 | 90 | 138.2 | 74 | 290 | 340 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 969 | 1260 | 60 | 50.5 | 924 | 2095 | 2364 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 860 | 0 | 7 | 77.6 | 237 | 326 | 481 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 163 | 175 | 90 | 61.9 | 63 | 303 | 382 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 189 | 0 | 7 | 14.3 | 44 | 150 | 334 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 54 | 0 | 7 | 20.9 | 26 | 47 | 124 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 196 | 100 | 45 | 98.5 | 65 | 157 | 217 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 309 | 130 | 45 | 48.4 | 100 | 394 | 529 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 839 | 0 | 30 | 215.7 | 45 | 166 | 248 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2168 | 0 | 60 | 210.9 | 213 | 840 | 1056 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 119 | 144 | 14 | 17.9 | 42 | 142 | 281 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 484 | 0 | 60 | 463.4 | 18 | 82 | 114 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1713 | 475 | 90 | 104.6 | 625 | 2116 | 2345 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 16 | 20 | 30 | 26.7 | 7 | 26 | 44 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 205 | 2189 | 60 | 10.4 | 1049 | 2256 | 2533 | 0 | 11 |
| ITEM-0028 | B - Core Products | Lead-time risk | 38 | 62 | 30 | 16.1 | 27 | 101 | 150 | 50 | 17 |
| ITEM-0029 | B - Core Products | Reorder | 716 | 0 | 90 | 120.0 | 184 | 727 | 853 | 140 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 39 | 0 | 7 | 58.5 | 8 | 14 | 34 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 813 | 0 | 14 | 144.9 | 34 | 119 | 236 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 171 | 260 | 60 | 40.6 | 68 | 325 | 452 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 19 | 240 | 45 | 4.8 | 65 | 249 | 333 | 0 | 5 |
| ITEM-0034 | C - Slow Moving | Excess | 556 | 0 | 60 | 360.0 | 55 | 150 | 196 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 284 | 0 | 14 | 26.3 | 64 | 226 | 453 | 0 | — |
| ITEM-0036 | B - Core Products | Stockout | 0 | 170 | 7 | 0.0 | 105 | 161 | 307 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 41 | 95 | 14 | 8.8 | 29 | 99 | 197 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 266 | 186 | 30 | 31.8 | 89 | 349 | 525 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 215 | 640 | 30 | 14.5 | 159 | 620 | 932 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3788 | 0 | 60 | 437.1 | 228 | 757 | 878 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 396 | 0 | 14 | 35.6 | 214 | 381 | 614 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 22 | 122 | 14 | 3.9 | 36 | 121 | 240 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1222 | 475 | 90 | 159.4 | 454 | 1152 | 1313 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 475 | 0 | 45 | 144.9 | 40 | 191 | 290 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 229 | 235 | 90 | 74.7 | 129 | 409 | 501 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | C - Slow Moving | Healthy | 737 | 260 | 60 | 108.6 | 214 | 629 | 832 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 153 | 205 | 14 | 34.4 | 117 | 184 | 277 | 0 | — |
| ITEM-0050 | C - Slow Moving | Reorder | 25 | 25 | 45 | 30.8 | 12 | 50 | 74 | 25 | — |
| ITEM-0051 | B - Core Products | Healthy | 143 | 845 | 60 | 22.9 | 273 | 654 | 785 | 0 | — |
| ITEM-0052 | B - Core Products | Healthy | 185 | 0 | 7 | 20.0 | 24 | 98 | 293 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 95 | 0 | 7 | 13.5 | 19 | 76 | 223 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3701 | 0 | 60 | 382.0 | 250 | 842 | 977 | 0 | — |
| ITEM-0055 | A - Top Movers | Lead-time risk | 15 | 230 | 14 | 1.8 | 64 | 189 | 306 | 0 | 2 |
| ITEM-0056 | A - Top Movers | Healthy | 373 | 1945 | 90 | 21.3 | 667 | 2259 | 2504 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 98.9 | 285 | 484 | 618 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 235 | 95 | 45 | 53.4 | 70 | 273 | 365 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 87 | 115 | 14 | 17.3 | 29 | 105 | 211 | 0 | — |
| ITEM-0062 | C - Slow Moving | Lead-time risk | 34 | 52 | 30 | 17.3 | 18 | 79 | 138 | 0 | 18 |
| ITEM-0063 | B - Core Products | Healthy | 192 | 0 | 14 | 31.6 | 35 | 127 | 254 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 67.3 | 214 | 521 | 626 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 175 | 1110 | 60 | 13.1 | 274 | 1091 | 1372 | 0 | — |
| ITEM-0066 | B - Core Products | Reorder | 117 | 253 | 45 | 19.3 | 95 | 374 | 501 | 131 | — |
| ITEM-0067 | A - Top Movers | Healthy | 92 | 490 | 14 | 5.5 | 122 | 371 | 604 | 0 | — |
| ITEM-0068 | B - Core Products | Lead-time risk | 18 | 195 | 30 | 3.5 | 58 | 218 | 326 | 115 | 4 |
| ITEM-0069 | C - Slow Moving | Healthy | 20 | 85 | 7 | 7.6 | 7 | 29 | 108 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 256 | 0 | 45 | 163.4 | 58 | 131 | 178 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 18 | 0 | 7 | 35.2 | 3 | 8 | 23 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 408 | 763 | 60 | 33.6 | 250 | 991 | 1245 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3139 | 0 | 90 | 633.4 | 153 | 604 | 709 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 23 | 59 | 14 | 11.6 | 10 | 40 | 99 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 53 | 0 | 45 | 66.2 | 12 | 49 | 73 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 181 | 0 | 7 | 80.2 | 6 | 25 | 92 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 695 | 90 | 0.0 | 167 | 548 | 673 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 29 | 755 | 45 | 2.6 | 179 | 702 | 940 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 376 | 0 | 45 | 155.9 | 30 | 141 | 214 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 335 | 614 | 90 | 50.4 | 206 | 811 | 951 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 246 | 0 | 7 | 21.2 | 30 | 123 | 367 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 254 | 0 | 14 | 25.2 | 58 | 210 | 422 | 0 | — |
| ITEM-0084 | B - Core Products | Lead-time risk | 165 | 125 | 60 | 54.4 | 64 | 250 | 313 | 0 | 55 |
| ITEM-0085 | B - Core Products | Healthy | 364 | 390 | 14 | 26.9 | 265 | 468 | 752 | 0 | — |
| ITEM-0086 | C - Slow Moving | Stockout | 0 | 35 | 14 | 0.0 | 7 | 27 | 67 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 100 | 283 | 45 | 21.0 | 59 | 279 | 422 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 41.4 | 470 | 765 | 1041 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Stockout | 0 | 90 | 30 | 0.0 | 13 | 58 | 102 | 0 | 1 |
| ITEM-0092 | B - Core Products | Healthy | 384 | 1118 | 90 | 31.4 | 372 | 1487 | 1744 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 631 | 0 | 7 | 31.0 | 270 | 433 | 860 | 0 | — |
| ITEM-0094 | B - Core Products | Reorder | 60 | 0 | 7 | 10.3 | 17 | 64 | 186 | 126 | — |
| ITEM-0095 | A - Top Movers | Excess | 5793 | 0 | 90 | 334.0 | 655 | 2234 | 2477 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2805 | 0 | 60 | 197.1 | 363 | 1232 | 1431 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 106 | 170 | 7 | 17.2 | 95 | 145 | 275 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 34 | 135 | 7 | 5.5 | 20 | 70 | 200 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 42 | 76 | 14 | 12.0 | 22 | 75 | 149 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1326 | 395 | 60 | 135.5 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Lead-time risk | 46 | 125 | 45 | 19.4 | 30 | 139 | 210 | 0 | 20 |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Excess | 970 | 267 | 90 | 388.0 | 165 | 393 | 445 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 298 | 150 | 45 | 41.4 | 115 | 447 | 598 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 441 | 1812 | 90 | 26.9 | 632 | 2124 | 2353 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 79 | 982 | 60 | 7.6 | 213 | 845 | 1063 | 0 | 8 |
| ITEM-0108 | C - Slow Moving | Excess | 345 | 0 | 30 | 146.5 | 58 | 132 | 202 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 674 | 550 | 90 | 78.7 | 263 | 1043 | 1223 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 374 | 0 | 60 | 114.5 | 106 | 306 | 404 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 770 | 1325 | 90 | 52.0 | 562 | 1910 | 2118 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 466 | 1313 | 60 | 25.2 | 472 | 1600 | 1859 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 42 | 0 | 14 | 30.0 | 7 | 28 | 70 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 78 | 50 | 45 | 50.5 | 19 | 91 | 137 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 549 | 263 | 90 | 91.5 | 183 | 729 | 855 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 214 | 140 | 30 | 34.7 | 66 | 258 | 387 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 51 | 55 | 30 | 29.1 | 15 | 70 | 123 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 208 | 0 | 7 | 18.1 | 31 | 123 | 365 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 380 | 604 | 45 | 37.7 | 378 | 842 | 1054 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 298 | 0 | 14 | 55.0 | 127 | 209 | 323 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 111 | 213 | 14 | 10.8 | 61 | 215 | 431 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 81 | 0 | 7 | 12.2 | 18 | 71 | 211 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 620 | 0 | 30 | 107.1 | 217 | 397 | 519 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 268 | 377 | 45 | 30.2 | 140 | 549 | 735 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1904 | 0 | 90 | 190.2 | 604 | 1516 | 1726 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 205 | 0 | 14 | 34.6 | 34 | 123 | 248 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 190 | 125 | 60 | 51.2 | 60 | 287 | 398 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 114 | 40 | 90 | 90.0 | 31 | 147 | 185 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 2919 | 0 | 60 | 215.0 | 349 | 1178 | 1368 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 63 | 43 | 45 | 55.0 | 29 | 82 | 116 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 118 | 135 | 14 | 12.9 | 67 | 205 | 333 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 272 | 423 | 30 | 19.4 | 187 | 623 | 819 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 539 | 1071 | 60 | 30.1 | 459 | 1551 | 1801 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1565 | 0 | 45 | 157.9 | 155 | 611 | 820 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 202 | 455 | 45 | 20.5 | 156 | 610 | 817 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 262 | 0 | 7 | 22.5 | 32 | 126 | 370 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 563 | 0 | 60 | 103.6 | 114 | 446 | 560 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 525 | 0 | 90 | 146.3 | 112 | 439 | 514 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 314 | 106 | 60 | 66.2 | 100 | 390 | 490 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 812 | 200 | 90 | 141.1 | 366 | 890 | 1011 | 0 | — |
| ITEM-0154 | C - Slow Moving | Lead-time risk | 96 | 50 | 60 | 57.2 | 28 | 131 | 181 | 0 | 58 |
| ITEM-0155 | B - Core Products | Healthy | 77 | 160 | 14 | 10.2 | 44 | 158 | 316 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 649 | 260 | 30 | 36.0 | 236 | 796 | 1048 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Reorder | 368 | 0 | 7 | 19.4 | 297 | 449 | 715 | 347 | — |
