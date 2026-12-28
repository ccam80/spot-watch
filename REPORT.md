# Spot placement score log

Generated 2026-12-28 12:19 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 745 | 49% | 5.2 | 9 (12-28 12:19Z) |
| ap-northeast-1 | 745 | 19% | 2.9 | 2 (12-28 12:19Z) |
| ap-northeast-2 | 745 | 71% | 7.1 | 9 (12-28 12:19Z) |
| ap-south-1 | 745 | 5% | 1.8 | 1 (12-28 12:19Z) |
| ap-southeast-2 | 745 | 5% | 1.3 | 1 (12-28 12:19Z) |
| ap-southeast-3 | 745 | 28% | 3.3 | 9 (12-28 12:19Z) |
| us-east-1 | 745 | 15% | 3.0 | 2 (12-28 12:19Z) |
| us-east-2 | 745 | 34% | 3.9 | 9 (12-28 12:19Z) |
| us-west-2 | 745 | 19% | 2.9 | 9 (12-28 12:19Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111111111919999999999999999999999999999999999
ap-northeast-1   221322221122122112211221172111111111111111122222
ap-northeast-2   999999999399899399999999999999999999999994428989
ap-south-1       222222222221111222111111111111111111111111111111
ap-southeast-2   121111111111111111111111119118111631111111111111
ap-southeast-3   111111111111157131728695699969888989181173144859
us-east-1        112399139222121231992999119999999999999999992222
us-east-2        999999219322941999999999999999999999999999999999
us-west-2        999999259911974992999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 6 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 4 | 4 | 3 | 3 | 2 | 2 | 2 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 4 | 4 | 4 | 3 | 5 | 6 | 7 | 4 | 6 | 7 | 4 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 4 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 215 | 4% | 1.4 | 1 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 518 | 70% | 6.9 | 9 (12-28 12:19Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 331 | 35% | 4.1 | 6 (12-26 16:15Z) |
| ap-northeast-2 apne2-az1 | 556 | 66% | 6.7 | 4 (12-26 16:15Z) |
| ap-northeast-2 apne2-az3 | 622 | 68% | 6.8 | 2 (12-26 16:15Z) |
| ap-northeast-2 apne2-az4 | 696 | 74% | 7.3 | 9 (12-28 12:19Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 181 | 14% | 2.1 | 9 (12-26 20:47Z) |
| ap-southeast-2 apse2-az2 | 106 | 0% | 1.0 | 1 (12-26 09:44Z) |
| ap-southeast-3 apse3-az1 | 129 | 0% | 1.0 | 1 (12-28 12:19Z) |
| ap-southeast-3 apse3-az3 | 439 | 42% | 4.5 | 9 (12-28 12:19Z) |
| us-east-1 use1-az1 | 148 | 1% | 1.1 | 9 (12-27 07:03Z) |
| us-east-1 use1-az2 | 191 | 5% | 1.5 | 9 (12-27 07:03Z) |
| us-east-1 use1-az4 | 279 | 20% | 2.9 | 9 (12-28 06:30Z) |
| us-east-1 use1-az5 | 241 | 29% | 3.4 | 1 (12-28 11:13Z) |
| us-east-1 use1-az6 | 205 | 20% | 2.7 | 1 (12-28 09:18Z) |
| us-east-2 use2-az1 | 343 | 49% | 5.0 | 9 (12-28 12:19Z) |
| us-east-2 use2-az2 | 381 | 55% | 5.6 | 9 (12-28 12:19Z) |
| us-east-2 use2-az3 | 417 | 53% | 5.5 | 9 (12-28 12:19Z) |
| us-west-2 usw2-az1 | 292 | 39% | 4.3 | 9 (12-28 12:19Z) |
| us-west-2 usw2-az2 | 204 | 27% | 3.3 | 9 (12-28 12:19Z) |
| us-west-2 usw2-az3 | 328 | 30% | 3.6 | 9 (12-28 12:19Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 745 | 79% | 7.8 | 9 (12-28 12:19Z) |
| ap-northeast-1 | 745 | 75% | 7.2 | 9 (12-28 12:19Z) |
| ap-northeast-2 | 745 | 100% | 9.0 | 9 (12-28 12:19Z) |
| ap-south-1 | 745 | 50% | 5.3 | 1 (12-28 12:19Z) |
| ap-southeast-2 | 745 | 38% | 4.4 | 9 (12-28 12:19Z) |
| ap-southeast-3 | 745 | 28% | 3.3 | 9 (12-28 12:19Z) |
| us-east-1 | 745 | 79% | 7.1 | 9 (12-28 12:19Z) |
| us-east-2 | 745 | 74% | 7.0 | 9 (12-28 12:19Z) |
| us-west-2 | 745 | 62% | 6.3 | 9 (12-28 12:19Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999994993993299239919999999999999999999993122999
ap-northeast-2   999999999899999999999999999999999999999999869999
ap-south-1       229292292221111222111111111111111111111111111111
ap-southeast-2   999911811991191199199542999919992639911119111999
ap-southeast-3   111111111111157131728695699969888989181173144859
us-east-1        999999999998989999999999999999999999999999999999
us-east-2        999999989988997999999999999999999999999999999999
us-west-2        999999789949998999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 9 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 6 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 7 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 5 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 6 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 498 | 89% | 8.3 | 9 (12-28 12:19Z) |
| ap-east-1 ape1-az2 | 436 | 91% | 8.4 | 9 (12-28 11:13Z) |
| ap-east-1 ape1-az3 | 485 | 91% | 8.5 | 9 (12-28 12:19Z) |
| ap-northeast-1 apne1-az1 | 289 | 96% | 8.8 | 9 (12-27 22:12Z) |
| ap-northeast-1 apne1-az2 | 304 | 91% | 8.5 | 9 (12-28 12:19Z) |
| ap-northeast-1 apne1-az4 | 373 | 99% | 8.9 | 9 (12-28 12:19Z) |
| ap-northeast-2 apne2-az1 | 552 | 100% | 9.0 | 9 (12-27 23:11Z) |
| ap-northeast-2 apne2-az2 | 154 | 90% | 8.3 | 9 (12-27 21:11Z) |
| ap-northeast-2 apne2-az3 | 566 | 100% | 9.0 | 9 (12-27 23:11Z) |
| ap-northeast-2 apne2-az4 | 455 | 90% | 8.4 | 9 (12-28 11:13Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 149 | 93% | 8.6 | 9 (12-28 12:19Z) |
| ap-southeast-2 apse2-az2 | 6 | 83% | 8.0 | 9 (12-28 12:19Z) |
| ap-southeast-2 apse2-az3 | 134 | 90% | 8.3 | 9 (12-28 11:13Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 89 | 49% | 5.7 | 9 (12-28 12:19Z) |
| us-east-1 use1-az1 | 55 | 69% | 6.8 | 9 (12-28 11:13Z) |
| us-east-1 use1-az2 | 189 | 99% | 8.9 | 9 (12-28 11:13Z) |
| us-east-1 use1-az4 | 211 | 91% | 8.4 | 9 (12-28 11:13Z) |
| us-east-1 use1-az5 | 173 | 99% | 8.9 | 9 (12-28 12:19Z) |
| us-east-1 use1-az6 | 214 | 94% | 8.6 | 9 (12-28 10:14Z) |
| us-east-2 use2-az1 | 292 | 98% | 8.9 | 9 (12-28 10:14Z) |
| us-east-2 use2-az2 | 294 | 99% | 8.9 | 9 (12-28 12:19Z) |
| us-east-2 use2-az3 | 324 | 97% | 8.8 | 9 (12-28 10:14Z) |
| us-west-2 usw2-az1 | 181 | 98% | 8.9 | 9 (12-28 11:13Z) |
| us-west-2 usw2-az2 | 164 | 93% | 8.5 | 9 (12-28 12:19Z) |
| us-west-2 usw2-az3 | 229 | 92% | 8.4 | 9 (12-28 11:13Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.693900 | 2026-12-28T12:19:21Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.735600 | 2026-12-28T12:19:21Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.696000 | 2026-12-28T12:19:21Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.702900 | 2026-12-28T12:19:21Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.644000 | 2026-12-28T12:19:21Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.649900 | 2026-12-28T12:19:21Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.655300 | 2026-12-28T12:19:21Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.632000 | 2026-12-28T12:19:21Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.595000 | 2026-12-28T12:19:21Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.634900 | 2026-12-28T12:19:21Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.594000 | 2026-12-28T12:19:21Z |
| ap-south-1 | ap-south-1a | Windows | 0.311200 | 2026-12-28T12:19:21Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.675000 | 2026-12-28T12:19:21Z |
| ap-south-1 | ap-south-1b | Windows | 0.345700 | 2026-12-28T12:19:21Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.622100 | 2026-12-28T12:19:21Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.478100 | 2026-12-28T12:19:21Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.592900 | 2026-12-28T12:19:21Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.375200 | 2026-12-28T12:19:21Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.544300 | 2026-12-28T12:19:21Z |
| us-east-1 | us-east-1a | Windows | 0.285100 | 2026-12-28T12:19:21Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.813800 | 2026-12-28T12:19:21Z |
| us-east-1 | us-east-1b | Windows | 0.323300 | 2026-12-28T12:19:21Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.634000 | 2026-12-28T12:19:21Z |
| us-east-1 | us-east-1c | Windows | 0.294500 | 2026-12-28T12:19:21Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.589300 | 2026-12-28T12:19:21Z |
| us-east-1 | us-east-1d | Windows | 0.287200 | 2026-12-28T12:19:21Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.696900 | 2026-12-28T12:19:21Z |
| us-east-1 | us-east-1f | Windows | 0.291700 | 2026-12-28T12:19:21Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.607700 | 2026-12-28T12:19:21Z |
| us-east-2 | us-east-2a | Windows | 0.555400 | 2026-12-28T12:19:21Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.594300 | 2026-12-28T12:19:21Z |
| us-east-2 | us-east-2b | Windows | 0.560500 | 2026-12-28T12:19:21Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.512300 | 2026-12-28T12:19:21Z |
| us-east-2 | us-east-2c | Windows | 0.549100 | 2026-12-28T12:19:21Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.492500 | 2026-12-28T12:19:21Z |
| us-west-2 | us-west-2a | Windows | 0.296100 | 2026-12-28T12:19:21Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.628500 | 2026-12-28T12:19:21Z |
| us-west-2 | us-west-2b | Windows | 0.295200 | 2026-12-28T12:19:21Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.485700 | 2026-12-28T12:19:21Z |
| us-west-2 | us-west-2c | Windows | 0.301300 | 2026-12-28T12:19:21Z |
