# Spot placement score log

Generated 2026-12-23 15:42 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 711 | 47% | 5.0 | 1 (12-23 15:42Z) |
| ap-northeast-1 | 711 | 20% | 3.0 | 2 (12-23 15:42Z) |
| ap-northeast-2 | 711 | 70% | 7.0 | 9 (12-23 15:42Z) |
| ap-south-1 | 711 | 5% | 1.8 | 1 (12-23 15:42Z) |
| ap-southeast-2 | 711 | 4% | 1.3 | 1 (12-23 15:42Z) |
| ap-southeast-3 | 711 | 26% | 3.2 | 5 (12-23 15:42Z) |
| us-east-1 | 711 | 13% | 2.8 | 2 (12-23 15:42Z) |
| us-east-2 | 711 | 31% | 3.7 | 4 (12-23 15:42Z) |
| us-west-2 | 711 | 15% | 2.6 | 7 (12-23 15:42Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        129991911131999911111111111111111111111111111191
ap-northeast-1   151212211112211221221212211122122222132222112212
ap-northeast-2   999991911999999961999998119999999999999999939989
ap-south-1       111121311111111111111222222212222222222222222111
ap-southeast-2   111111111111111111111111111112111112111111111111
ap-southeast-3   991511511111111111111111111111111111111111111115
us-east-1        122332231111231111112322223233911111239913922212
us-east-2        999911212222199622226422292239953299999921932294
us-west-2        913233333123299234243323232345623899999925991197
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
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
| ap-east-1 ape1-az1 | 212 | 4% | 1.4 | 1 (12-23 15:42Z) |
| ap-east-1 ape1-az2 | 484 | 68% | 6.8 | 9 (12-23 07:07Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 327 | 35% | 4.1 | 1 (12-23 15:42Z) |
| ap-northeast-2 apne2-az1 | 552 | 66% | 6.7 | 9 (12-23 15:42Z) |
| ap-northeast-2 apne2-az3 | 621 | 68% | 6.8 | 8 (12-23 15:42Z) |
| ap-northeast-2 apne2-az4 | 665 | 73% | 7.3 | 9 (12-23 15:42Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 194 | 14% | 2.6 | 1 (12-23 00:23Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 105 | 0% | 1.0 | 1 (12-23 15:42Z) |
| ap-southeast-3 apse3-az1 | 124 | 0% | 1.0 | 1 (12-23 00:23Z) |
| ap-southeast-3 apse3-az3 | 421 | 41% | 4.4 | 5 (12-23 15:42Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 185 | 3% | 1.3 | 1 (12-23 00:23Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 219 | 22% | 2.9 | 1 (12-23 15:42Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 312 | 44% | 4.6 | 9 (12-23 07:07Z) |
| us-east-2 use2-az2 | 349 | 52% | 5.3 | 9 (12-23 07:07Z) |
| us-east-2 use2-az3 | 383 | 49% | 5.2 | 2 (12-23 15:42Z) |
| us-west-2 usw2-az1 | 262 | 33% | 3.9 | 5 (12-23 15:42Z) |
| us-west-2 usw2-az2 | 177 | 16% | 2.4 | 4 (12-23 07:07Z) |
| us-west-2 usw2-az3 | 298 | 23% | 3.1 | 9 (12-23 07:07Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 711 | 78% | 7.7 | 9 (12-23 15:42Z) |
| ap-northeast-1 | 711 | 74% | 7.2 | 9 (12-23 15:42Z) |
| ap-northeast-2 | 711 | 100% | 9.0 | 9 (12-23 15:42Z) |
| ap-south-1 | 711 | 53% | 5.5 | 1 (12-23 15:42Z) |
| ap-southeast-2 | 711 | 37% | 4.3 | 9 (12-23 15:42Z) |
| ap-southeast-3 | 711 | 26% | 3.2 | 5 (12-23 15:42Z) |
| us-east-1 | 711 | 78% | 7.0 | 8 (12-23 15:42Z) |
| us-east-2 | 711 | 72% | 6.9 | 9 (12-23 15:42Z) |
| us-west-2 | 711 | 60% | 6.2 | 9 (12-23 15:42Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   991919993939999991991999329999999999999499399329
ap-northeast-2   999999999999999996999999919999999999999999989999
ap-south-1       119121411111119111111222222222222222929229222111
ap-southeast-2   991919191919921911111111119196999999991181199119
ap-southeast-3   991511511111111111111111111111111111111111111115
us-east-1        999996496487999965898999997699999999999999999898
us-east-2        999999999599999999859978997899999999999998998899
us-west-2        999849976999999999979956778689999999999978994999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 5 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 6 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 480 | 89% | 8.3 | 9 (12-23 15:42Z) |
| ap-east-1 ape1-az2 | 425 | 90% | 8.4 | 9 (12-23 07:07Z) |
| ap-east-1 ape1-az3 | 459 | 90% | 8.4 | 9 (12-23 15:42Z) |
| ap-northeast-1 apne1-az1 | 284 | 96% | 8.8 | 9 (12-23 15:42Z) |
| ap-northeast-1 apne1-az2 | 288 | 91% | 8.4 | 9 (12-23 15:42Z) |
| ap-northeast-1 apne1-az4 | 363 | 99% | 8.9 | 9 (12-23 15:42Z) |
| ap-northeast-2 apne2-az1 | 541 | 100% | 9.0 | 9 (12-23 15:42Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 559 | 100% | 9.0 | 9 (12-23 15:42Z) |
| ap-northeast-2 apne2-az4 | 442 | 89% | 8.4 | 9 (12-23 00:23Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 144 | 93% | 8.6 | 9 (12-23 15:42Z) |
| ap-southeast-2 apse2-az2 | 4 | 75% | 7.5 | 9 (12-19 20:12Z) |
| ap-southeast-2 apse2-az3 | 127 | 89% | 8.3 | 9 (12-20 16:04Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 168 | 99% | 8.9 | 9 (12-20 23:25Z) |
| us-east-1 use1-az4 | 200 | 90% | 8.4 | 3 (12-23 00:23Z) |
| us-east-1 use1-az5 | 151 | 99% | 8.9 | 9 (12-22 03:51Z) |
| us-east-1 use1-az6 | 193 | 94% | 8.6 | 9 (12-23 07:07Z) |
| us-east-2 use2-az1 | 268 | 98% | 8.8 | 9 (12-23 15:42Z) |
| us-east-2 use2-az2 | 278 | 99% | 8.9 | 9 (12-23 07:07Z) |
| us-east-2 use2-az3 | 306 | 97% | 8.8 | 9 (12-23 15:42Z) |
| us-west-2 usw2-az1 | 173 | 98% | 8.9 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az2 | 139 | 92% | 8.4 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az3 | 214 | 92% | 8.4 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.701500 | 2026-12-23T15:42:28Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.778300 | 2026-12-23T15:42:28Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.726100 | 2026-12-23T15:42:28Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.776800 | 2026-12-23T15:42:28Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.607900 | 2026-12-23T15:42:28Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.698900 | 2026-12-23T15:42:28Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.624600 | 2026-12-23T15:42:28Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.690100 | 2026-12-23T15:42:28Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596700 | 2026-12-23T15:42:28Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.677700 | 2026-12-23T15:42:28Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.587700 | 2026-12-23T15:42:28Z |
| ap-south-1 | ap-south-1a | Windows | 0.323900 | 2026-12-23T15:42:28Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.740700 | 2026-12-23T15:42:28Z |
| ap-south-1 | ap-south-1b | Windows | 0.368000 | 2026-12-23T15:42:28Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.633300 | 2026-12-23T15:42:28Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.454300 | 2026-12-23T15:42:28Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.604000 | 2026-12-23T15:42:28Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.394900 | 2026-12-23T15:42:28Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.602700 | 2026-12-23T15:42:28Z |
| us-east-1 | us-east-1a | Windows | 0.295200 | 2026-12-23T15:42:28Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.886000 | 2026-12-23T15:42:28Z |
| us-east-1 | us-east-1b | Windows | 0.343600 | 2026-12-23T15:42:28Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.712000 | 2026-12-23T15:42:28Z |
| us-east-1 | us-east-1c | Windows | 0.306100 | 2026-12-23T15:42:28Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.646700 | 2026-12-23T15:42:28Z |
| us-east-1 | us-east-1d | Windows | 0.285200 | 2026-12-23T15:42:28Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.782400 | 2026-12-23T15:42:28Z |
| us-east-1 | us-east-1f | Windows | 0.295600 | 2026-12-23T15:42:28Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.670800 | 2026-12-23T15:42:28Z |
| us-east-2 | us-east-2a | Windows | 0.592900 | 2026-12-23T15:42:28Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.616500 | 2026-12-23T15:42:28Z |
| us-east-2 | us-east-2b | Windows | 0.597500 | 2026-12-23T15:42:28Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.551500 | 2026-12-23T15:42:28Z |
| us-east-2 | us-east-2c | Windows | 0.592000 | 2026-12-23T15:42:28Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.512100 | 2026-12-23T15:42:28Z |
| us-west-2 | us-west-2a | Windows | 0.287100 | 2026-12-23T15:42:28Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.664000 | 2026-12-23T15:42:28Z |
| us-west-2 | us-west-2b | Windows | 0.307900 | 2026-12-23T15:42:28Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.501400 | 2026-12-23T15:42:28Z |
| us-west-2 | us-west-2c | Windows | 0.289300 | 2026-12-23T15:42:28Z |
