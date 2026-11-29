# Synthetic Inventory Health

**Simulation date: 2026-11-29**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 22 |
| Healthy | 104 |
| Lead-time risk | 8 |
| Reorder | 1 |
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
| ITEM-0001 | B - Core Products | Healthy | 224 | 597 | 30 | 16.7 | 141 | 557 | 839 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 319 | 0 | 7 | 39.4 | 103 | 168 | 338 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 300 | 1107 | 60 | 19.8 | 391 | 1316 | 1528 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1710 | 0 | 45 | 419.3 | 66 | 254 | 340 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 213 | 0 | 14 | 30.6 | 41 | 146 | 292 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 56 | 46 | 45 | 36.3 | 20 | 92 | 138 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 91 | 130 | 14 | 15.5 | 42 | 131 | 213 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 148 | 0 | 60 | 104.9 | 24 | 111 | 153 | 0 | — |
| ITEM-0010 | B - Core Products | Excess | 414 | 0 | 90 | 225.8 | 57 | 224 | 263 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1422 | 765 | 60 | 97.7 | 802 | 1690 | 1894 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1111 | 0 | 7 | 91.3 | 272 | 370 | 540 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 222 | 90 | 90 | 83.2 | 63 | 306 | 386 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 186 | 0 | 7 | 14.0 | 34 | 141 | 419 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 101 | 0 | 7 | 49.1 | 24 | 41 | 103 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 147 | 80 | 45 | 57.3 | 75 | 194 | 271 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 154 | 300 | 45 | 24.6 | 98 | 386 | 518 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 980 | 0 | 30 | 327.9 | 34 | 127 | 190 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2417 | 0 | 60 | 233.9 | 214 | 845 | 1062 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 54 | 135 | 14 | 9.7 | 33 | 117 | 235 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 517 | 0 | 60 | 581.6 | 16 | 71 | 97 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 2108 | 0 | 90 | 134.0 | 603 | 2035 | 2255 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 11 | 20 | 30 | 21.1 | 6 | 23 | 38 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 436 | 1299 | 60 | 23.9 | 1007 | 2119 | 2374 | 639 | 38 |
| ITEM-0028 | C - Slow Moving | Healthy | 117 | 0 | 30 | 60.5 | 17 | 77 | 135 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 911 | 0 | 90 | 183.0 | 152 | 605 | 710 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 29 | 0 | 7 | 45.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 999 | 0 | 14 | 214.6 | 28 | 98 | 196 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 129 | 265 | 60 | 30.1 | 69 | 331 | 460 | 0 | — |
| ITEM-0033 | B - Core Products | Healthy | 149 | 75 | 45 | 45.5 | 53 | 204 | 273 | 0 | — |
| ITEM-0034 | C - Slow Moving | Excess | 616 | 0 | 60 | 416.8 | 59 | 150 | 194 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 255 | 0 | 14 | 22.7 | 65 | 234 | 470 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 32.2 | 108 | 162 | 303 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 23 | 90 | 14 | 6.1 | 23 | 80 | 159 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 95 | 364 | 30 | 11.0 | 92 | 359 | 540 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 252 | 635 | 30 | 16.9 | 158 | 620 | 933 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 4086 | 0 | 60 | 570.1 | 184 | 622 | 722 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 46.1 | 232 | 416 | 674 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 110 | 0 | 14 | 24.1 | 27 | 96 | 191 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 295 | 1745 | 90 | 41.2 | 434 | 1087 | 1237 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 557 | 0 | 45 | 169.4 | 40 | 192 | 290 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 306 | 235 | 90 | 111.0 | 115 | 366 | 449 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 75.8 | 120 | 301 | 389 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 35 | 1050 | 60 | 4.1 | 312 | 834 | 1013 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 371 | 0 | 14 | 81.6 | 117 | 186 | 281 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 52 | 0 | 45 | 75.5 | 11 | 43 | 64 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 269 | 465 | 60 | 36.0 | 288 | 745 | 902 | 168 | 36 |
| ITEM-0052 | B - Core Products | Healthy | 170 | 0 | 7 | 17.4 | 23 | 102 | 307 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 82 | 0 | 7 | 11.5 | 20 | 78 | 228 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 4031 | 0 | 60 | 509.5 | 202 | 685 | 796 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 47 | 215 | 14 | 6.3 | 56 | 168 | 271 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 505 | 1960 | 90 | 28.2 | 680 | 2309 | 2560 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 851 | 305 | 30 | 75.8 | 410 | 758 | 994 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 367 | 0 | 45 | 97.4 | 60 | 234 | 313 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 90 | 110 | 14 | 17.5 | 29 | 107 | 215 | 0 | — |
| ITEM-0062 | C - Slow Moving | Lead-time risk | 6 | 92 | 30 | 3.8 | 15 | 65 | 113 | 0 | 4 |
| ITEM-0063 | B - Core Products | Healthy | 352 | 0 | 14 | 59.3 | 35 | 124 | 249 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 457 | 160 | 60 | 91.8 | 207 | 511 | 616 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 250 | 1065 | 60 | 19.3 | 265 | 1055 | 1327 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 126 | 252 | 45 | 21.0 | 94 | 371 | 497 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 251 | 245 | 14 | 15.0 | 123 | 375 | 609 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 190 | 0 | 30 | 46.5 | 45 | 172 | 258 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 84 | 0 | 7 | 31.9 | 6 | 28 | 107 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 127.5 | 69 | 174 | 242 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 27 | 0 | 7 | 43.4 | 3 | 8 | 27 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 667 | 510 | 60 | 56.2 | 245 | 969 | 1219 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3304 | 0 | 90 | 812.5 | 125 | 496 | 581 | 0 | — |
| ITEM-0074 | C - Slow Moving | Stockout | 0 | 60 | 14 | 0.0 | 10 | 40 | 100 | 0 | 1 |
| ITEM-0075 | C - Slow Moving | Healthy | 37 | 28 | 45 | 39.6 | 13 | 56 | 84 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 441 | 909 | 90 | 49.0 | 406 | 1225 | 1495 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 257 | 0 | 7 | 141.0 | 5 | 20 | 75 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 128 | 381 | 465 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 313 | 495 | 45 | 28.1 | 176 | 690 | 924 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 430 | 0 | 45 | 181.7 | 29 | 138 | 209 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 491 | 464 | 90 | 71.6 | 212 | 836 | 980 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 40 | 245 | 7 | 3.4 | 30 | 124 | 370 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 517 | 0 | 14 | 51.2 | 59 | 211 | 423 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 262 | 0 | 60 | 107.2 | 52 | 202 | 253 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 635 | 0 | 14 | 48.5 | 257 | 454 | 729 | 0 | — |
| ITEM-0086 | C - Slow Moving | Lead-time risk | 4 | 30 | 14 | 3.9 | 6 | 22 | 53 | 0 | 4 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 205 | 137 | 45 | 44.4 | 57 | 270 | 409 | 0 | — |
| ITEM-0089 | B - Core Products | Healthy | 899 | 0 | 14 | 52.0 | 349 | 609 | 972 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 25 | 45 | 30 | 16.9 | 13 | 59 | 104 | 0 | 17 |
| ITEM-0092 | B - Core Products | Healthy | 672 | 853 | 90 | 55.0 | 372 | 1485 | 1741 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 679 | 0 | 7 | 38.3 | 263 | 405 | 778 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 58 | 0 | 7 | 12.5 | 12 | 50 | 147 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 6219 | 0 | 90 | 354.9 | 663 | 2258 | 2503 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 3148 | 0 | 60 | 222.6 | 363 | 1226 | 1424 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 202 | 0 | 7 | 51.9 | 72 | 104 | 185 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 5 | 115 | 7 | 1.0 | 15 | 55 | 160 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 16 | 65 | 14 | 5.3 | 18 | 63 | 126 | 0 | — |
| ITEM-0101 | A - Top Movers | Healthy | 1046 | 675 | 60 | 80.9 | 605 | 1394 | 1575 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 125 | 0 | 45 | 67.4 | 24 | 110 | 166 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 183.4 | 276 | 758 | 869 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 310 | 160 | 45 | 44.3 | 113 | 435 | 582 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 837 | 1568 | 90 | 49.6 | 647 | 2184 | 2421 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 311 | 757 | 60 | 28.7 | 223 | 885 | 1113 | 0 | 29 |
| ITEM-0108 | C - Slow Moving | Excess | 433 | 0 | 30 | 232.0 | 53 | 111 | 167 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 877 | 185 | 90 | 103.6 | 258 | 1029 | 1207 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 157.7 | 100 | 284 | 375 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 1082 | 890 | 90 | 73.5 | 561 | 1901 | 2107 | 0 | — |
| ITEM-0112 | A - Top Movers | Reorder | 319 | 1301 | 60 | 16.9 | 481 | 1631 | 1895 | 275 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 92.6 | 625 | 1194 | 1367 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 34 | 0 | 14 | 24.7 | 7 | 28 | 69 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 343 | 0 | 14 | 45.4 | 181 | 295 | 453 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 64 | 50 | 45 | 41.1 | 19 | 91 | 138 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 570 | 257 | 90 | 97.7 | 179 | 710 | 833 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 108 | 255 | 30 | 17.9 | 65 | 252 | 379 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 34 | 58 | 30 | 18.3 | 16 | 74 | 130 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 252 | 0 | 7 | 21.7 | 30 | 124 | 368 | 0 | — |
| ITEM-0122 | B - Core Products | Lead-time risk | 110 | 1013 | 45 | 10.1 | 390 | 893 | 1123 | 0 | 11 |
| ITEM-0123 | B - Core Products | Healthy | 63 | 222 | 14 | 13.9 | 121 | 189 | 285 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 177 | 209 | 14 | 18.9 | 56 | 197 | 394 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 111 | 0 | 7 | 17.7 | 17 | 68 | 199 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | A - Top Movers | Excess | 748 | 0 | 30 | 171.3 | 251 | 387 | 448 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 285 | 374 | 45 | 32.4 | 138 | 543 | 728 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1621 | 623 | 90 | 191.5 | 542 | 1313 | 1491 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 331 | 0 | 14 | 56.0 | 34 | 123 | 247 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 150 | 255 | 60 | 38.1 | 64 | 304 | 422 | 0 | — |
| ITEM-0134 | C - Slow Moving | Stockout | 0 | 175 | 90 | 0.0 | 30 | 138 | 173 | 0 | 1 |
| ITEM-0135 | A - Top Movers | Excess | 3233 | 0 | 60 | 236.8 | 349 | 1182 | 1374 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 51 | 43 | 45 | 51.6 | 27 | 73 | 103 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Lead-time risk | 53 | 135 | 14 | 6.8 | 58 | 176 | 285 | 0 | 7 |
| ITEM-0139 | A - Top Movers | Healthy | 323 | 449 | 30 | 21.5 | 199 | 666 | 876 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 658 | 1087 | 60 | 35.6 | 471 | 1599 | 1857 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1779 | 0 | 45 | 181.3 | 154 | 606 | 812 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1259 | 315 | 60 | 109.6 | 569 | 1270 | 1512 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 421 | 229 | 45 | 40.3 | 165 | 646 | 866 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 290 | 0 | 7 | 24.0 | 33 | 130 | 384 | 0 | — |
| ITEM-0145 | B - Core Products | Excess | 730 | 0 | 60 | 157.2 | 96 | 380 | 477 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Excess | 652 | 0 | 90 | 224.8 | 90 | 354 | 415 | 0 | — |
| ITEM-0148 | B - Core Products | Healthy | 921 | 0 | 14 | 69.8 | 283 | 481 | 759 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 655 | 0 | 14 | 58.4 | 232 | 401 | 636 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 466 | 0 | 60 | 119.1 | 82 | 321 | 403 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 154 | 0 | 60 | 113.6 | 23 | 106 | 147 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 251 | 0 | 14 | 33.1 | 43 | 157 | 316 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 300 | 514 | 30 | 16.5 | 240 | 805 | 1059 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 475 | 371 | 7 | 22.3 | 315 | 486 | 784 | 0 | — |
