# Spot placement score log

Generated 2026-12-18 16:10 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 690 | 48% | 5.1 | 1 (12-18 16:10Z) |
| ap-northeast-1 | 690 | 21% | 3.0 | 1 (12-18 16:10Z) |
| ap-northeast-2 | 690 | 69% | 7.0 | 9 (12-18 16:10Z) |
| ap-south-1 | 690 | 6% | 1.8 | 2 (12-18 16:10Z) |
| ap-southeast-2 | 690 | 4% | 1.3 | 1 (12-18 16:10Z) |
| ap-southeast-3 | 690 | 26% | 3.2 | 1 (12-18 16:10Z) |
| us-east-1 | 690 | 13% | 2.8 | 3 (12-18 16:10Z) |
| us-east-2 | 690 | 30% | 3.6 | 2 (12-18 16:10Z) |
| us-west-2 | 690 | 14% | 2.5 | 2 (12-18 16:10Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999991129211919999129991911131999911111111111
ap-northeast-1   993399912211432111127151212211112211221221212211
ap-northeast-2   199999999199913999999999991911999999961999998119
ap-south-1       111122111111111111111111121311111111111111222222
ap-southeast-2   111465131111111111111111111111111111111111111111
ap-southeast-3   999868999961181141838991511511111111111111111111
us-east-1        243233311111122322321122332231111231111112322223
us-east-2        232223222211222948999999911212222199622226422292
us-west-2        221112123312121211125913233333123299234243323232
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 203 | 4% | 1.4 | 1 (12-18 09:25Z) |
| ap-east-1 ape1-az2 | 480 | 69% | 6.8 | 1 (12-18 16:10Z) |
| ap-northeast-1 apne1-az1 | 191 | 12% | 2.0 | 1 (12-18 16:10Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 536 | 65% | 6.7 | 9 (12-18 16:10Z) |
| ap-northeast-2 apne2-az3 | 606 | 68% | 6.9 | 9 (12-18 16:10Z) |
| ap-northeast-2 apne2-az4 | 644 | 72% | 7.2 | 9 (12-18 16:10Z) |
| ap-south-1 aps1-az1 | 231 | 9% | 1.8 | 1 (12-18 09:25Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 176 | 14% | 2.1 | 1 (12-18 16:10Z) |
| ap-southeast-2 apse2-az2 | 101 | 0% | 1.0 | 1 (12-17 22:44Z) |
| ap-southeast-3 apse3-az1 | 119 | 0% | 1.0 | 1 (12-14 13:53Z) |
| ap-southeast-3 apse3-az3 | 414 | 41% | 4.5 | 1 (12-18 16:10Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 177 | 2% | 1.3 | 1 (12-18 09:25Z) |
| us-east-1 use1-az4 | 259 | 15% | 2.5 | 1 (12-18 09:25Z) |
| us-east-1 use1-az5 | 209 | 22% | 2.8 | 1 (12-18 16:10Z) |
| us-east-1 use1-az6 | 191 | 16% | 2.4 | 1 (12-18 09:25Z) |
| us-east-2 use2-az1 | 299 | 42% | 4.5 | 9 (12-18 09:25Z) |
| us-east-2 use2-az2 | 337 | 51% | 5.3 | 5 (12-18 09:25Z) |
| us-east-2 use2-az3 | 365 | 48% | 5.2 | 1 (12-18 16:10Z) |
| us-west-2 usw2-az1 | 243 | 31% | 3.8 | 1 (12-18 09:25Z) |
| us-west-2 usw2-az2 | 171 | 15% | 2.3 | 1 (12-18 16:10Z) |
| us-west-2 usw2-az3 | 288 | 22% | 3.0 | 1 (12-18 09:25Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 690 | 78% | 7.7 | 9 (12-18 16:10Z) |
| ap-northeast-1 | 690 | 74% | 7.1 | 9 (12-18 16:10Z) |
| ap-northeast-2 | 690 | 100% | 9.0 | 9 (12-18 16:10Z) |
| ap-south-1 | 690 | 54% | 5.6 | 2 (12-18 16:10Z) |
| ap-southeast-2 | 690 | 36% | 4.3 | 9 (12-18 16:10Z) |
| ap-southeast-3 | 690 | 26% | 3.2 | 1 (12-18 16:10Z) |
| us-east-1 | 690 | 78% | 6.9 | 7 (12-18 16:10Z) |
| us-east-2 | 690 | 72% | 6.9 | 7 (12-18 16:10Z) |
| us-west-2 | 690 | 59% | 6.1 | 8 (12-18 16:10Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999932999199999991919993939999991991999329
ap-northeast-2   999999999999999999999999999999999999996999999919
ap-south-1       111199111111111141111119121411111119111111222222
ap-southeast-2   999999999911999199999991919191919921911111111119
ap-southeast-3   999868999961181141837991511511111111111111111111
us-east-1        999999988999688968999999996496487999965898999997
us-east-2        999999988887888999999999999999599999999859978997
us-west-2        984946556655454868599999849976999999999979956778
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 467 | 88% | 8.3 | 9 (12-18 16:10Z) |
| ap-east-1 ape1-az2 | 408 | 90% | 8.4 | 9 (12-18 16:10Z) |
| ap-east-1 ape1-az3 | 441 | 90% | 8.4 | 9 (12-18 16:10Z) |
| ap-northeast-1 apne1-az1 | 276 | 96% | 8.7 | 9 (12-18 16:10Z) |
| ap-northeast-1 apne1-az2 | 272 | 90% | 8.4 | 9 (12-18 16:10Z) |
| ap-northeast-1 apne1-az4 | 353 | 99% | 8.9 | 9 (12-18 16:10Z) |
| ap-northeast-2 apne2-az1 | 527 | 100% | 9.0 | 9 (12-18 16:10Z) |
| ap-northeast-2 apne2-az2 | 146 | 89% | 8.3 | 9 (12-17 22:44Z) |
| ap-northeast-2 apne2-az3 | 546 | 100% | 9.0 | 9 (12-18 16:10Z) |
| ap-northeast-2 apne2-az4 | 435 | 89% | 8.3 | 9 (12-18 16:10Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 138 | 93% | 8.5 | 9 (12-14 13:53Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 123 | 89% | 8.3 | 9 (12-18 16:10Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 166 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-1 use1-az4 | 195 | 91% | 8.4 | 9 (12-18 09:25Z) |
| us-east-1 use1-az5 | 141 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-1 use1-az6 | 187 | 94% | 8.6 | 9 (12-18 09:25Z) |
| us-east-2 use2-az1 | 255 | 98% | 8.9 | 9 (12-18 09:25Z) |
| us-east-2 use2-az2 | 274 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-2 use2-az3 | 300 | 97% | 8.8 | 9 (12-18 09:25Z) |
| us-west-2 usw2-az1 | 161 | 98% | 8.9 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az2 | 133 | 92% | 8.4 | 2 (12-18 02:08Z) |
| us-west-2 usw2-az3 | 201 | 91% | 8.4 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.722700 | 2026-12-18T16:10:10Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-18T16:10:10Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.730600 | 2026-12-18T16:10:10Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-18T16:10:10Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.604200 | 2026-12-18T16:10:10Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-18T16:10:10Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.616200 | 2026-12-18T16:10:10Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-18T16:10:10Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.600100 | 2026-12-18T16:10:10Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-18T16:10:10Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.636800 | 2026-12-18T16:10:10Z |
| ap-south-1 | ap-south-1a | Windows | 0.337300 | 2026-12-18T16:10:10Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.847300 | 2026-12-18T16:10:10Z |
| ap-south-1 | ap-south-1b | Windows | 0.380100 | 2026-12-18T16:10:10Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.636800 | 2026-12-18T16:10:10Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.427700 | 2026-12-18T16:10:10Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.655300 | 2026-12-18T16:10:10Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.409900 | 2026-12-18T16:10:10Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.652800 | 2026-12-18T16:10:10Z |
| us-east-1 | us-east-1a | Windows | 0.309900 | 2026-12-18T16:10:10Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.954100 | 2026-12-18T16:10:10Z |
| us-east-1 | us-east-1b | Windows | 0.329300 | 2026-12-18T16:10:10Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.780100 | 2026-12-18T16:10:10Z |
| us-east-1 | us-east-1c | Windows | 0.299400 | 2026-12-18T16:10:10Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.718000 | 2026-12-18T16:10:10Z |
| us-east-1 | us-east-1d | Windows | 0.291800 | 2026-12-18T16:10:10Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.878400 | 2026-12-18T16:10:10Z |
| us-east-1 | us-east-1f | Windows | 0.293000 | 2026-12-18T16:10:10Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.677700 | 2026-12-18T16:10:10Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-18T16:10:10Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.557500 | 2026-12-18T16:10:10Z |
| us-east-2 | us-east-2b | Windows | 0.636900 | 2026-12-18T16:10:10Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.546100 | 2026-12-18T16:10:10Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-18T16:10:10Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.556800 | 2026-12-18T16:10:10Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-18T16:10:10Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.707200 | 2026-12-18T16:10:10Z |
| us-west-2 | us-west-2b | Windows | 0.317000 | 2026-12-18T16:10:10Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.475700 | 2026-12-18T16:10:10Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-18T16:10:10Z |
