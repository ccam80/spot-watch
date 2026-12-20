# Spot placement score log

Generated 2026-12-20 10:44 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 699 | 48% | 5.1 | 1 (12-20 10:44Z) |
| ap-northeast-1 | 699 | 20% | 3.0 | 2 (12-20 10:44Z) |
| ap-northeast-2 | 699 | 70% | 7.0 | 9 (12-20 10:44Z) |
| ap-south-1 | 699 | 6% | 1.8 | 2 (12-20 10:44Z) |
| ap-southeast-2 | 699 | 4% | 1.3 | 2 (12-20 10:44Z) |
| ap-southeast-3 | 699 | 26% | 3.2 | 1 (12-20 10:44Z) |
| us-east-1 | 699 | 13% | 2.8 | 1 (12-20 10:44Z) |
| us-east-2 | 699 | 30% | 3.7 | 9 (12-20 10:44Z) |
| us-west-2 | 699 | 14% | 2.5 | 9 (12-20 10:44Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        129211919999129991911131999911111111111111111111
ap-northeast-1   211432111127151212211112211221221212211122122222
ap-northeast-2   199913999999999991911999999961999998119999999999
ap-south-1       111111111111111121311111111111111222222212222222
ap-southeast-2   111111111111111111111111111111111111111112111112
ap-southeast-3   961181141838991511511111111111111111111111111111
us-east-1        111122322321122332231111231111112322223233911111
us-east-2        211222948999999911212222199622226422292239953299
us-west-2        312121211125913233333123299234243323232345623899
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 4 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 207 | 4% | 1.4 | 1 (12-20 04:47Z) |
| ap-east-1 ape1-az2 | 483 | 68% | 6.8 | 1 (12-19 23:49Z) |
| ap-northeast-1 apne1-az1 | 194 | 11% | 2.0 | 1 (12-20 10:44Z) |
| ap-northeast-1 apne1-az4 | 324 | 35% | 4.1 | 1 (12-20 04:47Z) |
| ap-northeast-2 apne2-az1 | 543 | 66% | 6.7 | 9 (12-20 04:47Z) |
| ap-northeast-2 apne2-az3 | 615 | 68% | 6.8 | 8 (12-20 10:44Z) |
| ap-northeast-2 apne2-az4 | 653 | 73% | 7.2 | 9 (12-20 10:44Z) |
| ap-south-1 aps1-az1 | 233 | 9% | 1.8 | 1 (12-19 16:55Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 103 | 0% | 1.0 | 1 (12-19 20:12Z) |
| ap-southeast-3 apse3-az1 | 122 | 0% | 1.0 | 1 (12-20 04:47Z) |
| ap-southeast-3 apse3-az3 | 417 | 41% | 4.4 | 1 (12-19 20:12Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 179 | 2% | 1.3 | 1 (12-19 16:55Z) |
| us-east-1 use1-az4 | 261 | 15% | 2.5 | 1 (12-19 16:55Z) |
| us-east-1 use1-az5 | 214 | 21% | 2.8 | 1 (12-20 04:47Z) |
| us-east-1 use1-az6 | 192 | 17% | 2.5 | 9 (12-19 11:55Z) |
| us-east-2 use2-az1 | 304 | 43% | 4.6 | 9 (12-20 10:44Z) |
| us-east-2 use2-az2 | 340 | 51% | 5.3 | 2 (12-20 10:44Z) |
| us-east-2 use2-az3 | 373 | 49% | 5.1 | 9 (12-20 10:44Z) |
| us-west-2 usw2-az1 | 251 | 31% | 3.8 | 9 (12-20 10:44Z) |
| us-west-2 usw2-az2 | 173 | 16% | 2.4 | 9 (12-20 10:44Z) |
| us-west-2 usw2-az3 | 290 | 22% | 3.0 | 9 (12-20 10:44Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 699 | 78% | 7.7 | 9 (12-20 10:44Z) |
| ap-northeast-1 | 699 | 75% | 7.2 | 9 (12-20 10:44Z) |
| ap-northeast-2 | 699 | 100% | 9.0 | 9 (12-20 10:44Z) |
| ap-south-1 | 699 | 53% | 5.6 | 2 (12-20 10:44Z) |
| ap-southeast-2 | 699 | 37% | 4.3 | 9 (12-20 10:44Z) |
| ap-southeast-3 | 699 | 26% | 3.2 | 1 (12-20 10:44Z) |
| us-east-1 | 699 | 78% | 7.0 | 9 (12-20 10:44Z) |
| us-east-2 | 699 | 72% | 6.9 | 9 (12-20 10:44Z) |
| us-west-2 | 699 | 60% | 6.1 | 9 (12-20 10:44Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   932999199999991919993939999991991999329999999999
ap-northeast-2   999999999999999999999999999996999999919999999999
ap-south-1       111111141111119121411111119111111222222222222222
ap-southeast-2   911999199999991919191919921911111111119196999999
ap-southeast-3   961181141837991511511111111111111111111111111111
us-east-1        999688968999999996496487999965898999997699999999
us-east-2        887888999999999999999599999999859978997899999999
us-west-2        655454868599999849976999999999979956778689999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 4 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 470 | 89% | 8.3 | 9 (12-19 20:12Z) |
| ap-east-1 ape1-az2 | 416 | 90% | 8.4 | 9 (12-20 10:44Z) |
| ap-east-1 ape1-az3 | 448 | 90% | 8.4 | 9 (12-20 10:44Z) |
| ap-northeast-1 apne1-az1 | 279 | 96% | 8.7 | 9 (12-19 23:49Z) |
| ap-northeast-1 apne1-az2 | 281 | 90% | 8.4 | 9 (12-20 10:44Z) |
| ap-northeast-1 apne1-az4 | 357 | 99% | 8.9 | 9 (12-19 23:49Z) |
| ap-northeast-2 apne2-az1 | 535 | 100% | 9.0 | 9 (12-20 04:47Z) |
| ap-northeast-2 apne2-az2 | 149 | 89% | 8.3 | 9 (12-19 23:49Z) |
| ap-northeast-2 apne2-az3 | 552 | 100% | 9.0 | 9 (12-20 10:44Z) |
| ap-northeast-2 apne2-az4 | 436 | 89% | 8.3 | 9 (12-18 21:04Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 140 | 93% | 8.6 | 9 (12-19 16:55Z) |
| ap-southeast-2 apse2-az2 | 4 | 75% | 7.5 | 9 (12-19 20:12Z) |
| ap-southeast-2 apse2-az3 | 126 | 89% | 8.3 | 9 (12-20 10:44Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 167 | 99% | 8.9 | 9 (12-19 20:12Z) |
| us-east-1 use1-az4 | 197 | 91% | 8.4 | 9 (12-19 23:49Z) |
| us-east-1 use1-az5 | 148 | 99% | 8.9 | 9 (12-20 10:44Z) |
| us-east-1 use1-az6 | 189 | 94% | 8.6 | 9 (12-19 20:12Z) |
| us-east-2 use2-az1 | 260 | 98% | 8.8 | 9 (12-20 10:44Z) |
| us-east-2 use2-az2 | 274 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-2 use2-az3 | 300 | 97% | 8.8 | 9 (12-18 09:25Z) |
| us-west-2 usw2-az1 | 167 | 98% | 8.9 | 9 (12-20 10:44Z) |
| us-west-2 usw2-az2 | 136 | 92% | 8.4 | 9 (12-20 10:44Z) |
| us-west-2 usw2-az3 | 207 | 91% | 8.4 | 9 (12-20 10:44Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714900 | 2026-12-20T10:44:24Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.819200 | 2026-12-20T10:44:24Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.730100 | 2026-12-20T10:44:24Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.813400 | 2026-12-20T10:44:24Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.604000 | 2026-12-20T10:44:24Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.724300 | 2026-12-20T10:44:24Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.616300 | 2026-12-20T10:44:24Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.725400 | 2026-12-20T10:44:24Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.598800 | 2026-12-20T10:44:24Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.719500 | 2026-12-20T10:44:24Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.616800 | 2026-12-20T10:44:24Z |
| ap-south-1 | ap-south-1a | Windows | 0.330800 | 2026-12-20T10:44:24Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.810900 | 2026-12-20T10:44:24Z |
| ap-south-1 | ap-south-1b | Windows | 0.377300 | 2026-12-20T10:44:24Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.635300 | 2026-12-20T10:44:24Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.433200 | 2026-12-20T10:44:24Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.635200 | 2026-12-20T10:44:24Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.404800 | 2026-12-20T10:44:24Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.631000 | 2026-12-20T10:44:24Z |
| us-east-1 | us-east-1a | Windows | 0.305200 | 2026-12-20T10:44:24Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.924600 | 2026-12-20T10:44:24Z |
| us-east-1 | us-east-1b | Windows | 0.334800 | 2026-12-20T10:44:24Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.757200 | 2026-12-20T10:44:24Z |
| us-east-1 | us-east-1c | Windows | 0.302700 | 2026-12-20T10:44:24Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.697700 | 2026-12-20T10:44:24Z |
| us-east-1 | us-east-1d | Windows | 0.291400 | 2026-12-20T10:44:24Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.842600 | 2026-12-20T10:44:24Z |
| us-east-1 | us-east-1f | Windows | 0.296100 | 2026-12-20T10:44:24Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.690200 | 2026-12-20T10:44:24Z |
| us-east-2 | us-east-2a | Windows | 0.619800 | 2026-12-20T10:44:24Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.575200 | 2026-12-20T10:44:24Z |
| us-east-2 | us-east-2b | Windows | 0.625900 | 2026-12-20T10:44:24Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.548900 | 2026-12-20T10:44:24Z |
| us-east-2 | us-east-2c | Windows | 0.626600 | 2026-12-20T10:44:24Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.541100 | 2026-12-20T10:44:24Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-20T10:44:24Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.692600 | 2026-12-20T10:44:24Z |
| us-west-2 | us-west-2b | Windows | 0.314100 | 2026-12-20T10:44:24Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.491000 | 2026-12-20T10:44:24Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-20T10:44:24Z |
