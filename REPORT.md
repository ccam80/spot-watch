# Spot placement score log

Generated 2026-12-25 02:59 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 717 | 47% | 5.0 | 9 (12-25 02:59Z) |
| ap-northeast-1 | 717 | 20% | 3.0 | 1 (12-25 02:59Z) |
| ap-northeast-2 | 717 | 70% | 7.0 | 9 (12-25 02:59Z) |
| ap-south-1 | 717 | 5% | 1.8 | 1 (12-25 02:59Z) |
| ap-southeast-2 | 717 | 4% | 1.3 | 1 (12-25 02:59Z) |
| ap-southeast-3 | 717 | 26% | 3.2 | 2 (12-25 02:59Z) |
| us-east-1 | 717 | 13% | 2.8 | 9 (12-25 02:59Z) |
| us-east-2 | 717 | 31% | 3.7 | 9 (12-25 02:59Z) |
| us-west-2 | 717 | 16% | 2.7 | 9 (12-25 02:59Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        911131999911111111111111111111111111111191999999
ap-northeast-1   211112211221221212211122122222132222112212211221
ap-northeast-2   911999999961999998119999999999999999939989939999
ap-south-1       311111111111111222222212222222222222222111122211
ap-southeast-2   111111111111111111111112111112111111111111111111
ap-southeast-3   511111111111111111111111111111111111111115713172
us-east-1        231111231111112322223233911111239913922212123199
us-east-2        212222199622226422292239953299999921932294199999
us-west-2        333123299234243323232345623899999925991197499299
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
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 215 | 4% | 1.4 | 1 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 490 | 69% | 6.8 | 9 (12-25 02:59Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 330 | 35% | 4.1 | 1 (12-24 17:39Z) |
| ap-northeast-2 apne2-az1 | 554 | 66% | 6.7 | 1 (12-24 17:39Z) |
| ap-northeast-2 apne2-az3 | 621 | 68% | 6.8 | 8 (12-23 15:42Z) |
| ap-northeast-2 apne2-az4 | 670 | 73% | 7.3 | 9 (12-25 02:59Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 105 | 0% | 1.0 | 1 (12-23 15:42Z) |
| ap-southeast-3 apse3-az1 | 127 | 0% | 1.0 | 1 (12-25 02:59Z) |
| ap-southeast-3 apse3-az3 | 425 | 41% | 4.4 | 2 (12-25 02:59Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 186 | 3% | 1.3 | 1 (12-24 10:07Z) |
| us-east-1 use1-az4 | 264 | 16% | 2.6 | 8 (12-25 02:59Z) |
| us-east-1 use1-az5 | 222 | 23% | 2.9 | 9 (12-25 02:59Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 316 | 45% | 4.7 | 9 (12-25 02:59Z) |
| us-east-2 use2-az2 | 355 | 52% | 5.3 | 9 (12-25 02:59Z) |
| us-east-2 use2-az3 | 389 | 49% | 5.2 | 9 (12-25 02:59Z) |
| us-west-2 usw2-az1 | 268 | 34% | 3.9 | 7 (12-25 02:59Z) |
| us-west-2 usw2-az2 | 180 | 18% | 2.6 | 9 (12-24 22:45Z) |
| us-west-2 usw2-az3 | 301 | 24% | 3.2 | 9 (12-24 22:45Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 717 | 79% | 7.7 | 9 (12-25 02:59Z) |
| ap-northeast-1 | 717 | 74% | 7.2 | 1 (12-25 02:59Z) |
| ap-northeast-2 | 717 | 100% | 9.0 | 9 (12-25 02:59Z) |
| ap-south-1 | 717 | 52% | 5.5 | 1 (12-25 02:59Z) |
| ap-southeast-2 | 717 | 37% | 4.3 | 9 (12-25 02:59Z) |
| ap-southeast-3 | 717 | 26% | 3.2 | 2 (12-25 02:59Z) |
| us-east-1 | 717 | 79% | 7.0 | 9 (12-25 02:59Z) |
| us-east-2 | 717 | 73% | 7.0 | 9 (12-25 02:59Z) |
| us-west-2 | 717 | 61% | 6.2 | 9 (12-25 02:59Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   993939999991991999329999999999999499399329923991
ap-northeast-2   999999999996999999919999999999999999989999999999
ap-south-1       411111119111111222222222222222929229222111122211
ap-southeast-2   191919921911111111119196999999991181199119119919
ap-southeast-3   511111111111111111111111111111111111111115713172
us-east-1        496487999965898999997699999999999999999898999999
us-east-2        999599999999859978997899999999999998998899799999
us-west-2        976999999999979956778689999999999978994999899999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 5 | 5 | 7 | 7 | 7 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 484 | 89% | 8.3 | 9 (12-24 22:45Z) |
| ap-east-1 ape1-az2 | 428 | 90% | 8.4 | 9 (12-25 02:59Z) |
| ap-east-1 ape1-az3 | 464 | 91% | 8.4 | 9 (12-25 02:59Z) |
| ap-northeast-1 apne1-az1 | 286 | 96% | 8.8 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az2 | 290 | 91% | 8.4 | 9 (12-24 17:39Z) |
| ap-northeast-1 apne1-az4 | 366 | 99% | 8.9 | 9 (12-24 22:45Z) |
| ap-northeast-2 apne2-az1 | 543 | 100% | 9.0 | 9 (12-24 22:45Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 561 | 100% | 9.0 | 9 (12-24 22:45Z) |
| ap-northeast-2 apne2-az4 | 445 | 89% | 8.4 | 9 (12-25 02:59Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 145 | 93% | 8.6 | 9 (12-24 17:39Z) |
| ap-southeast-2 apse2-az2 | 5 | 80% | 7.8 | 9 (12-24 10:07Z) |
| ap-southeast-2 apse2-az3 | 128 | 89% | 8.3 | 9 (12-24 10:07Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 172 | 99% | 8.9 | 9 (12-25 02:59Z) |
| us-east-1 use1-az4 | 202 | 91% | 8.4 | 9 (12-25 02:59Z) |
| us-east-1 use1-az5 | 154 | 99% | 8.9 | 9 (12-24 22:45Z) |
| us-east-1 use1-az6 | 196 | 94% | 8.6 | 9 (12-25 02:59Z) |
| us-east-2 use2-az1 | 272 | 98% | 8.8 | 9 (12-25 02:59Z) |
| us-east-2 use2-az2 | 281 | 99% | 8.9 | 9 (12-24 22:45Z) |
| us-east-2 use2-az3 | 310 | 97% | 8.8 | 9 (12-25 02:59Z) |
| us-west-2 usw2-az1 | 174 | 98% | 8.9 | 9 (12-24 22:45Z) |
| us-west-2 usw2-az2 | 143 | 92% | 8.5 | 9 (12-25 02:59Z) |
| us-west-2 usw2-az3 | 216 | 92% | 8.4 | 9 (12-25 02:59Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.691700 | 2026-12-25T02:59:45Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.759600 | 2026-12-25T02:59:45Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.722200 | 2026-12-25T02:59:45Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.752300 | 2026-12-25T02:59:45Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.614300 | 2026-12-25T02:59:45Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.678800 | 2026-12-25T02:59:45Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.627000 | 2026-12-25T02:59:45Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.667000 | 2026-12-25T02:59:45Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596000 | 2026-12-25T02:59:45Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.665500 | 2026-12-25T02:59:45Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.582600 | 2026-12-25T02:59:45Z |
| ap-south-1 | ap-south-1a | Windows | 0.319300 | 2026-12-25T02:59:45Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.726200 | 2026-12-25T02:59:45Z |
| ap-south-1 | ap-south-1b | Windows | 0.358900 | 2026-12-25T02:59:45Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.631300 | 2026-12-25T02:59:45Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.463400 | 2026-12-25T02:59:45Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.597900 | 2026-12-25T02:59:45Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.390100 | 2026-12-25T02:59:45Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.592500 | 2026-12-25T02:59:45Z |
| us-east-1 | us-east-1a | Windows | 0.292300 | 2026-12-25T02:59:45Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.867000 | 2026-12-25T02:59:45Z |
| us-east-1 | us-east-1b | Windows | 0.336000 | 2026-12-25T02:59:45Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.691600 | 2026-12-25T02:59:45Z |
| us-east-1 | us-east-1c | Windows | 0.303800 | 2026-12-25T02:59:45Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.619300 | 2026-12-25T02:59:45Z |
| us-east-1 | us-east-1d | Windows | 0.287200 | 2026-12-25T02:59:45Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.770300 | 2026-12-25T02:59:45Z |
| us-east-1 | us-east-1f | Windows | 0.295700 | 2026-12-25T02:59:45Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.652200 | 2026-12-25T02:59:45Z |
| us-east-2 | us-east-2a | Windows | 0.584900 | 2026-12-25T02:59:45Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.624400 | 2026-12-25T02:59:45Z |
| us-east-2 | us-east-2b | Windows | 0.587200 | 2026-12-25T02:59:45Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.543900 | 2026-12-25T02:59:45Z |
| us-east-2 | us-east-2c | Windows | 0.578400 | 2026-12-25T02:59:45Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.500200 | 2026-12-25T02:59:45Z |
| us-west-2 | us-west-2a | Windows | 0.290000 | 2026-12-25T02:59:45Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.655600 | 2026-12-25T02:59:45Z |
| us-west-2 | us-west-2b | Windows | 0.304100 | 2026-12-25T02:59:45Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.499000 | 2026-12-25T02:59:45Z |
| us-west-2 | us-west-2c | Windows | 0.292000 | 2026-12-25T02:59:45Z |
