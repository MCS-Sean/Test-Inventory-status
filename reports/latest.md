# Synthetic Inventory Health

**Simulation date: 2026-12-23**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 101 |
| Lead-time risk | 11 |
| Reorder | 2 |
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
| ITEM-0001 | B - Core Products | Lead-time risk | 522 | 279 | 30 | 39.1 | 142 | 557 | 837 | 0 | 40 |
| ITEM-0002 | B - Core Products | Healthy | 357 | 0 | 7 | 43.8 | 105 | 171 | 342 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 607 | 870 | 60 | 41.1 | 378 | 1279 | 1485 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1532 | 0 | 45 | 301.7 | 83 | 317 | 424 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 163 | 0 | 14 | 22.2 | 43 | 154 | 308 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 15 | 95 | 45 | 9.2 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 94 | 155 | 14 | 13.7 | 52 | 155 | 251 | 0 | — |
| ITEM-0009 | C - Slow Moving | Lead-time risk | 89 | 47 | 60 | 51.7 | 29 | 135 | 186 | 0 | 52 |
| ITEM-0010 | B - Core Products | Healthy | 323 | 0 | 90 | 134.6 | 75 | 294 | 344 | 0 | — |
| ITEM-0011 | A - Top Movers | Reorder | 798 | 1260 | 60 | 37.8 | 982 | 2269 | 2564 | 510 | — |
| ITEM-0012 | A - Top Movers | Excess | 860 | 0 | 7 | 77.6 | 237 | 326 | 481 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 160 | 175 | 90 | 61.0 | 62 | 301 | 380 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 172 | 0 | 7 | 13.1 | 44 | 150 | 334 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 54 | 0 | 7 | 22.5 | 25 | 45 | 117 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 196 | 100 | 45 | 98.5 | 65 | 157 | 217 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 306 | 130 | 45 | 48.7 | 98 | 388 | 520 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 832 | 0 | 30 | 210.3 | 45 | 168 | 251 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2154 | 0 | 60 | 207.8 | 215 | 848 | 1066 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 109 | 144 | 14 | 16.3 | 42 | 143 | 283 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 482 | 0 | 60 | 456.6 | 19 | 84 | 116 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1701 | 475 | 90 | 103.3 | 627 | 2126 | 2356 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 14 | 20 | 30 | 22.9 | 7 | 26 | 45 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 205 | 2189 | 60 | 10.4 | 1049 | 2256 | 2533 | 0 | 11 |
| ITEM-0028 | B - Core Products | Lead-time risk | 37 | 112 | 30 | 15.8 | 27 | 100 | 149 | 0 | 16 |
| ITEM-0029 | B - Core Products | Healthy | 709 | 140 | 90 | 118.2 | 185 | 731 | 857 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 39 | 0 | 7 | 58.5 | 8 | 14 | 34 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 812 | 0 | 14 | 145.6 | 34 | 118 | 235 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 167 | 260 | 60 | 39.6 | 68 | 326 | 453 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 14 | 240 | 45 | 3.5 | 66 | 252 | 336 | 0 | 4 |
| ITEM-0034 | C - Slow Moving | Excess | 556 | 0 | 60 | 360.0 | 55 | 150 | 196 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 279 | 0 | 14 | 26.2 | 63 | 223 | 447 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 170 | 0 | 7 | 24.5 | 105 | 161 | 307 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 32 | 95 | 14 | 6.8 | 29 | 100 | 199 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 252 | 186 | 30 | 29.7 | 90 | 353 | 531 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 203 | 640 | 30 | 13.7 | 158 | 618 | 929 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3779 | 0 | 60 | 433.3 | 229 | 762 | 884 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 396 | 0 | 14 | 35.6 | 214 | 381 | 614 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 16 | 122 | 14 | 2.8 | 36 | 121 | 240 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1666 | 0 | 90 | 208.0 | 461 | 1191 | 1359 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 471 | 0 | 45 | 143.2 | 41 | 193 | 291 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 229 | 235 | 90 | 74.7 | 129 | 409 | 501 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | C - Slow Moving | Healthy | 737 | 260 | 60 | 108.6 | 214 | 629 | 832 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 153 | 205 | 14 | 34.4 | 117 | 184 | 277 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 23 | 50 | 45 | 28.0 | 12 | 50 | 75 | 0 | — |
| ITEM-0051 | B - Core Products | Healthy | 143 | 845 | 60 | 22.9 | 273 | 654 | 785 | 0 | — |
| ITEM-0052 | B - Core Products | Healthy | 177 | 0 | 7 | 19.2 | 24 | 98 | 292 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 85 | 0 | 7 | 12.1 | 19 | 76 | 223 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3693 | 0 | 60 | 380.3 | 251 | 844 | 980 | 0 | — |
| ITEM-0055 | A - Top Movers | Stockout | 0 | 230 | 14 | 0.0 | 67 | 196 | 315 | 0 | 1 |
| ITEM-0056 | A - Top Movers | Healthy | 940 | 1365 | 90 | 53.7 | 667 | 2261 | 2506 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 98.9 | 285 | 484 | 618 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 228 | 95 | 45 | 51.3 | 71 | 276 | 369 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 82 | 115 | 14 | 16.3 | 29 | 105 | 211 | 0 | — |
| ITEM-0062 | C - Slow Moving | Lead-time risk | 32 | 52 | 30 | 16.2 | 18 | 80 | 139 | 0 | 17 |
| ITEM-0063 | B - Core Products | Healthy | 189 | 0 | 14 | 31.3 | 35 | 126 | 253 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 67.3 | 214 | 521 | 626 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 164 | 1110 | 60 | 12.3 | 273 | 1086 | 1366 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 112 | 384 | 45 | 18.6 | 95 | 373 | 500 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 315 | 250 | 14 | 19.0 | 122 | 371 | 604 | 0 | — |
| ITEM-0068 | B - Core Products | Lead-time risk | 5 | 310 | 30 | 1.0 | 59 | 221 | 331 | 0 | 1 |
| ITEM-0069 | C - Slow Moving | Healthy | 18 | 85 | 7 | 6.8 | 6 | 28 | 107 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 256 | 0 | 45 | 163.4 | 58 | 131 | 178 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 18 | 0 | 7 | 36.8 | 3 | 7 | 22 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 400 | 763 | 60 | 33.1 | 249 | 986 | 1239 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3133 | 0 | 90 | 629.4 | 154 | 607 | 712 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 20 | 59 | 14 | 10.1 | 10 | 40 | 100 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 53 | 0 | 45 | 68.1 | 12 | 48 | 72 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 177 | 0 | 7 | 77.7 | 6 | 25 | 93 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 695 | 90 | 0.0 | 167 | 548 | 673 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 16 | 755 | 45 | 1.4 | 181 | 710 | 951 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 376 | 0 | 45 | 157.4 | 30 | 140 | 212 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 325 | 614 | 90 | 48.8 | 206 | 813 | 953 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 238 | 0 | 7 | 20.6 | 30 | 123 | 366 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 239 | 0 | 14 | 23.6 | 58 | 211 | 424 | 0 | — |
| ITEM-0084 | B - Core Products | Lead-time risk | 154 | 125 | 60 | 49.0 | 67 | 259 | 325 | 0 | 49 |
| ITEM-0085 | B - Core Products | Healthy | 364 | 390 | 14 | 26.9 | 265 | 468 | 752 | 0 | — |
| ITEM-0086 | C - Slow Moving | Stockout | 0 | 35 | 14 | 0.0 | 7 | 28 | 68 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 96 | 283 | 45 | 20.1 | 59 | 279 | 422 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 41.4 | 470 | 765 | 1041 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Stockout | 0 | 90 | 30 | 0.0 | 13 | 58 | 102 | 0 | 1 |
| ITEM-0092 | B - Core Products | Healthy | 382 | 1118 | 90 | 31.7 | 366 | 1463 | 1715 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 631 | 0 | 7 | 31.0 | 270 | 433 | 860 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 56 | 126 | 7 | 9.6 | 17 | 64 | 186 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5768 | 0 | 90 | 329.4 | 661 | 2255 | 2500 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2799 | 0 | 60 | 199.0 | 359 | 1218 | 1414 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 276 | 0 | 7 | 44.7 | 95 | 145 | 275 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 15 | 135 | 7 | 2.3 | 21 | 73 | 207 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 35 | 76 | 14 | 9.8 | 22 | 76 | 150 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1326 | 395 | 60 | 135.5 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Lead-time risk | 43 | 125 | 45 | 18.0 | 30 | 140 | 212 | 0 | 19 |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Excess | 970 | 267 | 90 | 388.0 | 165 | 393 | 445 | 0 | — |
| ITEM-0105 | B - Core Products | Reorder | 285 | 150 | 45 | 39.6 | 115 | 446 | 597 | 165 | — |
| ITEM-0106 | A - Top Movers | Healthy | 441 | 1812 | 90 | 27.1 | 629 | 2111 | 2339 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 70 | 982 | 60 | 6.7 | 213 | 847 | 1064 | 0 | 7 |
| ITEM-0108 | C - Slow Moving | Excess | 345 | 0 | 30 | 146.5 | 58 | 132 | 202 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 664 | 550 | 90 | 77.6 | 262 | 1041 | 1221 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 374 | 0 | 60 | 114.5 | 106 | 306 | 404 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 759 | 1325 | 90 | 51.5 | 559 | 1901 | 2108 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 449 | 1313 | 60 | 24.4 | 470 | 1594 | 1852 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 41 | 0 | 14 | 29.3 | 7 | 28 | 70 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 76 | 50 | 45 | 49.2 | 19 | 91 | 137 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 542 | 263 | 90 | 89.2 | 185 | 739 | 866 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 211 | 140 | 30 | 34.7 | 66 | 255 | 383 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 50 | 55 | 30 | 28.7 | 15 | 70 | 122 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 191 | 0 | 7 | 16.7 | 31 | 123 | 363 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 380 | 604 | 45 | 39.8 | 372 | 812 | 1012 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 298 | 0 | 14 | 55.0 | 127 | 209 | 323 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 92 | 213 | 14 | 8.9 | 61 | 216 | 433 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 77 | 0 | 7 | 11.6 | 18 | 71 | 211 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 620 | 0 | 30 | 107.1 | 217 | 397 | 519 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 259 | 377 | 45 | 29.0 | 140 | 551 | 739 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1904 | 0 | 90 | 190.2 | 604 | 1516 | 1726 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 198 | 0 | 14 | 33.4 | 34 | 123 | 248 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 185 | 125 | 60 | 49.9 | 60 | 287 | 398 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 113 | 40 | 90 | 88.4 | 32 | 149 | 187 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 2909 | 0 | 60 | 213.5 | 350 | 1181 | 1372 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 63 | 43 | 45 | 55.0 | 29 | 82 | 116 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 102 | 135 | 14 | 11.1 | 68 | 207 | 336 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 248 | 423 | 30 | 17.5 | 189 | 629 | 827 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 519 | 1071 | 60 | 29.1 | 458 | 1547 | 1797 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1560 | 0 | 45 | 157.6 | 155 | 611 | 819 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 191 | 455 | 45 | 19.1 | 157 | 616 | 826 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 252 | 0 | 7 | 21.6 | 32 | 126 | 370 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 551 | 0 | 60 | 100.0 | 116 | 453 | 568 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 523 | 0 | 90 | 145.7 | 112 | 439 | 514 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 305 | 106 | 60 | 63.5 | 101 | 394 | 495 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 812 | 200 | 90 | 141.1 | 366 | 890 | 1011 | 0 | — |
| ITEM-0154 | C - Slow Moving | Lead-time risk | 92 | 50 | 60 | 54.1 | 28 | 132 | 183 | 0 | 55 |
| ITEM-0155 | B - Core Products | Healthy | 77 | 160 | 14 | 10.4 | 43 | 155 | 311 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 626 | 260 | 30 | 34.6 | 237 | 798 | 1050 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 368 | 347 | 7 | 19.4 | 297 | 449 | 715 | 0 | — |
