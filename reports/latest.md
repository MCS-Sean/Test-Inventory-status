# Synthetic Inventory Health

**Simulation date: 2026-12-25**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 22 |
| Healthy | 96 |
| Lead-time risk | 11 |
| Reorder | 4 |
| Stockout | 5 |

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
| ITEM-0001 | B - Core Products | Lead-time risk | 488 | 279 | 30 | 36.7 | 142 | 555 | 835 | 0 | 37 |
| ITEM-0002 | B - Core Products | Healthy | 357 | 0 | 7 | 49.1 | 98 | 157 | 310 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 561 | 870 | 60 | 37.4 | 386 | 1302 | 1512 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1510 | 0 | 45 | 288.5 | 85 | 326 | 436 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 142 | 160 | 14 | 19.2 | 43 | 154 | 310 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 9 | 95 | 45 | 5.4 | 21 | 98 | 147 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 65 | 155 | 14 | 9.2 | 53 | 159 | 258 | 0 | — |
| ITEM-0009 | C - Slow Moving | Lead-time risk | 81 | 108 | 60 | 45.0 | 30 | 140 | 194 | 0 | 46 |
| ITEM-0010 | B - Core Products | Healthy | 317 | 0 | 90 | 130.9 | 76 | 297 | 348 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 798 | 1770 | 60 | 37.8 | 982 | 2269 | 2564 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 860 | 0 | 7 | 77.6 | 237 | 326 | 481 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 155 | 175 | 90 | 58.9 | 63 | 303 | 382 | 0 | — |
| ITEM-0014 | A - Top Movers | Reorder | 147 | 0 | 7 | 11.1 | 44 | 150 | 335 | 190 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 54 | 0 | 7 | 22.5 | 25 | 45 | 117 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 196 | 100 | 45 | 98.5 | 65 | 157 | 217 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 297 | 130 | 45 | 47.6 | 98 | 386 | 517 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 817 | 0 | 30 | 201.5 | 46 | 172 | 257 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2137 | 0 | 60 | 209.7 | 211 | 833 | 1047 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 76 | 144 | 14 | 10.9 | 44 | 149 | 294 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 480 | 0 | 60 | 450.0 | 19 | 85 | 117 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Lead-time risk | 1653 | 475 | 90 | 98.4 | 639 | 2168 | 2403 | 275 | 99 |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 13 | 20 | 30 | 20.9 | 7 | 27 | 45 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 205 | 2189 | 60 | 10.4 | 1049 | 2256 | 2533 | 0 | 11 |
| ITEM-0028 | B - Core Products | Lead-time risk | 26 | 112 | 30 | 10.8 | 28 | 103 | 154 | 0 | 11 |
| ITEM-0029 | B - Core Products | Healthy | 676 | 140 | 90 | 107.5 | 194 | 767 | 899 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 39 | 0 | 7 | 58.5 | 8 | 14 | 34 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 779 | 0 | 14 | 132.5 | 38 | 127 | 250 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 162 | 260 | 60 | 39.2 | 67 | 320 | 444 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 3 | 330 | 45 | 0.7 | 67 | 256 | 341 | 0 | 1 |
| ITEM-0034 | C - Slow Moving | Excess | 548 | 0 | 60 | 335.5 | 56 | 156 | 205 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 261 | 0 | 14 | 25.0 | 61 | 218 | 437 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 139 | 180 | 7 | 19.1 | 106 | 165 | 318 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 115 | 0 | 14 | 24.1 | 29 | 101 | 201 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 231 | 186 | 30 | 26.9 | 91 | 358 | 538 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 163 | 640 | 30 | 11.0 | 158 | 617 | 928 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3736 | 0 | 60 | 411.1 | 239 | 794 | 921 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 396 | 0 | 14 | 39.0 | 207 | 360 | 573 | 0 | — |
| ITEM-0042 | B - Core Products | Reorder | 121 | 0 | 14 | 21.0 | 36 | 123 | 244 | 123 | — |
| ITEM-0043 | B - Core Products | Healthy | 1663 | 0 | 90 | 227.1 | 441 | 1108 | 1262 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 465 | 0 | 45 | 141.9 | 40 | 191 | 290 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 229 | 235 | 90 | 74.7 | 129 | 409 | 501 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | C - Slow Moving | Healthy | 737 | 260 | 60 | 108.6 | 214 | 629 | 832 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 153 | 205 | 14 | 36.3 | 116 | 180 | 268 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 20 | 50 | 45 | 23.7 | 12 | 51 | 77 | 0 | — |
| ITEM-0051 | B - Core Products | Healthy | 143 | 845 | 60 | 22.9 | 273 | 654 | 785 | 0 | — |
| ITEM-0052 | B - Core Products | Healthy | 168 | 0 | 7 | 18.5 | 24 | 97 | 288 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 72 | 150 | 7 | 10.2 | 19 | 76 | 224 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3657 | 0 | 60 | 366.1 | 258 | 868 | 1008 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 103 | 120 | 14 | 12.0 | 67 | 196 | 316 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 915 | 1365 | 90 | 52.8 | 661 | 2238 | 2480 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Excess | 938 | 0 | 30 | 146.6 | 285 | 484 | 618 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 207 | 95 | 45 | 44.5 | 75 | 290 | 387 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 74 | 115 | 14 | 14.7 | 29 | 105 | 211 | 0 | — |
| ITEM-0062 | C - Slow Moving | Lead-time risk | 25 | 52 | 30 | 12.4 | 18 | 81 | 141 | 64 | 13 |
| ITEM-0063 | B - Core Products | Healthy | 182 | 0 | 14 | 30.3 | 35 | 126 | 252 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 67.3 | 214 | 521 | 626 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 144 | 1110 | 60 | 10.8 | 272 | 1083 | 1362 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 222 | 263 | 45 | 36.7 | 95 | 374 | 500 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 285 | 250 | 14 | 17.3 | 121 | 369 | 600 | 0 | — |
| ITEM-0068 | B - Core Products | Stockout | 0 | 310 | 30 | 0.0 | 61 | 227 | 339 | 0 | 1 |
| ITEM-0069 | C - Slow Moving | Healthy | 15 | 85 | 7 | 5.7 | 7 | 28 | 107 | 0 | — |
| ITEM-0070 | C - Slow Moving | Excess | 243 | 0 | 45 | 179.3 | 51 | 114 | 155 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 17 | 0 | 7 | 35.6 | 3 | 7 | 22 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 378 | 763 | 60 | 31.2 | 250 | 989 | 1244 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3109 | 0 | 90 | 597.9 | 161 | 635 | 744 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 18 | 59 | 14 | 9.2 | 10 | 40 | 99 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 51 | 0 | 45 | 63.8 | 12 | 49 | 73 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 173 | 0 | 7 | 76.0 | 6 | 25 | 93 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 695 | 90 | 0.0 | 167 | 548 | 673 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 232 | 505 | 45 | 20.0 | 183 | 717 | 960 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 371 | 0 | 45 | 155.3 | 30 | 140 | 212 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 312 | 614 | 90 | 47.0 | 206 | 811 | 951 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 230 | 0 | 7 | 20.1 | 31 | 123 | 364 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 215 | 0 | 14 | 21.3 | 58 | 210 | 422 | 0 | — |
| ITEM-0084 | B - Core Products | Lead-time risk | 144 | 125 | 60 | 44.7 | 69 | 266 | 334 | 0 | 45 |
| ITEM-0085 | B - Core Products | Healthy | 364 | 390 | 14 | 26.9 | 265 | 468 | 752 | 0 | — |
| ITEM-0086 | C - Slow Moving | Stockout | 0 | 35 | 14 | 0.0 | 7 | 28 | 70 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 86 | 283 | 45 | 18.1 | 59 | 278 | 420 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 47.8 | 430 | 686 | 925 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Stockout | 0 | 90 | 30 | 0.0 | 13 | 58 | 102 | 0 | 1 |
| ITEM-0092 | B - Core Products | Healthy | 358 | 1118 | 90 | 30.3 | 359 | 1436 | 1685 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 631 | 0 | 7 | 31.0 | 270 | 433 | 860 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 41 | 126 | 7 | 7.0 | 17 | 65 | 188 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5727 | 0 | 90 | 324.4 | 666 | 2273 | 2520 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2780 | 0 | 60 | 199.5 | 356 | 1206 | 1401 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 234 | 0 | 7 | 37.3 | 96 | 147 | 279 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Stockout | 0 | 135 | 7 | 0.0 | 22 | 75 | 214 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 12 | 76 | 14 | 3.2 | 24 | 81 | 159 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1326 | 395 | 60 | 135.5 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Lead-time risk | 31 | 125 | 45 | 12.5 | 31 | 146 | 221 | 0 | 13 |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Excess | 970 | 267 | 90 | 498.9 | 137 | 314 | 355 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 272 | 315 | 45 | 37.5 | 116 | 450 | 602 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 403 | 1812 | 90 | 24.8 | 628 | 2109 | 2336 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 45 | 982 | 60 | 4.3 | 214 | 852 | 1072 | 0 | 5 |
| ITEM-0108 | C - Slow Moving | Excess | 345 | 0 | 30 | 146.5 | 58 | 132 | 202 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 651 | 550 | 90 | 77.5 | 257 | 1022 | 1198 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 374 | 0 | 60 | 124.7 | 102 | 285 | 375 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 732 | 1325 | 90 | 49.6 | 559 | 1902 | 2109 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 398 | 1313 | 60 | 21.4 | 474 | 1606 | 1866 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 37 | 0 | 14 | 26.4 | 7 | 28 | 70 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 72 | 50 | 45 | 46.3 | 19 | 91 | 138 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 528 | 263 | 90 | 86.1 | 186 | 745 | 873 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 198 | 140 | 30 | 32.2 | 66 | 257 | 387 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 46 | 55 | 30 | 26.7 | 15 | 69 | 121 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 165 | 0 | 7 | 14.4 | 31 | 123 | 363 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 606 | 534 | 45 | 55.3 | 405 | 909 | 1140 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 298 | 0 | 14 | 55.0 | 127 | 209 | 323 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 289 | 0 | 14 | 28.1 | 61 | 216 | 431 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 63 | 140 | 7 | 9.5 | 18 | 72 | 211 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 620 | 0 | 30 | 107.1 | 217 | 397 | 519 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 416 | 194 | 45 | 46.2 | 141 | 555 | 744 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1904 | 0 | 90 | 209.5 | 578 | 1406 | 1596 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 185 | 0 | 14 | 31.2 | 34 | 123 | 248 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 178 | 125 | 60 | 48.0 | 60 | 287 | 398 | 0 | — |
| ITEM-0134 | C - Slow Moving | Reorder | 110 | 40 | 90 | 85.3 | 32 | 150 | 188 | 40 | — |
| ITEM-0135 | A - Top Movers | Excess | 2890 | 0 | 60 | 213.4 | 348 | 1175 | 1364 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 63 | 43 | 45 | 61.6 | 27 | 75 | 105 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 56 | 270 | 14 | 5.8 | 72 | 217 | 351 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 213 | 423 | 30 | 15.0 | 188 | 627 | 825 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 500 | 1071 | 60 | 28.1 | 456 | 1540 | 1789 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1538 | 0 | 45 | 155.0 | 155 | 612 | 820 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 183 | 455 | 45 | 18.5 | 156 | 611 | 819 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 224 | 0 | 7 | 19.1 | 32 | 126 | 372 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 524 | 0 | 60 | 91.9 | 121 | 469 | 589 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 510 | 0 | 90 | 139.1 | 115 | 449 | 526 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Reorder | 292 | 106 | 60 | 60.0 | 103 | 400 | 503 | 105 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 812 | 200 | 90 | 141.1 | 366 | 890 | 1011 | 0 | — |
| ITEM-0154 | C - Slow Moving | Lead-time risk | 87 | 50 | 60 | 50.2 | 29 | 135 | 187 | 0 | 51 |
| ITEM-0155 | B - Core Products | Healthy | 66 | 160 | 14 | 8.9 | 43 | 154 | 310 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 610 | 260 | 30 | 33.9 | 236 | 794 | 1045 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 368 | 347 | 7 | 21.1 | 288 | 428 | 673 | 0 | — |
