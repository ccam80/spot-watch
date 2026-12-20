# Spot placement score log

Generated 2026-12-20 04:47 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 698 | 48% | 5.1 | 1 (12-20 04:47Z) |
| ap-northeast-1 | 698 | 20% | 3.0 | 2 (12-20 04:47Z) |
| ap-northeast-2 | 698 | 69% | 7.0 | 9 (12-20 04:47Z) |
| ap-south-1 | 698 | 6% | 1.8 | 2 (12-20 04:47Z) |
| ap-southeast-2 | 698 | 4% | 1.3 | 1 (12-20 04:47Z) |
| ap-southeast-3 | 698 | 26% | 3.2 | 1 (12-20 04:47Z) |
| us-east-1 | 698 | 13% | 2.8 | 1 (12-20 04:47Z) |
| us-east-2 | 698 | 30% | 3.7 | 9 (12-20 04:47Z) |
| us-west-2 | 698 | 14% | 2.5 | 9 (12-20 04:47Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        112921191999912999191113199991111111111111111111
ap-northeast-1   221143211112715121221111221122122121221112212222
ap-northeast-2   919991399999999999191199999996199999811999999999
ap-south-1       111111111111111112131111111111111122222221222222
ap-southeast-2   111111111111111111111111111111111111111111211111
ap-southeast-3   996118114183899151151111111111111111111111111111
us-east-1        111112232232112233223111123111111232222323391111
us-east-2        221122294899999991121222219962222642229223995329
us-west-2        331212121112591323333312329923424332323234562389
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 4 | 4 | 3 |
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
| ap-east-1 ape1-az1 | 207 | 4% | 1.4 | 1 (12-20 04:47Z) |
| ap-east-1 ape1-az2 | 483 | 68% | 6.8 | 1 (12-19 23:49Z) |
| ap-northeast-1 apne1-az1 | 193 | 11% | 2.0 | 1 (12-19 20:12Z) |
| ap-northeast-1 apne1-az4 | 324 | 35% | 4.1 | 1 (12-20 04:47Z) |
| ap-northeast-2 apne2-az1 | 543 | 66% | 6.7 | 9 (12-20 04:47Z) |
| ap-northeast-2 apne2-az3 | 614 | 68% | 6.8 | 9 (12-20 04:47Z) |
| ap-northeast-2 apne2-az4 | 652 | 73% | 7.2 | 9 (12-20 04:47Z) |
| ap-south-1 aps1-az1 | 233 | 9% | 1.8 | 1 (12-19 16:55Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 179 | 14% | 2.1 | 1 (12-19 20:12Z) |
| ap-southeast-2 apse2-az2 | 103 | 0% | 1.0 | 1 (12-19 20:12Z) |
| ap-southeast-3 apse3-az1 | 122 | 0% | 1.0 | 1 (12-20 04:47Z) |
| ap-southeast-3 apse3-az3 | 417 | 41% | 4.4 | 1 (12-19 20:12Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 179 | 2% | 1.3 | 1 (12-19 16:55Z) |
| us-east-1 use1-az4 | 261 | 15% | 2.5 | 1 (12-19 16:55Z) |
| us-east-1 use1-az5 | 214 | 21% | 2.8 | 1 (12-20 04:47Z) |
| us-east-1 use1-az6 | 192 | 17% | 2.5 | 9 (12-19 11:55Z) |
| us-east-2 use2-az1 | 303 | 43% | 4.6 | 6 (12-20 04:47Z) |
| us-east-2 use2-az2 | 339 | 51% | 5.3 | 9 (12-19 11:55Z) |
| us-east-2 use2-az3 | 372 | 48% | 5.1 | 9 (12-20 04:47Z) |
| us-west-2 usw2-az1 | 250 | 31% | 3.8 | 9 (12-20 04:47Z) |
| us-west-2 usw2-az2 | 172 | 15% | 2.3 | 1 (12-19 06:06Z) |
| us-west-2 usw2-az3 | 289 | 22% | 3.0 | 1 (12-19 16:55Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 698 | 78% | 7.7 | 9 (12-20 04:47Z) |
| ap-northeast-1 | 698 | 74% | 7.2 | 9 (12-20 04:47Z) |
| ap-northeast-2 | 698 | 100% | 9.0 | 9 (12-20 04:47Z) |
| ap-south-1 | 698 | 53% | 5.6 | 2 (12-20 04:47Z) |
| ap-southeast-2 | 698 | 37% | 4.3 | 9 (12-20 04:47Z) |
| ap-southeast-3 | 698 | 26% | 3.2 | 1 (12-20 04:47Z) |
| us-east-1 | 698 | 78% | 7.0 | 9 (12-20 04:47Z) |
| us-east-2 | 698 | 72% | 6.9 | 9 (12-20 04:47Z) |
| us-west-2 | 698 | 60% | 6.1 | 9 (12-20 04:47Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   993299919999999191999393999999199199932999999999
ap-northeast-2   999999999999999999999999999999699999991999999999
ap-south-1       111111114111111912141111111911111122222222222222
ap-southeast-2   991199919999999191919191992191111111111919699999
ap-southeast-3   996118114183799151151111111111111111111111111111
us-east-1        899968896899999999649648799996589899999769999999
us-east-2        888788899999999999999959999999985997899789999999
us-west-2        665545486859999984997699999999997995677868999999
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
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 470 | 89% | 8.3 | 9 (12-19 20:12Z) |
| ap-east-1 ape1-az2 | 415 | 90% | 8.4 | 9 (12-20 04:47Z) |
| ap-east-1 ape1-az3 | 447 | 90% | 8.4 | 9 (12-20 04:47Z) |
| ap-northeast-1 apne1-az1 | 279 | 96% | 8.7 | 9 (12-19 23:49Z) |
| ap-northeast-1 apne1-az2 | 280 | 90% | 8.4 | 9 (12-20 04:47Z) |
| ap-northeast-1 apne1-az4 | 357 | 99% | 8.9 | 9 (12-19 23:49Z) |
| ap-northeast-2 apne2-az1 | 535 | 100% | 9.0 | 9 (12-20 04:47Z) |
| ap-northeast-2 apne2-az2 | 149 | 89% | 8.3 | 9 (12-19 23:49Z) |
| ap-northeast-2 apne2-az3 | 551 | 100% | 9.0 | 9 (12-20 04:47Z) |
| ap-northeast-2 apne2-az4 | 436 | 89% | 8.3 | 9 (12-18 21:04Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 140 | 93% | 8.6 | 9 (12-19 16:55Z) |
| ap-southeast-2 apse2-az2 | 4 | 75% | 7.5 | 9 (12-19 20:12Z) |
| ap-southeast-2 apse2-az3 | 125 | 89% | 8.3 | 9 (12-20 04:47Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 167 | 99% | 8.9 | 9 (12-19 20:12Z) |
| us-east-1 use1-az4 | 197 | 91% | 8.4 | 9 (12-19 23:49Z) |
| us-east-1 use1-az5 | 147 | 99% | 8.9 | 9 (12-20 04:47Z) |
| us-east-1 use1-az6 | 189 | 94% | 8.6 | 9 (12-19 20:12Z) |
| us-east-2 use2-az1 | 259 | 98% | 8.8 | 9 (12-20 04:47Z) |
| us-east-2 use2-az2 | 274 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-2 use2-az3 | 300 | 97% | 8.8 | 9 (12-18 09:25Z) |
| us-west-2 usw2-az1 | 166 | 98% | 8.9 | 9 (12-20 04:47Z) |
| us-west-2 usw2-az2 | 135 | 92% | 8.4 | 9 (12-19 20:12Z) |
| us-west-2 usw2-az3 | 206 | 91% | 8.4 | 9 (12-20 04:47Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714900 | 2026-12-20T04:47:18Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.820100 | 2026-12-20T04:47:18Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.730100 | 2026-12-20T04:47:18Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.822000 | 2026-12-20T04:47:18Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.600800 | 2026-12-20T04:47:18Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.726400 | 2026-12-20T04:47:18Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.616000 | 2026-12-20T04:47:18Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.728400 | 2026-12-20T04:47:18Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.597600 | 2026-12-20T04:47:18Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.721100 | 2026-12-20T04:47:18Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.618000 | 2026-12-20T04:47:18Z |
| ap-south-1 | ap-south-1a | Windows | 0.332200 | 2026-12-20T04:47:18Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.818300 | 2026-12-20T04:47:18Z |
| ap-south-1 | ap-south-1b | Windows | 0.379500 | 2026-12-20T04:47:18Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.635300 | 2026-12-20T04:47:18Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.431300 | 2026-12-20T04:47:18Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.638700 | 2026-12-20T04:47:18Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.405300 | 2026-12-20T04:47:18Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.634700 | 2026-12-20T04:47:18Z |
| us-east-1 | us-east-1a | Windows | 0.306400 | 2026-12-20T04:47:18Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.929500 | 2026-12-20T04:47:18Z |
| us-east-1 | us-east-1b | Windows | 0.333700 | 2026-12-20T04:47:18Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.761300 | 2026-12-20T04:47:18Z |
| us-east-1 | us-east-1c | Windows | 0.301800 | 2026-12-20T04:47:18Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.703700 | 2026-12-20T04:47:18Z |
| us-east-1 | us-east-1d | Windows | 0.291400 | 2026-12-20T04:47:18Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.849200 | 2026-12-20T04:47:18Z |
| us-east-1 | us-east-1f | Windows | 0.295500 | 2026-12-20T04:47:18Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.684100 | 2026-12-20T04:47:18Z |
| us-east-2 | us-east-2a | Windows | 0.624500 | 2026-12-20T04:47:18Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.573300 | 2026-12-20T04:47:18Z |
| us-east-2 | us-east-2b | Windows | 0.629700 | 2026-12-20T04:47:18Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.548900 | 2026-12-20T04:47:18Z |
| us-east-2 | us-east-2c | Windows | 0.628200 | 2026-12-20T04:47:18Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.541300 | 2026-12-20T04:47:18Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-20T04:47:18Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.697400 | 2026-12-20T04:47:18Z |
| us-west-2 | us-west-2b | Windows | 0.315100 | 2026-12-20T04:47:18Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.486600 | 2026-12-20T04:47:18Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-20T04:47:18Z |
