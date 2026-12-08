# Synthetic Inventory Health

**Simulation date: 2026-12-08**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 19 |
| Healthy | 109 |
| Lead-time risk | 5 |
| Reorder | 3 |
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
| ITEM-0001 | B - Core Products | Healthy | 418 | 295 | 30 | 31.4 | 141 | 554 | 834 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 258 | 0 | 7 | 29.4 | 106 | 177 | 361 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 602 | 872 | 60 | 39.5 | 391 | 1320 | 1533 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1643 | 0 | 45 | 372.5 | 72 | 275 | 368 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 150 | 0 | 14 | 21.7 | 41 | 145 | 290 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 39 | 95 | 45 | 23.7 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | A - Top Movers | Reorder | 9 | 130 | 14 | 1.4 | 47 | 141 | 229 | 90 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 128 | 0 | 60 | 85.3 | 25 | 117 | 162 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 386 | 0 | 90 | 194.1 | 62 | 243 | 285 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1308 | 765 | 60 | 82.7 | 833 | 1799 | 2020 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1050 | 0 | 7 | 114.0 | 228 | 302 | 431 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 192 | 175 | 90 | 70.2 | 65 | 314 | 396 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 47 | 310 | 7 | 3.5 | 35 | 143 | 425 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 92 | 0 | 7 | 42.7 | 24 | 42 | 106 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 69.8 | 79 | 211 | 297 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 255 | 145 | 45 | 41.2 | 97 | 382 | 512 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 928 | 0 | 30 | 279.3 | 38 | 141 | 211 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2323 | 0 | 60 | 228.2 | 211 | 832 | 1046 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 109 | 147 | 14 | 18.3 | 38 | 128 | 253 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 506 | 0 | 60 | 535.8 | 17 | 75 | 103 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1949 | 235 | 90 | 122.2 | 610 | 2062 | 2286 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 25 | 20 | 30 | 42.5 | 7 | 26 | 43 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 193 | 2443 | 60 | 9.2 | 1066 | 2343 | 2636 | 0 | 22 |
| ITEM-0028 | C - Slow Moving | Healthy | 93 | 0 | 30 | 45.7 | 18 | 82 | 143 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 839 | 0 | 90 | 160.3 | 161 | 638 | 748 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 12 | 30 | 7 | 17.4 | 9 | 15 | 36 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 921 | 0 | 14 | 187.1 | 30 | 104 | 208 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 91 | 265 | 60 | 21.3 | 68 | 329 | 457 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 98 | 155 | 45 | 27.6 | 58 | 222 | 296 | 0 | 28 |
| ITEM-0034 | C - Slow Moving | Excess | 574 | 0 | 60 | 349.1 | 61 | 162 | 211 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 163 | 245 | 14 | 14.5 | 65 | 234 | 471 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 39.9 | 98 | 142 | 255 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 64 | 80 | 14 | 16.6 | 23 | 81 | 162 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 196 | 181 | 30 | 22.4 | 93 | 365 | 549 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 429 | 320 | 30 | 28.7 | 158 | 622 | 936 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3955 | 0 | 60 | 506.3 | 204 | 681 | 790 | 0 | — |
| ITEM-0041 | A - Top Movers | Healthy | 565 | 0 | 14 | 48.2 | 286 | 462 | 627 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 33 | 111 | 14 | 6.6 | 30 | 105 | 210 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 169 | 1745 | 90 | 20.2 | 493 | 1254 | 1429 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 528 | 0 | 45 | 163.9 | 40 | 189 | 285 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 86.7 | 127 | 403 | 493 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 83.0 | 117 | 282 | 363 | 0 | — |
| ITEM-0047 | C - Slow Moving | Healthy | 319 | 765 | 60 | 43.5 | 226 | 674 | 894 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 310 | 0 | 14 | 71.0 | 114 | 180 | 272 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 43 | 25 | 45 | 59.5 | 11 | 45 | 66 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 17.3 | 310 | 815 | 988 | 0 | 18 |
| ITEM-0052 | B - Core Products | Reorder | 93 | 0 | 7 | 9.7 | 23 | 100 | 302 | 209 | — |
| ITEM-0053 | B - Core Products | Healthy | 183 | 0 | 7 | 25.1 | 20 | 79 | 232 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3906 | 0 | 60 | 458.3 | 218 | 738 | 858 | 0 | — |
| ITEM-0055 | A - Top Movers | Reorder | 54 | 115 | 14 | 7.1 | 57 | 171 | 277 | 110 | — |
| ITEM-0056 | A - Top Movers | Healthy | 333 | 1960 | 90 | 18.8 | 674 | 2289 | 2538 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 56.5 | 410 | 758 | 993 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 328 | 0 | 45 | 85.6 | 61 | 238 | 318 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 160 | 0 | 14 | 31.6 | 29 | 105 | 211 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 32 | 49 | 30 | 19.2 | 15 | 67 | 117 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 295 | 0 | 14 | 49.9 | 35 | 124 | 248 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 56.2 | 236 | 603 | 729 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 134 | 1065 | 60 | 10.4 | 265 | 1054 | 1326 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 202 | 253 | 45 | 34.3 | 92 | 363 | 487 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 342 | 240 | 14 | 20.6 | 122 | 371 | 604 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 136 | 95 | 30 | 31.2 | 48 | 184 | 275 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 60 | 0 | 7 | 23.3 | 6 | 27 | 104 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 132.7 | 69 | 170 | 235 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 25 | 0 | 7 | 43.3 | 3 | 8 | 25 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 584 | 510 | 60 | 50.4 | 240 | 947 | 1190 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3246 | 0 | 90 | 754.9 | 132 | 524 | 614 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 48 | 0 | 14 | 24.3 | 10 | 40 | 99 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 32 | 28 | 45 | 37.4 | 12 | 52 | 78 | 0 | — |
| ITEM-0076 | B - Core Products | Healthy | 441 | 909 | 90 | 49.0 | 523 | 1342 | 1531 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 236 | 0 | 7 | 124.9 | 5 | 21 | 77 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 141 | 443 | 542 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 228 | 495 | 45 | 21.1 | 171 | 668 | 895 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 410 | 0 | 45 | 172.4 | 30 | 140 | 211 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 424 | 464 | 90 | 62.7 | 209 | 825 | 967 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 174 | 0 | 7 | 15.0 | 30 | 123 | 366 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 404 | 0 | 14 | 38.9 | 60 | 216 | 434 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 228 | 0 | 60 | 85.9 | 56 | 218 | 274 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 548 | 0 | 14 | 41.5 | 258 | 456 | 734 | 0 | — |
| ITEM-0086 | C - Slow Moving | Healthy | 28 | 0 | 14 | 24.7 | 6 | 23 | 57 | 0 | — |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 166 | 137 | 45 | 35.4 | 58 | 274 | 415 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 490 | 379 | 14 | 22.4 | 493 | 821 | 1127 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 15 | 45 | 30 | 10.5 | 13 | 58 | 100 | 0 | 11 |
| ITEM-0092 | B - Core Products | Healthy | 555 | 1118 | 90 | 45.4 | 372 | 1486 | 1743 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 490 | 0 | 7 | 26.6 | 266 | 414 | 800 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 83 | 0 | 7 | 16.6 | 14 | 54 | 159 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 6064 | 0 | 90 | 346.7 | 662 | 2254 | 2499 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 3013 | 0 | 60 | 209.4 | 368 | 1246 | 1448 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 115 | 110 | 7 | 23.7 | 81 | 120 | 222 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 37 | 125 | 7 | 6.7 | 17 | 61 | 177 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 43 | 72 | 14 | 13.7 | 19 | 67 | 133 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 90.1 | 465 | 1174 | 1418 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 97 | 59 | 45 | 48.0 | 26 | 120 | 180 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 213.4 | 243 | 657 | 752 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 238 | 310 | 45 | 33.7 | 113 | 439 | 587 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 635 | 1568 | 90 | 37.7 | 646 | 2179 | 2415 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 232 | 757 | 60 | 22.3 | 214 | 849 | 1067 | 0 | 23 |
| ITEM-0108 | C - Slow Moving | Excess | 409 | 0 | 30 | 200.1 | 56 | 120 | 181 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 791 | 365 | 90 | 92.6 | 262 | 1040 | 1219 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 181.1 | 92 | 252 | 331 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 948 | 1105 | 90 | 64.6 | 558 | 1893 | 2098 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 146 | 1576 | 60 | 7.7 | 484 | 1642 | 1908 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 128.2 | 545 | 956 | 1081 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 19 | 45 | 14 | 13.9 | 7 | 28 | 69 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 277 | 205 | 14 | 34.3 | 186 | 308 | 477 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 51 | 50 | 45 | 33.5 | 19 | 90 | 135 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 514 | 257 | 90 | 86.8 | 181 | 720 | 845 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 49 | 255 | 30 | 8.0 | 66 | 256 | 384 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 18 | 58 | 30 | 9.6 | 16 | 75 | 131 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 133 | 0 | 7 | 11.6 | 30 | 123 | 364 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 110 | 1013 | 45 | 10.3 | 388 | 880 | 1105 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 193 | 136 | 14 | 34.7 | 129 | 213 | 329 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 81 | 209 | 14 | 8.4 | 57 | 202 | 404 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 38 | 139 | 7 | 5.8 | 18 | 71 | 209 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 390 | 183 | 45 | 44.4 | 138 | 542 | 727 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1580 | 623 | 90 | 236.2 | 459 | 1068 | 1209 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 278 | 0 | 14 | 46.9 | 34 | 123 | 248 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 243 | 125 | 60 | 62.1 | 64 | 303 | 420 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 135 | 40 | 90 | 112.5 | 30 | 140 | 176 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 3095 | 0 | 60 | 223.4 | 355 | 1201 | 1395 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 40 | 43 | 45 | 38.3 | 29 | 78 | 109 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Stockout | 0 | 245 | 14 | 0.0 | 63 | 191 | 311 | 0 | 1 |
| ITEM-0139 | A - Top Movers | Healthy | 449 | 211 | 30 | 30.7 | 194 | 647 | 852 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 777 | 817 | 60 | 42.8 | 464 | 1571 | 1824 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1700 | 0 | 45 | 171.7 | 155 | 611 | 819 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 122.4 | 586 | 1282 | 1521 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 338 | 455 | 45 | 33.3 | 160 | 628 | 841 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 181 | 0 | 7 | 14.9 | 33 | 131 | 385 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 672 | 0 | 60 | 137.5 | 102 | 401 | 503 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 616 | 0 | 90 | 203.8 | 93 | 369 | 432 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 98.2 | 252 | 393 | 590 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 599 | 0 | 14 | 58.7 | 215 | 369 | 583 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 409 | 0 | 60 | 98.2 | 88 | 343 | 430 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 134 | 0 | 60 | 92.1 | 24 | 113 | 157 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 191 | 0 | 14 | 25.6 | 42 | 154 | 311 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 410 | 523 | 30 | 23.4 | 231 | 774 | 1019 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 656 | 0 | 7 | 32.3 | 306 | 469 | 754 | 0 | — |
