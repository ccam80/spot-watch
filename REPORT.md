# Spot placement score log

Generated 2026-12-24 22:45 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 716 | 47% | 5.0 | 9 (12-24 22:45Z) |
| ap-northeast-1 | 716 | 20% | 3.0 | 2 (12-24 22:45Z) |
| ap-northeast-2 | 716 | 70% | 7.0 | 9 (12-24 22:45Z) |
| ap-south-1 | 716 | 5% | 1.8 | 1 (12-24 22:45Z) |
| ap-southeast-2 | 716 | 4% | 1.3 | 1 (12-24 22:45Z) |
| ap-southeast-3 | 716 | 26% | 3.2 | 7 (12-24 22:45Z) |
| us-east-1 | 716 | 13% | 2.8 | 9 (12-24 22:45Z) |
| us-east-2 | 716 | 31% | 3.7 | 9 (12-24 22:45Z) |
| us-west-2 | 716 | 16% | 2.6 | 9 (12-24 22:45Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        191113199991111111111111111111111111111119199999
ap-northeast-1   221111221122122121221112212222213222211221221122
ap-northeast-2   191199999996199999811999999999999999993998993999
ap-south-1       131111111111111122222221222222222222222211112221
ap-southeast-2   111111111111111111111111211111211111111111111111
ap-southeast-3   151111111111111111111111111111111111111111571317
us-east-1        223111123111111232222323391111123991392221212319
us-east-2        121222219962222642229223995329999992193229419999
us-west-2        333312329923424332323234562389999992599119749929
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 215 | 4% | 1.4 | 1 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 489 | 69% | 6.8 | 9 (12-24 22:45Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 330 | 35% | 4.1 | 1 (12-24 17:39Z) |
| ap-northeast-2 apne2-az1 | 554 | 66% | 6.7 | 1 (12-24 17:39Z) |
| ap-northeast-2 apne2-az3 | 621 | 68% | 6.8 | 8 (12-23 15:42Z) |
| ap-northeast-2 apne2-az4 | 669 | 73% | 7.3 | 9 (12-24 22:45Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 105 | 0% | 1.0 | 1 (12-23 15:42Z) |
| ap-southeast-3 apse3-az1 | 126 | 0% | 1.0 | 1 (12-24 02:27Z) |
| ap-southeast-3 apse3-az3 | 424 | 41% | 4.4 | 6 (12-24 22:45Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 186 | 3% | 1.3 | 1 (12-24 10:07Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 221 | 23% | 2.9 | 9 (12-24 22:45Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 315 | 44% | 4.7 | 5 (12-24 22:45Z) |
| us-east-2 use2-az2 | 354 | 52% | 5.3 | 9 (12-24 22:45Z) |
| us-east-2 use2-az3 | 388 | 49% | 5.2 | 9 (12-24 22:45Z) |
| us-west-2 usw2-az1 | 267 | 33% | 3.9 | 9 (12-24 22:45Z) |
| us-west-2 usw2-az2 | 180 | 18% | 2.6 | 9 (12-24 22:45Z) |
| us-west-2 usw2-az3 | 301 | 24% | 3.2 | 9 (12-24 22:45Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 716 | 79% | 7.7 | 9 (12-24 22:45Z) |
| ap-northeast-1 | 716 | 74% | 7.2 | 9 (12-24 22:45Z) |
| ap-northeast-2 | 716 | 100% | 9.0 | 9 (12-24 22:45Z) |
| ap-south-1 | 716 | 52% | 5.5 | 1 (12-24 22:45Z) |
| ap-southeast-2 | 716 | 37% | 4.3 | 1 (12-24 22:45Z) |
| ap-southeast-3 | 716 | 26% | 3.2 | 7 (12-24 22:45Z) |
| us-east-1 | 716 | 79% | 7.0 | 9 (12-24 22:45Z) |
| us-east-2 | 716 | 73% | 6.9 | 9 (12-24 22:45Z) |
| us-west-2 | 716 | 61% | 6.2 | 9 (12-24 22:45Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999393999999199199932999999999999949939932992399
ap-northeast-2   999999999999699999991999999999999999998999999999
ap-south-1       141111111911111122222222222222292922922211112221
ap-southeast-2   919191992191111111111919699999999118119911911991
ap-southeast-3   151111111111111111111111111111111111111111571317
us-east-1        649648799996589899999769999999999999999989899999
us-east-2        999959999999985997899789999999999999899889979999
us-west-2        997699999999997995677868999999999997899499989999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 5 | 5 | 7 | 7 | 7 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 6 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 484 | 89% | 8.3 | 9 (12-24 22:45Z) |
| ap-east-1 ape1-az2 | 427 | 90% | 8.4 | 9 (12-24 22:45Z) |
| ap-east-1 ape1-az3 | 463 | 90% | 8.4 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az1 | 286 | 96% | 8.8 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az2 | 290 | 91% | 8.4 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az4 | 366 | 99% | 8.9 | 9 (12-24 22:45Z) |
| ap-northeast-2 apne2-az1 | 543 | 100% | 9.0 | 9 (12-24 22:45Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 561 | 100% | 9.0 | 9 (12-24 22:45Z) |
| ap-northeast-2 apne2-az4 | 444 | 89% | 8.4 | 9 (12-24 10:07Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 145 | 93% | 8.6 | 9 (12-24 17:39Z) |
| ap-southeast-2 apse2-az2 | 5 | 80% | 7.8 | 9 (12-24 10:07Z) |
| ap-southeast-2 apse2-az3 | 128 | 89% | 8.3 | 9 (12-24 10:07Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 171 | 99% | 8.9 | 9 (12-24 10:07Z) |
| us-east-1 use1-az4 | 201 | 91% | 8.4 | 9 (12-24 02:27Z) |
| us-east-1 use1-az5 | 154 | 99% | 8.9 | 9 (12-24 22:45Z) |
| us-east-1 use1-az6 | 195 | 94% | 8.6 | 9 (12-24 10:07Z) |
| us-east-2 use2-az1 | 271 | 98% | 8.8 | 9 (12-24 17:39Z) |
| us-east-2 use2-az2 | 281 | 99% | 8.9 | 9 (12-24 22:45Z) |
| us-east-2 use2-az3 | 309 | 97% | 8.8 | 9 (12-24 22:45Z) |
| us-west-2 usw2-az1 | 174 | 98% | 8.9 | 9 (12-24 22:45Z) |
| us-west-2 usw2-az2 | 142 | 92% | 8.5 | 9 (12-24 17:39Z) |
| us-west-2 usw2-az3 | 215 | 92% | 8.4 | 9 (12-24 22:45Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.691700 | 2026-12-24T22:45:43Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.763500 | 2026-12-24T22:45:43Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.722200 | 2026-12-24T22:45:43Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.753100 | 2026-12-24T22:45:43Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.614400 | 2026-12-24T22:45:43Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.678800 | 2026-12-24T22:45:43Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.626100 | 2026-12-24T22:45:43Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.667800 | 2026-12-24T22:45:43Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596100 | 2026-12-24T22:45:43Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.665500 | 2026-12-24T22:45:43Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.585400 | 2026-12-24T22:45:43Z |
| ap-south-1 | ap-south-1a | Windows | 0.319800 | 2026-12-24T22:45:43Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.726200 | 2026-12-24T22:45:43Z |
| ap-south-1 | ap-south-1b | Windows | 0.359100 | 2026-12-24T22:45:43Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.632000 | 2026-12-24T22:45:43Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.462400 | 2026-12-24T22:45:43Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.598900 | 2026-12-24T22:45:43Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.390900 | 2026-12-24T22:45:43Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.596200 | 2026-12-24T22:45:43Z |
| us-east-1 | us-east-1a | Windows | 0.293300 | 2026-12-24T22:45:43Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.873200 | 2026-12-24T22:45:43Z |
| us-east-1 | us-east-1b | Windows | 0.337200 | 2026-12-24T22:45:43Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.691600 | 2026-12-24T22:45:43Z |
| us-east-1 | us-east-1c | Windows | 0.303900 | 2026-12-24T22:45:43Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.624800 | 2026-12-24T22:45:43Z |
| us-east-1 | us-east-1d | Windows | 0.286800 | 2026-12-24T22:45:43Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.775600 | 2026-12-24T22:45:43Z |
| us-east-1 | us-east-1f | Windows | 0.295700 | 2026-12-24T22:45:43Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.657300 | 2026-12-24T22:45:43Z |
| us-east-2 | us-east-2a | Windows | 0.584900 | 2026-12-24T22:45:43Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.626000 | 2026-12-24T22:45:43Z |
| us-east-2 | us-east-2b | Windows | 0.588400 | 2026-12-24T22:45:43Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.543900 | 2026-12-24T22:45:43Z |
| us-east-2 | us-east-2c | Windows | 0.581100 | 2026-12-24T22:45:43Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.500200 | 2026-12-24T22:45:43Z |
| us-west-2 | us-west-2a | Windows | 0.289600 | 2026-12-24T22:45:43Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.655600 | 2026-12-24T22:45:43Z |
| us-west-2 | us-west-2b | Windows | 0.304100 | 2026-12-24T22:45:43Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.499000 | 2026-12-24T22:45:43Z |
| us-west-2 | us-west-2c | Windows | 0.292000 | 2026-12-24T22:45:43Z |
