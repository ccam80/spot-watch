# Spot placement score log

Generated 2026-12-19 16:55 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 695 | 48% | 5.1 | 1 (12-19 16:55Z) |
| ap-northeast-1 | 695 | 21% | 3.0 | 2 (12-19 16:55Z) |
| ap-northeast-2 | 695 | 69% | 7.0 | 9 (12-19 16:55Z) |
| ap-south-1 | 695 | 6% | 1.8 | 2 (12-19 16:55Z) |
| ap-southeast-2 | 695 | 4% | 1.3 | 1 (12-19 16:55Z) |
| ap-southeast-3 | 695 | 26% | 3.2 | 1 (12-19 16:55Z) |
| us-east-1 | 695 | 13% | 2.8 | 1 (12-19 16:55Z) |
| us-east-2 | 695 | 30% | 3.7 | 5 (12-19 16:55Z) |
| us-west-2 | 695 | 14% | 2.5 | 2 (12-19 16:55Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999112921191999912999191113199991111111111111111
ap-northeast-1   991221143211112715121221111221122122121221112212
ap-northeast-2   999919991399999999999191199999996199999811999999
ap-south-1       211111111111111111112131111111111111122222221222
ap-southeast-2   513111111111111111111111111111111111111111111211
ap-southeast-3   899996118114183899151151111111111111111111111111
us-east-1        331111112232232112233223111123111111232222323391
us-east-2        322221122294899999991121222219962222642229223995
us-west-2        212331212121112591323333312329923424332323234562
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 4 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 205 | 4% | 1.4 | 1 (12-19 16:55Z) |
| ap-east-1 ape1-az2 | 482 | 68% | 6.8 | 1 (12-19 06:06Z) |
| ap-northeast-1 apne1-az1 | 192 | 11% | 2.0 | 1 (12-18 21:04Z) |
| ap-northeast-1 apne1-az4 | 322 | 36% | 4.1 | 1 (12-19 00:22Z) |
| ap-northeast-2 apne2-az1 | 540 | 66% | 6.7 | 9 (12-19 16:55Z) |
| ap-northeast-2 apne2-az3 | 611 | 68% | 6.8 | 7 (12-19 16:55Z) |
| ap-northeast-2 apne2-az4 | 649 | 73% | 7.2 | 9 (12-19 16:55Z) |
| ap-south-1 aps1-az1 | 233 | 9% | 1.8 | 1 (12-19 16:55Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 178 | 14% | 2.1 | 2 (12-19 06:06Z) |
| ap-southeast-2 apse2-az2 | 102 | 0% | 1.0 | 1 (12-18 21:04Z) |
| ap-southeast-3 apse3-az1 | 120 | 0% | 1.0 | 1 (12-19 00:22Z) |
| ap-southeast-3 apse3-az3 | 416 | 41% | 4.4 | 1 (12-19 16:55Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 179 | 2% | 1.3 | 1 (12-19 16:55Z) |
| us-east-1 use1-az4 | 261 | 15% | 2.5 | 1 (12-19 16:55Z) |
| us-east-1 use1-az5 | 211 | 22% | 2.8 | 1 (12-19 00:22Z) |
| us-east-1 use1-az6 | 192 | 17% | 2.5 | 9 (12-19 11:55Z) |
| us-east-2 use2-az1 | 302 | 43% | 4.6 | 1 (12-19 16:55Z) |
| us-east-2 use2-az2 | 339 | 51% | 5.3 | 9 (12-19 11:55Z) |
| us-east-2 use2-az3 | 369 | 49% | 5.1 | 5 (12-19 11:55Z) |
| us-west-2 usw2-az1 | 247 | 31% | 3.7 | 3 (12-19 11:55Z) |
| us-west-2 usw2-az2 | 172 | 15% | 2.3 | 1 (12-19 06:06Z) |
| us-west-2 usw2-az3 | 289 | 22% | 3.0 | 1 (12-19 16:55Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 695 | 78% | 7.7 | 9 (12-19 16:55Z) |
| ap-northeast-1 | 695 | 74% | 7.2 | 9 (12-19 16:55Z) |
| ap-northeast-2 | 695 | 100% | 9.0 | 9 (12-19 16:55Z) |
| ap-south-1 | 695 | 54% | 5.6 | 2 (12-19 16:55Z) |
| ap-southeast-2 | 695 | 37% | 4.3 | 9 (12-19 16:55Z) |
| ap-southeast-3 | 695 | 26% | 3.2 | 1 (12-19 16:55Z) |
| us-east-1 | 695 | 78% | 7.0 | 9 (12-19 16:55Z) |
| us-east-2 | 695 | 72% | 6.9 | 9 (12-19 16:55Z) |
| us-west-2 | 695 | 60% | 6.1 | 9 (12-19 16:55Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999993299919999999191999393999999199199932999999
ap-northeast-2   999999999999999999999999999999999699999991999999
ap-south-1       911111111114111111912141111111911111122222222222
ap-southeast-2   999991199919999999191919191992191111111111919699
ap-southeast-3   899996118114183799151151111111111111111111111111
us-east-1        998899968896899999999649648799996589899999769999
us-east-2        998888788899999999999999959999999985997899789999
us-west-2        655665545486859999984997699999999997995677868999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 4 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 469 | 88% | 8.3 | 9 (12-19 00:22Z) |
| ap-east-1 ape1-az2 | 413 | 90% | 8.4 | 9 (12-19 16:55Z) |
| ap-east-1 ape1-az3 | 445 | 90% | 8.4 | 9 (12-19 11:55Z) |
| ap-northeast-1 apne1-az1 | 278 | 96% | 8.7 | 9 (12-19 16:55Z) |
| ap-northeast-1 apne1-az2 | 277 | 90% | 8.4 | 9 (12-19 16:55Z) |
| ap-northeast-1 apne1-az4 | 355 | 99% | 8.9 | 9 (12-19 00:22Z) |
| ap-northeast-2 apne2-az1 | 532 | 100% | 9.0 | 9 (12-19 16:55Z) |
| ap-northeast-2 apne2-az2 | 148 | 89% | 8.3 | 9 (12-19 16:55Z) |
| ap-northeast-2 apne2-az3 | 549 | 100% | 9.0 | 9 (12-19 11:55Z) |
| ap-northeast-2 apne2-az4 | 436 | 89% | 8.3 | 9 (12-18 21:04Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 140 | 93% | 8.6 | 9 (12-19 16:55Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 124 | 89% | 8.3 | 9 (12-19 11:55Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 166 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-1 use1-az4 | 196 | 91% | 8.4 | 9 (12-19 16:55Z) |
| us-east-1 use1-az5 | 145 | 99% | 8.9 | 9 (12-19 16:55Z) |
| us-east-1 use1-az6 | 188 | 94% | 8.6 | 9 (12-19 00:22Z) |
| us-east-2 use2-az1 | 258 | 98% | 8.8 | 9 (12-19 11:55Z) |
| us-east-2 use2-az2 | 274 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-2 use2-az3 | 300 | 97% | 8.8 | 9 (12-18 09:25Z) |
| us-west-2 usw2-az1 | 164 | 98% | 8.9 | 9 (12-19 16:55Z) |
| us-west-2 usw2-az2 | 134 | 92% | 8.4 | 9 (12-19 06:06Z) |
| us-west-2 usw2-az3 | 204 | 91% | 8.4 | 9 (12-19 16:55Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.718400 | 2026-12-19T16:55:49Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.830100 | 2026-12-19T16:55:49Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.727300 | 2026-12-19T16:55:49Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.830300 | 2026-12-19T16:55:49Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.599900 | 2026-12-19T16:55:49Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.736200 | 2026-12-19T16:55:49Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.613400 | 2026-12-19T16:55:49Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.729900 | 2026-12-19T16:55:49Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596800 | 2026-12-19T16:55:49Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.725800 | 2026-12-19T16:55:49Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.624700 | 2026-12-19T16:55:49Z |
| ap-south-1 | ap-south-1a | Windows | 0.334400 | 2026-12-19T16:55:49Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.827100 | 2026-12-19T16:55:49Z |
| ap-south-1 | ap-south-1b | Windows | 0.380800 | 2026-12-19T16:55:49Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.636700 | 2026-12-19T16:55:49Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.430300 | 2026-12-19T16:55:49Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.645500 | 2026-12-19T16:55:49Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.406400 | 2026-12-19T16:55:49Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.641900 | 2026-12-19T16:55:49Z |
| us-east-1 | us-east-1a | Windows | 0.307700 | 2026-12-19T16:55:49Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.945100 | 2026-12-19T16:55:49Z |
| us-east-1 | us-east-1b | Windows | 0.331800 | 2026-12-19T16:55:49Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.766900 | 2026-12-19T16:55:49Z |
| us-east-1 | us-east-1c | Windows | 0.300600 | 2026-12-19T16:55:49Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.708300 | 2026-12-19T16:55:49Z |
| us-east-1 | us-east-1d | Windows | 0.291400 | 2026-12-19T16:55:49Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.854900 | 2026-12-19T16:55:49Z |
| us-east-1 | us-east-1f | Windows | 0.294200 | 2026-12-19T16:55:49Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.682300 | 2026-12-19T16:55:49Z |
| us-east-2 | us-east-2a | Windows | 0.628900 | 2026-12-19T16:55:49Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.563300 | 2026-12-19T16:55:49Z |
| us-east-2 | us-east-2b | Windows | 0.633100 | 2026-12-19T16:55:49Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.548000 | 2026-12-19T16:55:49Z |
| us-east-2 | us-east-2c | Windows | 0.633700 | 2026-12-19T16:55:49Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.550600 | 2026-12-19T16:55:49Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-19T16:55:49Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.701400 | 2026-12-19T16:55:49Z |
| us-west-2 | us-west-2b | Windows | 0.315600 | 2026-12-19T16:55:49Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.483300 | 2026-12-19T16:55:49Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-19T16:55:49Z |
