# Synthetic Inventory Health

**Simulation date: 2026-12-24**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 21 |
| Healthy | 95 |
| Lead-time risk | 10 |
| Reorder | 6 |
| Stockout | 6 |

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
| ITEM-0001 | B - Core Products | Lead-time risk | 510 | 279 | 30 | 38.4 | 141 | 553 | 833 | 0 | 39 |
| ITEM-0002 | B - Core Products | Healthy | 357 | 0 | 7 | 43.8 | 105 | 171 | 342 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 598 | 870 | 60 | 40.6 | 378 | 1277 | 1483 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1520 | 0 | 45 | 294.8 | 84 | 322 | 430 | 0 | — |
| ITEM-0006 | B - Core Products | Reorder | 151 | 0 | 14 | 20.4 | 43 | 154 | 310 | 160 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 11 | 95 | 45 | 6.6 | 21 | 98 | 147 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 80 | 155 | 14 | 11.5 | 53 | 157 | 255 | 0 | — |
| ITEM-0009 | C - Slow Moving | Lead-time risk | 84 | 47 | 60 | 47.2 | 30 | 139 | 192 | 61 | 48 |
| ITEM-0010 | B - Core Products | Healthy | 321 | 0 | 90 | 133.8 | 75 | 294 | 344 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 798 | 1770 | 60 | 37.8 | 982 | 2269 | 2564 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 860 | 0 | 7 | 77.6 | 237 | 326 | 481 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 158 | 175 | 90 | 60.3 | 62 | 301 | 380 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 160 | 0 | 7 | 12.1 | 44 | 150 | 335 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 54 | 0 | 7 | 22.5 | 25 | 45 | 117 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 196 | 100 | 45 | 98.5 | 65 | 157 | 217 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 301 | 130 | 45 | 47.9 | 98 | 388 | 520 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 826 | 0 | 30 | 206.5 | 46 | 170 | 254 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2143 | 0 | 60 | 208.7 | 213 | 840 | 1055 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 92 | 144 | 14 | 13.5 | 43 | 146 | 289 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 481 | 0 | 60 | 450.9 | 19 | 85 | 117 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1684 | 475 | 90 | 102.1 | 629 | 2131 | 2362 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 13 | 20 | 30 | 20.9 | 7 | 27 | 45 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 205 | 2189 | 60 | 10.4 | 1049 | 2256 | 2533 | 0 | 11 |
| ITEM-0028 | B - Core Products | Lead-time risk | 30 | 112 | 30 | 12.6 | 28 | 103 | 153 | 0 | 13 |
| ITEM-0029 | B - Core Products | Healthy | 691 | 140 | 90 | 112.1 | 190 | 752 | 881 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 39 | 0 | 7 | 58.5 | 8 | 14 | 34 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 802 | 0 | 14 | 141.3 | 35 | 121 | 240 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 163 | 260 | 60 | 39.0 | 67 | 322 | 448 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 11 | 240 | 45 | 2.7 | 66 | 253 | 337 | 90 | 3 |
| ITEM-0034 | C - Slow Moving | Excess | 548 | 0 | 60 | 335.5 | 56 | 156 | 205 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 264 | 0 | 14 | 24.7 | 63 | 224 | 448 | 0 | — |
| ITEM-0036 | B - Core Products | Reorder | 139 | 0 | 7 | 19.1 | 106 | 165 | 318 | 180 | — |
| ITEM-0037 | B - Core Products | Healthy | 26 | 95 | 14 | 5.5 | 29 | 100 | 200 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 241 | 186 | 30 | 28.2 | 91 | 356 | 535 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 181 | 640 | 30 | 12.1 | 159 | 622 | 935 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3756 | 0 | 60 | 419.9 | 235 | 781 | 906 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 396 | 0 | 14 | 39.0 | 207 | 360 | 573 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 4 | 122 | 14 | 0.7 | 36 | 123 | 243 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1663 | 0 | 90 | 206.7 | 461 | 1194 | 1362 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 467 | 0 | 45 | 142.5 | 40 | 191 | 290 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 229 | 235 | 90 | 74.7 | 129 | 409 | 501 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | C - Slow Moving | Healthy | 737 | 260 | 60 | 108.6 | 214 | 629 | 832 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 153 | 205 | 14 | 36.3 | 116 | 180 | 268 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 21 | 50 | 45 | 25.2 | 12 | 51 | 76 | 0 | — |
| ITEM-0051 | B - Core Products | Healthy | 143 | 845 | 60 | 22.9 | 273 | 654 | 785 | 0 | — |
| ITEM-0052 | B - Core Products | Healthy | 170 | 0 | 7 | 18.4 | 24 | 98 | 293 | 0 | — |
| ITEM-0053 | B - Core Products | Reorder | 74 | 0 | 7 | 10.5 | 19 | 76 | 224 | 150 | — |
| ITEM-0054 | A - Top Movers | Excess | 3679 | 0 | 60 | 376.7 | 252 | 848 | 985 | 0 | — |
| ITEM-0055 | A - Top Movers | Stockout | 0 | 230 | 14 | 0.0 | 67 | 195 | 314 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 925 | 1365 | 90 | 53.2 | 663 | 2247 | 2490 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Excess | 938 | 0 | 30 | 146.6 | 285 | 484 | 618 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 221 | 95 | 45 | 49.1 | 72 | 279 | 374 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 79 | 115 | 14 | 15.7 | 29 | 105 | 211 | 0 | — |
| ITEM-0062 | C - Slow Moving | Lead-time risk | 29 | 52 | 30 | 14.6 | 18 | 80 | 140 | 0 | 15 |
| ITEM-0063 | B - Core Products | Healthy | 187 | 0 | 14 | 31.3 | 35 | 125 | 251 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 67.3 | 214 | 521 | 626 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 157 | 1110 | 60 | 11.8 | 273 | 1085 | 1364 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 228 | 263 | 45 | 37.7 | 95 | 374 | 501 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 298 | 250 | 14 | 18.0 | 122 | 371 | 604 | 0 | — |
| ITEM-0068 | B - Core Products | Stockout | 0 | 310 | 30 | 0.0 | 60 | 225 | 337 | 0 | 1 |
| ITEM-0069 | C - Slow Moving | Healthy | 16 | 85 | 7 | 6.1 | 6 | 27 | 106 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 243 | 0 | 45 | 142.0 | 59 | 138 | 190 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 18 | 0 | 7 | 36.8 | 3 | 7 | 22 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 389 | 763 | 60 | 32.1 | 250 | 991 | 1245 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3117 | 0 | 90 | 607.2 | 159 | 627 | 734 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 19 | 59 | 14 | 9.6 | 10 | 40 | 99 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 52 | 0 | 45 | 65.9 | 12 | 49 | 72 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 174 | 0 | 7 | 76.0 | 6 | 25 | 93 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 695 | 90 | 0.0 | 167 | 548 | 673 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 246 | 505 | 45 | 21.2 | 182 | 715 | 958 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 373 | 0 | 45 | 155.4 | 30 | 141 | 213 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 319 | 614 | 90 | 48.0 | 206 | 811 | 951 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 233 | 0 | 7 | 20.3 | 30 | 122 | 364 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 231 | 0 | 14 | 23.0 | 58 | 209 | 420 | 0 | — |
| ITEM-0084 | B - Core Products | Lead-time risk | 149 | 125 | 60 | 46.7 | 68 | 263 | 330 | 0 | 47 |
| ITEM-0085 | B - Core Products | Healthy | 364 | 390 | 14 | 26.9 | 265 | 468 | 752 | 0 | — |
| ITEM-0086 | C - Slow Moving | Stockout | 0 | 35 | 14 | 0.0 | 7 | 28 | 69 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 94 | 283 | 45 | 20.0 | 58 | 275 | 416 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 47.8 | 430 | 686 | 925 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Stockout | 0 | 90 | 30 | 0.0 | 13 | 58 | 102 | 0 | 1 |
| ITEM-0092 | B - Core Products | Healthy | 370 | 1118 | 90 | 31.1 | 361 | 1443 | 1693 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 631 | 0 | 7 | 31.0 | 270 | 433 | 860 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 52 | 126 | 7 | 9.0 | 17 | 64 | 186 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5755 | 0 | 90 | 327.0 | 664 | 2266 | 2512 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2784 | 0 | 60 | 196.4 | 361 | 1226 | 1425 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 234 | 0 | 7 | 37.3 | 96 | 147 | 279 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Stockout | 0 | 135 | 7 | 0.0 | 22 | 75 | 212 | 0 | 1 |
| ITEM-0100 | B - Core Products | Healthy | 24 | 76 | 14 | 6.6 | 23 | 78 | 155 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1326 | 395 | 60 | 135.5 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Lead-time risk | 37 | 125 | 45 | 15.2 | 31 | 143 | 216 | 0 | 16 |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Excess | 970 | 267 | 90 | 388.0 | 165 | 393 | 445 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 276 | 315 | 45 | 38.2 | 116 | 449 | 600 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 422 | 1812 | 90 | 25.9 | 630 | 2115 | 2343 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 57 | 982 | 60 | 5.4 | 215 | 855 | 1076 | 0 | 6 |
| ITEM-0108 | C - Slow Moving | Excess | 345 | 0 | 30 | 146.5 | 58 | 132 | 202 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 658 | 550 | 90 | 77.8 | 259 | 1029 | 1207 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 374 | 0 | 60 | 114.5 | 106 | 306 | 404 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 741 | 1325 | 90 | 49.7 | 565 | 1922 | 2131 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 427 | 1313 | 60 | 23.1 | 472 | 1600 | 1858 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 40 | 0 | 14 | 28.6 | 7 | 28 | 70 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 74 | 50 | 45 | 47.9 | 19 | 91 | 137 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 533 | 263 | 90 | 86.7 | 187 | 747 | 876 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 204 | 140 | 30 | 33.3 | 66 | 256 | 385 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 49 | 55 | 30 | 28.6 | 15 | 69 | 120 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 174 | 0 | 7 | 15.2 | 31 | 123 | 364 | 0 | — |
| ITEM-0122 | B - Core Products | Reorder | 253 | 604 | 45 | 23.1 | 405 | 909 | 1140 | 283 | — |
| ITEM-0123 | B - Core Products | Healthy | 298 | 0 | 14 | 55.0 | 127 | 209 | 323 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 298 | 0 | 14 | 29.0 | 61 | 216 | 431 | 0 | — |
| ITEM-0125 | B - Core Products | Reorder | 70 | 0 | 7 | 10.6 | 18 | 71 | 210 | 140 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 620 | 0 | 30 | 107.1 | 217 | 397 | 519 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 246 | 377 | 45 | 27.5 | 141 | 553 | 742 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1904 | 0 | 90 | 209.5 | 578 | 1406 | 1596 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 195 | 0 | 14 | 33.2 | 34 | 123 | 246 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 181 | 125 | 60 | 48.8 | 60 | 287 | 398 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 112 | 40 | 90 | 87.7 | 32 | 149 | 187 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 2896 | 0 | 60 | 212.9 | 349 | 1179 | 1369 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 63 | 43 | 45 | 61.6 | 27 | 75 | 105 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Reorder | 77 | 135 | 14 | 8.2 | 70 | 212 | 344 | 135 | — |
| ITEM-0139 | A - Top Movers | Healthy | 233 | 423 | 30 | 16.6 | 187 | 624 | 820 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 506 | 1071 | 60 | 28.4 | 457 | 1544 | 1793 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1547 | 0 | 45 | 155.6 | 156 | 614 | 823 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 188 | 455 | 45 | 18.9 | 156 | 613 | 822 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 240 | 0 | 7 | 20.7 | 32 | 125 | 370 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 534 | 0 | 60 | 94.8 | 119 | 463 | 581 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 517 | 0 | 90 | 142.7 | 113 | 443 | 519 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 301 | 106 | 60 | 62.6 | 101 | 395 | 496 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 812 | 200 | 90 | 141.1 | 366 | 890 | 1011 | 0 | — |
| ITEM-0154 | C - Slow Moving | Lead-time risk | 90 | 50 | 60 | 52.9 | 28 | 132 | 183 | 0 | 53 |
| ITEM-0155 | B - Core Products | Healthy | 74 | 160 | 14 | 10.0 | 43 | 154 | 310 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 621 | 260 | 30 | 34.5 | 236 | 795 | 1047 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 368 | 347 | 7 | 21.1 | 288 | 428 | 673 | 0 | — |
