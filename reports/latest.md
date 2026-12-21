# Synthetic Inventory Health

**Simulation date: 2026-12-21**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 102 |
| Lead-time risk | 11 |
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
| ITEM-0001 | B - Core Products | Healthy | 260 | 295 | 30 | 19.7 | 140 | 550 | 827 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 357 | 0 | 7 | 40.5 | 108 | 179 | 364 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Reorder | 641 | 656 | 60 | 42.7 | 385 | 1301 | 1511 | 214 | — |
| ITEM-0005 | B - Core Products | Excess | 1551 | 0 | 45 | 314.4 | 80 | 307 | 411 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 181 | 0 | 14 | 24.6 | 43 | 154 | 308 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 19 | 95 | 45 | 11.6 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 123 | 155 | 14 | 18.5 | 50 | 150 | 243 | 0 | — |
| ITEM-0009 | C - Slow Moving | Lead-time risk | 93 | 47 | 60 | 55.1 | 28 | 132 | 182 | 0 | 56 |
| ITEM-0010 | B - Core Products | Healthy | 334 | 0 | 90 | 143.8 | 73 | 285 | 334 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 969 | 1260 | 60 | 49.5 | 929 | 2124 | 2399 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 860 | 0 | 7 | 77.6 | 237 | 326 | 481 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 163 | 175 | 90 | 61.4 | 63 | 305 | 385 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 211 | 0 | 7 | 16.1 | 44 | 149 | 333 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 54 | 0 | 7 | 20.9 | 26 | 47 | 124 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 196 | 100 | 45 | 98.5 | 65 | 157 | 217 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 171 | 275 | 45 | 27.0 | 99 | 391 | 525 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 847 | 0 | 30 | 221.0 | 44 | 163 | 244 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2185 | 0 | 60 | 215.2 | 211 | 831 | 1044 | 0 | — |
| ITEM-0020 | B - Core Products | Reorder | 133 | 0 | 14 | 20.3 | 41 | 140 | 277 | 144 | — |
| ITEM-0021 | C - Slow Moving | Excess | 486 | 0 | 60 | 475.4 | 18 | 81 | 112 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1739 | 475 | 90 | 106.3 | 624 | 2114 | 2343 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 17 | 20 | 30 | 28.9 | 7 | 26 | 43 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 205 | 2189 | 60 | 10.4 | 1049 | 2256 | 2533 | 0 | 11 |
| ITEM-0028 | C - Slow Moving | Lead-time risk | 41 | 62 | 30 | 17.5 | 21 | 94 | 165 | 0 | 18 |
| ITEM-0029 | B - Core Products | Healthy | 724 | 0 | 90 | 122.7 | 182 | 719 | 843 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 39 | 0 | 7 | 58.5 | 8 | 14 | 34 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 813 | 0 | 14 | 143.8 | 34 | 119 | 238 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 174 | 260 | 60 | 41.2 | 68 | 326 | 453 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 27 | 240 | 45 | 6.9 | 64 | 245 | 328 | 0 | 7 |
| ITEM-0034 | C - Slow Moving | Excess | 556 | 0 | 60 | 360.0 | 55 | 150 | 196 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 290 | 0 | 14 | 26.6 | 64 | 228 | 457 | 0 | — |
| ITEM-0036 | B - Core Products | Stockout | 0 | 170 | 7 | 0.0 | 105 | 161 | 307 | 0 | 1 |
| ITEM-0037 | B - Core Products | Healthy | 49 | 95 | 14 | 10.6 | 29 | 99 | 195 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 91 | 367 | 30 | 10.8 | 89 | 350 | 527 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 225 | 640 | 30 | 15.1 | 159 | 622 | 935 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3800 | 0 | 60 | 441.3 | 227 | 753 | 873 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 440 | 0 | 14 | 41.4 | 212 | 372 | 595 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 23 | 122 | 14 | 4.1 | 36 | 121 | 240 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1222 | 475 | 90 | 135.8 | 510 | 1329 | 1518 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 478 | 0 | 45 | 144.8 | 41 | 193 | 292 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 229 | 235 | 90 | 74.7 | 129 | 409 | 501 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 758 | 260 | 60 | 115.6 | 273 | 673 | 811 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 153 | 205 | 14 | 34.4 | 117 | 184 | 277 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 27 | 25 | 45 | 33.3 | 12 | 50 | 74 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 22.9 | 273 | 654 | 785 | 0 | 23 |
| ITEM-0052 | B - Core Products | Healthy | 187 | 0 | 7 | 19.9 | 24 | 100 | 297 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 106 | 0 | 7 | 15.1 | 19 | 76 | 223 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3721 | 0 | 60 | 392.1 | 245 | 824 | 957 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 29 | 230 | 14 | 3.5 | 63 | 186 | 301 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 397 | 1945 | 90 | 22.8 | 663 | 2247 | 2490 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 98.9 | 285 | 484 | 618 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 245 | 95 | 45 | 56.7 | 69 | 268 | 359 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 93 | 115 | 14 | 18.4 | 29 | 105 | 211 | 0 | — |
| ITEM-0062 | C - Slow Moving | Lead-time risk | 38 | 52 | 30 | 19.7 | 18 | 78 | 136 | 0 | 20 |
| ITEM-0063 | B - Core Products | Healthy | 197 | 0 | 14 | 32.4 | 35 | 127 | 255 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 67.3 | 214 | 521 | 626 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 204 | 1110 | 60 | 15.4 | 271 | 1081 | 1359 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 129 | 253 | 45 | 21.5 | 94 | 371 | 497 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 111 | 490 | 14 | 6.7 | 121 | 369 | 601 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 33 | 195 | 30 | 6.6 | 56 | 212 | 318 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 23 | 85 | 7 | 8.7 | 7 | 29 | 108 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 256 | 0 | 45 | 163.4 | 58 | 131 | 178 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 19 | 0 | 7 | 38.0 | 3 | 7 | 22 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 422 | 763 | 60 | 34.9 | 249 | 986 | 1240 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3150 | 0 | 90 | 644.3 | 151 | 596 | 699 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 26 | 59 | 14 | 13.3 | 10 | 40 | 98 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 27 | 28 | 45 | 34.7 | 12 | 48 | 72 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 184 | 0 | 7 | 82.4 | 6 | 24 | 91 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 695 | 90 | 0.0 | 167 | 548 | 673 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 37 | 755 | 45 | 3.2 | 180 | 706 | 947 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 379 | 0 | 45 | 156.5 | 30 | 142 | 215 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 340 | 614 | 90 | 51.3 | 205 | 809 | 948 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 262 | 0 | 7 | 22.6 | 30 | 123 | 367 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 264 | 0 | 14 | 26.1 | 58 | 210 | 422 | 0 | — |
| ITEM-0084 | B - Core Products | Lead-time risk | 167 | 125 | 60 | 55.1 | 64 | 250 | 313 | 0 | 56 |
| ITEM-0085 | B - Core Products | Healthy | 364 | 390 | 14 | 26.9 | 265 | 468 | 752 | 0 | — |
| ITEM-0086 | C - Slow Moving | Lead-time risk | 1 | 35 | 14 | 0.8 | 7 | 27 | 66 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 105 | 283 | 45 | 22.1 | 59 | 278 | 420 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 37.6 | 491 | 816 | 1119 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Stockout | 0 | 90 | 30 | 0.0 | 13 | 59 | 102 | 0 | 1 |
| ITEM-0092 | B - Core Products | Healthy | 395 | 1118 | 90 | 32.4 | 370 | 1480 | 1736 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 646 | 0 | 7 | 32.1 | 270 | 432 | 855 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 70 | 0 | 7 | 12.1 | 17 | 64 | 185 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5812 | 0 | 90 | 336.4 | 652 | 2225 | 2467 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2823 | 0 | 60 | 197.7 | 364 | 1235 | 1435 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 106 | 170 | 7 | 17.2 | 95 | 145 | 275 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 42 | 135 | 7 | 6.8 | 20 | 70 | 200 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 44 | 76 | 14 | 12.5 | 22 | 75 | 149 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1326 | 395 | 60 | 135.5 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Lead-time risk | 50 | 125 | 45 | 21.4 | 29 | 137 | 207 | 0 | 22 |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Excess | 970 | 267 | 90 | 388.0 | 165 | 393 | 445 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 307 | 150 | 45 | 43.1 | 115 | 443 | 593 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 452 | 1812 | 90 | 27.5 | 634 | 2131 | 2361 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 86 | 757 | 60 | 8.3 | 214 | 850 | 1068 | 225 | 9 |
| ITEM-0108 | C - Slow Moving | Excess | 345 | 0 | 30 | 146.5 | 58 | 132 | 202 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 684 | 550 | 90 | 80.2 | 262 | 1039 | 1218 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 414 | 0 | 60 | 146.7 | 95 | 268 | 352 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 779 | 1325 | 90 | 52.4 | 564 | 1917 | 2125 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 481 | 1313 | 60 | 26.0 | 472 | 1600 | 1859 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 42 | 0 | 14 | 29.8 | 7 | 29 | 71 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 80 | 50 | 45 | 52.2 | 19 | 90 | 136 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 555 | 263 | 90 | 93.2 | 182 | 724 | 850 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 221 | 140 | 30 | 35.7 | 67 | 259 | 389 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 54 | 55 | 30 | 31.0 | 15 | 70 | 122 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 210 | 0 | 7 | 18.1 | 31 | 125 | 369 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 177 | 807 | 45 | 17.6 | 378 | 842 | 1054 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 298 | 0 | 14 | 55.0 | 127 | 209 | 323 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 123 | 213 | 14 | 12.0 | 61 | 215 | 431 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 88 | 0 | 7 | 13.3 | 18 | 72 | 211 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 620 | 0 | 30 | 107.1 | 217 | 397 | 519 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 272 | 377 | 45 | 30.4 | 140 | 551 | 739 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1904 | 0 | 90 | 190.2 | 604 | 1516 | 1726 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 212 | 0 | 14 | 36.1 | 34 | 122 | 246 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 193 | 125 | 60 | 51.7 | 61 | 289 | 401 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 116 | 40 | 90 | 91.6 | 31 | 147 | 185 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 2929 | 0 | 60 | 214.5 | 351 | 1184 | 1376 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 70 | 43 | 45 | 65.6 | 28 | 78 | 110 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 119 | 135 | 14 | 13.0 | 67 | 205 | 334 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 284 | 423 | 30 | 20.2 | 187 | 624 | 820 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 562 | 1071 | 60 | 31.6 | 457 | 1543 | 1792 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1569 | 0 | 45 | 157.1 | 156 | 616 | 826 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 213 | 455 | 45 | 21.9 | 154 | 602 | 807 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 266 | 0 | 7 | 22.6 | 32 | 126 | 373 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 575 | 0 | 60 | 107.1 | 113 | 441 | 554 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 535 | 0 | 90 | 152.9 | 109 | 428 | 501 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 320 | 106 | 60 | 67.6 | 100 | 389 | 489 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 812 | 200 | 90 | 141.1 | 366 | 890 | 1011 | 0 | — |
| ITEM-0154 | C - Slow Moving | Lead-time risk | 97 | 50 | 60 | 57.4 | 28 | 132 | 182 | 0 | 58 |
| ITEM-0155 | B - Core Products | Healthy | 95 | 160 | 14 | 12.7 | 43 | 156 | 313 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 680 | 260 | 30 | 37.8 | 236 | 794 | 1046 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 456 | 0 | 7 | 24.0 | 297 | 449 | 715 | 0 | — |
