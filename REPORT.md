# Spot placement score log

Generated 2026-12-12 02:22 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 675 | 49% | 5.2 | 1 (12-12 02:22Z) |
| ap-northeast-1 | 675 | 21% | 3.1 | 2 (12-12 02:22Z) |
| ap-northeast-2 | 675 | 69% | 6.9 | 9 (12-12 02:22Z) |
| ap-south-1 | 675 | 6% | 1.8 | 1 (12-12 02:22Z) |
| ap-southeast-2 | 675 | 5% | 1.3 | 1 (12-12 02:22Z) |
| ap-southeast-3 | 675 | 27% | 3.3 | 1 (12-12 02:22Z) |
| us-east-1 | 675 | 13% | 2.8 | 1 (12-12 02:22Z) |
| us-east-2 | 675 | 30% | 3.6 | 2 (12-12 02:22Z) |
| us-west-2 | 675 | 14% | 2.5 | 3 (12-12 02:22Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        992111111999999999999991129211919999129991911131
ap-northeast-1   311111111111111993399912211432111127151212211112
ap-northeast-2   992111111991691199999999199913999999999991911999
ap-south-1       999111111111111111122111111111111111111121311111
ap-southeast-2   111111111111111111465131111111111111111111111111
ap-southeast-3   831111111111889999868999961181141838991511511111
us-east-1        235544433233334243233311111122322321122332231111
us-east-2        999999999991492232223222211222948999999911212222
us-west-2        124999111111144221112123312121211125913233333123
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 200 | 4% | 1.4 | 1 (12-09 11:05Z) |
| ap-east-1 ape1-az2 | 471 | 69% | 6.8 | 3 (12-11 08:28Z) |
| ap-northeast-1 apne1-az1 | 183 | 12% | 2.1 | 1 (12-12 02:22Z) |
| ap-northeast-1 apne1-az4 | 320 | 36% | 4.2 | 1 (12-09 11:05Z) |
| ap-northeast-2 apne2-az1 | 527 | 66% | 6.7 | 9 (12-12 02:22Z) |
| ap-northeast-2 apne2-az3 | 596 | 69% | 6.9 | 9 (12-12 02:22Z) |
| ap-northeast-2 apne2-az4 | 631 | 72% | 7.2 | 9 (12-12 02:22Z) |
| ap-south-1 aps1-az1 | 224 | 9% | 1.9 | 1 (12-09 11:05Z) |
| ap-south-1 aps1-az3 | 192 | 14% | 2.6 | 1 (12-10 16:44Z) |
| ap-southeast-2 apse2-az1 | 168 | 15% | 2.2 | 1 (12-11 08:28Z) |
| ap-southeast-2 apse2-az2 | 95 | 0% | 1.0 | 1 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 117 | 0% | 1.0 | 1 (12-12 02:22Z) |
| ap-southeast-3 apse3-az3 | 406 | 42% | 4.5 | 1 (12-11 08:28Z) |
| us-east-1 use1-az1 | 144 | 0% | 1.0 | 1 (12-11 08:28Z) |
| us-east-1 use1-az2 | 171 | 2% | 1.3 | 1 (12-09 11:05Z) |
| us-east-1 use1-az4 | 255 | 15% | 2.5 | 1 (12-11 08:28Z) |
| us-east-1 use1-az5 | 202 | 23% | 2.9 | 1 (12-09 00:01Z) |
| us-east-1 use1-az6 | 187 | 17% | 2.5 | 1 (12-12 02:22Z) |
| us-east-2 use2-az1 | 293 | 42% | 4.5 | 1 (12-12 02:22Z) |
| us-east-2 use2-az2 | 332 | 51% | 5.3 | 1 (12-08 13:05Z) |
| us-east-2 use2-az3 | 353 | 49% | 5.2 | 1 (12-10 16:44Z) |
| us-west-2 usw2-az1 | 234 | 32% | 3.8 | 1 (12-12 02:22Z) |
| us-west-2 usw2-az2 | 166 | 16% | 2.4 | 1 (12-12 02:22Z) |
| us-west-2 usw2-az3 | 283 | 22% | 3.0 | 1 (12-09 11:05Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 675 | 77% | 7.6 | 9 (12-12 02:22Z) |
| ap-northeast-1 | 675 | 74% | 7.1 | 9 (12-12 02:22Z) |
| ap-northeast-2 | 675 | 100% | 9.0 | 9 (12-12 02:22Z) |
| ap-south-1 | 675 | 55% | 5.7 | 1 (12-12 02:22Z) |
| ap-southeast-2 | 675 | 37% | 4.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 | 675 | 27% | 3.3 | 1 (12-12 02:22Z) |
| us-east-1 | 675 | 77% | 6.9 | 7 (12-12 02:22Z) |
| us-east-2 | 675 | 71% | 6.8 | 9 (12-12 02:22Z) |
| us-west-2 | 675 | 58% | 6.1 | 9 (12-12 02:22Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   991111222225999999999999932999199999991919993939
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999991111111111111199111111111141111119121411111
ap-southeast-2   999111111199999999999999911999199999991919191919
ap-southeast-3   831111111111889999868999961181141837991511511111
us-east-1        999999999999999999999988999688968999999996496487
us-east-2        999999999999999999999988887888999999999999999599
us-west-2        999999999394988984946556655454868599999849976999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 454 | 88% | 8.3 | 9 (12-12 02:22Z) |
| ap-east-1 ape1-az2 | 396 | 90% | 8.4 | 9 (12-12 02:22Z) |
| ap-east-1 ape1-az3 | 427 | 90% | 8.4 | 9 (12-11 08:28Z) |
| ap-northeast-1 apne1-az1 | 269 | 96% | 8.7 | 9 (12-10 16:44Z) |
| ap-northeast-1 apne1-az2 | 262 | 90% | 8.4 | 9 (12-10 16:44Z) |
| ap-northeast-1 apne1-az4 | 345 | 99% | 8.9 | 9 (12-10 16:44Z) |
| ap-northeast-2 apne2-az1 | 517 | 100% | 9.0 | 9 (12-11 08:28Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 538 | 100% | 9.0 | 9 (12-12 02:22Z) |
| ap-northeast-2 apne2-az4 | 427 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 201 | 82% | 7.8 | 9 (12-07 01:49Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 136 | 93% | 8.5 | 9 (12-12 02:22Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 122 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 40 | 60% | 6.1 | 2 (12-08 01:50Z) |
| us-east-1 use1-az2 | 163 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-1 use1-az4 | 192 | 91% | 8.4 | 9 (12-07 01:49Z) |
| us-east-1 use1-az5 | 138 | 99% | 8.9 | 9 (12-05 10:33Z) |
| us-east-1 use1-az6 | 185 | 94% | 8.6 | 2 (12-10 01:27Z) |
| us-east-2 use2-az1 | 248 | 99% | 8.9 | 9 (12-10 01:27Z) |
| us-east-2 use2-az2 | 265 | 99% | 8.9 | 9 (12-12 02:22Z) |
| us-east-2 use2-az3 | 292 | 97% | 8.8 | 9 (12-12 02:22Z) |
| us-west-2 usw2-az1 | 154 | 98% | 8.9 | 9 (12-12 02:22Z) |
| us-west-2 usw2-az2 | 129 | 92% | 8.4 | 9 (12-11 08:28Z) |
| us-west-2 usw2-az3 | 194 | 91% | 8.4 | 9 (12-12 02:22Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714000 | 2026-12-12T02:22:17Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-12T02:22:17Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.736600 | 2026-12-12T02:22:17Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-12T02:22:17Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.608900 | 2026-12-12T02:22:17Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-12T02:22:17Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.631700 | 2026-12-12T02:22:17Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-12T02:22:17Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.614600 | 2026-12-12T02:22:17Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-12T02:22:17Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.706500 | 2026-12-12T02:22:17Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-12T02:22:17Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.738900 | 2026-12-12T02:22:17Z |
| ap-south-1 | ap-south-1b | Windows | 0.350300 | 2026-12-12T02:22:17Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.674800 | 2026-12-12T02:22:17Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.424600 | 2026-12-12T02:22:17Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.623200 | 2026-12-12T02:22:17Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.433900 | 2026-12-12T02:22:17Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.723700 | 2026-12-12T02:22:17Z |
| us-east-1 | us-east-1a | Windows | 0.301900 | 2026-12-12T02:22:17Z |
| us-east-1 | us-east-1b | Linux/UNIX | 1.000600 | 2026-12-12T02:22:17Z |
| us-east-1 | us-east-1b | Windows | 0.356100 | 2026-12-12T02:22:17Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.866800 | 2026-12-12T02:22:17Z |
| us-east-1 | us-east-1c | Windows | 0.306800 | 2026-12-12T02:22:17Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.773000 | 2026-12-12T02:22:17Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-12-12T02:22:17Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.926300 | 2026-12-12T02:22:17Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-12-12T02:22:17Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.574100 | 2026-12-12T02:22:17Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-12T02:22:17Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.540800 | 2026-12-12T02:22:17Z |
| us-east-2 | us-east-2b | Windows | 0.637000 | 2026-12-12T02:22:17Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.534800 | 2026-12-12T02:22:17Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-12T02:22:17Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.592000 | 2026-12-12T02:22:17Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-12T02:22:17Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.838500 | 2026-12-12T02:22:17Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-12-12T02:22:17Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.528500 | 2026-12-12T02:22:17Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-12T02:22:17Z |
