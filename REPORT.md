# Spot placement score log

Generated 2026-12-16 17:02 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 682 | 49% | 5.2 | 1 (12-16 17:02Z) |
| ap-northeast-1 | 682 | 21% | 3.0 | 2 (12-16 17:02Z) |
| ap-northeast-2 | 682 | 69% | 7.0 | 9 (12-16 17:02Z) |
| ap-south-1 | 682 | 6% | 1.8 | 1 (12-16 17:02Z) |
| ap-southeast-2 | 682 | 5% | 1.3 | 1 (12-16 17:02Z) |
| ap-southeast-3 | 682 | 27% | 3.2 | 1 (12-16 17:02Z) |
| us-east-1 | 682 | 13% | 2.8 | 1 (12-16 17:02Z) |
| us-east-2 | 682 | 30% | 3.6 | 2 (12-16 17:02Z) |
| us-west-2 | 682 | 14% | 2.5 | 2 (12-16 17:02Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        119999999999999911292119199991299919111319999111
ap-northeast-1   111111119933999122114321111271512122111122112212
ap-northeast-2   119916911999999991999139999999999919119999999619
ap-south-1       111111111111221111111111111111111213111111111111
ap-southeast-2   111111111114651311111111111111111111111111111111
ap-southeast-3   111118899998689999611811418389915115111111111111
us-east-1        332333342432333111111223223211223322311112311111
us-east-2        999914922322232222112229489999999112122221996222
us-west-2        111111442211121233121212111259132333331232992342
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 201 | 4% | 1.4 | 1 (12-12 17:58Z) |
| ap-east-1 ape1-az2 | 476 | 69% | 6.8 | 1 (12-16 17:02Z) |
| ap-northeast-1 apne1-az1 | 187 | 12% | 2.1 | 1 (12-16 17:02Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 531 | 66% | 6.7 | 1 (12-16 17:02Z) |
| ap-northeast-2 apne2-az3 | 601 | 69% | 6.9 | 1 (12-16 05:52Z) |
| ap-northeast-2 apne2-az4 | 637 | 72% | 7.2 | 9 (12-16 17:02Z) |
| ap-south-1 aps1-az1 | 227 | 9% | 1.8 | 1 (12-16 05:52Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 170 | 15% | 2.1 | 1 (12-16 05:52Z) |
| ap-southeast-2 apse2-az2 | 99 | 0% | 1.0 | 1 (12-16 17:02Z) |
| ap-southeast-3 apse3-az1 | 119 | 0% | 1.0 | 1 (12-14 13:53Z) |
| ap-southeast-3 apse3-az3 | 408 | 42% | 4.5 | 1 (12-16 05:52Z) |
| us-east-1 use1-az1 | 145 | 0% | 1.0 | 1 (12-16 17:02Z) |
| us-east-1 use1-az2 | 173 | 2% | 1.3 | 1 (12-13 23:42Z) |
| us-east-1 use1-az4 | 258 | 15% | 2.5 | 1 (12-16 17:02Z) |
| us-east-1 use1-az5 | 203 | 23% | 2.9 | 1 (12-16 05:52Z) |
| us-east-1 use1-az6 | 189 | 16% | 2.5 | 1 (12-15 11:21Z) |
| us-east-2 use2-az1 | 298 | 42% | 4.5 | 1 (12-16 17:02Z) |
| us-east-2 use2-az2 | 335 | 51% | 5.3 | 1 (12-15 11:21Z) |
| us-east-2 use2-az3 | 357 | 49% | 5.2 | 1 (12-16 05:52Z) |
| us-west-2 usw2-az1 | 239 | 32% | 3.8 | 2 (12-16 05:52Z) |
| us-west-2 usw2-az2 | 167 | 16% | 2.4 | 1 (12-16 05:52Z) |
| us-west-2 usw2-az3 | 286 | 22% | 3.0 | 1 (12-16 17:02Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 682 | 78% | 7.7 | 9 (12-16 17:02Z) |
| ap-northeast-1 | 682 | 74% | 7.2 | 9 (12-16 17:02Z) |
| ap-northeast-2 | 682 | 100% | 9.0 | 9 (12-16 17:02Z) |
| ap-south-1 | 682 | 55% | 5.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 | 682 | 37% | 4.3 | 1 (12-16 17:02Z) |
| ap-southeast-3 | 682 | 27% | 3.2 | 1 (12-16 17:02Z) |
| us-east-1 | 682 | 78% | 6.9 | 8 (12-16 17:02Z) |
| us-east-2 | 682 | 71% | 6.9 | 8 (12-16 17:02Z) |
| us-west-2 | 682 | 59% | 6.1 | 9 (12-16 17:02Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222259999999999999329991999999919199939399999919
ap-northeast-2   999999999999999999999999999999999999999999999969
ap-south-1       111111111111991111111111411111191214111111191111
ap-southeast-2   111999999999999999119991999999919191919199219111
ap-southeast-3   111118899998689999611811418379915115111111111111
us-east-1        999999999999999889996889689999999964964879999658
us-east-2        999999999999999888878889999999999999995999999998
us-west-2        993949889849465566554548685999998499769999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 459 | 88% | 8.3 | 9 (12-16 17:02Z) |
| ap-east-1 ape1-az2 | 400 | 90% | 8.4 | 9 (12-16 17:02Z) |
| ap-east-1 ape1-az3 | 433 | 90% | 8.4 | 9 (12-16 05:52Z) |
| ap-northeast-1 apne1-az1 | 272 | 96% | 8.7 | 9 (12-16 17:02Z) |
| ap-northeast-1 apne1-az2 | 267 | 90% | 8.4 | 9 (12-16 17:02Z) |
| ap-northeast-1 apne1-az4 | 348 | 99% | 8.9 | 9 (12-16 17:02Z) |
| ap-northeast-2 apne2-az1 | 522 | 100% | 9.0 | 9 (12-16 17:02Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 541 | 100% | 9.0 | 9 (12-16 17:02Z) |
| ap-northeast-2 apne2-az4 | 430 | 89% | 8.3 | 9 (12-16 17:02Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 138 | 93% | 8.5 | 9 (12-14 13:53Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 122 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 163 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-1 use1-az4 | 193 | 91% | 8.4 | 9 (12-13 07:29Z) |
| us-east-1 use1-az5 | 140 | 99% | 8.9 | 9 (12-13 07:29Z) |
| us-east-1 use1-az6 | 185 | 94% | 8.6 | 2 (12-10 01:27Z) |
| us-east-2 use2-az1 | 250 | 99% | 8.9 | 9 (12-16 05:52Z) |
| us-east-2 use2-az2 | 270 | 99% | 8.9 | 9 (12-16 05:52Z) |
| us-east-2 use2-az3 | 295 | 97% | 8.8 | 9 (12-16 05:52Z) |
| us-west-2 usw2-az1 | 160 | 98% | 8.9 | 9 (12-16 17:02Z) |
| us-west-2 usw2-az2 | 132 | 92% | 8.5 | 9 (12-16 05:52Z) |
| us-west-2 usw2-az3 | 200 | 91% | 8.4 | 9 (12-16 17:02Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.720000 | 2026-12-16T17:02:34Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-16T17:02:34Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.731500 | 2026-12-16T17:02:34Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-16T17:02:34Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.606400 | 2026-12-16T17:02:34Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-16T17:02:34Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.620700 | 2026-12-16T17:02:34Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-16T17:02:34Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.612600 | 2026-12-16T17:02:34Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-16T17:02:34Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.701500 | 2026-12-16T17:02:34Z |
| ap-south-1 | ap-south-1a | Windows | 0.322000 | 2026-12-16T17:02:34Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.808100 | 2026-12-16T17:02:34Z |
| ap-south-1 | ap-south-1b | Windows | 0.359600 | 2026-12-16T17:02:34Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.643600 | 2026-12-16T17:02:34Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.422600 | 2026-12-16T17:02:34Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.649400 | 2026-12-16T17:02:34Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.416300 | 2026-12-16T17:02:34Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.702400 | 2026-12-16T17:02:34Z |
| us-east-1 | us-east-1a | Windows | 0.305700 | 2026-12-16T17:02:34Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.945100 | 2026-12-16T17:02:34Z |
| us-east-1 | us-east-1b | Windows | 0.336300 | 2026-12-16T17:02:34Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.879200 | 2026-12-16T17:02:34Z |
| us-east-1 | us-east-1c | Windows | 0.300100 | 2026-12-16T17:02:34Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.765700 | 2026-12-16T17:02:34Z |
| us-east-1 | us-east-1d | Windows | 0.289800 | 2026-12-16T17:02:34Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.926900 | 2026-12-16T17:02:34Z |
| us-east-1 | us-east-1f | Windows | 0.290900 | 2026-12-16T17:02:34Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.640300 | 2026-12-16T17:02:34Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-16T17:02:34Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.546900 | 2026-12-16T17:02:34Z |
| us-east-2 | us-east-2b | Windows | 0.637300 | 2026-12-16T17:02:34Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.539300 | 2026-12-16T17:02:34Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-16T17:02:34Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.597600 | 2026-12-16T17:02:34Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-16T17:02:34Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.763500 | 2026-12-16T17:02:34Z |
| us-west-2 | us-west-2b | Windows | 0.308700 | 2026-12-16T17:02:34Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.505300 | 2026-12-16T17:02:34Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-16T17:02:34Z |
