# Spot placement score log

Generated 2026-12-30 22:13 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 803 | 53% | 5.5 | 9 (12-30 22:13Z) |
| ap-northeast-1 | 803 | 18% | 2.9 | 2 (12-30 22:13Z) |
| ap-northeast-2 | 803 | 72% | 7.1 | 9 (12-30 22:13Z) |
| ap-south-1 | 803 | 5% | 1.7 | 1 (12-30 22:13Z) |
| ap-southeast-2 | 803 | 5% | 1.3 | 1 (12-30 22:13Z) |
| ap-southeast-3 | 803 | 32% | 3.6 | 9 (12-30 22:13Z) |
| us-east-1 | 803 | 17% | 3.1 | 9 (12-30 22:13Z) |
| us-east-2 | 803 | 38% | 4.3 | 9 (12-30 22:13Z) |
| us-west-2 | 803 | 23% | 3.2 | 3 (12-30 22:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222222222222221112222222
ap-northeast-2   999999945676899999999999999898721256987999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111111111111118611111111111111111111111111111111
ap-southeast-3   998845571778899998868988985844841157877566735779
us-east-1        999999992222223222222222221111991112221111111599
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999699999999999992222533999999999999999922224433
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
| us-west-2 | 3 | 3 | 4 | 5 | 4 | 3 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 576 | 73% | 7.1 | 9 (12-30 22:13Z) |
| ap-northeast-1 apne1-az1 | 208 | 11% | 2.0 | 1 (12-30 21:12Z) |
| ap-northeast-1 apne1-az4 | 337 | 34% | 4.0 | 1 (12-30 22:13Z) |
| ap-northeast-2 apne2-az1 | 569 | 65% | 6.7 | 4 (12-30 22:13Z) |
| ap-northeast-2 apne2-az3 | 632 | 68% | 6.8 | 1 (12-30 13:13Z) |
| ap-northeast-2 apne2-az4 | 752 | 75% | 7.4 | 5 (12-30 22:13Z) |
| ap-south-1 aps1-az1 | 248 | 8% | 1.8 | 1 (12-30 13:13Z) |
| ap-south-1 aps1-az3 | 199 | 14% | 2.6 | 1 (12-30 17:12Z) |
| ap-southeast-2 apse2-az1 | 190 | 16% | 2.2 | 1 (12-30 21:12Z) |
| ap-southeast-2 apse2-az2 | 114 | 0% | 1.0 | 1 (12-30 19:12Z) |
| ap-southeast-3 apse3-az1 | 133 | 0% | 1.0 | 1 (12-29 17:12Z) |
| ap-southeast-3 apse3-az3 | 493 | 47% | 4.8 | 9 (12-30 22:13Z) |
| us-east-1 use1-az1 | 156 | 1% | 1.1 | 1 (12-30 19:12Z) |
| us-east-1 use1-az2 | 197 | 5% | 1.5 | 1 (12-30 20:13Z) |
| us-east-1 use1-az4 | 289 | 21% | 3.0 | 1 (12-30 18:15Z) |
| us-east-1 use1-az5 | 261 | 33% | 3.7 | 9 (12-30 22:13Z) |
| us-east-1 use1-az6 | 232 | 23% | 3.0 | 9 (12-30 22:13Z) |
| us-east-2 use2-az1 | 385 | 55% | 5.4 | 9 (12-30 09:14Z) |
| us-east-2 use2-az2 | 439 | 61% | 6.0 | 9 (12-30 22:13Z) |
| us-east-2 use2-az3 | 474 | 58% | 5.9 | 9 (12-30 22:13Z) |
| us-west-2 usw2-az1 | 333 | 44% | 4.8 | 1 (12-30 22:13Z) |
| us-west-2 usw2-az2 | 228 | 31% | 3.6 | 1 (12-30 21:12Z) |
| us-west-2 usw2-az3 | 364 | 34% | 3.9 | 1 (12-30 20:13Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 803 | 81% | 7.9 | 9 (12-30 22:13Z) |
| ap-northeast-1 | 803 | 76% | 7.3 | 9 (12-30 22:13Z) |
| ap-northeast-2 | 803 | 100% | 9.0 | 9 (12-30 22:13Z) |
| ap-south-1 | 803 | 47% | 5.0 | 1 (12-30 22:13Z) |
| ap-southeast-2 | 803 | 41% | 4.6 | 9 (12-30 22:13Z) |
| ap-southeast-3 | 803 | 32% | 3.5 | 9 (12-30 22:13Z) |
| us-east-1 | 803 | 81% | 7.2 | 9 (12-30 22:13Z) |
| us-east-2 | 803 | 76% | 7.2 | 9 (12-30 22:13Z) |
| us-west-2 | 803 | 65% | 6.5 | 5 (12-30 22:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999899999999999999999999996999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111191111999999999919999999999999999999999999899
ap-southeast-3   998845571778899998868988985844741157877566735779
us-east-1        999999999999999999999999999999999999999999997999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999999999539999999999999999999999755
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
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 535 | 90% | 8.4 | 9 (12-30 21:12Z) |
| ap-east-1 ape1-az2 | 462 | 91% | 8.5 | 9 (12-30 22:13Z) |
| ap-east-1 ape1-az3 | 521 | 92% | 8.5 | 9 (12-30 22:13Z) |
| ap-northeast-1 apne1-az1 | 318 | 97% | 8.8 | 9 (12-30 20:13Z) |
| ap-northeast-1 apne1-az2 | 342 | 92% | 8.5 | 9 (12-30 22:13Z) |
| ap-northeast-1 apne1-az4 | 402 | 99% | 8.9 | 9 (12-30 21:12Z) |
| ap-northeast-2 apne2-az1 | 561 | 100% | 9.0 | 9 (12-30 11:12Z) |
| ap-northeast-2 apne2-az2 | 160 | 90% | 8.4 | 9 (12-30 19:12Z) |
| ap-northeast-2 apne2-az3 | 579 | 100% | 9.0 | 9 (12-30 22:13Z) |
| ap-northeast-2 apne2-az4 | 484 | 90% | 8.4 | 9 (12-30 21:12Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 165 | 94% | 8.6 | 9 (12-30 15:13Z) |
| ap-southeast-2 apse2-az2 | 7 | 86% | 8.1 | 9 (12-30 17:12Z) |
| ap-southeast-2 apse2-az3 | 154 | 91% | 8.4 | 9 (12-30 18:15Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 99 | 55% | 6.1 | 9 (12-30 22:13Z) |
| us-east-1 use1-az1 | 63 | 73% | 7.0 | 9 (12-30 06:21Z) |
| us-east-1 use1-az2 | 211 | 99% | 8.9 | 9 (12-30 22:13Z) |
| us-east-1 use1-az4 | 235 | 92% | 8.5 | 9 (12-30 22:13Z) |
| us-east-1 use1-az5 | 201 | 99% | 8.9 | 9 (12-30 20:13Z) |
| us-east-1 use1-az6 | 235 | 95% | 8.6 | 9 (12-30 22:13Z) |
| us-east-2 use2-az1 | 320 | 98% | 8.9 | 9 (12-30 22:13Z) |
| us-east-2 use2-az2 | 325 | 99% | 8.9 | 9 (12-30 15:13Z) |
| us-east-2 use2-az3 | 360 | 97% | 8.8 | 9 (12-30 22:13Z) |
| us-west-2 usw2-az1 | 205 | 99% | 8.9 | 9 (12-30 12:18Z) |
| us-west-2 usw2-az2 | 190 | 94% | 8.6 | 9 (12-30 19:12Z) |
| us-west-2 usw2-az3 | 262 | 93% | 8.5 | 9 (12-30 16:14Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714800 | 2026-12-30T22:13:07Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.710500 | 2026-12-30T22:13:07Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.682300 | 2026-12-30T22:13:07Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.685500 | 2026-12-30T22:13:07Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.683000 | 2026-12-30T22:13:07Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.625400 | 2026-12-30T22:13:07Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.690800 | 2026-12-30T22:13:07Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.615000 | 2026-12-30T22:13:07Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.594200 | 2026-12-30T22:13:07Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.611000 | 2026-12-30T22:13:07Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.625900 | 2026-12-30T22:13:07Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-30T22:13:07Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.656000 | 2026-12-30T22:13:07Z |
| ap-south-1 | ap-south-1b | Windows | 0.337900 | 2026-12-30T22:13:07Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2026-12-30T22:13:07Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.496800 | 2026-12-30T22:13:07Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-30T22:13:07Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.362300 | 2026-12-30T22:13:07Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.525200 | 2026-12-30T22:13:07Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-30T22:13:07Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.775300 | 2026-12-30T22:13:07Z |
| us-east-1 | us-east-1b | Windows | 0.317500 | 2026-12-30T22:13:07Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.604600 | 2026-12-30T22:13:07Z |
| us-east-1 | us-east-1c | Windows | 0.289500 | 2026-12-30T22:13:07Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.556700 | 2026-12-30T22:13:07Z |
| us-east-1 | us-east-1d | Windows | 0.286100 | 2026-12-30T22:13:07Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.650500 | 2026-12-30T22:13:07Z |
| us-east-1 | us-east-1f | Windows | 0.285900 | 2026-12-30T22:13:07Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.588000 | 2026-12-30T22:13:07Z |
| us-east-2 | us-east-2a | Windows | 0.540000 | 2026-12-30T22:13:07Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.555700 | 2026-12-30T22:13:07Z |
| us-east-2 | us-east-2b | Windows | 0.548000 | 2026-12-30T22:13:07Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.493700 | 2026-12-30T22:13:07Z |
| us-east-2 | us-east-2c | Windows | 0.533800 | 2026-12-30T22:13:07Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.496900 | 2026-12-30T22:13:07Z |
| us-west-2 | us-west-2a | Windows | 0.299200 | 2026-12-30T22:13:07Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.593500 | 2026-12-30T22:13:07Z |
| us-west-2 | us-west-2b | Windows | 0.300200 | 2026-12-30T22:13:07Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.489200 | 2026-12-30T22:13:07Z |
| us-west-2 | us-west-2c | Windows | 0.308200 | 2026-12-30T22:13:07Z |
