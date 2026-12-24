# Spot placement score log

Generated 2026-12-24 02:27 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 713 | 47% | 5.0 | 9 (12-24 02:27Z) |
| ap-northeast-1 | 713 | 20% | 3.0 | 1 (12-24 02:27Z) |
| ap-northeast-2 | 713 | 70% | 7.0 | 3 (12-24 02:27Z) |
| ap-south-1 | 713 | 5% | 1.8 | 2 (12-24 02:27Z) |
| ap-southeast-2 | 713 | 4% | 1.3 | 1 (12-24 02:27Z) |
| ap-southeast-3 | 713 | 26% | 3.2 | 1 (12-24 02:27Z) |
| us-east-1 | 713 | 13% | 2.8 | 2 (12-24 02:27Z) |
| us-east-2 | 713 | 31% | 3.7 | 9 (12-24 02:27Z) |
| us-west-2 | 713 | 15% | 2.6 | 9 (12-24 02:27Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999191113199991111111111111111111111111111119199
ap-northeast-1   121221111221122122121221112212222213222211221221
ap-northeast-2   999191199999996199999811999999999999999993998993
ap-south-1       112131111111111111122222221222222222222222211112
ap-southeast-2   111111111111111111111111111211111211111111111111
ap-southeast-3   151151111111111111111111111111111111111111111571
us-east-1        233223111123111111232222323391111123991392221212
us-east-2        991121222219962222642229223995329999992193229419
us-west-2        323333312329923424332323234562389999992599119749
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
| ap-east-1 ape1-az1 | 214 | 4% | 1.4 | 1 (12-24 02:27Z) |
| ap-east-1 ape1-az2 | 486 | 69% | 6.8 | 9 (12-24 02:27Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 329 | 35% | 4.1 | 1 (12-24 02:27Z) |
| ap-northeast-2 apne2-az1 | 553 | 66% | 6.7 | 7 (12-23 21:15Z) |
| ap-northeast-2 apne2-az3 | 621 | 68% | 6.8 | 8 (12-23 15:42Z) |
| ap-northeast-2 apne2-az4 | 666 | 73% | 7.3 | 9 (12-23 21:15Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 194 | 14% | 2.6 | 1 (12-23 00:23Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 105 | 0% | 1.0 | 1 (12-23 15:42Z) |
| ap-southeast-3 apse3-az1 | 126 | 0% | 1.0 | 1 (12-24 02:27Z) |
| ap-southeast-3 apse3-az3 | 422 | 41% | 4.4 | 7 (12-23 21:15Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 185 | 3% | 1.3 | 1 (12-23 00:23Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 219 | 22% | 2.9 | 1 (12-23 15:42Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 313 | 44% | 4.7 | 8 (12-24 02:27Z) |
| us-east-2 use2-az2 | 351 | 52% | 5.3 | 9 (12-24 02:27Z) |
| us-east-2 use2-az3 | 385 | 49% | 5.2 | 9 (12-24 02:27Z) |
| us-west-2 usw2-az1 | 264 | 33% | 3.9 | 9 (12-24 02:27Z) |
| us-west-2 usw2-az2 | 178 | 17% | 2.5 | 9 (12-24 02:27Z) |
| us-west-2 usw2-az3 | 299 | 24% | 3.1 | 9 (12-24 02:27Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 713 | 79% | 7.7 | 9 (12-24 02:27Z) |
| ap-northeast-1 | 713 | 74% | 7.2 | 2 (12-24 02:27Z) |
| ap-northeast-2 | 713 | 100% | 9.0 | 9 (12-24 02:27Z) |
| ap-south-1 | 713 | 53% | 5.5 | 2 (12-24 02:27Z) |
| ap-southeast-2 | 713 | 37% | 4.3 | 1 (12-24 02:27Z) |
| ap-southeast-3 | 713 | 26% | 3.2 | 1 (12-24 02:27Z) |
| us-east-1 | 713 | 79% | 7.0 | 9 (12-24 02:27Z) |
| us-east-2 | 713 | 73% | 6.9 | 9 (12-24 02:27Z) |
| us-west-2 | 713 | 60% | 6.2 | 9 (12-24 02:27Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   191999393999999199199932999999999999949939932992
ap-northeast-2   999999999999999699999991999999999999999998999999
ap-south-1       912141111111911111122222222222222292922922211112
ap-southeast-2   191919191992191111111111919699999999118119911911
ap-southeast-3   151151111111111111111111111111111111111111111571
us-east-1        999649648799996589899999769999999999999999989899
us-east-2        999999959999999985997899789999999999999899889979
us-west-2        984997699999999997995677868999999999997899499989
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
| ap-east-1 ape1-az1 | 482 | 89% | 8.3 | 9 (12-24 02:27Z) |
| ap-east-1 ape1-az2 | 425 | 90% | 8.4 | 9 (12-23 07:07Z) |
| ap-east-1 ape1-az3 | 461 | 90% | 8.4 | 9 (12-24 02:27Z) |
| ap-northeast-1 apne1-az1 | 285 | 96% | 8.8 | 9 (12-23 21:15Z) |
| ap-northeast-1 apne1-az2 | 289 | 91% | 8.4 | 9 (12-23 21:15Z) |
| ap-northeast-1 apne1-az4 | 364 | 99% | 8.9 | 9 (12-23 21:15Z) |
| ap-northeast-2 apne2-az1 | 542 | 100% | 9.0 | 9 (12-23 21:15Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 560 | 100% | 9.0 | 9 (12-23 21:15Z) |
| ap-northeast-2 apne2-az4 | 443 | 89% | 8.4 | 9 (12-23 21:15Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 144 | 93% | 8.6 | 9 (12-23 15:42Z) |
| ap-southeast-2 apse2-az2 | 4 | 75% | 7.5 | 9 (12-19 20:12Z) |
| ap-southeast-2 apse2-az3 | 127 | 89% | 8.3 | 9 (12-20 16:04Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 170 | 99% | 8.9 | 9 (12-24 02:27Z) |
| us-east-1 use1-az4 | 201 | 91% | 8.4 | 9 (12-24 02:27Z) |
| us-east-1 use1-az5 | 152 | 99% | 8.9 | 9 (12-23 21:15Z) |
| us-east-1 use1-az6 | 194 | 94% | 8.6 | 9 (12-24 02:27Z) |
| us-east-2 use2-az1 | 269 | 98% | 8.8 | 9 (12-24 02:27Z) |
| us-east-2 use2-az2 | 279 | 99% | 8.9 | 9 (12-24 02:27Z) |
| us-east-2 use2-az3 | 307 | 97% | 8.8 | 9 (12-24 02:27Z) |
| us-west-2 usw2-az1 | 173 | 98% | 8.9 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az2 | 140 | 92% | 8.4 | 9 (12-24 02:27Z) |
| us-west-2 usw2-az3 | 214 | 92% | 8.4 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.696500 | 2026-12-24T02:27:00Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.771600 | 2026-12-24T02:27:00Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.726100 | 2026-12-24T02:27:00Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.767800 | 2026-12-24T02:27:00Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.608400 | 2026-12-24T02:27:00Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.690100 | 2026-12-24T02:27:00Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.625500 | 2026-12-24T02:27:00Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.682200 | 2026-12-24T02:27:00Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596400 | 2026-12-24T02:27:00Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.670200 | 2026-12-24T02:27:00Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.586300 | 2026-12-24T02:27:00Z |
| ap-south-1 | ap-south-1a | Windows | 0.323100 | 2026-12-24T02:27:00Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.733900 | 2026-12-24T02:27:00Z |
| ap-south-1 | ap-south-1b | Windows | 0.363600 | 2026-12-24T02:27:00Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.632100 | 2026-12-24T02:27:00Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.457400 | 2026-12-24T02:27:00Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.604000 | 2026-12-24T02:27:00Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.393000 | 2026-12-24T02:27:00Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.600000 | 2026-12-24T02:27:00Z |
| us-east-1 | us-east-1a | Windows | 0.294000 | 2026-12-24T02:27:00Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.884900 | 2026-12-24T02:27:00Z |
| us-east-1 | us-east-1b | Windows | 0.339800 | 2026-12-24T02:27:00Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.704800 | 2026-12-24T02:27:00Z |
| us-east-1 | us-east-1c | Windows | 0.305000 | 2026-12-24T02:27:00Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.639800 | 2026-12-24T02:27:00Z |
| us-east-1 | us-east-1d | Windows | 0.284900 | 2026-12-24T02:27:00Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.777800 | 2026-12-24T02:27:00Z |
| us-east-1 | us-east-1f | Windows | 0.295400 | 2026-12-24T02:27:00Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.668300 | 2026-12-24T02:27:00Z |
| us-east-2 | us-east-2a | Windows | 0.588900 | 2026-12-24T02:27:00Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.625700 | 2026-12-24T02:27:00Z |
| us-east-2 | us-east-2b | Windows | 0.594600 | 2026-12-24T02:27:00Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.551700 | 2026-12-24T02:27:00Z |
| us-east-2 | us-east-2c | Windows | 0.588600 | 2026-12-24T02:27:00Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.504000 | 2026-12-24T02:27:00Z |
| us-west-2 | us-west-2a | Windows | 0.288100 | 2026-12-24T02:27:00Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.660000 | 2026-12-24T02:27:00Z |
| us-west-2 | us-west-2b | Windows | 0.305500 | 2026-12-24T02:27:00Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.501400 | 2026-12-24T02:27:00Z |
| us-west-2 | us-west-2c | Windows | 0.290200 | 2026-12-24T02:27:00Z |
