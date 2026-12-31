# Spot placement score log

Generated 2026-12-31 20:13 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 825 | 54% | 5.6 | 9 (12-31 20:13Z) |
| ap-northeast-1 | 825 | 17% | 2.8 | 2 (12-31 20:13Z) |
| ap-northeast-2 | 825 | 73% | 7.2 | 9 (12-31 20:13Z) |
| ap-south-1 | 825 | 5% | 1.7 | 1 (12-31 20:13Z) |
| ap-southeast-2 | 825 | 5% | 1.3 | 1 (12-31 20:13Z) |
| ap-southeast-3 | 825 | 32% | 3.5 | 4 (12-31 20:13Z) |
| us-east-1 | 825 | 18% | 3.1 | 1 (12-31 20:13Z) |
| us-east-2 | 825 | 40% | 4.4 | 9 (12-31 20:13Z) |
| us-west-2 | 825 | 24% | 3.3 | 9 (12-31 20:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222211122222222222222222222222222222
ap-northeast-2   999998987212569879999999999999999987999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111111111111111111111111111111111111111141111111
ap-southeast-3   889858448411578775667357799311111111314112562564
us-east-1        222211119911122211111115991239999991111999911111
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        339999999999999999222244334991999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 6 | 5 | 5 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 3 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 3 | 3 | 3 | 5 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 3 | 4 | 3 | 4 | 3 | 2 | 2 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 5 | 4 | 4 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 5 | 4 | 3 | 4 | 4 | 4 | 4 | 5 | 4 | 3 | 4 | 4 |
| us-west-2 | 4 | 3 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 598 | 74% | 7.2 | 9 (12-31 20:13Z) |
| ap-northeast-1 apne1-az1 | 210 | 10% | 2.0 | 1 (12-31 08:17Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 586 | 66% | 6.7 | 9 (12-31 20:13Z) |
| ap-northeast-2 apne2-az3 | 639 | 68% | 6.8 | 8 (12-31 20:13Z) |
| ap-northeast-2 apne2-az4 | 773 | 76% | 7.4 | 9 (12-31 20:13Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 200 | 14% | 2.6 | 1 (12-31 10:13Z) |
| ap-southeast-2 apse2-az1 | 195 | 15% | 2.2 | 1 (12-31 19:11Z) |
| ap-southeast-2 apse2-az2 | 115 | 0% | 1.0 | 1 (12-31 01:14Z) |
| ap-southeast-3 apse3-az1 | 134 | 0% | 1.0 | 1 (12-31 17:12Z) |
| ap-southeast-3 apse3-az3 | 504 | 47% | 4.8 | 4 (12-31 20:13Z) |
| us-east-1 use1-az1 | 158 | 1% | 1.1 | 1 (12-31 08:17Z) |
| us-east-1 use1-az2 | 201 | 5% | 1.5 | 9 (12-31 14:14Z) |
| us-east-1 use1-az4 | 295 | 22% | 3.1 | 9 (12-31 14:14Z) |
| us-east-1 use1-az5 | 272 | 35% | 3.8 | 1 (12-31 18:15Z) |
| us-east-1 use1-az6 | 239 | 25% | 3.1 | 1 (12-31 17:12Z) |
| us-east-2 use2-az1 | 396 | 55% | 5.5 | 6 (12-31 20:13Z) |
| us-east-2 use2-az2 | 461 | 63% | 6.2 | 9 (12-31 20:13Z) |
| us-east-2 use2-az3 | 496 | 60% | 6.0 | 9 (12-31 20:13Z) |
| us-west-2 usw2-az1 | 348 | 46% | 4.9 | 9 (12-31 20:13Z) |
| us-west-2 usw2-az2 | 241 | 34% | 3.8 | 9 (12-31 19:11Z) |
| us-west-2 usw2-az3 | 380 | 37% | 4.1 | 9 (12-31 20:13Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 825 | 81% | 7.9 | 9 (12-31 20:13Z) |
| ap-northeast-1 | 825 | 77% | 7.4 | 9 (12-31 20:13Z) |
| ap-northeast-2 | 825 | 100% | 9.0 | 9 (12-31 20:13Z) |
| ap-south-1 | 825 | 45% | 4.9 | 1 (12-31 20:13Z) |
| ap-southeast-2 | 825 | 42% | 4.7 | 9 (12-31 20:13Z) |
| ap-southeast-3 | 825 | 32% | 3.5 | 4 (12-31 20:13Z) |
| us-east-1 | 825 | 81% | 7.3 | 9 (12-31 20:13Z) |
| us-east-2 | 825 | 76% | 7.2 | 9 (12-31 20:13Z) |
| us-west-2 | 825 | 66% | 6.5 | 9 (12-31 20:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999969999999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   999999999999999999999998999912999999996999999999
ap-southeast-3   889858447411578775667357799311111111314112562564
us-east-1        999999999999999999999979999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        399999999999999999999997559997999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 9 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 4 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 4 | 6 | 6 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 4 | 5 | 5 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 7 | 6 | 5 | 6 | 6 |
| us-west-2 | 6 | 6 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 8 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 545 | 90% | 8.4 | 9 (12-31 20:13Z) |
| ap-east-1 ape1-az2 | 475 | 91% | 8.5 | 9 (12-31 18:15Z) |
| ap-east-1 ape1-az3 | 533 | 92% | 8.5 | 9 (12-31 20:13Z) |
| ap-northeast-1 apne1-az1 | 330 | 97% | 8.8 | 9 (12-31 20:13Z) |
| ap-northeast-1 apne1-az2 | 352 | 92% | 8.5 | 9 (12-31 18:15Z) |
| ap-northeast-1 apne1-az4 | 414 | 99% | 8.9 | 9 (12-31 20:13Z) |
| ap-northeast-2 apne2-az1 | 564 | 100% | 9.0 | 9 (12-31 17:12Z) |
| ap-northeast-2 apne2-az2 | 161 | 90% | 8.4 | 9 (12-31 15:12Z) |
| ap-northeast-2 apne2-az3 | 584 | 100% | 9.0 | 9 (12-31 20:13Z) |
| ap-northeast-2 apne2-az4 | 496 | 91% | 8.4 | 9 (12-31 20:13Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 171 | 94% | 8.6 | 9 (12-31 17:12Z) |
| ap-southeast-2 apse2-az2 | 7 | 86% | 8.1 | 9 (12-30 17:12Z) |
| ap-southeast-2 apse2-az3 | 164 | 91% | 8.5 | 9 (12-31 19:11Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 100 | 55% | 6.1 | 9 (12-30 23:12Z) |
| us-east-1 use1-az1 | 67 | 75% | 7.2 | 9 (12-31 16:15Z) |
| us-east-1 use1-az2 | 217 | 99% | 8.9 | 9 (12-31 18:15Z) |
| us-east-1 use1-az4 | 244 | 92% | 8.5 | 9 (12-31 20:13Z) |
| us-east-1 use1-az5 | 209 | 99% | 8.9 | 9 (12-31 17:12Z) |
| us-east-1 use1-az6 | 248 | 95% | 8.7 | 9 (12-31 20:13Z) |
| us-east-2 use2-az1 | 336 | 99% | 8.9 | 9 (12-31 20:13Z) |
| us-east-2 use2-az2 | 334 | 99% | 8.9 | 9 (12-31 16:15Z) |
| us-east-2 use2-az3 | 378 | 97% | 8.8 | 9 (12-31 20:13Z) |
| us-west-2 usw2-az1 | 215 | 99% | 8.9 | 9 (12-31 18:15Z) |
| us-west-2 usw2-az2 | 200 | 94% | 8.6 | 9 (12-31 19:11Z) |
| us-west-2 usw2-az3 | 272 | 93% | 8.5 | 9 (12-31 18:15Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.713000 | 2026-12-31T20:13:09Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.703000 | 2026-12-31T20:13:09Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.681000 | 2026-12-31T20:13:09Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.668100 | 2026-12-31T20:13:09Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.698200 | 2026-12-31T20:13:09Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.619300 | 2026-12-31T20:13:09Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.701400 | 2026-12-31T20:13:09Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.604700 | 2026-12-31T20:13:09Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.592300 | 2026-12-31T20:13:09Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.604200 | 2026-12-31T20:13:09Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.646700 | 2026-12-31T20:13:09Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-31T20:13:09Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.658100 | 2026-12-31T20:13:09Z |
| ap-south-1 | ap-south-1b | Windows | 0.335800 | 2026-12-31T20:13:09Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2026-12-31T20:13:09Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.502500 | 2026-12-31T20:13:09Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-31T20:13:09Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.360200 | 2026-12-31T20:13:09Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.514200 | 2026-12-31T20:13:09Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-31T20:13:09Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.764200 | 2026-12-31T20:13:09Z |
| us-east-1 | us-east-1b | Windows | 0.314600 | 2026-12-31T20:13:09Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.597700 | 2026-12-31T20:13:09Z |
| us-east-1 | us-east-1c | Windows | 0.287300 | 2026-12-31T20:13:09Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.549600 | 2026-12-31T20:13:09Z |
| us-east-1 | us-east-1d | Windows | 0.285200 | 2026-12-31T20:13:09Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.645600 | 2026-12-31T20:13:09Z |
| us-east-1 | us-east-1f | Windows | 0.285600 | 2026-12-31T20:13:09Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.578800 | 2026-12-31T20:13:09Z |
| us-east-2 | us-east-2a | Windows | 0.530200 | 2026-12-31T20:13:09Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.552100 | 2026-12-31T20:13:09Z |
| us-east-2 | us-east-2b | Windows | 0.541700 | 2026-12-31T20:13:09Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.490400 | 2026-12-31T20:13:09Z |
| us-east-2 | us-east-2c | Windows | 0.527500 | 2026-12-31T20:13:09Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.499200 | 2026-12-31T20:13:09Z |
| us-west-2 | us-west-2a | Windows | 0.300900 | 2026-12-31T20:13:09Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.582500 | 2026-12-31T20:13:09Z |
| us-west-2 | us-west-2b | Windows | 0.304300 | 2026-12-31T20:13:09Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.490800 | 2026-12-31T20:13:09Z |
| us-west-2 | us-west-2c | Windows | 0.310400 | 2026-12-31T20:13:09Z |
