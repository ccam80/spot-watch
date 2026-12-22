# Spot placement score log

Generated 2026-12-22 19:12 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 708 | 47% | 5.0 | 1 (12-22 19:12Z) |
| ap-northeast-1 | 708 | 20% | 3.0 | 2 (12-22 19:12Z) |
| ap-northeast-2 | 708 | 70% | 7.0 | 9 (12-22 19:12Z) |
| ap-south-1 | 708 | 6% | 1.8 | 2 (12-22 19:12Z) |
| ap-southeast-2 | 708 | 4% | 1.3 | 1 (12-22 19:12Z) |
| ap-southeast-3 | 708 | 26% | 3.2 | 1 (12-22 19:12Z) |
| us-east-1 | 708 | 13% | 2.8 | 2 (12-22 19:12Z) |
| us-east-2 | 708 | 31% | 3.7 | 2 (12-22 19:12Z) |
| us-west-2 | 708 | 15% | 2.6 | 1 (12-22 19:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999129991911131999911111111111111111111111111111
ap-northeast-1   127151212211112211221221212211122122222132222112
ap-northeast-2   999999991911999999961999998119999999999999999939
ap-south-1       111111121311111111111111222222212222222222222222
ap-southeast-2   111111111111111111111111111111112111112111111111
ap-southeast-3   838991511511111111111111111111111111111111111111
us-east-1        321122332231111231111112322223233911111239913922
us-east-2        999999911212222199622226422292239953299999921932
us-west-2        125913233333123299234243323232345623899999925991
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
| ap-east-1 ape1-az1 | 210 | 4% | 1.4 | 1 (12-22 11:23Z) |
| ap-east-1 ape1-az2 | 483 | 68% | 6.8 | 1 (12-19 23:49Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 325 | 35% | 4.1 | 1 (12-21 05:20Z) |
| ap-northeast-2 apne2-az1 | 549 | 66% | 6.8 | 5 (12-22 19:12Z) |
| ap-northeast-2 apne2-az3 | 620 | 68% | 6.8 | 5 (12-22 19:12Z) |
| ap-northeast-2 apne2-az4 | 662 | 73% | 7.3 | 9 (12-22 19:12Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 103 | 0% | 1.0 | 1 (12-19 20:12Z) |
| ap-southeast-3 apse3-az1 | 123 | 0% | 1.0 | 1 (12-22 19:12Z) |
| ap-southeast-3 apse3-az3 | 419 | 41% | 4.4 | 1 (12-21 22:31Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 184 | 3% | 1.3 | 1 (12-22 19:12Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 217 | 23% | 2.9 | 9 (12-22 03:51Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 311 | 44% | 4.6 | 1 (12-22 19:12Z) |
| us-east-2 use2-az2 | 348 | 51% | 5.3 | 1 (12-22 11:23Z) |
| us-east-2 use2-az3 | 381 | 49% | 5.2 | 1 (12-22 19:12Z) |
| us-west-2 usw2-az1 | 260 | 33% | 3.9 | 1 (12-22 19:12Z) |
| us-west-2 usw2-az2 | 176 | 16% | 2.4 | 1 (12-21 22:31Z) |
| us-west-2 usw2-az3 | 297 | 23% | 3.1 | 1 (12-22 19:12Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 708 | 78% | 7.7 | 9 (12-22 19:12Z) |
| ap-northeast-1 | 708 | 75% | 7.2 | 9 (12-22 19:12Z) |
| ap-northeast-2 | 708 | 100% | 9.0 | 9 (12-22 19:12Z) |
| ap-south-1 | 708 | 53% | 5.5 | 2 (12-22 19:12Z) |
| ap-southeast-2 | 708 | 37% | 4.3 | 9 (12-22 19:12Z) |
| ap-southeast-3 | 708 | 26% | 3.2 | 1 (12-22 19:12Z) |
| us-east-1 | 708 | 78% | 7.0 | 9 (12-22 19:12Z) |
| us-east-2 | 708 | 72% | 6.9 | 8 (12-22 19:12Z) |
| us-west-2 | 708 | 60% | 6.2 | 4 (12-22 19:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999991919993939999991991999329999999999999499399
ap-northeast-2   999999999999999999996999999919999999999999999989
ap-south-1       111119121411111119111111222222222222222929229222
ap-southeast-2   999991919191919921911111111119196999999991181199
ap-southeast-3   837991511511111111111111111111111111111111111111
us-east-1        999999996496487999965898999997699999999999999999
us-east-2        999999999999599999999859978997899999999999998998
us-west-2        599999849976999999999979956778689999999999978994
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
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 6 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 477 | 89% | 8.3 | 9 (12-22 19:12Z) |
| ap-east-1 ape1-az2 | 423 | 90% | 8.4 | 9 (12-22 19:12Z) |
| ap-east-1 ape1-az3 | 456 | 90% | 8.4 | 9 (12-22 19:12Z) |
| ap-northeast-1 apne1-az1 | 283 | 96% | 8.8 | 9 (12-22 19:12Z) |
| ap-northeast-1 apne1-az2 | 287 | 91% | 8.4 | 9 (12-22 19:12Z) |
| ap-northeast-1 apne1-az4 | 362 | 99% | 8.9 | 9 (12-22 19:12Z) |
| ap-northeast-2 apne2-az1 | 540 | 100% | 9.0 | 9 (12-22 19:12Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 557 | 100% | 9.0 | 9 (12-22 19:12Z) |
| ap-northeast-2 apne2-az4 | 441 | 89% | 8.3 | 9 (12-22 19:12Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 143 | 93% | 8.6 | 8 (12-22 19:12Z) |
| ap-southeast-2 apse2-az2 | 4 | 75% | 7.5 | 9 (12-19 20:12Z) |
| ap-southeast-2 apse2-az3 | 127 | 89% | 8.3 | 9 (12-20 16:04Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 168 | 99% | 8.9 | 9 (12-20 23:25Z) |
| us-east-1 use1-az4 | 199 | 91% | 8.4 | 9 (12-22 11:23Z) |
| us-east-1 use1-az5 | 151 | 99% | 8.9 | 9 (12-22 03:51Z) |
| us-east-1 use1-az6 | 192 | 94% | 8.6 | 9 (12-22 11:23Z) |
| us-east-2 use2-az1 | 266 | 98% | 8.8 | 9 (12-22 11:23Z) |
| us-east-2 use2-az2 | 277 | 99% | 8.9 | 9 (12-22 03:51Z) |
| us-east-2 use2-az3 | 303 | 97% | 8.8 | 9 (12-22 11:23Z) |
| us-west-2 usw2-az1 | 171 | 98% | 8.9 | 9 (12-22 03:51Z) |
| us-west-2 usw2-az2 | 137 | 92% | 8.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az3 | 212 | 92% | 8.4 | 9 (12-22 11:23Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.708100 | 2026-12-22T19:12:01Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.789400 | 2026-12-22T19:12:01Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.723600 | 2026-12-22T19:12:01Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.785500 | 2026-12-22T19:12:01Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.614000 | 2026-12-22T19:12:01Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.704200 | 2026-12-22T19:12:01Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.626500 | 2026-12-22T19:12:01Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.704600 | 2026-12-22T19:12:01Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.601900 | 2026-12-22T19:12:01Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.691400 | 2026-12-22T19:12:01Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.590200 | 2026-12-22T19:12:01Z |
| ap-south-1 | ap-south-1a | Windows | 0.325900 | 2026-12-22T19:12:01Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.761100 | 2026-12-22T19:12:01Z |
| ap-south-1 | ap-south-1b | Windows | 0.369200 | 2026-12-22T19:12:01Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.637300 | 2026-12-22T19:12:01Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.450000 | 2026-12-22T19:12:01Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.613300 | 2026-12-22T19:12:01Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.398600 | 2026-12-22T19:12:01Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.610000 | 2026-12-22T19:12:01Z |
| us-east-1 | us-east-1a | Windows | 0.298100 | 2026-12-22T19:12:01Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.894200 | 2026-12-22T19:12:01Z |
| us-east-1 | us-east-1b | Windows | 0.343600 | 2026-12-22T19:12:01Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.723500 | 2026-12-22T19:12:01Z |
| us-east-1 | us-east-1c | Windows | 0.307100 | 2026-12-22T19:12:01Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.657300 | 2026-12-22T19:12:01Z |
| us-east-1 | us-east-1d | Windows | 0.287600 | 2026-12-22T19:12:01Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.806400 | 2026-12-22T19:12:01Z |
| us-east-1 | us-east-1f | Windows | 0.296300 | 2026-12-22T19:12:01Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.680800 | 2026-12-22T19:12:01Z |
| us-east-2 | us-east-2a | Windows | 0.600800 | 2026-12-22T19:12:01Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.600700 | 2026-12-22T19:12:01Z |
| us-east-2 | us-east-2b | Windows | 0.604300 | 2026-12-22T19:12:01Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.560700 | 2026-12-22T19:12:01Z |
| us-east-2 | us-east-2c | Windows | 0.596000 | 2026-12-22T19:12:01Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.524200 | 2026-12-22T19:12:01Z |
| us-west-2 | us-west-2a | Windows | 0.285900 | 2026-12-22T19:12:01Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.676500 | 2026-12-22T19:12:01Z |
| us-west-2 | us-west-2b | Windows | 0.309000 | 2026-12-22T19:12:01Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.506000 | 2026-12-22T19:12:01Z |
| us-west-2 | us-west-2c | Windows | 0.286600 | 2026-12-22T19:12:01Z |
