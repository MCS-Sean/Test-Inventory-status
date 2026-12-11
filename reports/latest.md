# Synthetic Inventory Health

**Simulation date: 2026-12-11**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 19 |
| Healthy | 109 |
| Lead-time risk | 6 |
| Reorder | 3 |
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
| ITEM-0001 | B - Core Products | Healthy | 381 | 295 | 30 | 28.4 | 141 | 557 | 839 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 163 | 235 | 7 | 16.9 | 114 | 192 | 395 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 784 | 656 | 60 | 52.2 | 387 | 1305 | 1515 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1616 | 0 | 45 | 353.0 | 75 | 286 | 382 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 131 | 150 | 14 | 19.1 | 41 | 144 | 289 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 35 | 95 | 45 | 21.3 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 105 | 90 | 14 | 16.5 | 48 | 144 | 233 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 124 | 0 | 60 | 82.1 | 25 | 118 | 163 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 373 | 0 | 90 | 178.6 | 65 | 256 | 299 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1220 | 765 | 60 | 72.6 | 853 | 1878 | 2113 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 951 | 0 | 7 | 92.2 | 235 | 318 | 462 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 186 | 175 | 90 | 68.6 | 64 | 311 | 393 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 326 | 0 | 7 | 24.4 | 35 | 142 | 423 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 87 | 0 | 7 | 39.3 | 24 | 42 | 109 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 69.8 | 79 | 211 | 297 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 239 | 145 | 45 | 38.5 | 97 | 383 | 514 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 914 | 0 | 30 | 269.7 | 38 | 144 | 215 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2294 | 0 | 60 | 226.1 | 211 | 830 | 1043 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 79 | 147 | 14 | 13.1 | 38 | 129 | 255 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 504 | 0 | 60 | 533.6 | 17 | 75 | 103 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1909 | 235 | 90 | 120.3 | 608 | 2052 | 2274 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 23 | 20 | 30 | 39.1 | 7 | 26 | 43 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 193 | 2443 | 60 | 9.8 | 1039 | 2238 | 2513 | 0 | 23 |
| ITEM-0028 | C - Slow Moving | Reorder | 83 | 0 | 30 | 39.9 | 18 | 83 | 145 | 62 | — |
| ITEM-0029 | B - Core Products | Healthy | 812 | 0 | 90 | 150.7 | 165 | 656 | 769 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 40 | 0 | 7 | 61.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 898 | 0 | 14 | 177.6 | 31 | 107 | 213 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 82 | 265 | 60 | 19.4 | 68 | 326 | 453 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 80 | 155 | 45 | 22.0 | 60 | 228 | 305 | 0 | 22 |
| ITEM-0034 | C - Slow Moving | Excess | 566 | 0 | 60 | 394.9 | 53 | 141 | 184 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 142 | 245 | 14 | 12.7 | 65 | 233 | 469 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 39.9 | 98 | 142 | 255 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 36 | 80 | 14 | 8.8 | 25 | 87 | 172 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 182 | 181 | 30 | 21.2 | 91 | 357 | 537 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 375 | 320 | 30 | 25.0 | 159 | 624 | 939 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3923 | 0 | 60 | 493.1 | 208 | 694 | 805 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 48.2 | 230 | 406 | 653 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 9 | 111 | 14 | 1.8 | 31 | 108 | 215 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1439 | 475 | 90 | 207.5 | 445 | 1076 | 1222 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 515 | 0 | 45 | 160.4 | 40 | 188 | 285 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 86.7 | 127 | 403 | 493 | 0 | — |
| ITEM-0046 | C - Slow Moving | Reorder | 177 | 98 | 60 | 59.4 | 125 | 307 | 396 | 121 | — |
| ITEM-0047 | C - Slow Moving | Healthy | 319 | 765 | 60 | 44.2 | 226 | 667 | 884 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 310 | 0 | 14 | 71.0 | 114 | 180 | 272 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 39 | 25 | 45 | 52.4 | 11 | 46 | 68 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 18.7 | 297 | 764 | 925 | 0 | 19 |
| ITEM-0052 | B - Core Products | Healthy | 80 | 209 | 7 | 8.5 | 23 | 99 | 296 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 165 | 0 | 7 | 22.9 | 19 | 77 | 228 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3883 | 0 | 60 | 455.0 | 218 | 739 | 858 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 138 | 110 | 14 | 18.0 | 59 | 174 | 282 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 579 | 1945 | 90 | 33.2 | 664 | 2253 | 2497 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 56.5 | 410 | 758 | 993 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 313 | 0 | 45 | 80.7 | 62 | 241 | 322 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 141 | 0 | 14 | 27.2 | 29 | 107 | 216 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 24 | 49 | 30 | 13.9 | 16 | 70 | 122 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 276 | 0 | 14 | 46.5 | 35 | 124 | 249 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 56.2 | 236 | 603 | 729 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 81 | 1065 | 60 | 6.2 | 269 | 1070 | 1346 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 186 | 253 | 45 | 31.3 | 93 | 366 | 491 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 295 | 240 | 14 | 17.8 | 121 | 369 | 601 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 112 | 95 | 30 | 24.6 | 50 | 192 | 287 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 51 | 0 | 7 | 19.6 | 6 | 27 | 105 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 149.5 | 65 | 154 | 212 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 23 | 0 | 7 | 41.4 | 3 | 8 | 25 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 549 | 510 | 60 | 46.7 | 243 | 960 | 1207 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3228 | 0 | 90 | 737.4 | 135 | 534 | 626 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 45 | 0 | 14 | 23.3 | 9 | 38 | 96 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 32 | 28 | 45 | 38.4 | 12 | 51 | 76 | 0 | — |
| ITEM-0076 | B - Core Products | Healthy | 441 | 909 | 90 | 49.0 | 523 | 1342 | 1531 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 220 | 0 | 7 | 110.0 | 6 | 22 | 82 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 157 | 499 | 612 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 188 | 495 | 45 | 17.1 | 173 | 679 | 910 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 402 | 0 | 45 | 168.3 | 30 | 140 | 212 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 409 | 464 | 90 | 60.6 | 208 | 822 | 964 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 129 | 0 | 7 | 11.2 | 30 | 123 | 366 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 371 | 0 | 14 | 36.0 | 59 | 214 | 431 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 224 | 0 | 60 | 86.5 | 55 | 213 | 268 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 40.9 | 258 | 457 | 736 | 0 | — |
| ITEM-0086 | C - Slow Moving | Healthy | 22 | 35 | 14 | 18.7 | 7 | 25 | 60 | 0 | — |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 154 | 137 | 45 | 32.8 | 58 | 275 | 416 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 490 | 379 | 14 | 22.4 | 493 | 821 | 1127 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 14 | 45 | 30 | 9.9 | 13 | 57 | 100 | 0 | 10 |
| ITEM-0092 | B - Core Products | Healthy | 510 | 1118 | 90 | 41.9 | 370 | 1479 | 1734 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 438 | 315 | 7 | 23.1 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Reorder | 54 | 0 | 7 | 10.5 | 15 | 56 | 164 | 110 | — |
| ITEM-0095 | A - Top Movers | Excess | 5998 | 0 | 90 | 339.1 | 669 | 2279 | 2527 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2966 | 0 | 60 | 205.2 | 370 | 1252 | 1455 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 225 | 0 | 7 | 46.3 | 81 | 120 | 222 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 12 | 125 | 7 | 2.1 | 18 | 63 | 182 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 33 | 72 | 14 | 10.4 | 19 | 67 | 134 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 97.3 | 448 | 1105 | 1330 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 87 | 59 | 45 | 41.9 | 26 | 122 | 184 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 213.4 | 243 | 657 | 752 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 222 | 310 | 45 | 32.1 | 112 | 431 | 576 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 601 | 1812 | 90 | 36.0 | 642 | 2161 | 2395 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 190 | 757 | 60 | 18.1 | 216 | 856 | 1077 | 0 | 19 |
| ITEM-0108 | C - Slow Moving | Excess | 356 | 0 | 30 | 155.5 | 58 | 129 | 198 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 768 | 365 | 90 | 89.6 | 262 | 1042 | 1222 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 188.3 | 91 | 245 | 321 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 909 | 1105 | 90 | 61.4 | 562 | 1910 | 2118 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 112 | 1576 | 60 | 6.0 | 476 | 1615 | 1876 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 134.0 | 541 | 935 | 1054 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 17 | 45 | 14 | 13.0 | 7 | 27 | 66 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 277 | 205 | 14 | 34.3 | 186 | 308 | 477 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 46 | 50 | 45 | 30.0 | 19 | 90 | 136 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Lead-time risk | 495 | 257 | 90 | 82.5 | 183 | 729 | 855 | 0 | 104 |
| ITEM-0119 | B - Core Products | Healthy | 34 | 255 | 30 | 5.7 | 64 | 249 | 374 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 14 | 113 | 30 | 7.6 | 16 | 74 | 129 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 98 | 245 | 7 | 8.5 | 31 | 124 | 368 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 110 | 1013 | 45 | 10.3 | 388 | 880 | 1105 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 173 | 136 | 14 | 29.9 | 130 | 217 | 338 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 241 | 0 | 14 | 24.3 | 59 | 208 | 417 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 18 | 139 | 7 | 2.8 | 18 | 71 | 208 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 354 | 377 | 45 | 40.1 | 139 | 546 | 731 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1580 | 623 | 90 | 236.2 | 459 | 1068 | 1209 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 268 | 0 | 14 | 46.1 | 34 | 122 | 244 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 230 | 125 | 60 | 58.8 | 64 | 303 | 420 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 133 | 40 | 90 | 112.9 | 30 | 138 | 173 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 3049 | 0 | 60 | 219.9 | 356 | 1202 | 1396 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 31 | 86 | 45 | 27.1 | 30 | 83 | 117 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 125 | 110 | 14 | 14.4 | 64 | 195 | 317 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 420 | 423 | 30 | 29.2 | 192 | 638 | 839 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 725 | 1071 | 60 | 40.3 | 461 | 1560 | 1812 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1679 | 0 | 45 | 170.6 | 154 | 607 | 814 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 126.6 | 583 | 1256 | 1487 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 315 | 455 | 45 | 31.5 | 158 | 618 | 828 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 136 | 0 | 7 | 11.3 | 33 | 130 | 384 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 653 | 0 | 60 | 132.4 | 103 | 404 | 508 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 595 | 0 | 90 | 189.2 | 98 | 385 | 451 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 98.2 | 252 | 393 | 590 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 563 | 0 | 14 | 53.1 | 216 | 376 | 598 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 391 | 0 | 60 | 92.6 | 89 | 347 | 436 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 128 | 0 | 60 | 86.6 | 25 | 116 | 160 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 169 | 0 | 14 | 22.7 | 42 | 154 | 310 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 340 | 523 | 30 | 19.4 | 231 | 775 | 1020 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 656 | 0 | 7 | 32.3 | 306 | 469 | 754 | 0 | — |
