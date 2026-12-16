# Spot placement score log

Generated 2026-12-16 23:25 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 683 | 49% | 5.2 | 1 (12-16 23:25Z) |
| ap-northeast-1 | 683 | 21% | 3.0 | 2 (12-16 23:25Z) |
| ap-northeast-2 | 683 | 69% | 7.0 | 9 (12-16 23:25Z) |
| ap-south-1 | 683 | 6% | 1.8 | 1 (12-16 23:25Z) |
| ap-southeast-2 | 683 | 5% | 1.3 | 1 (12-16 23:25Z) |
| ap-southeast-3 | 683 | 27% | 3.2 | 1 (12-16 23:25Z) |
| us-east-1 | 683 | 13% | 2.8 | 1 (12-16 23:25Z) |
| us-east-2 | 683 | 30% | 3.6 | 2 (12-16 23:25Z) |
| us-west-2 | 683 | 14% | 2.5 | 4 (12-16 23:25Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        199999999999999112921191999912999191113199991111
ap-northeast-1   111111199339991221143211112715121221111221122122
ap-northeast-2   199169119999999919991399999999999191199999996199
ap-south-1       111111111112211111111111111111112131111111111111
ap-southeast-2   111111111146513111111111111111111111111111111111
ap-southeast-3   111188999986899996118114183899151151111111111111
us-east-1        323333424323331111112232232112233223111123111111
us-east-2        999149223222322221122294899999991121222219962222
us-west-2        111114422111212331212121112591323333312329923424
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
| ap-east-1 ape1-az2 | 477 | 69% | 6.8 | 1 (12-16 23:25Z) |
| ap-northeast-1 apne1-az1 | 188 | 12% | 2.1 | 1 (12-16 23:25Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 532 | 66% | 6.7 | 1 (12-16 23:25Z) |
| ap-northeast-2 apne2-az3 | 602 | 68% | 6.9 | 1 (12-16 23:25Z) |
| ap-northeast-2 apne2-az4 | 638 | 72% | 7.2 | 9 (12-16 23:25Z) |
| ap-south-1 aps1-az1 | 227 | 9% | 1.8 | 1 (12-16 05:52Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 171 | 15% | 2.1 | 1 (12-16 23:25Z) |
| ap-southeast-2 apse2-az2 | 99 | 0% | 1.0 | 1 (12-16 17:02Z) |
| ap-southeast-3 apse3-az1 | 119 | 0% | 1.0 | 1 (12-14 13:53Z) |
| ap-southeast-3 apse3-az3 | 409 | 42% | 4.5 | 1 (12-16 23:25Z) |
| us-east-1 use1-az1 | 145 | 0% | 1.0 | 1 (12-16 17:02Z) |
| us-east-1 use1-az2 | 173 | 2% | 1.3 | 1 (12-13 23:42Z) |
| us-east-1 use1-az4 | 258 | 15% | 2.5 | 1 (12-16 17:02Z) |
| us-east-1 use1-az5 | 204 | 23% | 2.9 | 1 (12-16 23:25Z) |
| us-east-1 use1-az6 | 189 | 16% | 2.5 | 1 (12-15 11:21Z) |
| us-east-2 use2-az1 | 298 | 42% | 4.5 | 1 (12-16 17:02Z) |
| us-east-2 use2-az2 | 335 | 51% | 5.3 | 1 (12-15 11:21Z) |
| us-east-2 use2-az3 | 358 | 49% | 5.2 | 1 (12-16 23:25Z) |
| us-west-2 usw2-az1 | 239 | 32% | 3.8 | 2 (12-16 05:52Z) |
| us-west-2 usw2-az2 | 168 | 15% | 2.4 | 1 (12-16 23:25Z) |
| us-west-2 usw2-az3 | 286 | 22% | 3.0 | 1 (12-16 17:02Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 683 | 78% | 7.7 | 9 (12-16 23:25Z) |
| ap-northeast-1 | 683 | 74% | 7.2 | 9 (12-16 23:25Z) |
| ap-northeast-2 | 683 | 100% | 9.0 | 9 (12-16 23:25Z) |
| ap-south-1 | 683 | 54% | 5.6 | 1 (12-16 23:25Z) |
| ap-southeast-2 | 683 | 37% | 4.3 | 1 (12-16 23:25Z) |
| ap-southeast-3 | 683 | 27% | 3.2 | 1 (12-16 23:25Z) |
| us-east-1 | 683 | 78% | 6.9 | 9 (12-16 23:25Z) |
| us-east-2 | 683 | 71% | 6.9 | 5 (12-16 23:25Z) |
| us-west-2 | 683 | 59% | 6.1 | 7 (12-16 23:25Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222599999999999993299919999999191999393999999199
ap-northeast-2   999999999999999999999999999999999999999999999699
ap-south-1       111111111119911111111114111111912141111111911111
ap-southeast-2   119999999999999991199919999999191919191992191111
ap-southeast-3   111188999986899996118114183799151151111111111111
us-east-1        999999999999998899968896899999999649648799996589
us-east-2        999999999999998888788899999999999999959999999985
us-west-2        939498898494655665545486859999984997699999999997
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 460 | 88% | 8.3 | 9 (12-16 23:25Z) |
| ap-east-1 ape1-az2 | 401 | 90% | 8.4 | 9 (12-16 23:25Z) |
| ap-east-1 ape1-az3 | 434 | 90% | 8.4 | 9 (12-16 23:25Z) |
| ap-northeast-1 apne1-az1 | 272 | 96% | 8.7 | 9 (12-16 17:02Z) |
| ap-northeast-1 apne1-az2 | 268 | 90% | 8.4 | 9 (12-16 23:25Z) |
| ap-northeast-1 apne1-az4 | 348 | 99% | 8.9 | 9 (12-16 17:02Z) |
| ap-northeast-2 apne2-az1 | 523 | 100% | 9.0 | 8 (12-16 23:25Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 542 | 100% | 9.0 | 5 (12-16 23:25Z) |
| ap-northeast-2 apne2-az4 | 431 | 89% | 8.3 | 9 (12-16 23:25Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 138 | 93% | 8.5 | 9 (12-14 13:53Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 122 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 164 | 99% | 8.9 | 6 (12-16 23:25Z) |
| us-east-1 use1-az4 | 193 | 91% | 8.4 | 9 (12-13 07:29Z) |
| us-east-1 use1-az5 | 140 | 99% | 8.9 | 9 (12-13 07:29Z) |
| us-east-1 use1-az6 | 185 | 94% | 8.6 | 2 (12-10 01:27Z) |
| us-east-2 use2-az1 | 251 | 98% | 8.9 | 2 (12-16 23:25Z) |
| us-east-2 use2-az2 | 270 | 99% | 8.9 | 9 (12-16 05:52Z) |
| us-east-2 use2-az3 | 296 | 97% | 8.8 | 2 (12-16 23:25Z) |
| us-west-2 usw2-az1 | 160 | 98% | 8.9 | 9 (12-16 17:02Z) |
| us-west-2 usw2-az2 | 132 | 92% | 8.5 | 9 (12-16 05:52Z) |
| us-west-2 usw2-az3 | 200 | 91% | 8.4 | 9 (12-16 17:02Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.721400 | 2026-12-16T23:25:11Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-16T23:25:11Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.731300 | 2026-12-16T23:25:11Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-16T23:25:11Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.607200 | 2026-12-16T23:25:11Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-16T23:25:11Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.621300 | 2026-12-16T23:25:11Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-16T23:25:11Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.612500 | 2026-12-16T23:25:11Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-16T23:25:11Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.688600 | 2026-12-16T23:25:11Z |
| ap-south-1 | ap-south-1a | Windows | 0.323200 | 2026-12-16T23:25:11Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.808100 | 2026-12-16T23:25:11Z |
| ap-south-1 | ap-south-1b | Windows | 0.363800 | 2026-12-16T23:25:11Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.642700 | 2026-12-16T23:25:11Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.422600 | 2026-12-16T23:25:11Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.654100 | 2026-12-16T23:25:11Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.415500 | 2026-12-16T23:25:11Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.702400 | 2026-12-16T23:25:11Z |
| us-east-1 | us-east-1a | Windows | 0.302600 | 2026-12-16T23:25:11Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.953700 | 2026-12-16T23:25:11Z |
| us-east-1 | us-east-1b | Windows | 0.336000 | 2026-12-16T23:25:11Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.850900 | 2026-12-16T23:25:11Z |
| us-east-1 | us-east-1c | Windows | 0.298500 | 2026-12-16T23:25:11Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.764900 | 2026-12-16T23:25:11Z |
| us-east-1 | us-east-1d | Windows | 0.289900 | 2026-12-16T23:25:11Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.926900 | 2026-12-16T23:25:11Z |
| us-east-1 | us-east-1f | Windows | 0.290900 | 2026-12-16T23:25:11Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.652200 | 2026-12-16T23:25:11Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-16T23:25:11Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.548300 | 2026-12-16T23:25:11Z |
| us-east-2 | us-east-2b | Windows | 0.637300 | 2026-12-16T23:25:11Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.540100 | 2026-12-16T23:25:11Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-16T23:25:11Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.597600 | 2026-12-16T23:25:11Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-16T23:25:11Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.763000 | 2026-12-16T23:25:11Z |
| us-west-2 | us-west-2b | Windows | 0.308700 | 2026-12-16T23:25:11Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.503600 | 2026-12-16T23:25:11Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-16T23:25:11Z |
