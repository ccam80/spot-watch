# Spot placement score log

Generated 2026-12-31 01:14 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 806 | 53% | 5.5 | 9 (12-31 01:14Z) |
| ap-northeast-1 | 806 | 18% | 2.8 | 2 (12-31 01:14Z) |
| ap-northeast-2 | 806 | 72% | 7.1 | 9 (12-31 01:14Z) |
| ap-south-1 | 806 | 5% | 1.7 | 1 (12-31 01:14Z) |
| ap-southeast-2 | 806 | 5% | 1.3 | 1 (12-31 01:14Z) |
| ap-southeast-3 | 806 | 32% | 3.6 | 1 (12-31 01:14Z) |
| us-east-1 | 806 | 17% | 3.1 | 3 (12-31 01:14Z) |
| us-east-2 | 806 | 39% | 4.3 | 9 (12-31 01:14Z) |
| us-west-2 | 806 | 23% | 3.2 | 9 (12-31 01:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222222222221112222222222
ap-northeast-2   999945676899999999999999898721256987999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111111111118611111111111111111111111111111111111
ap-southeast-3   845571778899998868988985844841157877566735779931
us-east-1        999992222223222222222221111991112221111111599123
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        699999999999992222533999999999999999922224433499
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 6 | 5 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 3 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 4 | 4 | 3 | 5 | 6 | 7 | 5 | 6 | 7 | 4 | 5 | 4 | 3 | 3 | 3 | 4 | 3 | 5 | 4 | 3 | 4 | 4 |
| us-west-2 | 4 | 3 | 4 | 5 | 4 | 3 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 579 | 74% | 7.1 | 9 (12-31 01:14Z) |
| ap-northeast-1 apne1-az1 | 209 | 11% | 2.0 | 1 (12-31 01:14Z) |
| ap-northeast-1 apne1-az4 | 338 | 34% | 4.0 | 1 (12-30 23:12Z) |
| ap-northeast-2 apne2-az1 | 572 | 65% | 6.7 | 9 (12-31 01:14Z) |
| ap-northeast-2 apne2-az3 | 632 | 68% | 6.8 | 1 (12-30 13:13Z) |
| ap-northeast-2 apne2-az4 | 755 | 75% | 7.4 | 9 (12-31 01:14Z) |
| ap-south-1 aps1-az1 | 248 | 8% | 1.8 | 1 (12-30 13:13Z) |
| ap-south-1 aps1-az3 | 199 | 14% | 2.6 | 1 (12-30 17:12Z) |
| ap-southeast-2 apse2-az1 | 192 | 16% | 2.2 | 1 (12-31 01:14Z) |
| ap-southeast-2 apse2-az2 | 115 | 0% | 1.0 | 1 (12-31 01:14Z) |
| ap-southeast-3 apse3-az1 | 133 | 0% | 1.0 | 1 (12-29 17:12Z) |
| ap-southeast-3 apse3-az3 | 495 | 47% | 4.8 | 3 (12-31 00:30Z) |
| us-east-1 use1-az1 | 156 | 1% | 1.1 | 1 (12-30 19:12Z) |
| us-east-1 use1-az2 | 198 | 5% | 1.5 | 1 (12-30 23:12Z) |
| us-east-1 use1-az4 | 289 | 21% | 3.0 | 1 (12-30 18:15Z) |
| us-east-1 use1-az5 | 262 | 32% | 3.7 | 1 (12-30 23:12Z) |
| us-east-1 use1-az6 | 232 | 23% | 3.0 | 9 (12-30 22:13Z) |
| us-east-2 use2-az1 | 386 | 55% | 5.4 | 8 (12-31 00:30Z) |
| us-east-2 use2-az2 | 442 | 62% | 6.1 | 9 (12-31 01:14Z) |
| us-east-2 use2-az3 | 477 | 59% | 5.9 | 9 (12-31 01:14Z) |
| us-west-2 usw2-az1 | 335 | 44% | 4.8 | 9 (12-31 01:14Z) |
| us-west-2 usw2-az2 | 230 | 31% | 3.6 | 1 (12-31 01:14Z) |
| us-west-2 usw2-az3 | 365 | 34% | 3.9 | 9 (12-31 00:30Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 806 | 81% | 7.9 | 9 (12-31 01:14Z) |
| ap-northeast-1 | 806 | 77% | 7.3 | 9 (12-31 01:14Z) |
| ap-northeast-2 | 806 | 100% | 9.0 | 9 (12-31 01:14Z) |
| ap-south-1 | 806 | 47% | 5.0 | 1 (12-31 01:14Z) |
| ap-southeast-2 | 806 | 41% | 4.6 | 1 (12-31 01:14Z) |
| ap-southeast-3 | 806 | 32% | 3.6 | 1 (12-31 01:14Z) |
| us-east-1 | 806 | 81% | 7.2 | 9 (12-31 01:14Z) |
| us-east-2 | 806 | 76% | 7.2 | 9 (12-31 01:14Z) |
| us-west-2 | 806 | 65% | 6.5 | 9 (12-31 01:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999899999999999999999999996999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   191111999999999919999999999999999999999999899991
ap-southeast-3   845571778899998868988985844741157877566735779931
us-east-1        999999999999999999999999999999999999999997999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999999539999999999999999999999755999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 4 | 5 | 4 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 6 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 4 | 2 | 3 | 4 | 5 | 5 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 6 | 5 | 6 | 6 |
| us-west-2 | 6 | 6 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 536 | 90% | 8.4 | 9 (12-30 23:12Z) |
| ap-east-1 ape1-az2 | 464 | 91% | 8.5 | 9 (12-31 01:14Z) |
| ap-east-1 ape1-az3 | 522 | 92% | 8.5 | 9 (12-31 01:14Z) |
| ap-northeast-1 apne1-az1 | 321 | 97% | 8.8 | 9 (12-31 01:14Z) |
| ap-northeast-1 apne1-az2 | 342 | 92% | 8.5 | 9 (12-30 22:13Z) |
| ap-northeast-1 apne1-az4 | 403 | 99% | 8.9 | 9 (12-30 23:12Z) |
| ap-northeast-2 apne2-az1 | 561 | 100% | 9.0 | 9 (12-30 11:12Z) |
| ap-northeast-2 apne2-az2 | 160 | 90% | 8.4 | 9 (12-30 19:12Z) |
| ap-northeast-2 apne2-az3 | 579 | 100% | 9.0 | 9 (12-30 22:13Z) |
| ap-northeast-2 apne2-az4 | 486 | 90% | 8.4 | 9 (12-31 01:14Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 167 | 94% | 8.6 | 9 (12-31 00:30Z) |
| ap-southeast-2 apse2-az2 | 7 | 86% | 8.1 | 9 (12-30 17:12Z) |
| ap-southeast-2 apse2-az3 | 156 | 91% | 8.4 | 9 (12-31 00:30Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 100 | 55% | 6.1 | 9 (12-30 23:12Z) |
| us-east-1 use1-az1 | 63 | 73% | 7.0 | 9 (12-30 06:21Z) |
| us-east-1 use1-az2 | 212 | 99% | 8.9 | 9 (12-31 01:14Z) |
| us-east-1 use1-az4 | 236 | 92% | 8.5 | 9 (12-31 00:30Z) |
| us-east-1 use1-az5 | 202 | 99% | 8.9 | 9 (12-31 00:30Z) |
| us-east-1 use1-az6 | 235 | 95% | 8.6 | 9 (12-30 22:13Z) |
| us-east-2 use2-az1 | 321 | 98% | 8.9 | 9 (12-31 00:30Z) |
| us-east-2 use2-az2 | 328 | 99% | 8.9 | 9 (12-31 01:14Z) |
| us-east-2 use2-az3 | 362 | 97% | 8.8 | 9 (12-31 01:14Z) |
| us-west-2 usw2-az1 | 207 | 99% | 8.9 | 9 (12-31 01:14Z) |
| us-west-2 usw2-az2 | 191 | 94% | 8.6 | 9 (12-31 01:14Z) |
| us-west-2 usw2-az3 | 265 | 93% | 8.5 | 9 (12-31 01:14Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714800 | 2026-12-31T01:14:53Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.710500 | 2026-12-31T01:14:53Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.682300 | 2026-12-31T01:14:53Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.682900 | 2026-12-31T01:14:53Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.683000 | 2026-12-31T01:14:53Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.625400 | 2026-12-31T01:14:53Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.690800 | 2026-12-31T01:14:53Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.611300 | 2026-12-31T01:14:53Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.594200 | 2026-12-31T01:14:53Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.611000 | 2026-12-31T01:14:53Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.630700 | 2026-12-31T01:14:53Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-31T01:14:53Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.656000 | 2026-12-31T01:14:53Z |
| ap-south-1 | ap-south-1b | Windows | 0.337900 | 2026-12-31T01:14:53Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2026-12-31T01:14:53Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.498900 | 2026-12-31T01:14:53Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-31T01:14:53Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.362300 | 2026-12-31T01:14:53Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.521600 | 2026-12-31T01:14:53Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-31T01:14:53Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.775300 | 2026-12-31T01:14:53Z |
| us-east-1 | us-east-1b | Windows | 0.316800 | 2026-12-31T01:14:53Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.604600 | 2026-12-31T01:14:53Z |
| us-east-1 | us-east-1c | Windows | 0.289400 | 2026-12-31T01:14:53Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.556700 | 2026-12-31T01:14:53Z |
| us-east-1 | us-east-1d | Windows | 0.286100 | 2026-12-31T01:14:53Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.650300 | 2026-12-31T01:14:53Z |
| us-east-1 | us-east-1f | Windows | 0.285900 | 2026-12-31T01:14:53Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.588000 | 2026-12-31T01:14:53Z |
| us-east-2 | us-east-2a | Windows | 0.536800 | 2026-12-31T01:14:53Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.555700 | 2026-12-31T01:14:53Z |
| us-east-2 | us-east-2b | Windows | 0.548000 | 2026-12-31T01:14:53Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.491700 | 2026-12-31T01:14:53Z |
| us-east-2 | us-east-2c | Windows | 0.531200 | 2026-12-31T01:14:53Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.496900 | 2026-12-31T01:14:53Z |
| us-west-2 | us-west-2a | Windows | 0.299200 | 2026-12-31T01:14:53Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.593500 | 2026-12-31T01:14:53Z |
| us-west-2 | us-west-2b | Windows | 0.301400 | 2026-12-31T01:14:53Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.489200 | 2026-12-31T01:14:53Z |
| us-west-2 | us-west-2c | Windows | 0.308200 | 2026-12-31T01:14:53Z |
