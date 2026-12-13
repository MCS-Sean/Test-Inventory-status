# Synthetic Inventory Health

**Simulation date: 2026-12-13**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 19 |
| Healthy | 105 |
| Lead-time risk | 8 |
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
| ITEM-0001 | B - Core Products | Healthy | 351 | 295 | 30 | 26.2 | 141 | 556 | 837 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 122 | 235 | 7 | 12.4 | 115 | 194 | 401 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 745 | 656 | 60 | 48.7 | 392 | 1325 | 1539 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1596 | 0 | 45 | 336.4 | 78 | 297 | 396 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 114 | 150 | 14 | 16.4 | 41 | 146 | 292 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 31 | 95 | 45 | 19.0 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 86 | 90 | 14 | 13.2 | 49 | 147 | 238 | 0 | — |
| ITEM-0009 | C - Slow Moving | Reorder | 119 | 0 | 60 | 77.6 | 26 | 120 | 166 | 47 | — |
| ITEM-0010 | B - Core Products | Healthy | 365 | 0 | 90 | 172.0 | 67 | 261 | 305 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1052 | 1260 | 60 | 56.4 | 911 | 2050 | 2311 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 951 | 0 | 7 | 92.2 | 235 | 318 | 462 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 183 | 175 | 90 | 68.3 | 63 | 307 | 388 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 305 | 0 | 7 | 22.9 | 35 | 142 | 422 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 87 | 0 | 7 | 39.3 | 24 | 42 | 109 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 200 | 100 | 45 | 81.1 | 71 | 185 | 259 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 232 | 275 | 45 | 37.7 | 96 | 380 | 509 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 901 | 0 | 30 | 259.9 | 39 | 147 | 220 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2269 | 0 | 60 | 222.0 | 212 | 836 | 1051 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 71 | 147 | 14 | 11.8 | 38 | 129 | 255 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 499 | 0 | 60 | 499.0 | 18 | 79 | 109 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1882 | 235 | 90 | 119.3 | 605 | 2041 | 2262 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 23 | 20 | 30 | 39.8 | 7 | 25 | 43 | 0 | — |
| ITEM-0027 | A - Top Movers | Lead-time risk | 172 | 2443 | 60 | 8.8 | 1039 | 2235 | 2509 | 0 | 22 |
| ITEM-0028 | C - Slow Moving | Lead-time risk | 76 | 62 | 30 | 35.6 | 19 | 86 | 150 | 0 | 36 |
| ITEM-0029 | B - Core Products | Healthy | 802 | 0 | 90 | 147.6 | 167 | 662 | 776 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 40 | 0 | 7 | 61.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 885 | 0 | 14 | 170.9 | 31 | 109 | 218 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 70 | 265 | 60 | 16.4 | 68 | 328 | 456 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 69 | 240 | 45 | 18.6 | 61 | 232 | 310 | 0 | 19 |
| ITEM-0034 | C - Slow Moving | Excess | 566 | 0 | 60 | 394.9 | 53 | 141 | 184 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 117 | 245 | 14 | 10.4 | 65 | 234 | 469 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 50.1 | 87 | 122 | 213 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 20 | 80 | 14 | 4.7 | 26 | 90 | 178 | 0 | — |
| ITEM-0038 | B - Core Products | Reorder | 166 | 181 | 30 | 19.6 | 91 | 355 | 533 | 186 | — |
| ITEM-0039 | B - Core Products | Healthy | 353 | 320 | 30 | 23.7 | 158 | 620 | 933 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3907 | 0 | 60 | 488.4 | 209 | 697 | 809 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 48.2 | 230 | 406 | 653 | 0 | — |
| ITEM-0042 | B - Core Products | Lead-time risk | 98 | 0 | 14 | 18.8 | 32 | 111 | 220 | 122 | 19 |
| ITEM-0043 | B - Core Products | Healthy | 1374 | 475 | 90 | 179.5 | 465 | 1162 | 1323 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 507 | 0 | 45 | 155.7 | 40 | 190 | 288 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 262 | 235 | 90 | 97.0 | 119 | 365 | 446 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 253 | 765 | 60 | 31.8 | 308 | 794 | 961 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 237 | 0 | 14 | 45.8 | 124 | 202 | 311 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 36 | 25 | 45 | 47.0 | 12 | 48 | 71 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 20.2 | 285 | 718 | 867 | 0 | 21 |
| ITEM-0052 | B - Core Products | Healthy | 56 | 209 | 7 | 5.9 | 24 | 100 | 298 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 149 | 0 | 7 | 20.7 | 19 | 77 | 228 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3842 | 0 | 60 | 437.1 | 226 | 763 | 886 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 132 | 110 | 14 | 17.5 | 58 | 171 | 277 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 551 | 1945 | 90 | 32.1 | 653 | 2214 | 2454 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 56.9 | 410 | 756 | 989 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 297 | 0 | 45 | 74.5 | 64 | 248 | 332 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 133 | 0 | 14 | 26.0 | 29 | 106 | 214 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 19 | 101 | 30 | 10.9 | 16 | 71 | 123 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 255 | 0 | 14 | 42.1 | 35 | 126 | 253 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 56.2 | 236 | 603 | 729 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 316 | 805 | 60 | 24.1 | 269 | 1070 | 1346 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 180 | 253 | 45 | 30.6 | 92 | 363 | 486 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 245 | 240 | 14 | 14.7 | 122 | 372 | 605 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 91 | 195 | 30 | 19.3 | 52 | 199 | 298 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 46 | 0 | 7 | 17.6 | 6 | 27 | 106 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 276 | 0 | 45 | 147.9 | 64 | 150 | 206 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 22 | 0 | 7 | 39.6 | 3 | 8 | 25 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 525 | 510 | 60 | 44.4 | 244 | 966 | 1214 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3210 | 0 | 90 | 708.1 | 139 | 552 | 647 | 0 | — |
| ITEM-0074 | C - Slow Moving | Reorder | 39 | 0 | 14 | 19.8 | 9 | 39 | 98 | 59 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 32 | 28 | 45 | 40.0 | 12 | 49 | 73 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 441 | 909 | 90 | 49.0 | 406 | 1225 | 1495 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 215 | 0 | 7 | 108.7 | 5 | 21 | 81 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 161 | 523 | 643 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 153 | 755 | 45 | 13.8 | 174 | 684 | 916 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 397 | 0 | 45 | 166.2 | 30 | 140 | 212 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 383 | 464 | 90 | 56.0 | 211 | 833 | 977 | 0 | — |
| ITEM-0082 | B - Core Products | Reorder | 121 | 0 | 7 | 10.6 | 30 | 122 | 362 | 245 | — |
| ITEM-0083 | B - Core Products | Healthy | 349 | 0 | 14 | 34.2 | 59 | 213 | 427 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 211 | 55 | 60 | 77.8 | 58 | 224 | 281 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 40.9 | 258 | 457 | 736 | 0 | — |
| ITEM-0086 | C - Slow Moving | Healthy | 18 | 35 | 14 | 15.3 | 7 | 25 | 60 | 0 | — |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 141 | 137 | 45 | 29.9 | 58 | 276 | 417 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 435 | 711 | 14 | 19.4 | 494 | 831 | 1146 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 12 | 45 | 30 | 8.5 | 13 | 57 | 100 | 45 | 9 |
| ITEM-0092 | B - Core Products | Healthy | 488 | 1118 | 90 | 40.3 | 368 | 1471 | 1725 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 438 | 315 | 7 | 23.1 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 39 | 110 | 7 | 7.5 | 16 | 58 | 167 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5959 | 0 | 90 | 341.2 | 660 | 2250 | 2494 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2940 | 0 | 60 | 204.2 | 368 | 1247 | 1448 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 212 | 0 | 7 | 42.4 | 81 | 121 | 226 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 113 | 0 | 7 | 19.6 | 19 | 66 | 187 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 19 | 72 | 14 | 5.9 | 20 | 69 | 137 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1046 | 675 | 60 | 106.9 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 79 | 59 | 45 | 37.0 | 27 | 126 | 190 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 213.4 | 243 | 657 | 752 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 217 | 310 | 45 | 31.8 | 111 | 426 | 569 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 570 | 1812 | 90 | 34.5 | 636 | 2141 | 2372 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 175 | 757 | 60 | 16.9 | 214 | 848 | 1065 | 0 | 17 |
| ITEM-0108 | C - Slow Moving | Excess | 356 | 0 | 30 | 155.5 | 58 | 129 | 198 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 740 | 365 | 90 | 85.1 | 266 | 1058 | 1241 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 188.3 | 91 | 245 | 321 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 892 | 1105 | 90 | 60.2 | 563 | 1912 | 2120 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 83 | 1576 | 60 | 4.5 | 470 | 1594 | 1852 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1067 | 475 | 45 | 113.4 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 13 | 45 | 14 | 9.8 | 7 | 27 | 67 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 216 | 205 | 14 | 24.7 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 44 | 50 | 45 | 28.9 | 19 | 90 | 135 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Lead-time risk | 480 | 257 | 90 | 79.6 | 184 | 734 | 860 | 0 | 101 |
| ITEM-0119 | B - Core Products | Healthy | 22 | 255 | 30 | 3.7 | 65 | 251 | 376 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 69 | 55 | 30 | 37.9 | 16 | 73 | 128 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 59 | 245 | 7 | 5.0 | 31 | 126 | 374 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 110 | 1013 | 45 | 10.3 | 388 | 880 | 1105 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 173 | 136 | 14 | 32.6 | 127 | 207 | 318 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 216 | 0 | 14 | 21.5 | 59 | 210 | 422 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 143 | 0 | 7 | 22.0 | 18 | 70 | 207 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 339 | 377 | 45 | 38.5 | 139 | 545 | 730 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1431 | 623 | 90 | 171.5 | 537 | 1297 | 1472 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 257 | 0 | 14 | 44.6 | 34 | 121 | 242 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 220 | 125 | 60 | 56.6 | 64 | 302 | 418 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 130 | 40 | 90 | 109.3 | 30 | 139 | 174 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 3030 | 0 | 60 | 217.3 | 358 | 1209 | 1404 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 31 | 86 | 45 | 27.1 | 30 | 83 | 117 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 105 | 110 | 14 | 11.9 | 65 | 197 | 321 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 391 | 423 | 30 | 27.2 | 191 | 637 | 838 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 691 | 1071 | 60 | 38.8 | 456 | 1542 | 1791 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1660 | 0 | 45 | 167.7 | 155 | 611 | 819 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 126.6 | 583 | 1256 | 1487 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 291 | 455 | 45 | 29.0 | 159 | 621 | 831 | 0 | — |
| ITEM-0144 | B - Core Products | Reorder | 120 | 0 | 7 | 10.2 | 32 | 127 | 374 | 255 | — |
| ITEM-0145 | B - Core Products | Healthy | 629 | 0 | 60 | 122.5 | 107 | 421 | 528 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 587 | 0 | 90 | 184.7 | 99 | 389 | 455 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 373 | 0 | 60 | 85.0 | 93 | 361 | 453 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 122 | 0 | 60 | 80.7 | 25 | 118 | 163 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 162 | 0 | 14 | 21.8 | 42 | 154 | 310 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 322 | 523 | 30 | 18.7 | 228 | 763 | 1004 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 656 | 0 | 7 | 36.3 | 284 | 429 | 682 | 0 | — |
