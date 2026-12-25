# Spot placement score log

Generated 2026-12-25 17:39 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 719 | 48% | 5.0 | 9 (12-25 17:39Z) |
| ap-northeast-1 | 719 | 20% | 3.0 | 2 (12-25 17:39Z) |
| ap-northeast-2 | 719 | 70% | 7.0 | 9 (12-25 17:39Z) |
| ap-south-1 | 719 | 5% | 1.8 | 1 (12-25 17:39Z) |
| ap-southeast-2 | 719 | 4% | 1.3 | 1 (12-25 17:39Z) |
| ap-southeast-3 | 719 | 26% | 3.2 | 6 (12-25 17:39Z) |
| us-east-1 | 719 | 13% | 2.9 | 9 (12-25 17:39Z) |
| us-east-2 | 719 | 31% | 3.7 | 9 (12-25 17:39Z) |
| us-west-2 | 719 | 16% | 2.7 | 9 (12-25 17:39Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        113199991111111111111111111111111111119199999999
ap-northeast-1   111221122122121221112212222213222211221221122112
ap-northeast-2   199999996199999811999999999999999993998993999999
ap-south-1       111111111111122222221222222222222222211112221111
ap-southeast-2   111111111111111111111211111211111111111111111111
ap-southeast-3   111111111111111111111111111111111111111571317286
us-east-1        111123111111232222323391111123991392221212319929
us-east-2        222219962222642229223995329999992193229419999999
us-west-2        312329923424332323234562389999992599119749929999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 6 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 7 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 2 | 4 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 215 | 4% | 1.4 | 1 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 492 | 69% | 6.8 | 9 (12-25 17:39Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 330 | 35% | 4.1 | 1 (12-24 17:39Z) |
| ap-northeast-2 apne2-az1 | 555 | 66% | 6.7 | 6 (12-25 17:39Z) |
| ap-northeast-2 apne2-az3 | 621 | 68% | 6.8 | 8 (12-23 15:42Z) |
| ap-northeast-2 apne2-az4 | 672 | 73% | 7.3 | 9 (12-25 17:39Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 105 | 0% | 1.0 | 1 (12-23 15:42Z) |
| ap-southeast-3 apse3-az1 | 127 | 0% | 1.0 | 1 (12-25 02:59Z) |
| ap-southeast-3 apse3-az3 | 426 | 41% | 4.4 | 8 (12-25 10:16Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 188 | 3% | 1.4 | 9 (12-25 17:39Z) |
| us-east-1 use1-az4 | 264 | 16% | 2.6 | 8 (12-25 02:59Z) |
| us-east-1 use1-az5 | 223 | 23% | 2.9 | 9 (12-25 17:39Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 318 | 45% | 4.7 | 9 (12-25 17:39Z) |
| us-east-2 use2-az2 | 357 | 52% | 5.4 | 9 (12-25 17:39Z) |
| us-east-2 use2-az3 | 391 | 50% | 5.2 | 9 (12-25 17:39Z) |
| us-west-2 usw2-az1 | 270 | 34% | 4.0 | 9 (12-25 17:39Z) |
| us-west-2 usw2-az2 | 181 | 18% | 2.6 | 9 (12-25 10:16Z) |
| us-west-2 usw2-az3 | 303 | 25% | 3.2 | 9 (12-25 17:39Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 719 | 79% | 7.7 | 9 (12-25 17:39Z) |
| ap-northeast-1 | 719 | 74% | 7.2 | 9 (12-25 17:39Z) |
| ap-northeast-2 | 719 | 100% | 9.0 | 9 (12-25 17:39Z) |
| ap-south-1 | 719 | 52% | 5.5 | 1 (12-25 17:39Z) |
| ap-southeast-2 | 719 | 38% | 4.3 | 5 (12-25 17:39Z) |
| ap-southeast-3 | 719 | 26% | 3.2 | 6 (12-25 17:39Z) |
| us-east-1 | 719 | 79% | 7.0 | 9 (12-25 17:39Z) |
| us-east-2 | 719 | 73% | 7.0 | 9 (12-25 17:39Z) |
| us-west-2 | 719 | 61% | 6.2 | 9 (12-25 17:39Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   393999999199199932999999999999949939932992399199
ap-northeast-2   999999999699999991999999999999999998999999999999
ap-south-1       111111911111122222222222222292922922211112221111
ap-southeast-2   191992191111111111919699999999118119911911991995
ap-southeast-3   111111111111111111111111111111111111111571317286
us-east-1        648799996589899999769999999999999999989899999999
us-east-2        959999999985997899789999999999999899889979999999
us-west-2        699999999997995677868999999999997899499989999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 5 | 5 | 7 | 7 | 7 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 485 | 89% | 8.3 | 9 (12-25 10:16Z) |
| ap-east-1 ape1-az2 | 428 | 90% | 8.4 | 9 (12-25 02:59Z) |
| ap-east-1 ape1-az3 | 466 | 91% | 8.4 | 9 (12-25 17:39Z) |
| ap-northeast-1 apne1-az1 | 286 | 96% | 8.8 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az2 | 291 | 91% | 8.4 | 9 (12-25 17:39Z) |
| ap-northeast-1 apne1-az4 | 366 | 99% | 8.9 | 9 (12-24 22:45Z) |
| ap-northeast-2 apne2-az1 | 544 | 100% | 9.0 | 9 (12-25 17:39Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 562 | 100% | 9.0 | 9 (12-25 17:39Z) |
| ap-northeast-2 apne2-az4 | 446 | 89% | 8.4 | 9 (12-25 10:16Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 145 | 93% | 8.6 | 9 (12-24 17:39Z) |
| ap-southeast-2 apse2-az2 | 5 | 80% | 7.8 | 9 (12-24 10:07Z) |
| ap-southeast-2 apse2-az3 | 128 | 89% | 8.3 | 9 (12-24 10:07Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 43 | 60% | 6.1 | 9 (12-25 10:16Z) |
| us-east-1 use1-az2 | 174 | 99% | 8.9 | 9 (12-25 17:39Z) |
| us-east-1 use1-az4 | 203 | 91% | 8.4 | 9 (12-25 10:16Z) |
| us-east-1 use1-az5 | 155 | 99% | 8.9 | 9 (12-25 17:39Z) |
| us-east-1 use1-az6 | 198 | 94% | 8.6 | 9 (12-25 17:39Z) |
| us-east-2 use2-az1 | 274 | 98% | 8.8 | 9 (12-25 17:39Z) |
| us-east-2 use2-az2 | 281 | 99% | 8.9 | 9 (12-24 22:45Z) |
| us-east-2 use2-az3 | 311 | 97% | 8.8 | 9 (12-25 10:16Z) |
| us-west-2 usw2-az1 | 174 | 98% | 8.9 | 9 (12-24 22:45Z) |
| us-west-2 usw2-az2 | 145 | 92% | 8.5 | 9 (12-25 17:39Z) |
| us-west-2 usw2-az3 | 217 | 92% | 8.4 | 9 (12-25 17:39Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.691200 | 2026-12-25T17:39:21Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.756900 | 2026-12-25T17:39:21Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.718900 | 2026-12-25T17:39:21Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.737300 | 2026-12-25T17:39:21Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.615400 | 2026-12-25T17:39:21Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.675600 | 2026-12-25T17:39:21Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.627500 | 2026-12-25T17:39:21Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.656100 | 2026-12-25T17:39:21Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.595500 | 2026-12-25T17:39:21Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.660400 | 2026-12-25T17:39:21Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.580100 | 2026-12-25T17:39:21Z |
| ap-south-1 | ap-south-1a | Windows | 0.318500 | 2026-12-25T17:39:21Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.718400 | 2026-12-25T17:39:21Z |
| ap-south-1 | ap-south-1b | Windows | 0.356600 | 2026-12-25T17:39:21Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.631300 | 2026-12-25T17:39:21Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.468600 | 2026-12-25T17:39:21Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.596400 | 2026-12-25T17:39:21Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.387900 | 2026-12-25T17:39:21Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.582500 | 2026-12-25T17:39:21Z |
| us-east-1 | us-east-1a | Windows | 0.291900 | 2026-12-25T17:39:21Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.860700 | 2026-12-25T17:39:21Z |
| us-east-1 | us-east-1b | Windows | 0.334400 | 2026-12-25T17:39:21Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.679400 | 2026-12-25T17:39:21Z |
| us-east-1 | us-east-1c | Windows | 0.303100 | 2026-12-25T17:39:21Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.611700 | 2026-12-25T17:39:21Z |
| us-east-1 | us-east-1d | Windows | 0.288100 | 2026-12-25T17:39:21Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.758500 | 2026-12-25T17:39:21Z |
| us-east-1 | us-east-1f | Windows | 0.295600 | 2026-12-25T17:39:21Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.641600 | 2026-12-25T17:39:21Z |
| us-east-2 | us-east-2a | Windows | 0.580300 | 2026-12-25T17:39:21Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.618300 | 2026-12-25T17:39:21Z |
| us-east-2 | us-east-2b | Windows | 0.582800 | 2026-12-25T17:39:21Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.534200 | 2026-12-25T17:39:21Z |
| us-east-2 | us-east-2c | Windows | 0.571700 | 2026-12-25T17:39:21Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.497400 | 2026-12-25T17:39:21Z |
| us-west-2 | us-west-2a | Windows | 0.290900 | 2026-12-25T17:39:21Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.647000 | 2026-12-25T17:39:21Z |
| us-west-2 | us-west-2b | Windows | 0.301700 | 2026-12-25T17:39:21Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.495300 | 2026-12-25T17:39:21Z |
| us-west-2 | us-west-2c | Windows | 0.293600 | 2026-12-25T17:39:21Z |
