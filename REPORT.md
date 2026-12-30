# Spot placement score log

Generated 2026-12-30 16:14 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 797 | 53% | 5.4 | 9 (12-30 16:14Z) |
| ap-northeast-1 | 797 | 18% | 2.9 | 2 (12-30 16:14Z) |
| ap-northeast-2 | 797 | 72% | 7.1 | 9 (12-30 16:14Z) |
| ap-south-1 | 797 | 5% | 1.7 | 1 (12-30 16:14Z) |
| ap-southeast-2 | 797 | 5% | 1.3 | 1 (12-30 16:14Z) |
| ap-southeast-3 | 797 | 31% | 3.5 | 6 (12-30 16:14Z) |
| us-east-1 | 797 | 17% | 3.1 | 1 (12-30 16:14Z) |
| us-east-2 | 797 | 38% | 4.3 | 9 (12-30 16:14Z) |
| us-west-2 | 797 | 23% | 3.2 | 2 (12-30 16:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222222222222222222221112
ap-northeast-2   999999999999945676899999999999999898721256987999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111112111111111111118611111111111111111111111111
ap-southeast-3   988999998845571778899998868988985844841157877566
us-east-1        993999999999992222223222222222221111991112221111
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        849999999699999999999992222533999999999999999922
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 6 | 5 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 4 | 4 | 3 | 5 | 6 | 7 | 5 | 6 | 7 | 4 | 5 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 4 |
| us-west-2 | 3 | 3 | 4 | 5 | 4 | 3 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 570 | 73% | 7.1 | 9 (12-30 16:14Z) |
| ap-northeast-1 apne1-az1 | 205 | 11% | 2.0 | 1 (12-30 16:14Z) |
| ap-northeast-1 apne1-az4 | 335 | 35% | 4.0 | 1 (12-29 22:12Z) |
| ap-northeast-2 apne2-az1 | 568 | 65% | 6.7 | 1 (12-30 16:14Z) |
| ap-northeast-2 apne2-az3 | 632 | 68% | 6.8 | 1 (12-30 13:13Z) |
| ap-northeast-2 apne2-az4 | 746 | 75% | 7.3 | 9 (12-30 16:14Z) |
| ap-south-1 aps1-az1 | 248 | 8% | 1.8 | 1 (12-30 13:13Z) |
| ap-south-1 aps1-az3 | 198 | 14% | 2.6 | 1 (12-30 12:18Z) |
| ap-southeast-2 apse2-az1 | 188 | 16% | 2.2 | 1 (12-30 16:14Z) |
| ap-southeast-2 apse2-az2 | 111 | 0% | 1.0 | 1 (12-30 15:13Z) |
| ap-southeast-3 apse3-az1 | 133 | 0% | 1.0 | 1 (12-29 17:12Z) |
| ap-southeast-3 apse3-az3 | 487 | 47% | 4.8 | 6 (12-30 16:14Z) |
| us-east-1 use1-az1 | 154 | 1% | 1.1 | 1 (12-30 15:13Z) |
| us-east-1 use1-az2 | 196 | 5% | 1.5 | 1 (12-30 07:14Z) |
| us-east-1 use1-az4 | 288 | 21% | 3.0 | 1 (12-30 15:13Z) |
| us-east-1 use1-az5 | 257 | 32% | 3.6 | 1 (12-30 16:14Z) |
| us-east-1 use1-az6 | 229 | 23% | 3.0 | 1 (12-30 13:13Z) |
| us-east-2 use2-az1 | 385 | 55% | 5.4 | 9 (12-30 09:14Z) |
| us-east-2 use2-az2 | 433 | 61% | 6.0 | 9 (12-30 16:14Z) |
| us-east-2 use2-az3 | 468 | 58% | 5.8 | 9 (12-30 16:14Z) |
| us-west-2 usw2-az1 | 330 | 45% | 4.8 | 9 (12-30 14:15Z) |
| us-west-2 usw2-az2 | 225 | 32% | 3.6 | 1 (12-30 16:14Z) |
| us-west-2 usw2-az3 | 363 | 34% | 3.9 | 3 (12-30 14:15Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 797 | 81% | 7.8 | 9 (12-30 16:14Z) |
| ap-northeast-1 | 797 | 76% | 7.3 | 9 (12-30 16:14Z) |
| ap-northeast-2 | 797 | 100% | 9.0 | 9 (12-30 16:14Z) |
| ap-south-1 | 797 | 47% | 5.0 | 1 (12-30 16:14Z) |
| ap-southeast-2 | 797 | 40% | 4.5 | 9 (12-30 16:14Z) |
| ap-southeast-3 | 797 | 31% | 3.5 | 6 (12-30 16:14Z) |
| us-east-1 | 797 | 81% | 7.2 | 9 (12-30 16:14Z) |
| us-east-2 | 797 | 75% | 7.2 | 9 (12-30 16:14Z) |
| us-west-2 | 797 | 64% | 6.5 | 9 (12-30 16:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999899999999999999999999996999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111132111191111999999999919999999999999999999999
ap-southeast-3   988999998845571778899998868988985844741157877566
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999999999999999539999999999999999999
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
| ap-east-1 ape1-az1 | 530 | 90% | 8.4 | 9 (12-30 16:14Z) |
| ap-east-1 ape1-az2 | 460 | 91% | 8.5 | 9 (12-30 15:13Z) |
| ap-east-1 ape1-az3 | 515 | 91% | 8.5 | 9 (12-30 16:14Z) |
| ap-northeast-1 apne1-az1 | 314 | 96% | 8.8 | 9 (12-30 16:14Z) |
| ap-northeast-1 apne1-az2 | 338 | 92% | 8.5 | 9 (12-30 16:14Z) |
| ap-northeast-1 apne1-az4 | 397 | 99% | 8.9 | 9 (12-30 16:14Z) |
| ap-northeast-2 apne2-az1 | 561 | 100% | 9.0 | 9 (12-30 11:12Z) |
| ap-northeast-2 apne2-az2 | 159 | 90% | 8.4 | 9 (12-30 04:16Z) |
| ap-northeast-2 apne2-az3 | 576 | 100% | 9.0 | 9 (12-30 15:13Z) |
| ap-northeast-2 apne2-az4 | 479 | 90% | 8.4 | 9 (12-30 16:14Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 165 | 94% | 8.6 | 9 (12-30 15:13Z) |
| ap-southeast-2 apse2-az2 | 6 | 83% | 8.0 | 9 (12-28 12:19Z) |
| ap-southeast-2 apse2-az3 | 152 | 91% | 8.4 | 9 (12-30 16:14Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 98 | 54% | 6.0 | 9 (12-29 23:12Z) |
| us-east-1 use1-az1 | 63 | 73% | 7.0 | 9 (12-30 06:21Z) |
| us-east-1 use1-az2 | 209 | 99% | 8.9 | 9 (12-30 14:15Z) |
| us-east-1 use1-az4 | 232 | 92% | 8.4 | 9 (12-30 13:13Z) |
| us-east-1 use1-az5 | 200 | 99% | 8.9 | 9 (12-30 15:13Z) |
| us-east-1 use1-az6 | 232 | 95% | 8.6 | 9 (12-30 10:13Z) |
| us-east-2 use2-az1 | 317 | 98% | 8.9 | 9 (12-30 16:14Z) |
| us-east-2 use2-az2 | 325 | 99% | 8.9 | 9 (12-30 15:13Z) |
| us-east-2 use2-az3 | 354 | 97% | 8.8 | 9 (12-30 16:14Z) |
| us-west-2 usw2-az1 | 205 | 99% | 8.9 | 9 (12-30 12:18Z) |
| us-west-2 usw2-az2 | 187 | 94% | 8.6 | 9 (12-30 14:15Z) |
| us-west-2 usw2-az3 | 262 | 93% | 8.5 | 9 (12-30 16:14Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.715900 | 2026-12-30T16:14:47Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.713100 | 2026-12-30T16:14:47Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.686900 | 2026-12-30T16:14:47Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.687500 | 2026-12-30T16:14:47Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.678900 | 2026-12-30T16:14:47Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.633300 | 2026-12-30T16:14:47Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.684800 | 2026-12-30T16:14:47Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.617900 | 2026-12-30T16:14:47Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.595500 | 2026-12-30T16:14:47Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.615200 | 2026-12-30T16:14:47Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.625900 | 2026-12-30T16:14:47Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-30T16:14:47Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.650100 | 2026-12-30T16:14:47Z |
| ap-south-1 | ap-south-1b | Windows | 0.338600 | 2026-12-30T16:14:47Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611500 | 2026-12-30T16:14:47Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.492400 | 2026-12-30T16:14:47Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-30T16:14:47Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.364700 | 2026-12-30T16:14:47Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.525500 | 2026-12-30T16:14:47Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-30T16:14:47Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.781300 | 2026-12-30T16:14:47Z |
| us-east-1 | us-east-1b | Windows | 0.318800 | 2026-12-30T16:14:47Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.609100 | 2026-12-30T16:14:47Z |
| us-east-1 | us-east-1c | Windows | 0.289600 | 2026-12-30T16:14:47Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.558900 | 2026-12-30T16:14:47Z |
| us-east-1 | us-east-1d | Windows | 0.286100 | 2026-12-30T16:14:47Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.653300 | 2026-12-30T16:14:47Z |
| us-east-1 | us-east-1f | Windows | 0.285900 | 2026-12-30T16:14:47Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.588900 | 2026-12-30T16:14:47Z |
| us-east-2 | us-east-2a | Windows | 0.541600 | 2026-12-30T16:14:47Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.556500 | 2026-12-30T16:14:47Z |
| us-east-2 | us-east-2b | Windows | 0.550500 | 2026-12-30T16:14:47Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.493900 | 2026-12-30T16:14:47Z |
| us-east-2 | us-east-2c | Windows | 0.533800 | 2026-12-30T16:14:47Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.496700 | 2026-12-30T16:14:47Z |
| us-west-2 | us-west-2a | Windows | 0.299100 | 2026-12-30T16:14:47Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.593600 | 2026-12-30T16:14:47Z |
| us-west-2 | us-west-2b | Windows | 0.299900 | 2026-12-30T16:14:47Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.488900 | 2026-12-30T16:14:47Z |
| us-west-2 | us-west-2c | Windows | 0.307300 | 2026-12-30T16:14:47Z |
