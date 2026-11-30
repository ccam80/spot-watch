# Spot placement score log

Generated 2026-11-30 07:21 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 636 | 48% | 5.1 | 1 (11-30 07:20Z) |
| ap-northeast-1 | 636 | 21% | 3.1 | 1 (11-30 07:20Z) |
| ap-northeast-2 | 636 | 68% | 6.9 | 1 (11-30 07:20Z) |
| ap-south-1 | 636 | 6% | 1.9 | 1 (11-30 07:20Z) |
| ap-southeast-2 | 636 | 5% | 1.3 | 1 (11-30 07:20Z) |
| ap-southeast-3 | 636 | 25% | 3.2 | 1 (11-30 07:20Z) |
| us-east-1 | 636 | 14% | 2.9 | 3 (11-30 07:20Z) |
| us-east-2 | 636 | 30% | 3.6 | 9 (11-30 07:20Z) |
| us-west-2 | 636 | 14% | 2.5 | 1 (11-30 07:20Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111999999999999999999999999999999999999992111111
ap-northeast-1   212339999919999999999991199519999999999311111111
ap-northeast-2   511921119999999999999999999999999999999992111111
ap-south-1       111111121119989999999991111111139999989999111111
ap-southeast-2   111255911324758616459998999999961898861111111111
ap-southeast-3   113866878326888999844883689989989878988831111111
us-east-1        342334524444432233323322533999698438223235544433
us-east-2        111422722222222222321891399821111299999999999999
us-west-2        129999999111399199999999999999992119699124999111
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 6 | 4 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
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
| ap-east-1 ape1-az1 | 189 | 5% | 1.5 | 1 (11-30 05:17Z) |
| ap-east-1 ape1-az2 | 443 | 68% | 6.8 | 9 (11-30 00:38Z) |
| ap-northeast-1 apne1-az1 | 169 | 13% | 2.2 | 1 (11-30 07:20Z) |
| ap-northeast-1 apne1-az4 | 309 | 35% | 4.1 | 1 (11-30 05:17Z) |
| ap-northeast-2 apne2-az1 | 503 | 65% | 6.7 | 1 (11-30 04:19Z) |
| ap-northeast-2 apne2-az3 | 568 | 69% | 6.9 | 1 (11-30 07:20Z) |
| ap-northeast-2 apne2-az4 | 598 | 71% | 7.2 | 1 (11-30 05:17Z) |
| ap-south-1 aps1-az1 | 206 | 10% | 1.9 | 1 (11-30 07:20Z) |
| ap-south-1 aps1-az3 | 187 | 14% | 2.7 | 1 (11-30 05:17Z) |
| ap-southeast-2 apse2-az1 | 157 | 15% | 2.2 | 1 (11-30 07:20Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 113 | 0% | 1.0 | 1 (11-30 05:17Z) |
| ap-southeast-3 apse3-az3 | 377 | 40% | 4.4 | 3 (11-30 00:38Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 160 | 2% | 1.3 | 1 (11-30 02:21Z) |
| us-east-1 use1-az4 | 234 | 17% | 2.7 | 2 (11-30 07:20Z) |
| us-east-1 use1-az5 | 197 | 23% | 2.9 | 1 (11-30 05:17Z) |
| us-east-1 use1-az6 | 168 | 18% | 2.6 | 1 (11-30 07:20Z) |
| us-east-2 use2-az1 | 264 | 44% | 4.6 | 9 (11-30 07:20Z) |
| us-east-2 use2-az2 | 316 | 51% | 5.3 | 9 (11-30 07:20Z) |
| us-east-2 use2-az3 | 335 | 49% | 5.2 | 9 (11-30 07:20Z) |
| us-west-2 usw2-az1 | 223 | 33% | 3.9 | 1 (11-30 05:17Z) |
| us-west-2 usw2-az2 | 154 | 17% | 2.5 | 1 (11-30 04:19Z) |
| us-west-2 usw2-az3 | 263 | 24% | 3.2 | 1 (11-30 07:20Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 636 | 76% | 7.6 | 9 (11-30 07:20Z) |
| ap-northeast-1 | 636 | 74% | 7.1 | 2 (11-30 07:20Z) |
| ap-northeast-2 | 636 | 100% | 9.0 | 9 (11-30 07:20Z) |
| ap-south-1 | 636 | 58% | 5.9 | 1 (11-30 07:20Z) |
| ap-southeast-2 | 636 | 34% | 4.1 | 1 (11-30 07:20Z) |
| ap-southeast-3 | 636 | 25% | 3.2 | 1 (11-30 07:20Z) |
| us-east-1 | 636 | 76% | 6.8 | 9 (11-30 07:20Z) |
| us-east-2 | 636 | 69% | 6.7 | 9 (11-30 07:20Z) |
| us-west-2 | 636 | 57% | 6.0 | 9 (11-30 07:20Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999991111222
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       111111241399999999999992299911399999999999991111
ap-southeast-2   999999999999999999999999999999999999999999111111
ap-southeast-3   113866878326888999844883689989989878988831111111
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999555999857999999999999999999999999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 4 | 4 | 3 | 5 | 4 | 5 | 5 | 6 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 7 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 417 | 87% | 8.2 | 9 (11-30 07:20Z) |
| ap-east-1 ape1-az2 | 368 | 89% | 8.3 | 9 (11-30 07:20Z) |
| ap-east-1 ape1-az3 | 402 | 89% | 8.3 | 9 (11-30 07:20Z) |
| ap-northeast-1 apne1-az1 | 252 | 96% | 8.7 | 9 (11-29 23:12Z) |
| ap-northeast-1 apne1-az2 | 238 | 89% | 8.3 | 9 (11-29 21:12Z) |
| ap-northeast-1 apne1-az4 | 327 | 99% | 8.9 | 9 (11-29 23:12Z) |
| ap-northeast-2 apne2-az1 | 491 | 100% | 9.0 | 9 (11-30 07:20Z) |
| ap-northeast-2 apne2-az2 | 136 | 88% | 8.2 | 9 (11-29 23:12Z) |
| ap-northeast-2 apne2-az3 | 516 | 100% | 9.0 | 9 (11-30 00:38Z) |
| ap-northeast-2 apne2-az4 | 403 | 88% | 8.3 | 9 (11-30 07:20Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 226 | 91% | 8.4 | 9 (11-30 03:19Z) |
| ap-southeast-2 apse2-az1 | 109 | 91% | 8.4 | 9 (11-30 01:17Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 116 | 88% | 8.2 | 9 (11-29 19:11Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 153 | 99% | 9.0 | 9 (11-30 05:17Z) |
| us-east-1 use1-az4 | 184 | 91% | 8.4 | 9 (11-30 05:17Z) |
| us-east-1 use1-az5 | 130 | 98% | 8.9 | 9 (11-30 06:33Z) |
| us-east-1 use1-az6 | 173 | 94% | 8.6 | 9 (11-30 06:33Z) |
| us-east-2 use2-az1 | 231 | 99% | 8.9 | 9 (11-30 07:20Z) |
| us-east-2 use2-az2 | 243 | 99% | 8.9 | 9 (11-30 07:20Z) |
| us-east-2 use2-az3 | 276 | 97% | 8.8 | 9 (11-30 07:20Z) |
| us-west-2 usw2-az1 | 141 | 99% | 8.9 | 9 (11-30 07:20Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 186 | 90% | 8.3 | 9 (11-30 07:20Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.719800 | 2026-11-30T07:20:55Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-30T07:20:55Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.725100 | 2026-11-30T07:20:55Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-30T07:20:55Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.634500 | 2026-11-30T07:20:55Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-30T07:20:55Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.636700 | 2026-11-30T07:20:55Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-30T07:20:55Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.627900 | 2026-11-30T07:20:55Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-30T07:20:55Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.668800 | 2026-11-30T07:20:55Z |
| ap-south-1 | ap-south-1a | Windows | 0.370700 | 2026-11-30T07:20:55Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.672100 | 2026-11-30T07:20:55Z |
| ap-south-1 | ap-south-1b | Windows | 0.386100 | 2026-11-30T07:20:55Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.703900 | 2026-11-30T07:20:55Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.490600 | 2026-11-30T07:20:55Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.594000 | 2026-11-30T07:20:55Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.507000 | 2026-11-30T07:20:55Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.773900 | 2026-11-30T07:20:55Z |
| us-east-1 | us-east-1a | Windows | 0.291300 | 2026-11-30T07:20:55Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.936900 | 2026-11-30T07:20:55Z |
| us-east-1 | us-east-1b | Windows | 0.363600 | 2026-11-30T07:20:55Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.905000 | 2026-11-30T07:20:55Z |
| us-east-1 | us-east-1c | Windows | 0.292100 | 2026-11-30T07:20:55Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.897800 | 2026-11-30T07:20:55Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-30T07:20:55Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.899300 | 2026-11-30T07:20:55Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-30T07:20:55Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.549700 | 2026-11-30T07:20:55Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-30T07:20:55Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.561500 | 2026-11-30T07:20:55Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-30T07:20:55Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.551500 | 2026-11-30T07:20:55Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-30T07:20:55Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.621600 | 2026-11-30T07:20:55Z |
| us-west-2 | us-west-2a | Windows | 0.288700 | 2026-11-30T07:20:55Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.859800 | 2026-11-30T07:20:55Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-30T07:20:55Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.532600 | 2026-11-30T07:20:55Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-30T07:20:55Z |
