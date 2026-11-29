# Spot placement score log

Generated 2026-11-29 16:14 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 621 | 48% | 5.1 | 9 (11-29 16:14Z) |
| ap-northeast-1 | 621 | 21% | 3.1 | 9 (11-29 16:14Z) |
| ap-northeast-2 | 621 | 69% | 7.0 | 9 (11-29 16:14Z) |
| ap-south-1 | 621 | 5% | 1.8 | 9 (11-29 16:14Z) |
| ap-southeast-2 | 621 | 4% | 1.3 | 1 (11-29 16:14Z) |
| ap-southeast-3 | 621 | 25% | 3.1 | 9 (11-29 16:14Z) |
| us-east-1 | 621 | 14% | 2.9 | 8 (11-29 16:14Z) |
| us-east-2 | 621 | 28% | 3.5 | 1 (11-29 16:14Z) |
| us-west-2 | 621 | 14% | 2.5 | 2 (11-29 16:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111119119111111999999999999999999999999999999
ap-northeast-1   116199911111221212339999919999999999991199519999
ap-northeast-2   199989999991111511921119999999999999999999999999
ap-south-1       211111111111111111111121119989999999991111111139
ap-southeast-2   111112111111111111255911324758616459998999999961
ap-southeast-3   111111111111311113866878326888999844883689989989
us-east-1        433433333344433342334524444432233323322533999698
us-east-2        111111111111111111422722222222222321891399821111
us-west-2        133339799799991129999999111399199999999999999992
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 7 | 4 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 3 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 8 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 2 | 5 | 5 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 187 | 5% | 1.5 | 1 (11-28 18:15Z) |
| ap-east-1 ape1-az2 | 437 | 68% | 6.7 | 9 (11-29 16:14Z) |
| ap-northeast-1 apne1-az1 | 164 | 13% | 2.2 | 8 (11-29 16:14Z) |
| ap-northeast-1 apne1-az4 | 302 | 34% | 4.0 | 9 (11-29 16:14Z) |
| ap-northeast-2 apne2-az1 | 495 | 64% | 6.7 | 9 (11-29 08:17Z) |
| ap-northeast-2 apne2-az3 | 558 | 69% | 6.9 | 9 (11-29 16:14Z) |
| ap-northeast-2 apne2-az4 | 586 | 71% | 7.2 | 9 (11-29 16:14Z) |
| ap-south-1 aps1-az1 | 196 | 7% | 1.7 | 2 (11-29 16:14Z) |
| ap-south-1 aps1-az3 | 180 | 12% | 2.5 | 8 (11-29 16:14Z) |
| ap-southeast-2 apse2-az1 | 150 | 14% | 2.1 | 6 (11-29 15:12Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 112 | 0% | 1.0 | 1 (11-28 18:15Z) |
| ap-southeast-3 apse3-az3 | 371 | 39% | 4.4 | 9 (11-29 16:14Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 159 | 3% | 1.3 | 1 (11-29 07:14Z) |
| us-east-1 use1-az4 | 227 | 17% | 2.7 | 2 (11-29 16:14Z) |
| us-east-1 use1-az5 | 196 | 23% | 3.0 | 7 (11-29 15:12Z) |
| us-east-1 use1-az6 | 165 | 19% | 2.7 | 1 (11-29 07:14Z) |
| us-east-2 use2-az1 | 253 | 41% | 4.5 | 1 (11-28 15:12Z) |
| us-east-2 use2-az2 | 302 | 49% | 5.1 | 9 (11-29 10:13Z) |
| us-east-2 use2-az3 | 321 | 47% | 5.0 | 4 (11-29 10:13Z) |
| us-west-2 usw2-az1 | 217 | 32% | 3.8 | 9 (11-29 15:12Z) |
| us-west-2 usw2-az2 | 151 | 17% | 2.5 | 9 (11-29 12:19Z) |
| us-west-2 usw2-az3 | 254 | 23% | 3.1 | 1 (11-29 16:14Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 621 | 75% | 7.5 | 9 (11-29 16:14Z) |
| ap-northeast-1 | 621 | 75% | 7.2 | 9 (11-29 16:14Z) |
| ap-northeast-2 | 621 | 100% | 9.0 | 9 (11-29 16:14Z) |
| ap-south-1 | 621 | 57% | 5.9 | 9 (11-29 16:14Z) |
| ap-southeast-2 | 621 | 34% | 4.1 | 9 (11-29 16:14Z) |
| ap-southeast-3 | 621 | 25% | 3.1 | 9 (11-29 16:14Z) |
| us-east-1 | 621 | 76% | 6.8 | 9 (11-29 16:14Z) |
| us-east-2 | 621 | 68% | 6.7 | 9 (11-29 16:14Z) |
| us-west-2 | 621 | 56% | 5.9 | 9 (11-29 16:14Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   299999999999999999999999999999999999999999999999
ap-northeast-2   299999999999999999999999999999999999999999999999
ap-south-1       299999999991968111111241399999999999992299911399
ap-southeast-2   199999999999999999999999999999999999999999999999
ap-southeast-3   111111111111311113866878326888999844883689989989
us-east-1        877887878999999999999999999999999999999999999999
us-east-2        922122211129999999999999999555999857999999999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 6 | 6 | 5 | 4 | 3 | 3 | 4 | 4 | 3 | 5 | 4 | 5 | 5 | 5 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 6 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 5 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 6 | 6 | 5 | 7 | 7 | 8 | 7 | 7 | 7 | 6 | 5 | 5 | 6 | 6 | 5 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 409 | 87% | 8.2 | 9 (11-29 13:12Z) |
| ap-east-1 ape1-az2 | 357 | 89% | 8.3 | 9 (11-29 16:14Z) |
| ap-east-1 ape1-az3 | 393 | 89% | 8.3 | 9 (11-29 15:12Z) |
| ap-northeast-1 apne1-az1 | 249 | 96% | 8.7 | 9 (11-29 16:14Z) |
| ap-northeast-1 apne1-az2 | 234 | 88% | 8.3 | 9 (11-29 15:12Z) |
| ap-northeast-1 apne1-az4 | 325 | 99% | 8.9 | 9 (11-29 12:19Z) |
| ap-northeast-2 apne2-az1 | 485 | 100% | 9.0 | 9 (11-29 13:12Z) |
| ap-northeast-2 apne2-az2 | 133 | 88% | 8.2 | 9 (11-29 15:12Z) |
| ap-northeast-2 apne2-az3 | 511 | 100% | 9.0 | 9 (11-29 14:13Z) |
| ap-northeast-2 apne2-az4 | 395 | 88% | 8.3 | 9 (11-29 14:13Z) |
| ap-south-1 aps1-az1 | 195 | 89% | 8.3 | 9 (11-29 16:14Z) |
| ap-south-1 aps1-az2 | 196 | 81% | 7.8 | 9 (11-29 05:14Z) |
| ap-south-1 aps1-az3 | 220 | 90% | 8.4 | 9 (11-29 16:14Z) |
| ap-southeast-2 apse2-az1 | 104 | 90% | 8.4 | 9 (11-29 16:14Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 115 | 88% | 8.2 | 9 (11-29 16:14Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 148 | 99% | 9.0 | 9 (11-29 14:13Z) |
| us-east-1 use1-az4 | 179 | 91% | 8.4 | 9 (11-29 16:14Z) |
| us-east-1 use1-az5 | 125 | 98% | 8.9 | 9 (11-29 16:14Z) |
| us-east-1 use1-az6 | 165 | 94% | 8.6 | 9 (11-29 14:13Z) |
| us-east-2 use2-az1 | 220 | 99% | 8.9 | 9 (11-29 14:13Z) |
| us-east-2 use2-az2 | 235 | 99% | 8.9 | 9 (11-29 16:14Z) |
| us-east-2 use2-az3 | 268 | 97% | 8.8 | 9 (11-29 14:13Z) |
| us-west-2 usw2-az1 | 130 | 98% | 8.9 | 9 (11-29 15:12Z) |
| us-west-2 usw2-az2 | 123 | 93% | 8.5 | 9 (11-29 12:19Z) |
| us-west-2 usw2-az3 | 177 | 90% | 8.3 | 9 (11-29 16:14Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.718000 | 2026-11-29T16:14:52Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-29T16:14:52Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.732500 | 2026-11-29T16:14:52Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-29T16:14:52Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.631600 | 2026-11-29T16:14:52Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-29T16:14:52Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.632200 | 2026-11-29T16:14:52Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-29T16:14:52Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.624300 | 2026-11-29T16:14:52Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-29T16:14:52Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.693500 | 2026-11-29T16:14:52Z |
| ap-south-1 | ap-south-1a | Windows | 0.379000 | 2026-11-29T16:14:52Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.673800 | 2026-11-29T16:14:52Z |
| ap-south-1 | ap-south-1b | Windows | 0.390300 | 2026-11-29T16:14:52Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.705000 | 2026-11-29T16:14:52Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.492700 | 2026-11-29T16:14:52Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.589200 | 2026-11-29T16:14:52Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.511400 | 2026-11-29T16:14:52Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.778800 | 2026-11-29T16:14:52Z |
| us-east-1 | us-east-1a | Windows | 0.286200 | 2026-11-29T16:14:52Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.933400 | 2026-11-29T16:14:52Z |
| us-east-1 | us-east-1b | Windows | 0.360600 | 2026-11-29T16:14:52Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.899800 | 2026-11-29T16:14:52Z |
| us-east-1 | us-east-1c | Windows | 0.289200 | 2026-11-29T16:14:52Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.887500 | 2026-11-29T16:14:52Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-29T16:14:52Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.894600 | 2026-11-29T16:14:52Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-29T16:14:52Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.548600 | 2026-11-29T16:14:52Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-29T16:14:52Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.557800 | 2026-11-29T16:14:52Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-29T16:14:52Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.550900 | 2026-11-29T16:14:52Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-29T16:14:52Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.643800 | 2026-11-29T16:14:52Z |
| us-west-2 | us-west-2a | Windows | 0.291500 | 2026-11-29T16:14:52Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.890300 | 2026-11-29T16:14:52Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-29T16:14:52Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.546000 | 2026-11-29T16:14:52Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-29T16:14:52Z |
