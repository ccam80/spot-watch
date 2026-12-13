# Spot placement score log

Generated 2026-12-13 23:42 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 678 | 49% | 5.2 | 9 (12-13 23:42Z) |
| ap-northeast-1 | 678 | 21% | 3.1 | 1 (12-13 23:42Z) |
| ap-northeast-2 | 678 | 69% | 7.0 | 9 (12-13 23:42Z) |
| ap-south-1 | 678 | 6% | 1.8 | 1 (12-13 23:42Z) |
| ap-southeast-2 | 678 | 5% | 1.3 | 1 (12-13 23:42Z) |
| ap-southeast-3 | 678 | 27% | 3.3 | 1 (12-13 23:42Z) |
| us-east-1 | 678 | 13% | 2.8 | 1 (12-13 23:42Z) |
| us-east-2 | 678 | 30% | 3.6 | 9 (12-13 23:42Z) |
| us-west-2 | 678 | 14% | 2.5 | 9 (12-13 23:42Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111999999999999991129211919999129991911131999
ap-northeast-1   111111111111993399912211432111127151212211112211
ap-northeast-2   111111991691199999999199913999999999991911999999
ap-south-1       111111111111111122111111111111111111121311111111
ap-southeast-2   111111111111111465131111111111111111111111111111
ap-southeast-3   111111111889999868999961181141838991511511111111
us-east-1        544433233334243233311111122322321122332231111231
us-east-2        999999991492232223222211222948999999911212222199
us-west-2        999111111144221112123312121211125913233333123299
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 201 | 4% | 1.4 | 1 (12-12 17:58Z) |
| ap-east-1 ape1-az2 | 474 | 69% | 6.8 | 9 (12-13 23:42Z) |
| ap-northeast-1 apne1-az1 | 183 | 12% | 2.1 | 1 (12-12 02:22Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 530 | 66% | 6.7 | 9 (12-13 23:42Z) |
| ap-northeast-2 apne2-az3 | 599 | 69% | 6.9 | 6 (12-13 23:42Z) |
| ap-northeast-2 apne2-az4 | 634 | 72% | 7.2 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az1 | 225 | 9% | 1.9 | 1 (12-12 17:58Z) |
| ap-south-1 aps1-az3 | 192 | 14% | 2.6 | 1 (12-10 16:44Z) |
| ap-southeast-2 apse2-az1 | 168 | 15% | 2.2 | 1 (12-11 08:28Z) |
| ap-southeast-2 apse2-az2 | 96 | 0% | 1.0 | 1 (12-13 07:29Z) |
| ap-southeast-3 apse3-az1 | 118 | 0% | 1.0 | 1 (12-12 17:58Z) |
| ap-southeast-3 apse3-az3 | 406 | 42% | 4.5 | 1 (12-11 08:28Z) |
| us-east-1 use1-az1 | 144 | 0% | 1.0 | 1 (12-11 08:28Z) |
| us-east-1 use1-az2 | 173 | 2% | 1.3 | 1 (12-13 23:42Z) |
| us-east-1 use1-az4 | 255 | 15% | 2.5 | 1 (12-11 08:28Z) |
| us-east-1 use1-az5 | 202 | 23% | 2.9 | 1 (12-09 00:01Z) |
| us-east-1 use1-az6 | 187 | 17% | 2.5 | 1 (12-12 02:22Z) |
| us-east-2 use2-az1 | 295 | 43% | 4.6 | 9 (12-13 23:42Z) |
| us-east-2 use2-az2 | 334 | 51% | 5.3 | 9 (12-13 23:42Z) |
| us-east-2 use2-az3 | 355 | 50% | 5.2 | 9 (12-13 23:42Z) |
| us-west-2 usw2-az1 | 237 | 32% | 3.8 | 9 (12-13 23:42Z) |
| us-west-2 usw2-az2 | 166 | 16% | 2.4 | 1 (12-12 02:22Z) |
| us-west-2 usw2-az3 | 285 | 22% | 3.0 | 9 (12-13 23:42Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 678 | 77% | 7.6 | 9 (12-13 23:42Z) |
| ap-northeast-1 | 678 | 74% | 7.2 | 9 (12-13 23:42Z) |
| ap-northeast-2 | 678 | 100% | 9.0 | 9 (12-13 23:42Z) |
| ap-south-1 | 678 | 55% | 5.7 | 9 (12-13 23:42Z) |
| ap-southeast-2 | 678 | 37% | 4.3 | 1 (12-13 23:42Z) |
| ap-southeast-3 | 678 | 27% | 3.3 | 1 (12-13 23:42Z) |
| us-east-1 | 678 | 77% | 6.9 | 9 (12-13 23:42Z) |
| us-east-2 | 678 | 71% | 6.9 | 9 (12-13 23:42Z) |
| us-west-2 | 678 | 59% | 6.1 | 9 (12-13 23:42Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   111222225999999999999932999199999991919993939999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       991111111111111199111111111141111119121411111119
ap-southeast-2   111111199999999999999911999199999991919191919921
ap-southeast-3   111111111889999868999961181141837991511511111111
us-east-1        999999999999999999988999688968999999996496487999
us-east-2        999999999999999999988887888999999999999999599999
us-west-2        999999394988984946556655454868599999849976999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 456 | 88% | 8.3 | 9 (12-13 07:29Z) |
| ap-east-1 ape1-az2 | 397 | 90% | 8.4 | 9 (12-13 23:42Z) |
| ap-east-1 ape1-az3 | 430 | 90% | 8.4 | 9 (12-13 23:42Z) |
| ap-northeast-1 apne1-az1 | 271 | 96% | 8.7 | 9 (12-13 23:42Z) |
| ap-northeast-1 apne1-az2 | 264 | 90% | 8.4 | 9 (12-13 23:42Z) |
| ap-northeast-1 apne1-az4 | 346 | 99% | 8.9 | 9 (12-13 07:29Z) |
| ap-northeast-2 apne2-az1 | 519 | 100% | 9.0 | 9 (12-13 07:29Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 539 | 100% | 9.0 | 9 (12-13 23:42Z) |
| ap-northeast-2 apne2-az4 | 428 | 89% | 8.3 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 137 | 93% | 8.5 | 9 (12-12 17:58Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 122 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 41 | 61% | 6.2 | 9 (12-13 07:29Z) |
| us-east-1 use1-az2 | 163 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-1 use1-az4 | 193 | 91% | 8.4 | 9 (12-13 07:29Z) |
| us-east-1 use1-az5 | 140 | 99% | 8.9 | 9 (12-13 07:29Z) |
| us-east-1 use1-az6 | 185 | 94% | 8.6 | 2 (12-10 01:27Z) |
| us-east-2 use2-az1 | 248 | 99% | 8.9 | 9 (12-10 01:27Z) |
| us-east-2 use2-az2 | 267 | 99% | 8.9 | 9 (12-13 07:29Z) |
| us-east-2 use2-az3 | 293 | 97% | 8.8 | 9 (12-13 23:42Z) |
| us-west-2 usw2-az1 | 156 | 98% | 8.9 | 9 (12-13 07:29Z) |
| us-west-2 usw2-az2 | 131 | 92% | 8.5 | 9 (12-13 23:42Z) |
| us-west-2 usw2-az3 | 196 | 91% | 8.4 | 9 (12-13 23:42Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.717900 | 2026-12-13T23:42:46Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-13T23:42:46Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.725900 | 2026-12-13T23:42:46Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-13T23:42:46Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.605800 | 2026-12-13T23:42:46Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-13T23:42:46Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.628000 | 2026-12-13T23:42:46Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-13T23:42:46Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.614500 | 2026-12-13T23:42:46Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-13T23:42:46Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.759900 | 2026-12-13T23:42:46Z |
| ap-south-1 | ap-south-1a | Windows | 0.306400 | 2026-12-13T23:42:46Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.741400 | 2026-12-13T23:42:46Z |
| ap-south-1 | ap-south-1b | Windows | 0.348700 | 2026-12-13T23:42:46Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.667700 | 2026-12-13T23:42:46Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.410100 | 2026-12-13T23:42:46Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.628600 | 2026-12-13T23:42:46Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.426000 | 2026-12-13T23:42:46Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.777600 | 2026-12-13T23:42:46Z |
| us-east-1 | us-east-1a | Windows | 0.308000 | 2026-12-13T23:42:46Z |
| us-east-1 | us-east-1b | Linux/UNIX | 1.006000 | 2026-12-13T23:42:46Z |
| us-east-1 | us-east-1b | Windows | 0.345000 | 2026-12-13T23:42:46Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.873200 | 2026-12-13T23:42:46Z |
| us-east-1 | us-east-1c | Windows | 0.303900 | 2026-12-13T23:42:46Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.772000 | 2026-12-13T23:42:46Z |
| us-east-1 | us-east-1d | Windows | 0.286000 | 2026-12-13T23:42:46Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.936700 | 2026-12-13T23:42:46Z |
| us-east-1 | us-east-1f | Windows | 0.285300 | 2026-12-13T23:42:46Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.590300 | 2026-12-13T23:42:46Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-13T23:42:46Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.545600 | 2026-12-13T23:42:46Z |
| us-east-2 | us-east-2b | Windows | 0.637200 | 2026-12-13T23:42:46Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.537600 | 2026-12-13T23:42:46Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-13T23:42:46Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.638500 | 2026-12-13T23:42:46Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-13T23:42:46Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.833400 | 2026-12-13T23:42:46Z |
| us-west-2 | us-west-2b | Windows | 0.296000 | 2026-12-13T23:42:46Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.547200 | 2026-12-13T23:42:46Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-13T23:42:46Z |
