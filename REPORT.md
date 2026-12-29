# Spot placement score log

Generated 2026-12-29 13:14 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 770 | 51% | 5.3 | 9 (12-29 13:13Z) |
| ap-northeast-1 | 770 | 19% | 2.9 | 2 (12-29 13:13Z) |
| ap-northeast-2 | 770 | 72% | 7.1 | 9 (12-29 13:13Z) |
| ap-south-1 | 770 | 5% | 1.8 | 1 (12-29 13:13Z) |
| ap-southeast-2 | 770 | 5% | 1.4 | 8 (12-29 13:13Z) |
| ap-southeast-3 | 770 | 30% | 3.4 | 9 (12-29 13:13Z) |
| us-east-1 | 770 | 17% | 3.1 | 3 (12-29 13:13Z) |
| us-east-2 | 770 | 36% | 4.1 | 9 (12-29 13:13Z) |
| us-west-2 | 770 | 21% | 3.1 | 9 (12-29 13:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   721111111111111111222222222222222222222222222222
ap-northeast-2   999999999999999944289899999999999999999945676899
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   191181116311111111111118911111112111111111111118
ap-southeast-3   999698889891811731448599999988999998845571778899
us-east-1        199999999999999999922229992993999999999992222223
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999999999991913849999999699999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 5 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 4 | 3 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 4 | 4 | 4 | 3 | 5 | 6 | 7 | 4 | 6 | 7 | 4 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 4 |
| us-west-2 | 3 | 3 | 4 | 4 | 3 | 3 | 4 | 4 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 218 | 4% | 1.4 | 1 (12-29 12:18Z) |
| ap-east-1 ape1-az2 | 543 | 72% | 7.0 | 9 (12-29 13:13Z) |
| ap-northeast-1 apne1-az1 | 197 | 11% | 2.0 | 1 (12-28 13:15Z) |
| ap-northeast-1 apne1-az4 | 333 | 35% | 4.1 | 1 (12-28 19:11Z) |
| ap-northeast-2 apne2-az1 | 561 | 66% | 6.7 | 4 (12-29 13:13Z) |
| ap-northeast-2 apne2-az3 | 628 | 68% | 6.8 | 1 (12-29 07:15Z) |
| ap-northeast-2 apne2-az4 | 721 | 75% | 7.3 | 9 (12-29 13:13Z) |
| ap-south-1 aps1-az1 | 240 | 9% | 1.8 | 1 (12-29 11:13Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 185 | 16% | 2.2 | 8 (12-29 13:13Z) |
| ap-southeast-2 apse2-az2 | 107 | 0% | 1.0 | 1 (12-28 18:15Z) |
| ap-southeast-3 apse3-az1 | 132 | 0% | 1.0 | 1 (12-28 17:12Z) |
| ap-southeast-3 apse3-az3 | 461 | 45% | 4.7 | 9 (12-29 13:13Z) |
| us-east-1 use1-az1 | 150 | 1% | 1.1 | 1 (12-29 07:15Z) |
| us-east-1 use1-az2 | 193 | 5% | 1.5 | 1 (12-29 12:18Z) |
| us-east-1 use1-az4 | 281 | 21% | 3.0 | 9 (12-29 05:22Z) |
| us-east-1 use1-az5 | 254 | 32% | 3.6 | 9 (12-29 05:22Z) |
| us-east-1 use1-az6 | 220 | 24% | 3.0 | 1 (12-29 10:13Z) |
| us-east-2 use2-az1 | 367 | 52% | 5.3 | 9 (12-29 13:13Z) |
| us-east-2 use2-az2 | 406 | 58% | 5.8 | 9 (12-29 13:13Z) |
| us-east-2 use2-az3 | 441 | 55% | 5.6 | 9 (12-29 13:13Z) |
| us-west-2 usw2-az1 | 311 | 42% | 4.6 | 9 (12-29 13:13Z) |
| us-west-2 usw2-az2 | 212 | 30% | 3.5 | 9 (12-29 11:13Z) |
| us-west-2 usw2-az3 | 344 | 33% | 3.8 | 9 (12-29 13:13Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 770 | 80% | 7.8 | 9 (12-29 13:13Z) |
| ap-northeast-1 | 770 | 75% | 7.2 | 9 (12-29 13:13Z) |
| ap-northeast-2 | 770 | 100% | 9.0 | 9 (12-29 13:13Z) |
| ap-south-1 | 770 | 49% | 5.2 | 1 (12-29 13:13Z) |
| ap-southeast-2 | 770 | 38% | 4.4 | 9 (12-29 13:13Z) |
| ap-southeast-3 | 770 | 30% | 3.4 | 9 (12-29 13:13Z) |
| us-east-1 | 770 | 80% | 7.2 | 9 (12-29 13:13Z) |
| us-east-2 | 770 | 75% | 7.1 | 9 (12-29 13:13Z) |
| us-west-2 | 770 | 63% | 6.4 | 9 (12-29 13:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999931229999999999999999999999999999
ap-northeast-2   999999999999999998699999999999999999999999899999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   999199926399111191119999951111132111191111999999
ap-southeast-3   999698889891811731448599999988999998845571778899
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 5 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 7 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 6 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 513 | 89% | 8.4 | 9 (12-29 09:15Z) |
| ap-east-1 ape1-az2 | 445 | 91% | 8.4 | 9 (12-29 13:13Z) |
| ap-east-1 ape1-az3 | 504 | 91% | 8.5 | 9 (12-29 11:13Z) |
| ap-northeast-1 apne1-az1 | 295 | 96% | 8.8 | 9 (12-29 12:18Z) |
| ap-northeast-1 apne1-az2 | 321 | 92% | 8.5 | 9 (12-29 13:13Z) |
| ap-northeast-1 apne1-az4 | 383 | 99% | 8.9 | 9 (12-29 07:15Z) |
| ap-northeast-2 apne2-az1 | 556 | 100% | 9.0 | 9 (12-29 11:13Z) |
| ap-northeast-2 apne2-az2 | 156 | 90% | 8.3 | 9 (12-28 19:11Z) |
| ap-northeast-2 apne2-az3 | 572 | 100% | 9.0 | 9 (12-29 13:13Z) |
| ap-northeast-2 apne2-az4 | 466 | 90% | 8.4 | 9 (12-29 13:13Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 153 | 93% | 8.6 | 9 (12-29 13:13Z) |
| ap-southeast-2 apse2-az2 | 6 | 83% | 8.0 | 9 (12-28 12:19Z) |
| ap-southeast-2 apse2-az3 | 138 | 90% | 8.4 | 9 (12-29 11:13Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 96 | 53% | 6.0 | 9 (12-29 12:18Z) |
| us-east-1 use1-az1 | 61 | 72% | 7.0 | 9 (12-29 11:13Z) |
| us-east-1 use1-az2 | 198 | 99% | 8.9 | 9 (12-29 13:13Z) |
| us-east-1 use1-az4 | 218 | 91% | 8.4 | 9 (12-29 12:18Z) |
| us-east-1 use1-az5 | 185 | 99% | 8.9 | 9 (12-29 12:18Z) |
| us-east-1 use1-az6 | 227 | 95% | 8.6 | 9 (12-29 13:13Z) |
| us-east-2 use2-az1 | 309 | 98% | 8.9 | 9 (12-29 13:13Z) |
| us-east-2 use2-az2 | 308 | 99% | 8.9 | 9 (12-29 12:18Z) |
| us-east-2 use2-az3 | 340 | 97% | 8.8 | 9 (12-29 13:13Z) |
| us-west-2 usw2-az1 | 194 | 98% | 8.9 | 9 (12-29 13:13Z) |
| us-west-2 usw2-az2 | 176 | 94% | 8.6 | 9 (12-29 12:18Z) |
| us-west-2 usw2-az3 | 246 | 93% | 8.5 | 9 (12-29 12:18Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.706100 | 2026-12-29T13:13:57Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.726100 | 2026-12-29T13:13:57Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.698000 | 2026-12-29T13:13:57Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.693600 | 2026-12-29T13:13:57Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.664000 | 2026-12-29T13:13:57Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.640100 | 2026-12-29T13:13:57Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.664500 | 2026-12-29T13:13:57Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.625900 | 2026-12-29T13:13:57Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.597000 | 2026-12-29T13:13:57Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.625800 | 2026-12-29T13:13:57Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.610900 | 2026-12-29T13:13:57Z |
| ap-south-1 | ap-south-1a | Windows | 0.308200 | 2026-12-29T13:13:57Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.660800 | 2026-12-29T13:13:57Z |
| ap-south-1 | ap-south-1b | Windows | 0.340700 | 2026-12-29T13:13:57Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.615300 | 2026-12-29T13:13:57Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.485200 | 2026-12-29T13:13:57Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-29T13:13:57Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.370200 | 2026-12-29T13:13:57Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.534100 | 2026-12-29T13:13:57Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-29T13:13:57Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.796700 | 2026-12-29T13:13:57Z |
| us-east-1 | us-east-1b | Windows | 0.320600 | 2026-12-29T13:13:57Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.620700 | 2026-12-29T13:13:57Z |
| us-east-1 | us-east-1c | Windows | 0.292000 | 2026-12-29T13:13:57Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.569900 | 2026-12-29T13:13:57Z |
| us-east-1 | us-east-1d | Windows | 0.286000 | 2026-12-29T13:13:57Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.672100 | 2026-12-29T13:13:57Z |
| us-east-1 | us-east-1f | Windows | 0.289500 | 2026-12-29T13:13:57Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.599200 | 2026-12-29T13:13:57Z |
| us-east-2 | us-east-2a | Windows | 0.551100 | 2026-12-29T13:13:57Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.576600 | 2026-12-29T13:13:57Z |
| us-east-2 | us-east-2b | Windows | 0.554500 | 2026-12-29T13:13:57Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.498600 | 2026-12-29T13:13:57Z |
| us-east-2 | us-east-2c | Windows | 0.540800 | 2026-12-29T13:13:57Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.496600 | 2026-12-29T13:13:57Z |
| us-west-2 | us-west-2a | Windows | 0.297400 | 2026-12-29T13:13:57Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.612000 | 2026-12-29T13:13:57Z |
| us-west-2 | us-west-2b | Windows | 0.297300 | 2026-12-29T13:13:57Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.489100 | 2026-12-29T13:13:57Z |
| us-west-2 | us-west-2c | Windows | 0.304400 | 2026-12-29T13:13:57Z |
