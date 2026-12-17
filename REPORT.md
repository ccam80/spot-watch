# Spot placement score log

Generated 2026-12-17 22:44 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 687 | 48% | 5.1 | 1 (12-17 22:44Z) |
| ap-northeast-1 | 687 | 21% | 3.0 | 2 (12-17 22:44Z) |
| ap-northeast-2 | 687 | 69% | 7.0 | 8 (12-17 22:44Z) |
| ap-south-1 | 687 | 6% | 1.8 | 2 (12-17 22:44Z) |
| ap-southeast-2 | 687 | 5% | 1.3 | 1 (12-17 22:44Z) |
| ap-southeast-3 | 687 | 26% | 3.2 | 1 (12-17 22:44Z) |
| us-east-1 | 687 | 13% | 2.8 | 2 (12-17 22:44Z) |
| us-east-2 | 687 | 30% | 3.6 | 2 (12-17 22:44Z) |
| us-west-2 | 687 | 14% | 2.5 | 3 (12-17 22:44Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999991129211919999129991911131999911111111
ap-northeast-1   111993399912211432111127151212211112211221221212
ap-northeast-2   691199999999199913999999999991911999999961999998
ap-south-1       111111122111111111111111111121311111111111111222
ap-southeast-2   111111465131111111111111111111111111111111111111
ap-southeast-3   889999868999961181141838991511511111111111111111
us-east-1        334243233311111122322321122332231111231111112322
us-east-2        492232223222211222948999999911212222199622226422
us-west-2        144221112123312121211125913233333123299234243323
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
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
| ap-east-1 ape1-az1 | 202 | 4% | 1.4 | 1 (12-17 05:40Z) |
| ap-east-1 ape1-az2 | 478 | 69% | 6.8 | 1 (12-17 18:20Z) |
| ap-northeast-1 apne1-az1 | 190 | 12% | 2.1 | 1 (12-17 22:44Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 534 | 66% | 6.7 | 9 (12-17 18:20Z) |
| ap-northeast-2 apne2-az3 | 605 | 68% | 6.9 | 1 (12-17 22:44Z) |
| ap-northeast-2 apne2-az4 | 642 | 72% | 7.2 | 8 (12-17 22:44Z) |
| ap-south-1 aps1-az1 | 230 | 9% | 1.8 | 1 (12-17 22:44Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 174 | 14% | 2.1 | 1 (12-17 22:44Z) |
| ap-southeast-2 apse2-az2 | 101 | 0% | 1.0 | 1 (12-17 22:44Z) |
| ap-southeast-3 apse3-az1 | 119 | 0% | 1.0 | 1 (12-14 13:53Z) |
| ap-southeast-3 apse3-az3 | 412 | 42% | 4.5 | 1 (12-17 22:44Z) |
| us-east-1 use1-az1 | 145 | 0% | 1.0 | 1 (12-16 17:02Z) |
| us-east-1 use1-az2 | 175 | 2% | 1.3 | 1 (12-17 18:20Z) |
| us-east-1 use1-az4 | 258 | 15% | 2.5 | 1 (12-16 17:02Z) |
| us-east-1 use1-az5 | 207 | 22% | 2.9 | 1 (12-17 22:44Z) |
| us-east-1 use1-az6 | 190 | 16% | 2.4 | 1 (12-17 05:40Z) |
| us-east-2 use2-az1 | 298 | 42% | 4.5 | 1 (12-16 17:02Z) |
| us-east-2 use2-az2 | 336 | 51% | 5.3 | 1 (12-17 05:40Z) |
| us-east-2 use2-az3 | 362 | 49% | 5.2 | 1 (12-17 22:44Z) |
| us-west-2 usw2-az1 | 242 | 31% | 3.8 | 1 (12-17 22:44Z) |
| us-west-2 usw2-az2 | 169 | 15% | 2.4 | 1 (12-17 18:20Z) |
| us-west-2 usw2-az3 | 287 | 22% | 3.0 | 1 (12-17 05:40Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 687 | 78% | 7.7 | 9 (12-17 22:44Z) |
| ap-northeast-1 | 687 | 74% | 7.2 | 9 (12-17 22:44Z) |
| ap-northeast-2 | 687 | 100% | 9.0 | 9 (12-17 22:44Z) |
| ap-south-1 | 687 | 54% | 5.6 | 2 (12-17 22:44Z) |
| ap-southeast-2 | 687 | 36% | 4.3 | 1 (12-17 22:44Z) |
| ap-southeast-3 | 687 | 26% | 3.2 | 1 (12-17 22:44Z) |
| us-east-1 | 687 | 78% | 6.9 | 9 (12-17 22:44Z) |
| us-east-2 | 687 | 71% | 6.9 | 8 (12-17 22:44Z) |
| us-west-2 | 687 | 59% | 6.1 | 6 (12-17 22:44Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999932999199999991919993939999991991999
ap-northeast-2   999999999999999999999999999999999999999996999999
ap-south-1       111111199111111111141111119121411111119111111222
ap-southeast-2   999999999999911999199999991919191919921911111111
ap-southeast-3   889999868999961181141837991511511111111111111111
us-east-1        999999999988999688968999999996496487999965898999
us-east-2        999999999988887888999999999999999599999999859978
us-west-2        988984946556655454868599999849976999999999979956
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 464 | 88% | 8.3 | 9 (12-17 22:44Z) |
| ap-east-1 ape1-az2 | 405 | 90% | 8.4 | 9 (12-17 22:44Z) |
| ap-east-1 ape1-az3 | 438 | 90% | 8.4 | 9 (12-17 22:44Z) |
| ap-northeast-1 apne1-az1 | 275 | 96% | 8.7 | 9 (12-17 22:44Z) |
| ap-northeast-1 apne1-az2 | 271 | 90% | 8.4 | 9 (12-17 22:44Z) |
| ap-northeast-1 apne1-az4 | 351 | 99% | 8.9 | 9 (12-17 22:44Z) |
| ap-northeast-2 apne2-az1 | 526 | 100% | 9.0 | 9 (12-17 22:44Z) |
| ap-northeast-2 apne2-az2 | 146 | 89% | 8.3 | 9 (12-17 22:44Z) |
| ap-northeast-2 apne2-az3 | 545 | 100% | 9.0 | 9 (12-17 22:44Z) |
| ap-northeast-2 apne2-az4 | 434 | 89% | 8.3 | 8 (12-17 22:44Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 138 | 93% | 8.5 | 9 (12-14 13:53Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 122 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 165 | 99% | 8.9 | 5 (12-17 18:20Z) |
| us-east-1 use1-az4 | 193 | 91% | 8.4 | 9 (12-13 07:29Z) |
| us-east-1 use1-az5 | 140 | 99% | 8.9 | 9 (12-13 07:29Z) |
| us-east-1 use1-az6 | 185 | 94% | 8.6 | 2 (12-10 01:27Z) |
| us-east-2 use2-az1 | 253 | 98% | 8.9 | 9 (12-17 12:51Z) |
| us-east-2 use2-az2 | 272 | 99% | 8.9 | 9 (12-17 12:51Z) |
| us-east-2 use2-az3 | 298 | 97% | 8.8 | 9 (12-17 12:51Z) |
| us-west-2 usw2-az1 | 161 | 98% | 8.9 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az2 | 132 | 92% | 8.5 | 9 (12-16 05:52Z) |
| us-west-2 usw2-az3 | 201 | 91% | 8.4 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.723500 | 2026-12-17T22:44:39Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-17T22:44:39Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.731100 | 2026-12-17T22:44:39Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-17T22:44:39Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.607700 | 2026-12-17T22:44:39Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-17T22:44:39Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.619000 | 2026-12-17T22:44:39Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-17T22:44:39Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.606900 | 2026-12-17T22:44:39Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-17T22:44:39Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.667600 | 2026-12-17T22:44:39Z |
| ap-south-1 | ap-south-1a | Windows | 0.337100 | 2026-12-17T22:44:39Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.863800 | 2026-12-17T22:44:39Z |
| ap-south-1 | ap-south-1b | Windows | 0.368700 | 2026-12-17T22:44:39Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.638200 | 2026-12-17T22:44:39Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.424700 | 2026-12-17T22:44:39Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.661100 | 2026-12-17T22:44:39Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.412200 | 2026-12-17T22:44:39Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.676000 | 2026-12-17T22:44:39Z |
| us-east-1 | us-east-1a | Windows | 0.305800 | 2026-12-17T22:44:39Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.961600 | 2026-12-17T22:44:39Z |
| us-east-1 | us-east-1b | Windows | 0.332200 | 2026-12-17T22:44:39Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.818400 | 2026-12-17T22:44:39Z |
| us-east-1 | us-east-1c | Windows | 0.298300 | 2026-12-17T22:44:39Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.737600 | 2026-12-17T22:44:39Z |
| us-east-1 | us-east-1d | Windows | 0.291200 | 2026-12-17T22:44:39Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.897100 | 2026-12-17T22:44:39Z |
| us-east-1 | us-east-1f | Windows | 0.292100 | 2026-12-17T22:44:39Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.671300 | 2026-12-17T22:44:39Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-17T22:44:39Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.550800 | 2026-12-17T22:44:39Z |
| us-east-2 | us-east-2b | Windows | 0.637200 | 2026-12-17T22:44:39Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.542800 | 2026-12-17T22:44:39Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-17T22:44:39Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.579300 | 2026-12-17T22:44:39Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-17T22:44:39Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.729000 | 2026-12-17T22:44:39Z |
| us-west-2 | us-west-2b | Windows | 0.314900 | 2026-12-17T22:44:39Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.490900 | 2026-12-17T22:44:39Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-17T22:44:39Z |
