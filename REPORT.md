# Spot placement score log

Generated 2026-11-30 13:17 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 642 | 48% | 5.1 | 9 (11-30 13:17Z) |
| ap-northeast-1 | 642 | 21% | 3.1 | 1 (11-30 13:17Z) |
| ap-northeast-2 | 642 | 68% | 6.9 | 1 (11-30 13:17Z) |
| ap-south-1 | 642 | 6% | 1.9 | 1 (11-30 13:17Z) |
| ap-southeast-2 | 642 | 5% | 1.3 | 1 (11-30 13:17Z) |
| ap-southeast-3 | 642 | 25% | 3.2 | 9 (11-30 13:17Z) |
| us-east-1 | 642 | 14% | 2.9 | 4 (11-30 13:17Z) |
| us-east-2 | 642 | 30% | 3.6 | 2 (11-30 13:17Z) |
| us-west-2 | 642 | 14% | 2.5 | 4 (11-30 13:17Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999992111111999999
ap-northeast-1   999919999999999991199519999999999311111111111111
ap-northeast-2   119999999999999999999999999999999992111111991691
ap-south-1       121119989999999991111111139999989999111111111111
ap-southeast-2   911324758616459998999999961898861111111111111111
ap-southeast-3   878326888999844883689989989878988831111111111889
us-east-1        524444432233323322533999698438223235544433233334
us-east-2        722222222222321891399821111299999999999999991492
us-west-2        999111399199999999999999992119699124999111111144
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 3 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 190 | 5% | 1.5 | 1 (11-30 11:15Z) |
| ap-east-1 ape1-az2 | 449 | 69% | 6.8 | 9 (11-30 13:17Z) |
| ap-northeast-1 apne1-az1 | 171 | 13% | 2.2 | 1 (11-30 10:16Z) |
| ap-northeast-1 apne1-az4 | 309 | 35% | 4.1 | 1 (11-30 05:17Z) |
| ap-northeast-2 apne2-az1 | 505 | 65% | 6.7 | 1 (11-30 10:16Z) |
| ap-northeast-2 apne2-az3 | 571 | 69% | 6.9 | 1 (11-30 13:17Z) |
| ap-northeast-2 apne2-az4 | 602 | 71% | 7.2 | 8 (11-30 12:21Z) |
| ap-south-1 aps1-az1 | 209 | 10% | 1.9 | 1 (11-30 13:17Z) |
| ap-south-1 aps1-az3 | 187 | 14% | 2.7 | 1 (11-30 05:17Z) |
| ap-southeast-2 apse2-az1 | 159 | 14% | 2.1 | 1 (11-30 10:16Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 114 | 0% | 1.0 | 1 (11-30 10:16Z) |
| ap-southeast-3 apse3-az3 | 381 | 40% | 4.4 | 9 (11-30 13:17Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 162 | 2% | 1.3 | 1 (11-30 11:15Z) |
| us-east-1 use1-az4 | 238 | 16% | 2.6 | 2 (11-30 13:17Z) |
| us-east-1 use1-az5 | 199 | 23% | 2.9 | 1 (11-30 10:16Z) |
| us-east-1 use1-az6 | 171 | 18% | 2.6 | 1 (11-30 13:17Z) |
| us-east-2 use2-az1 | 269 | 43% | 4.6 | 1 (11-30 13:17Z) |
| us-east-2 use2-az2 | 320 | 51% | 5.3 | 1 (11-30 13:17Z) |
| us-east-2 use2-az3 | 340 | 49% | 5.2 | 2 (11-30 12:21Z) |
| us-west-2 usw2-az1 | 225 | 33% | 3.9 | 3 (11-30 13:17Z) |
| us-west-2 usw2-az2 | 156 | 17% | 2.5 | 1 (11-30 10:16Z) |
| us-west-2 usw2-az3 | 266 | 24% | 3.1 | 1 (11-30 13:17Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 642 | 76% | 7.6 | 9 (11-30 13:17Z) |
| ap-northeast-1 | 642 | 74% | 7.1 | 9 (11-30 13:17Z) |
| ap-northeast-2 | 642 | 100% | 9.0 | 9 (11-30 13:17Z) |
| ap-south-1 | 642 | 57% | 5.9 | 1 (11-30 13:17Z) |
| ap-southeast-2 | 642 | 35% | 4.2 | 9 (11-30 13:17Z) |
| ap-southeast-3 | 642 | 25% | 3.2 | 9 (11-30 13:17Z) |
| us-east-1 | 642 | 76% | 6.9 | 9 (11-30 13:17Z) |
| us-east-2 | 642 | 69% | 6.8 | 9 (11-30 13:17Z) |
| us-west-2 | 642 | 57% | 6.0 | 8 (11-30 13:17Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999991111222225999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       241399999999999992299911399999999999991111111111
ap-southeast-2   999999999999999999999999999999999999111111199999
ap-southeast-3   878326888999844883689989989878988831111111111889
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999555999857999999999999999999999999999999999
us-west-2        999999999999999999999999999999999999999999394988
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 6 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 4 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 423 | 87% | 8.2 | 9 (11-30 13:17Z) |
| ap-east-1 ape1-az2 | 372 | 89% | 8.3 | 9 (11-30 13:17Z) |
| ap-east-1 ape1-az3 | 406 | 89% | 8.3 | 9 (11-30 11:15Z) |
| ap-northeast-1 apne1-az1 | 252 | 96% | 8.7 | 9 (11-29 23:12Z) |
| ap-northeast-1 apne1-az2 | 241 | 89% | 8.3 | 9 (11-30 13:17Z) |
| ap-northeast-1 apne1-az4 | 328 | 99% | 8.9 | 9 (11-30 13:17Z) |
| ap-northeast-2 apne2-az1 | 495 | 100% | 9.0 | 9 (11-30 13:17Z) |
| ap-northeast-2 apne2-az2 | 137 | 88% | 8.2 | 9 (11-30 08:22Z) |
| ap-northeast-2 apne2-az3 | 518 | 100% | 9.0 | 9 (11-30 12:21Z) |
| ap-northeast-2 apne2-az4 | 405 | 88% | 8.3 | 9 (11-30 13:17Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 226 | 91% | 8.4 | 9 (11-30 03:19Z) |
| ap-southeast-2 apse2-az1 | 114 | 91% | 8.4 | 9 (11-30 13:17Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 117 | 88% | 8.2 | 9 (11-30 12:21Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 157 | 99% | 9.0 | 9 (11-30 13:17Z) |
| us-east-1 use1-az4 | 187 | 91% | 8.4 | 9 (11-30 11:15Z) |
| us-east-1 use1-az5 | 134 | 99% | 8.9 | 9 (11-30 12:21Z) |
| us-east-1 use1-az6 | 174 | 94% | 8.6 | 9 (11-30 10:16Z) |
| us-east-2 use2-az1 | 234 | 99% | 8.9 | 9 (11-30 12:21Z) |
| us-east-2 use2-az2 | 249 | 99% | 8.9 | 9 (11-30 13:17Z) |
| us-east-2 use2-az3 | 278 | 97% | 8.8 | 9 (11-30 13:17Z) |
| us-west-2 usw2-az1 | 143 | 99% | 8.9 | 9 (11-30 11:15Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 188 | 90% | 8.3 | 9 (11-30 11:15Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.718000 | 2026-11-30T13:17:19Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-30T13:17:19Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.723400 | 2026-11-30T13:17:19Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-30T13:17:19Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.633300 | 2026-11-30T13:17:19Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-30T13:17:19Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.634000 | 2026-11-30T13:17:19Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-30T13:17:19Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.624600 | 2026-11-30T13:17:19Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-30T13:17:19Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.660000 | 2026-11-30T13:17:19Z |
| ap-south-1 | ap-south-1a | Windows | 0.370200 | 2026-11-30T13:17:19Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.670200 | 2026-11-30T13:17:19Z |
| ap-south-1 | ap-south-1b | Windows | 0.386100 | 2026-11-30T13:17:19Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.702700 | 2026-11-30T13:17:19Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.490600 | 2026-11-30T13:17:19Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.599500 | 2026-11-30T13:17:19Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.506500 | 2026-11-30T13:17:19Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.773000 | 2026-11-30T13:17:19Z |
| us-east-1 | us-east-1a | Windows | 0.291400 | 2026-11-30T13:17:19Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.937900 | 2026-11-30T13:17:19Z |
| us-east-1 | us-east-1b | Windows | 0.366600 | 2026-11-30T13:17:19Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.904900 | 2026-11-30T13:17:19Z |
| us-east-1 | us-east-1c | Windows | 0.294300 | 2026-11-30T13:17:19Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.900800 | 2026-11-30T13:17:19Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-30T13:17:19Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.902400 | 2026-11-30T13:17:19Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-30T13:17:19Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.549800 | 2026-11-30T13:17:19Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-30T13:17:19Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.559800 | 2026-11-30T13:17:19Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-30T13:17:19Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.551700 | 2026-11-30T13:17:19Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-30T13:17:19Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.610200 | 2026-11-30T13:17:19Z |
| us-west-2 | us-west-2a | Windows | 0.287900 | 2026-11-30T13:17:19Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.852000 | 2026-11-30T13:17:19Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-30T13:17:19Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.528000 | 2026-11-30T13:17:19Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-30T13:17:19Z |
