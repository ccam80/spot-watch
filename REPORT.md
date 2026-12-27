# Spot placement score log

Generated 2026-12-27 14:27 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 727 | 48% | 5.1 | 9 (12-27 14:27Z) |
| ap-northeast-1 | 727 | 20% | 3.0 | 1 (12-27 14:27Z) |
| ap-northeast-2 | 727 | 70% | 7.0 | 9 (12-27 14:27Z) |
| ap-south-1 | 727 | 5% | 1.8 | 1 (12-27 14:27Z) |
| ap-southeast-2 | 727 | 5% | 1.3 | 8 (12-27 14:27Z) |
| ap-southeast-3 | 727 | 27% | 3.2 | 9 (12-27 14:27Z) |
| us-east-1 | 727 | 14% | 2.9 | 9 (12-27 14:27Z) |
| us-east-2 | 727 | 32% | 3.8 | 9 (12-27 14:27Z) |
| us-west-2 | 727 | 17% | 2.7 | 9 (12-27 14:27Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111111111111111111111111111919999999999999999
ap-northeast-1   212212122111221222221322221122122112211221172111
ap-northeast-2   619999981199999999999999999399899399999999999999
ap-south-1       111112222222122222222222222221111222111111111111
ap-southeast-2   111111111111121111121111111111111111111111119118
ap-southeast-3   111111111111111111111111111111157131728695699969
us-east-1        111123222232339111112399139222121231992999119999
us-east-2        222264222922399532999999219322941999999999999999
us-west-2        342433232323456238999999259911974992999999999999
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
| us-east-2 | 3 | 4 | 4 | 3 | 3 | 5 | 6 | 7 | 4 | 5 | 7 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 4 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 215 | 4% | 1.4 | 1 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 500 | 69% | 6.8 | 9 (12-27 14:27Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 331 | 35% | 4.1 | 6 (12-26 16:15Z) |
| ap-northeast-2 apne2-az1 | 556 | 66% | 6.7 | 4 (12-26 16:15Z) |
| ap-northeast-2 apne2-az3 | 622 | 68% | 6.8 | 2 (12-26 16:15Z) |
| ap-northeast-2 apne2-az4 | 679 | 74% | 7.3 | 9 (12-27 14:27Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 181 | 14% | 2.1 | 9 (12-26 20:47Z) |
| ap-southeast-2 apse2-az2 | 106 | 0% | 1.0 | 1 (12-26 09:44Z) |
| ap-southeast-3 apse3-az1 | 127 | 0% | 1.0 | 1 (12-25 02:59Z) |
| ap-southeast-3 apse3-az3 | 432 | 42% | 4.5 | 9 (12-27 14:27Z) |
| us-east-1 use1-az1 | 148 | 1% | 1.1 | 9 (12-27 07:03Z) |
| us-east-1 use1-az2 | 191 | 5% | 1.5 | 9 (12-27 07:03Z) |
| us-east-1 use1-az4 | 267 | 17% | 2.6 | 9 (12-27 00:36Z) |
| us-east-1 use1-az5 | 228 | 25% | 3.1 | 9 (12-27 14:27Z) |
| us-east-1 use1-az6 | 199 | 18% | 2.5 | 9 (12-27 07:03Z) |
| us-east-2 use2-az1 | 325 | 46% | 4.8 | 9 (12-27 14:27Z) |
| us-east-2 use2-az2 | 363 | 53% | 5.4 | 9 (12-27 14:27Z) |
| us-east-2 use2-az3 | 399 | 51% | 5.3 | 9 (12-27 14:27Z) |
| us-west-2 usw2-az1 | 276 | 36% | 4.1 | 9 (12-27 14:27Z) |
| us-west-2 usw2-az2 | 187 | 21% | 2.8 | 9 (12-27 14:27Z) |
| us-west-2 usw2-az3 | 310 | 26% | 3.3 | 9 (12-27 14:27Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 727 | 79% | 7.7 | 9 (12-27 14:27Z) |
| ap-northeast-1 | 727 | 75% | 7.2 | 9 (12-27 14:27Z) |
| ap-northeast-2 | 727 | 100% | 9.0 | 9 (12-27 14:27Z) |
| ap-south-1 | 727 | 52% | 5.4 | 1 (12-27 14:27Z) |
| ap-southeast-2 | 727 | 38% | 4.4 | 9 (12-27 14:27Z) |
| ap-southeast-3 | 727 | 27% | 3.2 | 9 (12-27 14:27Z) |
| us-east-1 | 727 | 79% | 7.0 | 9 (12-27 14:27Z) |
| us-east-2 | 727 | 73% | 7.0 | 9 (12-27 14:27Z) |
| us-west-2 | 727 | 61% | 6.2 | 9 (12-27 14:27Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   919919993299999999999994993993299239919999999999
ap-northeast-2   969999999199999999999999999899999999999999999999
ap-south-1       111112222222222222229292292221111222111111111111
ap-southeast-2   111111111191969999999911811991191199199542999919
ap-southeast-3   111111111111111111111111111111157131728695699969
us-east-1        658989999976999999999999999998989999999999999999
us-east-2        998599789978999999999999989988997999999999999999
us-west-2        999799567786899999999999789949998999999999999999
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
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 6 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 488 | 89% | 8.3 | 9 (12-27 00:36Z) |
| ap-east-1 ape1-az2 | 431 | 90% | 8.4 | 9 (12-27 07:03Z) |
| ap-east-1 ape1-az3 | 471 | 91% | 8.4 | 9 (12-27 14:27Z) |
| ap-northeast-1 apne1-az1 | 287 | 96% | 8.8 | 9 (12-27 00:36Z) |
| ap-northeast-1 apne1-az2 | 296 | 91% | 8.4 | 9 (12-27 14:27Z) |
| ap-northeast-1 apne1-az4 | 370 | 99% | 8.9 | 9 (12-27 07:03Z) |
| ap-northeast-2 apne2-az1 | 548 | 100% | 9.0 | 9 (12-27 14:27Z) |
| ap-northeast-2 apne2-az2 | 152 | 89% | 8.3 | 9 (12-27 07:03Z) |
| ap-northeast-2 apne2-az3 | 564 | 100% | 9.0 | 9 (12-27 14:27Z) |
| ap-northeast-2 apne2-az4 | 448 | 90% | 8.4 | 9 (12-26 09:44Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 146 | 93% | 8.6 | 9 (12-26 16:15Z) |
| ap-southeast-2 apse2-az2 | 5 | 80% | 7.8 | 9 (12-24 10:07Z) |
| ap-southeast-2 apse2-az3 | 131 | 89% | 8.3 | 9 (12-27 14:27Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 86 | 48% | 5.6 | 9 (12-27 14:27Z) |
| us-east-1 use1-az1 | 47 | 64% | 6.4 | 9 (12-27 07:03Z) |
| us-east-1 use1-az2 | 178 | 99% | 8.9 | 9 (12-26 20:47Z) |
| us-east-1 use1-az4 | 205 | 91% | 8.4 | 9 (12-27 07:03Z) |
| us-east-1 use1-az5 | 160 | 99% | 8.9 | 9 (12-27 14:27Z) |
| us-east-1 use1-az6 | 202 | 94% | 8.6 | 9 (12-26 20:47Z) |
| us-east-2 use2-az1 | 279 | 98% | 8.8 | 9 (12-27 14:27Z) |
| us-east-2 use2-az2 | 284 | 99% | 8.9 | 9 (12-27 07:03Z) |
| us-east-2 use2-az3 | 314 | 97% | 8.8 | 9 (12-26 09:44Z) |
| us-west-2 usw2-az1 | 176 | 98% | 8.9 | 9 (12-27 07:03Z) |
| us-west-2 usw2-az2 | 150 | 93% | 8.5 | 9 (12-27 14:27Z) |
| us-west-2 usw2-az3 | 221 | 92% | 8.4 | 9 (12-27 14:27Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.687400 | 2026-12-27T14:27:21Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.743100 | 2026-12-27T14:27:21Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.707000 | 2026-12-27T14:27:21Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.711800 | 2026-12-27T14:27:21Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.635900 | 2026-12-27T14:27:21Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.659700 | 2026-12-27T14:27:21Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.646000 | 2026-12-27T14:27:21Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.643200 | 2026-12-27T14:27:21Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.593300 | 2026-12-27T14:27:21Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.641700 | 2026-12-27T14:27:21Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.590700 | 2026-12-27T14:27:21Z |
| ap-south-1 | ap-south-1a | Windows | 0.314000 | 2026-12-27T14:27:21Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.693200 | 2026-12-27T14:27:21Z |
| ap-south-1 | ap-south-1b | Windows | 0.349400 | 2026-12-27T14:27:21Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.628300 | 2026-12-27T14:27:21Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.476000 | 2026-12-27T14:27:21Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.594700 | 2026-12-27T14:27:21Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.378600 | 2026-12-27T14:27:21Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.560500 | 2026-12-27T14:27:21Z |
| us-east-1 | us-east-1a | Windows | 0.286700 | 2026-12-27T14:27:21Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.828900 | 2026-12-27T14:27:21Z |
| us-east-1 | us-east-1b | Windows | 0.325500 | 2026-12-27T14:27:21Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.649300 | 2026-12-27T14:27:21Z |
| us-east-1 | us-east-1c | Windows | 0.297100 | 2026-12-27T14:27:21Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.593900 | 2026-12-27T14:27:21Z |
| us-east-1 | us-east-1d | Windows | 0.287100 | 2026-12-27T14:27:21Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.718000 | 2026-12-27T14:27:21Z |
| us-east-1 | us-east-1f | Windows | 0.292600 | 2026-12-27T14:27:21Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.616000 | 2026-12-27T14:27:21Z |
| us-east-2 | us-east-2a | Windows | 0.562800 | 2026-12-27T14:27:21Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.603500 | 2026-12-27T14:27:21Z |
| us-east-2 | us-east-2b | Windows | 0.568700 | 2026-12-27T14:27:21Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.521100 | 2026-12-27T14:27:21Z |
| us-east-2 | us-east-2c | Windows | 0.557300 | 2026-12-27T14:27:21Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.494500 | 2026-12-27T14:27:21Z |
| us-west-2 | us-west-2a | Windows | 0.296000 | 2026-12-27T14:27:21Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.634900 | 2026-12-27T14:27:21Z |
| us-west-2 | us-west-2b | Windows | 0.297300 | 2026-12-27T14:27:21Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.485100 | 2026-12-27T14:27:21Z |
| us-west-2 | us-west-2c | Windows | 0.297300 | 2026-12-27T14:27:21Z |
