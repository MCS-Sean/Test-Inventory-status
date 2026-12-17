# Synthetic Inventory Health

**Simulation date: 2026-12-17**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 102 |
| Lead-time risk | 8 |
| Reorder | 6 |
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
| ITEM-0001 | B - Core Products | Healthy | 324 | 295 | 30 | 25.0 | 137 | 539 | 811 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 357 | 0 | 7 | 36.3 | 115 | 194 | 401 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 697 | 656 | 60 | 46.0 | 389 | 1315 | 1527 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1570 | 0 | 45 | 323.3 | 79 | 303 | 405 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 77 | 150 | 14 | 10.8 | 42 | 149 | 298 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 26 | 95 | 45 | 15.9 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | B - Core Products | Healthy | 148 | 0 | 14 | 22.3 | 40 | 140 | 280 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 107 | 47 | 60 | 66.4 | 27 | 126 | 174 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 351 | 0 | 90 | 157.9 | 70 | 273 | 319 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1052 | 1260 | 60 | 56.4 | 911 | 2050 | 2311 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 899 | 0 | 7 | 82.6 | 236 | 324 | 476 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 174 | 175 | 90 | 66.1 | 62 | 302 | 381 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 255 | 0 | 7 | 19.2 | 44 | 151 | 337 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 54 | 0 | 7 | 20.9 | 26 | 47 | 124 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 196 | 100 | 45 | 90.5 | 67 | 167 | 232 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 197 | 275 | 45 | 31.3 | 99 | 389 | 521 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 885 | 0 | 30 | 249.7 | 40 | 150 | 225 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2224 | 0 | 60 | 220.2 | 210 | 827 | 1039 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 31 | 147 | 14 | 4.9 | 39 | 133 | 265 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 492 | 0 | 60 | 486.6 | 18 | 80 | 111 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Reorder | 1817 | 235 | 90 | 113.6 | 612 | 2067 | 2291 | 240 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 19 | 20 | 30 | 31.7 | 7 | 26 | 44 | 0 | — |
| ITEM-0027 | A - Top Movers | Healthy | 172 | 2443 | 60 | 9.9 | 964 | 2021 | 2264 | 0 | — |
| ITEM-0028 | C - Slow Moving | Lead-time risk | 58 | 62 | 30 | 26.1 | 20 | 89 | 156 | 0 | 27 |
| ITEM-0029 | B - Core Products | Healthy | 758 | 0 | 90 | 133.8 | 175 | 691 | 810 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 40 | 0 | 7 | 61.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 849 | 0 | 14 | 156.9 | 33 | 115 | 228 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 51 | 395 | 60 | 12.0 | 68 | 327 | 455 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 46 | 240 | 45 | 12.0 | 63 | 240 | 320 | 0 | 13 |
| ITEM-0034 | C - Slow Moving | Excess | 556 | 0 | 60 | 360.0 | 55 | 150 | 196 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 325 | 0 | 14 | 29.4 | 65 | 231 | 463 | 0 | — |
| ITEM-0036 | B - Core Products | Lead-time risk | 9 | 170 | 7 | 1.4 | 105 | 158 | 297 | 0 | 2 |
| ITEM-0037 | B - Core Products | Healthy | 74 | 95 | 14 | 16.4 | 27 | 95 | 190 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 129 | 367 | 30 | 15.2 | 90 | 353 | 531 | 0 | — |
| ITEM-0039 | B - Core Products | Reorder | 293 | 320 | 30 | 19.7 | 158 | 619 | 932 | 320 | — |
| ITEM-0040 | A - Top Movers | Excess | 3839 | 0 | 60 | 453.4 | 223 | 740 | 858 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 510 | 0 | 14 | 51.8 | 208 | 356 | 563 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 64 | 122 | 14 | 12.0 | 33 | 113 | 225 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1222 | 475 | 90 | 135.8 | 510 | 1329 | 1518 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 491 | 0 | 45 | 148.3 | 41 | 194 | 293 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 229 | 235 | 90 | 74.7 | 129 | 409 | 501 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 758 | 260 | 60 | 95.3 | 308 | 794 | 961 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 153 | 205 | 14 | 25.0 | 136 | 228 | 356 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 31 | 25 | 45 | 39.9 | 12 | 48 | 72 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 20.7 | 283 | 705 | 850 | 0 | 21 |
| ITEM-0052 | B - Core Products | Healthy | 218 | 0 | 7 | 23.0 | 24 | 100 | 300 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 122 | 0 | 7 | 17.0 | 19 | 77 | 227 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3780 | 0 | 60 | 410.9 | 237 | 799 | 927 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 86 | 110 | 14 | 10.9 | 61 | 180 | 291 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 472 | 1945 | 90 | 27.4 | 656 | 2224 | 2465 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 71.0 | 360 | 637 | 824 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 273 | 0 | 45 | 66.4 | 66 | 256 | 342 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 117 | 0 | 14 | 23.2 | 29 | 105 | 211 | 0 | — |
| ITEM-0062 | C - Slow Moving | Lead-time risk | 50 | 52 | 30 | 26.3 | 17 | 76 | 133 | 0 | 27 |
| ITEM-0063 | B - Core Products | Healthy | 227 | 0 | 14 | 37.4 | 35 | 126 | 254 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 62.1 | 223 | 556 | 670 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 251 | 1110 | 60 | 18.9 | 272 | 1084 | 1363 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 156 | 253 | 45 | 26.2 | 93 | 367 | 492 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 169 | 240 | 14 | 10.2 | 121 | 370 | 603 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 60 | 195 | 30 | 12.2 | 54 | 207 | 310 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 34 | 0 | 7 | 12.8 | 6 | 28 | 108 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 256 | 0 | 45 | 122.6 | 67 | 164 | 226 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 22 | 0 | 7 | 45.0 | 3 | 7 | 22 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 479 | 510 | 60 | 40.2 | 246 | 973 | 1223 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3179 | 0 | 90 | 670.0 | 147 | 579 | 679 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 32 | 59 | 14 | 16.2 | 10 | 40 | 99 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 30 | 28 | 45 | 37.5 | 12 | 49 | 73 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 199 | 0 | 7 | 94.8 | 6 | 23 | 86 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 695 | 90 | 0.0 | 169 | 562 | 691 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 100 | 755 | 45 | 8.9 | 177 | 694 | 929 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 388 | 0 | 45 | 162.4 | 30 | 140 | 212 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 359 | 464 | 90 | 53.6 | 207 | 817 | 958 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 75 | 245 | 7 | 6.5 | 30 | 122 | 363 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 306 | 0 | 14 | 30.5 | 58 | 209 | 419 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 193 | 55 | 60 | 68.9 | 59 | 230 | 289 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 40.9 | 258 | 457 | 736 | 0 | — |
| ITEM-0086 | C - Slow Moving | Lead-time risk | 9 | 35 | 14 | 7.4 | 7 | 26 | 63 | 0 | 8 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 122 | 283 | 45 | 25.8 | 58 | 276 | 417 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 36.2 | 494 | 831 | 1146 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 6 | 90 | 30 | 4.2 | 13 | 58 | 101 | 0 | 5 |
| ITEM-0092 | B - Core Products | Healthy | 446 | 1118 | 90 | 36.8 | 369 | 1474 | 1728 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 753 | 0 | 7 | 39.7 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Stockout | 0 | 110 | 7 | 0.0 | 16 | 61 | 177 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5887 | 0 | 90 | 339.9 | 654 | 2231 | 2473 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2882 | 0 | 60 | 202.3 | 364 | 1233 | 1433 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 106 | 170 | 7 | 17.2 | 95 | 145 | 275 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 84 | 0 | 7 | 14.3 | 19 | 67 | 190 | 0 | — |
| ITEM-0100 | B - Core Products | Reorder | 68 | 0 | 14 | 20.0 | 21 | 72 | 144 | 76 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 106.9 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 65 | 125 | 45 | 29.1 | 28 | 131 | 198 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Excess | 970 | 267 | 90 | 278.9 | 201 | 518 | 591 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 183 | 310 | 45 | 26.3 | 112 | 432 | 579 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 500 | 1812 | 90 | 30.2 | 637 | 2145 | 2377 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 132 | 757 | 60 | 12.7 | 213 | 847 | 1064 | 0 | 13 |
| ITEM-0108 | C - Slow Moving | Excess | 356 | 0 | 30 | 159.4 | 58 | 128 | 195 | 0 | — |
| ITEM-0109 | B - Core Products | Reorder | 701 | 365 | 90 | 80.0 | 268 | 1066 | 1250 | 185 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 449 | 0 | 60 | 184.5 | 86 | 235 | 308 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 834 | 1105 | 90 | 55.7 | 568 | 1931 | 2141 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 288 | 1572 | 60 | 15.6 | 472 | 1600 | 1859 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 50 | 0 | 14 | 36.3 | 7 | 28 | 69 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 87 | 50 | 45 | 57.2 | 19 | 90 | 135 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 580 | 263 | 90 | 96.7 | 183 | 729 | 855 | 0 | — |
| ITEM-0119 | B - Core Products | Reorder | 123 | 125 | 30 | 20.1 | 66 | 256 | 384 | 140 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 63 | 55 | 30 | 35.4 | 16 | 72 | 125 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 261 | 0 | 7 | 22.4 | 32 | 126 | 370 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 43 | 1013 | 45 | 3.8 | 398 | 924 | 1165 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 173 | 136 | 14 | 32.6 | 127 | 207 | 318 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 178 | 213 | 14 | 17.8 | 59 | 209 | 419 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 118 | 0 | 7 | 18.2 | 18 | 70 | 207 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 306 | 377 | 45 | 34.2 | 141 | 553 | 742 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1431 | 623 | 90 | 171.5 | 537 | 1297 | 1472 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 238 | 0 | 14 | 41.5 | 34 | 120 | 241 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 206 | 125 | 60 | 53.3 | 63 | 299 | 415 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 123 | 40 | 90 | 99.7 | 31 | 144 | 181 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 2972 | 0 | 60 | 213.8 | 356 | 1204 | 1399 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 74 | 43 | 45 | 72.4 | 28 | 76 | 106 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 168 | 135 | 14 | 18.6 | 66 | 202 | 329 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 342 | 423 | 30 | 24.1 | 189 | 629 | 828 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 659 | 1071 | 60 | 37.8 | 448 | 1513 | 1758 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1615 | 0 | 45 | 161.7 | 156 | 616 | 826 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 263 | 455 | 45 | 26.9 | 155 | 605 | 811 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 80 | 255 | 7 | 6.9 | 31 | 125 | 370 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 606 | 0 | 60 | 116.3 | 109 | 427 | 537 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 566 | 0 | 90 | 173.3 | 102 | 400 | 468 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 349 | 106 | 60 | 77.2 | 96 | 372 | 467 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Reorder | 812 | 0 | 90 | 141.1 | 366 | 890 | 1011 | 200 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 109 | 50 | 60 | 66.3 | 27 | 128 | 177 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 126 | 160 | 14 | 17.0 | 42 | 154 | 309 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 231 | 783 | 30 | 12.9 | 235 | 792 | 1043 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 456 | 0 | 7 | 24.0 | 297 | 449 | 715 | 0 | — |
