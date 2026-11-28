# Synthetic Inventory Health

**Simulation date: 2026-11-28**

All products, quantities, demand, and supplier lead times are fictional. No financial fields.

Snapshot: after demand and receipts, before new simulated orders. No real orders are placed.

## Health summary

| Status | Items |
|---|---:|
| Dead inventory | 22 |
| Excess | 21 |
| Healthy | 104 |
| Lead-time risk | 7 |
| Reorder | 3 |
| Stockout | 3 |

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
| ITEM-0001 | B - Core Products | Healthy | 235 | 597 | 30 | 17.5 | 142 | 559 | 842 | 0 | — |
| ITEM-0002 | B - Core Products | Healthy | 348 | 0 | 7 | 44.8 | 102 | 165 | 328 | 0 | — |
| ITEM-0003 | Dead Inv | Dead inventory | 35 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0004 | A - Top Movers | Healthy | 314 | 1107 | 60 | 20.8 | 390 | 1312 | 1524 | 0 | — |
| ITEM-0005 | B - Core Products | Excess | 1718 | 0 | 45 | 427.1 | 65 | 251 | 335 | 0 | — |
| ITEM-0006 | B - Core Products | Healthy | 222 | 0 | 14 | 32.0 | 41 | 146 | 291 | 0 | — |
| ITEM-0007 | C - Slow Moving | Healthy | 58 | 46 | 45 | 37.8 | 20 | 91 | 137 | 0 | — |
| ITEM-0008 | A - Top Movers | Healthy | 101 | 130 | 14 | 17.4 | 42 | 129 | 211 | 0 | — |
| ITEM-0009 | C - Slow Moving | Healthy | 151 | 0 | 60 | 107.9 | 24 | 110 | 152 | 0 | — |
| ITEM-0010 | B - Core Products | Excess | 414 | 0 | 90 | 220.5 | 59 | 230 | 270 | 0 | — |
| ITEM-0011 | A - Top Movers | Healthy | 1422 | 765 | 60 | 97.7 | 802 | 1690 | 1894 | 0 | — |
| ITEM-0012 | A - Top Movers | Excess | 1111 | 0 | 7 | 91.3 | 272 | 370 | 540 | 0 | — |
| ITEM-0013 | C - Slow Moving | Healthy | 226 | 90 | 90 | 85.5 | 63 | 304 | 383 | 0 | — |
| ITEM-0014 | B - Core Products | Healthy | 192 | 0 | 7 | 14.4 | 34 | 141 | 421 | 0 | — |
| ITEM-0015 | C - Slow Moving | Healthy | 101 | 0 | 7 | 49.1 | 24 | 41 | 103 | 0 | — |
| ITEM-0016 | C - Slow Moving | Healthy | 147 | 80 | 45 | 57.3 | 75 | 194 | 271 | 0 | — |
| ITEM-0017 | B - Core Products | Healthy | 157 | 300 | 45 | 24.9 | 99 | 390 | 522 | 0 | — |
| ITEM-0018 | B - Core Products | Excess | 984 | 0 | 30 | 329.2 | 34 | 127 | 190 | 0 | — |
| ITEM-0019 | B - Core Products | Excess | 2430 | 0 | 60 | 235.9 | 214 | 843 | 1059 | 0 | — |
| ITEM-0020 | B - Core Products | Healthy | 60 | 135 | 14 | 10.7 | 34 | 119 | 237 | 0 | — |
| ITEM-0021 | C - Slow Moving | Excess | 518 | 0 | 60 | 582.8 | 16 | 71 | 97 | 0 | — |
| ITEM-0022 | Dead Inv | Dead inventory | 99 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0023 | Dead Inv | Dead inventory | 65 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0024 | A - Top Movers | Healthy | 2116 | 0 | 90 | 133.4 | 607 | 2051 | 2273 | 0 | — |
| ITEM-0025 | Dead Inv | Dead inventory | 21 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0026 | C - Slow Moving | Healthy | 11 | 20 | 30 | 21.1 | 6 | 23 | 38 | 0 | — |
| ITEM-0027 | A - Top Movers | Healthy | 650 | 1299 | 60 | 41.0 | 925 | 1892 | 2114 | 0 | — |
| ITEM-0028 | C - Slow Moving | Healthy | 118 | 0 | 30 | 60.7 | 17 | 78 | 136 | 0 | — |
| ITEM-0029 | B - Core Products | Healthy | 918 | 0 | 90 | 184.4 | 152 | 605 | 710 | 0 | — |
| ITEM-0030 | C - Slow Moving | Healthy | 29 | 0 | 7 | 45.0 | 8 | 14 | 33 | 0 | — |
| ITEM-0031 | B - Core Products | Excess | 1010 | 0 | 14 | 221.7 | 27 | 96 | 191 | 0 | — |
| ITEM-0032 | C - Slow Moving | Healthy | 131 | 265 | 60 | 30.2 | 69 | 334 | 464 | 0 | — |
| ITEM-0033 | B - Core Products | Healthy | 155 | 75 | 45 | 47.8 | 53 | 203 | 271 | 0 | — |
| ITEM-0034 | C - Slow Moving | Excess | 642 | 0 | 60 | 540.0 | 51 | 124 | 160 | 0 | — |
| ITEM-0035 | B - Core Products | Healthy | 264 | 0 | 14 | 23.5 | 65 | 234 | 469 | 0 | — |
| ITEM-0036 | B - Core Products | Healthy | 216 | 0 | 7 | 32.2 | 108 | 162 | 303 | 0 | — |
| ITEM-0037 | B - Core Products | Healthy | 33 | 90 | 14 | 8.9 | 22 | 78 | 156 | 0 | — |
| ITEM-0038 | B - Core Products | Healthy | 103 | 364 | 30 | 11.9 | 92 | 360 | 541 | 0 | — |
| ITEM-0039 | B - Core Products | Healthy | 270 | 635 | 30 | 18.1 | 158 | 622 | 936 | 0 | — |
| ITEM-0040 | A - Top Movers | Excess | 4101 | 0 | 60 | 581.2 | 181 | 612 | 711 | 0 | — |
| ITEM-0041 | B - Core Products | Healthy | 565 | 0 | 14 | 46.1 | 232 | 416 | 674 | 0 | — |
| ITEM-0042 | B - Core Products | Healthy | 116 | 0 | 14 | 25.6 | 27 | 95 | 191 | 0 | — |
| ITEM-0043 | B - Core Products | Healthy | 295 | 1745 | 90 | 41.2 | 434 | 1087 | 1237 | 0 | — |
| ITEM-0044 | C - Slow Moving | Excess | 562 | 0 | 45 | 172.0 | 40 | 191 | 289 | 0 | — |
| ITEM-0045 | C - Slow Moving | Healthy | 306 | 235 | 90 | 97.3 | 127 | 414 | 508 | 0 | — |
| ITEM-0046 | C - Slow Moving | Healthy | 224 | 98 | 60 | 75.8 | 120 | 301 | 389 | 0 | — |
| ITEM-0047 | B - Core Products | Healthy | 35 | 1050 | 60 | 4.1 | 312 | 834 | 1013 | 0 | — |
| ITEM-0048 | Dead Inv | Dead inventory | 66 | 0 | 45 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0049 | B - Core Products | Excess | 488 | 0 | 14 | 150.4 | 87 | 136 | 204 | 0 | — |
| ITEM-0050 | C - Slow Moving | Healthy | 54 | 0 | 45 | 81.0 | 10 | 41 | 61 | 0 | — |
| ITEM-0051 | B - Core Products | Healthy | 344 | 465 | 60 | 51.8 | 264 | 670 | 809 | 0 | — |
| ITEM-0052 | B - Core Products | Healthy | 179 | 0 | 7 | 18.3 | 23 | 102 | 307 | 0 | — |
| ITEM-0053 | B - Core Products | Healthy | 91 | 0 | 7 | 12.6 | 20 | 78 | 230 | 0 | — |
| ITEM-0054 | A - Top Movers | Excess | 4041 | 0 | 60 | 510.8 | 202 | 685 | 796 | 0 | — |
| ITEM-0055 | A - Top Movers | Reorder | 56 | 100 | 14 | 7.6 | 56 | 167 | 271 | 115 | — |
| ITEM-0056 | A - Top Movers | Healthy | 267 | 2220 | 90 | 15.1 | 673 | 2285 | 2533 | 0 | — |
| ITEM-0057 | Dead Inv | Dead inventory | 64 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0058 | Dead Inv | Dead inventory | 43 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0059 | B - Core Products | Healthy | 851 | 305 | 30 | 75.8 | 410 | 758 | 994 | 0 | — |
| ITEM-0060 | B - Core Products | Healthy | 375 | 0 | 45 | 101.4 | 59 | 230 | 307 | 0 | — |
| ITEM-0061 | B - Core Products | Healthy | 97 | 110 | 14 | 19.0 | 29 | 106 | 213 | 0 | — |
| ITEM-0062 | C - Slow Moving | Healthy | 9 | 92 | 30 | 5.7 | 14 | 63 | 111 | 0 | — |
| ITEM-0063 | B - Core Products | Healthy | 357 | 0 | 14 | 59.6 | 35 | 125 | 251 | 0 | — |
| ITEM-0064 | B - Core Products | Healthy | 457 | 160 | 60 | 91.8 | 207 | 511 | 616 | 0 | — |
| ITEM-0065 | B - Core Products | Reorder | 260 | 790 | 60 | 20.1 | 265 | 1054 | 1325 | 275 | — |
| ITEM-0066 | B - Core Products | Healthy | 134 | 252 | 45 | 22.3 | 94 | 370 | 496 | 0 | — |
| ITEM-0067 | A - Top Movers | Healthy | 275 | 245 | 14 | 16.4 | 123 | 375 | 610 | 0 | — |
| ITEM-0068 | B - Core Products | Healthy | 192 | 0 | 30 | 47.0 | 45 | 172 | 258 | 0 | — |
| ITEM-0069 | C - Slow Moving | Healthy | 86 | 0 | 7 | 32.5 | 6 | 28 | 107 | 0 | — |
| ITEM-0070 | C - Slow Moving | Healthy | 289 | 0 | 45 | 127.5 | 69 | 174 | 242 | 0 | — |
| ITEM-0071 | C - Slow Moving | Healthy | 28 | 0 | 7 | 45.0 | 3 | 8 | 27 | 0 | — |
| ITEM-0072 | B - Core Products | Healthy | 676 | 510 | 60 | 57.1 | 244 | 967 | 1216 | 0 | — |
| ITEM-0073 | B - Core Products | Excess | 3307 | 0 | 90 | 815.4 | 125 | 495 | 580 | 0 | — |
| ITEM-0074 | C - Slow Moving | Stockout | 0 | 60 | 14 | 0.0 | 10 | 40 | 100 | 0 | 1 |
| ITEM-0075 | C - Slow Moving | Healthy | 37 | 28 | 45 | 39.2 | 13 | 57 | 85 | 0 | — |
| ITEM-0076 | C - Slow Moving | Healthy | 441 | 909 | 90 | 49.0 | 406 | 1225 | 1495 | 0 | — |
| ITEM-0077 | C - Slow Moving | Excess | 258 | 0 | 7 | 139.9 | 5 | 20 | 76 | 0 | — |
| ITEM-0078 | C - Slow Moving | Stockout | 0 | 525 | 90 | 0.0 | 128 | 381 | 465 | 0 | 1 |
| ITEM-0079 | B - Core Products | Healthy | 323 | 495 | 45 | 29.0 | 176 | 689 | 923 | 0 | — |
| ITEM-0080 | C - Slow Moving | Excess | 434 | 0 | 45 | 186.0 | 29 | 137 | 207 | 0 | — |
| ITEM-0081 | B - Core Products | Healthy | 498 | 464 | 90 | 72.9 | 211 | 833 | 977 | 0 | — |
| ITEM-0082 | B - Core Products | Healthy | 40 | 245 | 7 | 3.4 | 30 | 125 | 372 | 0 | — |
| ITEM-0083 | B - Core Products | Healthy | 526 | 0 | 14 | 52.2 | 59 | 211 | 422 | 0 | — |
| ITEM-0084 | B - Core Products | Healthy | 265 | 0 | 60 | 108.4 | 52 | 202 | 253 | 0 | — |
| ITEM-0085 | B - Core Products | Healthy | 635 | 0 | 14 | 48.5 | 257 | 454 | 729 | 0 | — |
| ITEM-0086 | C - Slow Moving | Lead-time risk | 7 | 30 | 14 | 6.9 | 6 | 22 | 52 | 0 | 7 |
| ITEM-0087 | Dead Inv | Dead inventory | 56 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0088 | C - Slow Moving | Healthy | 214 | 137 | 45 | 46.7 | 57 | 268 | 405 | 0 | — |
| ITEM-0089 | B - Core Products | Healthy | 899 | 0 | 14 | 52.0 | 349 | 609 | 972 | 0 | — |
| ITEM-0090 | Dead Inv | Dead inventory | 90 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0091 | C - Slow Moving | Lead-time risk | 27 | 45 | 30 | 18.4 | 13 | 59 | 103 | 0 | 19 |
| ITEM-0092 | B - Core Products | Healthy | 692 | 853 | 90 | 57.0 | 370 | 1476 | 1731 | 0 | — |
| ITEM-0093 | B - Core Products | Healthy | 679 | 0 | 7 | 38.3 | 263 | 405 | 778 | 0 | — |
| ITEM-0094 | B - Core Products | Healthy | 65 | 0 | 7 | 14.2 | 12 | 49 | 146 | 0 | — |
| ITEM-0095 | A - Top Movers | Excess | 6236 | 0 | 90 | 355.9 | 663 | 2258 | 2503 | 0 | — |
| ITEM-0096 | A - Top Movers | Excess | 3163 | 0 | 60 | 224.9 | 361 | 1220 | 1416 | 0 | — |
| ITEM-0097 | B - Core Products | Healthy | 202 | 0 | 7 | 51.9 | 72 | 104 | 185 | 0 | — |
| ITEM-0098 | Dead Inv | Dead inventory | 96 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0099 | B - Core Products | Lead-time risk | 9 | 115 | 7 | 1.8 | 15 | 55 | 158 | 0 | 2 |
| ITEM-0100 | B - Core Products | Healthy | 22 | 65 | 14 | 7.4 | 17 | 62 | 124 | 0 | — |
| ITEM-0101 | A - Top Movers | Healthy | 1046 | 675 | 60 | 80.9 | 605 | 1394 | 1575 | 0 | — |
| ITEM-0102 | C - Slow Moving | Healthy | 125 | 0 | 45 | 66.6 | 24 | 111 | 167 | 0 | — |
| ITEM-0103 | Dead Inv | Dead inventory | 87 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0104 | B - Core Products | Healthy | 970 | 267 | 90 | 183.4 | 276 | 758 | 869 | 0 | — |
| ITEM-0105 | B - Core Products | Healthy | 313 | 160 | 45 | 44.4 | 114 | 439 | 587 | 0 | — |
| ITEM-0106 | A - Top Movers | Lead-time risk | 851 | 1265 | 90 | 50.4 | 646 | 2182 | 2419 | 303 | 126 |
| ITEM-0107 | B - Core Products | Lead-time risk | 320 | 757 | 60 | 29.4 | 223 | 887 | 1115 | 0 | 30 |
| ITEM-0108 | C - Slow Moving | Excess | 433 | 0 | 30 | 220.2 | 53 | 114 | 173 | 0 | — |
| ITEM-0109 | B - Core Products | Healthy | 880 | 185 | 90 | 102.9 | 261 | 1040 | 1220 | 0 | — |
| ITEM-0110 | C - Slow Moving | Healthy | 475 | 0 | 60 | 152.1 | 101 | 292 | 386 | 0 | — |
| ITEM-0111 | A - Top Movers | Healthy | 1094 | 890 | 90 | 74.6 | 559 | 1894 | 2099 | 0 | — |
| ITEM-0112 | A - Top Movers | Healthy | 357 | 1301 | 60 | 19.2 | 474 | 1610 | 1871 | 0 | — |
| ITEM-0113 | A - Top Movers | Healthy | 1145 | 475 | 45 | 92.6 | 625 | 1194 | 1367 | 0 | — |
| ITEM-0114 | C - Slow Moving | Healthy | 36 | 0 | 14 | 26.1 | 7 | 28 | 69 | 0 | — |
| ITEM-0115 | B - Core Products | Healthy | 418 | 0 | 14 | 62.2 | 174 | 275 | 416 | 0 | — |
| ITEM-0116 | C - Slow Moving | Healthy | 65 | 50 | 45 | 41.8 | 19 | 91 | 138 | 0 | — |
| ITEM-0117 | Dead Inv | Dead inventory | 61 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0118 | B - Core Products | Reorder | 576 | 124 | 90 | 98.7 | 179 | 710 | 833 | 133 | — |
| ITEM-0119 | B - Core Products | Healthy | 117 | 255 | 30 | 19.5 | 65 | 251 | 377 | 0 | — |
| ITEM-0120 | C - Slow Moving | Healthy | 36 | 58 | 30 | 19.4 | 16 | 74 | 130 | 0 | — |
| ITEM-0121 | B - Core Products | Healthy | 259 | 0 | 7 | 22.2 | 30 | 124 | 368 | 0 | — |
| ITEM-0122 | B - Core Products | Lead-time risk | 110 | 1013 | 45 | 10.1 | 390 | 893 | 1123 | 0 | 11 |
| ITEM-0123 | B - Core Products | Healthy | 63 | 222 | 14 | 13.9 | 121 | 189 | 285 | 0 | — |
| ITEM-0124 | B - Core Products | Healthy | 177 | 209 | 14 | 18.5 | 57 | 201 | 401 | 0 | — |
| ITEM-0125 | B - Core Products | Healthy | 117 | 0 | 7 | 18.7 | 17 | 68 | 199 | 0 | — |
| ITEM-0126 | Dead Inv | Dead inventory | 13 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0127 | A - Top Movers | Healthy | 748 | 0 | 30 | 125.4 | 305 | 490 | 574 | 0 | — |
| ITEM-0128 | B - Core Products | Healthy | 295 | 374 | 45 | 33.8 | 138 | 540 | 723 | 0 | — |
| ITEM-0129 | Dead Inv | Dead inventory | 9 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0130 | B - Core Products | Healthy | 1621 | 623 | 90 | 191.5 | 542 | 1313 | 1491 | 0 | — |
| ITEM-0131 | B - Core Products | Healthy | 338 | 0 | 14 | 57.2 | 34 | 123 | 247 | 0 | — |
| ITEM-0132 | Dead Inv | Dead inventory | 42 | 0 | 7 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0133 | C - Slow Moving | Healthy | 152 | 255 | 60 | 38.6 | 64 | 304 | 422 | 0 | — |
| ITEM-0134 | C - Slow Moving | Stockout | 0 | 175 | 90 | 0.0 | 30 | 139 | 174 | 0 | 1 |
| ITEM-0135 | A - Top Movers | Excess | 3247 | 0 | 60 | 238.4 | 348 | 1179 | 1370 | 0 | — |
| ITEM-0136 | C - Slow Moving | Healthy | 51 | 43 | 45 | 51.6 | 27 | 73 | 103 | 0 | — |
| ITEM-0137 | Dead Inv | Dead inventory | 15 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0138 | A - Top Movers | Lead-time risk | 64 | 135 | 14 | 8.3 | 58 | 175 | 283 | 0 | 9 |
| ITEM-0139 | A - Top Movers | Healthy | 335 | 449 | 30 | 22.3 | 199 | 666 | 876 | 0 | — |
| ITEM-0140 | A - Top Movers | Healthy | 692 | 1087 | 60 | 37.7 | 468 | 1588 | 1844 | 0 | — |
| ITEM-0141 | B - Core Products | Excess | 1787 | 0 | 45 | 181.9 | 154 | 606 | 813 | 0 | — |
| ITEM-0142 | B - Core Products | Healthy | 1259 | 315 | 60 | 109.6 | 569 | 1270 | 1512 | 0 | — |
| ITEM-0143 | B - Core Products | Healthy | 428 | 229 | 45 | 40.9 | 165 | 646 | 866 | 0 | — |
| ITEM-0144 | B - Core Products | Healthy | 308 | 0 | 7 | 25.6 | 33 | 130 | 382 | 0 | — |
| ITEM-0145 | B - Core Products | Excess | 736 | 0 | 60 | 158.5 | 96 | 380 | 477 | 0 | — |
| ITEM-0146 | Dead Inv | Dead inventory | 23 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0147 | B - Core Products | Healthy | 20 | 636 | 90 | 6.9 | 89 | 352 | 413 | 0 | — |
| ITEM-0148 | B - Core Products | Healthy | 921 | 0 | 14 | 69.8 | 283 | 481 | 759 | 0 | — |
| ITEM-0149 | B - Core Products | Healthy | 655 | 0 | 14 | 58.4 | 232 | 401 | 636 | 0 | — |
| ITEM-0150 | B - Core Products | Healthy | 474 | 0 | 60 | 124.0 | 81 | 315 | 395 | 0 | — |
| ITEM-0151 | Dead Inv | Dead inventory | 51 | 0 | 30 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0152 | Dead Inv | Dead inventory | 80 | 0 | 60 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0153 | B - Core Products | Healthy | 951 | 0 | 90 | 225.8 | 304 | 688 | 776 | 0 | — |
| ITEM-0154 | C - Slow Moving | Healthy | 158 | 0 | 60 | 118.5 | 23 | 105 | 145 | 0 | — |
| ITEM-0155 | B - Core Products | Healthy | 257 | 0 | 14 | 33.8 | 43 | 157 | 317 | 0 | — |
| ITEM-0156 | Dead Inv | Dead inventory | 37 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0157 | A - Top Movers | Healthy | 324 | 514 | 30 | 17.8 | 240 | 804 | 1059 | 0 | — |
| ITEM-0158 | Dead Inv | Dead inventory | 25 | 0 | 14 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0159 | Dead Inv | Dead inventory | 58 | 0 | 90 | N/A | 0 | 0 | 0 | 0 | — |
| ITEM-0160 | A - Top Movers | Healthy | 475 | 371 | 7 | 22.3 | 315 | 486 | 784 | 0 | — |
