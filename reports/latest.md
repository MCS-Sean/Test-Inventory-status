# Synthetic Inventory Health

**Simulation date: 2026-12-12**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 19 |
| Healthy | 104 |
| Lead-time risk | 7 |
| Reorder | 7 |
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
| ITEM-0001 | B - Core Products | Healthy | 365 | 295 | 30 | 27.1 | 142 | 560 | 843 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 163 | 235 | 7 | 17.4 | 114 | 190 | 387 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 766 | 656 | 60 | 50.7 | 388 | 1310 | 1521 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1605 | 0 | 45 | 344.7 | 76 | 291 | 388 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 121 | 150 | 14 | 17.5 | 41 | 145 | 291 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 33 | 95 | 45 | 20.2 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 92 | 90 | 14 | 14.2 | 49 | 147 | 238 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 121 | 0 | 60 | 78.9 | 26 | 120 | 166 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 367 | 0 | 90 | 172.0 | 67 | 262 | 306 | 0 | — |
| ITEM-0011 | A - Top Movers | Reorder | 1052 | 765 | 60 | 56.4 | 911 | 2050 | 2311 | 495 | — |
| ITEM-0012 | A - Top Movers | Excess | 951 | 0 | 7 | 92.2 | 235 | 318 | 462 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 184 | 175 | 90 | 68.4 | 64 | 309 | 390 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 320 | 0 | 7 | 24.0 | 35 | 142 | 422 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 87 | 0 | 7 | 39.3 | 24 | 42 | 109 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 81.1 | 71 | 185 | 259 | 0 | — |
| ITEM-0017 | B - Core Products | Reorder | 235 | 145 | 45 | 38.2 | 96 | 380 | 509 | 130 | — |
| ITEM-0018 | B - Core Products | Excess | 908 | 0 | 30 | 265.3 | 39 | 146 | 217 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2280 | 0 | 60 | 223.8 | 212 | 834 | 1048 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 71 | 147 | 14 | 11.7 | 38 | 129 | 256 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 501 | 0 | 60 | 512.4 | 18 | 78 | 107 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1902 | 235 | 90 | 120.4 | 606 | 2044 | 2265 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 23 | 20 | 30 | 39.8 | 7 | 25 | 43 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 193 | 2443 | 60 | 10.0 | 1037 | 2219 | 2490 | 0 | 24 |
| ITEM-0028 | C - Slow Moving | Lead-time risk | 79 | 62 | 30 | 37.6 | 19 | 85 | 148 | 0 | 38 |
| ITEM-0029 | B - Core Products | Healthy | 811 | 0 | 90 | 151.1 | 165 | 654 | 767 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 40 | 0 | 7 | 61.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 889 | 0 | 14 | 172.4 | 31 | 109 | 217 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 75 | 265 | 60 | 17.6 | 68 | 328 | 456 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 72 | 155 | 45 | 19.4 | 61 | 232 | 310 | 85 | 20 |
| ITEM-0034 | C - Slow Moving | Excess | 566 | 0 | 60 | 394.9 | 53 | 141 | 184 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 129 | 245 | 14 | 11.5 | 65 | 234 | 470 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 50.1 | 87 | 122 | 213 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 31 | 80 | 14 | 7.5 | 25 | 87 | 174 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 179 | 181 | 30 | 21.0 | 91 | 355 | 534 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 362 | 320 | 30 | 24.2 | 159 | 622 | 936 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3914 | 0 | 60 | 489.9 | 209 | 697 | 809 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 48.2 | 230 | 406 | 653 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 111 | 0 | 14 | 21.6 | 31 | 108 | 216 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1374 | 475 | 90 | 179.5 | 465 | 1162 | 1323 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 510 | 0 | 45 | 158.3 | 40 | 189 | 285 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 86.7 | 127 | 403 | 493 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 319 | 765 | 60 | 44.2 | 291 | 732 | 884 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 310 | 0 | 14 | 71.0 | 114 | 180 | 272 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 37 | 25 | 45 | 49.0 | 11 | 46 | 69 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 18.7 | 297 | 764 | 925 | 0 | 19 |
| ITEM-0052 | B - Core Products | Healthy | 65 | 209 | 7 | 6.9 | 24 | 100 | 299 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 157 | 0 | 7 | 21.8 | 19 | 77 | 229 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3864 | 0 | 60 | 445.8 | 222 | 751 | 872 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 133 | 110 | 14 | 17.5 | 58 | 172 | 279 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 565 | 1945 | 90 | 32.7 | 658 | 2231 | 2473 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 56.9 | 410 | 756 | 989 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 305 | 0 | 45 | 77.5 | 63 | 244 | 327 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 136 | 0 | 14 | 26.4 | 29 | 107 | 215 | 0 | — |
| ITEM-0062 | C - Slow Moving | Reorder | 21 | 49 | 30 | 12.1 | 16 | 70 | 122 | 52 | — |
| ITEM-0063 | B - Core Products | Healthy | 267 | 0 | 14 | 45.1 | 35 | 124 | 249 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 56.2 | 236 | 603 | 729 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 328 | 805 | 60 | 25.1 | 268 | 1066 | 1341 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 184 | 253 | 45 | 31.2 | 92 | 364 | 488 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 267 | 240 | 14 | 16.1 | 122 | 371 | 604 | 0 | — |
| ITEM-0068 | B - Core Products | Reorder | 100 | 95 | 30 | 21.5 | 51 | 195 | 293 | 100 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 48 | 0 | 7 | 18.3 | 6 | 27 | 106 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 276 | 0 | 45 | 132.8 | 66 | 162 | 224 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 22 | 0 | 7 | 38.8 | 3 | 8 | 25 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 540 | 510 | 60 | 46.1 | 242 | 957 | 1203 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3219 | 0 | 90 | 720.7 | 137 | 544 | 638 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 43 | 0 | 14 | 22.1 | 9 | 39 | 97 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 32 | 28 | 45 | 39.5 | 12 | 50 | 74 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 441 | 909 | 90 | 49.0 | 406 | 1225 | 1495 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 218 | 0 | 7 | 110.2 | 5 | 21 | 81 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 161 | 523 | 643 | 0 | 1 |
| ITEM-0079 | B - Core Products | Lead-time risk | 168 | 495 | 45 | 15.1 | 175 | 687 | 921 | 260 | 60 |
| ITEM-0080 | C - Slow Moving | Excess | 399 | 0 | 45 | 167.0 | 30 | 140 | 212 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 395 | 464 | 90 | 57.8 | 211 | 833 | 977 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 125 | 0 | 7 | 10.8 | 30 | 123 | 366 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 356 | 0 | 14 | 34.6 | 59 | 214 | 429 | 0 | — |
| ITEM-0084 | B - Core Products | Reorder | 218 | 0 | 60 | 82.4 | 56 | 218 | 273 | 55 | — |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 40.9 | 258 | 457 | 736 | 0 | — |
| ITEM-0086 | C - Slow Moving | Healthy | 20 | 35 | 14 | 17.0 | 7 | 25 | 60 | 0 | — |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 148 | 137 | 45 | 31.3 | 58 | 276 | 417 | 0 | — |
| ITEM-0089 | A - Top Movers | Reorder | 435 | 379 | 14 | 19.4 | 494 | 831 | 1146 | 332 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 13 | 45 | 30 | 9.2 | 13 | 57 | 100 | 0 | 10 |
| ITEM-0092 | B - Core Products | Healthy | 498 | 1118 | 90 | 41.1 | 368 | 1471 | 1725 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 438 | 315 | 7 | 23.1 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 44 | 110 | 7 | 8.5 | 16 | 58 | 167 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5973 | 0 | 90 | 340.0 | 664 | 2263 | 2509 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2955 | 0 | 60 | 206.3 | 367 | 1241 | 1442 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 212 | 0 | 7 | 42.4 | 81 | 121 | 226 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 6 | 125 | 7 | 1.1 | 18 | 64 | 182 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 25 | 72 | 14 | 7.7 | 19 | 68 | 136 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 97.3 | 448 | 1105 | 1330 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 83 | 59 | 45 | 39.5 | 27 | 124 | 187 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 213.4 | 243 | 657 | 752 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 217 | 310 | 45 | 31.4 | 111 | 429 | 575 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 595 | 1812 | 90 | 35.9 | 637 | 2144 | 2376 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 186 | 757 | 60 | 17.8 | 214 | 850 | 1069 | 0 | 18 |
| ITEM-0108 | C - Slow Moving | Excess | 356 | 0 | 30 | 155.5 | 58 | 129 | 198 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 752 | 365 | 90 | 87.2 | 264 | 1049 | 1230 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 188.3 | 91 | 245 | 321 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 892 | 1105 | 90 | 59.6 | 567 | 1928 | 2138 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 93 | 1576 | 60 | 5.0 | 476 | 1615 | 1876 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1067 | 475 | 45 | 113.4 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 15 | 45 | 14 | 11.4 | 7 | 27 | 66 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 216 | 205 | 14 | 24.7 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 45 | 50 | 45 | 29.6 | 19 | 90 | 135 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 490 | 257 | 90 | 82.6 | 181 | 721 | 846 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 25 | 255 | 30 | 4.2 | 65 | 251 | 376 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 12 | 113 | 30 | 6.5 | 16 | 73 | 128 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 79 | 245 | 7 | 6.8 | 31 | 125 | 370 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 110 | 1013 | 45 | 10.3 | 388 | 880 | 1105 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 173 | 136 | 14 | 32.6 | 127 | 207 | 318 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 228 | 0 | 14 | 22.7 | 59 | 210 | 421 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 149 | 0 | 7 | 22.8 | 18 | 71 | 208 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 344 | 377 | 45 | 38.7 | 140 | 550 | 737 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1580 | 623 | 90 | 236.2 | 459 | 1068 | 1209 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 265 | 0 | 14 | 46.2 | 33 | 119 | 240 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 223 | 125 | 60 | 57.3 | 64 | 302 | 418 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 131 | 40 | 90 | 109.2 | 30 | 140 | 176 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 3047 | 0 | 60 | 220.1 | 355 | 1200 | 1394 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 31 | 86 | 45 | 27.1 | 30 | 83 | 117 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 112 | 110 | 14 | 12.8 | 64 | 196 | 318 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 408 | 423 | 30 | 28.6 | 190 | 633 | 833 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 708 | 1071 | 60 | 39.7 | 457 | 1546 | 1796 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1666 | 0 | 45 | 167.5 | 155 | 613 | 822 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 126.6 | 583 | 1256 | 1487 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 295 | 455 | 45 | 29.3 | 159 | 622 | 833 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 129 | 0 | 7 | 10.9 | 32 | 128 | 377 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 640 | 0 | 60 | 126.6 | 105 | 414 | 520 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 593 | 0 | 90 | 189.3 | 97 | 383 | 448 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 98.2 | 252 | 393 | 590 | 0 | — |
| ITEM-0149 | B - Core Products | Reorder | 400 | 0 | 14 | 32.4 | 241 | 427 | 686 | 290 | — |
| ITEM-0150 | B - Core Products | Healthy | 383 | 0 | 60 | 89.1 | 91 | 354 | 444 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 125 | 0 | 60 | 84.0 | 25 | 116 | 161 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 162 | 0 | 14 | 21.8 | 42 | 154 | 310 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 333 | 523 | 30 | 19.2 | 229 | 767 | 1009 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 656 | 0 | 7 | 32.3 | 306 | 469 | 754 | 0 | — |
