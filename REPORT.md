# Spot placement score log

Generated 2026-12-24 17:39 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 715 | 47% | 5.0 | 9 (12-24 17:39Z) |
| ap-northeast-1 | 715 | 20% | 3.0 | 2 (12-24 17:39Z) |
| ap-northeast-2 | 715 | 70% | 7.0 | 9 (12-24 17:39Z) |
| ap-south-1 | 715 | 5% | 1.8 | 2 (12-24 17:39Z) |
| ap-southeast-2 | 715 | 4% | 1.3 | 1 (12-24 17:39Z) |
| ap-southeast-3 | 715 | 26% | 3.2 | 1 (12-24 17:39Z) |
| us-east-1 | 715 | 13% | 2.8 | 1 (12-24 17:39Z) |
| us-east-2 | 715 | 31% | 3.7 | 9 (12-24 17:39Z) |
| us-west-2 | 715 | 16% | 2.6 | 2 (12-24 17:39Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        919111319999111111111111111111111111111111919999
ap-northeast-1   122111122112212212122111221222221322221122122112
ap-northeast-2   919119999999619999981199999999999999999399899399
ap-south-1       213111111111111112222222122222222222222221111222
ap-southeast-2   111111111111111111111111121111121111111111111111
ap-southeast-3   115111111111111111111111111111111111111111157131
us-east-1        322311112311111123222232339111112399139222121231
us-east-2        112122221996222264222922399532999999219322941999
us-west-2        333331232992342433232323456238999999259911974992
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
| ap-east-1 ape1-az2 | 488 | 69% | 6.8 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 330 | 35% | 4.1 | 1 (12-24 17:39Z) |
| ap-northeast-2 apne2-az1 | 554 | 66% | 6.7 | 1 (12-24 17:39Z) |
| ap-northeast-2 apne2-az3 | 621 | 68% | 6.8 | 8 (12-23 15:42Z) |
| ap-northeast-2 apne2-az4 | 668 | 73% | 7.3 | 9 (12-24 17:39Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 105 | 0% | 1.0 | 1 (12-23 15:42Z) |
| ap-southeast-3 apse3-az1 | 126 | 0% | 1.0 | 1 (12-24 02:27Z) |
| ap-southeast-3 apse3-az3 | 423 | 41% | 4.4 | 3 (12-24 10:07Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 186 | 3% | 1.3 | 1 (12-24 10:07Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 220 | 22% | 2.9 | 1 (12-24 17:39Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 314 | 44% | 4.7 | 8 (12-24 10:07Z) |
| us-east-2 use2-az2 | 353 | 52% | 5.3 | 9 (12-24 17:39Z) |
| us-east-2 use2-az3 | 387 | 49% | 5.2 | 9 (12-24 17:39Z) |
| us-west-2 usw2-az1 | 266 | 33% | 3.9 | 1 (12-24 17:39Z) |
| us-west-2 usw2-az2 | 179 | 17% | 2.5 | 9 (12-24 10:07Z) |
| us-west-2 usw2-az3 | 300 | 24% | 3.1 | 9 (12-24 10:07Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 715 | 79% | 7.7 | 9 (12-24 17:39Z) |
| ap-northeast-1 | 715 | 74% | 7.2 | 9 (12-24 17:39Z) |
| ap-northeast-2 | 715 | 100% | 9.0 | 9 (12-24 17:39Z) |
| ap-south-1 | 715 | 52% | 5.5 | 2 (12-24 17:39Z) |
| ap-southeast-2 | 715 | 37% | 4.3 | 9 (12-24 17:39Z) |
| ap-southeast-3 | 715 | 26% | 3.2 | 1 (12-24 17:39Z) |
| us-east-1 | 715 | 79% | 7.0 | 9 (12-24 17:39Z) |
| us-east-2 | 715 | 73% | 6.9 | 9 (12-24 17:39Z) |
| us-west-2 | 715 | 61% | 6.2 | 9 (12-24 17:39Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   199939399999919919993299999999999994993993299239
ap-northeast-2   999999999999969999999199999999999999999899999999
ap-south-1       214111111191111112222222222222229292292221111222
ap-southeast-2   191919199219111111111191969999999911811991191199
ap-southeast-3   115111111111111111111111111111111111111111157131
us-east-1        964964879999658989999976999999999999999998989999
us-east-2        999995999999998599789978999999999999989988997999
us-west-2        499769999999999799567786899999999999789949998999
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
| ap-east-1 ape1-az1 | 483 | 89% | 8.3 | 9 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 426 | 90% | 8.4 | 9 (12-24 10:07Z) |
| ap-east-1 ape1-az3 | 463 | 90% | 8.4 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az1 | 286 | 96% | 8.8 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az2 | 290 | 91% | 8.4 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az4 | 365 | 99% | 8.9 | 9 (12-24 17:39Z) |
| ap-northeast-2 apne2-az1 | 542 | 100% | 9.0 | 9 (12-23 21:15Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 560 | 100% | 9.0 | 9 (12-23 21:15Z) |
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
| us-east-1 use1-az5 | 153 | 99% | 8.9 | 9 (12-24 17:39Z) |
| us-east-1 use1-az6 | 195 | 94% | 8.6 | 9 (12-24 10:07Z) |
| us-east-2 use2-az1 | 271 | 98% | 8.8 | 9 (12-24 17:39Z) |
| us-east-2 use2-az2 | 280 | 99% | 8.9 | 9 (12-24 17:39Z) |
| us-east-2 use2-az3 | 308 | 97% | 8.8 | 9 (12-24 10:07Z) |
| us-west-2 usw2-az1 | 173 | 98% | 8.9 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az2 | 142 | 92% | 8.5 | 9 (12-24 17:39Z) |
| us-west-2 usw2-az3 | 214 | 92% | 8.4 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.694300 | 2026-12-24T17:39:47Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.763500 | 2026-12-24T17:39:47Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.722300 | 2026-12-24T17:39:47Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.753100 | 2026-12-24T17:39:47Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.614200 | 2026-12-24T17:39:47Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.683300 | 2026-12-24T17:39:47Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.627100 | 2026-12-24T17:39:47Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.667800 | 2026-12-24T17:39:47Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596100 | 2026-12-24T17:39:47Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.667300 | 2026-12-24T17:39:47Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.585400 | 2026-12-24T17:39:47Z |
| ap-south-1 | ap-south-1a | Windows | 0.321200 | 2026-12-24T17:39:47Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.728000 | 2026-12-24T17:39:47Z |
| ap-south-1 | ap-south-1b | Windows | 0.359100 | 2026-12-24T17:39:47Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.632000 | 2026-12-24T17:39:47Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.462400 | 2026-12-24T17:39:47Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.602900 | 2026-12-24T17:39:47Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.391700 | 2026-12-24T17:39:47Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.596200 | 2026-12-24T17:39:47Z |
| us-east-1 | us-east-1a | Windows | 0.293400 | 2026-12-24T17:39:47Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.875100 | 2026-12-24T17:39:47Z |
| us-east-1 | us-east-1b | Windows | 0.338600 | 2026-12-24T17:39:47Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.695700 | 2026-12-24T17:39:47Z |
| us-east-1 | us-east-1c | Windows | 0.303900 | 2026-12-24T17:39:47Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.631600 | 2026-12-24T17:39:47Z |
| us-east-1 | us-east-1d | Windows | 0.285900 | 2026-12-24T17:39:47Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.775600 | 2026-12-24T17:39:47Z |
| us-east-1 | us-east-1f | Windows | 0.295700 | 2026-12-24T17:39:47Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.659100 | 2026-12-24T17:39:47Z |
| us-east-2 | us-east-2a | Windows | 0.585400 | 2026-12-24T17:39:47Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.626600 | 2026-12-24T17:39:47Z |
| us-east-2 | us-east-2b | Windows | 0.588400 | 2026-12-24T17:39:47Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.548900 | 2026-12-24T17:39:47Z |
| us-east-2 | us-east-2c | Windows | 0.584400 | 2026-12-24T17:39:47Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.501800 | 2026-12-24T17:39:47Z |
| us-west-2 | us-west-2a | Windows | 0.289600 | 2026-12-24T17:39:47Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.656200 | 2026-12-24T17:39:47Z |
| us-west-2 | us-west-2b | Windows | 0.304900 | 2026-12-24T17:39:47Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.498500 | 2026-12-24T17:39:47Z |
| us-west-2 | us-west-2c | Windows | 0.291800 | 2026-12-24T17:39:47Z |
