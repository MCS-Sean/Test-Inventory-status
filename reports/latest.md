# Synthetic Inventory Health

**Simulation date: 2026-12-10**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 19 |
| Healthy | 106 |
| Lead-time risk | 6 |
| Reorder | 5 |
| Stockout | 2 |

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
| ITEM-0001 | B - Core Products | Healthy | 393 | 295 | 30 | 29.4 | 141 | 556 | 836 | 0 | — |
| ITEM-0002 | B - Core Products | Reorder | 163 | 0 | 7 | 16.9 | 114 | 192 | 395 | 235 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 582 | 872 | 60 | 38.5 | 388 | 1310 | 1521 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1623 | 0 | 45 | 357.1 | 75 | 285 | 380 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 134 | 150 | 14 | 19.5 | 41 | 145 | 289 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 36 | 95 | 45 | 21.9 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 121 | 90 | 14 | 19.3 | 47 | 141 | 229 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 125 | 0 | 60 | 82.7 | 25 | 118 | 163 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 378 | 0 | 90 | 183.9 | 64 | 252 | 295 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1220 | 765 | 60 | 72.6 | 853 | 1878 | 2113 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1050 | 0 | 7 | 114.0 | 228 | 302 | 431 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 187 | 175 | 90 | 68.4 | 65 | 314 | 396 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 345 | 0 | 7 | 26.0 | 35 | 142 | 420 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 92 | 0 | 7 | 42.7 | 24 | 42 | 106 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 69.8 | 79 | 211 | 297 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 245 | 145 | 45 | 39.6 | 97 | 382 | 512 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 917 | 0 | 30 | 269.7 | 38 | 144 | 215 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2304 | 0 | 60 | 227.1 | 211 | 830 | 1043 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 89 | 147 | 14 | 14.8 | 38 | 129 | 255 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 504 | 0 | 60 | 533.6 | 17 | 75 | 103 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1931 | 235 | 90 | 122.6 | 603 | 2036 | 2257 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 24 | 20 | 30 | 40.8 | 7 | 26 | 43 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 193 | 2443 | 60 | 9.8 | 1039 | 2238 | 2513 | 0 | 23 |
| ITEM-0028 | C - Slow Moving | Healthy | 89 | 0 | 30 | 43.8 | 18 | 82 | 143 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 822 | 0 | 90 | 154.1 | 164 | 650 | 762 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 12 | 30 | 7 | 18.9 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 907 | 0 | 14 | 181.4 | 31 | 106 | 211 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 88 | 265 | 60 | 20.9 | 67 | 324 | 451 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 84 | 155 | 45 | 23.1 | 59 | 227 | 303 | 0 | 24 |
| ITEM-0034 | C - Slow Moving | Excess | 574 | 0 | 60 | 426.9 | 52 | 135 | 175 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 144 | 245 | 14 | 12.8 | 65 | 234 | 470 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 39.9 | 98 | 142 | 255 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 49 | 80 | 14 | 12.4 | 24 | 84 | 167 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 186 | 181 | 30 | 21.5 | 92 | 360 | 542 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 405 | 320 | 30 | 27.3 | 157 | 617 | 929 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3927 | 0 | 60 | 490.9 | 209 | 697 | 809 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 48.2 | 230 | 406 | 653 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 18 | 111 | 14 | 3.5 | 31 | 108 | 214 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 169 | 1745 | 90 | 24.4 | 445 | 1076 | 1222 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 521 | 0 | 45 | 162.2 | 40 | 188 | 285 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 86.7 | 127 | 403 | 493 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 91.2 | 114 | 264 | 338 | 0 | — |
| ITEM-0047 | C - Slow Moving | Healthy | 319 | 765 | 60 | 44.2 | 226 | 667 | 884 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 310 | 0 | 14 | 71.0 | 114 | 180 | 272 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 40 | 25 | 45 | 53.7 | 11 | 46 | 68 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 18.7 | 297 | 764 | 925 | 0 | 19 |
| ITEM-0052 | B - Core Products | Healthy | 83 | 209 | 7 | 8.8 | 23 | 99 | 298 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 171 | 0 | 7 | 23.8 | 19 | 77 | 228 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3887 | 0 | 60 | 454.9 | 219 | 741 | 860 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 149 | 110 | 14 | 19.6 | 58 | 172 | 279 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 593 | 1945 | 90 | 33.8 | 669 | 2268 | 2514 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 56.5 | 410 | 758 | 993 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 318 | 0 | 45 | 82.5 | 62 | 240 | 321 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 146 | 0 | 14 | 28.3 | 29 | 107 | 215 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 27 | 49 | 30 | 15.9 | 15 | 68 | 119 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 286 | 0 | 14 | 48.5 | 35 | 124 | 248 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 56.2 | 236 | 603 | 729 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 102 | 1065 | 60 | 7.9 | 265 | 1055 | 1327 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 194 | 253 | 45 | 32.9 | 92 | 364 | 488 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 315 | 240 | 14 | 19.0 | 121 | 370 | 602 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 124 | 95 | 30 | 27.8 | 49 | 188 | 281 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 54 | 0 | 7 | 20.8 | 6 | 27 | 105 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 132.7 | 69 | 170 | 235 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 24 | 0 | 7 | 42.4 | 3 | 8 | 25 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 561 | 510 | 60 | 48.0 | 242 | 955 | 1200 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3234 | 0 | 90 | 738.7 | 135 | 534 | 626 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 47 | 0 | 14 | 24.2 | 9 | 39 | 97 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 32 | 28 | 45 | 38.4 | 12 | 51 | 76 | 0 | — |
| ITEM-0076 | B - Core Products | Healthy | 441 | 909 | 90 | 49.0 | 523 | 1342 | 1531 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 226 | 0 | 7 | 115.6 | 5 | 21 | 80 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 157 | 503 | 617 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 200 | 495 | 45 | 18.2 | 173 | 678 | 909 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 404 | 0 | 45 | 169.1 | 30 | 140 | 212 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 419 | 464 | 90 | 62.8 | 206 | 813 | 953 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 141 | 0 | 7 | 12.2 | 30 | 123 | 366 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 388 | 0 | 14 | 37.9 | 59 | 213 | 428 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 225 | 0 | 60 | 86.2 | 55 | 215 | 270 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 40.9 | 258 | 457 | 736 | 0 | — |
| ITEM-0086 | C - Slow Moving | Reorder | 24 | 0 | 14 | 20.8 | 7 | 25 | 59 | 35 | — |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 157 | 137 | 45 | 33.4 | 58 | 275 | 416 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 490 | 379 | 14 | 22.4 | 493 | 821 | 1127 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 14 | 45 | 30 | 9.8 | 13 | 58 | 101 | 0 | 10 |
| ITEM-0092 | B - Core Products | Healthy | 523 | 1118 | 90 | 42.8 | 371 | 1484 | 1740 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 438 | 315 | 7 | 23.1 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 67 | 0 | 7 | 13.3 | 15 | 56 | 161 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 6023 | 0 | 90 | 341.4 | 668 | 2274 | 2521 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2981 | 0 | 60 | 206.1 | 370 | 1253 | 1455 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 225 | 0 | 7 | 46.3 | 81 | 120 | 222 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 24 | 125 | 7 | 4.3 | 17 | 62 | 178 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 36 | 72 | 14 | 11.4 | 19 | 67 | 133 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 90.1 | 465 | 1174 | 1418 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 89 | 59 | 45 | 42.8 | 26 | 122 | 184 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 213.4 | 243 | 657 | 752 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 228 | 310 | 45 | 32.8 | 112 | 432 | 578 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 602 | 1812 | 90 | 35.6 | 648 | 2185 | 2422 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 206 | 757 | 60 | 19.8 | 214 | 849 | 1067 | 0 | 20 |
| ITEM-0108 | C - Slow Moving | Excess | 381 | 0 | 30 | 161.7 | 60 | 134 | 204 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 778 | 365 | 90 | 91.8 | 260 | 1032 | 1210 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 181.1 | 92 | 252 | 331 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 921 | 1105 | 90 | 62.3 | 562 | 1908 | 2115 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 124 | 1576 | 60 | 6.6 | 477 | 1619 | 1881 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 134.0 | 541 | 935 | 1054 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 17 | 45 | 14 | 12.6 | 7 | 28 | 68 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 277 | 205 | 14 | 34.3 | 186 | 308 | 477 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 47 | 50 | 45 | 30.4 | 19 | 91 | 137 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Lead-time risk | 502 | 257 | 90 | 83.5 | 184 | 732 | 858 | 0 | 105 |
| ITEM-0119 | B - Core Products | Healthy | 38 | 255 | 30 | 6.3 | 65 | 253 | 379 | 0 | — |
| ITEM-0120 | C - Slow Moving | Reorder | 16 | 58 | 30 | 8.7 | 16 | 74 | 129 | 55 | — |
| ITEM-0121 | B - Core Products | Reorder | 117 | 0 | 7 | 10.2 | 30 | 122 | 362 | 245 | — |
| ITEM-0122 | B - Core Products | Healthy | 110 | 1013 | 45 | 10.3 | 388 | 880 | 1105 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 193 | 136 | 14 | 34.7 | 129 | 213 | 329 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 257 | 0 | 14 | 26.0 | 58 | 206 | 414 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 25 | 139 | 7 | 3.8 | 18 | 71 | 208 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Reorder | 360 | 183 | 45 | 40.4 | 140 | 550 | 737 | 194 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1580 | 623 | 90 | 236.2 | 459 | 1068 | 1209 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 271 | 0 | 14 | 46.1 | 34 | 123 | 246 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 235 | 125 | 60 | 60.3 | 64 | 302 | 419 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 133 | 40 | 90 | 110.8 | 30 | 140 | 176 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 3076 | 0 | 60 | 224.0 | 352 | 1190 | 1382 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 31 | 86 | 45 | 27.1 | 30 | 83 | 117 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Stockout | 0 | 245 | 14 | 0.0 | 64 | 194 | 314 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 431 | 423 | 30 | 29.7 | 194 | 645 | 848 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 730 | 1071 | 60 | 40.2 | 465 | 1574 | 1829 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1684 | 0 | 45 | 170.1 | 155 | 611 | 819 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 122.4 | 586 | 1282 | 1521 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 319 | 455 | 45 | 31.6 | 159 | 624 | 836 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 153 | 0 | 7 | 12.6 | 33 | 130 | 384 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 658 | 0 | 60 | 133.1 | 103 | 405 | 509 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 605 | 0 | 90 | 196.6 | 95 | 376 | 440 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 98.2 | 252 | 393 | 590 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 563 | 0 | 14 | 53.1 | 216 | 376 | 598 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 400 | 0 | 60 | 95.5 | 88 | 344 | 432 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 131 | 0 | 60 | 90.7 | 24 | 113 | 156 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 175 | 0 | 14 | 23.4 | 42 | 155 | 312 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 368 | 523 | 30 | 21.2 | 228 | 766 | 1009 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 656 | 0 | 7 | 32.3 | 306 | 469 | 754 | 0 | — |
