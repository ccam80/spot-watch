# Spot placement score log

Generated 2026-12-10 01:27 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 672 | 49% | 5.2 | 1 (12-10 01:27Z) |
| ap-northeast-1 | 672 | 21% | 3.1 | 1 (12-10 01:27Z) |
| ap-northeast-2 | 672 | 69% | 6.9 | 1 (12-10 01:27Z) |
| ap-south-1 | 672 | 6% | 1.8 | 1 (12-10 01:27Z) |
| ap-southeast-2 | 672 | 5% | 1.3 | 1 (12-10 01:27Z) |
| ap-southeast-3 | 672 | 27% | 3.3 | 1 (12-10 01:27Z) |
| us-east-1 | 672 | 13% | 2.9 | 1 (12-10 01:27Z) |
| us-east-2 | 672 | 30% | 3.6 | 2 (12-10 01:27Z) |
| us-west-2 | 672 | 14% | 2.5 | 3 (12-10 01:27Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999992111111999999999999991129211919999129991911
ap-northeast-1   999311111111111111993399912211432111127151212211
ap-northeast-2   999992111111991691199999999199913999999999991911
ap-south-1       989999111111111111111122111111111111111111121311
ap-southeast-2   861111111111111111111465131111111111111111111111
ap-southeast-3   988831111111111889999868999961181141838991511511
us-east-1        223235544433233334243233311111122322321122332231
us-east-2        999999999999991492232223222211222948999999911212
us-west-2        699124999111111144221112123312121211125913233333
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 200 | 4% | 1.4 | 1 (12-09 11:05Z) |
| ap-east-1 ape1-az2 | 470 | 69% | 6.8 | 1 (12-10 01:27Z) |
| ap-northeast-1 apne1-az1 | 180 | 12% | 2.1 | 1 (12-10 01:27Z) |
| ap-northeast-1 apne1-az4 | 320 | 36% | 4.2 | 1 (12-09 11:05Z) |
| ap-northeast-2 apne2-az1 | 524 | 65% | 6.7 | 1 (12-10 01:27Z) |
| ap-northeast-2 apne2-az3 | 594 | 69% | 6.9 | 9 (12-09 00:01Z) |
| ap-northeast-2 apne2-az4 | 628 | 72% | 7.2 | 1 (12-09 11:05Z) |
| ap-south-1 aps1-az1 | 224 | 9% | 1.9 | 1 (12-09 11:05Z) |
| ap-south-1 aps1-az3 | 191 | 14% | 2.7 | 1 (12-10 01:27Z) |
| ap-southeast-2 apse2-az1 | 167 | 15% | 2.2 | 1 (12-09 00:01Z) |
| ap-southeast-2 apse2-az2 | 92 | 0% | 1.0 | 1 (12-10 01:27Z) |
| ap-southeast-3 apse3-az1 | 116 | 0% | 1.0 | 1 (12-01 19:04Z) |
| ap-southeast-3 apse3-az3 | 404 | 42% | 4.6 | 1 (12-10 01:27Z) |
| us-east-1 use1-az1 | 142 | 0% | 1.0 | 1 (12-10 01:27Z) |
| us-east-1 use1-az2 | 171 | 2% | 1.3 | 1 (12-09 11:05Z) |
| us-east-1 use1-az4 | 254 | 15% | 2.5 | 1 (12-10 01:27Z) |
| us-east-1 use1-az5 | 202 | 23% | 2.9 | 1 (12-09 00:01Z) |
| us-east-1 use1-az6 | 186 | 17% | 2.5 | 1 (12-09 11:05Z) |
| us-east-2 use2-az1 | 292 | 42% | 4.5 | 1 (12-09 11:05Z) |
| us-east-2 use2-az2 | 332 | 51% | 5.3 | 1 (12-08 13:05Z) |
| us-east-2 use2-az3 | 352 | 49% | 5.2 | 3 (12-07 11:24Z) |
| us-west-2 usw2-az1 | 233 | 32% | 3.8 | 1 (12-10 01:27Z) |
| us-west-2 usw2-az2 | 163 | 16% | 2.4 | 1 (12-10 01:27Z) |
| us-west-2 usw2-az3 | 283 | 22% | 3.0 | 1 (12-09 11:05Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 672 | 77% | 7.6 | 9 (12-10 01:27Z) |
| ap-northeast-1 | 672 | 74% | 7.2 | 3 (12-10 01:27Z) |
| ap-northeast-2 | 672 | 100% | 9.0 | 9 (12-10 01:27Z) |
| ap-south-1 | 672 | 55% | 5.7 | 1 (12-10 01:27Z) |
| ap-southeast-2 | 672 | 37% | 4.3 | 1 (12-10 01:27Z) |
| ap-southeast-3 | 672 | 27% | 3.3 | 1 (12-10 01:27Z) |
| us-east-1 | 672 | 77% | 6.9 | 6 (12-10 01:27Z) |
| us-east-2 | 672 | 71% | 6.8 | 9 (12-10 01:27Z) |
| us-west-2 | 672 | 58% | 6.0 | 6 (12-10 01:27Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999991111222225999999999999932999199999991919993
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999999991111111111111199111111111141111119121411
ap-southeast-2   999999111111199999999999999911999199999991919191
ap-southeast-3   988831111111111889999868999961181141837991511511
us-east-1        999999999999999999999999988999688968999999996496
us-east-2        999999999999999999999999988887888999999999999999
us-west-2        999999999999394988984946556655454868599999849976
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 451 | 88% | 8.3 | 9 (12-10 01:27Z) |
| ap-east-1 ape1-az2 | 394 | 90% | 8.4 | 9 (12-10 01:27Z) |
| ap-east-1 ape1-az3 | 425 | 90% | 8.4 | 9 (12-10 01:27Z) |
| ap-northeast-1 apne1-az1 | 268 | 96% | 8.7 | 9 (12-08 13:05Z) |
| ap-northeast-1 apne1-az2 | 261 | 90% | 8.4 | 9 (12-09 11:05Z) |
| ap-northeast-1 apne1-az4 | 344 | 99% | 8.9 | 2 (12-10 01:27Z) |
| ap-northeast-2 apne2-az1 | 515 | 100% | 9.0 | 9 (12-09 11:05Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 536 | 100% | 9.0 | 9 (12-09 11:05Z) |
| ap-northeast-2 apne2-az4 | 425 | 89% | 8.3 | 7 (12-10 01:27Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 201 | 82% | 7.8 | 9 (12-07 01:49Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 134 | 93% | 8.5 | 9 (12-09 11:05Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 121 | 88% | 8.3 | 9 (12-07 11:24Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 40 | 60% | 6.1 | 2 (12-08 01:50Z) |
| us-east-1 use1-az2 | 163 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-1 use1-az4 | 192 | 91% | 8.4 | 9 (12-07 01:49Z) |
| us-east-1 use1-az5 | 138 | 99% | 8.9 | 9 (12-05 10:33Z) |
| us-east-1 use1-az6 | 185 | 94% | 8.6 | 2 (12-10 01:27Z) |
| us-east-2 use2-az1 | 248 | 99% | 8.9 | 9 (12-10 01:27Z) |
| us-east-2 use2-az2 | 263 | 99% | 8.9 | 4 (12-10 01:27Z) |
| us-east-2 use2-az3 | 290 | 97% | 8.8 | 9 (12-08 13:05Z) |
| us-west-2 usw2-az1 | 151 | 98% | 8.9 | 2 (12-10 01:27Z) |
| us-west-2 usw2-az2 | 128 | 92% | 8.4 | 2 (12-10 01:27Z) |
| us-west-2 usw2-az3 | 191 | 91% | 8.3 | 9 (12-08 13:05Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.717100 | 2026-12-10T01:27:12Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-10T01:27:12Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.736200 | 2026-12-10T01:27:12Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-10T01:27:12Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.609000 | 2026-12-10T01:27:12Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-10T01:27:12Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.640000 | 2026-12-10T01:27:12Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-10T01:27:12Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.624700 | 2026-12-10T01:27:12Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-10T01:27:12Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.644200 | 2026-12-10T01:27:12Z |
| ap-south-1 | ap-south-1a | Windows | 0.307800 | 2026-12-10T01:27:12Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.764100 | 2026-12-10T01:27:12Z |
| ap-south-1 | ap-south-1b | Windows | 0.352100 | 2026-12-10T01:27:12Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.673500 | 2026-12-10T01:27:12Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.432300 | 2026-12-10T01:27:12Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.609000 | 2026-12-10T01:27:12Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.445600 | 2026-12-10T01:27:12Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.735200 | 2026-12-10T01:27:12Z |
| us-east-1 | us-east-1a | Windows | 0.311700 | 2026-12-10T01:27:12Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.976200 | 2026-12-10T01:27:12Z |
| us-east-1 | us-east-1b | Windows | 0.366600 | 2026-12-10T01:27:12Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.865000 | 2026-12-10T01:27:12Z |
| us-east-1 | us-east-1c | Windows | 0.315200 | 2026-12-10T01:27:12Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.811700 | 2026-12-10T01:27:12Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-12-10T01:27:12Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.912200 | 2026-12-10T01:27:12Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-12-10T01:27:12Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.591500 | 2026-12-10T01:27:12Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-10T01:27:12Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.544300 | 2026-12-10T01:27:12Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-12-10T01:27:12Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.538700 | 2026-12-10T01:27:12Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-10T01:27:12Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.559400 | 2026-12-10T01:27:12Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-10T01:27:12Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.841000 | 2026-12-10T01:27:12Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-12-10T01:27:12Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.523300 | 2026-12-10T01:27:12Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-10T01:27:12Z |
