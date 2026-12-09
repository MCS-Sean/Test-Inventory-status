# Synthetic Inventory Health

**Simulation date: 2026-12-09**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 19 |
| Healthy | 104 |
| Lead-time risk | 5 |
| Reorder | 7 |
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
| ITEM-0001 | B - Core Products | Healthy | 404 | 295 | 30 | 30.2 | 141 | 556 | 836 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 258 | 0 | 7 | 30.0 | 106 | 175 | 356 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 599 | 872 | 60 | 39.5 | 390 | 1316 | 1528 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1637 | 0 | 45 | 369.2 | 72 | 276 | 370 | 0 | — |
| ITEM-0006 | B - Core Products | Reorder | 141 | 0 | 14 | 20.5 | 41 | 145 | 289 | 150 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 37 | 95 | 45 | 22.5 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | B - Core Products | Stockout | 0 | 220 | 14 | 0.0 | 38 | 132 | 264 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 127 | 0 | 60 | 84.7 | 25 | 117 | 162 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 381 | 0 | 90 | 187.4 | 64 | 250 | 292 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1308 | 765 | 60 | 82.7 | 833 | 1799 | 2020 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1050 | 0 | 7 | 114.0 | 228 | 302 | 431 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 189 | 175 | 90 | 69.1 | 65 | 314 | 396 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 43 | 310 | 7 | 3.2 | 35 | 142 | 422 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 92 | 0 | 7 | 42.7 | 24 | 42 | 106 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 69.8 | 79 | 211 | 297 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 249 | 145 | 45 | 40.1 | 97 | 383 | 514 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 921 | 0 | 30 | 273.6 | 38 | 143 | 214 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2306 | 0 | 60 | 223.6 | 214 | 843 | 1060 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 95 | 147 | 14 | 15.7 | 38 | 129 | 256 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 504 | 0 | 60 | 527.4 | 17 | 76 | 104 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1933 | 235 | 90 | 121.2 | 610 | 2061 | 2285 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 24 | 20 | 30 | 40.0 | 7 | 26 | 44 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 193 | 2443 | 60 | 9.8 | 1039 | 2238 | 2513 | 0 | 23 |
| ITEM-0028 | C - Slow Moving | Healthy | 93 | 0 | 30 | 46.5 | 18 | 80 | 140 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 832 | 0 | 90 | 157.6 | 162 | 643 | 754 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 12 | 30 | 7 | 17.4 | 9 | 15 | 36 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 915 | 0 | 14 | 184.6 | 30 | 105 | 209 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 89 | 265 | 60 | 20.9 | 68 | 328 | 456 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 90 | 155 | 45 | 25.1 | 59 | 225 | 300 | 0 | 26 |
| ITEM-0034 | C - Slow Moving | Excess | 574 | 0 | 60 | 426.9 | 52 | 135 | 175 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 148 | 245 | 14 | 13.1 | 65 | 235 | 473 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 39.9 | 98 | 142 | 255 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 59 | 80 | 14 | 15.3 | 23 | 81 | 162 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 189 | 181 | 30 | 21.6 | 93 | 365 | 549 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 426 | 320 | 30 | 28.8 | 156 | 614 | 924 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3939 | 0 | 60 | 495.8 | 208 | 693 | 804 | 0 | — |
| ITEM-0041 | A - Top Movers | Healthy | 565 | 0 | 14 | 48.2 | 286 | 462 | 627 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 24 | 111 | 14 | 4.8 | 31 | 107 | 213 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 169 | 1745 | 90 | 23.5 | 449 | 1105 | 1256 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 524 | 0 | 45 | 163.2 | 40 | 188 | 285 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 86.7 | 127 | 403 | 493 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 91.2 | 114 | 264 | 338 | 0 | — |
| ITEM-0047 | C - Slow Moving | Healthy | 319 | 765 | 60 | 43.5 | 226 | 674 | 894 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 310 | 0 | 14 | 71.0 | 114 | 180 | 272 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 41 | 25 | 45 | 55.1 | 11 | 46 | 68 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 18.7 | 297 | 764 | 925 | 0 | 19 |
| ITEM-0052 | B - Core Products | Healthy | 87 | 209 | 7 | 9.1 | 23 | 100 | 300 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 177 | 0 | 7 | 24.4 | 19 | 78 | 230 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3897 | 0 | 60 | 456.1 | 219 | 741 | 860 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 150 | 110 | 14 | 19.5 | 59 | 175 | 282 | 0 | — |
| ITEM-0056 | A - Top Movers | Reorder | 312 | 1960 | 90 | 17.6 | 674 | 2289 | 2538 | 270 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 56.5 | 410 | 758 | 993 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 321 | 0 | 45 | 83.3 | 62 | 240 | 321 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 153 | 0 | 14 | 30.1 | 29 | 106 | 213 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 31 | 49 | 30 | 18.6 | 15 | 67 | 117 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 291 | 0 | 14 | 49.4 | 34 | 123 | 246 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 56.2 | 236 | 603 | 729 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 114 | 1065 | 60 | 8.8 | 266 | 1058 | 1331 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 196 | 253 | 45 | 33.2 | 92 | 364 | 488 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 324 | 240 | 14 | 19.6 | 121 | 370 | 602 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 131 | 95 | 30 | 29.9 | 48 | 184 | 276 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 58 | 0 | 7 | 22.6 | 6 | 27 | 104 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 132.7 | 69 | 170 | 235 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 25 | 0 | 7 | 44.1 | 3 | 8 | 25 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 570 | 510 | 60 | 49.0 | 241 | 952 | 1196 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3238 | 0 | 90 | 745.3 | 134 | 530 | 621 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 47 | 0 | 14 | 23.6 | 10 | 40 | 100 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 32 | 28 | 45 | 37.9 | 12 | 51 | 77 | 0 | — |
| ITEM-0076 | B - Core Products | Healthy | 441 | 909 | 90 | 49.0 | 523 | 1342 | 1531 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 231 | 0 | 7 | 119.5 | 5 | 21 | 79 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 157 | 504 | 619 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 215 | 495 | 45 | 19.7 | 172 | 674 | 903 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 408 | 0 | 45 | 172.4 | 29 | 138 | 209 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 419 | 464 | 90 | 62.1 | 208 | 822 | 964 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 159 | 0 | 7 | 13.8 | 30 | 123 | 366 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 397 | 0 | 14 | 38.8 | 59 | 213 | 428 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 225 | 0 | 60 | 85.1 | 56 | 218 | 273 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 40.9 | 258 | 457 | 736 | 0 | — |
| ITEM-0086 | C - Slow Moving | Healthy | 26 | 0 | 14 | 22.7 | 6 | 24 | 58 | 0 | — |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 161 | 137 | 45 | 34.3 | 58 | 274 | 415 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 490 | 379 | 14 | 22.4 | 493 | 821 | 1127 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 14 | 45 | 30 | 9.8 | 13 | 58 | 101 | 0 | 10 |
| ITEM-0092 | B - Core Products | Healthy | 536 | 1118 | 90 | 43.6 | 374 | 1494 | 1752 | 0 | — |
| ITEM-0093 | A - Top Movers | Reorder | 438 | 0 | 7 | 23.1 | 331 | 483 | 749 | 315 | — |
| ITEM-0094 | B - Core Products | Healthy | 71 | 0 | 7 | 14.0 | 15 | 56 | 162 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 6049 | 0 | 90 | 347.2 | 660 | 2246 | 2490 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2993 | 0 | 60 | 206.7 | 371 | 1255 | 1457 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 225 | 0 | 7 | 46.3 | 81 | 120 | 222 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 33 | 125 | 7 | 6.0 | 17 | 61 | 177 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 38 | 72 | 14 | 12.0 | 19 | 67 | 133 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 90.1 | 465 | 1174 | 1418 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 92 | 59 | 45 | 44.8 | 26 | 121 | 183 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 213.4 | 243 | 657 | 752 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 238 | 310 | 45 | 34.3 | 112 | 432 | 578 | 0 | — |
| ITEM-0106 | A - Top Movers | Reorder | 610 | 1568 | 90 | 36.1 | 648 | 2185 | 2422 | 244 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 221 | 757 | 60 | 21.3 | 214 | 848 | 1066 | 0 | 22 |
| ITEM-0108 | C - Slow Moving | Excess | 381 | 0 | 30 | 161.7 | 60 | 134 | 204 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 786 | 365 | 90 | 92.3 | 261 | 1036 | 1215 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 181.1 | 92 | 252 | 331 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 932 | 1105 | 90 | 63.1 | 561 | 1906 | 2113 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 133 | 1576 | 60 | 7.1 | 479 | 1626 | 1889 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 128.2 | 545 | 956 | 1081 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 18 | 45 | 14 | 13.3 | 7 | 28 | 68 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 277 | 205 | 14 | 34.3 | 186 | 308 | 477 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 49 | 50 | 45 | 32.0 | 19 | 90 | 136 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 508 | 257 | 90 | 85.3 | 182 | 724 | 850 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 46 | 255 | 30 | 7.6 | 66 | 255 | 382 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 17 | 58 | 30 | 9.2 | 16 | 74 | 130 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 131 | 0 | 7 | 11.5 | 30 | 121 | 360 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 110 | 1013 | 45 | 10.3 | 388 | 880 | 1105 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 193 | 136 | 14 | 34.7 | 129 | 213 | 329 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 277 | 0 | 14 | 28.5 | 57 | 203 | 408 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 33 | 139 | 7 | 5.1 | 18 | 71 | 208 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 375 | 183 | 45 | 42.6 | 139 | 545 | 730 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1580 | 623 | 90 | 236.2 | 459 | 1068 | 1209 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 274 | 0 | 14 | 46.6 | 34 | 123 | 246 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 237 | 125 | 60 | 60.3 | 64 | 304 | 422 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 134 | 40 | 90 | 111.7 | 30 | 140 | 176 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 3087 | 0 | 60 | 224.1 | 353 | 1194 | 1387 | 0 | — |
| ITEM-0136 | C - Slow Moving | Reorder | 31 | 43 | 45 | 27.1 | 30 | 83 | 117 | 43 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Stockout | 0 | 245 | 14 | 0.0 | 64 | 193 | 313 | 0 | 1 |
| ITEM-0139 | A - Top Movers | Reorder | 433 | 211 | 30 | 29.5 | 195 | 651 | 856 | 212 | — |
| ITEM-0140 | A - Top Movers | Reorder | 753 | 817 | 60 | 41.5 | 464 | 1571 | 1824 | 254 | — |
| ITEM-0141 | B - Core Products | Excess | 1691 | 0 | 45 | 170.2 | 155 | 612 | 821 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 122.4 | 586 | 1282 | 1521 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 331 | 455 | 45 | 32.6 | 161 | 629 | 843 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 167 | 0 | 7 | 13.7 | 33 | 131 | 387 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 666 | 0 | 60 | 135.9 | 102 | 401 | 504 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 610 | 0 | 90 | 200.4 | 94 | 372 | 435 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 98.2 | 252 | 393 | 590 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 563 | 0 | 14 | 53.1 | 216 | 376 | 598 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 402 | 0 | 60 | 95.7 | 89 | 346 | 434 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 132 | 0 | 60 | 90.7 | 24 | 113 | 157 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 179 | 0 | 14 | 23.9 | 42 | 155 | 312 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 390 | 523 | 30 | 22.4 | 229 | 768 | 1011 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 656 | 0 | 7 | 32.3 | 306 | 469 | 754 | 0 | — |
