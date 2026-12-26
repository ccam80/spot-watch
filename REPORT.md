# Spot placement score log

Generated 2026-12-26 20:47 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 724 | 48% | 5.1 | 9 (12-26 20:47Z) |
| ap-northeast-1 | 724 | 20% | 3.0 | 2 (12-26 20:47Z) |
| ap-northeast-2 | 724 | 70% | 7.0 | 9 (12-26 20:47Z) |
| ap-south-1 | 724 | 5% | 1.8 | 1 (12-26 20:47Z) |
| ap-southeast-2 | 724 | 4% | 1.3 | 9 (12-26 20:47Z) |
| ap-southeast-3 | 724 | 26% | 3.2 | 9 (12-26 20:47Z) |
| us-east-1 | 724 | 13% | 2.9 | 9 (12-26 20:47Z) |
| us-east-2 | 724 | 32% | 3.8 | 9 (12-26 20:47Z) |
| us-west-2 | 724 | 17% | 2.7 | 9 (12-26 20:47Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999111111111111111111111111111111919999999999999
ap-northeast-1   112212212122111221222221322221122122112211221172
ap-northeast-2   999619999981199999999999999999399899399999999999
ap-south-1       111111112222222122222222222222221111222111111111
ap-southeast-2   111111111111111121111121111111111111111111111119
ap-southeast-3   111111111111111111111111111111111157131728695699
us-east-1        311111123222232339111112399139222121231992999119
us-east-2        996222264222922399532999999219322941999999999999
us-west-2        992342433232323456238999999259911974992999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 6 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 3 | 3 | 2 | 2 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 4 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 7 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 4 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 215 | 4% | 1.4 | 1 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 497 | 69% | 6.8 | 9 (12-26 20:47Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 331 | 35% | 4.1 | 6 (12-26 16:15Z) |
| ap-northeast-2 apne2-az1 | 556 | 66% | 6.7 | 4 (12-26 16:15Z) |
| ap-northeast-2 apne2-az3 | 622 | 68% | 6.8 | 2 (12-26 16:15Z) |
| ap-northeast-2 apne2-az4 | 677 | 74% | 7.3 | 9 (12-26 20:47Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 181 | 14% | 2.1 | 9 (12-26 20:47Z) |
| ap-southeast-2 apse2-az2 | 106 | 0% | 1.0 | 1 (12-26 09:44Z) |
| ap-southeast-3 apse3-az1 | 127 | 0% | 1.0 | 1 (12-25 02:59Z) |
| ap-southeast-3 apse3-az3 | 430 | 42% | 4.5 | 9 (12-26 20:47Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 189 | 4% | 1.4 | 9 (12-25 22:45Z) |
| us-east-1 use1-az4 | 266 | 17% | 2.6 | 9 (12-26 02:54Z) |
| us-east-1 use1-az5 | 226 | 24% | 3.0 | 9 (12-26 20:47Z) |
| us-east-1 use1-az6 | 198 | 17% | 2.5 | 9 (12-26 20:47Z) |
| us-east-2 use2-az1 | 322 | 46% | 4.8 | 9 (12-26 16:15Z) |
| us-east-2 use2-az2 | 361 | 53% | 5.4 | 9 (12-26 20:47Z) |
| us-east-2 use2-az3 | 396 | 50% | 5.3 | 9 (12-26 20:47Z) |
| us-west-2 usw2-az1 | 273 | 35% | 4.0 | 9 (12-26 20:47Z) |
| us-west-2 usw2-az2 | 184 | 20% | 2.7 | 9 (12-26 09:44Z) |
| us-west-2 usw2-az3 | 308 | 26% | 3.3 | 9 (12-26 20:47Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 724 | 79% | 7.7 | 9 (12-26 20:47Z) |
| ap-northeast-1 | 724 | 74% | 7.2 | 9 (12-26 20:47Z) |
| ap-northeast-2 | 724 | 100% | 9.0 | 9 (12-26 20:47Z) |
| ap-south-1 | 724 | 52% | 5.4 | 1 (12-26 20:47Z) |
| ap-southeast-2 | 724 | 38% | 4.4 | 9 (12-26 20:47Z) |
| ap-southeast-3 | 724 | 26% | 3.2 | 9 (12-26 20:47Z) |
| us-east-1 | 724 | 79% | 7.0 | 9 (12-26 20:47Z) |
| us-east-2 | 724 | 73% | 7.0 | 9 (12-26 20:47Z) |
| us-west-2 | 724 | 61% | 6.2 | 9 (12-26 20:47Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999919919993299999999999994993993299239919999999
ap-northeast-2   999969999999199999999999999999899999999999999999
ap-south-1       191111112222222222222229292292221111222111111111
ap-southeast-2   219111111111191969999999911811991191199199542999
ap-southeast-3   111111111111111111111111111111111157131728695699
us-east-1        999658989999976999999999999999998989999999999999
us-east-2        999998599789978999999999999989988997999999999999
us-west-2        999999799567786899999999999789949998999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 4 | 5 | 7 | 7 | 7 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 7 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 6 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 487 | 89% | 8.3 | 9 (12-26 02:54Z) |
| ap-east-1 ape1-az2 | 430 | 90% | 8.4 | 9 (12-26 16:15Z) |
| ap-east-1 ape1-az3 | 469 | 91% | 8.4 | 9 (12-26 20:47Z) |
| ap-northeast-1 apne1-az1 | 286 | 96% | 8.8 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az2 | 294 | 91% | 8.4 | 9 (12-26 20:47Z) |
| ap-northeast-1 apne1-az4 | 368 | 99% | 8.9 | 9 (12-26 02:54Z) |
| ap-northeast-2 apne2-az1 | 546 | 100% | 9.0 | 9 (12-26 20:47Z) |
| ap-northeast-2 apne2-az2 | 151 | 89% | 8.3 | 9 (12-25 22:45Z) |
| ap-northeast-2 apne2-az3 | 563 | 100% | 9.0 | 9 (12-26 02:54Z) |
| ap-northeast-2 apne2-az4 | 448 | 90% | 8.4 | 9 (12-26 09:44Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 146 | 93% | 8.6 | 9 (12-26 16:15Z) |
| ap-southeast-2 apse2-az2 | 5 | 80% | 7.8 | 9 (12-24 10:07Z) |
| ap-southeast-2 apse2-az3 | 130 | 89% | 8.3 | 9 (12-26 16:15Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 84 | 46% | 5.5 | 9 (12-26 20:47Z) |
| us-east-1 use1-az1 | 46 | 63% | 6.3 | 9 (12-26 16:15Z) |
| us-east-1 use1-az2 | 178 | 99% | 8.9 | 9 (12-26 20:47Z) |
| us-east-1 use1-az4 | 204 | 91% | 8.4 | 9 (12-26 16:15Z) |
| us-east-1 use1-az5 | 157 | 99% | 8.9 | 9 (12-26 20:47Z) |
| us-east-1 use1-az6 | 202 | 94% | 8.6 | 9 (12-26 20:47Z) |
| us-east-2 use2-az1 | 277 | 98% | 8.8 | 9 (12-26 20:47Z) |
| us-east-2 use2-az2 | 282 | 99% | 8.9 | 9 (12-26 16:15Z) |
| us-east-2 use2-az3 | 314 | 97% | 8.8 | 9 (12-26 09:44Z) |
| us-west-2 usw2-az1 | 175 | 98% | 8.9 | 9 (12-26 16:15Z) |
| us-west-2 usw2-az2 | 148 | 93% | 8.5 | 9 (12-26 20:47Z) |
| us-west-2 usw2-az3 | 219 | 92% | 8.4 | 9 (12-26 20:47Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.689300 | 2026-12-26T20:47:22Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.749800 | 2026-12-26T20:47:22Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.712800 | 2026-12-26T20:47:22Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.719300 | 2026-12-26T20:47:22Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.628200 | 2026-12-26T20:47:22Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.663700 | 2026-12-26T20:47:22Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.635100 | 2026-12-26T20:47:22Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.650900 | 2026-12-26T20:47:22Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.594100 | 2026-12-26T20:47:22Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.651600 | 2026-12-26T20:47:22Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.583600 | 2026-12-26T20:47:22Z |
| ap-south-1 | ap-south-1a | Windows | 0.315900 | 2026-12-26T20:47:22Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.702300 | 2026-12-26T20:47:22Z |
| ap-south-1 | ap-south-1b | Windows | 0.351800 | 2026-12-26T20:47:22Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.628000 | 2026-12-26T20:47:22Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.475200 | 2026-12-26T20:47:22Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.597600 | 2026-12-26T20:47:22Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.384400 | 2026-12-26T20:47:22Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.567000 | 2026-12-26T20:47:22Z |
| us-east-1 | us-east-1a | Windows | 0.287800 | 2026-12-26T20:47:22Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.843700 | 2026-12-26T20:47:22Z |
| us-east-1 | us-east-1b | Windows | 0.328400 | 2026-12-26T20:47:22Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.661400 | 2026-12-26T20:47:22Z |
| us-east-1 | us-east-1c | Windows | 0.299200 | 2026-12-26T20:47:22Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.598200 | 2026-12-26T20:47:22Z |
| us-east-1 | us-east-1d | Windows | 0.287500 | 2026-12-26T20:47:22Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.734200 | 2026-12-26T20:47:22Z |
| us-east-1 | us-east-1f | Windows | 0.294100 | 2026-12-26T20:47:22Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.623900 | 2026-12-26T20:47:22Z |
| us-east-2 | us-east-2a | Windows | 0.573300 | 2026-12-26T20:47:22Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.609500 | 2026-12-26T20:47:22Z |
| us-east-2 | us-east-2b | Windows | 0.574800 | 2026-12-26T20:47:22Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.524200 | 2026-12-26T20:47:22Z |
| us-east-2 | us-east-2c | Windows | 0.563100 | 2026-12-26T20:47:22Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.495200 | 2026-12-26T20:47:22Z |
| us-west-2 | us-west-2a | Windows | 0.293700 | 2026-12-26T20:47:22Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.640200 | 2026-12-26T20:47:22Z |
| us-west-2 | us-west-2b | Windows | 0.299500 | 2026-12-26T20:47:22Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.490000 | 2026-12-26T20:47:22Z |
| us-west-2 | us-west-2c | Windows | 0.295900 | 2026-12-26T20:47:22Z |
