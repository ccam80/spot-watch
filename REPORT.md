# Spot placement score log

Generated 2026-11-28 22:12 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 603 | 46% | 5.0 | 9 (11-28 22:12Z) |
| ap-northeast-1 | 603 | 19% | 2.9 | 9 (11-28 22:12Z) |
| ap-northeast-2 | 603 | 68% | 6.9 | 9 (11-28 22:12Z) |
| ap-south-1 | 603 | 3% | 1.7 | 9 (11-28 22:12Z) |
| ap-southeast-2 | 603 | 1% | 1.1 | 8 (11-28 22:12Z) |
| ap-southeast-3 | 603 | 23% | 3.0 | 8 (11-28 22:12Z) |
| us-east-1 | 603 | 13% | 2.8 | 2 (11-28 22:12Z) |
| us-east-2 | 603 | 28% | 3.5 | 2 (11-28 22:12Z) |
| us-west-2 | 603 | 11% | 2.3 | 9 (11-28 22:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111111111111191111111119119111111999999999999
ap-northeast-1   999912921111119121116199911111221212339999919999
ap-northeast-2   999111111999991191199989999991111511921119999999
ap-south-1       119112112211112122211111111111111111111121119989
ap-southeast-2   111111111111111111111112111111111111255911324758
ap-southeast-3   111111111111111111111111111111311113866878326888
us-east-1        675446545544453543433433333344433342334524444432
us-east-2        111111111111911111111111111111111111422722222222
us-west-2        152131911212112321133339799799991129999999111399
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 7 | 4 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 8 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 1 | 1 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 4 | 5 | 6 | 4 | 5 | 6 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 2 | 3 | 2 | 2 | 4 | 2 | 3 | 2 | 3 | 2 | 3 | 3 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 187 | 5% | 1.5 | 1 (11-28 18:15Z) |
| ap-east-1 ape1-az2 | 419 | 66% | 6.6 | 9 (11-28 22:12Z) |
| ap-northeast-1 apne1-az1 | 156 | 10% | 2.0 | 3 (11-28 20:13Z) |
| ap-northeast-1 apne1-az4 | 288 | 31% | 3.8 | 9 (11-28 22:12Z) |
| ap-northeast-2 apne2-az1 | 487 | 64% | 6.6 | 9 (11-28 16:14Z) |
| ap-northeast-2 apne2-az3 | 540 | 68% | 6.9 | 9 (11-28 22:12Z) |
| ap-northeast-2 apne2-az4 | 568 | 70% | 7.1 | 9 (11-28 22:12Z) |
| ap-south-1 aps1-az1 | 188 | 4% | 1.5 | 6 (11-28 22:12Z) |
| ap-south-1 aps1-az3 | 174 | 9% | 2.3 | 5 (11-28 22:12Z) |
| ap-southeast-2 apse2-az1 | 136 | 6% | 1.5 | 8 (11-28 22:12Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 112 | 0% | 1.0 | 1 (11-28 18:15Z) |
| ap-southeast-3 apse3-az3 | 356 | 37% | 4.2 | 8 (11-28 22:12Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 158 | 3% | 1.3 | 1 (11-28 13:12Z) |
| us-east-1 use1-az4 | 220 | 17% | 2.7 | 2 (11-28 21:12Z) |
| us-east-1 use1-az5 | 192 | 22% | 2.9 | 1 (11-28 07:14Z) |
| us-east-1 use1-az6 | 163 | 19% | 2.7 | 1 (11-28 22:12Z) |
| us-east-2 use2-az1 | 253 | 41% | 4.5 | 1 (11-28 15:12Z) |
| us-east-2 use2-az2 | 299 | 49% | 5.1 | 1 (11-28 18:15Z) |
| us-east-2 use2-az3 | 319 | 47% | 5.0 | 2 (11-28 14:12Z) |
| us-west-2 usw2-az1 | 201 | 26% | 3.4 | 9 (11-28 22:12Z) |
| us-west-2 usw2-az2 | 148 | 16% | 2.4 | 6 (11-28 15:12Z) |
| us-west-2 usw2-az3 | 239 | 19% | 2.8 | 1 (11-28 17:11Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 603 | 75% | 7.5 | 9 (11-28 22:12Z) |
| ap-northeast-1 | 603 | 74% | 7.1 | 9 (11-28 22:12Z) |
| ap-northeast-2 | 603 | 100% | 9.0 | 9 (11-28 22:12Z) |
| ap-south-1 | 603 | 57% | 5.9 | 9 (11-28 22:12Z) |
| ap-southeast-2 | 603 | 32% | 4.0 | 9 (11-28 22:12Z) |
| ap-southeast-3 | 603 | 23% | 3.0 | 8 (11-28 22:12Z) |
| us-east-1 | 603 | 75% | 6.7 | 9 (11-28 22:12Z) |
| us-east-2 | 603 | 67% | 6.6 | 5 (11-28 22:12Z) |
| us-west-2 | 603 | 55% | 5.8 | 9 (11-28 22:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999929199199299999999999999999999999999999
ap-northeast-2   999999999999999999299999999999999999999999999999
ap-south-1       119112112214115129299999999991968111111241399999
ap-southeast-2   999919991919191199199999999999999999999999999999
ap-southeast-3   111111111111111111111111111111311113866878326888
us-east-1        999989999878887889877887878999999999999999999999
us-east-2        291119949399933992922122211129999999999999999555
us-west-2        499569999596994999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 6 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 4 | 4 | 5 | 5 | 5 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 4 | 3 | 3 | 3 | 3 | 3 | 5 | 4 | 5 | 5 | 5 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 3 | 3 | 3 | 2 | 2 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 5 | 5 | 5 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 6 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 5 | 6 | 7 | 5 | 5 | 5 | 5 |
| us-west-2 | 6 | 5 | 4 | 5 | 6 | 6 | 8 | 6 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 5 | 5 | 6 | 6 | 5 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 395 | 86% | 8.2 | 9 (11-28 22:12Z) |
| ap-east-1 ape1-az2 | 350 | 88% | 8.3 | 9 (11-28 21:12Z) |
| ap-east-1 ape1-az3 | 386 | 89% | 8.3 | 9 (11-28 18:15Z) |
| ap-northeast-1 apne1-az1 | 243 | 95% | 8.7 | 9 (11-28 22:12Z) |
| ap-northeast-1 apne1-az2 | 226 | 88% | 8.3 | 9 (11-28 18:15Z) |
| ap-northeast-1 apne1-az4 | 315 | 99% | 8.9 | 9 (11-28 22:12Z) |
| ap-northeast-2 apne2-az1 | 476 | 100% | 9.0 | 9 (11-28 19:11Z) |
| ap-northeast-2 apne2-az2 | 131 | 88% | 8.2 | 9 (11-28 02:18Z) |
| ap-northeast-2 apne2-az3 | 500 | 100% | 9.0 | 9 (11-28 19:11Z) |
| ap-northeast-2 apne2-az4 | 391 | 88% | 8.3 | 9 (11-28 22:12Z) |
| ap-south-1 aps1-az1 | 189 | 88% | 8.3 | 9 (11-28 19:11Z) |
| ap-south-1 aps1-az2 | 193 | 81% | 7.8 | 9 (11-28 22:12Z) |
| ap-south-1 aps1-az3 | 212 | 90% | 8.4 | 9 (11-28 05:14Z) |
| ap-southeast-2 apse2-az1 | 94 | 89% | 8.3 | 9 (11-28 21:12Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 112 | 88% | 8.2 | 9 (11-28 22:12Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 74 | 39% | 5.2 | 9 (10-31 22:12Z) |
| us-east-1 use1-az1 | 38 | 61% | 6.1 | 9 (11-28 22:12Z) |
| us-east-1 use1-az2 | 138 | 99% | 9.0 | 9 (11-28 21:12Z) |
| us-east-1 use1-az4 | 170 | 90% | 8.3 | 9 (11-28 22:12Z) |
| us-east-1 use1-az5 | 119 | 98% | 8.9 | 9 (11-28 15:12Z) |
| us-east-1 use1-az6 | 159 | 94% | 8.5 | 9 (11-28 21:12Z) |
| us-east-2 use2-az1 | 216 | 99% | 8.9 | 9 (11-28 14:12Z) |
| us-east-2 use2-az2 | 229 | 99% | 8.9 | 9 (11-28 15:12Z) |
| us-east-2 use2-az3 | 261 | 97% | 8.8 | 9 (11-28 19:11Z) |
| us-west-2 usw2-az1 | 120 | 98% | 8.9 | 9 (11-28 21:12Z) |
| us-west-2 usw2-az2 | 118 | 92% | 8.5 | 9 (11-28 22:12Z) |
| us-west-2 usw2-az3 | 170 | 89% | 8.3 | 9 (11-28 22:12Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.712000 | 2026-11-28T22:12:36Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-28T22:12:36Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.731800 | 2026-11-28T22:12:36Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-28T22:12:36Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.620700 | 2026-11-28T22:12:36Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-28T22:12:36Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.628800 | 2026-11-28T22:12:36Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-28T22:12:36Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.621200 | 2026-11-28T22:12:36Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-28T22:12:36Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.715500 | 2026-11-28T22:12:36Z |
| ap-south-1 | ap-south-1a | Windows | 0.384000 | 2026-11-28T22:12:36Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.675000 | 2026-11-28T22:12:36Z |
| ap-south-1 | ap-south-1b | Windows | 0.394400 | 2026-11-28T22:12:36Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.707000 | 2026-11-28T22:12:36Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.498100 | 2026-11-28T22:12:36Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.584000 | 2026-11-28T22:12:36Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.516700 | 2026-11-28T22:12:36Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.782200 | 2026-11-28T22:12:36Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-11-28T22:12:36Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.923100 | 2026-11-28T22:12:36Z |
| us-east-1 | us-east-1b | Windows | 0.350900 | 2026-11-28T22:12:36Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.893900 | 2026-11-28T22:12:36Z |
| us-east-1 | us-east-1c | Windows | 0.287400 | 2026-11-28T22:12:36Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.883400 | 2026-11-28T22:12:36Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-28T22:12:36Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.881200 | 2026-11-28T22:12:36Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-28T22:12:36Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.548800 | 2026-11-28T22:12:36Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-28T22:12:36Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.562100 | 2026-11-28T22:12:36Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-28T22:12:36Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.550900 | 2026-11-28T22:12:36Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-28T22:12:36Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.653500 | 2026-11-28T22:12:36Z |
| us-west-2 | us-west-2a | Windows | 0.289600 | 2026-11-28T22:12:36Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.905700 | 2026-11-28T22:12:36Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-28T22:12:36Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.551000 | 2026-11-28T22:12:36Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-28T22:12:36Z |
