# Spot placement score log

Generated 2026-12-20 23:25 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 702 | 47% | 5.0 | 1 (12-20 23:25Z) |
| ap-northeast-1 | 702 | 20% | 3.0 | 2 (12-20 23:25Z) |
| ap-northeast-2 | 702 | 70% | 7.0 | 9 (12-20 23:25Z) |
| ap-south-1 | 702 | 6% | 1.8 | 2 (12-20 23:25Z) |
| ap-southeast-2 | 702 | 4% | 1.3 | 1 (12-20 23:25Z) |
| ap-southeast-3 | 702 | 26% | 3.2 | 1 (12-20 23:25Z) |
| us-east-1 | 702 | 13% | 2.8 | 9 (12-20 23:25Z) |
| us-east-2 | 702 | 31% | 3.7 | 9 (12-20 23:25Z) |
| us-west-2 | 702 | 15% | 2.6 | 9 (12-20 23:25Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        211919999129991911131999911111111111111111111111
ap-northeast-1   432111127151212211112211221221212211122122222132
ap-northeast-2   913999999999991911999999961999998119999999999999
ap-south-1       111111111111121311111111111111222222212222222222
ap-southeast-2   111111111111111111111111111111111111112111112111
ap-southeast-3   181141838991511511111111111111111111111111111111
us-east-1        122322321122332231111231111112322223233911111239
us-east-2        222948999999911212222199622226422292239953299999
us-west-2        121211125913233333123299234243323232345623899999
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
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 207 | 4% | 1.4 | 1 (12-20 04:47Z) |
| ap-east-1 ape1-az2 | 483 | 68% | 6.8 | 1 (12-19 23:49Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 324 | 35% | 4.1 | 1 (12-20 04:47Z) |
| ap-northeast-2 apne2-az1 | 546 | 66% | 6.7 | 9 (12-20 23:25Z) |
| ap-northeast-2 apne2-az3 | 617 | 69% | 6.9 | 9 (12-20 19:57Z) |
| ap-northeast-2 apne2-az4 | 656 | 73% | 7.3 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az1 | 233 | 9% | 1.8 | 1 (12-19 16:55Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 103 | 0% | 1.0 | 1 (12-19 20:12Z) |
| ap-southeast-3 apse3-az1 | 122 | 0% | 1.0 | 1 (12-20 04:47Z) |
| ap-southeast-3 apse3-az3 | 418 | 41% | 4.4 | 1 (12-20 16:04Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 179 | 2% | 1.3 | 1 (12-19 16:55Z) |
| us-east-1 use1-az4 | 262 | 15% | 2.5 | 9 (12-20 23:25Z) |
| us-east-1 use1-az5 | 215 | 22% | 2.8 | 9 (12-20 23:25Z) |
| us-east-1 use1-az6 | 192 | 17% | 2.5 | 9 (12-19 11:55Z) |
| us-east-2 use2-az1 | 307 | 44% | 4.6 | 9 (12-20 23:25Z) |
| us-east-2 use2-az2 | 343 | 52% | 5.3 | 9 (12-20 23:25Z) |
| us-east-2 use2-az3 | 376 | 49% | 5.2 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az1 | 254 | 32% | 3.8 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az2 | 175 | 17% | 2.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az3 | 293 | 23% | 3.1 | 9 (12-20 23:25Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 702 | 78% | 7.7 | 9 (12-20 23:25Z) |
| ap-northeast-1 | 702 | 75% | 7.2 | 9 (12-20 23:25Z) |
| ap-northeast-2 | 702 | 100% | 9.0 | 9 (12-20 23:25Z) |
| ap-south-1 | 702 | 53% | 5.6 | 9 (12-20 23:25Z) |
| ap-southeast-2 | 702 | 37% | 4.3 | 1 (12-20 23:25Z) |
| ap-southeast-3 | 702 | 26% | 3.2 | 1 (12-20 23:25Z) |
| us-east-1 | 702 | 78% | 7.0 | 9 (12-20 23:25Z) |
| us-east-2 | 702 | 72% | 6.9 | 9 (12-20 23:25Z) |
| us-west-2 | 702 | 60% | 6.1 | 9 (12-20 23:25Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999199999991919993939999991991999329999999999999
ap-northeast-2   999999999999999999999999996999999919999999999999
ap-south-1       111141111119121411111119111111222222222222222929
ap-southeast-2   999199999991919191919921911111111119196999999991
ap-southeast-3   181141837991511511111111111111111111111111111111
us-east-1        688968999999996496487999965898999997699999999999
us-east-2        888999999999999999599999999859978997899999999999
us-west-2        454868599999849976999999999979956778689999999999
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
| ap-east-1 ape1-az1 | 471 | 89% | 8.3 | 9 (12-20 19:57Z) |
| ap-east-1 ape1-az2 | 418 | 90% | 8.4 | 9 (12-20 19:57Z) |
| ap-east-1 ape1-az3 | 450 | 90% | 8.4 | 9 (12-20 23:25Z) |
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
| us-east-1 use1-az5 | 149 | 99% | 8.9 | 9 (12-20 16:04Z) |
| us-east-1 use1-az6 | 190 | 94% | 8.6 | 9 (12-20 23:25Z) |
| us-east-2 use2-az1 | 262 | 98% | 8.8 | 9 (12-20 19:57Z) |
| us-east-2 use2-az2 | 275 | 99% | 8.9 | 9 (12-20 19:57Z) |
| us-east-2 use2-az3 | 300 | 97% | 8.8 | 9 (12-18 09:25Z) |
| us-west-2 usw2-az1 | 169 | 98% | 8.9 | 9 (12-20 19:57Z) |
| us-west-2 usw2-az2 | 137 | 92% | 8.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az3 | 209 | 91% | 8.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.713900 | 2026-12-20T23:25:08Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.814700 | 2026-12-20T23:25:08Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.732900 | 2026-12-20T23:25:08Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.807800 | 2026-12-20T23:25:08Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.605000 | 2026-12-20T23:25:08Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.717200 | 2026-12-20T23:25:08Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.619000 | 2026-12-20T23:25:08Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.719900 | 2026-12-20T23:25:08Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.600200 | 2026-12-20T23:25:08Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.714200 | 2026-12-20T23:25:08Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.612600 | 2026-12-20T23:25:08Z |
| ap-south-1 | ap-south-1a | Windows | 0.330300 | 2026-12-20T23:25:08Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.805500 | 2026-12-20T23:25:08Z |
| ap-south-1 | ap-south-1b | Windows | 0.375500 | 2026-12-20T23:25:08Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.638400 | 2026-12-20T23:25:08Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.436100 | 2026-12-20T23:25:08Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.626800 | 2026-12-20T23:25:08Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.404100 | 2026-12-20T23:25:08Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.627100 | 2026-12-20T23:25:08Z |
| us-east-1 | us-east-1a | Windows | 0.303200 | 2026-12-20T23:25:08Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.918400 | 2026-12-20T23:25:08Z |
| us-east-1 | us-east-1b | Windows | 0.338300 | 2026-12-20T23:25:08Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.752700 | 2026-12-20T23:25:08Z |
| us-east-1 | us-east-1c | Windows | 0.304100 | 2026-12-20T23:25:08Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.695700 | 2026-12-20T23:25:08Z |
| us-east-1 | us-east-1d | Windows | 0.290500 | 2026-12-20T23:25:08Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.833600 | 2026-12-20T23:25:08Z |
| us-east-1 | us-east-1f | Windows | 0.298200 | 2026-12-20T23:25:08Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.679700 | 2026-12-20T23:25:08Z |
| us-east-2 | us-east-2a | Windows | 0.617500 | 2026-12-20T23:25:08Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.588200 | 2026-12-20T23:25:08Z |
| us-east-2 | us-east-2b | Windows | 0.623600 | 2026-12-20T23:25:08Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.556600 | 2026-12-20T23:25:08Z |
| us-east-2 | us-east-2c | Windows | 0.618700 | 2026-12-20T23:25:08Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.536100 | 2026-12-20T23:25:08Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-20T23:25:08Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.688400 | 2026-12-20T23:25:08Z |
| us-west-2 | us-west-2b | Windows | 0.312400 | 2026-12-20T23:25:08Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.494100 | 2026-12-20T23:25:08Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-20T23:25:08Z |
