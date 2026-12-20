# Synthetic Inventory Health

**Simulation date: 2026-12-20**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 20 |
| Healthy | 102 |
| Lead-time risk | 10 |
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
| ITEM-0001 | B - Core Products | Healthy | 279 | 295 | 30 | 21.3 | 139 | 545 | 820 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 357 | 0 | 7 | 40.5 | 108 | 179 | 364 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 657 | 656 | 60 | 43.6 | 387 | 1307 | 1517 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1557 | 0 | 45 | 317.8 | 80 | 306 | 409 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 192 | 0 | 14 | 26.5 | 43 | 152 | 304 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 21 | 95 | 45 | 12.8 | 21 | 97 | 146 | 0 | — |
| ITEM-0008 | B - Core Products | Reorder | 128 | 0 | 14 | 19.3 | 40 | 140 | 279 | 155 | — |
| ITEM-0009 | C - Slow Moving | Lead-time risk | 96 | 47 | 60 | 57.2 | 28 | 131 | 181 | 0 | 58 |
| ITEM-0010 | B - Core Products | Healthy | 338 | 0 | 90 | 147.0 | 72 | 282 | 330 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 969 | 1260 | 60 | 49.5 | 929 | 2124 | 2399 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 899 | 0 | 7 | 84.4 | 236 | 322 | 471 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 168 | 175 | 90 | 64.3 | 62 | 300 | 378 | 0 | — |
| ITEM-0014 | A - Top Movers | Healthy | 225 | 0 | 7 | 17.2 | 44 | 149 | 333 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 54 | 0 | 7 | 20.9 | 26 | 47 | 124 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 196 | 100 | 45 | 98.5 | 65 | 157 | 217 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 177 | 275 | 45 | 28.0 | 99 | 390 | 523 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 856 | 0 | 30 | 227.9 | 43 | 160 | 239 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2193 | 0 | 60 | 215.7 | 211 | 832 | 1045 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 146 | 0 | 14 | 22.6 | 41 | 138 | 274 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 488 | 0 | 60 | 477.4 | 18 | 81 | 112 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 1764 | 475 | 90 | 109.0 | 618 | 2092 | 2318 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 17 | 20 | 30 | 27.8 | 7 | 26 | 45 | 0 | — |
| ITEM-0027 | A - Top Movers | Healthy | 426 | 2189 | 60 | 24.6 | 964 | 2021 | 2264 | 0 | — |
| ITEM-0028 | C - Slow Moving | Lead-time risk | 46 | 62 | 30 | 19.8 | 21 | 93 | 163 | 0 | 20 |
| ITEM-0029 | B - Core Products | Healthy | 737 | 0 | 90 | 127.8 | 178 | 703 | 824 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 40 | 0 | 7 | 61.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 822 | 0 | 14 | 147.1 | 34 | 118 | 236 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 40 | 395 | 60 | 9.4 | 69 | 330 | 458 | 0 | — |
| ITEM-0033 | B - Core Products | Lead-time risk | 33 | 240 | 45 | 8.5 | 64 | 243 | 325 | 0 | 9 |
| ITEM-0034 | C - Slow Moving | Excess | 556 | 0 | 60 | 360.0 | 55 | 150 | 196 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 297 | 0 | 14 | 27.0 | 64 | 230 | 461 | 0 | — |
| ITEM-0036 | B - Core Products | Stockout | 0 | 170 | 7 | 0.0 | 105 | 161 | 307 | 0 | 1 |
| ITEM-0037 | B - Core Products | Healthy | 50 | 95 | 14 | 10.8 | 29 | 99 | 197 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 101 | 367 | 30 | 12.1 | 89 | 349 | 525 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 235 | 640 | 30 | 15.7 | 159 | 623 | 938 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 3815 | 0 | 60 | 448.2 | 224 | 744 | 863 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 440 | 0 | 14 | 41.4 | 212 | 372 | 595 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 33 | 122 | 14 | 5.9 | 35 | 119 | 236 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 1222 | 475 | 90 | 135.8 | 510 | 1329 | 1518 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 480 | 0 | 45 | 145.9 | 41 | 193 | 291 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 229 | 235 | 90 | 74.7 | 129 | 409 | 501 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 177 | 219 | 60 | 59.4 | 125 | 307 | 396 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 758 | 260 | 60 | 115.6 | 273 | 673 | 811 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Healthy | 153 | 205 | 14 | 29.2 | 126 | 205 | 315 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 28 | 25 | 45 | 35.0 | 12 | 49 | 73 | 0 | — |
| ITEM-0051 | B - Core Products | Lead-time risk | 143 | 845 | 60 | 21.3 | 281 | 691 | 832 | 0 | 22 |
| ITEM-0052 | B - Core Products | Healthy | 189 | 0 | 7 | 20.0 | 24 | 100 | 299 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 112 | 0 | 7 | 15.9 | 19 | 76 | 224 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 3737 | 0 | 60 | 396.6 | 243 | 818 | 950 | 0 | — |
| ITEM-0055 | A - Top Movers | Healthy | 37 | 230 | 14 | 4.5 | 63 | 186 | 301 | 0 | — |
| ITEM-0056 | A - Top Movers | Healthy | 427 | 1945 | 90 | 24.8 | 657 | 2227 | 2468 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 633 | 305 | 30 | 98.9 | 285 | 484 | 618 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 251 | 95 | 45 | 58.7 | 68 | 265 | 355 | 0 | — |
| ITEM-0061 | B - Core Products | Reorder | 99 | 0 | 14 | 19.6 | 29 | 105 | 211 | 115 | — |
| ITEM-0062 | C - Slow Moving | Lead-time risk | 41 | 52 | 30 | 21.2 | 18 | 78 | 136 | 0 | 22 |
| ITEM-0063 | B - Core Products | Healthy | 205 | 0 | 14 | 33.5 | 36 | 128 | 257 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 338 | 325 | 60 | 62.1 | 223 | 556 | 670 | 0 | — |
| ITEM-0065 | B - Core Products | Healthy | 218 | 1110 | 60 | 16.3 | 273 | 1087 | 1367 | 0 | — |
| ITEM-0066 | B - Core Products | Healthy | 137 | 253 | 45 | 22.9 | 94 | 370 | 496 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 126 | 490 | 14 | 7.6 | 122 | 372 | 605 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 50 | 195 | 30 | 10.3 | 54 | 205 | 308 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 26 | 85 | 7 | 9.8 | 7 | 29 | 109 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 256 | 0 | 45 | 132.4 | 66 | 155 | 213 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 19 | 0 | 7 | 36.4 | 3 | 8 | 23 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 442 | 763 | 60 | 37.1 | 246 | 972 | 1222 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3161 | 0 | 90 | 657.0 | 148 | 586 | 687 | 0 | — |
| ITEM-0074 | C - Slow Moving | Healthy | 27 | 59 | 14 | 13.8 | 10 | 40 | 98 | 0 | — |
| ITEM-0075 | C - Slow Moving | Healthy | 27 | 28 | 45 | 34.2 | 12 | 49 | 72 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 317 | 1254 | 90 | 32.5 | 430 | 1318 | 1611 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 186 | 0 | 7 | 83.7 | 6 | 24 | 91 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 695 | 90 | 0.0 | 169 | 562 | 691 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 55 | 755 | 45 | 4.8 | 179 | 702 | 941 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 381 | 0 | 45 | 158.0 | 30 | 141 | 214 | 0 | — |
| ITEM-0081 | B - Core Products | Reorder | 343 | 464 | 90 | 51.3 | 207 | 816 | 957 | 150 | — |
| ITEM-0082 | B - Core Products | Healthy | 278 | 0 | 7 | 24.1 | 30 | 123 | 365 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 273 | 0 | 14 | 26.8 | 59 | 212 | 427 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 174 | 125 | 60 | 58.2 | 63 | 246 | 309 | 0 | — |
| ITEM-0085 | B - Core Products | Reorder | 364 | 0 | 14 | 26.9 | 265 | 468 | 752 | 390 | — |
| ITEM-0086 | C - Slow Moving | Lead-time risk | 4 | 35 | 14 | 3.2 | 7 | 26 | 64 | 0 | 4 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 107 | 283 | 45 | 22.4 | 59 | 279 | 422 | 0 | — |
| ITEM-0089 | A - Top Movers | Healthy | 814 | 332 | 14 | 37.6 | 491 | 816 | 1119 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 1 | 90 | 30 | 0.7 | 13 | 59 | 103 | 0 | 1 |
| ITEM-0092 | B - Core Products | Healthy | 408 | 1118 | 90 | 33.7 | 368 | 1471 | 1725 | 0 | — |
| ITEM-0093 | A - Top Movers | Healthy | 753 | 0 | 7 | 39.7 | 331 | 483 | 749 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 78 | 0 | 7 | 13.7 | 17 | 63 | 183 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 5829 | 0 | 90 | 338.0 | 651 | 2221 | 2462 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 2835 | 0 | 60 | 200.0 | 362 | 1227 | 1426 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 106 | 170 | 7 | 17.2 | 95 | 145 | 275 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Healthy | 57 | 135 | 7 | 9.4 | 20 | 69 | 197 | 0 | — |
| ITEM-0100 | B - Core Products | Healthy | 47 | 76 | 14 | 13.4 | 22 | 75 | 149 | 0 | — |
| ITEM-0101 | B - Core Products | Healthy | 1326 | 395 | 60 | 135.5 | 427 | 1025 | 1230 | 0 | — |
| ITEM-0102 | C - Slow Moving | Lead-time risk | 53 | 125 | 45 | 22.9 | 29 | 136 | 205 | 0 | 23 |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Excess | 970 | 267 | 90 | 357.8 | 170 | 417 | 474 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 318 | 150 | 45 | 44.7 | 114 | 442 | 591 | 0 | — |
| ITEM-0106 | A - Top Movers | Healthy | 466 | 1812 | 90 | 28.3 | 635 | 2134 | 2364 | 0 | — |
| ITEM-0107 | B - Core Products | Lead-time risk | 98 | 757 | 60 | 9.5 | 213 | 846 | 1064 | 0 | 10 |
| ITEM-0108 | C - Slow Moving | Excess | 356 | 0 | 30 | 159.4 | 58 | 128 | 195 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 686 | 550 | 90 | 79.7 | 264 | 1048 | 1229 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 414 | 0 | 60 | 146.7 | 95 | 268 | 352 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 794 | 1325 | 90 | 53.4 | 564 | 1917 | 2125 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 245 | 1572 | 60 | 13.3 | 471 | 1597 | 1855 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1542 | 0 | 45 | 163.8 | 555 | 988 | 1120 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 44 | 0 | 14 | 31.2 | 7 | 29 | 71 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 421 | 0 | 14 | 48.1 | 190 | 322 | 506 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 82 | 50 | 45 | 53.5 | 19 | 90 | 136 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Healthy | 562 | 263 | 90 | 94.5 | 181 | 722 | 847 | 0 | — |
| ITEM-0119 | B - Core Products | Healthy | 225 | 140 | 30 | 36.1 | 67 | 261 | 392 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 56 | 55 | 30 | 32.1 | 15 | 70 | 122 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 224 | 0 | 7 | 19.5 | 31 | 124 | 365 | 0 | — |
| ITEM-0122 | B - Core Products | Healthy | 177 | 807 | 45 | 16.6 | 385 | 877 | 1102 | 0 | — |
| ITEM-0123 | B - Core Products | Healthy | 173 | 136 | 14 | 32.6 | 127 | 207 | 318 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 137 | 213 | 14 | 13.4 | 60 | 214 | 428 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 96 | 0 | 7 | 14.5 | 18 | 71 | 210 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | B - Core Products | Healthy | 620 | 0 | 30 | 107.1 | 217 | 397 | 519 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 280 | 377 | 45 | 31.4 | 140 | 550 | 738 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1904 | 0 | 90 | 190.2 | 604 | 1516 | 1726 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 217 | 0 | 14 | 37.2 | 34 | 122 | 244 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 197 | 125 | 60 | 53.1 | 61 | 288 | 399 | 0 | — |
| ITEM-0134 | C - Slow Moving | Healthy | 118 | 40 | 90 | 94.0 | 31 | 146 | 183 | 0 | — |
| ITEM-0135 | A - Top Movers | Excess | 2929 | 0 | 60 | 210.6 | 356 | 1205 | 1400 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 74 | 43 | 45 | 72.4 | 28 | 76 | 106 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Healthy | 136 | 135 | 14 | 15.0 | 66 | 202 | 329 | 0 | — |
| ITEM-0139 | A - Top Movers | Healthy | 301 | 423 | 30 | 21.3 | 188 | 626 | 823 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 578 | 1071 | 60 | 32.1 | 462 | 1560 | 1812 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1583 | 0 | 45 | 159.0 | 156 | 614 | 824 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1395 | 340 | 60 | 147.7 | 543 | 1120 | 1318 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 224 | 455 | 45 | 23.1 | 154 | 601 | 805 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 23 | 255 | 7 | 2.0 | 32 | 127 | 374 | 0 | — |
| ITEM-0145 | B - Core Products | Healthy | 585 | 0 | 60 | 111.3 | 111 | 432 | 542 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 543 | 0 | 90 | 158.2 | 107 | 420 | 492 | 0 | — |
| ITEM-0148 | B - Core Products | Excess | 921 | 0 | 14 | 127.3 | 217 | 326 | 478 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 400 | 290 | 14 | 32.4 | 241 | 427 | 686 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 326 | 106 | 60 | 69.5 | 99 | 386 | 484 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 812 | 200 | 90 | 141.1 | 366 | 890 | 1011 | 0 | — |
| ITEM-0154 | C - Slow Moving | Lead-time risk | 100 | 50 | 60 | 59.6 | 28 | 131 | 181 | 0 | 60 |
| ITEM-0155 | B - Core Products | Healthy | 97 | 160 | 14 | 13.0 | 43 | 156 | 313 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 422 | 528 | 30 | 23.4 | 236 | 794 | 1046 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 456 | 0 | 7 | 24.0 | 297 | 449 | 715 | 0 | — |
