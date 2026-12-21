# Spot placement score log

Generated 2026-12-21 22:31 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 705 | 47% | 5.0 | 1 (12-21 22:31Z) |
| ap-northeast-1 | 705 | 20% | 3.0 | 2 (12-21 22:31Z) |
| ap-northeast-2 | 705 | 70% | 7.0 | 9 (12-21 22:31Z) |
| ap-south-1 | 705 | 6% | 1.8 | 2 (12-21 22:31Z) |
| ap-southeast-2 | 705 | 4% | 1.3 | 1 (12-21 22:31Z) |
| ap-southeast-3 | 705 | 26% | 3.2 | 1 (12-21 22:31Z) |
| us-east-1 | 705 | 13% | 2.8 | 3 (12-21 22:31Z) |
| us-east-2 | 705 | 31% | 3.7 | 1 (12-21 22:31Z) |
| us-west-2 | 705 | 15% | 2.6 | 5 (12-21 22:31Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        919999129991911131999911111111111111111111111111
ap-northeast-1   111127151212211112211221221212211122122222132222
ap-northeast-2   999999999991911999999961999998119999999999999999
ap-south-1       111111111121311111111111111222222212222222222222
ap-southeast-2   111111111111111111111111111111111112111112111111
ap-southeast-3   141838991511511111111111111111111111111111111111
us-east-1        322321122332231111231111112322223233911111239913
us-east-2        948999999911212222199622226422292239953299999921
us-west-2        211125913233333123299234243323232345623899999925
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
| ap-east-1 ape1-az1 | 208 | 4% | 1.4 | 1 (12-21 14:56Z) |
| ap-east-1 ape1-az2 | 483 | 68% | 6.8 | 1 (12-19 23:49Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 325 | 35% | 4.1 | 1 (12-21 05:20Z) |
| ap-northeast-2 apne2-az1 | 548 | 66% | 6.8 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 618 | 68% | 6.8 | 2 (12-21 14:56Z) |
| ap-northeast-2 apne2-az4 | 659 | 73% | 7.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az1 | 235 | 9% | 1.8 | 1 (12-21 22:31Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 103 | 0% | 1.0 | 1 (12-19 20:12Z) |
| ap-southeast-3 apse3-az1 | 122 | 0% | 1.0 | 1 (12-20 04:47Z) |
| ap-southeast-3 apse3-az3 | 419 | 41% | 4.4 | 1 (12-21 22:31Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 181 | 3% | 1.3 | 1 (12-21 14:56Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 216 | 22% | 2.9 | 9 (12-21 05:20Z) |
| us-east-1 use1-az6 | 195 | 17% | 2.5 | 1 (12-21 22:31Z) |
| us-east-2 use2-az1 | 309 | 44% | 4.6 | 1 (12-21 22:31Z) |
| us-east-2 use2-az2 | 346 | 51% | 5.3 | 1 (12-21 22:31Z) |
| us-east-2 use2-az3 | 378 | 49% | 5.2 | 1 (12-21 22:31Z) |
| us-west-2 usw2-az1 | 257 | 32% | 3.8 | 2 (12-21 22:31Z) |
| us-west-2 usw2-az2 | 176 | 16% | 2.4 | 1 (12-21 22:31Z) |
| us-west-2 usw2-az3 | 294 | 23% | 3.1 | 1 (12-21 14:56Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 705 | 78% | 7.7 | 9 (12-21 22:31Z) |
| ap-northeast-1 | 705 | 75% | 7.2 | 9 (12-21 22:31Z) |
| ap-northeast-2 | 705 | 100% | 9.0 | 9 (12-21 22:31Z) |
| ap-south-1 | 705 | 53% | 5.6 | 9 (12-21 22:31Z) |
| ap-southeast-2 | 705 | 37% | 4.3 | 1 (12-21 22:31Z) |
| ap-southeast-3 | 705 | 26% | 3.2 | 1 (12-21 22:31Z) |
| us-east-1 | 705 | 78% | 7.0 | 9 (12-21 22:31Z) |
| us-east-2 | 705 | 72% | 6.9 | 8 (12-21 22:31Z) |
| us-west-2 | 705 | 60% | 6.2 | 8 (12-21 22:31Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   199999991919993939999991991999329999999999999499
ap-northeast-2   999999999999999999999996999999919999999999999999
ap-south-1       141111119121411111119111111222222222222222929229
ap-southeast-2   199999991919191919921911111111119196999999991181
ap-southeast-3   141837991511511111111111111111111111111111111111
us-east-1        968999999996496487999965898999997699999999999999
us-east-2        999999999999999599999999859978997899999999999998
us-west-2        868599999849976999999999979956778689999999999978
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
| ap-east-1 ape1-az1 | 474 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-east-1 ape1-az2 | 421 | 90% | 8.4 | 9 (12-21 22:31Z) |
| ap-east-1 ape1-az3 | 453 | 90% | 8.4 | 9 (12-21 22:31Z) |
| ap-northeast-1 apne1-az1 | 282 | 96% | 8.8 | 9 (12-21 22:31Z) |
| ap-northeast-1 apne1-az2 | 285 | 91% | 8.4 | 9 (12-21 22:31Z) |
| ap-northeast-1 apne1-az4 | 360 | 99% | 8.9 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az1 | 539 | 100% | 9.0 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 556 | 100% | 9.0 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az4 | 439 | 89% | 8.3 | 9 (12-21 14:56Z) |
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
| us-east-1 use1-az5 | 150 | 99% | 8.9 | 9 (12-21 05:20Z) |
| us-east-1 use1-az6 | 191 | 94% | 8.6 | 9 (12-21 05:20Z) |
| us-east-2 use2-az1 | 264 | 98% | 8.8 | 9 (12-21 14:56Z) |
| us-east-2 use2-az2 | 276 | 99% | 8.9 | 9 (12-21 05:20Z) |
| us-east-2 use2-az3 | 301 | 97% | 8.8 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az1 | 170 | 98% | 8.9 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az2 | 137 | 92% | 8.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az3 | 210 | 91% | 8.4 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714500 | 2026-12-21T22:31:20Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.806500 | 2026-12-21T22:31:20Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.733800 | 2026-12-21T22:31:20Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.796200 | 2026-12-21T22:31:20Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.610000 | 2026-12-21T22:31:20Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.714900 | 2026-12-21T22:31:20Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.622700 | 2026-12-21T22:31:20Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.708900 | 2026-12-21T22:31:20Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.601200 | 2026-12-21T22:31:20Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.706600 | 2026-12-21T22:31:20Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.593600 | 2026-12-21T22:31:20Z |
| ap-south-1 | ap-south-1a | Windows | 0.327600 | 2026-12-21T22:31:20Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.778500 | 2026-12-21T22:31:20Z |
| ap-south-1 | ap-south-1b | Windows | 0.371000 | 2026-12-21T22:31:20Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.642600 | 2026-12-21T22:31:20Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.443000 | 2026-12-21T22:31:20Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.622500 | 2026-12-21T22:31:20Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.400800 | 2026-12-21T22:31:20Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.615900 | 2026-12-21T22:31:20Z |
| us-east-1 | us-east-1a | Windows | 0.299500 | 2026-12-21T22:31:20Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.904300 | 2026-12-21T22:31:20Z |
| us-east-1 | us-east-1b | Windows | 0.341600 | 2026-12-21T22:31:20Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.732200 | 2026-12-21T22:31:20Z |
| us-east-1 | us-east-1c | Windows | 0.306800 | 2026-12-21T22:31:20Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.679100 | 2026-12-21T22:31:20Z |
| us-east-1 | us-east-1d | Windows | 0.289200 | 2026-12-21T22:31:20Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.824100 | 2026-12-21T22:31:20Z |
| us-east-1 | us-east-1f | Windows | 0.299500 | 2026-12-21T22:31:20Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.693000 | 2026-12-21T22:31:20Z |
| us-east-2 | us-east-2a | Windows | 0.605000 | 2026-12-21T22:31:20Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.594500 | 2026-12-21T22:31:20Z |
| us-east-2 | us-east-2b | Windows | 0.614400 | 2026-12-21T22:31:20Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.564700 | 2026-12-21T22:31:20Z |
| us-east-2 | us-east-2c | Windows | 0.604400 | 2026-12-21T22:31:20Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.532300 | 2026-12-21T22:31:20Z |
| us-west-2 | us-west-2a | Windows | 0.284900 | 2026-12-21T22:31:20Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.679700 | 2026-12-21T22:31:20Z |
| us-west-2 | us-west-2b | Windows | 0.310100 | 2026-12-21T22:31:20Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.510600 | 2026-12-21T22:31:20Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-21T22:31:20Z |
