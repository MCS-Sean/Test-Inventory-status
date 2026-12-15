# Synthetic Inventory Health

**Simulation date: 2026-12-15**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 103 |
| Lead-time risk | 9 |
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
| ITEM-0001 | B - Core Products | Healthy | 341 | 295 | 30 | 26.2 | 137 | 542 | 815 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 122 | 235 | 7 | 12.4 | 115 | 194 | 401 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 719 | 656 | 60 | 47.4 | 389 | 1314 | 1526 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1582 | 0 | 45 | 328.8 | 79 | 301 | 402 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 99 | 150 | 14 | 14.1 | 41 | 147 | 295 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 28 | 95 | 45 | 17.1 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | B - Core Products | Healthy | 76 | 90 | 14 | 11.6 | 40 | 139 | 276 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 114 | 47 | 60 | 72.3 | 26 | 123 | 170 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 356 | 0 | 90 | 163.5 | 68 | 267 | 312 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1052 | 1260 | 60 | 56.4 | 911 | 2050 | 2311 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 951 | 0 | 7 | 92.2 | 235 | 318 | 462 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 178 | 175 | 90 | 66.8 | 63 | 306 | 386 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 280 | 0 | 7 | 21.0 | 44 | 151 | 337 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 87 | 0 | 7 | 39.3 | 24 | 42 | 109 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 83.7 | 71 | 181 | 253 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 219 | 275 | 45 | 35.4 | 97 | 382 | 512 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 897 | 0 | 30 | 258.8 | 39 | 147 | 220 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2245 | 0 | 60 | 220.8 | 211 | 832 | 1045 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 50 | 147 | 14 | 8.1 | 39 | 133 | 263 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 495 | 0 | 60 | 495.0 | 18 | 79 | 109 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1854 | 235 | 90 | 117.4 | 605 | 2042 | 2263 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 21 | 20 | 30 | 35.7 | 7 | 26 | 43 | 0 | — |
| ITEM-0027 | A - Top Movers | Healthy | 172 | 2443 | 60 | 9.9 | 964 | 2021 | 2264 | 0 | — |
| ITEM-0028 | C - Slow Moving | Lead-time risk | 70 | 62 | 30 | 32.8 | 19 | 86 | 150 | 0 | 33 |
| ITEM-0029 | B - Core Products | Healthy | 783 | 0 | 90 | 142.4 | 170 | 671 | 786 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 40 | 0 | 7 | 61.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 874 | 0 | 14 | 167.4 | 31 | 110 | 219 | 0 | — |
| ITEM-0032 | C - Slow Moving | Reorder | 60 | 265 | 60 | 14.1 | 68 | 327 | 455 | 130 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 60 | 240 | 45 | 16.1 | 61 | 233 | 311 | 0 | 17 |
| ITEM-0034 | C - Slow Moving | Excess | 566 | 0 | 60 | 394.9 | 53 | 141 | 184 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 93 | 245 | 14 | 8.3 | 65 | 233 | 467 | 0 | — |
| ITEM-0036 | B - Core Products | Reorder | 95 | 0 | 7 | 16.8 | 100 | 146 | 265 | 170 | — |
| ITEM-0037 | B - Core Products | Lead-time risk | 1 | 175 | 14 | 0.2 | 27 | 93 | 185 | 0 | 1 |
| ITEM-0038 | B - Core Products | Healthy | 150 | 367 | 30 | 17.5 | 91 | 357 | 536 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 320 | 320 | 30 | 21.5 | 158 | 620 | 933 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3875 | 0 | 60 | 469.4 | 216 | 720 | 836 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 48.2 | 230 | 406 | 653 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 90 | 122 | 14 | 17.5 | 32 | 110 | 218 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1272 | 475 | 90 | 150.6 | 500 | 1269 | 1446 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 499 | 0 | 45 | 152.2 | 40 | 191 | 290 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 97.0 | 119 | 365 | 446 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 758 | 260 | 60 | 95.3 | 308 | 794 | 961 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Reorder | 153 | 0 | 14 | 25.0 | 136 | 228 | 356 | 205 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 33 | 25 | 45 | 41.8 | 12 | 49 | 72 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 20.2 | 285 | 718 | 867 | 0 | 21 |
| ITEM-0052 | B - Core Products | Healthy | 30 | 209 | 7 | 3.2 | 24 | 101 | 300 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 136 | 0 | 7 | 18.8 | 19 | 77 | 229 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3813 | 0 | 60 | 424.2 | 231 | 780 | 906 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 113 | 110 | 14 | 14.8 | 59 | 174 | 281 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 510 | 1945 | 90 | 29.7 | 654 | 2218 | 2458 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 71.0 | 360 | 637 | 824 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 284 | 0 | 45 | 69.8 | 65 | 253 | 338 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 127 | 0 | 14 | 25.1 | 29 | 105 | 211 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 59 | 52 | 30 | 32.4 | 16 | 73 | 128 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 245 | 0 | 14 | 40.6 | 35 | 126 | 253 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 56.2 | 236 | 603 | 729 | 0 | — |
| ITEM-0065 | B - Core Products | Lead-time risk | 271 | 805 | 60 | 20.1 | 275 | 1097 | 1380 | 305 | 80 |
| ITEM-0066 | B - Core Products | Healthy | 169 | 253 | 45 | 28.6 | 93 | 365 | 490 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 214 | 240 | 14 | 13.0 | 121 | 369 | 600 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 72 | 195 | 30 | 14.9 | 53 | 204 | 305 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 41 | 0 | 7 | 15.6 | 6 | 28 | 107 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 256 | 0 | 45 | 122.6 | 67 | 164 | 226 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 22 | 0 | 7 | 41.2 | 3 | 8 | 24 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 503 | 510 | 60 | 42.7 | 244 | 962 | 1209 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3188 | 0 | 90 | 676.7 | 145 | 574 | 673 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 34 | 59 | 14 | 17.2 | 10 | 40 | 99 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 31 | 28 | 45 | 38.8 | 12 | 49 | 73 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 207 | 0 | 7 | 101.8 | 6 | 23 | 84 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 169 | 562 | 691 | 170 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 137 | 755 | 45 | 12.4 | 174 | 684 | 916 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 391 | 0 | 45 | 162.9 | 30 | 141 | 213 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 369 | 464 | 90 | 54.3 | 210 | 829 | 972 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 91 | 245 | 7 | 7.9 | 30 | 122 | 364 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 332 | 0 | 14 | 33.0 | 58 | 209 | 420 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 202 | 55 | 60 | 73.0 | 59 | 228 | 286 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 40.9 | 258 | 457 | 736 | 0 | — |
| ITEM-0086 | C - Slow Moving | Lead-time risk | 14 | 35 | 14 | 11.7 | 7 | 25 | 61 | 0 | 12 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 129 | 283 | 45 | 27.0 | 59 | 279 | 423 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 36.2 | 494 | 831 | 1146 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 10 | 90 | 30 | 7.1 | 13 | 57 | 99 | 0 | 8 |
| ITEM-0092 | B - Core Products | Healthy | 467 | 1118 | 90 | 38.5 | 368 | 1472 | 1726 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 438 | 315 | 7 | 23.1 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 21 | 110 | 7 | 3.9 | 16 | 59 | 171 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5921 | 0 | 90 | 338.6 | 661 | 2253 | 2498 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2920 | 0 | 60 | 206.3 | 362 | 1226 | 1424 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 212 | 0 | 7 | 42.4 | 81 | 121 | 226 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 102 | 0 | 7 | 17.6 | 19 | 66 | 188 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 12 | 72 | 14 | 3.6 | 20 | 70 | 139 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 106.9 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Reorder | 71 | 59 | 45 | 32.3 | 28 | 130 | 196 | 66 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 249.4 | 214 | 568 | 650 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 198 | 310 | 45 | 28.6 | 112 | 431 | 577 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 540 | 1812 | 90 | 32.5 | 639 | 2150 | 2382 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 150 | 757 | 60 | 14.3 | 215 | 854 | 1074 | 0 | 15 |
| ITEM-0108 | C - Slow Moving | Excess | 356 | 0 | 30 | 155.5 | 58 | 129 | 198 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 720 | 365 | 90 | 83.0 | 266 | 1056 | 1238 | 0 | — |
| ITEM-0110 | C - Slow Moving | Excess | 456 | 0 | 60 | 193.6 | 86 | 230 | 301 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 868 | 1105 | 90 | 57.9 | 568 | 1932 | 2142 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 318 | 1296 | 60 | 17.2 | 471 | 1597 | 1856 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 54 | 0 | 14 | 39.8 | 7 | 28 | 68 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 91 | 0 | 45 | 59.8 | 19 | 90 | 135 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 469 | 387 | 90 | 78.5 | 182 | 726 | 852 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 7 | 255 | 30 | 1.2 | 65 | 252 | 379 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 66 | 55 | 30 | 36.4 | 16 | 73 | 127 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 25 | 245 | 7 | 2.1 | 32 | 128 | 377 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 43 | 1013 | 45 | 3.8 | 398 | 924 | 1165 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 173 | 136 | 14 | 32.6 | 127 | 207 | 318 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 187 | 213 | 14 | 18.4 | 60 | 213 | 426 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 130 | 0 | 7 | 20.0 | 18 | 70 | 207 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 323 | 377 | 45 | 36.5 | 139 | 547 | 733 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1431 | 623 | 90 | 171.5 | 537 | 1297 | 1472 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 247 | 0 | 14 | 42.9 | 34 | 121 | 242 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 213 | 125 | 60 | 54.6 | 64 | 302 | 419 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 126 | 40 | 90 | 103.1 | 31 | 143 | 179 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 3009 | 0 | 60 | 216.0 | 357 | 1207 | 1402 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 31 | 86 | 45 | 30.3 | 28 | 76 | 106 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Reorder | 82 | 110 | 14 | 9.2 | 65 | 199 | 325 | 135 | — |
| ITEM-0139 | A - Top Movers | Healthy | 363 | 423 | 30 | 25.2 | 192 | 640 | 842 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 676 | 1071 | 60 | 38.2 | 453 | 1533 | 1780 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1631 | 0 | 45 | 164.2 | 155 | 612 | 821 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 285 | 455 | 45 | 28.9 | 157 | 611 | 819 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 98 | 255 | 7 | 8.3 | 32 | 127 | 375 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 621 | 0 | 60 | 120.7 | 107 | 421 | 529 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 577 | 0 | 90 | 179.7 | 100 | 393 | 460 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Lead-time risk | 358 | 0 | 60 | 79.8 | 95 | 369 | 464 | 106 | 80 |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 116 | 50 | 60 | 73.5 | 26 | 123 | 170 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 142 | 160 | 14 | 19.1 | 42 | 154 | 310 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 269 | 523 | 30 | 15.2 | 233 | 784 | 1032 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 647 | 0 | 7 | 35.6 | 284 | 430 | 684 | 0 | — |
