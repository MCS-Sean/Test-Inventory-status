# Synthetic Inventory Health

**Simulation date: 2026-12-05**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 19 |
| Healthy | 108 |
| Lead-time risk | 5 |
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
| ITEM-0001 | B - Core Products | Healthy | 461 | 295 | 30 | 34.3 | 141 | 558 | 840 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 258 | 0 | 7 | 29.4 | 106 | 177 | 361 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 422 | 887 | 60 | 28.1 | 386 | 1303 | 1513 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1670 | 0 | 45 | 389.4 | 69 | 267 | 357 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 173 | 0 | 14 | 24.9 | 41 | 146 | 291 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 46 | 95 | 45 | 29.2 | 20 | 93 | 140 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 26 | 130 | 14 | 4.2 | 46 | 140 | 228 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 135 | 0 | 60 | 92.7 | 25 | 114 | 158 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 397 | 0 | 90 | 208.9 | 59 | 232 | 272 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1308 | 765 | 60 | 82.7 | 833 | 1799 | 2020 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1111 | 0 | 7 | 130.2 | 226 | 295 | 414 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 199 | 175 | 90 | 72.2 | 65 | 316 | 399 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 87 | 310 | 7 | 6.5 | 35 | 143 | 425 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 101 | 0 | 7 | 49.1 | 24 | 41 | 103 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 69.8 | 79 | 211 | 297 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 269 | 145 | 45 | 42.8 | 98 | 387 | 519 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 947 | 0 | 30 | 294.9 | 36 | 136 | 203 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2356 | 0 | 60 | 231.0 | 212 | 835 | 1049 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 143 | 0 | 14 | 24.6 | 35 | 123 | 245 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 510 | 0 | 60 | 553.0 | 17 | 74 | 101 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 2002 | 235 | 90 | 126.0 | 608 | 2054 | 2277 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 28 | 0 | 30 | 50.4 | 7 | 25 | 41 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 193 | 2443 | 60 | 9.2 | 1066 | 2343 | 2636 | 0 | 10 |
| ITEM-0028 | C - Slow Moving | Healthy | 101 | 0 | 30 | 50.5 | 17 | 79 | 139 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 869 | 0 | 90 | 171.9 | 155 | 616 | 722 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 12 | 30 | 7 | 15.4 | 9 | 16 | 39 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 945 | 0 | 14 | 193.7 | 30 | 104 | 206 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 102 | 265 | 60 | 23.5 | 69 | 335 | 465 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 121 | 155 | 45 | 36.1 | 55 | 210 | 280 | 0 | 37 |
| ITEM-0034 | C - Slow Moving | Excess | 574 | 0 | 60 | 349.1 | 61 | 162 | 211 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 205 | 245 | 14 | 18.4 | 64 | 232 | 466 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 33.5 | 107 | 159 | 294 | 0 | — |
| ITEM-0037 | B - Core Products | Reorder | 79 | 0 | 14 | 21.0 | 23 | 80 | 159 | 80 | — |
| ITEM-0038 | B - Core Products | Healthy | 225 | 181 | 30 | 25.7 | 93 | 365 | 548 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 483 | 320 | 30 | 32.8 | 156 | 613 | 921 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 4008 | 0 | 60 | 535.2 | 193 | 650 | 755 | 0 | — |
| ITEM-0041 | A - Top Movers | Healthy | 565 | 0 | 14 | 48.2 | 286 | 462 | 627 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 58 | 111 | 14 | 12.0 | 29 | 102 | 203 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 169 | 1745 | 90 | 19.7 | 496 | 1276 | 1456 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 538 | 0 | 45 | 165.8 | 40 | 190 | 287 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 80.8 | 132 | 428 | 525 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 83.0 | 117 | 282 | 363 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 319 | 765 | 60 | 41.8 | 296 | 762 | 922 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 310 | 0 | 14 | 67.7 | 115 | 184 | 280 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 45 | 0 | 45 | 63.3 | 11 | 44 | 66 | 0 | — |
| ITEM-0051 | B - Core Products | Healthy | 269 | 633 | 60 | 39.2 | 276 | 695 | 840 | 0 | — |
| ITEM-0052 | B - Core Products | Healthy | 123 | 0 | 7 | 12.8 | 23 | 100 | 302 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 40 | 160 | 7 | 5.5 | 19 | 78 | 231 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3942 | 0 | 60 | 469.9 | 215 | 727 | 845 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 81 | 115 | 14 | 10.7 | 58 | 172 | 278 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 382 | 1960 | 90 | 21.3 | 680 | 2309 | 2560 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 56.5 | 410 | 758 | 993 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 339 | 0 | 45 | 88.4 | 61 | 238 | 318 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 65 | 110 | 14 | 12.9 | 29 | 105 | 210 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 37 | 49 | 30 | 21.9 | 15 | 68 | 119 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 310 | 0 | 14 | 51.6 | 35 | 126 | 252 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 385 | 325 | 60 | 70.1 | 229 | 564 | 680 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 168 | 1065 | 60 | 12.9 | 267 | 1063 | 1336 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 219 | 253 | 45 | 36.8 | 93 | 367 | 493 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 144 | 245 | 14 | 8.6 | 122 | 372 | 606 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 154 | 95 | 30 | 36.2 | 47 | 179 | 269 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 64 | 0 | 7 | 24.1 | 7 | 29 | 108 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 132.7 | 69 | 170 | 235 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 25 | 0 | 7 | 40.9 | 3 | 8 | 27 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 624 | 510 | 60 | 53.6 | 241 | 952 | 1196 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3266 | 0 | 90 | 773.5 | 130 | 515 | 603 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 52 | 0 | 14 | 25.9 | 10 | 41 | 101 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 33 | 28 | 45 | 36.7 | 13 | 55 | 82 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 441 | 909 | 90 | 49.0 | 406 | 1225 | 1495 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 245 | 0 | 7 | 134.5 | 5 | 20 | 75 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 142 | 446 | 546 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 265 | 495 | 45 | 24.5 | 171 | 670 | 897 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 419 | 0 | 45 | 177.9 | 29 | 138 | 209 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 443 | 464 | 90 | 64.6 | 211 | 835 | 979 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 206 | 0 | 7 | 17.7 | 30 | 124 | 368 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 445 | 0 | 14 | 43.2 | 60 | 215 | 431 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 239 | 0 | 60 | 91.9 | 55 | 214 | 269 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 548 | 0 | 14 | 41.5 | 258 | 456 | 734 | 0 | — |
| ITEM-0086 | C - Slow Moving | Stockout | 0 | 30 | 14 | 0.0 | 6 | 23 | 55 | 0 | 1 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 178 | 137 | 45 | 38.0 | 58 | 274 | 415 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 669 | 379 | 14 | 33.7 | 472 | 770 | 1048 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 19 | 45 | 30 | 13.2 | 13 | 58 | 102 | 0 | 14 |
| ITEM-0092 | B - Core Products | Healthy | 595 | 1118 | 90 | 49.0 | 369 | 1474 | 1728 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 679 | 0 | 7 | 41.7 | 257 | 388 | 730 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 8 | 103 | 7 | 1.6 | 14 | 53 | 155 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 6136 | 0 | 90 | 356.5 | 652 | 2219 | 2460 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 3062 | 0 | 60 | 215.0 | 365 | 1234 | 1434 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 115 | 110 | 7 | 23.7 | 81 | 120 | 222 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 62 | 0 | 7 | 11.6 | 17 | 60 | 173 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 51 | 72 | 14 | 16.3 | 19 | 66 | 132 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 90.1 | 465 | 1174 | 1418 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 109 | 59 | 45 | 56.4 | 25 | 114 | 172 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 213.4 | 243 | 657 | 752 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 252 | 310 | 45 | 35.1 | 115 | 446 | 596 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 722 | 1568 | 90 | 43.5 | 635 | 2146 | 2378 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 265 | 757 | 60 | 25.2 | 216 | 857 | 1077 | 0 | 26 |
| ITEM-0108 | C - Slow Moving | Excess | 409 | 0 | 30 | 191.7 | 56 | 123 | 187 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 818 | 365 | 90 | 96.1 | 261 | 1036 | 1215 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 178.9 | 92 | 254 | 334 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 988 | 1105 | 90 | 67.5 | 557 | 1890 | 2095 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 201 | 1576 | 60 | 10.5 | 490 | 1662 | 1931 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 128.2 | 545 | 956 | 1081 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 23 | 45 | 14 | 16.8 | 7 | 28 | 69 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 277 | 205 | 14 | 34.3 | 186 | 308 | 477 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 56 | 50 | 45 | 36.8 | 19 | 90 | 135 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 534 | 257 | 90 | 91.0 | 180 | 714 | 838 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 77 | 255 | 30 | 12.8 | 65 | 253 | 379 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 25 | 58 | 30 | 13.4 | 16 | 74 | 130 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 180 | 0 | 7 | 15.6 | 30 | 123 | 366 | 0 | — |
| ITEM-0122 | B - Core Products | Lead-time risk | 110 | 1013 | 45 | 10.1 | 390 | 893 | 1123 | 0 | 11 |
| ITEM-0123 | B - Core Products | Healthy | 193 | 136 | 14 | 34.7 | 129 | 213 | 329 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 122 | 209 | 14 | 12.8 | 56 | 199 | 398 | 0 | — |
| ITEM-0125 | B - Core Products | Reorder | 66 | 0 | 7 | 10.3 | 18 | 70 | 205 | 139 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Excess | 701 | 0 | 30 | 143.4 | 207 | 359 | 462 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 419 | 183 | 45 | 47.3 | 139 | 547 | 733 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1621 | 623 | 90 | 260.1 | 450 | 1018 | 1149 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 300 | 0 | 14 | 50.7 | 34 | 123 | 248 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 255 | 125 | 60 | 64.6 | 64 | 305 | 423 | 0 | — |
| ITEM-0134 | C - Slow Moving | Stockout | 0 | 175 | 90 | 0.0 | 31 | 143 | 179 | 0 | 1 |
| ITEM-0135 | A - Top Movers | Excess | 3150 | 0 | 60 | 230.1 | 350 | 1186 | 1377 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 51 | 43 | 45 | 51.6 | 27 | 73 | 103 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Stockout | 0 | 245 | 14 | 0.0 | 61 | 185 | 301 | 0 | 1 |
| ITEM-0139 | A - Top Movers | Healthy | 251 | 449 | 30 | 17.0 | 196 | 654 | 860 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 584 | 1087 | 60 | 32.5 | 459 | 1556 | 1808 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1723 | 0 | 45 | 171.7 | 157 | 619 | 830 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 116.6 | 593 | 1323 | 1575 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 356 | 455 | 45 | 34.2 | 164 | 643 | 862 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 230 | 0 | 7 | 19.2 | 33 | 129 | 380 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 689 | 0 | 60 | 142.6 | 101 | 396 | 498 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 627 | 0 | 90 | 211.3 | 92 | 362 | 425 | 0 | — |
| ITEM-0148 | B - Core Products | Healthy | 921 | 0 | 14 | 77.5 | 272 | 451 | 700 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 655 | 0 | 14 | 58.4 | 232 | 401 | 636 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 429 | 0 | 60 | 105.5 | 86 | 335 | 420 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 141 | 0 | 60 | 99.1 | 24 | 111 | 154 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 211 | 0 | 14 | 28.2 | 42 | 155 | 312 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 195 | 782 | 30 | 11.0 | 233 | 782 | 1030 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 656 | 0 | 7 | 30.4 | 309 | 482 | 785 | 0 | — |
