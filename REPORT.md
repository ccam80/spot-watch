# Spot placement score log

Generated 2026-12-31 08:17 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 813 | 54% | 5.5 | 9 (12-31 08:17Z) |
| ap-northeast-1 | 813 | 18% | 2.8 | 2 (12-31 08:17Z) |
| ap-northeast-2 | 813 | 73% | 7.2 | 7 (12-31 08:17Z) |
| ap-south-1 | 813 | 5% | 1.7 | 1 (12-31 08:17Z) |
| ap-southeast-2 | 813 | 5% | 1.3 | 1 (12-31 08:17Z) |
| ap-southeast-3 | 813 | 31% | 3.5 | 1 (12-31 08:17Z) |
| us-east-1 | 813 | 17% | 3.1 | 1 (12-31 08:17Z) |
| us-east-2 | 813 | 39% | 4.4 | 9 (12-31 08:17Z) |
| us-west-2 | 813 | 23% | 3.2 | 9 (12-31 08:17Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222211122222222222222222
ap-northeast-2   768999999999999998987212569879999999999999999987
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111186111111111111111111111111111111111111111111
ap-southeast-3   788999988689889858448411578775667357799311111111
us-east-1        222232222222222211119911122211111115991239999991
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999922225339999999999999999222244334991999999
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
| ap-east-1 ape1-az2 | 586 | 74% | 7.1 | 9 (12-31 08:17Z) |
| ap-northeast-1 apne1-az1 | 210 | 10% | 2.0 | 1 (12-31 08:17Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 575 | 65% | 6.7 | 3 (12-31 05:14Z) |
| ap-northeast-2 apne2-az3 | 633 | 68% | 6.8 | 1 (12-31 02:18Z) |
| ap-northeast-2 apne2-az4 | 761 | 76% | 7.4 | 6 (12-31 08:17Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 199 | 14% | 2.6 | 1 (12-30 17:12Z) |
| ap-southeast-2 apse2-az1 | 192 | 16% | 2.2 | 1 (12-31 01:14Z) |
| ap-southeast-2 apse2-az2 | 115 | 0% | 1.0 | 1 (12-31 01:14Z) |
| ap-southeast-3 apse3-az1 | 133 | 0% | 1.0 | 1 (12-29 17:12Z) |
| ap-southeast-3 apse3-az3 | 496 | 47% | 4.8 | 1 (12-31 08:17Z) |
| us-east-1 use1-az1 | 158 | 1% | 1.1 | 1 (12-31 08:17Z) |
| us-east-1 use1-az2 | 199 | 5% | 1.5 | 1 (12-31 03:16Z) |
| us-east-1 use1-az4 | 293 | 22% | 3.0 | 9 (12-31 06:22Z) |
| us-east-1 use1-az5 | 267 | 34% | 3.8 | 9 (12-31 07:14Z) |
| us-east-1 use1-az6 | 236 | 24% | 3.1 | 1 (12-31 07:14Z) |
| us-east-2 use2-az1 | 392 | 55% | 5.5 | 9 (12-31 08:17Z) |
| us-east-2 use2-az2 | 449 | 62% | 6.1 | 9 (12-31 08:17Z) |
| us-east-2 use2-az3 | 484 | 59% | 5.9 | 9 (12-31 08:17Z) |
| us-west-2 usw2-az1 | 339 | 45% | 4.8 | 9 (12-31 07:14Z) |
| us-west-2 usw2-az2 | 234 | 32% | 3.7 | 9 (12-31 08:17Z) |
| us-west-2 usw2-az3 | 370 | 35% | 4.0 | 9 (12-31 08:17Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 813 | 81% | 7.9 | 9 (12-31 08:17Z) |
| ap-northeast-1 | 813 | 77% | 7.3 | 9 (12-31 08:17Z) |
| ap-northeast-2 | 813 | 100% | 9.0 | 9 (12-31 08:17Z) |
| ap-south-1 | 813 | 46% | 5.0 | 1 (12-31 08:17Z) |
| ap-southeast-2 | 813 | 41% | 4.6 | 9 (12-31 08:17Z) |
| ap-southeast-3 | 813 | 31% | 3.5 | 1 (12-31 08:17Z) |
| us-east-1 | 813 | 81% | 7.2 | 9 (12-31 08:17Z) |
| us-east-2 | 813 | 76% | 7.2 | 9 (12-31 08:17Z) |
| us-west-2 | 813 | 65% | 6.5 | 9 (12-31 08:17Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999999999969999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   999999999199999999999999999999999998999912999999
ap-southeast-3   788999988689889858447411578775667357799311111111
us-east-1        999999999999999999999999999999999979999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999995399999999999999999999997559997999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 9 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 4 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 6 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 4 | 5 | 5 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 6 | 5 | 6 | 6 |
| us-west-2 | 6 | 6 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 539 | 90% | 8.4 | 9 (12-31 08:17Z) |
| ap-east-1 ape1-az2 | 469 | 91% | 8.5 | 9 (12-31 07:14Z) |
| ap-east-1 ape1-az3 | 527 | 92% | 8.5 | 9 (12-31 08:17Z) |
| ap-northeast-1 apne1-az1 | 323 | 97% | 8.8 | 9 (12-31 08:17Z) |
| ap-northeast-1 apne1-az2 | 347 | 92% | 8.5 | 9 (12-31 08:17Z) |
| ap-northeast-1 apne1-az4 | 407 | 99% | 8.9 | 9 (12-31 08:17Z) |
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
| us-east-1 use1-az2 | 214 | 99% | 8.9 | 9 (12-31 07:14Z) |
| us-east-1 use1-az4 | 241 | 92% | 8.5 | 9 (12-31 08:17Z) |
| us-east-1 use1-az5 | 205 | 99% | 8.9 | 9 (12-31 06:22Z) |
| us-east-1 use1-az6 | 241 | 95% | 8.7 | 9 (12-31 08:17Z) |
| us-east-2 use2-az1 | 327 | 98% | 8.9 | 9 (12-31 08:17Z) |
| us-east-2 use2-az2 | 330 | 99% | 8.9 | 9 (12-31 05:14Z) |
| us-east-2 use2-az3 | 368 | 97% | 8.8 | 9 (12-31 08:17Z) |
| us-west-2 usw2-az1 | 210 | 99% | 8.9 | 9 (12-31 06:22Z) |
| us-west-2 usw2-az2 | 194 | 94% | 8.6 | 9 (12-31 08:17Z) |
| us-west-2 usw2-az3 | 268 | 93% | 8.5 | 9 (12-31 07:14Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.713300 | 2026-12-31T08:17:53Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.708900 | 2026-12-31T08:17:53Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.681900 | 2026-12-31T08:17:53Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.678900 | 2026-12-31T08:17:53Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.692400 | 2026-12-31T08:17:53Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.622700 | 2026-12-31T08:17:53Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.691500 | 2026-12-31T08:17:53Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.610000 | 2026-12-31T08:17:53Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.593300 | 2026-12-31T08:17:53Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.609100 | 2026-12-31T08:17:53Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.633900 | 2026-12-31T08:17:53Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-31T08:17:53Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.656000 | 2026-12-31T08:17:53Z |
| ap-south-1 | ap-south-1b | Windows | 0.337200 | 2026-12-31T08:17:53Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2026-12-31T08:17:53Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.499900 | 2026-12-31T08:17:53Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-31T08:17:53Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.361700 | 2026-12-31T08:17:53Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.515700 | 2026-12-31T08:17:53Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-31T08:17:53Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.774700 | 2026-12-31T08:17:53Z |
| us-east-1 | us-east-1b | Windows | 0.315600 | 2026-12-31T08:17:53Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.599900 | 2026-12-31T08:17:53Z |
| us-east-1 | us-east-1c | Windows | 0.288700 | 2026-12-31T08:17:53Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.554900 | 2026-12-31T08:17:53Z |
| us-east-1 | us-east-1d | Windows | 0.285400 | 2026-12-31T08:17:53Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.650000 | 2026-12-31T08:17:53Z |
| us-east-1 | us-east-1f | Windows | 0.285600 | 2026-12-31T08:17:53Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.582800 | 2026-12-31T08:17:53Z |
| us-east-2 | us-east-2a | Windows | 0.535200 | 2026-12-31T08:17:53Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.554900 | 2026-12-31T08:17:53Z |
| us-east-2 | us-east-2b | Windows | 0.547600 | 2026-12-31T08:17:53Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.491700 | 2026-12-31T08:17:53Z |
| us-east-2 | us-east-2c | Windows | 0.531100 | 2026-12-31T08:17:53Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.497000 | 2026-12-31T08:17:53Z |
| us-west-2 | us-west-2a | Windows | 0.299900 | 2026-12-31T08:17:53Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.588600 | 2026-12-31T08:17:53Z |
| us-west-2 | us-west-2b | Windows | 0.302400 | 2026-12-31T08:17:53Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.489200 | 2026-12-31T08:17:53Z |
| us-west-2 | us-west-2c | Windows | 0.309500 | 2026-12-31T08:17:53Z |
