# Synthetic Inventory Health

**Simulation date: 2026-12-19**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 101 |
| Lead-time risk | 11 |
| Reorder | 5 |
| Stockout | 1 |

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
| ITEM-0001 | B - Core Products | Healthy | 302 | 295 | 30 | 23.2 | 138 | 542 | 815 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 357 | 0 | 7 | 40.5 | 108 | 179 | 364 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 667 | 656 | 60 | 43.8 | 391 | 1320 | 1533 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1562 | 0 | 45 | 319.5 | 80 | 305 | 408 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 202 | 0 | 14 | 28.1 | 42 | 150 | 301 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 24 | 95 | 45 | 14.9 | 21 | 96 | 144 | 0 | — |
| ITEM-0008 | B - Core Products | Healthy | 143 | 0 | 14 | 22.1 | 39 | 137 | 273 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 101 | 47 | 60 | 61.4 | 28 | 129 | 178 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 342 | 0 | 90 | 150.1 | 71 | 279 | 327 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 969 | 1260 | 60 | 49.5 | 929 | 2124 | 2399 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 899 | 0 | 7 | 84.4 | 236 | 322 | 471 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 168 | 175 | 90 | 63.5 | 63 | 304 | 383 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 225 | 0 | 7 | 16.9 | 44 | 151 | 337 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 54 | 0 | 7 | 20.9 | 26 | 47 | 124 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 196 | 100 | 45 | 90.5 | 67 | 167 | 232 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 188 | 275 | 45 | 30.1 | 98 | 386 | 518 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 866 | 0 | 30 | 234.8 | 42 | 157 | 234 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2201 | 0 | 60 | 216.7 | 211 | 831 | 1044 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 157 | 0 | 14 | 24.6 | 40 | 136 | 270 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 490 | 0 | 60 | 479.3 | 18 | 81 | 112 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1792 | 475 | 90 | 112.7 | 608 | 2055 | 2278 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 18 | 20 | 30 | 30.0 | 7 | 26 | 44 | 0 | — |
| ITEM-0027 | A - Top Movers | Healthy | 426 | 2189 | 60 | 24.6 | 964 | 2021 | 2264 | 0 | — |
| ITEM-0028 | C - Slow Moving | Lead-time risk | 48 | 62 | 30 | 20.8 | 21 | 93 | 162 | 0 | 21 |
| ITEM-0029 | B - Core Products | Healthy | 747 | 0 | 90 | 130.5 | 176 | 697 | 817 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 40 | 0 | 7 | 61.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 836 | 0 | 14 | 152.6 | 33 | 116 | 231 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 41 | 395 | 60 | 9.6 | 69 | 331 | 460 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 36 | 240 | 45 | 9.3 | 64 | 243 | 325 | 0 | 10 |
| ITEM-0034 | C - Slow Moving | Excess | 556 | 0 | 60 | 360.0 | 55 | 150 | 196 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 308 | 0 | 14 | 27.9 | 65 | 231 | 463 | 0 | — |
| ITEM-0036 | B - Core Products | Lead-time risk | 9 | 170 | 7 | 1.4 | 105 | 158 | 297 | 0 | 2 |
| ITEM-0037 | B - Core Products | Healthy | 63 | 95 | 14 | 13.9 | 28 | 97 | 192 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 110 | 367 | 30 | 13.0 | 90 | 352 | 530 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 262 | 640 | 30 | 17.6 | 158 | 619 | 930 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3815 | 0 | 60 | 443.6 | 226 | 751 | 871 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 440 | 0 | 14 | 41.4 | 212 | 372 | 595 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 35 | 122 | 14 | 6.3 | 35 | 119 | 236 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1222 | 475 | 90 | 135.8 | 510 | 1329 | 1518 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 481 | 0 | 45 | 144.3 | 41 | 195 | 295 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 229 | 235 | 90 | 74.7 | 129 | 409 | 501 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 758 | 260 | 60 | 101.8 | 299 | 754 | 910 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 153 | 205 | 14 | 29.2 | 126 | 205 | 315 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 29 | 25 | 45 | 36.8 | 12 | 49 | 72 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 21.3 | 281 | 691 | 832 | 0 | 22 |
| ITEM-0052 | B - Core Products | Healthy | 195 | 0 | 7 | 20.5 | 24 | 100 | 300 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 117 | 0 | 7 | 16.5 | 19 | 76 | 225 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3759 | 0 | 60 | 406.6 | 238 | 802 | 932 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 54 | 230 | 14 | 6.7 | 62 | 184 | 297 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 445 | 1945 | 90 | 25.9 | 656 | 2223 | 2464 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 98.9 | 285 | 484 | 618 | 0 | — |
| ITEM-0060 | B - Core Products | Reorder | 258 | 0 | 45 | 60.8 | 68 | 264 | 353 | 95 | — |
| ITEM-0061 | B - Core Products | Healthy | 107 | 0 | 14 | 21.3 | 29 | 105 | 210 | 0 | — |
| ITEM-0062 | C - Slow Moving | Lead-time risk | 45 | 52 | 30 | 23.5 | 17 | 77 | 134 | 0 | 24 |
| ITEM-0063 | B - Core Products | Healthy | 212 | 0 | 14 | 34.7 | 36 | 128 | 256 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 62.1 | 223 | 556 | 670 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 225 | 1110 | 60 | 16.9 | 273 | 1087 | 1367 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 145 | 253 | 45 | 24.3 | 93 | 368 | 494 | 0 | — |
| ITEM-0067 | A - Top Movers | Reorder | 126 | 240 | 14 | 7.5 | 123 | 376 | 613 | 250 | — |
| ITEM-0068 | B - Core Products | Healthy | 54 | 195 | 30 | 11.1 | 54 | 205 | 307 | 0 | — |
| ITEM-0069 | C - Slow Moving | Reorder | 27 | 0 | 7 | 10.1 | 7 | 29 | 109 | 85 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 256 | 0 | 45 | 132.4 | 66 | 155 | 213 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 20 | 0 | 7 | 39.1 | 3 | 8 | 23 | 0 | — |
| ITEM-0072 | B - Core Products | Reorder | 455 | 510 | 60 | 38.4 | 245 | 969 | 1218 | 253 | — |
| ITEM-0073 | B - Core Products | Excess | 3168 | 0 | 90 | 664.6 | 147 | 581 | 681 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 28 | 59 | 14 | 14.2 | 10 | 40 | 99 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 28 | 28 | 45 | 35.0 | 12 | 49 | 73 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 193 | 0 | 7 | 89.5 | 6 | 24 | 88 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 695 | 90 | 0.0 | 169 | 562 | 691 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 67 | 755 | 45 | 5.9 | 179 | 699 | 937 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 383 | 0 | 45 | 158.8 | 30 | 141 | 214 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 351 | 464 | 90 | 52.9 | 205 | 809 | 948 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 46 | 245 | 7 | 4.0 | 30 | 123 | 365 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 294 | 0 | 14 | 29.3 | 58 | 209 | 420 | 0 | — |
| ITEM-0084 | B - Core Products | Lead-time risk | 179 | 55 | 60 | 60.8 | 62 | 242 | 304 | 70 | 80 |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 46.9 | 238 | 412 | 654 | 0 | — |
| ITEM-0086 | C - Slow Moving | Lead-time risk | 5 | 35 | 14 | 3.9 | 7 | 26 | 64 | 0 | 4 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 110 | 283 | 45 | 23.0 | 59 | 279 | 423 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 37.6 | 491 | 816 | 1119 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 3 | 90 | 30 | 2.1 | 13 | 58 | 102 | 0 | 3 |
| ITEM-0092 | B - Core Products | Healthy | 420 | 1118 | 90 | 34.6 | 369 | 1473 | 1727 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 753 | 0 | 7 | 39.7 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 92 | 0 | 7 | 16.4 | 16 | 61 | 180 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5847 | 0 | 90 | 338.6 | 652 | 2224 | 2465 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2856 | 0 | 60 | 200.7 | 364 | 1233 | 1432 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 106 | 170 | 7 | 17.2 | 95 | 145 | 275 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Reorder | 63 | 0 | 7 | 10.4 | 20 | 69 | 196 | 135 | — |
| ITEM-0100 | B - Core Products | Healthy | 57 | 76 | 14 | 16.5 | 21 | 73 | 145 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1326 | 395 | 60 | 135.5 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Lead-time risk | 57 | 125 | 45 | 24.9 | 29 | 135 | 203 | 0 | 25 |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Excess | 970 | 267 | 90 | 334.5 | 175 | 439 | 500 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 162 | 310 | 45 | 22.6 | 115 | 445 | 595 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 474 | 1812 | 90 | 28.7 | 636 | 2140 | 2371 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 109 | 757 | 60 | 10.5 | 213 | 846 | 1064 | 0 | 11 |
| ITEM-0108 | C - Slow Moving | Excess | 356 | 0 | 30 | 159.4 | 58 | 128 | 195 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 692 | 550 | 90 | 79.5 | 266 | 1058 | 1241 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 414 | 0 | 60 | 146.7 | 95 | 268 | 352 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 804 | 1325 | 90 | 53.9 | 565 | 1922 | 2131 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 257 | 1572 | 60 | 14.0 | 470 | 1592 | 1850 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 46 | 0 | 14 | 32.9 | 7 | 28 | 70 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 84 | 50 | 45 | 54.8 | 19 | 90 | 136 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 568 | 263 | 90 | 94.8 | 183 | 728 | 854 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 233 | 140 | 30 | 37.7 | 67 | 259 | 389 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 57 | 55 | 30 | 32.5 | 15 | 70 | 123 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 237 | 0 | 7 | 20.5 | 32 | 125 | 368 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 249 | 807 | 45 | 25.2 | 374 | 829 | 1037 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 173 | 136 | 14 | 32.6 | 127 | 207 | 318 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 150 | 213 | 14 | 14.8 | 60 | 213 | 426 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 102 | 0 | 7 | 15.5 | 18 | 71 | 209 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 620 | 0 | 30 | 107.1 | 217 | 397 | 519 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 289 | 377 | 45 | 32.4 | 140 | 551 | 739 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1287 | 623 | 90 | 129.4 | 603 | 1508 | 1717 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 225 | 0 | 14 | 38.6 | 34 | 122 | 244 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 200 | 125 | 60 | 53.1 | 61 | 291 | 404 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 120 | 40 | 90 | 95.6 | 31 | 146 | 183 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 2940 | 0 | 60 | 209.7 | 359 | 1215 | 1411 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 74 | 43 | 45 | 72.4 | 28 | 76 | 106 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 148 | 135 | 14 | 16.4 | 66 | 202 | 328 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 311 | 423 | 30 | 21.8 | 190 | 632 | 832 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 617 | 1071 | 60 | 35.1 | 452 | 1525 | 1772 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1597 | 0 | 45 | 160.8 | 155 | 612 | 821 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 242 | 455 | 45 | 25.1 | 153 | 597 | 799 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 44 | 255 | 7 | 3.7 | 31 | 126 | 372 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 590 | 0 | 60 | 112.3 | 111 | 432 | 542 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 552 | 0 | 90 | 164.0 | 105 | 412 | 483 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 332 | 106 | 60 | 71.5 | 98 | 382 | 479 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 812 | 200 | 90 | 141.1 | 366 | 890 | 1011 | 0 | — |
| ITEM-0154 | C - Slow Moving | Lead-time risk | 103 | 50 | 60 | 62.2 | 28 | 129 | 179 | 0 | 63 |
| ITEM-0155 | B - Core Products | Healthy | 106 | 160 | 14 | 14.1 | 43 | 156 | 314 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 454 | 528 | 30 | 25.4 | 233 | 787 | 1037 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 456 | 0 | 7 | 24.0 | 297 | 449 | 715 | 0 | — |
