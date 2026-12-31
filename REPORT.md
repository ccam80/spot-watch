# Spot placement score log

Generated 2026-12-31 06:22 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 811 | 54% | 5.5 | 9 (12-31 06:22Z) |
| ap-northeast-1 | 811 | 18% | 2.8 | 2 (12-31 06:22Z) |
| ap-northeast-2 | 811 | 73% | 7.2 | 9 (12-31 06:22Z) |
| ap-south-1 | 811 | 5% | 1.7 | 1 (12-31 06:22Z) |
| ap-southeast-2 | 811 | 5% | 1.3 | 1 (12-31 06:22Z) |
| ap-southeast-3 | 811 | 32% | 3.5 | 1 (12-31 06:22Z) |
| us-east-1 | 811 | 17% | 3.1 | 9 (12-31 06:22Z) |
| us-east-2 | 811 | 39% | 4.3 | 9 (12-31 06:22Z) |
| us-west-2 | 811 | 23% | 3.2 | 9 (12-31 06:22Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222222111222222222222222
ap-northeast-2   567689999999999999989872125698799999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111111861111111111111111111111111111111111111111
ap-southeast-3   177889999886898898584484115787756673577993111111
us-east-1        222222322222222222111199111222111111159912399999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999222253399999999999999992222443349919999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 6 | 5 | 5 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 3 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 3 | 3 | 3 | 5 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 5 | 4 | 4 | 5 | 6 | 7 | 5 | 6 | 7 | 4 | 5 | 4 | 3 | 3 | 3 | 4 | 3 | 5 | 4 | 3 | 4 | 4 |
| us-west-2 | 4 | 3 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 584 | 74% | 7.1 | 9 (12-31 06:22Z) |
| ap-northeast-1 apne1-az1 | 209 | 11% | 2.0 | 1 (12-31 01:14Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 575 | 65% | 6.7 | 3 (12-31 05:14Z) |
| ap-northeast-2 apne2-az3 | 633 | 68% | 6.8 | 1 (12-31 02:18Z) |
| ap-northeast-2 apne2-az4 | 759 | 75% | 7.4 | 9 (12-31 05:14Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 199 | 14% | 2.6 | 1 (12-30 17:12Z) |
| ap-southeast-2 apse2-az1 | 192 | 16% | 2.2 | 1 (12-31 01:14Z) |
| ap-southeast-2 apse2-az2 | 115 | 0% | 1.0 | 1 (12-31 01:14Z) |
| ap-southeast-3 apse3-az1 | 133 | 0% | 1.0 | 1 (12-29 17:12Z) |
| ap-southeast-3 apse3-az3 | 495 | 47% | 4.8 | 3 (12-31 00:30Z) |
| us-east-1 use1-az1 | 157 | 1% | 1.1 | 1 (12-31 02:18Z) |
| us-east-1 use1-az2 | 199 | 5% | 1.5 | 1 (12-31 03:16Z) |
| us-east-1 use1-az4 | 293 | 22% | 3.0 | 9 (12-31 06:22Z) |
| us-east-1 use1-az5 | 266 | 33% | 3.7 | 9 (12-31 06:22Z) |
| us-east-1 use1-az6 | 235 | 24% | 3.1 | 9 (12-31 06:22Z) |
| us-east-2 use2-az1 | 390 | 55% | 5.5 | 9 (12-31 06:22Z) |
| us-east-2 use2-az2 | 447 | 62% | 6.1 | 9 (12-31 06:22Z) |
| us-east-2 use2-az3 | 482 | 59% | 5.9 | 9 (12-31 06:22Z) |
| us-west-2 usw2-az1 | 338 | 45% | 4.8 | 9 (12-31 06:22Z) |
| us-west-2 usw2-az2 | 232 | 31% | 3.6 | 9 (12-31 06:22Z) |
| us-west-2 usw2-az3 | 368 | 35% | 4.0 | 9 (12-31 06:22Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 811 | 81% | 7.9 | 9 (12-31 06:22Z) |
| ap-northeast-1 | 811 | 77% | 7.3 | 9 (12-31 06:22Z) |
| ap-northeast-2 | 811 | 100% | 9.0 | 9 (12-31 06:22Z) |
| ap-south-1 | 811 | 46% | 5.0 | 1 (12-31 06:22Z) |
| ap-southeast-2 | 811 | 41% | 4.6 | 9 (12-31 06:22Z) |
| ap-southeast-3 | 811 | 32% | 3.5 | 1 (12-31 06:22Z) |
| us-east-1 | 811 | 81% | 7.2 | 9 (12-31 06:22Z) |
| us-east-2 | 811 | 76% | 7.2 | 9 (12-31 06:22Z) |
| us-west-2 | 811 | 65% | 6.5 | 9 (12-31 06:22Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   989999999999999999999999699999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   199999999991999999999999999999999999989999129999
ap-southeast-3   177889999886898898584474115787756673577993111111
us-east-1        999999999999999999999999999999999999799999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999953999999999999999999999975599979999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 4 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 6 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 4 | 3 | 3 | 4 | 2 | 3 | 4 | 5 | 5 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 6 | 5 | 6 | 6 |
| us-west-2 | 6 | 6 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 538 | 90% | 8.4 | 9 (12-31 04:16Z) |
| ap-east-1 ape1-az2 | 468 | 91% | 8.5 | 9 (12-31 06:22Z) |
| ap-east-1 ape1-az3 | 525 | 92% | 8.5 | 9 (12-31 06:22Z) |
| ap-northeast-1 apne1-az1 | 322 | 97% | 8.8 | 9 (12-31 05:14Z) |
| ap-northeast-1 apne1-az2 | 345 | 92% | 8.5 | 9 (12-31 06:22Z) |
| ap-northeast-1 apne1-az4 | 406 | 99% | 8.9 | 9 (12-31 06:22Z) |
| ap-northeast-2 apne2-az1 | 561 | 100% | 9.0 | 9 (12-30 11:12Z) |
| ap-northeast-2 apne2-az2 | 160 | 90% | 8.4 | 9 (12-30 19:12Z) |
| ap-northeast-2 apne2-az3 | 579 | 100% | 9.0 | 9 (12-30 22:13Z) |
| ap-northeast-2 apne2-az4 | 489 | 90% | 8.4 | 9 (12-31 04:16Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 169 | 94% | 8.6 | 9 (12-31 06:22Z) |
| ap-southeast-2 apse2-az2 | 7 | 86% | 8.1 | 9 (12-30 17:12Z) |
| ap-southeast-2 apse2-az3 | 158 | 91% | 8.4 | 9 (12-31 05:14Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 100 | 55% | 6.1 | 9 (12-30 23:12Z) |
| us-east-1 use1-az1 | 63 | 73% | 7.0 | 9 (12-30 06:21Z) |
| us-east-1 use1-az2 | 213 | 99% | 8.9 | 9 (12-31 03:16Z) |
| us-east-1 use1-az4 | 239 | 92% | 8.5 | 9 (12-31 05:14Z) |
| us-east-1 use1-az5 | 205 | 99% | 8.9 | 9 (12-31 06:22Z) |
| us-east-1 use1-az6 | 239 | 95% | 8.6 | 9 (12-31 06:22Z) |
| us-east-2 use2-az1 | 325 | 98% | 8.9 | 9 (12-31 06:22Z) |
| us-east-2 use2-az2 | 330 | 99% | 8.9 | 9 (12-31 05:14Z) |
| us-east-2 use2-az3 | 366 | 97% | 8.8 | 9 (12-31 06:22Z) |
| us-west-2 usw2-az1 | 210 | 99% | 8.9 | 9 (12-31 06:22Z) |
| us-west-2 usw2-az2 | 192 | 94% | 8.6 | 9 (12-31 04:16Z) |
| us-west-2 usw2-az3 | 267 | 93% | 8.5 | 9 (12-31 05:14Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.713600 | 2026-12-31T06:22:04Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.708900 | 2026-12-31T06:22:04Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.681900 | 2026-12-31T06:22:04Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.678900 | 2026-12-31T06:22:04Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.692400 | 2026-12-31T06:22:04Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.623000 | 2026-12-31T06:22:04Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.691500 | 2026-12-31T06:22:04Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.611300 | 2026-12-31T06:22:04Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.593300 | 2026-12-31T06:22:04Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.611000 | 2026-12-31T06:22:04Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.633900 | 2026-12-31T06:22:04Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-31T06:22:04Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.656000 | 2026-12-31T06:22:04Z |
| ap-south-1 | ap-south-1b | Windows | 0.337200 | 2026-12-31T06:22:04Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2026-12-31T06:22:04Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.499900 | 2026-12-31T06:22:04Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-31T06:22:04Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.361700 | 2026-12-31T06:22:04Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.515700 | 2026-12-31T06:22:04Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-31T06:22:04Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.774700 | 2026-12-31T06:22:04Z |
| us-east-1 | us-east-1b | Windows | 0.316800 | 2026-12-31T06:22:04Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.599900 | 2026-12-31T06:22:04Z |
| us-east-1 | us-east-1c | Windows | 0.289400 | 2026-12-31T06:22:04Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.554900 | 2026-12-31T06:22:04Z |
| us-east-1 | us-east-1d | Windows | 0.286000 | 2026-12-31T06:22:04Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.650000 | 2026-12-31T06:22:04Z |
| us-east-1 | us-east-1f | Windows | 0.285900 | 2026-12-31T06:22:04Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.582800 | 2026-12-31T06:22:04Z |
| us-east-2 | us-east-2a | Windows | 0.535200 | 2026-12-31T06:22:04Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.554900 | 2026-12-31T06:22:04Z |
| us-east-2 | us-east-2b | Windows | 0.547600 | 2026-12-31T06:22:04Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.491700 | 2026-12-31T06:22:04Z |
| us-east-2 | us-east-2c | Windows | 0.531100 | 2026-12-31T06:22:04Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.497000 | 2026-12-31T06:22:04Z |
| us-west-2 | us-west-2a | Windows | 0.299900 | 2026-12-31T06:22:04Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.588600 | 2026-12-31T06:22:04Z |
| us-west-2 | us-west-2b | Windows | 0.302400 | 2026-12-31T06:22:04Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.489200 | 2026-12-31T06:22:04Z |
| us-west-2 | us-west-2c | Windows | 0.308400 | 2026-12-31T06:22:04Z |
