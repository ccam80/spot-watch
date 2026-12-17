# Spot placement score log

Generated 2026-12-17 05:40 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 684 | 49% | 5.1 | 1 (12-17 05:40Z) |
| ap-northeast-1 | 684 | 21% | 3.0 | 1 (12-17 05:40Z) |
| ap-northeast-2 | 684 | 69% | 7.0 | 9 (12-17 05:40Z) |
| ap-south-1 | 684 | 6% | 1.8 | 1 (12-17 05:40Z) |
| ap-southeast-2 | 684 | 5% | 1.3 | 1 (12-17 05:40Z) |
| ap-southeast-3 | 684 | 26% | 3.2 | 1 (12-17 05:40Z) |
| us-east-1 | 684 | 13% | 2.8 | 2 (12-17 05:40Z) |
| us-east-2 | 684 | 30% | 3.6 | 6 (12-17 05:40Z) |
| us-west-2 | 684 | 14% | 2.5 | 3 (12-17 05:40Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999991129211919999129991911131999911111
ap-northeast-1   111111993399912211432111127151212211112211221221
ap-northeast-2   991691199999999199913999999999991911999999961999
ap-south-1       111111111122111111111111111111121311111111111111
ap-southeast-2   111111111465131111111111111111111111111111111111
ap-southeast-3   111889999868999961181141838991511511111111111111
us-east-1        233334243233311111122322321122332231111231111112
us-east-2        991492232223222211222948999999911212222199622226
us-west-2        111144221112123312121211125913233333123299234243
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
| ap-east-1 ape1-az1 | 202 | 4% | 1.4 | 1 (12-17 05:40Z) |
| ap-east-1 ape1-az2 | 477 | 69% | 6.8 | 1 (12-16 23:25Z) |
| ap-northeast-1 apne1-az1 | 188 | 12% | 2.1 | 1 (12-16 23:25Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 533 | 65% | 6.7 | 2 (12-17 05:40Z) |
| ap-northeast-2 apne2-az3 | 602 | 68% | 6.9 | 1 (12-16 23:25Z) |
| ap-northeast-2 apne2-az4 | 639 | 72% | 7.2 | 9 (12-17 05:40Z) |
| ap-south-1 aps1-az1 | 228 | 9% | 1.8 | 1 (12-17 05:40Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 171 | 15% | 2.1 | 1 (12-16 23:25Z) |
| ap-southeast-2 apse2-az2 | 99 | 0% | 1.0 | 1 (12-16 17:02Z) |
| ap-southeast-3 apse3-az1 | 119 | 0% | 1.0 | 1 (12-14 13:53Z) |
| ap-southeast-3 apse3-az3 | 409 | 42% | 4.5 | 1 (12-16 23:25Z) |
| us-east-1 use1-az1 | 145 | 0% | 1.0 | 1 (12-16 17:02Z) |
| us-east-1 use1-az2 | 174 | 2% | 1.3 | 1 (12-17 05:40Z) |
| us-east-1 use1-az4 | 258 | 15% | 2.5 | 1 (12-16 17:02Z) |
| us-east-1 use1-az5 | 204 | 23% | 2.9 | 1 (12-16 23:25Z) |
| us-east-1 use1-az6 | 190 | 16% | 2.4 | 1 (12-17 05:40Z) |
| us-east-2 use2-az1 | 298 | 42% | 4.5 | 1 (12-16 17:02Z) |
| us-east-2 use2-az2 | 336 | 51% | 5.3 | 1 (12-17 05:40Z) |
| us-east-2 use2-az3 | 359 | 49% | 5.2 | 2 (12-17 05:40Z) |
| us-west-2 usw2-az1 | 240 | 32% | 3.8 | 1 (12-17 05:40Z) |
| us-west-2 usw2-az2 | 168 | 15% | 2.4 | 1 (12-16 23:25Z) |
| us-west-2 usw2-az3 | 287 | 22% | 3.0 | 1 (12-17 05:40Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 684 | 78% | 7.7 | 9 (12-17 05:40Z) |
| ap-northeast-1 | 684 | 74% | 7.2 | 1 (12-17 05:40Z) |
| ap-northeast-2 | 684 | 100% | 9.0 | 9 (12-17 05:40Z) |
| ap-south-1 | 684 | 54% | 5.6 | 1 (12-17 05:40Z) |
| ap-southeast-2 | 684 | 37% | 4.3 | 1 (12-17 05:40Z) |
| ap-southeast-3 | 684 | 26% | 3.2 | 1 (12-17 05:40Z) |
| us-east-1 | 684 | 78% | 6.9 | 8 (12-17 05:40Z) |
| us-east-2 | 684 | 71% | 6.9 | 9 (12-17 05:40Z) |
| us-west-2 | 684 | 59% | 6.1 | 9 (12-17 05:40Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   225999999999999932999199999991919993939999991991
ap-northeast-2   999999999999999999999999999999999999999999996999
ap-south-1       111111111199111111111141111119121411111119111111
ap-southeast-2   199999999999999911999199999991919191919921911111
ap-southeast-3   111889999868999961181141837991511511111111111111
us-east-1        999999999999988999688968999999996496487999965898
us-east-2        999999999999988887888999999999999999599999999859
us-west-2        394988984946556655454868599999849976999999999979
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 461 | 88% | 8.3 | 9 (12-17 05:40Z) |
| ap-east-1 ape1-az2 | 402 | 90% | 8.4 | 9 (12-17 05:40Z) |
| ap-east-1 ape1-az3 | 435 | 90% | 8.4 | 9 (12-17 05:40Z) |
| ap-northeast-1 apne1-az1 | 272 | 96% | 8.7 | 9 (12-16 17:02Z) |
| ap-northeast-1 apne1-az2 | 268 | 90% | 8.4 | 9 (12-16 23:25Z) |
| ap-northeast-1 apne1-az4 | 348 | 99% | 8.9 | 9 (12-16 17:02Z) |
| ap-northeast-2 apne2-az1 | 524 | 100% | 9.0 | 4 (12-17 05:40Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 542 | 100% | 9.0 | 5 (12-16 23:25Z) |
| ap-northeast-2 apne2-az4 | 432 | 89% | 8.3 | 9 (12-17 05:40Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 138 | 93% | 8.5 | 9 (12-14 13:53Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 122 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 164 | 99% | 8.9 | 6 (12-16 23:25Z) |
| us-east-1 use1-az4 | 193 | 91% | 8.4 | 9 (12-13 07:29Z) |
| us-east-1 use1-az5 | 140 | 99% | 8.9 | 9 (12-13 07:29Z) |
| us-east-1 use1-az6 | 185 | 94% | 8.6 | 2 (12-10 01:27Z) |
| us-east-2 use2-az1 | 252 | 98% | 8.9 | 9 (12-17 05:40Z) |
| us-east-2 use2-az2 | 271 | 99% | 8.9 | 9 (12-17 05:40Z) |
| us-east-2 use2-az3 | 297 | 97% | 8.8 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az1 | 161 | 98% | 8.9 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az2 | 132 | 92% | 8.5 | 9 (12-16 05:52Z) |
| us-west-2 usw2-az3 | 201 | 91% | 8.4 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.722800 | 2026-12-17T05:40:06Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-17T05:40:06Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.729500 | 2026-12-17T05:40:06Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-17T05:40:06Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.607200 | 2026-12-17T05:40:06Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-17T05:40:06Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.620400 | 2026-12-17T05:40:06Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-17T05:40:06Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.609400 | 2026-12-17T05:40:06Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-17T05:40:06Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.681600 | 2026-12-17T05:40:06Z |
| ap-south-1 | ap-south-1a | Windows | 0.326300 | 2026-12-17T05:40:06Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.830000 | 2026-12-17T05:40:06Z |
| ap-south-1 | ap-south-1b | Windows | 0.367100 | 2026-12-17T05:40:06Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.641600 | 2026-12-17T05:40:06Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.423400 | 2026-12-17T05:40:06Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.656700 | 2026-12-17T05:40:06Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.415500 | 2026-12-17T05:40:06Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.693500 | 2026-12-17T05:40:06Z |
| us-east-1 | us-east-1a | Windows | 0.302600 | 2026-12-17T05:40:06Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.953700 | 2026-12-17T05:40:06Z |
| us-east-1 | us-east-1b | Windows | 0.334000 | 2026-12-17T05:40:06Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.846900 | 2026-12-17T05:40:06Z |
| us-east-1 | us-east-1c | Windows | 0.298500 | 2026-12-17T05:40:06Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.764900 | 2026-12-17T05:40:06Z |
| us-east-1 | us-east-1d | Windows | 0.290700 | 2026-12-17T05:40:06Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.918400 | 2026-12-17T05:40:06Z |
| us-east-1 | us-east-1f | Windows | 0.291700 | 2026-12-17T05:40:06Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.652400 | 2026-12-17T05:40:06Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-17T05:40:06Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.548900 | 2026-12-17T05:40:06Z |
| us-east-2 | us-east-2b | Windows | 0.637300 | 2026-12-17T05:40:06Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.541600 | 2026-12-17T05:40:06Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-17T05:40:06Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.593700 | 2026-12-17T05:40:06Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-17T05:40:06Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.760800 | 2026-12-17T05:40:06Z |
| us-west-2 | us-west-2b | Windows | 0.310800 | 2026-12-17T05:40:06Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.502800 | 2026-12-17T05:40:06Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-17T05:40:06Z |
