# Spot placement score log

Generated 2026-12-09 00:01 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 670 | 49% | 5.2 | 9 (12-09 00:01Z) |
| ap-northeast-1 | 670 | 21% | 3.1 | 2 (12-09 00:01Z) |
| ap-northeast-2 | 670 | 69% | 7.0 | 9 (12-09 00:01Z) |
| ap-south-1 | 670 | 6% | 1.8 | 3 (12-09 00:01Z) |
| ap-southeast-2 | 670 | 5% | 1.3 | 1 (12-09 00:01Z) |
| ap-southeast-3 | 670 | 27% | 3.3 | 5 (12-09 00:01Z) |
| us-east-1 | 670 | 13% | 2.9 | 2 (12-09 00:01Z) |
| us-east-2 | 670 | 30% | 3.6 | 2 (12-09 00:01Z) |
| us-west-2 | 670 | 14% | 2.5 | 3 (12-09 00:01Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999921111119999999999999911292119199991299919
ap-northeast-1   999993111111111111119933999122114321111271512122
ap-northeast-2   999999921111119916911999999991999139999999999919
ap-south-1       999899991111111111111111221111111111111111111213
ap-southeast-2   988611111111111111111114651311111111111111111111
ap-southeast-3   789888311111111118899998689999611811418389915115
us-east-1        382232355444332333342432333111111223223211223322
us-east-2        999999999999999914922322232222112229489999999112
us-west-2        196991249991111111442211121233121212111259132333
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 199 | 5% | 1.4 | 1 (12-08 01:50Z) |
| ap-east-1 ape1-az2 | 469 | 70% | 6.9 | 9 (12-09 00:01Z) |
| ap-northeast-1 apne1-az1 | 179 | 12% | 2.1 | 1 (12-09 00:01Z) |
| ap-northeast-1 apne1-az4 | 319 | 36% | 4.2 | 6 (12-06 01:37Z) |
| ap-northeast-2 apne2-az1 | 523 | 66% | 6.7 | 9 (12-09 00:01Z) |
| ap-northeast-2 apne2-az3 | 594 | 69% | 6.9 | 9 (12-09 00:01Z) |
| ap-northeast-2 apne2-az4 | 627 | 72% | 7.2 | 9 (12-09 00:01Z) |
| ap-south-1 aps1-az1 | 223 | 9% | 1.9 | 1 (12-08 13:05Z) |
| ap-south-1 aps1-az3 | 190 | 14% | 2.7 | 2 (12-09 00:01Z) |
| ap-southeast-2 apse2-az1 | 167 | 15% | 2.2 | 1 (12-09 00:01Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 116 | 0% | 1.0 | 1 (12-01 19:04Z) |
| ap-southeast-3 apse3-az3 | 403 | 42% | 4.6 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 140 | 0% | 1.0 | 1 (12-03 18:02Z) |
| us-east-1 use1-az2 | 170 | 2% | 1.3 | 1 (12-06 19:13Z) |
| us-east-1 use1-az4 | 252 | 15% | 2.6 | 1 (12-08 01:50Z) |
| us-east-1 use1-az5 | 202 | 23% | 2.9 | 1 (12-09 00:01Z) |
| us-east-1 use1-az6 | 185 | 17% | 2.5 | 1 (12-08 13:05Z) |
| us-east-2 use2-az1 | 291 | 43% | 4.6 | 1 (12-08 13:05Z) |
| us-east-2 use2-az2 | 332 | 51% | 5.3 | 1 (12-08 13:05Z) |
| us-east-2 use2-az3 | 352 | 49% | 5.2 | 3 (12-07 11:24Z) |
| us-west-2 usw2-az1 | 232 | 32% | 3.8 | 2 (12-08 13:05Z) |
| us-west-2 usw2-az2 | 162 | 16% | 2.4 | 1 (12-09 00:01Z) |
| us-west-2 usw2-az3 | 282 | 22% | 3.0 | 1 (12-08 13:05Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 670 | 77% | 7.6 | 9 (12-09 00:01Z) |
| ap-northeast-1 | 670 | 74% | 7.2 | 9 (12-09 00:01Z) |
| ap-northeast-2 | 670 | 100% | 9.0 | 9 (12-09 00:01Z) |
| ap-south-1 | 670 | 55% | 5.7 | 4 (12-09 00:01Z) |
| ap-southeast-2 | 670 | 37% | 4.3 | 1 (12-09 00:01Z) |
| ap-southeast-3 | 670 | 27% | 3.3 | 5 (12-09 00:01Z) |
| us-east-1 | 670 | 77% | 6.9 | 4 (12-09 00:01Z) |
| us-east-2 | 670 | 71% | 6.8 | 9 (12-09 00:01Z) |
| us-west-2 | 670 | 58% | 6.0 | 9 (12-09 00:01Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999911112222259999999999999329991999999919199
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999999999911111111111111991111111111411111191214
ap-southeast-2   999999991111111999999999999999119991999999919191
ap-southeast-3   789888311111111118899998689999611811418379915115
us-east-1        999999999999999999999999999889996889689999999964
us-east-2        999999999999999999999999999888878889999999999999
us-west-2        999999999999993949889849465566554548685999998499
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 449 | 88% | 8.3 | 9 (12-09 00:01Z) |
| ap-east-1 ape1-az2 | 392 | 90% | 8.4 | 9 (12-09 00:01Z) |
| ap-east-1 ape1-az3 | 423 | 90% | 8.4 | 9 (12-09 00:01Z) |
| ap-northeast-1 apne1-az1 | 268 | 96% | 8.7 | 9 (12-08 13:05Z) |
| ap-northeast-1 apne1-az2 | 260 | 90% | 8.4 | 9 (12-09 00:01Z) |
| ap-northeast-1 apne1-az4 | 343 | 99% | 8.9 | 9 (12-08 13:05Z) |
| ap-northeast-2 apne2-az1 | 514 | 100% | 9.0 | 9 (12-09 00:01Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 535 | 100% | 9.0 | 9 (12-09 00:01Z) |
| ap-northeast-2 apne2-az4 | 423 | 89% | 8.3 | 9 (12-09 00:01Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 201 | 82% | 7.8 | 9 (12-07 01:49Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 133 | 92% | 8.5 | 9 (12-08 13:05Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 121 | 88% | 8.3 | 9 (12-07 11:24Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 40 | 60% | 6.1 | 2 (12-08 01:50Z) |
| us-east-1 use1-az2 | 163 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-1 use1-az4 | 192 | 91% | 8.4 | 9 (12-07 01:49Z) |
| us-east-1 use1-az5 | 138 | 99% | 8.9 | 9 (12-05 10:33Z) |
| us-east-1 use1-az6 | 183 | 95% | 8.6 | 9 (12-07 01:49Z) |
| us-east-2 use2-az1 | 246 | 99% | 8.9 | 9 (12-09 00:01Z) |
| us-east-2 use2-az2 | 262 | 99% | 8.9 | 9 (12-09 00:01Z) |
| us-east-2 use2-az3 | 290 | 97% | 8.8 | 9 (12-08 13:05Z) |
| us-west-2 usw2-az1 | 150 | 99% | 8.9 | 9 (12-08 13:05Z) |
| us-west-2 usw2-az2 | 127 | 93% | 8.5 | 9 (12-07 01:49Z) |
| us-west-2 usw2-az3 | 191 | 91% | 8.3 | 9 (12-08 13:05Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.716000 | 2026-12-09T00:01:40Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-09T00:01:40Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.736900 | 2026-12-09T00:01:40Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-09T00:01:40Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.603000 | 2026-12-09T00:01:40Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-09T00:01:40Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.637000 | 2026-12-09T00:01:40Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-09T00:01:40Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.620600 | 2026-12-09T00:01:40Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-09T00:01:40Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.627200 | 2026-12-09T00:01:40Z |
| ap-south-1 | ap-south-1a | Windows | 0.314700 | 2026-12-09T00:01:40Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.737200 | 2026-12-09T00:01:40Z |
| ap-south-1 | ap-south-1b | Windows | 0.350600 | 2026-12-09T00:01:40Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.674800 | 2026-12-09T00:01:40Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.438200 | 2026-12-09T00:01:40Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.609000 | 2026-12-09T00:01:40Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.452500 | 2026-12-09T00:01:40Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.754900 | 2026-12-09T00:01:40Z |
| us-east-1 | us-east-1a | Windows | 0.316400 | 2026-12-09T00:01:40Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.958900 | 2026-12-09T00:01:40Z |
| us-east-1 | us-east-1b | Windows | 0.372900 | 2026-12-09T00:01:40Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.861600 | 2026-12-09T00:01:40Z |
| us-east-1 | us-east-1c | Windows | 0.319000 | 2026-12-09T00:01:40Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.857000 | 2026-12-09T00:01:40Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-12-09T00:01:40Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.885300 | 2026-12-09T00:01:40Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-12-09T00:01:40Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.585200 | 2026-12-09T00:01:40Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-09T00:01:40Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.543700 | 2026-12-09T00:01:40Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-12-09T00:01:40Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.539100 | 2026-12-09T00:01:40Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-09T00:01:40Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.571000 | 2026-12-09T00:01:40Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-09T00:01:40Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.826700 | 2026-12-09T00:01:40Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-12-09T00:01:40Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.544300 | 2026-12-09T00:01:40Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-09T00:01:40Z |
