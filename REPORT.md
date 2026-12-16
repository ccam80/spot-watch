# Spot placement score log

Generated 2026-12-16 05:52 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 681 | 49% | 5.2 | 1 (12-16 05:52Z) |
| ap-northeast-1 | 681 | 21% | 3.0 | 1 (12-16 05:52Z) |
| ap-northeast-2 | 681 | 69% | 6.9 | 1 (12-16 05:52Z) |
| ap-south-1 | 681 | 6% | 1.8 | 1 (12-16 05:52Z) |
| ap-southeast-2 | 681 | 5% | 1.3 | 1 (12-16 05:52Z) |
| ap-southeast-3 | 681 | 27% | 3.2 | 1 (12-16 05:52Z) |
| us-east-1 | 681 | 13% | 2.8 | 1 (12-16 05:52Z) |
| us-east-2 | 681 | 30% | 3.6 | 2 (12-16 05:52Z) |
| us-west-2 | 681 | 14% | 2.5 | 4 (12-16 05:52Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111999999999999991129211919999129991911131999911
ap-northeast-1   111111111993399912211432111127151212211112211221
ap-northeast-2   111991691199999999199913999999999991911999999961
ap-south-1       111111111111122111111111111111111121311111111111
ap-southeast-2   111111111111465131111111111111111111111111111111
ap-southeast-3   111111889999868999961181141838991511511111111111
us-east-1        433233334243233311111122322321122332231111231111
us-east-2        999991492232223222211222948999999911212222199622
us-west-2        111111144221112123312121211125913233333123299234
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 201 | 4% | 1.4 | 1 (12-12 17:58Z) |
| ap-east-1 ape1-az2 | 475 | 69% | 6.8 | 9 (12-14 13:53Z) |
| ap-northeast-1 apne1-az1 | 186 | 12% | 2.1 | 1 (12-16 05:52Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 530 | 66% | 6.7 | 9 (12-13 23:42Z) |
| ap-northeast-2 apne2-az3 | 601 | 69% | 6.9 | 1 (12-16 05:52Z) |
| ap-northeast-2 apne2-az4 | 636 | 72% | 7.2 | 6 (12-15 11:21Z) |
| ap-south-1 aps1-az1 | 227 | 9% | 1.8 | 1 (12-16 05:52Z) |
| ap-south-1 aps1-az3 | 192 | 14% | 2.6 | 1 (12-10 16:44Z) |
| ap-southeast-2 apse2-az1 | 170 | 15% | 2.1 | 1 (12-16 05:52Z) |
| ap-southeast-2 apse2-az2 | 98 | 0% | 1.0 | 1 (12-15 11:21Z) |
| ap-southeast-3 apse3-az1 | 119 | 0% | 1.0 | 1 (12-14 13:53Z) |
| ap-southeast-3 apse3-az3 | 408 | 42% | 4.5 | 1 (12-16 05:52Z) |
| us-east-1 use1-az1 | 144 | 0% | 1.0 | 1 (12-11 08:28Z) |
| us-east-1 use1-az2 | 173 | 2% | 1.3 | 1 (12-13 23:42Z) |
| us-east-1 use1-az4 | 257 | 15% | 2.5 | 1 (12-16 05:52Z) |
| us-east-1 use1-az5 | 203 | 23% | 2.9 | 1 (12-16 05:52Z) |
| us-east-1 use1-az6 | 189 | 16% | 2.5 | 1 (12-15 11:21Z) |
| us-east-2 use2-az1 | 297 | 42% | 4.5 | 1 (12-15 11:21Z) |
| us-east-2 use2-az2 | 335 | 51% | 5.3 | 1 (12-15 11:21Z) |
| us-east-2 use2-az3 | 357 | 49% | 5.2 | 1 (12-16 05:52Z) |
| us-west-2 usw2-az1 | 239 | 32% | 3.8 | 2 (12-16 05:52Z) |
| us-west-2 usw2-az2 | 167 | 16% | 2.4 | 1 (12-16 05:52Z) |
| us-west-2 usw2-az3 | 285 | 22% | 3.0 | 9 (12-13 23:42Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 681 | 78% | 7.7 | 9 (12-16 05:52Z) |
| ap-northeast-1 | 681 | 74% | 7.2 | 1 (12-16 05:52Z) |
| ap-northeast-2 | 681 | 100% | 9.0 | 6 (12-16 05:52Z) |
| ap-south-1 | 681 | 55% | 5.6 | 1 (12-16 05:52Z) |
| ap-southeast-2 | 681 | 37% | 4.3 | 1 (12-16 05:52Z) |
| ap-southeast-3 | 681 | 27% | 3.2 | 1 (12-16 05:52Z) |
| us-east-1 | 681 | 78% | 6.9 | 5 (12-16 05:52Z) |
| us-east-2 | 681 | 71% | 6.9 | 9 (12-16 05:52Z) |
| us-west-2 | 681 | 59% | 6.1 | 9 (12-16 05:52Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222225999999999999932999199999991919993939999991
ap-northeast-2   999999999999999999999999999999999999999999999996
ap-south-1       111111111111199111111111141111119121411111119111
ap-southeast-2   111199999999999999911999199999991919191919921911
ap-southeast-3   111111889999868999961181141837991511511111111111
us-east-1        999999999999999988999688968999999996496487999965
us-east-2        999999999999999988887888999999999999999599999999
us-west-2        999394988984946556655454868599999849976999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 458 | 88% | 8.3 | 9 (12-16 05:52Z) |
| ap-east-1 ape1-az2 | 399 | 90% | 8.4 | 9 (12-16 05:52Z) |
| ap-east-1 ape1-az3 | 433 | 90% | 8.4 | 9 (12-16 05:52Z) |
| ap-northeast-1 apne1-az1 | 271 | 96% | 8.7 | 9 (12-13 23:42Z) |
| ap-northeast-1 apne1-az2 | 266 | 90% | 8.4 | 9 (12-15 11:21Z) |
| ap-northeast-1 apne1-az4 | 347 | 99% | 8.9 | 9 (12-14 13:53Z) |
| ap-northeast-2 apne2-az1 | 521 | 100% | 9.0 | 9 (12-15 11:21Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 540 | 100% | 9.0 | 9 (12-14 13:53Z) |
| ap-northeast-2 apne2-az4 | 429 | 89% | 8.3 | 9 (12-15 11:21Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 138 | 93% | 8.5 | 9 (12-14 13:53Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 122 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 163 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-1 use1-az4 | 193 | 91% | 8.4 | 9 (12-13 07:29Z) |
| us-east-1 use1-az5 | 140 | 99% | 8.9 | 9 (12-13 07:29Z) |
| us-east-1 use1-az6 | 185 | 94% | 8.6 | 2 (12-10 01:27Z) |
| us-east-2 use2-az1 | 250 | 99% | 8.9 | 9 (12-16 05:52Z) |
| us-east-2 use2-az2 | 270 | 99% | 8.9 | 9 (12-16 05:52Z) |
| us-east-2 use2-az3 | 295 | 97% | 8.8 | 9 (12-16 05:52Z) |
| us-west-2 usw2-az1 | 159 | 98% | 8.9 | 9 (12-16 05:52Z) |
| us-west-2 usw2-az2 | 132 | 92% | 8.5 | 9 (12-16 05:52Z) |
| us-west-2 usw2-az3 | 199 | 91% | 8.4 | 9 (12-16 05:52Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.720100 | 2026-12-16T05:52:19Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-16T05:52:19Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.731900 | 2026-12-16T05:52:19Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-16T05:52:19Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.606000 | 2026-12-16T05:52:19Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-16T05:52:19Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.623700 | 2026-12-16T05:52:19Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-16T05:52:19Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.611800 | 2026-12-16T05:52:19Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-16T05:52:19Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.722500 | 2026-12-16T05:52:19Z |
| ap-south-1 | ap-south-1a | Windows | 0.319200 | 2026-12-16T05:52:19Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.798300 | 2026-12-16T05:52:19Z |
| ap-south-1 | ap-south-1b | Windows | 0.355600 | 2026-12-16T05:52:19Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.642400 | 2026-12-16T05:52:19Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.417700 | 2026-12-16T05:52:19Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.643700 | 2026-12-16T05:52:19Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.417300 | 2026-12-16T05:52:19Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.721900 | 2026-12-16T05:52:19Z |
| us-east-1 | us-east-1a | Windows | 0.308100 | 2026-12-16T05:52:19Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.956000 | 2026-12-16T05:52:19Z |
| us-east-1 | us-east-1b | Windows | 0.338800 | 2026-12-16T05:52:19Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.888800 | 2026-12-16T05:52:19Z |
| us-east-1 | us-east-1c | Windows | 0.304000 | 2026-12-16T05:52:19Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.775400 | 2026-12-16T05:52:19Z |
| us-east-1 | us-east-1d | Windows | 0.289500 | 2026-12-16T05:52:19Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.956500 | 2026-12-16T05:52:19Z |
| us-east-1 | us-east-1f | Windows | 0.290200 | 2026-12-16T05:52:19Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.631000 | 2026-12-16T05:52:19Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-16T05:52:19Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.546400 | 2026-12-16T05:52:19Z |
| us-east-2 | us-east-2b | Windows | 0.637300 | 2026-12-16T05:52:19Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.539000 | 2026-12-16T05:52:19Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-16T05:52:19Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.609200 | 2026-12-16T05:52:19Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-16T05:52:19Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.773600 | 2026-12-16T05:52:19Z |
| us-west-2 | us-west-2b | Windows | 0.306000 | 2026-12-16T05:52:19Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.516400 | 2026-12-16T05:52:19Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-16T05:52:19Z |
