# Spot placement score log

Generated 2026-12-02 15:34 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 656 | 49% | 5.2 | 1 (12-02 15:34Z) |
| ap-northeast-1 | 656 | 21% | 3.1 | 3 (12-02 15:34Z) |
| ap-northeast-2 | 656 | 69% | 6.9 | 1 (12-02 15:34Z) |
| ap-south-1 | 656 | 6% | 1.9 | 1 (12-02 15:34Z) |
| ap-southeast-2 | 656 | 5% | 1.3 | 1 (12-02 15:34Z) |
| ap-southeast-3 | 656 | 27% | 3.3 | 8 (12-02 15:34Z) |
| us-east-1 | 656 | 13% | 2.9 | 2 (12-02 15:34Z) |
| us-east-2 | 656 | 29% | 3.6 | 2 (12-02 15:34Z) |
| us-west-2 | 656 | 14% | 2.5 | 2 (12-02 15:34Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999211111199999999999999112921
ap-northeast-1   999119951999999999931111111111111199339991221143
ap-northeast-2   999999999999999999999211111199169119999999919991
ap-south-1       999111111113999998999911111111111111112211111111
ap-southeast-2   999899999996189886111111111111111111146513111111
ap-southeast-3   488368998998987898883111111111188999986899996118
us-east-1        332253399969843822323554443323333424323331111112
us-east-2        189139982111129999999999999999149223222322221122
us-west-2        999999999999211969912499911111114422111212331212
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 3 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 194 | 5% | 1.5 | 1 (12-02 15:34Z) |
| ap-east-1 ape1-az2 | 460 | 69% | 6.8 | 9 (12-01 01:28Z) |
| ap-northeast-1 apne1-az1 | 177 | 12% | 2.1 | 1 (12-01 01:28Z) |
| ap-northeast-1 apne1-az4 | 317 | 36% | 4.2 | 1 (12-02 15:34Z) |
| ap-northeast-2 apne2-az1 | 516 | 65% | 6.7 | 9 (12-01 19:04Z) |
| ap-northeast-2 apne2-az3 | 582 | 68% | 6.9 | 9 (12-01 19:04Z) |
| ap-northeast-2 apne2-az4 | 614 | 71% | 7.2 | 9 (12-01 19:04Z) |
| ap-south-1 aps1-az1 | 215 | 10% | 1.9 | 1 (12-02 15:34Z) |
| ap-south-1 aps1-az3 | 189 | 14% | 2.7 | 1 (12-01 19:04Z) |
| ap-southeast-2 apse2-az1 | 165 | 15% | 2.2 | 1 (12-01 01:28Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 116 | 0% | 1.0 | 1 (12-01 19:04Z) |
| ap-southeast-3 apse3-az3 | 394 | 42% | 4.5 | 8 (12-02 15:34Z) |
| us-east-1 use1-az1 | 139 | 0% | 1.0 | 1 (12-02 15:34Z) |
| us-east-1 use1-az2 | 164 | 2% | 1.3 | 1 (12-02 15:34Z) |
| us-east-1 use1-az4 | 244 | 16% | 2.6 | 1 (12-02 15:34Z) |
| us-east-1 use1-az5 | 201 | 23% | 2.9 | 1 (12-01 19:04Z) |
| us-east-1 use1-az6 | 178 | 17% | 2.5 | 1 (12-02 15:34Z) |
| us-east-2 use2-az1 | 279 | 42% | 4.5 | 1 (12-02 15:34Z) |
| us-east-2 use2-az2 | 322 | 51% | 5.3 | 1 (11-30 22:15Z) |
| us-east-2 use2-az3 | 343 | 48% | 5.2 | 1 (12-01 19:04Z) |
| us-west-2 usw2-az1 | 227 | 33% | 3.9 | 1 (12-01 19:04Z) |
| us-west-2 usw2-az2 | 160 | 16% | 2.4 | 1 (12-01 01:28Z) |
| us-west-2 usw2-az3 | 273 | 23% | 3.1 | 1 (12-02 15:34Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 656 | 77% | 7.6 | 9 (12-02 15:34Z) |
| ap-northeast-1 | 656 | 74% | 7.2 | 9 (12-02 15:34Z) |
| ap-northeast-2 | 656 | 100% | 9.0 | 9 (12-02 15:34Z) |
| ap-south-1 | 656 | 56% | 5.8 | 1 (12-02 15:34Z) |
| ap-southeast-2 | 656 | 36% | 4.2 | 9 (12-02 15:34Z) |
| ap-southeast-3 | 656 | 27% | 3.3 | 8 (12-02 15:34Z) |
| us-east-1 | 656 | 77% | 6.9 | 8 (12-02 15:34Z) |
| us-east-2 | 656 | 70% | 6.8 | 8 (12-02 15:34Z) |
| us-west-2 | 656 | 57% | 6.0 | 5 (12-02 15:34Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999111122222599999999999993299
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999229991139999999999999111111111111119911111111
ap-southeast-2   999999999999999999999911111119999999999999991199
ap-southeast-3   488368998998987898883111111111188999986899996118
us-east-1        999999999999999999999999999999999999999998899968
us-east-2        799999999999999999999999999999999999999998888788
us-west-2        999999999999999999999999999939498898494655665545
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 4 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 437 | 88% | 8.3 | 9 (12-02 15:34Z) |
| ap-east-1 ape1-az2 | 382 | 89% | 8.4 | 9 (12-02 15:34Z) |
| ap-east-1 ape1-az3 | 418 | 89% | 8.4 | 9 (12-02 15:34Z) |
| ap-northeast-1 apne1-az1 | 262 | 96% | 8.7 | 9 (12-02 15:34Z) |
| ap-northeast-1 apne1-az2 | 253 | 89% | 8.3 | 9 (12-02 15:34Z) |
| ap-northeast-1 apne1-az4 | 337 | 99% | 8.9 | 9 (12-02 15:34Z) |
| ap-northeast-2 apne2-az1 | 507 | 100% | 9.0 | 9 (12-02 15:34Z) |
| ap-northeast-2 apne2-az2 | 142 | 89% | 8.3 | 9 (11-30 22:15Z) |
| ap-northeast-2 apne2-az3 | 528 | 100% | 9.0 | 9 (12-02 15:34Z) |
| ap-northeast-2 apne2-az4 | 411 | 89% | 8.3 | 9 (12-01 19:04Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 124 | 92% | 8.5 | 9 (12-02 15:34Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 119 | 88% | 8.3 | 9 (12-02 15:34Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 81 | 44% | 5.5 | 6 (12-01 00:50Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 160 | 99% | 8.9 | 3 (12-01 01:28Z) |
| us-east-1 use1-az4 | 187 | 91% | 8.4 | 9 (11-30 11:15Z) |
| us-east-1 use1-az5 | 136 | 99% | 8.9 | 9 (12-01 01:28Z) |
| us-east-1 use1-az6 | 177 | 94% | 8.6 | 9 (12-01 01:28Z) |
| us-east-2 use2-az1 | 238 | 99% | 8.9 | 3 (12-01 01:28Z) |
| us-east-2 use2-az2 | 253 | 99% | 8.9 | 9 (11-30 19:13Z) |
| us-east-2 use2-az3 | 280 | 97% | 8.8 | 9 (11-30 20:15Z) |
| us-west-2 usw2-az1 | 145 | 99% | 8.9 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 189 | 90% | 8.3 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.712300 | 2026-12-02T15:34:09Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-02T15:34:09Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.717500 | 2026-12-02T15:34:09Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-02T15:34:09Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.627200 | 2026-12-02T15:34:09Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-02T15:34:09Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.625100 | 2026-12-02T15:34:09Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-02T15:34:09Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.621700 | 2026-12-02T15:34:09Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-02T15:34:09Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.618200 | 2026-12-02T15:34:09Z |
| ap-south-1 | ap-south-1a | Windows | 0.357000 | 2026-12-02T15:34:09Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.664500 | 2026-12-02T15:34:09Z |
| ap-south-1 | ap-south-1b | Windows | 0.373300 | 2026-12-02T15:34:09Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.675400 | 2026-12-02T15:34:09Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.474300 | 2026-12-02T15:34:09Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.609300 | 2026-12-02T15:34:09Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.492200 | 2026-12-02T15:34:09Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.810900 | 2026-12-02T15:34:09Z |
| us-east-1 | us-east-1a | Windows | 0.297200 | 2026-12-02T15:34:09Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.959000 | 2026-12-02T15:34:09Z |
| us-east-1 | us-east-1b | Windows | 0.382400 | 2026-12-02T15:34:09Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.930200 | 2026-12-02T15:34:09Z |
| us-east-1 | us-east-1c | Windows | 0.303600 | 2026-12-02T15:34:09Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.938100 | 2026-12-02T15:34:09Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-12-02T15:34:09Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.944700 | 2026-12-02T15:34:09Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-12-02T15:34:09Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.539200 | 2026-12-02T15:34:09Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-02T15:34:09Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.539800 | 2026-12-02T15:34:09Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-12-02T15:34:09Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.524200 | 2026-12-02T15:34:09Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-02T15:34:09Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.565900 | 2026-12-02T15:34:09Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-02T15:34:09Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.790700 | 2026-12-02T15:34:09Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-12-02T15:34:09Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.499700 | 2026-12-02T15:34:09Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-02T15:34:09Z |
