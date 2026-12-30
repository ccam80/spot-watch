# Spot placement score log

Generated 2026-12-30 08:18 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 789 | 52% | 5.4 | 9 (12-30 08:18Z) |
| ap-northeast-1 | 789 | 18% | 2.9 | 2 (12-30 08:18Z) |
| ap-northeast-2 | 789 | 72% | 7.1 | 2 (12-30 08:18Z) |
| ap-south-1 | 789 | 5% | 1.8 | 1 (12-30 08:18Z) |
| ap-southeast-2 | 789 | 5% | 1.3 | 1 (12-30 08:18Z) |
| ap-southeast-3 | 789 | 31% | 3.5 | 1 (12-30 08:18Z) |
| us-east-1 | 789 | 17% | 3.1 | 1 (12-30 08:18Z) |
| us-east-2 | 789 | 37% | 4.2 | 9 (12-30 08:18Z) |
| us-west-2 | 789 | 22% | 3.1 | 9 (12-30 08:18Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222222222222222222222222
ap-northeast-2   898999999999999999999456768999999999999998987212
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111189111111121111111111111186111111111111111111
ap-southeast-3   485999999889999988455717788999988689889858448411
us-east-1        222299929939999999999922222232222222222211119911
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999919138499999996999999999999922225339999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 6 | 5 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 4 | 3 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 4 | 4 | 3 | 5 | 6 | 7 | 5 | 6 | 7 | 4 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 4 |
| us-west-2 | 3 | 3 | 4 | 5 | 4 | 3 | 4 | 4 | 4 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 220 | 4% | 1.4 | 1 (12-30 07:14Z) |
| ap-east-1 ape1-az2 | 562 | 73% | 7.1 | 9 (12-30 08:18Z) |
| ap-northeast-1 apne1-az1 | 199 | 11% | 2.0 | 1 (12-29 19:12Z) |
| ap-northeast-1 apne1-az4 | 335 | 35% | 4.0 | 1 (12-29 22:12Z) |
| ap-northeast-2 apne2-az1 | 567 | 65% | 6.7 | 1 (12-30 07:14Z) |
| ap-northeast-2 apne2-az3 | 631 | 68% | 6.8 | 1 (12-29 21:12Z) |
| ap-northeast-2 apne2-az4 | 738 | 75% | 7.4 | 2 (12-30 08:18Z) |
| ap-south-1 aps1-az1 | 247 | 9% | 1.8 | 1 (12-30 01:14Z) |
| ap-south-1 aps1-az3 | 197 | 14% | 2.6 | 1 (12-30 02:18Z) |
| ap-southeast-2 apse2-az1 | 187 | 16% | 2.2 | 1 (12-29 20:14Z) |
| ap-southeast-2 apse2-az2 | 109 | 0% | 1.0 | 1 (12-30 03:16Z) |
| ap-southeast-3 apse3-az1 | 133 | 0% | 1.0 | 1 (12-29 17:12Z) |
| ap-southeast-3 apse3-az3 | 479 | 46% | 4.8 | 1 (12-30 08:18Z) |
| us-east-1 use1-az1 | 153 | 1% | 1.1 | 1 (12-30 08:18Z) |
| us-east-1 use1-az2 | 196 | 5% | 1.5 | 1 (12-30 07:14Z) |
| us-east-1 use1-az4 | 285 | 21% | 3.0 | 9 (12-30 06:21Z) |
| us-east-1 use1-az5 | 256 | 32% | 3.7 | 9 (12-30 06:21Z) |
| us-east-1 use1-az6 | 228 | 23% | 3.0 | 9 (12-30 06:21Z) |
| us-east-2 use2-az1 | 384 | 54% | 5.4 | 9 (12-30 08:18Z) |
| us-east-2 use2-az2 | 425 | 60% | 5.9 | 9 (12-30 08:18Z) |
| us-east-2 use2-az3 | 460 | 57% | 5.8 | 9 (12-30 08:18Z) |
| us-west-2 usw2-az1 | 324 | 44% | 4.7 | 9 (12-30 08:18Z) |
| us-west-2 usw2-az2 | 218 | 31% | 3.6 | 9 (12-30 08:18Z) |
| us-west-2 usw2-az3 | 357 | 34% | 3.9 | 9 (12-30 08:18Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 789 | 81% | 7.8 | 9 (12-30 08:18Z) |
| ap-northeast-1 | 789 | 76% | 7.3 | 9 (12-30 08:18Z) |
| ap-northeast-2 | 789 | 100% | 9.0 | 9 (12-30 08:18Z) |
| ap-south-1 | 789 | 48% | 5.1 | 1 (12-30 08:18Z) |
| ap-southeast-2 | 789 | 40% | 4.5 | 9 (12-30 08:18Z) |
| ap-southeast-3 | 789 | 31% | 3.5 | 1 (12-30 08:18Z) |
| us-east-1 | 789 | 81% | 7.2 | 9 (12-30 08:18Z) |
| us-east-2 | 789 | 75% | 7.1 | 9 (12-30 08:18Z) |
| us-west-2 | 789 | 64% | 6.4 | 9 (12-30 08:18Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   299999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999999999998999999999999999999999969
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   199999511111321111911119999999999199999999999999
ap-southeast-3   485999999889999988455717788999988689889858447411
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999999999999999999999995399999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 4 | 5 | 4 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 6 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 4 | 2 | 3 | 4 | 5 | 5 | 6 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 6 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 525 | 90% | 8.4 | 9 (12-30 08:18Z) |
| ap-east-1 ape1-az2 | 455 | 91% | 8.5 | 9 (12-30 07:14Z) |
| ap-east-1 ape1-az3 | 513 | 91% | 8.5 | 9 (12-30 08:18Z) |
| ap-northeast-1 apne1-az1 | 307 | 96% | 8.8 | 9 (12-30 08:18Z) |
| ap-northeast-1 apne1-az2 | 333 | 92% | 8.5 | 9 (12-30 08:18Z) |
| ap-northeast-1 apne1-az4 | 394 | 99% | 8.9 | 9 (12-30 08:18Z) |
| ap-northeast-2 apne2-az1 | 560 | 100% | 9.0 | 9 (12-29 22:12Z) |
| ap-northeast-2 apne2-az2 | 159 | 90% | 8.4 | 9 (12-30 04:16Z) |
| ap-northeast-2 apne2-az3 | 574 | 100% | 9.0 | 9 (12-29 21:12Z) |
| ap-northeast-2 apne2-az4 | 476 | 90% | 8.4 | 9 (12-30 04:16Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 160 | 94% | 8.6 | 9 (12-30 05:14Z) |
| ap-southeast-2 apse2-az2 | 6 | 83% | 8.0 | 9 (12-28 12:19Z) |
| ap-southeast-2 apse2-az3 | 146 | 90% | 8.4 | 9 (12-30 08:18Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 98 | 54% | 6.0 | 9 (12-29 23:12Z) |
| us-east-1 use1-az1 | 63 | 73% | 7.0 | 9 (12-30 06:21Z) |
| us-east-1 use1-az2 | 207 | 99% | 8.9 | 9 (12-30 07:14Z) |
| us-east-1 use1-az4 | 229 | 92% | 8.4 | 9 (12-30 08:18Z) |
| us-east-1 use1-az5 | 194 | 99% | 8.9 | 9 (12-30 08:18Z) |
| us-east-1 use1-az6 | 231 | 95% | 8.6 | 9 (12-30 06:21Z) |
| us-east-2 use2-az1 | 315 | 98% | 8.9 | 9 (12-30 06:21Z) |
| us-east-2 use2-az2 | 319 | 99% | 8.9 | 9 (12-30 08:18Z) |
| us-east-2 use2-az3 | 350 | 97% | 8.8 | 9 (12-30 07:14Z) |
| us-west-2 usw2-az1 | 201 | 99% | 8.9 | 9 (12-30 07:14Z) |
| us-west-2 usw2-az2 | 184 | 94% | 8.6 | 9 (12-30 08:18Z) |
| us-west-2 usw2-az3 | 257 | 93% | 8.5 | 9 (12-30 07:14Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.716500 | 2026-12-30T08:18:00Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.717200 | 2026-12-30T08:18:00Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.690900 | 2026-12-30T08:18:00Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.689200 | 2026-12-30T08:18:00Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.672900 | 2026-12-30T08:18:00Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.635900 | 2026-12-30T08:18:00Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.680400 | 2026-12-30T08:18:00Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.619800 | 2026-12-30T08:18:00Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596600 | 2026-12-30T08:18:00Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.620200 | 2026-12-30T08:18:00Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.618000 | 2026-12-30T08:18:00Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-30T08:18:00Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.648200 | 2026-12-30T08:18:00Z |
| ap-south-1 | ap-south-1b | Windows | 0.338600 | 2026-12-30T08:18:00Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2026-12-30T08:18:00Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.489500 | 2026-12-30T08:18:00Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-30T08:18:00Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.366500 | 2026-12-30T08:18:00Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.527400 | 2026-12-30T08:18:00Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-30T08:18:00Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.781300 | 2026-12-30T08:18:00Z |
| us-east-1 | us-east-1b | Windows | 0.319300 | 2026-12-30T08:18:00Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.614500 | 2026-12-30T08:18:00Z |
| us-east-1 | us-east-1c | Windows | 0.290600 | 2026-12-30T08:18:00Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.562800 | 2026-12-30T08:18:00Z |
| us-east-1 | us-east-1d | Windows | 0.286100 | 2026-12-30T08:18:00Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.659900 | 2026-12-30T08:18:00Z |
| us-east-1 | us-east-1f | Windows | 0.287100 | 2026-12-30T08:18:00Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.592200 | 2026-12-30T08:18:00Z |
| us-east-2 | us-east-2a | Windows | 0.544100 | 2026-12-30T08:18:00Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.565800 | 2026-12-30T08:18:00Z |
| us-east-2 | us-east-2b | Windows | 0.551300 | 2026-12-30T08:18:00Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.496000 | 2026-12-30T08:18:00Z |
| us-east-2 | us-east-2c | Windows | 0.534700 | 2026-12-30T08:18:00Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.496300 | 2026-12-30T08:18:00Z |
| us-west-2 | us-west-2a | Windows | 0.297900 | 2026-12-30T08:18:00Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.601700 | 2026-12-30T08:18:00Z |
| us-west-2 | us-west-2b | Windows | 0.298900 | 2026-12-30T08:18:00Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.490100 | 2026-12-30T08:18:00Z |
| us-west-2 | us-west-2c | Windows | 0.306100 | 2026-12-30T08:18:00Z |
