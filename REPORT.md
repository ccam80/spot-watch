# Spot placement score log

Generated 2026-11-30 18:19 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 647 | 49% | 5.2 | 9 (11-30 18:19Z) |
| ap-northeast-1 | 647 | 21% | 3.1 | 9 (11-30 18:19Z) |
| ap-northeast-2 | 647 | 68% | 6.9 | 9 (11-30 18:19Z) |
| ap-south-1 | 647 | 6% | 1.9 | 2 (11-30 18:19Z) |
| ap-southeast-2 | 647 | 5% | 1.3 | 6 (11-30 18:19Z) |
| ap-southeast-3 | 647 | 26% | 3.2 | 6 (11-30 18:19Z) |
| us-east-1 | 647 | 13% | 2.9 | 3 (11-30 18:19Z) |
| us-east-2 | 647 | 30% | 3.6 | 2 (11-30 18:19Z) |
| us-west-2 | 647 | 14% | 2.5 | 1 (11-30 18:19Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999211111199999999999
ap-northeast-1   999999999999119951999999999931111111111111199339
ap-northeast-2   999999999999999999999999999999211111199169119999
ap-south-1       998999999999111111113999998999911111111111111112
ap-southeast-2   475861645999899999996189886111111111111111111146
ap-southeast-3   688899984488368998998987898883111111111188999986
us-east-1        443223332332253399969843822323554443323333424323
us-east-2        222222232189139982111129999999999999999149223222
us-west-2        139919999999999999999211969912499911111114422111
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 3 | 4 | 4 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 3 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 191 | 5% | 1.5 | 1 (11-30 16:16Z) |
| ap-east-1 ape1-az2 | 454 | 69% | 6.8 | 9 (11-30 18:19Z) |
| ap-northeast-1 apne1-az1 | 173 | 13% | 2.2 | 1 (11-30 15:15Z) |
| ap-northeast-1 apne1-az4 | 312 | 36% | 4.2 | 9 (11-30 18:19Z) |
| ap-northeast-2 apne2-az1 | 509 | 65% | 6.7 | 9 (11-30 18:19Z) |
| ap-northeast-2 apne2-az3 | 575 | 68% | 6.9 | 9 (11-30 18:19Z) |
| ap-northeast-2 apne2-az4 | 606 | 71% | 7.2 | 9 (11-30 18:19Z) |
| ap-south-1 aps1-az1 | 212 | 10% | 1.9 | 1 (11-30 17:13Z) |
| ap-south-1 aps1-az3 | 187 | 14% | 2.7 | 1 (11-30 05:17Z) |
| ap-southeast-2 apse2-az1 | 162 | 15% | 2.2 | 6 (11-30 18:19Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 114 | 0% | 1.0 | 1 (11-30 10:16Z) |
| ap-southeast-3 apse3-az3 | 386 | 41% | 4.5 | 6 (11-30 18:19Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 162 | 2% | 1.3 | 1 (11-30 11:15Z) |
| us-east-1 use1-az4 | 241 | 16% | 2.6 | 1 (11-30 18:19Z) |
| us-east-1 use1-az5 | 199 | 23% | 2.9 | 1 (11-30 10:16Z) |
| us-east-1 use1-az6 | 175 | 18% | 2.6 | 1 (11-30 18:19Z) |
| us-east-2 use2-az1 | 273 | 43% | 4.6 | 1 (11-30 18:19Z) |
| us-east-2 use2-az2 | 321 | 51% | 5.3 | 1 (11-30 14:16Z) |
| us-east-2 use2-az3 | 340 | 49% | 5.2 | 2 (11-30 12:21Z) |
| us-west-2 usw2-az1 | 225 | 33% | 3.9 | 3 (11-30 13:17Z) |
| us-west-2 usw2-az2 | 157 | 17% | 2.5 | 1 (11-30 15:15Z) |
| us-west-2 usw2-az3 | 269 | 23% | 3.1 | 1 (11-30 17:13Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 647 | 76% | 7.6 | 9 (11-30 18:19Z) |
| ap-northeast-1 | 647 | 74% | 7.1 | 9 (11-30 18:19Z) |
| ap-northeast-2 | 647 | 100% | 9.0 | 9 (11-30 18:19Z) |
| ap-south-1 | 647 | 57% | 5.8 | 9 (11-30 18:19Z) |
| ap-southeast-2 | 647 | 35% | 4.2 | 9 (11-30 18:19Z) |
| ap-southeast-3 | 647 | 26% | 3.2 | 6 (11-30 18:19Z) |
| us-east-1 | 647 | 77% | 6.9 | 9 (11-30 18:19Z) |
| us-east-2 | 647 | 70% | 6.8 | 9 (11-30 18:19Z) |
| us-west-2 | 647 | 57% | 6.0 | 4 (11-30 18:19Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999111122222599999999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999999999999229991139999999999999111111111111119
ap-southeast-2   999999999999999999999999999999911111119999999999
ap-southeast-3   688899984488368998998987898883111111111188999986
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        955599985799999999999999999999999999999999999999
us-west-2        999999999999999999999999999999999999939498898494
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 4 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 428 | 87% | 8.2 | 9 (11-30 18:19Z) |
| ap-east-1 ape1-az2 | 376 | 89% | 8.3 | 9 (11-30 18:19Z) |
| ap-east-1 ape1-az3 | 409 | 89% | 8.4 | 9 (11-30 18:19Z) |
| ap-northeast-1 apne1-az1 | 255 | 96% | 8.7 | 9 (11-30 18:19Z) |
| ap-northeast-1 apne1-az2 | 246 | 89% | 8.3 | 9 (11-30 18:19Z) |
| ap-northeast-1 apne1-az4 | 331 | 99% | 8.9 | 9 (11-30 18:19Z) |
| ap-northeast-2 apne2-az1 | 500 | 100% | 9.0 | 9 (11-30 18:19Z) |
| ap-northeast-2 apne2-az2 | 139 | 88% | 8.3 | 9 (11-30 18:19Z) |
| ap-northeast-2 apne2-az3 | 522 | 100% | 9.0 | 9 (11-30 18:19Z) |
| ap-northeast-2 apne2-az4 | 405 | 88% | 8.3 | 9 (11-30 13:17Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 226 | 91% | 8.4 | 9 (11-30 03:19Z) |
| ap-southeast-2 apse2-az1 | 117 | 91% | 8.5 | 9 (11-30 18:19Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 118 | 88% | 8.3 | 9 (11-30 16:16Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 76 | 41% | 5.3 | 9 (11-30 16:16Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 158 | 99% | 9.0 | 9 (11-30 14:16Z) |
| us-east-1 use1-az4 | 187 | 91% | 8.4 | 9 (11-30 11:15Z) |
| us-east-1 use1-az5 | 134 | 99% | 8.9 | 9 (11-30 12:21Z) |
| us-east-1 use1-az6 | 175 | 94% | 8.6 | 9 (11-30 14:16Z) |
| us-east-2 use2-az1 | 236 | 99% | 8.9 | 9 (11-30 15:15Z) |
| us-east-2 use2-az2 | 252 | 99% | 8.9 | 9 (11-30 17:13Z) |
| us-east-2 use2-az3 | 279 | 97% | 8.8 | 9 (11-30 16:16Z) |
| us-west-2 usw2-az1 | 145 | 99% | 8.9 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 189 | 90% | 8.3 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.718000 | 2026-11-30T18:19:10Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-30T18:19:10Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.723400 | 2026-11-30T18:19:10Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-30T18:19:10Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.632400 | 2026-11-30T18:19:10Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-30T18:19:10Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.629900 | 2026-11-30T18:19:10Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-30T18:19:10Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.621200 | 2026-11-30T18:19:10Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-30T18:19:10Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.651300 | 2026-11-30T18:19:10Z |
| ap-south-1 | ap-south-1a | Windows | 0.370200 | 2026-11-30T18:19:10Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.666800 | 2026-11-30T18:19:10Z |
| ap-south-1 | ap-south-1b | Windows | 0.383000 | 2026-11-30T18:19:10Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.701300 | 2026-11-30T18:19:10Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.490000 | 2026-11-30T18:19:10Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.599600 | 2026-11-30T18:19:10Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.504600 | 2026-11-30T18:19:10Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.770200 | 2026-11-30T18:19:10Z |
| us-east-1 | us-east-1a | Windows | 0.292300 | 2026-11-30T18:19:10Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.939100 | 2026-11-30T18:19:10Z |
| us-east-1 | us-east-1b | Windows | 0.368400 | 2026-11-30T18:19:10Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.904900 | 2026-11-30T18:19:10Z |
| us-east-1 | us-east-1c | Windows | 0.295500 | 2026-11-30T18:19:10Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.900800 | 2026-11-30T18:19:10Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-30T18:19:10Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.902400 | 2026-11-30T18:19:10Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-30T18:19:10Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.549800 | 2026-11-30T18:19:10Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-30T18:19:10Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.562400 | 2026-11-30T18:19:10Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-30T18:19:10Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.552000 | 2026-11-30T18:19:10Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-30T18:19:10Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.605000 | 2026-11-30T18:19:10Z |
| us-west-2 | us-west-2a | Windows | 0.287400 | 2026-11-30T18:19:10Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.850300 | 2026-11-30T18:19:10Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-30T18:19:10Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.528000 | 2026-11-30T18:19:10Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-30T18:19:10Z |
