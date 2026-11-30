# Spot placement score log

Generated 2026-11-30 21:14 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 650 | 49% | 5.2 | 9 (11-30 21:14Z) |
| ap-northeast-1 | 650 | 22% | 3.1 | 1 (11-30 21:14Z) |
| ap-northeast-2 | 650 | 69% | 6.9 | 9 (11-30 21:14Z) |
| ap-south-1 | 650 | 6% | 1.9 | 1 (11-30 21:14Z) |
| ap-southeast-2 | 650 | 5% | 1.3 | 3 (11-30 21:14Z) |
| ap-southeast-3 | 650 | 26% | 3.2 | 9 (11-30 21:14Z) |
| us-east-1 | 650 | 13% | 2.9 | 1 (11-30 21:14Z) |
| us-east-2 | 650 | 30% | 3.6 | 2 (11-30 21:14Z) |
| us-west-2 | 650 | 14% | 2.5 | 2 (11-30 21:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999211111199999999999999
ap-northeast-1   999999999119951999999999931111111111111199339991
ap-northeast-2   999999999999999999999999999211111199169119999999
ap-south-1       999999999111111113999998999911111111111111112211
ap-southeast-2   861645999899999996189886111111111111111111146513
ap-southeast-3   899984488368998998987898883111111111188999986899
us-east-1        223332332253399969843822323554443323333424323331
us-east-2        222232189139982111129999999999999999149223222322
us-west-2        919999999999999999211969912499911111114422111212
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 3 | 4 | 5 | 5 | 4 | 3 |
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
| ap-east-1 ape1-az1 | 192 | 5% | 1.5 | 1 (11-30 21:14Z) |
| ap-east-1 ape1-az2 | 457 | 69% | 6.8 | 9 (11-30 21:14Z) |
| ap-northeast-1 apne1-az1 | 173 | 13% | 2.2 | 1 (11-30 15:15Z) |
| ap-northeast-1 apne1-az4 | 315 | 36% | 4.2 | 1 (11-30 21:14Z) |
| ap-northeast-2 apne2-az1 | 512 | 65% | 6.7 | 9 (11-30 21:14Z) |
| ap-northeast-2 apne2-az3 | 578 | 69% | 6.9 | 9 (11-30 21:14Z) |
| ap-northeast-2 apne2-az4 | 609 | 71% | 7.2 | 9 (11-30 21:14Z) |
| ap-south-1 aps1-az1 | 213 | 10% | 1.9 | 1 (11-30 20:15Z) |
| ap-south-1 aps1-az3 | 187 | 14% | 2.7 | 1 (11-30 05:17Z) |
| ap-southeast-2 apse2-az1 | 164 | 15% | 2.2 | 3 (11-30 21:14Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 114 | 0% | 1.0 | 1 (11-30 10:16Z) |
| ap-southeast-3 apse3-az3 | 389 | 41% | 4.5 | 9 (11-30 21:14Z) |
| us-east-1 use1-az1 | 137 | 0% | 1.0 | 1 (11-30 19:13Z) |
| us-east-1 use1-az2 | 162 | 2% | 1.3 | 1 (11-30 11:15Z) |
| us-east-1 use1-az4 | 241 | 16% | 2.6 | 1 (11-30 18:19Z) |
| us-east-1 use1-az5 | 199 | 23% | 2.9 | 1 (11-30 10:16Z) |
| us-east-1 use1-az6 | 176 | 18% | 2.6 | 1 (11-30 20:15Z) |
| us-east-2 use2-az1 | 275 | 43% | 4.6 | 1 (11-30 20:15Z) |
| us-east-2 use2-az2 | 321 | 51% | 5.3 | 1 (11-30 14:16Z) |
| us-east-2 use2-az3 | 341 | 49% | 5.2 | 1 (11-30 21:14Z) |
| us-west-2 usw2-az1 | 226 | 33% | 3.9 | 1 (11-30 21:14Z) |
| us-west-2 usw2-az2 | 158 | 16% | 2.4 | 1 (11-30 19:13Z) |
| us-west-2 usw2-az3 | 270 | 23% | 3.1 | 1 (11-30 20:15Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 650 | 76% | 7.6 | 9 (11-30 21:14Z) |
| ap-northeast-1 | 650 | 74% | 7.2 | 9 (11-30 21:14Z) |
| ap-northeast-2 | 650 | 100% | 9.0 | 9 (11-30 21:14Z) |
| ap-south-1 | 650 | 57% | 5.8 | 1 (11-30 21:14Z) |
| ap-southeast-2 | 650 | 36% | 4.2 | 9 (11-30 21:14Z) |
| ap-southeast-3 | 650 | 26% | 3.2 | 9 (11-30 21:14Z) |
| us-east-1 | 650 | 77% | 6.9 | 8 (11-30 21:14Z) |
| us-east-2 | 650 | 70% | 6.8 | 8 (11-30 21:14Z) |
| us-west-2 | 650 | 57% | 6.0 | 5 (11-30 21:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999111122222599999999999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999999999229991139999999999999111111111111119911
ap-southeast-2   999999999999999999999999999911111119999999999999
ap-southeast-3   899984488368998998987898883111111111188999986899
us-east-1        999999999999999999999999999999999999999999999998
us-east-2        599985799999999999999999999999999999999999999998
us-west-2        999999999999999999999999999999999939498898494655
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
| ap-east-1 ape1-az1 | 431 | 87% | 8.2 | 9 (11-30 21:14Z) |
| ap-east-1 ape1-az2 | 376 | 89% | 8.3 | 9 (11-30 18:19Z) |
| ap-east-1 ape1-az3 | 412 | 89% | 8.4 | 9 (11-30 21:14Z) |
| ap-northeast-1 apne1-az1 | 258 | 96% | 8.7 | 9 (11-30 21:14Z) |
| ap-northeast-1 apne1-az2 | 249 | 89% | 8.3 | 9 (11-30 21:14Z) |
| ap-northeast-1 apne1-az4 | 334 | 99% | 8.9 | 9 (11-30 21:14Z) |
| ap-northeast-2 apne2-az1 | 502 | 100% | 9.0 | 9 (11-30 21:14Z) |
| ap-northeast-2 apne2-az2 | 141 | 89% | 8.3 | 9 (11-30 21:14Z) |
| ap-northeast-2 apne2-az3 | 523 | 100% | 9.0 | 9 (11-30 21:14Z) |
| ap-northeast-2 apne2-az4 | 406 | 88% | 8.3 | 9 (11-30 20:15Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 120 | 92% | 8.5 | 9 (11-30 21:14Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 118 | 88% | 8.3 | 9 (11-30 16:16Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 78 | 42% | 5.4 | 9 (11-30 21:14Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 158 | 99% | 9.0 | 9 (11-30 14:16Z) |
| us-east-1 use1-az4 | 187 | 91% | 8.4 | 9 (11-30 11:15Z) |
| us-east-1 use1-az5 | 134 | 99% | 8.9 | 9 (11-30 12:21Z) |
| us-east-1 use1-az6 | 175 | 94% | 8.6 | 9 (11-30 14:16Z) |
| us-east-2 use2-az1 | 237 | 99% | 8.9 | 9 (11-30 20:15Z) |
| us-east-2 use2-az2 | 253 | 99% | 8.9 | 9 (11-30 19:13Z) |
| us-east-2 use2-az3 | 280 | 97% | 8.8 | 9 (11-30 20:15Z) |
| us-west-2 usw2-az1 | 145 | 99% | 8.9 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 189 | 90% | 8.3 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714700 | 2026-11-30T21:14:15Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-30T21:14:15Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.723400 | 2026-11-30T21:14:15Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-30T21:14:15Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.632400 | 2026-11-30T21:14:15Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-30T21:14:15Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.628500 | 2026-11-30T21:14:15Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-30T21:14:15Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.619700 | 2026-11-30T21:14:15Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-30T21:14:15Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.651300 | 2026-11-30T21:14:15Z |
| ap-south-1 | ap-south-1a | Windows | 0.367600 | 2026-11-30T21:14:15Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.666800 | 2026-11-30T21:14:15Z |
| ap-south-1 | ap-south-1b | Windows | 0.383000 | 2026-11-30T21:14:15Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.698200 | 2026-11-30T21:14:15Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.490000 | 2026-11-30T21:14:15Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.599600 | 2026-11-30T21:14:15Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.504600 | 2026-11-30T21:14:15Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.772400 | 2026-11-30T21:14:15Z |
| us-east-1 | us-east-1a | Windows | 0.292300 | 2026-11-30T21:14:15Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.944900 | 2026-11-30T21:14:15Z |
| us-east-1 | us-east-1b | Windows | 0.368400 | 2026-11-30T21:14:15Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.904900 | 2026-11-30T21:14:15Z |
| us-east-1 | us-east-1c | Windows | 0.296000 | 2026-11-30T21:14:15Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.900800 | 2026-11-30T21:14:15Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-30T21:14:15Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.909500 | 2026-11-30T21:14:15Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-30T21:14:15Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.555400 | 2026-11-30T21:14:15Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-30T21:14:15Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.562400 | 2026-11-30T21:14:15Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-30T21:14:15Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.552000 | 2026-11-30T21:14:15Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-30T21:14:15Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.605000 | 2026-11-30T21:14:15Z |
| us-west-2 | us-west-2a | Windows | 0.287000 | 2026-11-30T21:14:15Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.850300 | 2026-11-30T21:14:15Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-30T21:14:15Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.524300 | 2026-11-30T21:14:15Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-30T21:14:15Z |
