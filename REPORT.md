# Spot placement score log

Generated 2026-12-19 11:55 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 694 | 48% | 5.1 | 1 (12-19 11:55Z) |
| ap-northeast-1 | 694 | 21% | 3.0 | 1 (12-19 11:55Z) |
| ap-northeast-2 | 694 | 69% | 7.0 | 9 (12-19 11:55Z) |
| ap-south-1 | 694 | 6% | 1.8 | 2 (12-19 11:55Z) |
| ap-southeast-2 | 694 | 4% | 1.3 | 1 (12-19 11:55Z) |
| ap-southeast-3 | 694 | 26% | 3.2 | 1 (12-19 11:55Z) |
| us-east-1 | 694 | 13% | 2.8 | 9 (12-19 11:55Z) |
| us-east-2 | 694 | 30% | 3.7 | 9 (12-19 11:55Z) |
| us-west-2 | 694 | 14% | 2.5 | 6 (12-19 11:55Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999911292119199991299919111319999111111111111111
ap-northeast-1   999122114321111271512122111122112212212122111221
ap-northeast-2   999991999139999999999919119999999619999981199999
ap-south-1       221111111111111111111213111111111111112222222122
ap-southeast-2   651311111111111111111111111111111111111111111121
ap-southeast-3   689999611811418389915115111111111111111111111111
us-east-1        333111111223223211223322311112311111123222232339
us-east-2        232222112229489999999112122221996222264222922399
us-west-2        121233121212111259132333331232992342433232323456
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 4 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 204 | 4% | 1.4 | 1 (12-19 00:22Z) |
| ap-east-1 ape1-az2 | 482 | 68% | 6.8 | 1 (12-19 06:06Z) |
| ap-northeast-1 apne1-az1 | 192 | 11% | 2.0 | 1 (12-18 21:04Z) |
| ap-northeast-1 apne1-az4 | 322 | 36% | 4.1 | 1 (12-19 00:22Z) |
| ap-northeast-2 apne2-az1 | 539 | 66% | 6.7 | 9 (12-19 06:06Z) |
| ap-northeast-2 apne2-az3 | 610 | 68% | 6.8 | 5 (12-19 11:55Z) |
| ap-northeast-2 apne2-az4 | 648 | 73% | 7.2 | 9 (12-19 11:55Z) |
| ap-south-1 aps1-az1 | 232 | 9% | 1.8 | 1 (12-19 11:55Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 178 | 14% | 2.1 | 2 (12-19 06:06Z) |
| ap-southeast-2 apse2-az2 | 102 | 0% | 1.0 | 1 (12-18 21:04Z) |
| ap-southeast-3 apse3-az1 | 120 | 0% | 1.0 | 1 (12-19 00:22Z) |
| ap-southeast-3 apse3-az3 | 415 | 41% | 4.5 | 1 (12-18 21:04Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 178 | 2% | 1.3 | 1 (12-19 11:55Z) |
| us-east-1 use1-az4 | 260 | 15% | 2.5 | 1 (12-19 11:55Z) |
| us-east-1 use1-az5 | 211 | 22% | 2.8 | 1 (12-19 00:22Z) |
| us-east-1 use1-az6 | 192 | 17% | 2.5 | 9 (12-19 11:55Z) |
| us-east-2 use2-az1 | 301 | 43% | 4.6 | 9 (12-19 11:55Z) |
| us-east-2 use2-az2 | 339 | 51% | 5.3 | 9 (12-19 11:55Z) |
| us-east-2 use2-az3 | 369 | 49% | 5.1 | 5 (12-19 11:55Z) |
| us-west-2 usw2-az1 | 247 | 31% | 3.7 | 3 (12-19 11:55Z) |
| us-west-2 usw2-az2 | 172 | 15% | 2.3 | 1 (12-19 06:06Z) |
| us-west-2 usw2-az3 | 288 | 22% | 3.0 | 1 (12-18 09:25Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 694 | 78% | 7.7 | 9 (12-19 11:55Z) |
| ap-northeast-1 | 694 | 74% | 7.2 | 9 (12-19 11:55Z) |
| ap-northeast-2 | 694 | 100% | 9.0 | 9 (12-19 11:55Z) |
| ap-south-1 | 694 | 54% | 5.6 | 2 (12-19 11:55Z) |
| ap-southeast-2 | 694 | 37% | 4.3 | 9 (12-19 11:55Z) |
| ap-southeast-3 | 694 | 26% | 3.2 | 1 (12-19 11:55Z) |
| us-east-1 | 694 | 78% | 7.0 | 9 (12-19 11:55Z) |
| us-east-2 | 694 | 72% | 6.9 | 9 (12-19 11:55Z) |
| us-west-2 | 694 | 60% | 6.1 | 9 (12-19 11:55Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999329991999999919199939399999919919993299999
ap-northeast-2   999999999999999999999999999999999969999999199999
ap-south-1       991111111111411111191214111111191111112222222222
ap-southeast-2   999999119991999999919191919199219111111111191969
ap-southeast-3   689999611811418379915115111111111111111111111111
us-east-1        999889996889689999999964964879999658989999976999
us-east-2        999888878889999999999999995999999998599789978999
us-west-2        465566554548685999998499769999999999799567786899
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 469 | 88% | 8.3 | 9 (12-19 00:22Z) |
| ap-east-1 ape1-az2 | 412 | 90% | 8.4 | 9 (12-19 11:55Z) |
| ap-east-1 ape1-az3 | 445 | 90% | 8.4 | 9 (12-19 11:55Z) |
| ap-northeast-1 apne1-az1 | 277 | 96% | 8.7 | 9 (12-18 21:04Z) |
| ap-northeast-1 apne1-az2 | 276 | 90% | 8.4 | 9 (12-19 11:55Z) |
| ap-northeast-1 apne1-az4 | 355 | 99% | 8.9 | 9 (12-19 00:22Z) |
| ap-northeast-2 apne2-az1 | 531 | 100% | 9.0 | 9 (12-19 11:55Z) |
| ap-northeast-2 apne2-az2 | 147 | 89% | 8.3 | 9 (12-19 00:22Z) |
| ap-northeast-2 apne2-az3 | 549 | 100% | 9.0 | 9 (12-19 11:55Z) |
| ap-northeast-2 apne2-az4 | 436 | 89% | 8.3 | 9 (12-18 21:04Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 139 | 93% | 8.5 | 9 (12-19 00:22Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 124 | 89% | 8.3 | 9 (12-19 11:55Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 166 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-1 use1-az4 | 195 | 91% | 8.4 | 9 (12-18 09:25Z) |
| us-east-1 use1-az5 | 144 | 99% | 8.9 | 9 (12-19 11:55Z) |
| us-east-1 use1-az6 | 188 | 94% | 8.6 | 9 (12-19 00:22Z) |
| us-east-2 use2-az1 | 258 | 98% | 8.8 | 9 (12-19 11:55Z) |
| us-east-2 use2-az2 | 274 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-2 use2-az3 | 300 | 97% | 8.8 | 9 (12-18 09:25Z) |
| us-west-2 usw2-az1 | 163 | 98% | 8.9 | 9 (12-19 11:55Z) |
| us-west-2 usw2-az2 | 134 | 92% | 8.4 | 9 (12-19 06:06Z) |
| us-west-2 usw2-az3 | 203 | 91% | 8.4 | 9 (12-19 11:55Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.719900 | 2026-12-19T11:55:04Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.835200 | 2026-12-19T11:55:04Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.727600 | 2026-12-19T11:55:04Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.832600 | 2026-12-19T11:55:04Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.600400 | 2026-12-19T11:55:04Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.737000 | 2026-12-19T11:55:04Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.613600 | 2026-12-19T11:55:04Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.731500 | 2026-12-19T11:55:04Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.595500 | 2026-12-19T11:55:04Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.729400 | 2026-12-19T11:55:04Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.624700 | 2026-12-19T11:55:04Z |
| ap-south-1 | ap-south-1a | Windows | 0.335700 | 2026-12-19T11:55:04Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.829600 | 2026-12-19T11:55:04Z |
| ap-south-1 | ap-south-1b | Windows | 0.380800 | 2026-12-19T11:55:04Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.636700 | 2026-12-19T11:55:04Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.429200 | 2026-12-19T11:55:04Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.646400 | 2026-12-19T11:55:04Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.407300 | 2026-12-19T11:55:04Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.643100 | 2026-12-19T11:55:04Z |
| us-east-1 | us-east-1a | Windows | 0.308000 | 2026-12-19T11:55:04Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.948200 | 2026-12-19T11:55:04Z |
| us-east-1 | us-east-1b | Windows | 0.331600 | 2026-12-19T11:55:04Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.773400 | 2026-12-19T11:55:04Z |
| us-east-1 | us-east-1c | Windows | 0.300600 | 2026-12-19T11:55:04Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.709500 | 2026-12-19T11:55:04Z |
| us-east-1 | us-east-1d | Windows | 0.291500 | 2026-12-19T11:55:04Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.865800 | 2026-12-19T11:55:04Z |
| us-east-1 | us-east-1f | Windows | 0.293900 | 2026-12-19T11:55:04Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.679200 | 2026-12-19T11:55:04Z |
| us-east-2 | us-east-2a | Windows | 0.632500 | 2026-12-19T11:55:04Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.562600 | 2026-12-19T11:55:04Z |
| us-east-2 | us-east-2b | Windows | 0.635900 | 2026-12-19T11:55:04Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.546800 | 2026-12-19T11:55:04Z |
| us-east-2 | us-east-2c | Windows | 0.635200 | 2026-12-19T11:55:04Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.552400 | 2026-12-19T11:55:04Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-19T11:55:04Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.704600 | 2026-12-19T11:55:04Z |
| us-west-2 | us-west-2b | Windows | 0.315600 | 2026-12-19T11:55:04Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.480700 | 2026-12-19T11:55:04Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-19T11:55:04Z |
