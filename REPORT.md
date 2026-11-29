# Spot placement score log

Generated 2026-11-29 05:14 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 610 | 47% | 5.0 | 9 (11-29 05:14Z) |
| ap-northeast-1 | 610 | 20% | 3.0 | 9 (11-29 05:14Z) |
| ap-northeast-2 | 610 | 68% | 6.9 | 9 (11-29 05:14Z) |
| ap-south-1 | 610 | 5% | 1.8 | 9 (11-29 05:14Z) |
| ap-southeast-2 | 610 | 2% | 1.2 | 9 (11-29 05:14Z) |
| ap-southeast-3 | 610 | 23% | 3.1 | 8 (11-29 05:14Z) |
| us-east-1 | 610 | 13% | 2.8 | 3 (11-29 05:14Z) |
| us-east-2 | 610 | 28% | 3.5 | 8 (11-29 05:14Z) |
| us-west-2 | 610 | 12% | 2.3 | 9 (11-29 05:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111111911111111191191111119999999999999999999
ap-northeast-1   211111191211161999111112212123399999199999999999
ap-northeast-2   119999911911999899999911115119211199999999999999
ap-south-1       122111121222111111111111111111111211199899999999
ap-southeast-2   111111111111111121111111111112559113247586164599
ap-southeast-3   111111111111111111111113111138668783268889998448
us-east-1        455444535434334333333444333423345244444322333233
us-east-2        111119111111111111111111111114227222222222223218
us-west-2        112121123211333397997999911299999991113991999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 7 | 4 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 8 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 1 | 1 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 2 | 5 | 5 | 6 | 4 | 5 | 6 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 2 | 3 | 3 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 187 | 5% | 1.5 | 1 (11-28 18:15Z) |
| ap-east-1 ape1-az2 | 426 | 67% | 6.7 | 9 (11-29 05:14Z) |
| ap-northeast-1 apne1-az1 | 160 | 12% | 2.1 | 6 (11-29 04:17Z) |
| ap-northeast-1 apne1-az4 | 295 | 33% | 3.9 | 9 (11-29 05:14Z) |
| ap-northeast-2 apne2-az1 | 492 | 64% | 6.6 | 9 (11-29 05:14Z) |
| ap-northeast-2 apne2-az3 | 547 | 68% | 6.9 | 9 (11-29 05:14Z) |
| ap-northeast-2 apne2-az4 | 575 | 71% | 7.1 | 9 (11-29 05:14Z) |
| ap-south-1 aps1-az1 | 195 | 7% | 1.7 | 9 (11-29 05:14Z) |
| ap-south-1 aps1-az3 | 179 | 11% | 2.5 | 8 (11-29 03:17Z) |
| ap-southeast-2 apse2-az1 | 140 | 8% | 1.6 | 9 (11-29 05:14Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 112 | 0% | 1.0 | 1 (11-28 18:15Z) |
| ap-southeast-3 apse3-az3 | 361 | 38% | 4.3 | 8 (11-29 05:14Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 158 | 3% | 1.3 | 1 (11-28 13:12Z) |
| us-east-1 use1-az4 | 220 | 17% | 2.7 | 2 (11-28 21:12Z) |
| us-east-1 use1-az5 | 192 | 22% | 2.9 | 1 (11-28 07:14Z) |
| us-east-1 use1-az6 | 164 | 19% | 2.7 | 1 (11-28 23:12Z) |
| us-east-2 use2-az1 | 253 | 41% | 4.5 | 1 (11-28 15:12Z) |
| us-east-2 use2-az2 | 299 | 49% | 5.1 | 1 (11-28 18:15Z) |
| us-east-2 use2-az3 | 319 | 47% | 5.0 | 2 (11-28 14:12Z) |
| us-west-2 usw2-az1 | 207 | 29% | 3.5 | 9 (11-29 05:14Z) |
| us-west-2 usw2-az2 | 148 | 16% | 2.4 | 6 (11-28 15:12Z) |
| us-west-2 usw2-az3 | 244 | 20% | 2.9 | 9 (11-29 05:14Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 610 | 75% | 7.5 | 9 (11-29 05:14Z) |
| ap-northeast-1 | 610 | 74% | 7.1 | 9 (11-29 05:14Z) |
| ap-northeast-2 | 610 | 100% | 9.0 | 9 (11-29 05:14Z) |
| ap-south-1 | 610 | 58% | 5.9 | 9 (11-29 05:14Z) |
| ap-southeast-2 | 610 | 32% | 4.0 | 9 (11-29 05:14Z) |
| ap-southeast-3 | 610 | 23% | 3.1 | 8 (11-29 05:14Z) |
| us-east-1 | 610 | 75% | 6.7 | 9 (11-29 05:14Z) |
| us-east-2 | 610 | 68% | 6.6 | 9 (11-29 05:14Z) |
| us-west-2 | 610 | 55% | 5.9 | 9 (11-29 05:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999291991992999999999999999999999999999999999999
ap-northeast-2   999999999992999999999999999999999999999999999999
ap-south-1       122141151292999999999919681111112413999999999999
ap-southeast-2   919191911991999999999999999999999999999999999999
ap-southeast-3   111111111111111111111113111138668783268889998448
us-east-1        998788878898778878789999999999999999999999999999
us-east-2        493999339929221222111299999999999999995559998579
us-west-2        995969949999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 4 | 4 | 5 | 5 | 5 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 6 | 6 | 5 | 4 | 3 | 3 | 3 | 3 | 3 | 5 | 4 | 5 | 5 | 5 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 5 | 5 | 5 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 6 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 5 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 6 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 5 | 5 | 6 | 6 | 5 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 401 | 87% | 8.2 | 9 (11-29 05:14Z) |
| ap-east-1 ape1-az2 | 353 | 88% | 8.3 | 9 (11-29 04:17Z) |
| ap-east-1 ape1-az3 | 388 | 89% | 8.3 | 9 (11-29 05:14Z) |
| ap-northeast-1 apne1-az1 | 244 | 95% | 8.7 | 9 (11-29 00:38Z) |
| ap-northeast-1 apne1-az2 | 229 | 88% | 8.3 | 9 (11-29 04:17Z) |
| ap-northeast-1 apne1-az4 | 321 | 99% | 8.9 | 9 (11-29 05:14Z) |
| ap-northeast-2 apne2-az1 | 480 | 100% | 9.0 | 9 (11-29 04:17Z) |
| ap-northeast-2 apne2-az2 | 131 | 88% | 8.2 | 9 (11-28 02:18Z) |
| ap-northeast-2 apne2-az3 | 506 | 100% | 9.0 | 9 (11-29 05:14Z) |
| ap-northeast-2 apne2-az4 | 392 | 88% | 8.3 | 9 (11-29 00:38Z) |
| ap-south-1 aps1-az1 | 192 | 89% | 8.3 | 9 (11-29 03:17Z) |
| ap-south-1 aps1-az2 | 196 | 81% | 7.8 | 9 (11-29 05:14Z) |
| ap-south-1 aps1-az3 | 217 | 90% | 8.4 | 9 (11-29 05:14Z) |
| ap-southeast-2 apse2-az1 | 96 | 90% | 8.3 | 9 (11-29 02:19Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 113 | 88% | 8.2 | 9 (11-29 00:38Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 38 | 61% | 6.1 | 9 (11-28 22:12Z) |
| us-east-1 use1-az2 | 142 | 99% | 9.0 | 9 (11-29 05:14Z) |
| us-east-1 use1-az4 | 172 | 90% | 8.3 | 9 (11-29 00:38Z) |
| us-east-1 use1-az5 | 122 | 98% | 8.9 | 9 (11-29 04:17Z) |
| us-east-1 use1-az6 | 162 | 94% | 8.6 | 9 (11-29 05:14Z) |
| us-east-2 use2-az1 | 216 | 99% | 8.9 | 9 (11-28 14:12Z) |
| us-east-2 use2-az2 | 230 | 99% | 8.9 | 9 (11-28 23:12Z) |
| us-east-2 use2-az3 | 263 | 97% | 8.8 | 9 (11-29 05:14Z) |
| us-west-2 usw2-az1 | 124 | 98% | 8.9 | 9 (11-29 04:17Z) |
| us-west-2 usw2-az2 | 120 | 92% | 8.5 | 9 (11-29 05:14Z) |
| us-west-2 usw2-az3 | 172 | 90% | 8.3 | 9 (11-29 00:38Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.715300 | 2026-11-29T05:14:39Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-29T05:14:39Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.732900 | 2026-11-29T05:14:39Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-29T05:14:39Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.620700 | 2026-11-29T05:14:39Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-29T05:14:39Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.628800 | 2026-11-29T05:14:39Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-29T05:14:39Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.618800 | 2026-11-29T05:14:39Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-29T05:14:39Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.712900 | 2026-11-29T05:14:39Z |
| ap-south-1 | ap-south-1a | Windows | 0.383100 | 2026-11-29T05:14:39Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.675000 | 2026-11-29T05:14:39Z |
| ap-south-1 | ap-south-1b | Windows | 0.394400 | 2026-11-29T05:14:39Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.702600 | 2026-11-29T05:14:39Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.497500 | 2026-11-29T05:14:39Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.584100 | 2026-11-29T05:14:39Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.512300 | 2026-11-29T05:14:39Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.782200 | 2026-11-29T05:14:39Z |
| us-east-1 | us-east-1a | Windows | 0.284800 | 2026-11-29T05:14:39Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.927600 | 2026-11-29T05:14:39Z |
| us-east-1 | us-east-1b | Windows | 0.355000 | 2026-11-29T05:14:39Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.897100 | 2026-11-29T05:14:39Z |
| us-east-1 | us-east-1c | Windows | 0.289000 | 2026-11-29T05:14:39Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.883400 | 2026-11-29T05:14:39Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-29T05:14:39Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.887700 | 2026-11-29T05:14:39Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-29T05:14:39Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.548700 | 2026-11-29T05:14:39Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-29T05:14:39Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.560100 | 2026-11-29T05:14:39Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-29T05:14:39Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.550900 | 2026-11-29T05:14:39Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-29T05:14:39Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.659000 | 2026-11-29T05:14:39Z |
| us-west-2 | us-west-2a | Windows | 0.290600 | 2026-11-29T05:14:39Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.905500 | 2026-11-29T05:14:39Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-29T05:14:39Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.553200 | 2026-11-29T05:14:39Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-29T05:14:39Z |
