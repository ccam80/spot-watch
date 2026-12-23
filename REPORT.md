# Spot placement score log

Generated 2026-12-23 21:15 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 712 | 47% | 5.0 | 9 (12-23 21:15Z) |
| ap-northeast-1 | 712 | 20% | 3.0 | 2 (12-23 21:15Z) |
| ap-northeast-2 | 712 | 70% | 7.0 | 9 (12-23 21:15Z) |
| ap-south-1 | 712 | 5% | 1.8 | 1 (12-23 21:15Z) |
| ap-southeast-2 | 712 | 4% | 1.3 | 1 (12-23 21:15Z) |
| ap-southeast-3 | 712 | 26% | 3.2 | 7 (12-23 21:15Z) |
| us-east-1 | 712 | 13% | 2.8 | 1 (12-23 21:15Z) |
| us-east-2 | 712 | 31% | 3.7 | 1 (12-23 21:15Z) |
| us-west-2 | 712 | 15% | 2.6 | 4 (12-23 21:15Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        299919111319999111111111111111111111111111111919
ap-northeast-1   512122111122112212212122111221222221322221122122
ap-northeast-2   999919119999999619999981199999999999999999399899
ap-south-1       111213111111111111112222222122222222222222221111
ap-southeast-2   111111111111111111111111111121111121111111111111
ap-southeast-3   915115111111111111111111111111111111111111111157
us-east-1        223322311112311111123222232339111112399139222121
us-east-2        999112122221996222264222922399532999999219322941
us-west-2        132333331232992342433232323456238999999259911974
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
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
| ap-east-1 ape1-az1 | 213 | 4% | 1.4 | 1 (12-23 21:15Z) |
| ap-east-1 ape1-az2 | 485 | 68% | 6.8 | 9 (12-23 21:15Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 328 | 35% | 4.1 | 1 (12-23 21:15Z) |
| ap-northeast-2 apne2-az1 | 553 | 66% | 6.7 | 7 (12-23 21:15Z) |
| ap-northeast-2 apne2-az3 | 621 | 68% | 6.8 | 8 (12-23 15:42Z) |
| ap-northeast-2 apne2-az4 | 666 | 73% | 7.3 | 9 (12-23 21:15Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 194 | 14% | 2.6 | 1 (12-23 00:23Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 105 | 0% | 1.0 | 1 (12-23 15:42Z) |
| ap-southeast-3 apse3-az1 | 125 | 0% | 1.0 | 1 (12-23 21:15Z) |
| ap-southeast-3 apse3-az3 | 422 | 41% | 4.4 | 7 (12-23 21:15Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 185 | 3% | 1.3 | 1 (12-23 00:23Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 219 | 22% | 2.9 | 1 (12-23 15:42Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 312 | 44% | 4.6 | 9 (12-23 07:07Z) |
| us-east-2 use2-az2 | 350 | 51% | 5.3 | 1 (12-23 21:15Z) |
| us-east-2 use2-az3 | 384 | 49% | 5.1 | 1 (12-23 21:15Z) |
| us-west-2 usw2-az1 | 263 | 33% | 3.9 | 2 (12-23 21:15Z) |
| us-west-2 usw2-az2 | 177 | 16% | 2.4 | 4 (12-23 07:07Z) |
| us-west-2 usw2-az3 | 298 | 23% | 3.1 | 9 (12-23 07:07Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 712 | 79% | 7.7 | 9 (12-23 21:15Z) |
| ap-northeast-1 | 712 | 74% | 7.2 | 9 (12-23 21:15Z) |
| ap-northeast-2 | 712 | 100% | 9.0 | 9 (12-23 21:15Z) |
| ap-south-1 | 712 | 53% | 5.5 | 1 (12-23 21:15Z) |
| ap-southeast-2 | 712 | 37% | 4.3 | 1 (12-23 21:15Z) |
| ap-southeast-3 | 712 | 26% | 3.2 | 7 (12-23 21:15Z) |
| us-east-1 | 712 | 79% | 7.0 | 9 (12-23 21:15Z) |
| us-east-2 | 712 | 72% | 6.9 | 7 (12-23 21:15Z) |
| us-west-2 | 712 | 60% | 6.2 | 8 (12-23 21:15Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   919199939399999919919993299999999999994993993299
ap-northeast-2   999999999999999969999999199999999999999999899999
ap-south-1       191214111111191111112222222222222229292292221111
ap-southeast-2   919191919199219111111111191969999999911811991191
ap-southeast-3   915115111111111111111111111111111111111111111157
us-east-1        999964964879999658989999976999999999999999998989
us-east-2        999999995999999998599789978999999999999989988997
us-west-2        998499769999999999799567786899999999999789949998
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
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 6 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 481 | 89% | 8.3 | 9 (12-23 21:15Z) |
| ap-east-1 ape1-az2 | 425 | 90% | 8.4 | 9 (12-23 07:07Z) |
| ap-east-1 ape1-az3 | 460 | 90% | 8.4 | 9 (12-23 21:15Z) |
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
| us-east-1 use1-az2 | 169 | 99% | 8.9 | 9 (12-23 21:15Z) |
| us-east-1 use1-az4 | 200 | 90% | 8.4 | 3 (12-23 00:23Z) |
| us-east-1 use1-az5 | 152 | 99% | 8.9 | 9 (12-23 21:15Z) |
| us-east-1 use1-az6 | 193 | 94% | 8.6 | 9 (12-23 07:07Z) |
| us-east-2 use2-az1 | 268 | 98% | 8.8 | 9 (12-23 15:42Z) |
| us-east-2 use2-az2 | 278 | 99% | 8.9 | 9 (12-23 07:07Z) |
| us-east-2 use2-az3 | 306 | 97% | 8.8 | 9 (12-23 15:42Z) |
| us-west-2 usw2-az1 | 173 | 98% | 8.9 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az2 | 139 | 92% | 8.4 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az3 | 214 | 92% | 8.4 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.698500 | 2026-12-23T21:15:08Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.773700 | 2026-12-23T21:15:08Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.726100 | 2026-12-23T21:15:08Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.767800 | 2026-12-23T21:15:08Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.607600 | 2026-12-23T21:15:08Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.694300 | 2026-12-23T21:15:08Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.624400 | 2026-12-23T21:15:08Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.686600 | 2026-12-23T21:15:08Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596700 | 2026-12-23T21:15:08Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.674200 | 2026-12-23T21:15:08Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.587700 | 2026-12-23T21:15:08Z |
| ap-south-1 | ap-south-1a | Windows | 0.323400 | 2026-12-23T21:15:08Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.740700 | 2026-12-23T21:15:08Z |
| ap-south-1 | ap-south-1b | Windows | 0.366400 | 2026-12-23T21:15:08Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.632100 | 2026-12-23T21:15:08Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.455200 | 2026-12-23T21:15:08Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.604000 | 2026-12-23T21:15:08Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.394300 | 2026-12-23T21:15:08Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.602700 | 2026-12-23T21:15:08Z |
| us-east-1 | us-east-1a | Windows | 0.294600 | 2026-12-23T21:15:08Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.886000 | 2026-12-23T21:15:08Z |
| us-east-1 | us-east-1b | Windows | 0.341000 | 2026-12-23T21:15:08Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.705100 | 2026-12-23T21:15:08Z |
| us-east-1 | us-east-1c | Windows | 0.305600 | 2026-12-23T21:15:08Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.641900 | 2026-12-23T21:15:08Z |
| us-east-1 | us-east-1d | Windows | 0.285200 | 2026-12-23T21:15:08Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.780300 | 2026-12-23T21:15:08Z |
| us-east-1 | us-east-1f | Windows | 0.295400 | 2026-12-23T21:15:08Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.670100 | 2026-12-23T21:15:08Z |
| us-east-2 | us-east-2a | Windows | 0.591600 | 2026-12-23T21:15:08Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.621000 | 2026-12-23T21:15:08Z |
| us-east-2 | us-east-2b | Windows | 0.595100 | 2026-12-23T21:15:08Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.551300 | 2026-12-23T21:15:08Z |
| us-east-2 | us-east-2c | Windows | 0.589500 | 2026-12-23T21:15:08Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.507700 | 2026-12-23T21:15:08Z |
| us-west-2 | us-west-2a | Windows | 0.287900 | 2026-12-23T21:15:08Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.660000 | 2026-12-23T21:15:08Z |
| us-west-2 | us-west-2b | Windows | 0.307900 | 2026-12-23T21:15:08Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.501400 | 2026-12-23T21:15:08Z |
| us-west-2 | us-west-2c | Windows | 0.290200 | 2026-12-23T21:15:08Z |
