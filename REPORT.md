# Spot placement score log

Generated 2026-12-01 01:28 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 654 | 49% | 5.2 | 9 (12-01 01:28Z) |
| ap-northeast-1 | 654 | 22% | 3.1 | 1 (12-01 01:28Z) |
| ap-northeast-2 | 654 | 69% | 6.9 | 9 (12-01 01:28Z) |
| ap-south-1 | 654 | 6% | 1.9 | 1 (12-01 01:28Z) |
| ap-southeast-2 | 654 | 5% | 1.3 | 1 (12-01 01:28Z) |
| ap-southeast-3 | 654 | 27% | 3.3 | 1 (12-01 01:28Z) |
| us-east-1 | 654 | 13% | 2.9 | 1 (12-01 01:28Z) |
| us-east-2 | 654 | 30% | 3.6 | 1 (12-01 01:28Z) |
| us-west-2 | 654 | 14% | 2.5 | 2 (12-01 01:28Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999992111111999999999999991129
ap-northeast-1   999991199519999999999311111111111111993399912211
ap-northeast-2   999999999999999999999992111111991691199999999199
ap-south-1       999991111111139999989999111111111111111122111111
ap-southeast-2   459998999999961898861111111111111111111465131111
ap-southeast-3   844883689989989878988831111111111889999868999961
us-east-1        323322533999698438223235544433233334243233311111
us-east-2        321891399821111299999999999999991492232223222211
us-west-2        999999999999992119699124999111111144221112123312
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
| ap-east-1 ape1-az2 | 460 | 69% | 6.8 | 9 (12-01 01:28Z) |
| ap-northeast-1 apne1-az1 | 177 | 12% | 2.1 | 1 (12-01 01:28Z) |
| ap-northeast-1 apne1-az4 | 315 | 36% | 4.2 | 1 (11-30 21:14Z) |
| ap-northeast-2 apne2-az1 | 515 | 65% | 6.7 | 2 (12-01 01:28Z) |
| ap-northeast-2 apne2-az3 | 581 | 68% | 6.9 | 1 (12-01 00:50Z) |
| ap-northeast-2 apne2-az4 | 613 | 71% | 7.2 | 9 (12-01 01:28Z) |
| ap-south-1 aps1-az1 | 214 | 10% | 1.9 | 1 (11-30 22:15Z) |
| ap-south-1 aps1-az3 | 188 | 14% | 2.7 | 1 (11-30 23:13Z) |
| ap-southeast-2 apse2-az1 | 165 | 15% | 2.2 | 1 (12-01 01:28Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 115 | 0% | 1.0 | 1 (12-01 01:28Z) |
| ap-southeast-3 apse3-az3 | 393 | 42% | 4.5 | 1 (12-01 01:28Z) |
| us-east-1 use1-az1 | 138 | 0% | 1.0 | 1 (12-01 00:50Z) |
| us-east-1 use1-az2 | 163 | 2% | 1.3 | 1 (11-30 23:13Z) |
| us-east-1 use1-az4 | 243 | 16% | 2.6 | 1 (12-01 00:50Z) |
| us-east-1 use1-az5 | 200 | 23% | 2.9 | 1 (12-01 01:28Z) |
| us-east-1 use1-az6 | 177 | 18% | 2.6 | 1 (11-30 22:15Z) |
| us-east-2 use2-az1 | 278 | 42% | 4.5 | 1 (12-01 00:50Z) |
| us-east-2 use2-az2 | 322 | 51% | 5.3 | 1 (11-30 22:15Z) |
| us-east-2 use2-az3 | 342 | 49% | 5.2 | 1 (12-01 01:28Z) |
| us-west-2 usw2-az1 | 226 | 33% | 3.9 | 1 (11-30 21:14Z) |
| us-west-2 usw2-az2 | 160 | 16% | 2.4 | 1 (12-01 01:28Z) |
| us-west-2 usw2-az3 | 272 | 23% | 3.1 | 1 (11-30 23:13Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 654 | 77% | 7.6 | 9 (12-01 01:28Z) |
| ap-northeast-1 | 654 | 74% | 7.1 | 2 (12-01 01:28Z) |
| ap-northeast-2 | 654 | 100% | 9.0 | 9 (12-01 01:28Z) |
| ap-south-1 | 654 | 57% | 5.8 | 1 (12-01 01:28Z) |
| ap-southeast-2 | 654 | 36% | 4.2 | 1 (12-01 01:28Z) |
| ap-southeast-3 | 654 | 27% | 3.3 | 1 (12-01 01:28Z) |
| us-east-1 | 654 | 77% | 6.9 | 9 (12-01 01:28Z) |
| us-east-2 | 654 | 70% | 6.8 | 7 (12-01 01:28Z) |
| us-west-2 | 654 | 57% | 6.0 | 5 (12-01 01:28Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999991111222225999999999999932
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999992299911399999999999991111111111111199111111
ap-southeast-2   999999999999999999999999111111199999999999999911
ap-southeast-3   844883689989989878988831111111111889999868999961
us-east-1        999999999999999999999999999999999999999999988999
us-east-2        857999999999999999999999999999999999999999988887
us-west-2        999999999999999999999999999999394988984946556655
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
| ap-east-1 ape1-az1 | 435 | 88% | 8.3 | 9 (12-01 01:28Z) |
| ap-east-1 ape1-az2 | 380 | 89% | 8.4 | 9 (12-01 01:28Z) |
| ap-east-1 ape1-az3 | 416 | 89% | 8.4 | 9 (12-01 01:28Z) |
| ap-northeast-1 apne1-az1 | 260 | 96% | 8.7 | 9 (11-30 23:13Z) |
| ap-northeast-1 apne1-az2 | 251 | 89% | 8.3 | 9 (11-30 23:13Z) |
| ap-northeast-1 apne1-az4 | 335 | 99% | 8.9 | 9 (11-30 23:13Z) |
| ap-northeast-2 apne2-az1 | 505 | 100% | 9.0 | 9 (12-01 01:28Z) |
| ap-northeast-2 apne2-az2 | 142 | 89% | 8.3 | 9 (11-30 22:15Z) |
| ap-northeast-2 apne2-az3 | 526 | 100% | 9.0 | 9 (12-01 01:28Z) |
| ap-northeast-2 apne2-az4 | 410 | 89% | 8.3 | 9 (12-01 01:28Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 122 | 92% | 8.5 | 9 (11-30 23:13Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 118 | 88% | 8.3 | 9 (11-30 16:16Z) |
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
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714700 | 2026-12-01T01:28:30Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-01T01:28:30Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.720900 | 2026-12-01T01:28:30Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-01T01:28:30Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.631700 | 2026-12-01T01:28:30Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-01T01:28:30Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.624500 | 2026-12-01T01:28:30Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-01T01:28:30Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.619700 | 2026-12-01T01:28:30Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-01T01:28:30Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.644700 | 2026-12-01T01:28:30Z |
| ap-south-1 | ap-south-1a | Windows | 0.364600 | 2026-12-01T01:28:30Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.657800 | 2026-12-01T01:28:30Z |
| ap-south-1 | ap-south-1b | Windows | 0.383000 | 2026-12-01T01:28:30Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.698200 | 2026-12-01T01:28:30Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.487500 | 2026-12-01T01:28:30Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.604600 | 2026-12-01T01:28:30Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.502100 | 2026-12-01T01:28:30Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.772400 | 2026-12-01T01:28:30Z |
| us-east-1 | us-east-1a | Windows | 0.292800 | 2026-12-01T01:28:30Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.948600 | 2026-12-01T01:28:30Z |
| us-east-1 | us-east-1b | Windows | 0.372700 | 2026-12-01T01:28:30Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.911600 | 2026-12-01T01:28:30Z |
| us-east-1 | us-east-1c | Windows | 0.296000 | 2026-12-01T01:28:30Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.915500 | 2026-12-01T01:28:30Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-12-01T01:28:30Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.921700 | 2026-12-01T01:28:30Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-12-01T01:28:30Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.555400 | 2026-12-01T01:28:30Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-01T01:28:30Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.562400 | 2026-12-01T01:28:30Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-12-01T01:28:30Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.556700 | 2026-12-01T01:28:30Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-01T01:28:30Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.593800 | 2026-12-01T01:28:30Z |
| us-west-2 | us-west-2a | Windows | 0.287000 | 2026-12-01T01:28:30Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.843600 | 2026-12-01T01:28:30Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-12-01T01:28:30Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.524300 | 2026-12-01T01:28:30Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-01T01:28:30Z |
