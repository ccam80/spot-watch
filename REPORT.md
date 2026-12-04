# Spot placement score log

Generated 2026-12-04 09:36 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 658 | 49% | 5.2 | 9 (12-04 09:36Z) |
| ap-northeast-1 | 658 | 21% | 3.1 | 1 (12-04 09:36Z) |
| ap-northeast-2 | 658 | 69% | 6.9 | 9 (12-04 09:36Z) |
| ap-south-1 | 658 | 6% | 1.9 | 1 (12-04 09:36Z) |
| ap-southeast-2 | 658 | 5% | 1.3 | 1 (12-04 09:36Z) |
| ap-southeast-3 | 658 | 27% | 3.3 | 1 (12-04 09:36Z) |
| us-east-1 | 658 | 13% | 2.9 | 3 (12-04 09:36Z) |
| us-east-2 | 658 | 29% | 3.6 | 9 (12-04 09:36Z) |
| us-west-2 | 658 | 14% | 2.5 | 2 (12-04 09:36Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999921111119999999999999911292119
ap-northeast-1   911995199999999993111111111111119933999122114321
ap-northeast-2   999999999999999999921111119916911999999991999139
ap-south-1       911111111399999899991111111111111111221111111111
ap-southeast-2   989999999618988611111111111111111114651311111111
ap-southeast-3   836899899898789888311111111118899998689999611811
us-east-1        225339996984382232355444332333342432333111111223
us-east-2        913998211112999999999999999914922322232222112229
us-west-2        999999999921196991249991111111442211121233121212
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
| ap-east-1 ape1-az1 | 195 | 5% | 1.5 | 1 (12-03 18:02Z) |
| ap-east-1 ape1-az2 | 461 | 69% | 6.8 | 9 (12-04 09:36Z) |
| ap-northeast-1 apne1-az1 | 177 | 12% | 2.1 | 1 (12-01 01:28Z) |
| ap-northeast-1 apne1-az4 | 318 | 36% | 4.2 | 1 (12-03 18:02Z) |
| ap-northeast-2 apne2-az1 | 516 | 65% | 6.7 | 9 (12-01 19:04Z) |
| ap-northeast-2 apne2-az3 | 583 | 68% | 6.9 | 1 (12-04 09:36Z) |
| ap-northeast-2 apne2-az4 | 616 | 71% | 7.2 | 8 (12-04 09:36Z) |
| ap-south-1 aps1-az1 | 216 | 10% | 1.9 | 1 (12-03 18:02Z) |
| ap-south-1 aps1-az3 | 189 | 14% | 2.7 | 1 (12-01 19:04Z) |
| ap-southeast-2 apse2-az1 | 165 | 15% | 2.2 | 1 (12-01 01:28Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 116 | 0% | 1.0 | 1 (12-01 19:04Z) |
| ap-southeast-3 apse3-az3 | 395 | 42% | 4.5 | 1 (12-04 09:36Z) |
| us-east-1 use1-az1 | 140 | 0% | 1.0 | 1 (12-03 18:02Z) |
| us-east-1 use1-az2 | 166 | 2% | 1.3 | 1 (12-04 09:36Z) |
| us-east-1 use1-az4 | 246 | 16% | 2.6 | 1 (12-04 09:36Z) |
| us-east-1 use1-az5 | 201 | 23% | 2.9 | 1 (12-01 19:04Z) |
| us-east-1 use1-az6 | 179 | 17% | 2.5 | 1 (12-03 18:02Z) |
| us-east-2 use2-az1 | 281 | 42% | 4.5 | 9 (12-04 09:36Z) |
| us-east-2 use2-az2 | 323 | 51% | 5.3 | 9 (12-04 09:36Z) |
| us-east-2 use2-az3 | 344 | 49% | 5.2 | 9 (12-04 09:36Z) |
| us-west-2 usw2-az1 | 227 | 33% | 3.9 | 1 (12-01 19:04Z) |
| us-west-2 usw2-az2 | 160 | 16% | 2.4 | 1 (12-01 01:28Z) |
| us-west-2 usw2-az3 | 275 | 23% | 3.1 | 1 (12-04 09:36Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 658 | 77% | 7.6 | 9 (12-04 09:36Z) |
| ap-northeast-1 | 658 | 74% | 7.1 | 1 (12-04 09:36Z) |
| ap-northeast-2 | 658 | 100% | 9.0 | 9 (12-04 09:36Z) |
| ap-south-1 | 658 | 56% | 5.8 | 1 (12-04 09:36Z) |
| ap-southeast-2 | 658 | 36% | 4.3 | 1 (12-04 09:36Z) |
| ap-southeast-3 | 658 | 27% | 3.3 | 1 (12-04 09:36Z) |
| us-east-1 | 658 | 77% | 6.9 | 9 (12-04 09:36Z) |
| us-east-2 | 658 | 70% | 6.8 | 9 (12-04 09:36Z) |
| us-west-2 | 658 | 57% | 6.0 | 8 (12-04 09:36Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999911112222259999999999999329991
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       922999113999999999999911111111111111991111111111
ap-southeast-2   999999999999999999991111111999999999999999119991
ap-southeast-3   836899899898789888311111111118899998689999611811
us-east-1        999999999999999999999999999999999999999889996889
us-east-2        999999999999999999999999999999999999999888878889
us-west-2        999999999999999999999999993949889849465566554548
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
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
| ap-east-1 ape1-az1 | 439 | 88% | 8.3 | 9 (12-04 09:36Z) |
| ap-east-1 ape1-az2 | 384 | 89% | 8.4 | 9 (12-04 09:36Z) |
| ap-east-1 ape1-az3 | 420 | 90% | 8.4 | 9 (12-04 09:36Z) |
| ap-northeast-1 apne1-az1 | 263 | 96% | 8.7 | 9 (12-03 18:02Z) |
| ap-northeast-1 apne1-az2 | 254 | 89% | 8.3 | 9 (12-03 18:02Z) |
| ap-northeast-1 apne1-az4 | 338 | 99% | 8.9 | 9 (12-03 18:02Z) |
| ap-northeast-2 apne2-az1 | 508 | 100% | 9.0 | 9 (12-03 18:02Z) |
| ap-northeast-2 apne2-az2 | 143 | 89% | 8.3 | 9 (12-03 18:02Z) |
| ap-northeast-2 apne2-az3 | 528 | 100% | 9.0 | 9 (12-02 15:34Z) |
| ap-northeast-2 apne2-az4 | 413 | 89% | 8.3 | 9 (12-04 09:36Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 125 | 92% | 8.5 | 9 (12-03 18:02Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 119 | 88% | 8.3 | 9 (12-02 15:34Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 81 | 44% | 5.5 | 6 (12-01 00:50Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 160 | 99% | 8.9 | 3 (12-01 01:28Z) |
| us-east-1 use1-az4 | 188 | 91% | 8.4 | 9 (12-04 09:36Z) |
| us-east-1 use1-az5 | 137 | 99% | 8.9 | 9 (12-04 09:36Z) |
| us-east-1 use1-az6 | 178 | 94% | 8.6 | 9 (12-04 09:36Z) |
| us-east-2 use2-az1 | 239 | 99% | 8.9 | 9 (12-04 09:36Z) |
| us-east-2 use2-az2 | 254 | 99% | 8.9 | 9 (12-04 09:36Z) |
| us-east-2 use2-az3 | 281 | 97% | 8.8 | 9 (12-04 09:36Z) |
| us-west-2 usw2-az1 | 145 | 99% | 8.9 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 189 | 90% | 8.3 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714600 | 2026-12-04T09:36:45Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-04T09:36:45Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.717800 | 2026-12-04T09:36:45Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-04T09:36:45Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.639200 | 2026-12-04T09:36:45Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-04T09:36:45Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.638400 | 2026-12-04T09:36:45Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-04T09:36:45Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.636400 | 2026-12-04T09:36:45Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-04T09:36:45Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.583000 | 2026-12-04T09:36:45Z |
| ap-south-1 | ap-south-1a | Windows | 0.346700 | 2026-12-04T09:36:45Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.666100 | 2026-12-04T09:36:45Z |
| ap-south-1 | ap-south-1b | Windows | 0.356700 | 2026-12-04T09:36:45Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.668700 | 2026-12-04T09:36:45Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.464000 | 2026-12-04T09:36:45Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.610900 | 2026-12-04T09:36:45Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.481200 | 2026-12-04T09:36:45Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.808600 | 2026-12-04T09:36:45Z |
| us-east-1 | us-east-1a | Windows | 0.306500 | 2026-12-04T09:36:45Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.965000 | 2026-12-04T09:36:45Z |
| us-east-1 | us-east-1b | Windows | 0.397600 | 2026-12-04T09:36:45Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.924300 | 2026-12-04T09:36:45Z |
| us-east-1 | us-east-1c | Windows | 0.309900 | 2026-12-04T09:36:45Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.932700 | 2026-12-04T09:36:45Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-12-04T09:36:45Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.944100 | 2026-12-04T09:36:45Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-12-04T09:36:45Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.550100 | 2026-12-04T09:36:45Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-04T09:36:45Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.541500 | 2026-12-04T09:36:45Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-12-04T09:36:45Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.530800 | 2026-12-04T09:36:45Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-04T09:36:45Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.531300 | 2026-12-04T09:36:45Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-04T09:36:45Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.732600 | 2026-12-04T09:36:45Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-12-04T09:36:45Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.504700 | 2026-12-04T09:36:45Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-04T09:36:45Z |
