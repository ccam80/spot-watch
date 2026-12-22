# Spot placement score log

Generated 2026-12-22 03:51 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 706 | 47% | 5.0 | 1 (12-22 03:51Z) |
| ap-northeast-1 | 706 | 20% | 3.0 | 1 (12-22 03:51Z) |
| ap-northeast-2 | 706 | 70% | 7.0 | 9 (12-22 03:51Z) |
| ap-south-1 | 706 | 6% | 1.8 | 2 (12-22 03:51Z) |
| ap-southeast-2 | 706 | 4% | 1.3 | 1 (12-22 03:51Z) |
| ap-southeast-3 | 706 | 26% | 3.2 | 1 (12-22 03:51Z) |
| us-east-1 | 706 | 13% | 2.8 | 9 (12-22 03:51Z) |
| us-east-2 | 706 | 31% | 3.7 | 9 (12-22 03:51Z) |
| us-west-2 | 706 | 15% | 2.6 | 9 (12-22 03:51Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        199991299919111319999111111111111111111111111111
ap-northeast-1   111271512122111122112212212122111221222221322221
ap-northeast-2   999999999919119999999619999981199999999999999999
ap-south-1       111111111213111111111111112222222122222222222222
ap-southeast-2   111111111111111111111111111111111121111121111111
ap-southeast-3   418389915115111111111111111111111111111111111111
us-east-1        223211223322311112311111123222232339111112399139
us-east-2        489999999112122221996222264222922399532999999219
us-west-2        111259132333331232992342433232323456238999999259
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
| us-west-2 | 3 | 2 | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 209 | 4% | 1.4 | 1 (12-22 03:51Z) |
| ap-east-1 ape1-az2 | 483 | 68% | 6.8 | 1 (12-19 23:49Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 325 | 35% | 4.1 | 1 (12-21 05:20Z) |
| ap-northeast-2 apne2-az1 | 548 | 66% | 6.8 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 618 | 68% | 6.8 | 2 (12-21 14:56Z) |
| ap-northeast-2 apne2-az4 | 660 | 73% | 7.3 | 9 (12-22 03:51Z) |
| ap-south-1 aps1-az1 | 236 | 9% | 1.8 | 1 (12-22 03:51Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 103 | 0% | 1.0 | 1 (12-19 20:12Z) |
| ap-southeast-3 apse3-az1 | 122 | 0% | 1.0 | 1 (12-20 04:47Z) |
| ap-southeast-3 apse3-az3 | 419 | 41% | 4.4 | 1 (12-21 22:31Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 182 | 3% | 1.3 | 1 (12-22 03:51Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 217 | 23% | 2.9 | 9 (12-22 03:51Z) |
| us-east-1 use1-az6 | 195 | 17% | 2.5 | 1 (12-21 22:31Z) |
| us-east-2 use2-az1 | 310 | 44% | 4.6 | 9 (12-22 03:51Z) |
| us-east-2 use2-az2 | 347 | 52% | 5.3 | 9 (12-22 03:51Z) |
| us-east-2 use2-az3 | 379 | 49% | 5.2 | 9 (12-22 03:51Z) |
| us-west-2 usw2-az1 | 258 | 33% | 3.9 | 9 (12-22 03:51Z) |
| us-west-2 usw2-az2 | 176 | 16% | 2.4 | 1 (12-21 22:31Z) |
| us-west-2 usw2-az3 | 295 | 23% | 3.1 | 9 (12-22 03:51Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 706 | 78% | 7.7 | 9 (12-22 03:51Z) |
| ap-northeast-1 | 706 | 75% | 7.2 | 3 (12-22 03:51Z) |
| ap-northeast-2 | 706 | 100% | 9.0 | 9 (12-22 03:51Z) |
| ap-south-1 | 706 | 53% | 5.5 | 2 (12-22 03:51Z) |
| ap-southeast-2 | 706 | 37% | 4.3 | 1 (12-22 03:51Z) |
| ap-southeast-3 | 706 | 26% | 3.2 | 1 (12-22 03:51Z) |
| us-east-1 | 706 | 78% | 7.0 | 9 (12-22 03:51Z) |
| us-east-2 | 706 | 72% | 6.9 | 9 (12-22 03:51Z) |
| us-west-2 | 706 | 60% | 6.2 | 9 (12-22 03:51Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999919199939399999919919993299999999999994993
ap-northeast-2   999999999999999999999969999999199999999999999999
ap-south-1       411111191214111111191111112222222222222229292292
ap-southeast-2   999999919191919199219111111111191969999999911811
ap-southeast-3   418379915115111111111111111111111111111111111111
us-east-1        689999999964964879999658989999976999999999999999
us-east-2        999999999999995999999998599789978999999999999989
us-west-2        685999998499769999999999799567786899999999999789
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
| us-west-2 | 6 | 5 | 5 | 6 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 475 | 89% | 8.3 | 9 (12-22 03:51Z) |
| ap-east-1 ape1-az2 | 422 | 90% | 8.4 | 9 (12-22 03:51Z) |
| ap-east-1 ape1-az3 | 454 | 90% | 8.4 | 9 (12-22 03:51Z) |
| ap-northeast-1 apne1-az1 | 282 | 96% | 8.8 | 9 (12-21 22:31Z) |
| ap-northeast-1 apne1-az2 | 285 | 91% | 8.4 | 9 (12-21 22:31Z) |
| ap-northeast-1 apne1-az4 | 360 | 99% | 8.9 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az1 | 539 | 100% | 9.0 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 556 | 100% | 9.0 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az4 | 440 | 89% | 8.3 | 9 (12-22 03:51Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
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
| us-east-1 use1-az5 | 151 | 99% | 8.9 | 9 (12-22 03:51Z) |
| us-east-1 use1-az6 | 191 | 94% | 8.6 | 9 (12-21 05:20Z) |
| us-east-2 use2-az1 | 265 | 98% | 8.8 | 9 (12-22 03:51Z) |
| us-east-2 use2-az2 | 277 | 99% | 8.9 | 9 (12-22 03:51Z) |
| us-east-2 use2-az3 | 302 | 97% | 8.8 | 9 (12-22 03:51Z) |
| us-west-2 usw2-az1 | 171 | 98% | 8.9 | 9 (12-22 03:51Z) |
| us-west-2 usw2-az2 | 137 | 92% | 8.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az3 | 211 | 91% | 8.4 | 9 (12-22 03:51Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714500 | 2026-12-22T03:51:24Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.796500 | 2026-12-22T03:51:24Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.728800 | 2026-12-22T03:51:24Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.792400 | 2026-12-22T03:51:24Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.613100 | 2026-12-22T03:51:24Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.713900 | 2026-12-22T03:51:24Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.625500 | 2026-12-22T03:51:24Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.708900 | 2026-12-22T03:51:24Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.601800 | 2026-12-22T03:51:24Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.703200 | 2026-12-22T03:51:24Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.593600 | 2026-12-22T03:51:24Z |
| ap-south-1 | ap-south-1a | Windows | 0.327500 | 2026-12-22T03:51:24Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.772700 | 2026-12-22T03:51:24Z |
| ap-south-1 | ap-south-1b | Windows | 0.369900 | 2026-12-22T03:51:24Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.642600 | 2026-12-22T03:51:24Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.443000 | 2026-12-22T03:51:24Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.617100 | 2026-12-22T03:51:24Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.400600 | 2026-12-22T03:51:24Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.615900 | 2026-12-22T03:51:24Z |
| us-east-1 | us-east-1a | Windows | 0.299000 | 2026-12-22T03:51:24Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.900700 | 2026-12-22T03:51:24Z |
| us-east-1 | us-east-1b | Windows | 0.342400 | 2026-12-22T03:51:24Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.730600 | 2026-12-22T03:51:24Z |
| us-east-1 | us-east-1c | Windows | 0.307700 | 2026-12-22T03:51:24Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.679000 | 2026-12-22T03:51:24Z |
| us-east-1 | us-east-1d | Windows | 0.288200 | 2026-12-22T03:51:24Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.818800 | 2026-12-22T03:51:24Z |
| us-east-1 | us-east-1f | Windows | 0.299500 | 2026-12-22T03:51:24Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.689200 | 2026-12-22T03:51:24Z |
| us-east-2 | us-east-2a | Windows | 0.603400 | 2026-12-22T03:51:24Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.597500 | 2026-12-22T03:51:24Z |
| us-east-2 | us-east-2b | Windows | 0.610600 | 2026-12-22T03:51:24Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.568200 | 2026-12-22T03:51:24Z |
| us-east-2 | us-east-2c | Windows | 0.604400 | 2026-12-22T03:51:24Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.529900 | 2026-12-22T03:51:24Z |
| us-west-2 | us-west-2a | Windows | 0.285200 | 2026-12-22T03:51:24Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.679600 | 2026-12-22T03:51:24Z |
| us-west-2 | us-west-2b | Windows | 0.310100 | 2026-12-22T03:51:24Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.508500 | 2026-12-22T03:51:24Z |
| us-west-2 | us-west-2c | Windows | 0.285100 | 2026-12-22T03:51:24Z |
