# Spot placement score log

Generated 2026-12-05 01:44 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 660 | 49% | 5.2 | 9 (12-05 01:44Z) |
| ap-northeast-1 | 660 | 21% | 3.1 | 1 (12-05 01:44Z) |
| ap-northeast-2 | 660 | 69% | 6.9 | 9 (12-05 01:44Z) |
| ap-south-1 | 660 | 6% | 1.9 | 1 (12-05 01:44Z) |
| ap-southeast-2 | 660 | 5% | 1.3 | 1 (12-05 01:44Z) |
| ap-southeast-3 | 660 | 27% | 3.3 | 1 (12-05 01:44Z) |
| us-east-1 | 660 | 13% | 2.9 | 2 (12-05 01:44Z) |
| us-east-2 | 660 | 30% | 3.6 | 8 (12-05 01:44Z) |
| us-west-2 | 660 | 14% | 2.5 | 1 (12-05 01:44Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999992111111999999999999991129211919
ap-northeast-1   199519999999999311111111111111993399912211432111
ap-northeast-2   999999999999999992111111991691199999999199913999
ap-south-1       111111139999989999111111111111111122111111111111
ap-southeast-2   999999961898861111111111111111111465131111111111
ap-southeast-3   689989989878988831111111111889999868999961181141
us-east-1        533999698438223235544433233334243233311111122322
us-east-2        399821111299999999999999991492232223222211222948
us-west-2        999999992119699124999111111144221112123312121211
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 196 | 5% | 1.4 | 1 (12-04 18:58Z) |
| ap-east-1 ape1-az2 | 462 | 69% | 6.8 | 9 (12-05 01:44Z) |
| ap-northeast-1 apne1-az1 | 177 | 12% | 2.1 | 1 (12-01 01:28Z) |
| ap-northeast-1 apne1-az4 | 318 | 36% | 4.2 | 1 (12-03 18:02Z) |
| ap-northeast-2 apne2-az1 | 517 | 65% | 6.7 | 8 (12-05 01:44Z) |
| ap-northeast-2 apne2-az3 | 585 | 68% | 6.9 | 9 (12-05 01:44Z) |
| ap-northeast-2 apne2-az4 | 618 | 72% | 7.2 | 9 (12-05 01:44Z) |
| ap-south-1 aps1-az1 | 218 | 10% | 1.9 | 1 (12-05 01:44Z) |
| ap-south-1 aps1-az3 | 189 | 14% | 2.7 | 1 (12-01 19:04Z) |
| ap-southeast-2 apse2-az1 | 165 | 15% | 2.2 | 1 (12-01 01:28Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 116 | 0% | 1.0 | 1 (12-01 19:04Z) |
| ap-southeast-3 apse3-az3 | 396 | 42% | 4.5 | 4 (12-04 18:58Z) |
| us-east-1 use1-az1 | 140 | 0% | 1.0 | 1 (12-03 18:02Z) |
| us-east-1 use1-az2 | 168 | 2% | 1.3 | 1 (12-05 01:44Z) |
| us-east-1 use1-az4 | 248 | 16% | 2.6 | 1 (12-05 01:44Z) |
| us-east-1 use1-az5 | 201 | 23% | 2.9 | 1 (12-01 19:04Z) |
| us-east-1 use1-az6 | 180 | 17% | 2.5 | 1 (12-04 18:58Z) |
| us-east-2 use2-az1 | 282 | 42% | 4.5 | 1 (12-04 18:58Z) |
| us-east-2 use2-az2 | 324 | 51% | 5.2 | 1 (12-05 01:44Z) |
| us-east-2 use2-az3 | 345 | 49% | 5.2 | 6 (12-05 01:44Z) |
| us-west-2 usw2-az1 | 227 | 33% | 3.9 | 1 (12-01 19:04Z) |
| us-west-2 usw2-az2 | 160 | 16% | 2.4 | 1 (12-01 01:28Z) |
| us-west-2 usw2-az3 | 277 | 23% | 3.1 | 1 (12-05 01:44Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 660 | 77% | 7.6 | 9 (12-05 01:44Z) |
| ap-northeast-1 | 660 | 74% | 7.2 | 9 (12-05 01:44Z) |
| ap-northeast-2 | 660 | 100% | 9.0 | 9 (12-05 01:44Z) |
| ap-south-1 | 660 | 56% | 5.8 | 1 (12-05 01:44Z) |
| ap-southeast-2 | 660 | 36% | 4.3 | 9 (12-05 01:44Z) |
| ap-southeast-3 | 660 | 27% | 3.3 | 1 (12-05 01:44Z) |
| us-east-1 | 660 | 77% | 6.9 | 8 (12-05 01:44Z) |
| us-east-2 | 660 | 70% | 6.8 | 9 (12-05 01:44Z) |
| us-west-2 | 660 | 58% | 6.0 | 8 (12-05 01:44Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999991111222225999999999999932999199
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       299911399999999999991111111111111199111111111141
ap-southeast-2   999999999999999999111111199999999999999911999199
ap-southeast-3   689989989878988831111111111889999868999961181141
us-east-1        999999999999999999999999999999999999988999688968
us-east-2        999999999999999999999999999999999999988887888999
us-west-2        999999999999999999999999394988984946556655454868
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 4 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 441 | 88% | 8.3 | 9 (12-05 01:44Z) |
| ap-east-1 ape1-az2 | 386 | 89% | 8.4 | 9 (12-05 01:44Z) |
| ap-east-1 ape1-az3 | 420 | 90% | 8.4 | 9 (12-04 09:36Z) |
| ap-northeast-1 apne1-az1 | 265 | 96% | 8.7 | 9 (12-05 01:44Z) |
| ap-northeast-1 apne1-az2 | 256 | 89% | 8.4 | 9 (12-05 01:44Z) |
| ap-northeast-1 apne1-az4 | 340 | 99% | 8.9 | 9 (12-05 01:44Z) |
| ap-northeast-2 apne2-az1 | 510 | 100% | 9.0 | 9 (12-05 01:44Z) |
| ap-northeast-2 apne2-az2 | 143 | 89% | 8.3 | 9 (12-03 18:02Z) |
| ap-northeast-2 apne2-az3 | 529 | 100% | 9.0 | 9 (12-05 01:44Z) |
| ap-northeast-2 apne2-az4 | 415 | 89% | 8.3 | 9 (12-05 01:44Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 127 | 92% | 8.5 | 9 (12-05 01:44Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 119 | 88% | 8.3 | 9 (12-02 15:34Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 81 | 44% | 5.5 | 6 (12-01 00:50Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 160 | 99% | 8.9 | 3 (12-01 01:28Z) |
| us-east-1 use1-az4 | 188 | 91% | 8.4 | 9 (12-04 09:36Z) |
| us-east-1 use1-az5 | 137 | 99% | 8.9 | 9 (12-04 09:36Z) |
| us-east-1 use1-az6 | 178 | 94% | 8.6 | 9 (12-04 09:36Z) |
| us-east-2 use2-az1 | 239 | 99% | 8.9 | 9 (12-04 09:36Z) |
| us-east-2 use2-az2 | 255 | 99% | 8.9 | 9 (12-04 18:58Z) |
| us-east-2 use2-az3 | 283 | 97% | 8.8 | 9 (12-05 01:44Z) |
| us-west-2 usw2-az1 | 145 | 99% | 8.9 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 189 | 90% | 8.3 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714600 | 2026-12-05T01:44:09Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-05T01:44:09Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.717700 | 2026-12-05T01:44:09Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-05T01:44:09Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.640100 | 2026-12-05T01:44:09Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-05T01:44:09Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.644200 | 2026-12-05T01:44:09Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-05T01:44:09Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.639700 | 2026-12-05T01:44:09Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-05T01:44:09Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.575000 | 2026-12-05T01:44:09Z |
| ap-south-1 | ap-south-1a | Windows | 0.342500 | 2026-12-05T01:44:09Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.675600 | 2026-12-05T01:44:09Z |
| ap-south-1 | ap-south-1b | Windows | 0.353900 | 2026-12-05T01:44:09Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.668800 | 2026-12-05T01:44:09Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.462800 | 2026-12-05T01:44:09Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.610500 | 2026-12-05T01:44:09Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.478900 | 2026-12-05T01:44:09Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.794900 | 2026-12-05T01:44:09Z |
| us-east-1 | us-east-1a | Windows | 0.307800 | 2026-12-05T01:44:09Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.964000 | 2026-12-05T01:44:09Z |
| us-east-1 | us-east-1b | Windows | 0.402700 | 2026-12-05T01:44:09Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.920800 | 2026-12-05T01:44:09Z |
| us-east-1 | us-east-1c | Windows | 0.314900 | 2026-12-05T01:44:09Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.930100 | 2026-12-05T01:44:09Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-12-05T01:44:09Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.940600 | 2026-12-05T01:44:09Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-12-05T01:44:09Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.559000 | 2026-12-05T01:44:09Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-05T01:44:09Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.542400 | 2026-12-05T01:44:09Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-12-05T01:44:09Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.532700 | 2026-12-05T01:44:09Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-05T01:44:09Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.527200 | 2026-12-05T01:44:09Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-05T01:44:09Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.705500 | 2026-12-05T01:44:09Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-12-05T01:44:09Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.503800 | 2026-12-05T01:44:09Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-05T01:44:09Z |
