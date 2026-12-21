# Spot placement score log

Generated 2026-12-21 05:20 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 703 | 47% | 5.0 | 1 (12-21 05:20Z) |
| ap-northeast-1 | 703 | 20% | 3.0 | 2 (12-21 05:20Z) |
| ap-northeast-2 | 703 | 70% | 7.0 | 9 (12-21 05:20Z) |
| ap-south-1 | 703 | 6% | 1.8 | 2 (12-21 05:20Z) |
| ap-southeast-2 | 703 | 4% | 1.3 | 1 (12-21 05:20Z) |
| ap-southeast-3 | 703 | 26% | 3.2 | 1 (12-21 05:20Z) |
| us-east-1 | 703 | 13% | 2.8 | 9 (12-21 05:20Z) |
| us-east-2 | 703 | 31% | 3.7 | 9 (12-21 05:20Z) |
| us-west-2 | 703 | 15% | 2.6 | 9 (12-21 05:20Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        119199991299919111319999111111111111111111111111
ap-northeast-1   321111271512122111122112212212122111221222221322
ap-northeast-2   139999999999919119999999619999981199999999999999
ap-south-1       111111111111213111111111111112222222122222222222
ap-southeast-2   111111111111111111111111111111111111121111121111
ap-southeast-3   811418389915115111111111111111111111111111111111
us-east-1        223223211223322311112311111123222232339111112399
us-east-2        229489999999112122221996222264222922399532999999
us-west-2        212111259132333331232992342433232323456238999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 207 | 4% | 1.4 | 1 (12-20 04:47Z) |
| ap-east-1 ape1-az2 | 483 | 68% | 6.8 | 1 (12-19 23:49Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 325 | 35% | 4.1 | 1 (12-21 05:20Z) |
| ap-northeast-2 apne2-az1 | 546 | 66% | 6.7 | 9 (12-20 23:25Z) |
| ap-northeast-2 apne2-az3 | 617 | 69% | 6.9 | 9 (12-20 19:57Z) |
| ap-northeast-2 apne2-az4 | 657 | 73% | 7.3 | 8 (12-21 05:20Z) |
| ap-south-1 aps1-az1 | 233 | 9% | 1.8 | 1 (12-19 16:55Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 103 | 0% | 1.0 | 1 (12-19 20:12Z) |
| ap-southeast-3 apse3-az1 | 122 | 0% | 1.0 | 1 (12-20 04:47Z) |
| ap-southeast-3 apse3-az3 | 418 | 41% | 4.4 | 1 (12-20 16:04Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 180 | 3% | 1.3 | 9 (12-21 05:20Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 216 | 22% | 2.9 | 9 (12-21 05:20Z) |
| us-east-1 use1-az6 | 193 | 17% | 2.5 | 9 (12-21 05:20Z) |
| us-east-2 use2-az1 | 308 | 44% | 4.6 | 9 (12-21 05:20Z) |
| us-east-2 use2-az2 | 344 | 52% | 5.3 | 9 (12-21 05:20Z) |
| us-east-2 use2-az3 | 377 | 49% | 5.2 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az1 | 255 | 33% | 3.9 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az2 | 175 | 17% | 2.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az3 | 293 | 23% | 3.1 | 9 (12-20 23:25Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 703 | 78% | 7.7 | 9 (12-21 05:20Z) |
| ap-northeast-1 | 703 | 75% | 7.2 | 4 (12-21 05:20Z) |
| ap-northeast-2 | 703 | 100% | 9.0 | 9 (12-21 05:20Z) |
| ap-south-1 | 703 | 53% | 5.6 | 2 (12-21 05:20Z) |
| ap-southeast-2 | 703 | 37% | 4.3 | 1 (12-21 05:20Z) |
| ap-southeast-3 | 703 | 26% | 3.2 | 1 (12-21 05:20Z) |
| us-east-1 | 703 | 78% | 7.0 | 9 (12-21 05:20Z) |
| us-east-2 | 703 | 72% | 6.9 | 9 (12-21 05:20Z) |
| us-west-2 | 703 | 60% | 6.1 | 9 (12-21 05:20Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   991999999919199939399999919919993299999999999994
ap-northeast-2   999999999999999999999999969999999199999999999999
ap-south-1       111411111191214111111191111112222222222222229292
ap-southeast-2   991999999919191919199219111111111191969999999911
ap-southeast-3   811418379915115111111111111111111111111111111111
us-east-1        889689999999964964879999658989999976999999999999
us-east-2        889999999999999995999999998599789978999999999999
us-west-2        548685999998499769999999999799567786899999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 472 | 89% | 8.3 | 9 (12-21 05:20Z) |
| ap-east-1 ape1-az2 | 419 | 90% | 8.4 | 9 (12-21 05:20Z) |
| ap-east-1 ape1-az3 | 451 | 90% | 8.4 | 9 (12-21 05:20Z) |
| ap-northeast-1 apne1-az1 | 280 | 96% | 8.8 | 9 (12-20 23:25Z) |
| ap-northeast-1 apne1-az2 | 283 | 90% | 8.4 | 9 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 358 | 99% | 8.9 | 9 (12-20 19:57Z) |
| ap-northeast-2 apne2-az1 | 537 | 100% | 9.0 | 9 (12-20 19:57Z) |
| ap-northeast-2 apne2-az2 | 149 | 89% | 8.3 | 9 (12-19 23:49Z) |
| ap-northeast-2 apne2-az3 | 554 | 100% | 9.0 | 9 (12-20 23:25Z) |
| ap-northeast-2 apne2-az4 | 438 | 89% | 8.3 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 141 | 93% | 8.6 | 9 (12-20 19:57Z) |
| ap-southeast-2 apse2-az2 | 4 | 75% | 7.5 | 9 (12-19 20:12Z) |
| ap-southeast-2 apse2-az3 | 127 | 89% | 8.3 | 9 (12-20 16:04Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 168 | 99% | 8.9 | 9 (12-20 23:25Z) |
| us-east-1 use1-az4 | 198 | 91% | 8.4 | 9 (12-20 23:25Z) |
| us-east-1 use1-az5 | 150 | 99% | 8.9 | 9 (12-21 05:20Z) |
| us-east-1 use1-az6 | 191 | 94% | 8.6 | 9 (12-21 05:20Z) |
| us-east-2 use2-az1 | 263 | 98% | 8.8 | 9 (12-21 05:20Z) |
| us-east-2 use2-az2 | 276 | 99% | 8.9 | 9 (12-21 05:20Z) |
| us-east-2 use2-az3 | 301 | 97% | 8.8 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az1 | 170 | 98% | 8.9 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az2 | 137 | 92% | 8.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az3 | 210 | 91% | 8.4 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.713900 | 2026-12-21T05:20:52Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.814700 | 2026-12-21T05:20:52Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.734600 | 2026-12-21T05:20:52Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.801700 | 2026-12-21T05:20:52Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.606900 | 2026-12-21T05:20:52Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.715500 | 2026-12-21T05:20:52Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.620100 | 2026-12-21T05:20:52Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.717000 | 2026-12-21T05:20:52Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.600600 | 2026-12-21T05:20:52Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.713000 | 2026-12-21T05:20:52Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.604900 | 2026-12-21T05:20:52Z |
| ap-south-1 | ap-south-1a | Windows | 0.328900 | 2026-12-21T05:20:52Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.796800 | 2026-12-21T05:20:52Z |
| ap-south-1 | ap-south-1b | Windows | 0.372200 | 2026-12-21T05:20:52Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.639100 | 2026-12-21T05:20:52Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.439500 | 2026-12-21T05:20:52Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.626800 | 2026-12-21T05:20:52Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.403800 | 2026-12-21T05:20:52Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.621700 | 2026-12-21T05:20:52Z |
| us-east-1 | us-east-1a | Windows | 0.302700 | 2026-12-21T05:20:52Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.913100 | 2026-12-21T05:20:52Z |
| us-east-1 | us-east-1b | Windows | 0.338300 | 2026-12-21T05:20:52Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.746600 | 2026-12-21T05:20:52Z |
| us-east-1 | us-east-1c | Windows | 0.304900 | 2026-12-21T05:20:52Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.691000 | 2026-12-21T05:20:52Z |
| us-east-1 | us-east-1d | Windows | 0.290100 | 2026-12-21T05:20:52Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.833500 | 2026-12-21T05:20:52Z |
| us-east-1 | us-east-1f | Windows | 0.298200 | 2026-12-21T05:20:52Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.679700 | 2026-12-21T05:20:52Z |
| us-east-2 | us-east-2a | Windows | 0.615100 | 2026-12-21T05:20:52Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.589700 | 2026-12-21T05:20:52Z |
| us-east-2 | us-east-2b | Windows | 0.622200 | 2026-12-21T05:20:52Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.557200 | 2026-12-21T05:20:52Z |
| us-east-2 | us-east-2c | Windows | 0.618700 | 2026-12-21T05:20:52Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.536200 | 2026-12-21T05:20:52Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-21T05:20:52Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.686600 | 2026-12-21T05:20:52Z |
| us-west-2 | us-west-2b | Windows | 0.311400 | 2026-12-21T05:20:52Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.501700 | 2026-12-21T05:20:52Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-21T05:20:52Z |
