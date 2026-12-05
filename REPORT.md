# Spot placement score log

Generated 2026-12-05 10:33 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 661 | 49% | 5.2 | 9 (12-05 10:33Z) |
| ap-northeast-1 | 661 | 21% | 3.1 | 1 (12-05 10:33Z) |
| ap-northeast-2 | 661 | 69% | 6.9 | 9 (12-05 10:33Z) |
| ap-south-1 | 661 | 6% | 1.9 | 1 (12-05 10:33Z) |
| ap-southeast-2 | 661 | 5% | 1.3 | 1 (12-05 10:33Z) |
| ap-southeast-3 | 661 | 27% | 3.3 | 8 (12-05 10:33Z) |
| us-east-1 | 661 | 13% | 2.9 | 3 (12-05 10:33Z) |
| us-east-2 | 661 | 30% | 3.6 | 9 (12-05 10:33Z) |
| us-west-2 | 661 | 14% | 2.5 | 1 (12-05 10:33Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999921111119999999999999911292119199
ap-northeast-1   995199999999993111111111111119933999122114321111
ap-northeast-2   999999999999999921111119916911999999991999139999
ap-south-1       111111399999899991111111111111111221111111111111
ap-southeast-2   999999618988611111111111111111114651311111111111
ap-southeast-3   899899898789888311111111118899998689999611811418
us-east-1        339996984382232355444332333342432333111111223223
us-east-2        998211112999999999999999914922322232222112229489
us-west-2        999999921196991249991111111442211121233121212111
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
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
| ap-east-1 ape1-az1 | 196 | 5% | 1.4 | 1 (12-04 18:58Z) |
| ap-east-1 ape1-az2 | 463 | 69% | 6.8 | 9 (12-05 10:33Z) |
| ap-northeast-1 apne1-az1 | 177 | 12% | 2.1 | 1 (12-01 01:28Z) |
| ap-northeast-1 apne1-az4 | 318 | 36% | 4.2 | 1 (12-03 18:02Z) |
| ap-northeast-2 apne2-az1 | 517 | 65% | 6.7 | 8 (12-05 01:44Z) |
| ap-northeast-2 apne2-az3 | 586 | 68% | 6.9 | 9 (12-05 10:33Z) |
| ap-northeast-2 apne2-az4 | 619 | 72% | 7.2 | 9 (12-05 10:33Z) |
| ap-south-1 aps1-az1 | 218 | 10% | 1.9 | 1 (12-05 01:44Z) |
| ap-south-1 aps1-az3 | 189 | 14% | 2.7 | 1 (12-01 19:04Z) |
| ap-southeast-2 apse2-az1 | 165 | 15% | 2.2 | 1 (12-01 01:28Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 116 | 0% | 1.0 | 1 (12-01 19:04Z) |
| ap-southeast-3 apse3-az3 | 397 | 42% | 4.5 | 8 (12-05 10:33Z) |
| us-east-1 use1-az1 | 140 | 0% | 1.0 | 1 (12-03 18:02Z) |
| us-east-1 use1-az2 | 168 | 2% | 1.3 | 1 (12-05 01:44Z) |
| us-east-1 use1-az4 | 249 | 16% | 2.6 | 1 (12-05 10:33Z) |
| us-east-1 use1-az5 | 201 | 23% | 2.9 | 1 (12-01 19:04Z) |
| us-east-1 use1-az6 | 181 | 17% | 2.5 | 1 (12-05 10:33Z) |
| us-east-2 use2-az1 | 283 | 42% | 4.5 | 9 (12-05 10:33Z) |
| us-east-2 use2-az2 | 325 | 51% | 5.3 | 9 (12-05 10:33Z) |
| us-east-2 use2-az3 | 346 | 49% | 5.2 | 9 (12-05 10:33Z) |
| us-west-2 usw2-az1 | 227 | 33% | 3.9 | 1 (12-01 19:04Z) |
| us-west-2 usw2-az2 | 160 | 16% | 2.4 | 1 (12-01 01:28Z) |
| us-west-2 usw2-az3 | 278 | 23% | 3.1 | 1 (12-05 10:33Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 661 | 77% | 7.6 | 9 (12-05 10:33Z) |
| ap-northeast-1 | 661 | 74% | 7.2 | 9 (12-05 10:33Z) |
| ap-northeast-2 | 661 | 100% | 9.0 | 9 (12-05 10:33Z) |
| ap-south-1 | 661 | 56% | 5.8 | 1 (12-05 10:33Z) |
| ap-southeast-2 | 661 | 36% | 4.3 | 9 (12-05 10:33Z) |
| ap-southeast-3 | 661 | 27% | 3.3 | 8 (12-05 10:33Z) |
| us-east-1 | 661 | 77% | 6.9 | 9 (12-05 10:33Z) |
| us-east-2 | 661 | 70% | 6.8 | 9 (12-05 10:33Z) |
| us-west-2 | 661 | 58% | 6.0 | 5 (12-05 10:33Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999911112222259999999999999329991999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999113999999999999911111111111111991111111111411
ap-southeast-2   999999999999999991111111999999999999999119991999
ap-southeast-3   899899898789888311111111118899998689999611811418
us-east-1        999999999999999999999999999999999999889996889689
us-east-2        999999999999999999999999999999999999888878889999
us-west-2        999999999999999999999993949889849465566554548685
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
| ap-east-1 ape1-az1 | 442 | 88% | 8.3 | 9 (12-05 10:33Z) |
| ap-east-1 ape1-az2 | 387 | 89% | 8.4 | 9 (12-05 10:33Z) |
| ap-east-1 ape1-az3 | 420 | 90% | 8.4 | 9 (12-04 09:36Z) |
| ap-northeast-1 apne1-az1 | 266 | 96% | 8.7 | 9 (12-05 10:33Z) |
| ap-northeast-1 apne1-az2 | 256 | 89% | 8.4 | 9 (12-05 01:44Z) |
| ap-northeast-1 apne1-az4 | 340 | 99% | 8.9 | 9 (12-05 01:44Z) |
| ap-northeast-2 apne2-az1 | 510 | 100% | 9.0 | 9 (12-05 01:44Z) |
| ap-northeast-2 apne2-az2 | 143 | 89% | 8.3 | 9 (12-03 18:02Z) |
| ap-northeast-2 apne2-az3 | 529 | 100% | 9.0 | 9 (12-05 01:44Z) |
| ap-northeast-2 apne2-az4 | 415 | 89% | 8.3 | 9 (12-05 01:44Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 128 | 92% | 8.5 | 9 (12-05 10:33Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 120 | 88% | 8.3 | 9 (12-05 10:33Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 81 | 44% | 5.5 | 6 (12-01 00:50Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 160 | 99% | 8.9 | 3 (12-01 01:28Z) |
| us-east-1 use1-az4 | 189 | 91% | 8.4 | 9 (12-05 10:33Z) |
| us-east-1 use1-az5 | 138 | 99% | 8.9 | 9 (12-05 10:33Z) |
| us-east-1 use1-az6 | 179 | 94% | 8.6 | 9 (12-05 10:33Z) |
| us-east-2 use2-az1 | 240 | 99% | 8.9 | 9 (12-05 10:33Z) |
| us-east-2 use2-az2 | 256 | 99% | 8.9 | 9 (12-05 10:33Z) |
| us-east-2 use2-az3 | 283 | 97% | 8.8 | 9 (12-05 01:44Z) |
| us-west-2 usw2-az1 | 145 | 99% | 8.9 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 189 | 90% | 8.3 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.711900 | 2026-12-05T10:33:11Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-05T10:33:11Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.716600 | 2026-12-05T10:33:11Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-05T10:33:11Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.636900 | 2026-12-05T10:33:11Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-05T10:33:11Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.645900 | 2026-12-05T10:33:11Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-05T10:33:11Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.637200 | 2026-12-05T10:33:11Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-05T10:33:11Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.564500 | 2026-12-05T10:33:11Z |
| ap-south-1 | ap-south-1a | Windows | 0.339500 | 2026-12-05T10:33:11Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.679900 | 2026-12-05T10:33:11Z |
| ap-south-1 | ap-south-1b | Windows | 0.350000 | 2026-12-05T10:33:11Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.668300 | 2026-12-05T10:33:11Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.459600 | 2026-12-05T10:33:11Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.610500 | 2026-12-05T10:33:11Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.477700 | 2026-12-05T10:33:11Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.790400 | 2026-12-05T10:33:11Z |
| us-east-1 | us-east-1a | Windows | 0.312100 | 2026-12-05T10:33:11Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.960800 | 2026-12-05T10:33:11Z |
| us-east-1 | us-east-1b | Windows | 0.399300 | 2026-12-05T10:33:11Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.917300 | 2026-12-05T10:33:11Z |
| us-east-1 | us-east-1c | Windows | 0.316400 | 2026-12-05T10:33:11Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.926100 | 2026-12-05T10:33:11Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-12-05T10:33:11Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.939600 | 2026-12-05T10:33:11Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-12-05T10:33:11Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.581400 | 2026-12-05T10:33:11Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-05T10:33:11Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.543700 | 2026-12-05T10:33:11Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-12-05T10:33:11Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.533200 | 2026-12-05T10:33:11Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-05T10:33:11Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.524400 | 2026-12-05T10:33:11Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-05T10:33:11Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.701800 | 2026-12-05T10:33:11Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-12-05T10:33:11Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.500700 | 2026-12-05T10:33:11Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-05T10:33:11Z |
