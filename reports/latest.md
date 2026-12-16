# Synthetic Inventory Health

**Simulation date: 2026-12-16**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 106 |
| Lead-time risk | 6 |
| Reorder | 4 |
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
| ITEM-0001 | B - Core Products | Healthy | 331 | 295 | 30 | 25.4 | 137 | 542 | 815 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 122 | 235 | 7 | 12.4 | 115 | 194 | 401 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 703 | 656 | 60 | 46.4 | 389 | 1315 | 1527 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1574 | 0 | 45 | 324.2 | 79 | 303 | 405 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 89 | 150 | 14 | 12.6 | 41 | 147 | 295 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 26 | 95 | 45 | 15.8 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | B - Core Products | Healthy | 156 | 0 | 14 | 23.7 | 40 | 139 | 277 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 111 | 47 | 60 | 70.4 | 26 | 123 | 170 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 354 | 0 | 90 | 161.7 | 69 | 269 | 315 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1052 | 1260 | 60 | 56.4 | 911 | 2050 | 2311 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 899 | 0 | 7 | 82.6 | 236 | 324 | 476 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 176 | 175 | 90 | 66.6 | 63 | 304 | 383 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 271 | 0 | 7 | 20.3 | 44 | 151 | 338 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 58 | 0 | 7 | 22.9 | 26 | 47 | 123 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 196 | 100 | 45 | 80.5 | 71 | 183 | 256 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 210 | 275 | 45 | 33.6 | 98 | 386 | 517 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 891 | 0 | 30 | 253.8 | 40 | 149 | 223 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2237 | 0 | 60 | 222.0 | 209 | 824 | 1036 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 39 | 147 | 14 | 6.2 | 39 | 133 | 265 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 493 | 0 | 60 | 487.6 | 18 | 80 | 111 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1831 | 235 | 90 | 115.6 | 607 | 2048 | 2270 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 21 | 20 | 30 | 36.3 | 7 | 25 | 43 | 0 | — |
| ITEM-0027 | A - Top Movers | Healthy | 172 | 2443 | 60 | 9.9 | 964 | 2021 | 2264 | 0 | — |
| ITEM-0028 | C - Slow Moving | Lead-time risk | 66 | 62 | 30 | 30.6 | 19 | 86 | 151 | 0 | 31 |
| ITEM-0029 | B - Core Products | Healthy | 771 | 0 | 90 | 138.5 | 172 | 679 | 796 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 40 | 0 | 7 | 61.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 861 | 0 | 14 | 162.1 | 32 | 112 | 224 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 52 | 395 | 60 | 12.2 | 69 | 330 | 459 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 56 | 240 | 45 | 15.0 | 61 | 234 | 312 | 0 | 15 |
| ITEM-0034 | C - Slow Moving | Excess | 566 | 0 | 60 | 394.9 | 53 | 141 | 184 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 85 | 245 | 14 | 7.7 | 65 | 231 | 463 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 72 | 170 | 7 | 12.2 | 101 | 149 | 273 | 0 | — |
| ITEM-0037 | B - Core Products | Stockout | 0 | 175 | 14 | 0.0 | 27 | 94 | 188 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 141 | 367 | 30 | 16.6 | 91 | 355 | 534 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 309 | 320 | 30 | 20.8 | 158 | 619 | 931 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3864 | 0 | 60 | 466.8 | 216 | 721 | 837 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 52.6 | 223 | 385 | 610 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 80 | 122 | 14 | 15.4 | 32 | 110 | 220 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1254 | 475 | 90 | 145.1 | 503 | 1290 | 1472 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 495 | 0 | 45 | 150.0 | 41 | 193 | 292 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 97.0 | 119 | 365 | 446 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 758 | 260 | 60 | 95.3 | 308 | 794 | 961 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 153 | 205 | 14 | 25.0 | 136 | 228 | 356 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 32 | 25 | 45 | 40.6 | 12 | 49 | 72 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 20.2 | 285 | 718 | 867 | 0 | 21 |
| ITEM-0052 | B - Core Products | Healthy | 226 | 0 | 7 | 23.8 | 24 | 100 | 299 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 132 | 0 | 7 | 18.4 | 19 | 77 | 228 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3800 | 0 | 60 | 420.7 | 232 | 784 | 910 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 97 | 110 | 14 | 12.4 | 60 | 178 | 287 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 485 | 1945 | 90 | 28.2 | 656 | 2224 | 2465 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 71.0 | 360 | 637 | 824 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 277 | 0 | 45 | 67.4 | 66 | 256 | 342 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 120 | 0 | 14 | 23.7 | 29 | 105 | 212 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 54 | 52 | 30 | 29.1 | 17 | 75 | 131 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 236 | 0 | 14 | 38.8 | 35 | 127 | 254 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 62.1 | 223 | 556 | 670 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 259 | 1110 | 60 | 19.4 | 273 | 1090 | 1370 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 163 | 253 | 45 | 27.5 | 93 | 366 | 491 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 187 | 240 | 14 | 11.3 | 121 | 369 | 600 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 67 | 195 | 30 | 13.7 | 54 | 206 | 309 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 38 | 0 | 7 | 14.4 | 6 | 28 | 107 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 256 | 0 | 45 | 122.6 | 67 | 164 | 226 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 22 | 0 | 7 | 43.0 | 3 | 8 | 23 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 493 | 510 | 60 | 41.9 | 244 | 963 | 1210 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3188 | 0 | 90 | 683.1 | 144 | 569 | 667 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 33 | 59 | 14 | 16.7 | 10 | 40 | 99 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 30 | 28 | 45 | 37.0 | 12 | 50 | 74 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 203 | 0 | 7 | 98.2 | 6 | 23 | 85 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 695 | 90 | 0.0 | 169 | 562 | 691 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 110 | 755 | 45 | 9.8 | 177 | 693 | 929 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 390 | 0 | 45 | 163.3 | 30 | 140 | 212 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 367 | 464 | 90 | 54.4 | 209 | 823 | 965 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 84 | 245 | 7 | 7.4 | 30 | 122 | 361 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 320 | 0 | 14 | 32.0 | 58 | 208 | 418 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 197 | 55 | 60 | 70.4 | 59 | 230 | 289 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 40.9 | 258 | 457 | 736 | 0 | — |
| ITEM-0086 | C - Slow Moving | Lead-time risk | 11 | 35 | 14 | 9.1 | 7 | 26 | 62 | 0 | 10 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 126 | 283 | 45 | 26.5 | 59 | 278 | 421 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 36.2 | 494 | 831 | 1146 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 8 | 90 | 30 | 5.7 | 13 | 57 | 100 | 0 | 6 |
| ITEM-0092 | B - Core Products | Healthy | 452 | 1118 | 90 | 37.0 | 371 | 1483 | 1739 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 438 | 315 | 7 | 23.1 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 9 | 110 | 7 | 1.7 | 16 | 60 | 173 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5903 | 0 | 90 | 340.1 | 655 | 2235 | 2478 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2900 | 0 | 60 | 205.0 | 362 | 1225 | 1423 | 0 | — |
| ITEM-0097 | B - Core Products | Reorder | 106 | 0 | 7 | 17.2 | 95 | 145 | 275 | 170 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 93 | 0 | 7 | 15.9 | 19 | 66 | 189 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 78 | 0 | 14 | 23.6 | 20 | 70 | 140 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 106.9 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 69 | 125 | 45 | 31.2 | 28 | 130 | 197 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Excess | 970 | 267 | 90 | 278.9 | 201 | 518 | 591 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 190 | 310 | 45 | 27.4 | 112 | 431 | 577 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 516 | 1812 | 90 | 31.2 | 637 | 2143 | 2375 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 139 | 757 | 60 | 13.4 | 213 | 849 | 1067 | 0 | 14 |
| ITEM-0108 | C - Slow Moving | Excess | 356 | 0 | 30 | 155.5 | 58 | 129 | 198 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 710 | 365 | 90 | 81.7 | 266 | 1057 | 1240 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 449 | 0 | 60 | 184.5 | 86 | 235 | 308 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 851 | 1105 | 90 | 56.6 | 570 | 1938 | 2148 | 0 | — |
| ITEM-0112 | A - Top Movers | Reorder | 294 | 1296 | 60 | 15.8 | 473 | 1606 | 1866 | 276 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 52 | 0 | 14 | 38.0 | 7 | 28 | 69 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Reorder | 89 | 0 | 45 | 58.0 | 19 | 90 | 136 | 50 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 462 | 387 | 90 | 76.9 | 183 | 731 | 857 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 2 | 255 | 30 | 0.3 | 65 | 252 | 379 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 65 | 55 | 30 | 36.3 | 16 | 72 | 126 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 16 | 245 | 7 | 1.4 | 32 | 127 | 375 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 43 | 1013 | 45 | 3.8 | 398 | 924 | 1165 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 173 | 136 | 14 | 32.6 | 127 | 207 | 318 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 183 | 213 | 14 | 18.3 | 59 | 210 | 420 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 123 | 0 | 7 | 19.1 | 18 | 70 | 206 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 315 | 377 | 45 | 35.3 | 140 | 550 | 738 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1431 | 623 | 90 | 171.5 | 537 | 1297 | 1472 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 242 | 0 | 14 | 42.2 | 34 | 120 | 241 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 210 | 125 | 60 | 54.0 | 64 | 302 | 418 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 125 | 40 | 90 | 102.3 | 31 | 143 | 179 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 2991 | 0 | 60 | 214.8 | 357 | 1207 | 1402 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 74 | 43 | 45 | 72.4 | 28 | 76 | 106 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 76 | 245 | 14 | 8.5 | 65 | 199 | 324 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 349 | 423 | 30 | 24.3 | 191 | 637 | 837 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 664 | 1071 | 60 | 37.8 | 451 | 1524 | 1770 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1628 | 0 | 45 | 165.0 | 155 | 609 | 817 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 276 | 455 | 45 | 28.4 | 155 | 603 | 808 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 89 | 255 | 7 | 7.6 | 31 | 125 | 371 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 611 | 0 | 60 | 117.5 | 109 | 427 | 536 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 573 | 0 | 90 | 177.2 | 100 | 395 | 463 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 349 | 106 | 60 | 76.6 | 96 | 374 | 470 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 912 | 0 | 90 | 196.4 | 315 | 738 | 836 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 113 | 50 | 60 | 70.1 | 27 | 126 | 174 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 132 | 160 | 14 | 17.8 | 42 | 154 | 310 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Reorder | 254 | 523 | 30 | 14.2 | 234 | 788 | 1037 | 260 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 647 | 0 | 7 | 35.6 | 284 | 430 | 684 | 0 | — |
