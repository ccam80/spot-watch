# Spot placement score log

Generated 2026-11-30 00:38 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 629 | 48% | 5.1 | 9 (11-30 00:38Z) |
| ap-northeast-1 | 629 | 22% | 3.1 | 1 (11-30 00:38Z) |
| ap-northeast-2 | 629 | 69% | 7.0 | 9 (11-30 00:38Z) |
| ap-south-1 | 629 | 6% | 1.9 | 9 (11-30 00:38Z) |
| ap-southeast-2 | 629 | 5% | 1.3 | 1 (11-30 00:38Z) |
| ap-southeast-3 | 629 | 25% | 3.2 | 3 (11-30 00:38Z) |
| us-east-1 | 629 | 14% | 2.9 | 3 (11-30 00:38Z) |
| us-east-2 | 629 | 29% | 3.5 | 9 (11-30 00:38Z) |
| us-west-2 | 629 | 14% | 2.5 | 2 (11-30 00:38Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        911911111199999999999999999999999999999999999999
ap-northeast-1   111122121233999991999999999999119951999999999931
ap-northeast-2   999111151192111999999999999999999999999999999999
ap-south-1       111111111111112111998999999999111111113999998999
ap-southeast-2   111111111125591132475861645999899999996189886111
ap-southeast-3   111131111386687832688899984488368998998987898883
us-east-1        334443334233452444443223332332253399969843822323
us-east-2        111111111142272222222222232189139982111129999999
us-west-2        979999112999999911139919999999999999999211969912
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 7 | 4 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 3 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 8 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 3 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 2 | 5 | 5 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 187 | 5% | 1.5 | 1 (11-28 18:15Z) |
| ap-east-1 ape1-az2 | 443 | 68% | 6.8 | 9 (11-30 00:38Z) |
| ap-northeast-1 apne1-az1 | 164 | 13% | 2.2 | 8 (11-29 16:14Z) |
| ap-northeast-1 apne1-az4 | 308 | 35% | 4.1 | 9 (11-29 22:13Z) |
| ap-northeast-2 apne2-az1 | 502 | 65% | 6.7 | 9 (11-30 00:38Z) |
| ap-northeast-2 apne2-az3 | 566 | 69% | 7.0 | 9 (11-30 00:38Z) |
| ap-northeast-2 apne2-az4 | 594 | 72% | 7.2 | 9 (11-30 00:38Z) |
| ap-south-1 aps1-az1 | 202 | 10% | 1.9 | 6 (11-30 00:38Z) |
| ap-south-1 aps1-az3 | 185 | 14% | 2.7 | 8 (11-30 00:38Z) |
| ap-southeast-2 apse2-az1 | 152 | 15% | 2.2 | 9 (11-29 18:16Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 112 | 0% | 1.0 | 1 (11-28 18:15Z) |
| ap-southeast-3 apse3-az3 | 377 | 40% | 4.4 | 3 (11-30 00:38Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 159 | 3% | 1.3 | 1 (11-29 07:14Z) |
| us-east-1 use1-az4 | 227 | 17% | 2.7 | 2 (11-29 16:14Z) |
| us-east-1 use1-az5 | 196 | 23% | 3.0 | 7 (11-29 15:12Z) |
| us-east-1 use1-az6 | 165 | 19% | 2.7 | 1 (11-29 07:14Z) |
| us-east-2 use2-az1 | 259 | 42% | 4.6 | 9 (11-30 00:38Z) |
| us-east-2 use2-az2 | 309 | 50% | 5.2 | 9 (11-30 00:38Z) |
| us-east-2 use2-az3 | 328 | 48% | 5.1 | 9 (11-30 00:38Z) |
| us-west-2 usw2-az1 | 219 | 32% | 3.8 | 9 (11-29 22:13Z) |
| us-west-2 usw2-az2 | 151 | 17% | 2.5 | 9 (11-29 12:19Z) |
| us-west-2 usw2-az3 | 258 | 24% | 3.2 | 9 (11-29 22:13Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 629 | 76% | 7.5 | 9 (11-30 00:38Z) |
| ap-northeast-1 | 629 | 75% | 7.2 | 9 (11-30 00:38Z) |
| ap-northeast-2 | 629 | 100% | 9.0 | 9 (11-30 00:38Z) |
| ap-south-1 | 629 | 58% | 5.9 | 9 (11-30 00:38Z) |
| ap-southeast-2 | 629 | 34% | 4.2 | 9 (11-30 00:38Z) |
| ap-southeast-3 | 629 | 25% | 3.2 | 3 (11-30 00:38Z) |
| us-east-1 | 629 | 76% | 6.8 | 9 (11-30 00:38Z) |
| us-east-2 | 629 | 69% | 6.7 | 9 (11-30 00:38Z) |
| us-west-2 | 629 | 56% | 6.0 | 9 (11-30 00:38Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999196811111124139999999999999229991139999999999
ap-southeast-2   999999999999999999999999999999999999999999999999
ap-southeast-3   111131111386687832688899984488368998998987898883
us-east-1        899999999999999999999999999999999999999999999999
us-east-2        112999999999999999955599985799999999999999999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 6 | 6 | 5 | 4 | 3 | 3 | 4 | 4 | 3 | 5 | 4 | 5 | 5 | 6 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 6 | 6 | 5 | 7 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 413 | 87% | 8.2 | 9 (11-30 00:38Z) |
| ap-east-1 ape1-az2 | 362 | 89% | 8.3 | 9 (11-30 00:38Z) |
| ap-east-1 ape1-az3 | 398 | 89% | 8.3 | 9 (11-29 23:12Z) |
| ap-northeast-1 apne1-az1 | 252 | 96% | 8.7 | 9 (11-29 23:12Z) |
| ap-northeast-1 apne1-az2 | 238 | 89% | 8.3 | 9 (11-29 21:12Z) |
| ap-northeast-1 apne1-az4 | 327 | 99% | 8.9 | 9 (11-29 23:12Z) |
| ap-northeast-2 apne2-az1 | 488 | 100% | 9.0 | 9 (11-29 21:12Z) |
| ap-northeast-2 apne2-az2 | 136 | 88% | 8.2 | 9 (11-29 23:12Z) |
| ap-northeast-2 apne2-az3 | 516 | 100% | 9.0 | 9 (11-30 00:38Z) |
| ap-northeast-2 apne2-az4 | 398 | 88% | 8.3 | 9 (11-29 23:12Z) |
| ap-south-1 aps1-az1 | 196 | 89% | 8.3 | 9 (11-29 20:14Z) |
| ap-south-1 aps1-az2 | 198 | 81% | 7.8 | 9 (11-29 22:13Z) |
| ap-south-1 aps1-az3 | 224 | 91% | 8.4 | 9 (11-30 00:38Z) |
| ap-southeast-2 apse2-az1 | 108 | 91% | 8.4 | 9 (11-30 00:38Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 116 | 88% | 8.2 | 9 (11-29 19:11Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 150 | 99% | 9.0 | 9 (11-30 00:38Z) |
| us-east-1 use1-az4 | 180 | 91% | 8.4 | 9 (11-29 21:12Z) |
| us-east-1 use1-az5 | 127 | 98% | 8.9 | 9 (11-30 00:38Z) |
| us-east-1 use1-az6 | 167 | 94% | 8.6 | 9 (11-29 23:12Z) |
| us-east-2 use2-az1 | 225 | 99% | 8.9 | 9 (11-30 00:38Z) |
| us-east-2 use2-az2 | 239 | 99% | 8.9 | 9 (11-30 00:38Z) |
| us-east-2 use2-az3 | 271 | 97% | 8.8 | 9 (11-29 23:12Z) |
| us-west-2 usw2-az1 | 136 | 99% | 8.9 | 9 (11-30 00:38Z) |
| us-west-2 usw2-az2 | 125 | 93% | 8.5 | 9 (11-29 23:12Z) |
| us-west-2 usw2-az3 | 181 | 90% | 8.3 | 9 (11-29 21:12Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.717600 | 2026-11-30T00:38:52Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-30T00:38:52Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.730700 | 2026-11-30T00:38:52Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-30T00:38:52Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.632600 | 2026-11-30T00:38:52Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-30T00:38:52Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.638200 | 2026-11-30T00:38:52Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-30T00:38:52Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.628300 | 2026-11-30T00:38:52Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-30T00:38:52Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.684000 | 2026-11-30T00:38:52Z |
| ap-south-1 | ap-south-1a | Windows | 0.373500 | 2026-11-30T00:38:52Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.682600 | 2026-11-30T00:38:52Z |
| ap-south-1 | ap-south-1b | Windows | 0.387300 | 2026-11-30T00:38:52Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.703900 | 2026-11-30T00:38:52Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.491200 | 2026-11-30T00:38:52Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.589500 | 2026-11-30T00:38:52Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.509800 | 2026-11-30T00:38:52Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.777200 | 2026-11-30T00:38:52Z |
| us-east-1 | us-east-1a | Windows | 0.288900 | 2026-11-30T00:38:52Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.933400 | 2026-11-30T00:38:52Z |
| us-east-1 | us-east-1b | Windows | 0.363100 | 2026-11-30T00:38:52Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.903600 | 2026-11-30T00:38:52Z |
| us-east-1 | us-east-1c | Windows | 0.291700 | 2026-11-30T00:38:52Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.895800 | 2026-11-30T00:38:52Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-30T00:38:52Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.898800 | 2026-11-30T00:38:52Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-30T00:38:52Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.548600 | 2026-11-30T00:38:52Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-30T00:38:52Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.558400 | 2026-11-30T00:38:52Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-30T00:38:52Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.551100 | 2026-11-30T00:38:52Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-30T00:38:52Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.630100 | 2026-11-30T00:38:52Z |
| us-west-2 | us-west-2a | Windows | 0.290000 | 2026-11-30T00:38:52Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.866500 | 2026-11-30T00:38:52Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-30T00:38:52Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.541400 | 2026-11-30T00:38:52Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-30T00:38:52Z |
