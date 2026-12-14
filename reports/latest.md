# Synthetic Inventory Health

**Simulation date: 2026-12-14**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 105 |
| Lead-time risk | 6 |
| Reorder | 6 |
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
| ITEM-0001 | B - Core Products | Healthy | 346 | 295 | 30 | 26.1 | 140 | 551 | 830 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 122 | 235 | 7 | 12.4 | 115 | 194 | 401 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 729 | 656 | 60 | 47.9 | 391 | 1320 | 1533 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1588 | 0 | 45 | 330.8 | 79 | 300 | 401 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 110 | 150 | 14 | 15.8 | 41 | 146 | 292 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 29 | 95 | 45 | 17.6 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | B - Core Products | Healthy | 77 | 90 | 14 | 11.7 | 40 | 139 | 276 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 117 | 47 | 60 | 75.8 | 26 | 121 | 167 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 361 | 0 | 90 | 168.3 | 67 | 263 | 308 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1052 | 1260 | 60 | 56.4 | 911 | 2050 | 2311 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 951 | 0 | 7 | 92.2 | 235 | 318 | 462 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 179 | 175 | 90 | 66.8 | 63 | 307 | 388 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 286 | 0 | 7 | 21.4 | 44 | 152 | 339 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 87 | 0 | 7 | 39.3 | 24 | 42 | 109 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 83.7 | 71 | 181 | 253 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 224 | 275 | 45 | 36.3 | 97 | 382 | 511 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 897 | 0 | 30 | 257.9 | 39 | 147 | 220 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2255 | 0 | 60 | 219.6 | 213 | 840 | 1055 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 60 | 147 | 14 | 9.8 | 39 | 131 | 260 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 497 | 0 | 60 | 497.0 | 18 | 79 | 109 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1874 | 235 | 90 | 118.9 | 604 | 2038 | 2259 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 22 | 20 | 30 | 38.1 | 7 | 25 | 43 | 0 | — |
| ITEM-0027 | A - Top Movers | Healthy | 172 | 2443 | 60 | 9.9 | 964 | 2021 | 2264 | 0 | — |
| ITEM-0028 | C - Slow Moving | Lead-time risk | 73 | 62 | 30 | 34.4 | 19 | 85 | 149 | 0 | 35 |
| ITEM-0029 | B - Core Products | Healthy | 798 | 0 | 90 | 147.5 | 166 | 659 | 773 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 40 | 0 | 7 | 61.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 878 | 0 | 14 | 167.4 | 31 | 110 | 220 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 67 | 265 | 60 | 15.9 | 67 | 324 | 451 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 67 | 240 | 45 | 18.2 | 60 | 230 | 307 | 0 | 19 |
| ITEM-0034 | C - Slow Moving | Excess | 566 | 0 | 60 | 394.9 | 53 | 141 | 184 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 112 | 245 | 14 | 10.1 | 65 | 232 | 464 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 202 | 0 | 7 | 45.2 | 87 | 123 | 217 | 0 | — |
| ITEM-0037 | B - Core Products | Reorder | 10 | 80 | 14 | 2.3 | 27 | 92 | 183 | 95 | — |
| ITEM-0038 | B - Core Products | Healthy | 154 | 367 | 30 | 18.0 | 91 | 356 | 536 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 329 | 320 | 30 | 22.1 | 158 | 620 | 933 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3892 | 0 | 60 | 479.8 | 212 | 707 | 821 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 48.2 | 230 | 406 | 653 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 96 | 122 | 14 | 18.6 | 32 | 110 | 218 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1272 | 475 | 90 | 150.6 | 500 | 1269 | 1446 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 503 | 0 | 45 | 155.0 | 40 | 190 | 287 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 97.0 | 119 | 365 | 446 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 253 | 765 | 60 | 31.8 | 308 | 794 | 961 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 237 | 0 | 14 | 45.8 | 124 | 202 | 311 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 35 | 25 | 45 | 45.0 | 12 | 48 | 72 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 20.2 | 285 | 718 | 867 | 0 | 21 |
| ITEM-0052 | B - Core Products | Healthy | 44 | 209 | 7 | 4.7 | 24 | 100 | 299 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 142 | 0 | 7 | 19.7 | 19 | 77 | 229 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3825 | 0 | 60 | 428.7 | 230 | 775 | 900 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 129 | 110 | 14 | 17.1 | 58 | 171 | 277 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 531 | 1945 | 90 | 30.9 | 654 | 2219 | 2459 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 71.0 | 360 | 637 | 824 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 293 | 0 | 45 | 73.0 | 64 | 249 | 333 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 130 | 0 | 14 | 25.7 | 29 | 105 | 212 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 64 | 52 | 30 | 35.8 | 16 | 72 | 126 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 252 | 0 | 14 | 41.9 | 35 | 126 | 252 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 56.2 | 236 | 603 | 729 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 292 | 805 | 60 | 21.8 | 273 | 1090 | 1370 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 174 | 253 | 45 | 29.6 | 92 | 363 | 486 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 231 | 240 | 14 | 13.9 | 122 | 371 | 603 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 82 | 195 | 30 | 17.1 | 53 | 202 | 303 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 42 | 0 | 7 | 16.0 | 6 | 27 | 106 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 256 | 0 | 45 | 122.6 | 67 | 164 | 226 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 22 | 0 | 7 | 39.6 | 3 | 8 | 25 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 506 | 510 | 60 | 42.8 | 245 | 967 | 1216 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3199 | 0 | 90 | 693.8 | 142 | 562 | 659 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 35 | 59 | 14 | 17.6 | 10 | 40 | 100 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 32 | 28 | 45 | 40.0 | 12 | 49 | 73 | 0 | — |
| ITEM-0076 | C - Slow Moving | Reorder | 333 | 909 | 90 | 34.8 | 428 | 1300 | 1587 | 345 | — |
| ITEM-0077 | C - Slow Moving | Excess | 209 | 0 | 7 | 102.8 | 6 | 23 | 84 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 161 | 523 | 643 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 146 | 755 | 45 | 13.3 | 174 | 681 | 912 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 395 | 0 | 45 | 165.3 | 30 | 140 | 212 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 375 | 464 | 90 | 55.1 | 210 | 829 | 972 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 106 | 245 | 7 | 9.3 | 30 | 122 | 362 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 336 | 0 | 14 | 32.9 | 59 | 213 | 427 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 206 | 55 | 60 | 75.1 | 58 | 226 | 284 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 40.9 | 258 | 457 | 736 | 0 | — |
| ITEM-0086 | C - Slow Moving | Healthy | 16 | 35 | 14 | 13.5 | 7 | 25 | 61 | 0 | — |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Reorder | 137 | 137 | 45 | 28.9 | 59 | 278 | 420 | 146 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 36.2 | 494 | 831 | 1146 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 11 | 90 | 30 | 7.9 | 13 | 57 | 98 | 0 | 8 |
| ITEM-0092 | B - Core Products | Healthy | 479 | 1118 | 90 | 39.6 | 368 | 1471 | 1725 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 438 | 315 | 7 | 23.1 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 29 | 110 | 7 | 5.5 | 16 | 59 | 170 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5939 | 0 | 90 | 337.7 | 665 | 2266 | 2512 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2928 | 0 | 60 | 204.9 | 365 | 1237 | 1437 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 212 | 0 | 7 | 42.4 | 81 | 121 | 226 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 104 | 0 | 7 | 17.9 | 19 | 66 | 188 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 18 | 72 | 14 | 5.5 | 20 | 69 | 137 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 106.9 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 74 | 59 | 45 | 34.0 | 28 | 129 | 194 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 249.4 | 214 | 568 | 650 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 206 | 310 | 45 | 29.9 | 112 | 430 | 575 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 548 | 1812 | 90 | 33.0 | 639 | 2151 | 2384 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 164 | 757 | 60 | 15.6 | 215 | 856 | 1076 | 0 | 16 |
| ITEM-0108 | C - Slow Moving | Excess | 356 | 0 | 30 | 155.5 | 58 | 129 | 198 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 729 | 365 | 90 | 83.5 | 267 | 1062 | 1246 | 0 | — |
| ITEM-0110 | C - Slow Moving | Excess | 475 | 0 | 60 | 221.5 | 82 | 213 | 278 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 880 | 1105 | 90 | 59.1 | 566 | 1922 | 2131 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 339 | 1296 | 60 | 18.4 | 469 | 1592 | 1849 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 11 | 45 | 14 | 8.2 | 7 | 28 | 68 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 92 | 0 | 45 | 60.9 | 19 | 89 | 134 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Lead-time risk | 473 | 257 | 90 | 78.4 | 184 | 734 | 860 | 130 | 99 |
| ITEM-0119 | B - Core Products | Healthy | 17 | 255 | 30 | 2.8 | 65 | 251 | 377 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 68 | 55 | 30 | 37.3 | 16 | 73 | 128 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 38 | 245 | 7 | 3.2 | 32 | 128 | 377 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 43 | 1013 | 45 | 3.8 | 398 | 924 | 1165 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 173 | 136 | 14 | 32.6 | 127 | 207 | 318 | 0 | — |
| ITEM-0124 | B - Core Products | Reorder | 209 | 0 | 14 | 20.8 | 59 | 210 | 422 | 213 | — |
| ITEM-0125 | B - Core Products | Healthy | 135 | 0 | 7 | 20.8 | 18 | 70 | 207 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 329 | 377 | 45 | 37.0 | 140 | 549 | 736 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1431 | 623 | 90 | 171.5 | 537 | 1297 | 1472 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 247 | 0 | 14 | 42.4 | 34 | 122 | 244 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 217 | 125 | 60 | 55.8 | 64 | 302 | 418 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 129 | 40 | 90 | 107.5 | 30 | 140 | 176 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 3016 | 0 | 60 | 216.5 | 357 | 1207 | 1402 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 31 | 86 | 45 | 27.1 | 30 | 83 | 117 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 95 | 110 | 14 | 10.7 | 65 | 198 | 322 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 379 | 423 | 30 | 26.4 | 191 | 637 | 838 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 679 | 1071 | 60 | 38.4 | 453 | 1533 | 1780 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1646 | 0 | 45 | 165.5 | 155 | 613 | 822 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 126.6 | 583 | 1256 | 1487 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 289 | 455 | 45 | 29.2 | 157 | 612 | 820 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 107 | 255 | 7 | 9.1 | 32 | 127 | 374 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 622 | 0 | 60 | 119.6 | 108 | 426 | 535 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 583 | 0 | 90 | 182.8 | 99 | 390 | 457 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 368 | 0 | 60 | 83.0 | 93 | 364 | 457 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Reorder | 119 | 0 | 60 | 77.1 | 26 | 121 | 167 | 50 | — |
| ITEM-0155 | B - Core Products | Reorder | 152 | 0 | 14 | 20.4 | 42 | 154 | 310 | 160 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 301 | 523 | 30 | 17.2 | 229 | 771 | 1015 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 656 | 0 | 7 | 36.3 | 284 | 429 | 682 | 0 | — |
