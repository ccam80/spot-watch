# Spot placement score log

Generated 2026-11-30 04:19 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 633 | 48% | 5.1 | 1 (11-30 04:19Z) |
| ap-northeast-1 | 633 | 21% | 3.1 | 1 (11-30 04:19Z) |
| ap-northeast-2 | 633 | 69% | 7.0 | 1 (11-30 04:19Z) |
| ap-south-1 | 633 | 6% | 1.9 | 1 (11-30 04:19Z) |
| ap-southeast-2 | 633 | 5% | 1.3 | 1 (11-30 04:19Z) |
| ap-southeast-3 | 633 | 25% | 3.2 | 1 (11-30 04:19Z) |
| us-east-1 | 633 | 14% | 2.9 | 4 (11-30 04:19Z) |
| us-east-2 | 633 | 30% | 3.6 | 9 (11-30 04:19Z) |
| us-west-2 | 633 | 14% | 2.5 | 9 (11-30 04:19Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111999999999999999999999999999999999999992111
ap-northeast-1   221212339999919999999999991199519999999999311111
ap-northeast-2   111511921119999999999999999999999999999999992111
ap-south-1       111111111121119989999999991111111139999989999111
ap-southeast-2   111111255911324758616459998999999961898861111111
ap-southeast-3   311113866878326888999844883689989989878988831111
us-east-1        433342334524444432233323322533999698438223235544
us-east-2        111111422722222222222321891399821111299999999999
us-west-2        991129999999111399199999999999999992119699124999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 7 | 4 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 3 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 8 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 3 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 5 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 188 | 5% | 1.5 | 1 (11-30 02:21Z) |
| ap-east-1 ape1-az2 | 443 | 68% | 6.8 | 9 (11-30 00:38Z) |
| ap-northeast-1 apne1-az1 | 167 | 13% | 2.2 | 1 (11-30 04:19Z) |
| ap-northeast-1 apne1-az4 | 308 | 35% | 4.1 | 9 (11-29 22:13Z) |
| ap-northeast-2 apne2-az1 | 503 | 65% | 6.7 | 1 (11-30 04:19Z) |
| ap-northeast-2 apne2-az3 | 566 | 69% | 7.0 | 9 (11-30 00:38Z) |
| ap-northeast-2 apne2-az4 | 597 | 71% | 7.2 | 1 (11-30 04:19Z) |
| ap-south-1 aps1-az1 | 204 | 10% | 1.9 | 1 (11-30 02:21Z) |
| ap-south-1 aps1-az3 | 186 | 15% | 2.7 | 8 (11-30 01:17Z) |
| ap-southeast-2 apse2-az1 | 155 | 15% | 2.2 | 1 (11-30 04:19Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 112 | 0% | 1.0 | 1 (11-28 18:15Z) |
| ap-southeast-3 apse3-az3 | 377 | 40% | 4.4 | 3 (11-30 00:38Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 160 | 2% | 1.3 | 1 (11-30 02:21Z) |
| us-east-1 use1-az4 | 231 | 17% | 2.7 | 2 (11-30 04:19Z) |
| us-east-1 use1-az5 | 196 | 23% | 3.0 | 7 (11-29 15:12Z) |
| us-east-1 use1-az6 | 166 | 19% | 2.7 | 1 (11-30 02:21Z) |
| us-east-2 use2-az1 | 262 | 43% | 4.6 | 9 (11-30 03:19Z) |
| us-east-2 use2-az2 | 313 | 50% | 5.2 | 9 (11-30 04:19Z) |
| us-east-2 use2-az3 | 332 | 48% | 5.2 | 9 (11-30 04:19Z) |
| us-west-2 usw2-az1 | 222 | 33% | 3.9 | 9 (11-30 04:19Z) |
| us-west-2 usw2-az2 | 154 | 17% | 2.5 | 1 (11-30 04:19Z) |
| us-west-2 usw2-az3 | 261 | 24% | 3.2 | 9 (11-30 04:19Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 633 | 76% | 7.5 | 9 (11-30 04:19Z) |
| ap-northeast-1 | 633 | 74% | 7.2 | 1 (11-30 04:19Z) |
| ap-northeast-2 | 633 | 100% | 9.0 | 9 (11-30 04:19Z) |
| ap-south-1 | 633 | 58% | 5.9 | 1 (11-30 04:19Z) |
| ap-southeast-2 | 633 | 34% | 4.2 | 1 (11-30 04:19Z) |
| ap-southeast-3 | 633 | 25% | 3.2 | 1 (11-30 04:19Z) |
| us-east-1 | 633 | 76% | 6.8 | 9 (11-30 04:19Z) |
| us-east-2 | 633 | 69% | 6.7 | 9 (11-30 04:19Z) |
| us-west-2 | 633 | 57% | 6.0 | 9 (11-30 04:19Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999991111
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       968111111241399999999999992299911399999999999991
ap-southeast-2   999999999999999999999999999999999999999999999111
ap-southeast-3   311113866878326888999844883689989989878988831111
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999555999857999999999999999999999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 4 | 3 | 3 | 4 | 4 | 3 | 5 | 4 | 5 | 5 | 6 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 6 | 6 | 5 | 7 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 415 | 87% | 8.2 | 9 (11-30 04:19Z) |
| ap-east-1 ape1-az2 | 365 | 89% | 8.3 | 9 (11-30 03:19Z) |
| ap-east-1 ape1-az3 | 400 | 89% | 8.3 | 9 (11-30 04:19Z) |
| ap-northeast-1 apne1-az1 | 252 | 96% | 8.7 | 9 (11-29 23:12Z) |
| ap-northeast-1 apne1-az2 | 238 | 89% | 8.3 | 9 (11-29 21:12Z) |
| ap-northeast-1 apne1-az4 | 327 | 99% | 8.9 | 9 (11-29 23:12Z) |
| ap-northeast-2 apne2-az1 | 489 | 100% | 9.0 | 9 (11-30 04:19Z) |
| ap-northeast-2 apne2-az2 | 136 | 88% | 8.2 | 9 (11-29 23:12Z) |
| ap-northeast-2 apne2-az3 | 516 | 100% | 9.0 | 9 (11-30 00:38Z) |
| ap-northeast-2 apne2-az4 | 400 | 88% | 8.3 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 226 | 91% | 8.4 | 9 (11-30 03:19Z) |
| ap-southeast-2 apse2-az1 | 109 | 91% | 8.4 | 9 (11-30 01:17Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 116 | 88% | 8.2 | 9 (11-29 19:11Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 152 | 99% | 9.0 | 9 (11-30 04:19Z) |
| us-east-1 use1-az4 | 183 | 91% | 8.4 | 9 (11-30 04:19Z) |
| us-east-1 use1-az5 | 129 | 98% | 8.9 | 9 (11-30 03:19Z) |
| us-east-1 use1-az6 | 171 | 94% | 8.6 | 9 (11-30 04:19Z) |
| us-east-2 use2-az1 | 228 | 99% | 8.9 | 9 (11-30 04:19Z) |
| us-east-2 use2-az2 | 241 | 99% | 8.9 | 9 (11-30 04:19Z) |
| us-east-2 use2-az3 | 273 | 97% | 8.8 | 9 (11-30 03:19Z) |
| us-west-2 usw2-az1 | 139 | 99% | 8.9 | 9 (11-30 04:19Z) |
| us-west-2 usw2-az2 | 125 | 93% | 8.5 | 9 (11-29 23:12Z) |
| us-west-2 usw2-az3 | 184 | 90% | 8.3 | 9 (11-30 04:19Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.719800 | 2026-11-30T04:19:16Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-30T04:19:16Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.728000 | 2026-11-30T04:19:16Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-30T04:19:16Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.634500 | 2026-11-30T04:19:16Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-30T04:19:16Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.636700 | 2026-11-30T04:19:16Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-30T04:19:16Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.627900 | 2026-11-30T04:19:16Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-30T04:19:16Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.672900 | 2026-11-30T04:19:16Z |
| ap-south-1 | ap-south-1a | Windows | 0.371900 | 2026-11-30T04:19:16Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.680200 | 2026-11-30T04:19:16Z |
| ap-south-1 | ap-south-1b | Windows | 0.387300 | 2026-11-30T04:19:16Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.703900 | 2026-11-30T04:19:16Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.491200 | 2026-11-30T04:19:16Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.589500 | 2026-11-30T04:19:16Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.507000 | 2026-11-30T04:19:16Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.773900 | 2026-11-30T04:19:16Z |
| us-east-1 | us-east-1a | Windows | 0.291300 | 2026-11-30T04:19:16Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.936900 | 2026-11-30T04:19:16Z |
| us-east-1 | us-east-1b | Windows | 0.363600 | 2026-11-30T04:19:16Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.905000 | 2026-11-30T04:19:16Z |
| us-east-1 | us-east-1c | Windows | 0.292100 | 2026-11-30T04:19:16Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.897800 | 2026-11-30T04:19:16Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-30T04:19:16Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.899300 | 2026-11-30T04:19:16Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-30T04:19:16Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.548600 | 2026-11-30T04:19:16Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-30T04:19:16Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.561500 | 2026-11-30T04:19:16Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-30T04:19:16Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.551500 | 2026-11-30T04:19:16Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-30T04:19:16Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.630100 | 2026-11-30T04:19:16Z |
| us-west-2 | us-west-2a | Windows | 0.289700 | 2026-11-30T04:19:16Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.866500 | 2026-11-30T04:19:16Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-30T04:19:16Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.532600 | 2026-11-30T04:19:16Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-30T04:19:16Z |
