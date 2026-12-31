# Spot placement score log

Generated 2026-12-31 13:13 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 818 | 54% | 5.5 | 9 (12-31 13:13Z) |
| ap-northeast-1 | 818 | 18% | 2.8 | 2 (12-31 13:13Z) |
| ap-northeast-2 | 818 | 73% | 7.2 | 9 (12-31 13:13Z) |
| ap-south-1 | 818 | 5% | 1.7 | 1 (12-31 13:13Z) |
| ap-southeast-2 | 818 | 5% | 1.3 | 4 (12-31 13:13Z) |
| ap-southeast-3 | 818 | 31% | 3.5 | 1 (12-31 13:13Z) |
| us-east-1 | 818 | 17% | 3.1 | 9 (12-31 13:13Z) |
| us-east-2 | 818 | 40% | 4.4 | 9 (12-31 13:13Z) |
| us-west-2 | 818 | 24% | 3.3 | 9 (12-31 13:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222221112222222222222222222222
ap-northeast-2   999999999999898721256987999999999999999998799999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   611111111111111111111111111111111111111111111114
ap-southeast-3   998868988985844841157877566735779931111111131411
us-east-1        222222222221111991112221111111599123999999111199
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        992222533999999999999999922224433499199999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 6 | 5 | 5 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 3 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 3 | 3 | 3 | 5 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 3 | 4 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 5 | 4 | 4 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 5 | 4 | 3 | 3 | 3 | 4 | 3 | 5 | 4 | 3 | 4 | 4 |
| us-west-2 | 4 | 3 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 591 | 74% | 7.2 | 9 (12-31 13:13Z) |
| ap-northeast-1 apne1-az1 | 210 | 10% | 2.0 | 1 (12-31 08:17Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 580 | 66% | 6.7 | 9 (12-31 13:13Z) |
| ap-northeast-2 apne2-az3 | 633 | 68% | 6.8 | 1 (12-31 02:18Z) |
| ap-northeast-2 apne2-az4 | 766 | 76% | 7.4 | 9 (12-31 13:13Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 200 | 14% | 2.6 | 1 (12-31 10:13Z) |
| ap-southeast-2 apse2-az1 | 194 | 15% | 2.2 | 1 (12-31 11:12Z) |
| ap-southeast-2 apse2-az2 | 115 | 0% | 1.0 | 1 (12-31 01:14Z) |
| ap-southeast-3 apse3-az1 | 133 | 0% | 1.0 | 1 (12-29 17:12Z) |
| ap-southeast-3 apse3-az3 | 498 | 47% | 4.8 | 4 (12-31 11:12Z) |
| us-east-1 use1-az1 | 158 | 1% | 1.1 | 1 (12-31 08:17Z) |
| us-east-1 use1-az2 | 200 | 5% | 1.5 | 9 (12-31 13:13Z) |
| us-east-1 use1-az4 | 294 | 22% | 3.0 | 9 (12-31 13:13Z) |
| us-east-1 use1-az5 | 269 | 34% | 3.8 | 9 (12-31 13:13Z) |
| us-east-1 use1-az6 | 237 | 24% | 3.1 | 9 (12-31 12:18Z) |
| us-east-2 use2-az1 | 393 | 55% | 5.5 | 9 (12-31 09:15Z) |
| us-east-2 use2-az2 | 454 | 63% | 6.1 | 9 (12-31 13:13Z) |
| us-east-2 use2-az3 | 489 | 60% | 6.0 | 9 (12-31 13:13Z) |
| us-west-2 usw2-az1 | 343 | 46% | 4.9 | 9 (12-31 12:18Z) |
| us-west-2 usw2-az2 | 239 | 33% | 3.8 | 9 (12-31 13:13Z) |
| us-west-2 usw2-az3 | 375 | 36% | 4.1 | 9 (12-31 13:13Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 818 | 81% | 7.9 | 9 (12-31 13:13Z) |
| ap-northeast-1 | 818 | 77% | 7.3 | 9 (12-31 13:13Z) |
| ap-northeast-2 | 818 | 100% | 9.0 | 9 (12-31 13:13Z) |
| ap-south-1 | 818 | 46% | 4.9 | 1 (12-31 13:13Z) |
| ap-southeast-2 | 818 | 41% | 4.6 | 9 (12-31 13:13Z) |
| ap-southeast-3 | 818 | 31% | 3.5 | 1 (12-31 13:13Z) |
| us-east-1 | 818 | 81% | 7.3 | 9 (12-31 13:13Z) |
| us-east-2 | 818 | 76% | 7.2 | 9 (12-31 13:13Z) |
| us-west-2 | 818 | 65% | 6.5 | 9 (12-31 13:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999996999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   999919999999999999999999999999899991299999999699
ap-southeast-3   998868988985844741157877566735779931111111131411
us-east-1        999999999999999999999999999997999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999539999999999999999999999755999799999999999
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
| ap-east-1 ape1-az1 | 541 | 90% | 8.4 | 9 (12-31 12:18Z) |
| ap-east-1 ape1-az2 | 472 | 91% | 8.5 | 9 (12-31 13:13Z) |
| ap-east-1 ape1-az3 | 531 | 92% | 8.5 | 9 (12-31 13:13Z) |
| ap-northeast-1 apne1-az1 | 325 | 97% | 8.8 | 9 (12-31 10:13Z) |
| ap-northeast-1 apne1-az2 | 350 | 92% | 8.5 | 9 (12-31 13:13Z) |
| ap-northeast-1 apne1-az4 | 410 | 99% | 8.9 | 9 (12-31 12:18Z) |
| ap-northeast-2 apne2-az1 | 563 | 100% | 9.0 | 9 (12-31 13:13Z) |
| ap-northeast-2 apne2-az2 | 160 | 90% | 8.4 | 9 (12-30 19:12Z) |
| ap-northeast-2 apne2-az3 | 580 | 100% | 9.0 | 9 (12-31 13:13Z) |
| ap-northeast-2 apne2-az4 | 491 | 90% | 8.4 | 9 (12-31 12:18Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 170 | 94% | 8.6 | 9 (12-31 13:13Z) |
| ap-southeast-2 apse2-az2 | 7 | 86% | 8.1 | 9 (12-30 17:12Z) |
| ap-southeast-2 apse2-az3 | 160 | 91% | 8.4 | 9 (12-31 12:18Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 100 | 55% | 6.1 | 9 (12-30 23:12Z) |
| us-east-1 use1-az1 | 64 | 73% | 7.1 | 9 (12-31 10:13Z) |
| us-east-1 use1-az2 | 216 | 99% | 8.9 | 9 (12-31 10:13Z) |
| us-east-1 use1-az4 | 241 | 92% | 8.5 | 9 (12-31 08:17Z) |
| us-east-1 use1-az5 | 207 | 99% | 8.9 | 9 (12-31 13:13Z) |
| us-east-1 use1-az6 | 244 | 95% | 8.7 | 9 (12-31 13:13Z) |
| us-east-2 use2-az1 | 330 | 98% | 8.9 | 9 (12-31 13:13Z) |
| us-east-2 use2-az2 | 332 | 99% | 8.9 | 9 (12-31 10:13Z) |
| us-east-2 use2-az3 | 372 | 97% | 8.8 | 9 (12-31 12:18Z) |
| us-west-2 usw2-az1 | 213 | 99% | 8.9 | 9 (12-31 13:13Z) |
| us-west-2 usw2-az2 | 197 | 94% | 8.6 | 9 (12-31 12:18Z) |
| us-west-2 usw2-az3 | 270 | 93% | 8.5 | 9 (12-31 10:13Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.713000 | 2026-12-31T13:13:40Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.706000 | 2026-12-31T13:13:40Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.681000 | 2026-12-31T13:13:40Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.675000 | 2026-12-31T13:13:40Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.693500 | 2026-12-31T13:13:40Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.622700 | 2026-12-31T13:13:40Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.698100 | 2026-12-31T13:13:40Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.606700 | 2026-12-31T13:13:40Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.592500 | 2026-12-31T13:13:40Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.607400 | 2026-12-31T13:13:40Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.636800 | 2026-12-31T13:13:40Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-31T13:13:40Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.658100 | 2026-12-31T13:13:40Z |
| ap-south-1 | ap-south-1b | Windows | 0.335900 | 2026-12-31T13:13:40Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2026-12-31T13:13:40Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.500000 | 2026-12-31T13:13:40Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-31T13:13:40Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.361200 | 2026-12-31T13:13:40Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.514900 | 2026-12-31T13:13:40Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-31T13:13:40Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.770100 | 2026-12-31T13:13:40Z |
| us-east-1 | us-east-1b | Windows | 0.314600 | 2026-12-31T13:13:40Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.598700 | 2026-12-31T13:13:40Z |
| us-east-1 | us-east-1c | Windows | 0.288400 | 2026-12-31T13:13:40Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.549600 | 2026-12-31T13:13:40Z |
| us-east-1 | us-east-1d | Windows | 0.285400 | 2026-12-31T13:13:40Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.648700 | 2026-12-31T13:13:40Z |
| us-east-1 | us-east-1f | Windows | 0.285600 | 2026-12-31T13:13:40Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.582800 | 2026-12-31T13:13:40Z |
| us-east-2 | us-east-2a | Windows | 0.530200 | 2026-12-31T13:13:40Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.552700 | 2026-12-31T13:13:40Z |
| us-east-2 | us-east-2b | Windows | 0.544800 | 2026-12-31T13:13:40Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.490600 | 2026-12-31T13:13:40Z |
| us-east-2 | us-east-2c | Windows | 0.530400 | 2026-12-31T13:13:40Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.497300 | 2026-12-31T13:13:40Z |
| us-west-2 | us-west-2a | Windows | 0.300300 | 2026-12-31T13:13:40Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.588600 | 2026-12-31T13:13:40Z |
| us-west-2 | us-west-2b | Windows | 0.303400 | 2026-12-31T13:13:40Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.490300 | 2026-12-31T13:13:40Z |
| us-west-2 | us-west-2c | Windows | 0.310000 | 2026-12-31T13:13:40Z |
