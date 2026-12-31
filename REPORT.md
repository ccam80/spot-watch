# Spot placement score log

Generated 2026-12-31 17:12 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 822 | 54% | 5.5 | 9 (12-31 17:12Z) |
| ap-northeast-1 | 822 | 18% | 2.8 | 2 (12-31 17:12Z) |
| ap-northeast-2 | 822 | 73% | 7.2 | 9 (12-31 17:12Z) |
| ap-south-1 | 822 | 5% | 1.7 | 1 (12-31 17:12Z) |
| ap-southeast-2 | 822 | 5% | 1.3 | 1 (12-31 17:12Z) |
| ap-southeast-3 | 822 | 31% | 3.5 | 2 (12-31 17:12Z) |
| us-east-1 | 822 | 18% | 3.2 | 1 (12-31 17:12Z) |
| us-east-2 | 822 | 40% | 4.4 | 9 (12-31 17:12Z) |
| us-west-2 | 822 | 24% | 3.3 | 9 (12-31 17:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222211122222222222222222222222222
ap-northeast-2   999999998987212569879999999999999999987999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111111111111111111111111111111111111111111141111
ap-southeast-3   689889858448411578775667357799311111111314112562
us-east-1        222222211119911122211111115991239999991111999911
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        225339999999999999999222244334991999999999999999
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
| us-east-2 | 4 | 5 | 5 | 4 | 4 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 5 | 4 | 3 | 4 | 4 | 4 | 3 | 5 | 4 | 3 | 4 | 4 |
| us-west-2 | 4 | 3 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 | 3 | 3 | 2 | 3 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 595 | 74% | 7.2 | 9 (12-31 17:12Z) |
| ap-northeast-1 apne1-az1 | 210 | 10% | 2.0 | 1 (12-31 08:17Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 583 | 66% | 6.7 | 9 (12-31 17:12Z) |
| ap-northeast-2 apne2-az3 | 636 | 68% | 6.8 | 8 (12-31 17:12Z) |
| ap-northeast-2 apne2-az4 | 770 | 76% | 7.4 | 9 (12-31 17:12Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 200 | 14% | 2.6 | 1 (12-31 10:13Z) |
| ap-southeast-2 apse2-az1 | 194 | 15% | 2.2 | 1 (12-31 11:12Z) |
| ap-southeast-2 apse2-az2 | 115 | 0% | 1.0 | 1 (12-31 01:14Z) |
| ap-southeast-3 apse3-az1 | 134 | 0% | 1.0 | 1 (12-31 17:12Z) |
| ap-southeast-3 apse3-az3 | 501 | 47% | 4.8 | 2 (12-31 17:12Z) |
| us-east-1 use1-az1 | 158 | 1% | 1.1 | 1 (12-31 08:17Z) |
| us-east-1 use1-az2 | 201 | 5% | 1.5 | 9 (12-31 14:14Z) |
| us-east-1 use1-az4 | 295 | 22% | 3.1 | 9 (12-31 14:14Z) |
| us-east-1 use1-az5 | 271 | 35% | 3.8 | 9 (12-31 15:12Z) |
| us-east-1 use1-az6 | 239 | 25% | 3.1 | 1 (12-31 17:12Z) |
| us-east-2 use2-az1 | 394 | 55% | 5.5 | 1 (12-31 17:12Z) |
| us-east-2 use2-az2 | 458 | 63% | 6.2 | 9 (12-31 17:12Z) |
| us-east-2 use2-az3 | 493 | 60% | 6.0 | 9 (12-31 17:12Z) |
| us-west-2 usw2-az1 | 346 | 46% | 4.9 | 9 (12-31 16:15Z) |
| us-west-2 usw2-az2 | 240 | 33% | 3.8 | 1 (12-31 16:15Z) |
| us-west-2 usw2-az3 | 378 | 37% | 4.1 | 9 (12-31 16:15Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 822 | 81% | 7.9 | 9 (12-31 17:12Z) |
| ap-northeast-1 | 822 | 77% | 7.4 | 9 (12-31 17:12Z) |
| ap-northeast-2 | 822 | 100% | 9.0 | 9 (12-31 17:12Z) |
| ap-south-1 | 822 | 46% | 4.9 | 1 (12-31 17:12Z) |
| ap-southeast-2 | 822 | 42% | 4.6 | 9 (12-31 17:12Z) |
| ap-southeast-3 | 822 | 31% | 3.5 | 2 (12-31 17:12Z) |
| us-east-1 | 822 | 81% | 7.3 | 9 (12-31 17:12Z) |
| us-east-2 | 822 | 76% | 7.2 | 9 (12-31 17:12Z) |
| us-west-2 | 822 | 66% | 6.5 | 9 (12-31 17:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999969999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   199999999999999999999999998999912999999996999999
ap-southeast-3   689889858447411578775667357799311111111314112562
us-east-1        999999999999999999999999979999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        995399999999999999999999997559997999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 9 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 4 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 4 | 6 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 4 | 5 | 5 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 7 | 6 | 5 | 6 | 6 |
| us-west-2 | 6 | 6 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 8 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 543 | 90% | 8.4 | 9 (12-31 15:12Z) |
| ap-east-1 ape1-az2 | 474 | 91% | 8.5 | 9 (12-31 17:12Z) |
| ap-east-1 ape1-az3 | 532 | 92% | 8.5 | 9 (12-31 17:12Z) |
| ap-northeast-1 apne1-az1 | 328 | 97% | 8.8 | 9 (12-31 16:15Z) |
| ap-northeast-1 apne1-az2 | 351 | 92% | 8.5 | 9 (12-31 17:12Z) |
| ap-northeast-1 apne1-az4 | 412 | 99% | 8.9 | 9 (12-31 15:12Z) |
| ap-northeast-2 apne2-az1 | 564 | 100% | 9.0 | 9 (12-31 17:12Z) |
| ap-northeast-2 apne2-az2 | 161 | 90% | 8.4 | 9 (12-31 15:12Z) |
| ap-northeast-2 apne2-az3 | 581 | 100% | 9.0 | 9 (12-31 17:12Z) |
| ap-northeast-2 apne2-az4 | 493 | 90% | 8.4 | 9 (12-31 15:12Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 171 | 94% | 8.6 | 9 (12-31 17:12Z) |
| ap-southeast-2 apse2-az2 | 7 | 86% | 8.1 | 9 (12-30 17:12Z) |
| ap-southeast-2 apse2-az3 | 163 | 91% | 8.5 | 9 (12-31 16:15Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 100 | 55% | 6.1 | 9 (12-30 23:12Z) |
| us-east-1 use1-az1 | 67 | 75% | 7.2 | 9 (12-31 16:15Z) |
| us-east-1 use1-az2 | 216 | 99% | 8.9 | 9 (12-31 10:13Z) |
| us-east-1 use1-az4 | 243 | 92% | 8.5 | 9 (12-31 16:15Z) |
| us-east-1 use1-az5 | 209 | 99% | 8.9 | 9 (12-31 17:12Z) |
| us-east-1 use1-az6 | 245 | 95% | 8.7 | 9 (12-31 17:12Z) |
| us-east-2 use2-az1 | 333 | 98% | 8.9 | 9 (12-31 17:12Z) |
| us-east-2 use2-az2 | 334 | 99% | 8.9 | 9 (12-31 16:15Z) |
| us-east-2 use2-az3 | 375 | 97% | 8.8 | 9 (12-31 17:12Z) |
| us-west-2 usw2-az1 | 214 | 99% | 8.9 | 9 (12-31 16:15Z) |
| us-west-2 usw2-az2 | 199 | 94% | 8.6 | 9 (12-31 15:12Z) |
| us-west-2 usw2-az3 | 271 | 93% | 8.5 | 9 (12-31 16:15Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.713000 | 2026-12-31T17:12:16Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.703000 | 2026-12-31T17:12:16Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.681000 | 2026-12-31T17:12:16Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.672900 | 2026-12-31T17:12:16Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.693500 | 2026-12-31T17:12:16Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.620500 | 2026-12-31T17:12:16Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.701400 | 2026-12-31T17:12:16Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.606700 | 2026-12-31T17:12:16Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.592500 | 2026-12-31T17:12:16Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.607400 | 2026-12-31T17:12:16Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.641600 | 2026-12-31T17:12:16Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-31T17:12:16Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.658100 | 2026-12-31T17:12:16Z |
| ap-south-1 | ap-south-1b | Windows | 0.335900 | 2026-12-31T17:12:16Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2026-12-31T17:12:16Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.502000 | 2026-12-31T17:12:16Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-31T17:12:16Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.361000 | 2026-12-31T17:12:16Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.514900 | 2026-12-31T17:12:16Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-31T17:12:16Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.764200 | 2026-12-31T17:12:16Z |
| us-east-1 | us-east-1b | Windows | 0.314600 | 2026-12-31T17:12:16Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.597700 | 2026-12-31T17:12:16Z |
| us-east-1 | us-east-1c | Windows | 0.287400 | 2026-12-31T17:12:16Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.549600 | 2026-12-31T17:12:16Z |
| us-east-1 | us-east-1d | Windows | 0.285200 | 2026-12-31T17:12:16Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.645600 | 2026-12-31T17:12:16Z |
| us-east-1 | us-east-1f | Windows | 0.285600 | 2026-12-31T17:12:16Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.579200 | 2026-12-31T17:12:16Z |
| us-east-2 | us-east-2a | Windows | 0.530200 | 2026-12-31T17:12:16Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.552100 | 2026-12-31T17:12:16Z |
| us-east-2 | us-east-2b | Windows | 0.544800 | 2026-12-31T17:12:16Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.490600 | 2026-12-31T17:12:16Z |
| us-east-2 | us-east-2c | Windows | 0.530400 | 2026-12-31T17:12:16Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.499200 | 2026-12-31T17:12:16Z |
| us-west-2 | us-west-2a | Windows | 0.300300 | 2026-12-31T17:12:16Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.584400 | 2026-12-31T17:12:16Z |
| us-west-2 | us-west-2b | Windows | 0.303400 | 2026-12-31T17:12:16Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.490300 | 2026-12-31T17:12:16Z |
| us-west-2 | us-west-2c | Windows | 0.310000 | 2026-12-31T17:12:16Z |
