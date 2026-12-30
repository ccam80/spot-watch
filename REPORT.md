# Spot placement score log

Generated 2026-12-30 05:14 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 786 | 52% | 5.4 | 9 (12-30 05:14Z) |
| ap-northeast-1 | 786 | 18% | 2.9 | 2 (12-30 05:14Z) |
| ap-northeast-2 | 786 | 72% | 7.1 | 7 (12-30 05:14Z) |
| ap-south-1 | 786 | 5% | 1.8 | 1 (12-30 05:14Z) |
| ap-southeast-2 | 786 | 5% | 1.4 | 1 (12-30 05:14Z) |
| ap-southeast-3 | 786 | 31% | 3.5 | 8 (12-30 05:14Z) |
| us-east-1 | 786 | 17% | 3.1 | 9 (12-30 05:14Z) |
| us-east-2 | 786 | 37% | 4.2 | 9 (12-30 05:14Z) |
| us-west-2 | 786 | 22% | 3.1 | 9 (12-30 05:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   112222222222222222222222222222222222222222222222
ap-northeast-2   442898999999999999999999456768999999999999998987
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111111189111111121111111111111186111111111111111
ap-southeast-3   314485999999889999988455717788999988689889858448
us-east-1        999222299929939999999999922222232222222222211119
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999919138499999996999999999999922225339999999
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
| us-east-2 | 4 | 5 | 4 | 4 | 3 | 5 | 6 | 7 | 4 | 6 | 7 | 4 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 4 |
| us-west-2 | 3 | 3 | 4 | 5 | 4 | 3 | 4 | 4 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 219 | 4% | 1.4 | 1 (12-29 22:12Z) |
| ap-east-1 ape1-az2 | 559 | 73% | 7.1 | 9 (12-30 05:14Z) |
| ap-northeast-1 apne1-az1 | 199 | 11% | 2.0 | 1 (12-29 19:12Z) |
| ap-northeast-1 apne1-az4 | 335 | 35% | 4.0 | 1 (12-29 22:12Z) |
| ap-northeast-2 apne2-az1 | 566 | 66% | 6.7 | 1 (12-29 22:12Z) |
| ap-northeast-2 apne2-az3 | 631 | 68% | 6.8 | 1 (12-29 21:12Z) |
| ap-northeast-2 apne2-az4 | 736 | 75% | 7.4 | 7 (12-30 04:16Z) |
| ap-south-1 aps1-az1 | 247 | 9% | 1.8 | 1 (12-30 01:14Z) |
| ap-south-1 aps1-az3 | 197 | 14% | 2.6 | 1 (12-30 02:18Z) |
| ap-southeast-2 apse2-az1 | 187 | 16% | 2.2 | 1 (12-29 20:14Z) |
| ap-southeast-2 apse2-az2 | 109 | 0% | 1.0 | 1 (12-30 03:16Z) |
| ap-southeast-3 apse3-az1 | 133 | 0% | 1.0 | 1 (12-29 17:12Z) |
| ap-southeast-3 apse3-az3 | 477 | 46% | 4.8 | 7 (12-30 05:14Z) |
| us-east-1 use1-az1 | 152 | 1% | 1.1 | 1 (12-29 19:12Z) |
| us-east-1 use1-az2 | 195 | 5% | 1.5 | 1 (12-29 22:12Z) |
| us-east-1 use1-az4 | 284 | 21% | 3.0 | 9 (12-30 05:14Z) |
| us-east-1 use1-az5 | 255 | 32% | 3.6 | 9 (12-30 05:14Z) |
| us-east-1 use1-az6 | 227 | 23% | 3.0 | 1 (12-30 01:14Z) |
| us-east-2 use2-az1 | 381 | 54% | 5.4 | 9 (12-30 05:14Z) |
| us-east-2 use2-az2 | 422 | 60% | 5.9 | 9 (12-30 05:14Z) |
| us-east-2 use2-az3 | 457 | 57% | 5.8 | 9 (12-30 05:14Z) |
| us-west-2 usw2-az1 | 322 | 43% | 4.7 | 9 (12-30 05:14Z) |
| us-west-2 usw2-az2 | 216 | 31% | 3.6 | 9 (12-30 05:14Z) |
| us-west-2 usw2-az3 | 354 | 33% | 3.9 | 9 (12-30 05:14Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 786 | 81% | 7.8 | 9 (12-30 05:14Z) |
| ap-northeast-1 | 786 | 76% | 7.3 | 9 (12-30 05:14Z) |
| ap-northeast-2 | 786 | 100% | 9.0 | 9 (12-30 05:14Z) |
| ap-south-1 | 786 | 48% | 5.1 | 1 (12-30 05:14Z) |
| ap-southeast-2 | 786 | 39% | 4.5 | 9 (12-30 05:14Z) |
| ap-southeast-3 | 786 | 31% | 3.5 | 7 (12-30 05:14Z) |
| us-east-1 | 786 | 81% | 7.2 | 9 (12-30 05:14Z) |
| us-east-2 | 786 | 75% | 7.1 | 9 (12-30 05:14Z) |
| us-west-2 | 786 | 64% | 6.4 | 9 (12-30 05:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   312299999999999999999999999999999999999999999999
ap-northeast-2   986999999999999999999999998999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   911199999511111321111911119999999999199999999999
ap-southeast-3   314485999999889999988455717788999988689889858447
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999999999999999999999999995399999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 4 | 5 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 6 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 6 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 6 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 522 | 90% | 8.4 | 9 (12-30 01:14Z) |
| ap-east-1 ape1-az2 | 454 | 91% | 8.5 | 9 (12-30 05:14Z) |
| ap-east-1 ape1-az3 | 512 | 91% | 8.5 | 9 (12-30 01:14Z) |
| ap-northeast-1 apne1-az1 | 306 | 96% | 8.8 | 9 (12-30 04:16Z) |
| ap-northeast-1 apne1-az2 | 330 | 92% | 8.5 | 9 (12-30 05:14Z) |
| ap-northeast-1 apne1-az4 | 391 | 99% | 8.9 | 9 (12-30 01:14Z) |
| ap-northeast-2 apne2-az1 | 560 | 100% | 9.0 | 9 (12-29 22:12Z) |
| ap-northeast-2 apne2-az2 | 159 | 90% | 8.4 | 9 (12-30 04:16Z) |
| ap-northeast-2 apne2-az3 | 574 | 100% | 9.0 | 9 (12-29 21:12Z) |
| ap-northeast-2 apne2-az4 | 476 | 90% | 8.4 | 9 (12-30 04:16Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 160 | 94% | 8.6 | 9 (12-30 05:14Z) |
| ap-southeast-2 apse2-az2 | 6 | 83% | 8.0 | 9 (12-28 12:19Z) |
| ap-southeast-2 apse2-az3 | 144 | 90% | 8.4 | 9 (12-30 05:14Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 98 | 54% | 6.0 | 9 (12-29 23:12Z) |
| us-east-1 use1-az1 | 62 | 73% | 7.0 | 9 (12-29 14:14Z) |
| us-east-1 use1-az2 | 206 | 99% | 8.9 | 9 (12-30 05:14Z) |
| us-east-1 use1-az4 | 227 | 92% | 8.4 | 9 (12-30 05:14Z) |
| us-east-1 use1-az5 | 192 | 99% | 8.9 | 9 (12-30 05:14Z) |
| us-east-1 use1-az6 | 230 | 95% | 8.6 | 9 (12-30 01:14Z) |
| us-east-2 use2-az1 | 314 | 98% | 8.9 | 9 (12-30 01:14Z) |
| us-east-2 use2-az2 | 317 | 99% | 8.9 | 9 (12-30 05:14Z) |
| us-east-2 use2-az3 | 348 | 97% | 8.8 | 9 (12-30 01:14Z) |
| us-west-2 usw2-az1 | 200 | 98% | 8.9 | 9 (12-30 05:14Z) |
| us-west-2 usw2-az2 | 183 | 94% | 8.6 | 9 (12-30 01:14Z) |
| us-west-2 usw2-az3 | 255 | 93% | 8.5 | 9 (12-30 05:14Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.716500 | 2026-12-30T05:14:39Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.718400 | 2026-12-30T05:14:39Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.690900 | 2026-12-30T05:14:39Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.689200 | 2026-12-30T05:14:39Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.672900 | 2026-12-30T05:14:39Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.637900 | 2026-12-30T05:14:39Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.679300 | 2026-12-30T05:14:39Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.619800 | 2026-12-30T05:14:39Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596600 | 2026-12-30T05:14:39Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.621600 | 2026-12-30T05:14:39Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.618000 | 2026-12-30T05:14:39Z |
| ap-south-1 | ap-south-1a | Windows | 0.305800 | 2026-12-30T05:14:39Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.648200 | 2026-12-30T05:14:39Z |
| ap-south-1 | ap-south-1b | Windows | 0.338600 | 2026-12-30T05:14:39Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2026-12-30T05:14:39Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.489500 | 2026-12-30T05:14:39Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-30T05:14:39Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.366500 | 2026-12-30T05:14:39Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.529700 | 2026-12-30T05:14:39Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-30T05:14:39Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.782600 | 2026-12-30T05:14:39Z |
| us-east-1 | us-east-1b | Windows | 0.319300 | 2026-12-30T05:14:39Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.614500 | 2026-12-30T05:14:39Z |
| us-east-1 | us-east-1c | Windows | 0.290600 | 2026-12-30T05:14:39Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.562800 | 2026-12-30T05:14:39Z |
| us-east-1 | us-east-1d | Windows | 0.286000 | 2026-12-30T05:14:39Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.665800 | 2026-12-30T05:14:39Z |
| us-east-1 | us-east-1f | Windows | 0.287500 | 2026-12-30T05:14:39Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.592200 | 2026-12-30T05:14:39Z |
| us-east-2 | us-east-2a | Windows | 0.544100 | 2026-12-30T05:14:39Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.567100 | 2026-12-30T05:14:39Z |
| us-east-2 | us-east-2b | Windows | 0.551300 | 2026-12-30T05:14:39Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.496000 | 2026-12-30T05:14:39Z |
| us-east-2 | us-east-2c | Windows | 0.534700 | 2026-12-30T05:14:39Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.496500 | 2026-12-30T05:14:39Z |
| us-west-2 | us-west-2a | Windows | 0.297800 | 2026-12-30T05:14:39Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.601700 | 2026-12-30T05:14:39Z |
| us-west-2 | us-west-2b | Windows | 0.298900 | 2026-12-30T05:14:39Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.490100 | 2026-12-30T05:14:39Z |
| us-west-2 | us-west-2c | Windows | 0.305500 | 2026-12-30T05:14:39Z |
