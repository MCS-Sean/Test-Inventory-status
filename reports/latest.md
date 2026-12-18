# Synthetic Inventory Health

**Simulation date: 2026-12-18**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 105 |
| Lead-time risk | 10 |
| Reorder | 2 |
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
| ITEM-0001 | B - Core Products | Healthy | 302 | 295 | 30 | 23.1 | 138 | 544 | 819 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 357 | 0 | 7 | 40.5 | 108 | 179 | 364 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 679 | 656 | 60 | 44.6 | 391 | 1320 | 1533 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1567 | 0 | 45 | 322.0 | 79 | 303 | 406 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 68 | 150 | 14 | 9.6 | 42 | 149 | 297 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 25 | 95 | 45 | 15.4 | 21 | 96 | 145 | 0 | — |
| ITEM-0008 | B - Core Products | Healthy | 146 | 0 | 14 | 22.2 | 40 | 139 | 277 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 105 | 47 | 60 | 65.2 | 27 | 126 | 174 | 0 | — |
| ITEM-0010 | B - Core Products | Healthy | 347 | 0 | 90 | 155.4 | 70 | 274 | 321 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 969 | 1260 | 60 | 49.5 | 929 | 2124 | 2399 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 899 | 0 | 7 | 84.4 | 236 | 322 | 471 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 170 | 175 | 90 | 64.3 | 63 | 304 | 383 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 239 | 0 | 7 | 18.0 | 44 | 151 | 336 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 54 | 0 | 7 | 20.9 | 26 | 47 | 124 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 196 | 100 | 45 | 90.5 | 67 | 167 | 232 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 190 | 275 | 45 | 30.4 | 98 | 386 | 518 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 877 | 0 | 30 | 242.1 | 41 | 154 | 230 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2212 | 0 | 60 | 219.3 | 210 | 826 | 1038 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 15 | 147 | 14 | 2.4 | 40 | 136 | 270 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 491 | 0 | 60 | 480.3 | 18 | 81 | 112 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1803 | 475 | 90 | 112.1 | 615 | 2080 | 2305 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 18 | 20 | 30 | 29.5 | 7 | 26 | 45 | 0 | — |
| ITEM-0027 | A - Top Movers | Healthy | 426 | 2189 | 60 | 24.6 | 964 | 2021 | 2264 | 0 | — |
| ITEM-0028 | C - Slow Moving | Lead-time risk | 52 | 62 | 30 | 22.7 | 20 | 91 | 160 | 0 | 23 |
| ITEM-0029 | B - Core Products | Healthy | 753 | 0 | 90 | 132.6 | 175 | 692 | 811 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 40 | 0 | 7 | 61.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 840 | 0 | 14 | 153.3 | 33 | 116 | 231 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 47 | 395 | 60 | 11.0 | 69 | 330 | 458 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 44 | 240 | 45 | 11.5 | 63 | 240 | 320 | 0 | 12 |
| ITEM-0034 | C - Slow Moving | Excess | 556 | 0 | 60 | 360.0 | 55 | 150 | 196 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 312 | 0 | 14 | 28.1 | 65 | 232 | 465 | 0 | — |
| ITEM-0036 | B - Core Products | Lead-time risk | 9 | 170 | 7 | 1.4 | 105 | 158 | 297 | 0 | 2 |
| ITEM-0037 | B - Core Products | Healthy | 66 | 95 | 14 | 14.5 | 28 | 97 | 192 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 118 | 367 | 30 | 14.0 | 90 | 353 | 530 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 280 | 640 | 30 | 18.9 | 157 | 616 | 927 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3827 | 0 | 60 | 449.1 | 224 | 744 | 864 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 510 | 0 | 14 | 51.8 | 208 | 356 | 563 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 49 | 122 | 14 | 8.9 | 34 | 117 | 232 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1222 | 475 | 90 | 135.8 | 510 | 1329 | 1518 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 487 | 0 | 45 | 147.1 | 41 | 194 | 293 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 229 | 235 | 90 | 74.7 | 129 | 409 | 501 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 758 | 260 | 60 | 101.8 | 299 | 754 | 910 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 153 | 205 | 14 | 29.2 | 126 | 205 | 315 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 30 | 25 | 45 | 38.6 | 12 | 48 | 72 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 21.3 | 281 | 691 | 832 | 0 | 22 |
| ITEM-0052 | B - Core Products | Healthy | 207 | 0 | 7 | 21.8 | 24 | 100 | 299 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 119 | 0 | 7 | 16.7 | 19 | 76 | 226 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3773 | 0 | 60 | 410.6 | 237 | 798 | 927 | 0 | — |
| ITEM-0055 | A - Top Movers | Reorder | 67 | 110 | 14 | 8.4 | 62 | 182 | 294 | 120 | — |
| ITEM-0056 | A - Top Movers | Healthy | 471 | 1945 | 90 | 27.5 | 652 | 2210 | 2449 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 71.0 | 360 | 637 | 824 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 265 | 0 | 45 | 63.4 | 67 | 260 | 347 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 113 | 0 | 14 | 22.5 | 29 | 105 | 210 | 0 | — |
| ITEM-0062 | C - Slow Moving | Lead-time risk | 48 | 52 | 30 | 25.3 | 17 | 76 | 133 | 0 | 26 |
| ITEM-0063 | B - Core Products | Healthy | 218 | 0 | 14 | 35.7 | 36 | 128 | 256 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 62.1 | 223 | 556 | 670 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 236 | 1110 | 60 | 17.7 | 273 | 1088 | 1368 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 148 | 253 | 45 | 24.8 | 93 | 368 | 494 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 155 | 240 | 14 | 9.4 | 121 | 370 | 601 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 57 | 195 | 30 | 11.7 | 54 | 206 | 308 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 32 | 0 | 7 | 12.1 | 6 | 28 | 107 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 256 | 0 | 45 | 127.3 | 66 | 159 | 219 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 21 | 0 | 7 | 42.0 | 3 | 7 | 22 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 472 | 510 | 60 | 40.0 | 244 | 964 | 1211 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3174 | 0 | 90 | 667.4 | 147 | 580 | 680 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 30 | 59 | 14 | 15.2 | 10 | 40 | 99 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 29 | 28 | 45 | 36.8 | 12 | 49 | 72 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 197 | 0 | 7 | 93.3 | 6 | 23 | 87 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 695 | 90 | 0.0 | 169 | 562 | 691 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 81 | 755 | 45 | 7.2 | 179 | 700 | 937 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 385 | 0 | 45 | 159.7 | 30 | 141 | 214 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 357 | 464 | 90 | 53.9 | 205 | 808 | 947 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 64 | 245 | 7 | 5.6 | 30 | 122 | 363 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 302 | 0 | 14 | 30.3 | 58 | 208 | 417 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 185 | 55 | 60 | 64.3 | 61 | 237 | 297 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 542 | 0 | 14 | 40.9 | 258 | 457 | 736 | 0 | — |
| ITEM-0086 | C - Slow Moving | Lead-time risk | 6 | 35 | 14 | 4.8 | 7 | 26 | 64 | 0 | 5 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 115 | 283 | 45 | 24.1 | 59 | 279 | 422 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 36.2 | 494 | 831 | 1146 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 4 | 90 | 30 | 2.8 | 13 | 58 | 101 | 0 | 3 |
| ITEM-0092 | B - Core Products | Healthy | 427 | 1118 | 90 | 35.0 | 371 | 1483 | 1739 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 753 | 0 | 7 | 39.7 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 101 | 0 | 7 | 18.1 | 16 | 61 | 178 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5866 | 0 | 90 | 338.4 | 655 | 2233 | 2475 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2871 | 0 | 60 | 201.9 | 364 | 1232 | 1431 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 106 | 170 | 7 | 17.2 | 95 | 145 | 275 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 69 | 0 | 7 | 11.5 | 20 | 68 | 194 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 62 | 76 | 14 | 18.1 | 21 | 73 | 145 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1326 | 395 | 60 | 135.5 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Lead-time risk | 60 | 125 | 45 | 26.3 | 29 | 134 | 203 | 0 | 27 |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Excess | 970 | 267 | 90 | 334.5 | 175 | 439 | 500 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 173 | 310 | 45 | 24.5 | 114 | 439 | 587 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 475 | 1812 | 90 | 28.3 | 644 | 2170 | 2405 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 116 | 757 | 60 | 11.1 | 214 | 852 | 1071 | 0 | 12 |
| ITEM-0108 | C - Slow Moving | Excess | 356 | 0 | 30 | 159.4 | 58 | 128 | 195 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 700 | 550 | 90 | 80.8 | 265 | 1054 | 1236 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 414 | 0 | 60 | 146.7 | 95 | 268 | 352 | 0 | — |
| ITEM-0111 | A - Top Movers | Reorder | 820 | 1105 | 90 | 54.7 | 569 | 1934 | 2144 | 220 | — |
| ITEM-0112 | A - Top Movers | Healthy | 279 | 1572 | 60 | 15.2 | 470 | 1593 | 1850 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 49 | 0 | 14 | 35.9 | 7 | 28 | 69 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 85 | 50 | 45 | 55.4 | 19 | 90 | 136 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 573 | 263 | 90 | 95.0 | 184 | 734 | 860 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 238 | 140 | 30 | 38.4 | 67 | 260 | 390 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 59 | 55 | 30 | 33.0 | 16 | 72 | 126 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 251 | 0 | 7 | 21.8 | 31 | 124 | 366 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 249 | 807 | 45 | 24.1 | 378 | 854 | 1072 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 173 | 136 | 14 | 32.6 | 127 | 207 | 318 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 168 | 213 | 14 | 16.8 | 59 | 209 | 419 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 106 | 0 | 7 | 16.2 | 18 | 71 | 208 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 640 | 0 | 30 | 115.0 | 216 | 389 | 506 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 302 | 377 | 45 | 33.9 | 140 | 550 | 737 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1431 | 623 | 90 | 171.5 | 537 | 1297 | 1472 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 231 | 0 | 14 | 40.1 | 34 | 121 | 242 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 202 | 125 | 60 | 52.8 | 62 | 296 | 410 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 121 | 40 | 90 | 96.4 | 31 | 146 | 183 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 2956 | 0 | 60 | 211.0 | 359 | 1214 | 1410 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 74 | 43 | 45 | 72.4 | 28 | 76 | 106 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 157 | 135 | 14 | 17.3 | 66 | 202 | 329 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 325 | 423 | 30 | 22.7 | 190 | 633 | 833 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 632 | 1071 | 60 | 36.0 | 451 | 1523 | 1769 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1602 | 0 | 45 | 159.5 | 157 | 620 | 830 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 253 | 455 | 45 | 26.2 | 153 | 597 | 800 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 62 | 255 | 7 | 5.3 | 31 | 125 | 370 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 591 | 0 | 60 | 111.0 | 112 | 437 | 549 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 557 | 0 | 90 | 166.5 | 104 | 409 | 479 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 338 | 106 | 60 | 73.1 | 98 | 380 | 478 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 812 | 200 | 90 | 141.1 | 366 | 890 | 1011 | 0 | — |
| ITEM-0154 | C - Slow Moving | Lead-time risk | 106 | 50 | 60 | 64.0 | 28 | 129 | 179 | 0 | 65 |
| ITEM-0155 | B - Core Products | Healthy | 122 | 160 | 14 | 16.4 | 42 | 154 | 310 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 475 | 528 | 30 | 26.8 | 232 | 783 | 1031 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 456 | 0 | 7 | 24.0 | 297 | 449 | 715 | 0 | — |
