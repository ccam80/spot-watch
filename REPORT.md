# Spot placement score log

Generated 2026-12-28 17:12 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 750 | 50% | 5.2 | 9 (12-28 17:12Z) |
| ap-northeast-1 | 750 | 19% | 2.9 | 2 (12-28 17:12Z) |
| ap-northeast-2 | 750 | 71% | 7.1 | 9 (12-28 17:12Z) |
| ap-south-1 | 750 | 5% | 1.8 | 1 (12-28 17:12Z) |
| ap-southeast-2 | 750 | 5% | 1.4 | 1 (12-28 17:12Z) |
| ap-southeast-3 | 750 | 28% | 3.3 | 9 (12-28 17:12Z) |
| us-east-1 | 750 | 16% | 3.0 | 9 (12-28 17:12Z) |
| us-east-2 | 750 | 34% | 4.0 | 9 (12-28 17:12Z) |
| us-west-2 | 750 | 19% | 2.9 | 8 (12-28 17:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111191999999999999999999999999999999999999999
ap-northeast-1   222112212211221122117211111111111111112222222222
ap-northeast-2   999939989939999999999999999999999999442898999999
ap-south-1       222222111122211111111111111111111111111111111111
ap-southeast-2   111111111111111111111911811163111111111111189111
ap-southeast-3   111111115713172869569996988898918117314485999999
us-east-1        913922212123199299911999999999999999999222299929
us-east-2        921932294199999999999999999999999999999999999999
us-west-2        925991197499299999999999999999999999999999919138
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 4 | 4 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 4 | 4 | 4 | 3 | 5 | 6 | 7 | 4 | 6 | 7 | 4 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 4 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 217 | 4% | 1.4 | 1 (12-28 16:15Z) |
| ap-east-1 ape1-az2 | 523 | 71% | 6.9 | 9 (12-28 17:12Z) |
| ap-northeast-1 apne1-az1 | 197 | 11% | 2.0 | 1 (12-28 13:15Z) |
| ap-northeast-1 apne1-az4 | 332 | 35% | 4.1 | 1 (12-28 16:15Z) |
| ap-northeast-2 apne2-az1 | 558 | 66% | 6.7 | 3 (12-28 17:12Z) |
| ap-northeast-2 apne2-az3 | 625 | 68% | 6.8 | 7 (12-28 17:12Z) |
| ap-northeast-2 apne2-az4 | 701 | 74% | 7.3 | 9 (12-28 17:12Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 183 | 15% | 2.2 | 9 (12-28 14:14Z) |
| ap-southeast-2 apse2-az2 | 106 | 0% | 1.0 | 1 (12-26 09:44Z) |
| ap-southeast-3 apse3-az1 | 132 | 0% | 1.0 | 1 (12-28 17:12Z) |
| ap-southeast-3 apse3-az3 | 444 | 43% | 4.6 | 9 (12-28 17:12Z) |
| us-east-1 use1-az1 | 148 | 1% | 1.1 | 9 (12-27 07:03Z) |
| us-east-1 use1-az2 | 192 | 5% | 1.5 | 1 (12-28 17:12Z) |
| us-east-1 use1-az4 | 279 | 20% | 2.9 | 9 (12-28 06:30Z) |
| us-east-1 use1-az5 | 243 | 29% | 3.4 | 9 (12-28 14:14Z) |
| us-east-1 use1-az6 | 207 | 20% | 2.8 | 9 (12-28 14:14Z) |
| us-east-2 use2-az1 | 348 | 50% | 5.1 | 8 (12-28 17:12Z) |
| us-east-2 use2-az2 | 386 | 56% | 5.6 | 9 (12-28 17:12Z) |
| us-east-2 use2-az3 | 422 | 53% | 5.5 | 9 (12-28 17:12Z) |
| us-west-2 usw2-az1 | 292 | 39% | 4.3 | 9 (12-28 12:19Z) |
| us-west-2 usw2-az2 | 204 | 27% | 3.3 | 9 (12-28 12:19Z) |
| us-west-2 usw2-az3 | 329 | 31% | 3.7 | 9 (12-28 14:14Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 750 | 80% | 7.8 | 9 (12-28 17:12Z) |
| ap-northeast-1 | 750 | 75% | 7.2 | 9 (12-28 17:12Z) |
| ap-northeast-2 | 750 | 100% | 9.0 | 9 (12-28 17:12Z) |
| ap-south-1 | 750 | 50% | 5.3 | 1 (12-28 17:12Z) |
| ap-southeast-2 | 750 | 38% | 4.4 | 1 (12-28 17:12Z) |
| ap-southeast-3 | 750 | 28% | 3.3 | 9 (12-28 17:12Z) |
| us-east-1 | 750 | 80% | 7.1 | 9 (12-28 17:12Z) |
| us-east-2 | 750 | 74% | 7.0 | 9 (12-28 17:12Z) |
| us-west-2 | 750 | 62% | 6.3 | 9 (12-28 17:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   499399329923991999999999999999999999312299999999
ap-northeast-2   999989999999999999999999999999999999986999999999
ap-south-1       229222111122211111111111111111111111111111111111
ap-southeast-2   181199119119919954299991999263991111911199999511
ap-southeast-3   111111115713172869569996988898918117314485999999
us-east-1        999999898999999999999999999999999999999999999999
us-east-2        998998899799999999999999999999999999999999999999
us-west-2        978994999899999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 9 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 6 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 7 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 5 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 6 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 501 | 89% | 8.4 | 9 (12-28 17:12Z) |
| ap-east-1 ape1-az2 | 438 | 91% | 8.4 | 9 (12-28 14:14Z) |
| ap-east-1 ape1-az3 | 488 | 91% | 8.5 | 9 (12-28 17:12Z) |
| ap-northeast-1 apne1-az1 | 291 | 96% | 8.8 | 9 (12-28 17:12Z) |
| ap-northeast-1 apne1-az2 | 305 | 91% | 8.5 | 9 (12-28 17:12Z) |
| ap-northeast-1 apne1-az4 | 377 | 99% | 8.9 | 9 (12-28 17:12Z) |
| ap-northeast-2 apne2-az1 | 553 | 100% | 9.0 | 9 (12-28 17:12Z) |
| ap-northeast-2 apne2-az2 | 154 | 90% | 8.3 | 9 (12-27 21:11Z) |
| ap-northeast-2 apne2-az3 | 568 | 100% | 9.0 | 9 (12-28 16:15Z) |
| ap-northeast-2 apne2-az4 | 458 | 90% | 8.4 | 9 (12-28 16:15Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 150 | 93% | 8.6 | 9 (12-28 14:14Z) |
| ap-southeast-2 apse2-az2 | 6 | 83% | 8.0 | 9 (12-28 12:19Z) |
| ap-southeast-2 apse2-az3 | 136 | 90% | 8.4 | 9 (12-28 14:14Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 93 | 52% | 5.9 | 9 (12-28 17:12Z) |
| us-east-1 use1-az1 | 57 | 70% | 6.8 | 9 (12-28 15:13Z) |
| us-east-1 use1-az2 | 191 | 99% | 8.9 | 9 (12-28 16:15Z) |
| us-east-1 use1-az4 | 211 | 91% | 8.4 | 9 (12-28 11:13Z) |
| us-east-1 use1-az5 | 176 | 99% | 8.9 | 9 (12-28 17:12Z) |
| us-east-1 use1-az6 | 216 | 94% | 8.6 | 9 (12-28 16:15Z) |
| us-east-2 use2-az1 | 293 | 98% | 8.9 | 9 (12-28 15:13Z) |
| us-east-2 use2-az2 | 297 | 99% | 8.9 | 9 (12-28 17:12Z) |
| us-east-2 use2-az3 | 327 | 97% | 8.8 | 9 (12-28 16:15Z) |
| us-west-2 usw2-az1 | 183 | 98% | 8.9 | 9 (12-28 14:14Z) |
| us-west-2 usw2-az2 | 166 | 93% | 8.5 | 9 (12-28 17:12Z) |
| us-west-2 usw2-az3 | 231 | 92% | 8.5 | 9 (12-28 14:14Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.693900 | 2026-12-28T17:12:27Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.735600 | 2026-12-28T17:12:27Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.695600 | 2026-12-28T17:12:27Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.701800 | 2026-12-28T17:12:27Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.649700 | 2026-12-28T17:12:27Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.647700 | 2026-12-28T17:12:27Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.657000 | 2026-12-28T17:12:27Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.632000 | 2026-12-28T17:12:27Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.595000 | 2026-12-28T17:12:27Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.630900 | 2026-12-28T17:12:27Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.594500 | 2026-12-28T17:12:27Z |
| ap-south-1 | ap-south-1a | Windows | 0.310700 | 2026-12-28T17:12:27Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.675000 | 2026-12-28T17:12:27Z |
| ap-south-1 | ap-south-1b | Windows | 0.345300 | 2026-12-28T17:12:27Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.620200 | 2026-12-28T17:12:27Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.480400 | 2026-12-28T17:12:27Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.592600 | 2026-12-28T17:12:27Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.374000 | 2026-12-28T17:12:27Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.538700 | 2026-12-28T17:12:27Z |
| us-east-1 | us-east-1a | Windows | 0.284900 | 2026-12-28T17:12:27Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.813600 | 2026-12-28T17:12:27Z |
| us-east-1 | us-east-1b | Windows | 0.323000 | 2026-12-28T17:12:27Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.629400 | 2026-12-28T17:12:27Z |
| us-east-1 | us-east-1c | Windows | 0.294500 | 2026-12-28T17:12:27Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.581200 | 2026-12-28T17:12:27Z |
| us-east-1 | us-east-1d | Windows | 0.286500 | 2026-12-28T17:12:27Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.687500 | 2026-12-28T17:12:27Z |
| us-east-1 | us-east-1f | Windows | 0.290800 | 2026-12-28T17:12:27Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.607400 | 2026-12-28T17:12:27Z |
| us-east-2 | us-east-2a | Windows | 0.555400 | 2026-12-28T17:12:27Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.589800 | 2026-12-28T17:12:27Z |
| us-east-2 | us-east-2b | Windows | 0.558800 | 2026-12-28T17:12:27Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.509700 | 2026-12-28T17:12:27Z |
| us-east-2 | us-east-2c | Windows | 0.548600 | 2026-12-28T17:12:27Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.493000 | 2026-12-28T17:12:27Z |
| us-west-2 | us-west-2a | Windows | 0.295400 | 2026-12-28T17:12:27Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.622400 | 2026-12-28T17:12:27Z |
| us-west-2 | us-west-2b | Windows | 0.295200 | 2026-12-28T17:12:27Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.485700 | 2026-12-28T17:12:27Z |
| us-west-2 | us-west-2c | Windows | 0.301300 | 2026-12-28T17:12:27Z |
