# Spot placement score log

Generated 2026-12-06 19:13 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 665 | 49% | 5.2 | 2 (12-06 19:13Z) |
| ap-northeast-1 | 665 | 22% | 3.1 | 5 (12-06 19:13Z) |
| ap-northeast-2 | 665 | 69% | 7.0 | 9 (12-06 19:13Z) |
| ap-south-1 | 665 | 6% | 1.8 | 1 (12-06 19:13Z) |
| ap-southeast-2 | 665 | 5% | 1.3 | 1 (12-06 19:13Z) |
| ap-southeast-3 | 665 | 27% | 3.3 | 9 (12-06 19:13Z) |
| us-east-1 | 665 | 13% | 2.9 | 2 (12-06 19:13Z) |
| us-east-2 | 665 | 30% | 3.6 | 9 (12-06 19:13Z) |
| us-west-2 | 665 | 14% | 2.5 | 1 (12-06 19:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999211111199999999999999112921191999912
ap-northeast-1   999999999931111111111111199339991221143211112715
ap-northeast-2   999999999999211111199169119999999919991399999999
ap-south-1       113999998999911111111111111112211111111111111111
ap-southeast-2   996189886111111111111111111146513111111111111111
ap-southeast-3   998987898883111111111188999986899996118114183899
us-east-1        969843822323554443323333424323331111112232232112
us-east-2        111129999999999999999149223222322221122294899999
us-west-2        999211969912499911111114422111212331212121112591
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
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
| ap-east-1 ape1-az1 | 198 | 5% | 1.4 | 1 (12-06 19:13Z) |
| ap-east-1 ape1-az2 | 465 | 69% | 6.8 | 9 (12-06 01:37Z) |
| ap-northeast-1 apne1-az1 | 177 | 12% | 2.1 | 1 (12-01 01:28Z) |
| ap-northeast-1 apne1-az4 | 319 | 36% | 4.2 | 6 (12-06 01:37Z) |
| ap-northeast-2 apne2-az1 | 520 | 65% | 6.7 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 590 | 68% | 6.9 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az4 | 623 | 72% | 7.2 | 9 (12-06 19:13Z) |
| ap-south-1 aps1-az1 | 219 | 10% | 1.9 | 1 (12-06 10:14Z) |
| ap-south-1 aps1-az3 | 189 | 14% | 2.7 | 1 (12-01 19:04Z) |
| ap-southeast-2 apse2-az1 | 165 | 15% | 2.2 | 1 (12-01 01:28Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 116 | 0% | 1.0 | 1 (12-01 19:04Z) |
| ap-southeast-3 apse3-az3 | 401 | 42% | 4.6 | 9 (12-06 19:13Z) |
| us-east-1 use1-az1 | 140 | 0% | 1.0 | 1 (12-03 18:02Z) |
| us-east-1 use1-az2 | 170 | 2% | 1.3 | 1 (12-06 19:13Z) |
| us-east-1 use1-az4 | 250 | 16% | 2.6 | 1 (12-06 10:14Z) |
| us-east-1 use1-az5 | 201 | 23% | 2.9 | 1 (12-01 19:04Z) |
| us-east-1 use1-az6 | 181 | 17% | 2.5 | 1 (12-05 10:33Z) |
| us-east-2 use2-az1 | 287 | 43% | 4.6 | 9 (12-06 19:13Z) |
| us-east-2 use2-az2 | 329 | 51% | 5.3 | 9 (12-06 19:13Z) |
| us-east-2 use2-az3 | 350 | 49% | 5.2 | 9 (12-06 19:13Z) |
| us-west-2 usw2-az1 | 230 | 32% | 3.8 | 1 (12-06 19:13Z) |
| us-west-2 usw2-az2 | 160 | 16% | 2.4 | 1 (12-01 01:28Z) |
| us-west-2 usw2-az3 | 279 | 23% | 3.0 | 1 (12-06 10:14Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 665 | 77% | 7.6 | 9 (12-06 19:13Z) |
| ap-northeast-1 | 665 | 74% | 7.2 | 9 (12-06 19:13Z) |
| ap-northeast-2 | 665 | 100% | 9.0 | 9 (12-06 19:13Z) |
| ap-south-1 | 665 | 56% | 5.7 | 1 (12-06 19:13Z) |
| ap-southeast-2 | 665 | 37% | 4.3 | 9 (12-06 19:13Z) |
| ap-southeast-3 | 665 | 27% | 3.3 | 9 (12-06 19:13Z) |
| us-east-1 | 665 | 77% | 6.9 | 9 (12-06 19:13Z) |
| us-east-2 | 665 | 71% | 6.8 | 9 (12-06 19:13Z) |
| us-west-2 | 665 | 58% | 6.0 | 9 (12-06 19:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999111122222599999999999993299919999999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       139999999999999111111111111119911111111114111111
ap-southeast-2   999999999999911111119999999999999991199919999999
ap-southeast-3   998987898883111111111188999986899996118114183799
us-east-1        999999999999999999999999999999998899968896899999
us-east-2        999999999999999999999999999999998888788899999999
us-west-2        999999999999999999939498898494655665545486859999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 4 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 444 | 88% | 8.3 | 9 (12-06 10:14Z) |
| ap-east-1 ape1-az2 | 389 | 89% | 8.4 | 9 (12-06 10:14Z) |
| ap-east-1 ape1-az3 | 420 | 90% | 8.4 | 9 (12-04 09:36Z) |
| ap-northeast-1 apne1-az1 | 267 | 96% | 8.7 | 9 (12-06 01:37Z) |
| ap-northeast-1 apne1-az2 | 257 | 89% | 8.4 | 9 (12-06 10:14Z) |
| ap-northeast-1 apne1-az4 | 342 | 99% | 8.9 | 9 (12-06 10:14Z) |
| ap-northeast-2 apne2-az1 | 511 | 100% | 9.0 | 9 (12-06 10:14Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 532 | 100% | 9.0 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az4 | 418 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 131 | 92% | 8.5 | 9 (12-06 19:13Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 120 | 88% | 8.3 | 9 (12-05 10:33Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 81 | 44% | 5.5 | 6 (12-01 00:50Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 163 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-1 use1-az4 | 191 | 91% | 8.4 | 9 (12-06 19:13Z) |
| us-east-1 use1-az5 | 138 | 99% | 8.9 | 9 (12-05 10:33Z) |
| us-east-1 use1-az6 | 182 | 95% | 8.6 | 9 (12-06 19:13Z) |
| us-east-2 use2-az1 | 243 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-2 use2-az2 | 258 | 99% | 8.9 | 9 (12-06 01:37Z) |
| us-east-2 use2-az3 | 286 | 97% | 8.8 | 9 (12-06 19:13Z) |
| us-west-2 usw2-az1 | 149 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 189 | 90% | 8.3 | 9 (11-30 17:13Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.708000 | 2026-12-06T19:13:26Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-06T19:13:26Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.722300 | 2026-12-06T19:13:26Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-06T19:13:26Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.624900 | 2026-12-06T19:13:26Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-06T19:13:26Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.635100 | 2026-12-06T19:13:26Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-06T19:13:26Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.627400 | 2026-12-06T19:13:26Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-06T19:13:26Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.577500 | 2026-12-06T19:13:26Z |
| ap-south-1 | ap-south-1a | Windows | 0.329000 | 2026-12-06T19:13:26Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.690400 | 2026-12-06T19:13:26Z |
| ap-south-1 | ap-south-1b | Windows | 0.347000 | 2026-12-06T19:13:26Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.663900 | 2026-12-06T19:13:26Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.449100 | 2026-12-06T19:13:26Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.609300 | 2026-12-06T19:13:26Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.470500 | 2026-12-06T19:13:26Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.777500 | 2026-12-06T19:13:26Z |
| us-east-1 | us-east-1a | Windows | 0.322600 | 2026-12-06T19:13:26Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.958100 | 2026-12-06T19:13:26Z |
| us-east-1 | us-east-1b | Windows | 0.387300 | 2026-12-06T19:13:26Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.908700 | 2026-12-06T19:13:26Z |
| us-east-1 | us-east-1c | Windows | 0.322800 | 2026-12-06T19:13:26Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.912700 | 2026-12-06T19:13:26Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-12-06T19:13:26Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.936900 | 2026-12-06T19:13:26Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-12-06T19:13:26Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.578000 | 2026-12-06T19:13:26Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-06T19:13:26Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.539600 | 2026-12-06T19:13:26Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-12-06T19:13:26Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.532200 | 2026-12-06T19:13:26Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-06T19:13:26Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.529600 | 2026-12-06T19:13:26Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-06T19:13:26Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.722100 | 2026-12-06T19:13:26Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-12-06T19:13:26Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.503800 | 2026-12-06T19:13:26Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-06T19:13:26Z |
