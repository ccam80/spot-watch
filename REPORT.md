# Spot placement score log

Generated 2027-01-01 18:14 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 847 | 55% | 5.6 | 9 (01-01 18:14Z) |
| ap-northeast-1 | 847 | 17% | 2.8 | 2 (01-01 18:14Z) |
| ap-northeast-2 | 847 | 74% | 7.2 | 9 (01-01 18:14Z) |
| ap-south-1 | 847 | 5% | 1.7 | 1 (01-01 18:14Z) |
| ap-southeast-2 | 847 | 4% | 1.3 | 1 (01-01 18:14Z) |
| ap-southeast-3 | 847 | 32% | 3.6 | 7 (01-01 18:14Z) |
| us-east-1 | 847 | 18% | 3.2 | 9 (01-01 18:14Z) |
| us-east-2 | 847 | 42% | 4.5 | 9 (01-01 18:14Z) |
| us-west-2 | 847 | 26% | 3.4 | 9 (01-01 18:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222222222222222222222222
ap-northeast-2   999999999999879999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111111111111111111411111111111111111111111421111
ap-southeast-3   577993111111113141125625646897446743112262446757
us-east-1        159912399999911119999111119112211199923333933999
us-east-2        999999999999999999999999999999999999999992999999
us-west-2        443349919999999999999999999992299999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 5 | 6 | 6 | 5 | 5 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 7 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 3 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 7 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 4 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 4 | 4 | 3 | 2 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 5 | 5 | 4 | 6 | 6 | 7 | 5 | 6 | 7 | 5 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 4 | 4 | 4 |
| us-west-2 | 4 | 3 | 4 | 5 | 4 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 3 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 620 | 75% | 7.2 | 9 (01-01 18:14Z) |
| ap-northeast-1 apne1-az1 | 212 | 10% | 1.9 | 1 (01-01 08:17Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 608 | 67% | 6.8 | 9 (01-01 18:14Z) |
| ap-northeast-2 apne2-az3 | 650 | 68% | 6.7 | 9 (01-01 16:14Z) |
| ap-northeast-2 apne2-az4 | 795 | 77% | 7.4 | 9 (01-01 18:14Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 201 | 13% | 2.6 | 1 (01-01 00:35Z) |
| ap-southeast-2 apse2-az1 | 196 | 15% | 2.2 | 1 (01-01 00:35Z) |
| ap-southeast-2 apse2-az2 | 116 | 0% | 1.0 | 1 (01-01 00:35Z) |
| ap-southeast-3 apse3-az1 | 134 | 0% | 1.0 | 1 (12-31 17:12Z) |
| ap-southeast-3 apse3-az3 | 519 | 48% | 4.8 | 6 (01-01 15:13Z) |
| us-east-1 use1-az1 | 162 | 1% | 1.1 | 9 (01-01 17:12Z) |
| us-east-1 use1-az2 | 203 | 6% | 1.6 | 9 (01-01 18:14Z) |
| us-east-1 use1-az4 | 302 | 24% | 3.1 | 9 (01-01 18:14Z) |
| us-east-1 use1-az5 | 279 | 36% | 4.0 | 9 (01-01 17:12Z) |
| us-east-1 use1-az6 | 242 | 25% | 3.1 | 9 (01-01 18:14Z) |
| us-east-2 use2-az1 | 402 | 55% | 5.5 | 1 (01-01 12:18Z) |
| us-east-2 use2-az2 | 482 | 65% | 6.3 | 9 (01-01 18:14Z) |
| us-east-2 use2-az3 | 517 | 62% | 6.1 | 9 (01-01 18:14Z) |
| us-west-2 usw2-az1 | 367 | 49% | 5.1 | 9 (01-01 18:14Z) |
| us-west-2 usw2-az2 | 256 | 36% | 4.0 | 8 (01-01 16:14Z) |
| us-west-2 usw2-az3 | 398 | 40% | 4.4 | 9 (01-01 18:14Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 847 | 82% | 7.9 | 9 (01-01 18:14Z) |
| ap-northeast-1 | 847 | 78% | 7.4 | 9 (01-01 18:14Z) |
| ap-northeast-2 | 847 | 100% | 9.0 | 9 (01-01 18:14Z) |
| ap-south-1 | 847 | 44% | 4.8 | 9 (01-01 18:14Z) |
| ap-southeast-2 | 847 | 43% | 4.8 | 4 (01-01 18:14Z) |
| ap-southeast-3 | 847 | 32% | 3.6 | 7 (01-01 18:14Z) |
| us-east-1 | 847 | 82% | 7.3 | 9 (01-01 18:14Z) |
| us-east-2 | 847 | 77% | 7.3 | 9 (01-01 18:14Z) |
| us-west-2 | 847 | 67% | 6.6 | 9 (01-01 18:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111119
ap-southeast-2   989999129999999969999999999999999999699999999994
ap-southeast-3   577993111111113141125625646897446743112262446757
us-east-1        799999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        975599979999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 9 | 8 | 8 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 6 | 7 | 6 | 5 | 5 | 5 | 4 | 3 | 3 | 2 | 3 | 3 | 2 | 4 | 3 | 4 | 4 | 4 | 6 | 6 | 6 | 6 | 6 | 7 |
| ap-southeast-2 | 4 | 4 | 4 | 4 | 3 | 3 | 4 | 3 | 4 | 4 | 6 | 6 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 4 |
| ap-southeast-3 | 4 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 7 | 7 | 8 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 7 | 7 | 7 | 6 | 7 | 6 | 6 | 6 | 6 |
| us-west-2 | 6 | 6 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 8 | 6 | 7 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 557 | 90% | 8.4 | 9 (01-01 18:14Z) |
| ap-east-1 ape1-az2 | 485 | 92% | 8.5 | 9 (01-01 17:12Z) |
| ap-east-1 ape1-az3 | 542 | 92% | 8.5 | 9 (01-01 15:13Z) |
| ap-northeast-1 apne1-az1 | 341 | 97% | 8.8 | 9 (01-01 18:14Z) |
| ap-northeast-1 apne1-az2 | 361 | 93% | 8.5 | 9 (01-01 15:13Z) |
| ap-northeast-1 apne1-az4 | 427 | 99% | 8.9 | 9 (01-01 18:14Z) |
| ap-northeast-2 apne2-az1 | 567 | 100% | 9.0 | 9 (01-01 11:12Z) |
| ap-northeast-2 apne2-az2 | 168 | 90% | 8.4 | 9 (01-01 18:14Z) |
| ap-northeast-2 apne2-az3 | 591 | 100% | 9.0 | 9 (01-01 14:14Z) |
| ap-northeast-2 apne2-az4 | 513 | 91% | 8.4 | 9 (01-01 18:14Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 173 | 94% | 8.6 | 9 (01-01 10:13Z) |
| ap-southeast-2 apse2-az2 | 9 | 89% | 8.3 | 9 (01-01 02:18Z) |
| ap-southeast-2 apse2-az3 | 176 | 92% | 8.5 | 9 (01-01 17:12Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 100 | 55% | 6.1 | 9 (12-30 23:12Z) |
| us-east-1 use1-az1 | 74 | 77% | 7.3 | 9 (01-01 18:14Z) |
| us-east-1 use1-az2 | 227 | 99% | 8.9 | 9 (01-01 15:13Z) |
| us-east-1 use1-az4 | 250 | 92% | 8.5 | 9 (01-01 18:14Z) |
| us-east-1 use1-az5 | 214 | 99% | 8.9 | 9 (01-01 17:12Z) |
| us-east-1 use1-az6 | 260 | 95% | 8.7 | 9 (01-01 15:13Z) |
| us-east-2 use2-az1 | 348 | 99% | 8.9 | 9 (01-01 18:14Z) |
| us-east-2 use2-az2 | 342 | 99% | 8.9 | 9 (01-01 17:12Z) |
| us-east-2 use2-az3 | 393 | 97% | 8.8 | 9 (01-01 18:14Z) |
| us-west-2 usw2-az1 | 225 | 99% | 8.9 | 9 (01-01 17:12Z) |
| us-west-2 usw2-az2 | 210 | 95% | 8.6 | 9 (01-01 18:14Z) |
| us-west-2 usw2-az3 | 281 | 94% | 8.6 | 9 (01-01 17:12Z) |
| us-west-2 usw2-az4 | 7 | 100% | 9.0 | 9 (01-01 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.712500 | 2027-01-01T18:14:47Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.693200 | 2027-01-01T18:14:47Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.679100 | 2027-01-01T18:14:47Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.661600 | 2027-01-01T18:14:47Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.707500 | 2027-01-01T18:14:47Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.614100 | 2027-01-01T18:14:47Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.720500 | 2027-01-01T18:14:47Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.597500 | 2027-01-01T18:14:47Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.589800 | 2027-01-01T18:14:47Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.591700 | 2027-01-01T18:14:47Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.663500 | 2027-01-01T18:14:47Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2027-01-01T18:14:47Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.663200 | 2027-01-01T18:14:47Z |
| ap-south-1 | ap-south-1b | Windows | 0.333900 | 2027-01-01T18:14:47Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2027-01-01T18:14:47Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.508500 | 2027-01-01T18:14:47Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590400 | 2027-01-01T18:14:47Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.358100 | 2027-01-01T18:14:47Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.499200 | 2027-01-01T18:14:47Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2027-01-01T18:14:47Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.747200 | 2027-01-01T18:14:47Z |
| us-east-1 | us-east-1b | Windows | 0.311500 | 2027-01-01T18:14:47Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.584000 | 2027-01-01T18:14:47Z |
| us-east-1 | us-east-1c | Windows | 0.287100 | 2027-01-01T18:14:47Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.527400 | 2027-01-01T18:14:47Z |
| us-east-1 | us-east-1d | Windows | 0.285000 | 2027-01-01T18:14:47Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.634000 | 2027-01-01T18:14:47Z |
| us-east-1 | us-east-1f | Windows | 0.285500 | 2027-01-01T18:14:47Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.570000 | 2027-01-01T18:14:47Z |
| us-east-2 | us-east-2a | Windows | 0.523100 | 2027-01-01T18:14:47Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.537400 | 2027-01-01T18:14:47Z |
| us-east-2 | us-east-2b | Windows | 0.535100 | 2027-01-01T18:14:47Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.489700 | 2027-01-01T18:14:47Z |
| us-east-2 | us-east-2c | Windows | 0.521400 | 2027-01-01T18:14:47Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.500100 | 2027-01-01T18:14:47Z |
| us-west-2 | us-west-2a | Windows | 0.303200 | 2027-01-01T18:14:47Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.572000 | 2027-01-01T18:14:47Z |
| us-west-2 | us-west-2b | Windows | 0.308600 | 2027-01-01T18:14:47Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.490900 | 2027-01-01T18:14:47Z |
| us-west-2 | us-west-2c | Windows | 0.312800 | 2027-01-01T18:14:47Z |
