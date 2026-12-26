# Spot placement score log

Generated 2026-12-26 09:44 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 722 | 48% | 5.1 | 9 (12-26 09:44Z) |
| ap-northeast-1 | 722 | 20% | 3.0 | 1 (12-26 09:44Z) |
| ap-northeast-2 | 722 | 70% | 7.0 | 9 (12-26 09:44Z) |
| ap-south-1 | 722 | 5% | 1.8 | 1 (12-26 09:44Z) |
| ap-southeast-2 | 722 | 4% | 1.3 | 1 (12-26 09:44Z) |
| ap-southeast-3 | 722 | 26% | 3.2 | 6 (12-26 09:44Z) |
| us-east-1 | 722 | 13% | 2.9 | 1 (12-26 09:44Z) |
| us-east-2 | 722 | 32% | 3.8 | 9 (12-26 09:44Z) |
| us-west-2 | 722 | 16% | 2.7 | 9 (12-26 09:44Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        199991111111111111111111111111111119199999999999
ap-northeast-1   221122122121221112212222213222211221221122112211
ap-northeast-2   999996199999811999999999999999993998993999999999
ap-south-1       111111111122222221222222222222222211112221111111
ap-southeast-2   111111111111111111211111211111111111111111111111
ap-southeast-3   111111111111111111111111111111111111571317286956
us-east-1        123111111232222323391111123991392221212319929991
us-east-2        219962222642229223995329999992193229419999999999
us-west-2        329923424332323234562389999992599119749929999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 6 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 4 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 7 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 4 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 215 | 4% | 1.4 | 1 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 495 | 69% | 6.8 | 9 (12-26 09:44Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 330 | 35% | 4.1 | 1 (12-24 17:39Z) |
| ap-northeast-2 apne2-az1 | 555 | 66% | 6.7 | 6 (12-25 17:39Z) |
| ap-northeast-2 apne2-az3 | 621 | 68% | 6.8 | 8 (12-23 15:42Z) |
| ap-northeast-2 apne2-az4 | 675 | 73% | 7.3 | 9 (12-26 09:44Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 106 | 0% | 1.0 | 1 (12-26 09:44Z) |
| ap-southeast-3 apse3-az1 | 127 | 0% | 1.0 | 1 (12-25 02:59Z) |
| ap-southeast-3 apse3-az3 | 428 | 41% | 4.4 | 6 (12-26 09:44Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 189 | 4% | 1.4 | 9 (12-25 22:45Z) |
| us-east-1 use1-az4 | 266 | 17% | 2.6 | 9 (12-26 02:54Z) |
| us-east-1 use1-az5 | 225 | 24% | 3.0 | 9 (12-26 02:54Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 321 | 45% | 4.7 | 9 (12-26 09:44Z) |
| us-east-2 use2-az2 | 359 | 53% | 5.4 | 9 (12-26 09:44Z) |
| us-east-2 use2-az3 | 394 | 50% | 5.2 | 9 (12-26 09:44Z) |
| us-west-2 usw2-az1 | 272 | 35% | 4.0 | 9 (12-26 09:44Z) |
| us-west-2 usw2-az2 | 184 | 20% | 2.7 | 9 (12-26 09:44Z) |
| us-west-2 usw2-az3 | 306 | 25% | 3.3 | 9 (12-26 09:44Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 722 | 79% | 7.7 | 9 (12-26 09:44Z) |
| ap-northeast-1 | 722 | 74% | 7.2 | 9 (12-26 09:44Z) |
| ap-northeast-2 | 722 | 100% | 9.0 | 9 (12-26 09:44Z) |
| ap-south-1 | 722 | 52% | 5.5 | 1 (12-26 09:44Z) |
| ap-southeast-2 | 722 | 38% | 4.3 | 9 (12-26 09:44Z) |
| ap-southeast-3 | 722 | 26% | 3.2 | 6 (12-26 09:44Z) |
| us-east-1 | 722 | 79% | 7.0 | 9 (12-26 09:44Z) |
| us-east-2 | 722 | 73% | 7.0 | 9 (12-26 09:44Z) |
| us-west-2 | 722 | 61% | 6.2 | 9 (12-26 09:44Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999199199932999999999999949939932992399199999
ap-northeast-2   999999699999991999999999999999998999999999999999
ap-south-1       111911111122222222222222292922922211112221111111
ap-southeast-2   992191111111111919699999999118119911911991995429
ap-southeast-3   111111111111111111111111111111111111571317286956
us-east-1        799996589899999769999999999999999989899999999999
us-east-2        999999985997899789999999999999899889979999999999
us-west-2        999999997995677868999999999997899499989999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 5 | 5 | 7 | 7 | 7 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 6 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 487 | 89% | 8.3 | 9 (12-26 02:54Z) |
| ap-east-1 ape1-az2 | 429 | 90% | 8.4 | 9 (12-26 09:44Z) |
| ap-east-1 ape1-az3 | 468 | 91% | 8.4 | 9 (12-26 02:54Z) |
| ap-northeast-1 apne1-az1 | 286 | 96% | 8.8 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az2 | 293 | 91% | 8.4 | 9 (12-26 09:44Z) |
| ap-northeast-1 apne1-az4 | 368 | 99% | 8.9 | 9 (12-26 02:54Z) |
| ap-northeast-2 apne2-az1 | 544 | 100% | 9.0 | 9 (12-25 17:39Z) |
| ap-northeast-2 apne2-az2 | 151 | 89% | 8.3 | 9 (12-25 22:45Z) |
| ap-northeast-2 apne2-az3 | 563 | 100% | 9.0 | 9 (12-26 02:54Z) |
| ap-northeast-2 apne2-az4 | 448 | 90% | 8.4 | 9 (12-26 09:44Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 145 | 93% | 8.6 | 9 (12-24 17:39Z) |
| ap-southeast-2 apse2-az2 | 5 | 80% | 7.8 | 9 (12-24 10:07Z) |
| ap-southeast-2 apse2-az3 | 129 | 89% | 8.3 | 9 (12-26 09:44Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 83 | 46% | 5.5 | 9 (12-25 22:45Z) |
| us-east-1 use1-az1 | 45 | 62% | 6.3 | 9 (12-26 09:44Z) |
| us-east-1 use1-az2 | 177 | 99% | 8.9 | 9 (12-26 09:44Z) |
| us-east-1 use1-az4 | 203 | 91% | 8.4 | 9 (12-25 10:16Z) |
| us-east-1 use1-az5 | 155 | 99% | 8.9 | 9 (12-25 17:39Z) |
| us-east-1 use1-az6 | 201 | 94% | 8.6 | 9 (12-26 09:44Z) |
| us-east-2 use2-az1 | 276 | 98% | 8.8 | 9 (12-26 09:44Z) |
| us-east-2 use2-az2 | 281 | 99% | 8.9 | 9 (12-24 22:45Z) |
| us-east-2 use2-az3 | 314 | 97% | 8.8 | 9 (12-26 09:44Z) |
| us-west-2 usw2-az1 | 174 | 98% | 8.9 | 9 (12-24 22:45Z) |
| us-west-2 usw2-az2 | 147 | 93% | 8.5 | 9 (12-26 09:44Z) |
| us-west-2 usw2-az3 | 217 | 92% | 8.4 | 9 (12-25 17:39Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.689400 | 2026-12-26T09:44:49Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.753100 | 2026-12-26T09:44:49Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.715900 | 2026-12-26T09:44:49Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.728800 | 2026-12-26T09:44:49Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.621100 | 2026-12-26T09:44:49Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.666800 | 2026-12-26T09:44:49Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.634500 | 2026-12-26T09:44:49Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.654400 | 2026-12-26T09:44:49Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.595900 | 2026-12-26T09:44:49Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.654200 | 2026-12-26T09:44:49Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.579600 | 2026-12-26T09:44:49Z |
| ap-south-1 | ap-south-1a | Windows | 0.316500 | 2026-12-26T09:44:49Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.708200 | 2026-12-26T09:44:49Z |
| ap-south-1 | ap-south-1b | Windows | 0.353700 | 2026-12-26T09:44:49Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.628300 | 2026-12-26T09:44:49Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.471600 | 2026-12-26T09:44:49Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.597600 | 2026-12-26T09:44:49Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.385700 | 2026-12-26T09:44:49Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.575700 | 2026-12-26T09:44:49Z |
| us-east-1 | us-east-1a | Windows | 0.289200 | 2026-12-26T09:44:49Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.850200 | 2026-12-26T09:44:49Z |
| us-east-1 | us-east-1b | Windows | 0.330800 | 2026-12-26T09:44:49Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.662400 | 2026-12-26T09:44:49Z |
| us-east-1 | us-east-1c | Windows | 0.301300 | 2026-12-26T09:44:49Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.600300 | 2026-12-26T09:44:49Z |
| us-east-1 | us-east-1d | Windows | 0.287600 | 2026-12-26T09:44:49Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.738200 | 2026-12-26T09:44:49Z |
| us-east-1 | us-east-1f | Windows | 0.295500 | 2026-12-26T09:44:49Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.631200 | 2026-12-26T09:44:49Z |
| us-east-2 | us-east-2a | Windows | 0.576500 | 2026-12-26T09:44:49Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.609800 | 2026-12-26T09:44:49Z |
| us-east-2 | us-east-2b | Windows | 0.580200 | 2026-12-26T09:44:49Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.528700 | 2026-12-26T09:44:49Z |
| us-east-2 | us-east-2c | Windows | 0.564700 | 2026-12-26T09:44:49Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.497100 | 2026-12-26T09:44:49Z |
| us-west-2 | us-west-2a | Windows | 0.292500 | 2026-12-26T09:44:49Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.641400 | 2026-12-26T09:44:49Z |
| us-west-2 | us-west-2b | Windows | 0.299800 | 2026-12-26T09:44:49Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.491600 | 2026-12-26T09:44:49Z |
| us-west-2 | us-west-2c | Windows | 0.295200 | 2026-12-26T09:44:49Z |
