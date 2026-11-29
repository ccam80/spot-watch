# Spot placement score log

Generated 2026-11-29 19:11 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 624 | 48% | 5.1 | 9 (11-29 19:11Z) |
| ap-northeast-1 | 624 | 21% | 3.1 | 9 (11-29 19:11Z) |
| ap-northeast-2 | 624 | 69% | 7.0 | 9 (11-29 19:11Z) |
| ap-south-1 | 624 | 5% | 1.8 | 9 (11-29 19:11Z) |
| ap-southeast-2 | 624 | 4% | 1.3 | 8 (11-29 19:11Z) |
| ap-southeast-3 | 624 | 25% | 3.2 | 8 (11-29 19:11Z) |
| us-east-1 | 624 | 14% | 2.9 | 8 (11-29 19:11Z) |
| us-east-2 | 624 | 29% | 3.5 | 9 (11-29 19:11Z) |
| us-west-2 | 624 | 14% | 2.5 | 9 (11-29 19:11Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111119119111111999999999999999999999999999999999
ap-northeast-1   199911111221212339999919999999999991199519999999
ap-northeast-2   989999991111511921119999999999999999999999999999
ap-south-1       111111111111111111121119989999999991111111139999
ap-southeast-2   112111111111111255911324758616459998999999961898
ap-southeast-3   111111111311113866878326888999844883689989989878
us-east-1        433333344433342334524444432233323322533999698438
us-east-2        111111111111111422722222222222321891399821111299
us-west-2        339799799991129999999111399199999999999999992119
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 7 | 4 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 3 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 8 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 3 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 2 | 5 | 5 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 187 | 5% | 1.5 | 1 (11-28 18:15Z) |
| ap-east-1 ape1-az2 | 439 | 68% | 6.7 | 9 (11-29 18:16Z) |
| ap-northeast-1 apne1-az1 | 164 | 13% | 2.2 | 8 (11-29 16:14Z) |
| ap-northeast-1 apne1-az4 | 305 | 35% | 4.1 | 9 (11-29 19:11Z) |
| ap-northeast-2 apne2-az1 | 497 | 64% | 6.7 | 9 (11-29 19:11Z) |
| ap-northeast-2 apne2-az3 | 561 | 69% | 6.9 | 9 (11-29 19:11Z) |
| ap-northeast-2 apne2-az4 | 589 | 71% | 7.2 | 9 (11-29 19:11Z) |
| ap-south-1 aps1-az1 | 199 | 9% | 1.8 | 9 (11-29 19:11Z) |
| ap-south-1 aps1-az3 | 182 | 13% | 2.6 | 9 (11-29 18:16Z) |
| ap-southeast-2 apse2-az1 | 152 | 15% | 2.2 | 9 (11-29 18:16Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 112 | 0% | 1.0 | 1 (11-28 18:15Z) |
| ap-southeast-3 apse3-az3 | 373 | 39% | 4.4 | 7 (11-29 18:16Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 159 | 3% | 1.3 | 1 (11-29 07:14Z) |
| us-east-1 use1-az4 | 227 | 17% | 2.7 | 2 (11-29 16:14Z) |
| us-east-1 use1-az5 | 196 | 23% | 3.0 | 7 (11-29 15:12Z) |
| us-east-1 use1-az6 | 165 | 19% | 2.7 | 1 (11-29 07:14Z) |
| us-east-2 use2-az1 | 254 | 41% | 4.5 | 9 (11-29 19:11Z) |
| us-east-2 use2-az2 | 304 | 49% | 5.1 | 9 (11-29 19:11Z) |
| us-east-2 use2-az3 | 323 | 47% | 5.1 | 9 (11-29 19:11Z) |
| us-west-2 usw2-az1 | 218 | 32% | 3.8 | 9 (11-29 19:11Z) |
| us-west-2 usw2-az2 | 151 | 17% | 2.5 | 9 (11-29 12:19Z) |
| us-west-2 usw2-az3 | 256 | 23% | 3.1 | 9 (11-29 19:11Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 624 | 75% | 7.5 | 9 (11-29 19:11Z) |
| ap-northeast-1 | 624 | 75% | 7.2 | 9 (11-29 19:11Z) |
| ap-northeast-2 | 624 | 100% | 9.0 | 9 (11-29 19:11Z) |
| ap-south-1 | 624 | 58% | 5.9 | 9 (11-29 19:11Z) |
| ap-southeast-2 | 624 | 34% | 4.1 | 9 (11-29 19:11Z) |
| ap-southeast-3 | 624 | 25% | 3.2 | 8 (11-29 19:11Z) |
| us-east-1 | 624 | 76% | 6.8 | 9 (11-29 19:11Z) |
| us-east-2 | 624 | 69% | 6.7 | 9 (11-29 19:11Z) |
| us-west-2 | 624 | 56% | 6.0 | 9 (11-29 19:11Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999999991968111111241399999999999992299911399999
ap-southeast-2   999999999999999999999999999999999999999999999999
ap-southeast-3   111111111311113866878326888999844883689989989878
us-east-1        887878999999999999999999999999999999999999999999
us-east-2        122211129999999999999999555999857999999999999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 6 | 6 | 5 | 4 | 3 | 3 | 4 | 4 | 3 | 5 | 4 | 5 | 5 | 6 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 6 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 6 | 6 | 5 | 7 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 5 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 410 | 87% | 8.2 | 9 (11-29 17:12Z) |
| ap-east-1 ape1-az2 | 360 | 89% | 8.3 | 9 (11-29 19:11Z) |
| ap-east-1 ape1-az3 | 394 | 89% | 8.3 | 9 (11-29 19:11Z) |
| ap-northeast-1 apne1-az1 | 249 | 96% | 8.7 | 9 (11-29 16:14Z) |
| ap-northeast-1 apne1-az2 | 236 | 89% | 8.3 | 9 (11-29 19:11Z) |
| ap-northeast-1 apne1-az4 | 325 | 99% | 8.9 | 9 (11-29 12:19Z) |
| ap-northeast-2 apne2-az1 | 486 | 100% | 9.0 | 9 (11-29 19:11Z) |
| ap-northeast-2 apne2-az2 | 134 | 88% | 8.2 | 9 (11-29 18:16Z) |
| ap-northeast-2 apne2-az3 | 514 | 100% | 9.0 | 9 (11-29 19:11Z) |
| ap-northeast-2 apne2-az4 | 396 | 88% | 8.3 | 9 (11-29 18:16Z) |
| ap-south-1 aps1-az1 | 195 | 89% | 8.3 | 9 (11-29 16:14Z) |
| ap-south-1 aps1-az2 | 197 | 81% | 7.8 | 9 (11-29 18:16Z) |
| ap-south-1 aps1-az3 | 222 | 91% | 8.4 | 9 (11-29 19:11Z) |
| ap-southeast-2 apse2-az1 | 106 | 91% | 8.4 | 9 (11-29 18:16Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 116 | 88% | 8.2 | 9 (11-29 19:11Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 149 | 99% | 9.0 | 9 (11-29 17:12Z) |
| us-east-1 use1-az4 | 179 | 91% | 8.4 | 9 (11-29 16:14Z) |
| us-east-1 use1-az5 | 126 | 98% | 8.9 | 9 (11-29 17:12Z) |
| us-east-1 use1-az6 | 165 | 94% | 8.6 | 9 (11-29 14:13Z) |
| us-east-2 use2-az1 | 222 | 99% | 8.9 | 9 (11-29 18:16Z) |
| us-east-2 use2-az2 | 236 | 99% | 8.9 | 9 (11-29 19:11Z) |
| us-east-2 use2-az3 | 269 | 97% | 8.8 | 9 (11-29 18:16Z) |
| us-west-2 usw2-az1 | 133 | 98% | 8.9 | 9 (11-29 19:11Z) |
| us-west-2 usw2-az2 | 123 | 93% | 8.5 | 9 (11-29 12:19Z) |
| us-west-2 usw2-az3 | 179 | 90% | 8.3 | 9 (11-29 19:11Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.718000 | 2026-11-29T19:11:48Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-29T19:11:48Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.732500 | 2026-11-29T19:11:48Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-29T19:11:48Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.631600 | 2026-11-29T19:11:48Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-29T19:11:48Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.638200 | 2026-11-29T19:11:48Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-29T19:11:48Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.628300 | 2026-11-29T19:11:48Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-29T19:11:48Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.693500 | 2026-11-29T19:11:48Z |
| ap-south-1 | ap-south-1a | Windows | 0.375400 | 2026-11-29T19:11:48Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.673800 | 2026-11-29T19:11:48Z |
| ap-south-1 | ap-south-1b | Windows | 0.390300 | 2026-11-29T19:11:48Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.710200 | 2026-11-29T19:11:48Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.491200 | 2026-11-29T19:11:48Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.589200 | 2026-11-29T19:11:48Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.511400 | 2026-11-29T19:11:48Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.778800 | 2026-11-29T19:11:48Z |
| us-east-1 | us-east-1a | Windows | 0.287700 | 2026-11-29T19:11:48Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.933400 | 2026-11-29T19:11:48Z |
| us-east-1 | us-east-1b | Windows | 0.363100 | 2026-11-29T19:11:48Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.903600 | 2026-11-29T19:11:48Z |
| us-east-1 | us-east-1c | Windows | 0.289200 | 2026-11-29T19:11:48Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.887500 | 2026-11-29T19:11:48Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-29T19:11:48Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.897300 | 2026-11-29T19:11:48Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-29T19:11:48Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.548600 | 2026-11-29T19:11:48Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-29T19:11:48Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.558400 | 2026-11-29T19:11:48Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-29T19:11:48Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.551100 | 2026-11-29T19:11:48Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-29T19:11:48Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.641700 | 2026-11-29T19:11:48Z |
| us-west-2 | us-west-2a | Windows | 0.291500 | 2026-11-29T19:11:48Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.875200 | 2026-11-29T19:11:48Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-29T19:11:48Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.546000 | 2026-11-29T19:11:48Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-29T19:11:48Z |
