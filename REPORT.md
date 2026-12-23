# Spot placement score log

Generated 2026-12-23 07:07 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 710 | 47% | 5.0 | 9 (12-23 07:07Z) |
| ap-northeast-1 | 710 | 20% | 3.0 | 1 (12-23 07:07Z) |
| ap-northeast-2 | 710 | 70% | 7.0 | 8 (12-23 07:07Z) |
| ap-south-1 | 710 | 5% | 1.8 | 1 (12-23 07:07Z) |
| ap-southeast-2 | 710 | 4% | 1.3 | 1 (12-23 07:07Z) |
| ap-southeast-3 | 710 | 25% | 3.2 | 1 (12-23 07:07Z) |
| us-east-1 | 710 | 13% | 2.8 | 1 (12-23 07:07Z) |
| us-east-2 | 710 | 31% | 3.7 | 9 (12-23 07:07Z) |
| us-west-2 | 710 | 15% | 2.6 | 9 (12-23 07:07Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        912999191113199991111111111111111111111111111119
ap-northeast-1   715121221111221122122121221112212222213222211221
ap-northeast-2   999999191199999996199999811999999999999999993998
ap-south-1       111112131111111111111122222221222222222222222211
ap-southeast-2   111111111111111111111111111111211111211111111111
ap-southeast-3   899151151111111111111111111111111111111111111111
us-east-1        112233223111123111111232222323391111123991392221
us-east-2        999991121222219962222642229223995329999992193229
us-west-2        591323333312329923424332323234562389999992599119
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 211 | 4% | 1.4 | 1 (12-23 00:23Z) |
| ap-east-1 ape1-az2 | 484 | 68% | 6.8 | 9 (12-23 07:07Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 326 | 35% | 4.1 | 1 (12-23 00:23Z) |
| ap-northeast-2 apne2-az1 | 551 | 66% | 6.7 | 3 (12-23 07:07Z) |
| ap-northeast-2 apne2-az3 | 620 | 68% | 6.8 | 5 (12-22 19:12Z) |
| ap-northeast-2 apne2-az4 | 664 | 73% | 7.3 | 6 (12-23 07:07Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 194 | 14% | 2.6 | 1 (12-23 00:23Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 104 | 0% | 1.0 | 1 (12-23 00:23Z) |
| ap-southeast-3 apse3-az1 | 124 | 0% | 1.0 | 1 (12-23 00:23Z) |
| ap-southeast-3 apse3-az3 | 420 | 41% | 4.4 | 1 (12-23 07:07Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 185 | 3% | 1.3 | 1 (12-23 00:23Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 218 | 22% | 2.9 | 1 (12-23 00:23Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 312 | 44% | 4.6 | 9 (12-23 07:07Z) |
| us-east-2 use2-az2 | 349 | 52% | 5.3 | 9 (12-23 07:07Z) |
| us-east-2 use2-az3 | 382 | 49% | 5.2 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az1 | 261 | 33% | 3.9 | 1 (12-23 00:23Z) |
| us-west-2 usw2-az2 | 177 | 16% | 2.4 | 4 (12-23 07:07Z) |
| us-west-2 usw2-az3 | 298 | 23% | 3.1 | 9 (12-23 07:07Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 710 | 78% | 7.7 | 9 (12-23 07:07Z) |
| ap-northeast-1 | 710 | 74% | 7.2 | 2 (12-23 07:07Z) |
| ap-northeast-2 | 710 | 100% | 9.0 | 9 (12-23 07:07Z) |
| ap-south-1 | 710 | 53% | 5.5 | 1 (12-23 07:07Z) |
| ap-southeast-2 | 710 | 37% | 4.3 | 1 (12-23 07:07Z) |
| ap-southeast-3 | 710 | 25% | 3.2 | 1 (12-23 07:07Z) |
| us-east-1 | 710 | 78% | 7.0 | 9 (12-23 07:07Z) |
| us-east-2 | 710 | 72% | 6.9 | 9 (12-23 07:07Z) |
| us-west-2 | 710 | 60% | 6.2 | 9 (12-23 07:07Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999191999393999999199199932999999999999949939932
ap-northeast-2   999999999999999999699999991999999999999999998999
ap-south-1       111912141111111911111122222222222222292922922211
ap-southeast-2   999191919191992191111111111919699999999118119911
ap-southeast-3   799151151111111111111111111111111111111111111111
us-east-1        999999649648799996589899999769999999999999999989
us-east-2        999999999959999999985997899789999999999999899889
us-west-2        999984997699999999997995677868999999999997899499
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 6 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 479 | 89% | 8.3 | 9 (12-23 07:07Z) |
| ap-east-1 ape1-az2 | 425 | 90% | 8.4 | 9 (12-23 07:07Z) |
| ap-east-1 ape1-az3 | 458 | 90% | 8.4 | 9 (12-23 07:07Z) |
| ap-northeast-1 apne1-az1 | 283 | 96% | 8.8 | 9 (12-22 19:12Z) |
| ap-northeast-1 apne1-az2 | 287 | 91% | 8.4 | 9 (12-22 19:12Z) |
| ap-northeast-1 apne1-az4 | 362 | 99% | 8.9 | 9 (12-22 19:12Z) |
| ap-northeast-2 apne2-az1 | 540 | 100% | 9.0 | 9 (12-22 19:12Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 558 | 100% | 9.0 | 3 (12-23 00:23Z) |
| ap-northeast-2 apne2-az4 | 442 | 89% | 8.4 | 9 (12-23 00:23Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 143 | 93% | 8.6 | 8 (12-22 19:12Z) |
| ap-southeast-2 apse2-az2 | 4 | 75% | 7.5 | 9 (12-19 20:12Z) |
| ap-southeast-2 apse2-az3 | 127 | 89% | 8.3 | 9 (12-20 16:04Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 168 | 99% | 8.9 | 9 (12-20 23:25Z) |
| us-east-1 use1-az4 | 200 | 90% | 8.4 | 3 (12-23 00:23Z) |
| us-east-1 use1-az5 | 151 | 99% | 8.9 | 9 (12-22 03:51Z) |
| us-east-1 use1-az6 | 193 | 94% | 8.6 | 9 (12-23 07:07Z) |
| us-east-2 use2-az1 | 267 | 98% | 8.8 | 9 (12-23 07:07Z) |
| us-east-2 use2-az2 | 278 | 99% | 8.9 | 9 (12-23 07:07Z) |
| us-east-2 use2-az3 | 305 | 97% | 8.8 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az1 | 173 | 98% | 8.9 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az2 | 139 | 92% | 8.4 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az3 | 214 | 92% | 8.4 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.704300 | 2026-12-23T07:07:36Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.786000 | 2026-12-23T07:07:36Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.722900 | 2026-12-23T07:07:36Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.784300 | 2026-12-23T07:07:36Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.609000 | 2026-12-23T07:07:36Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.701800 | 2026-12-23T07:07:36Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.624700 | 2026-12-23T07:07:36Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.698100 | 2026-12-23T07:07:36Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.601200 | 2026-12-23T07:07:36Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.684900 | 2026-12-23T07:07:36Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.588500 | 2026-12-23T07:07:36Z |
| ap-south-1 | ap-south-1a | Windows | 0.324500 | 2026-12-23T07:07:36Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.752100 | 2026-12-23T07:07:36Z |
| ap-south-1 | ap-south-1b | Windows | 0.368900 | 2026-12-23T07:07:36Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.633300 | 2026-12-23T07:07:36Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.452700 | 2026-12-23T07:07:36Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.607400 | 2026-12-23T07:07:36Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.396300 | 2026-12-23T07:07:36Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.607100 | 2026-12-23T07:07:36Z |
| us-east-1 | us-east-1a | Windows | 0.296300 | 2026-12-23T07:07:36Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.886800 | 2026-12-23T07:07:36Z |
| us-east-1 | us-east-1b | Windows | 0.344900 | 2026-12-23T07:07:36Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.713400 | 2026-12-23T07:07:36Z |
| us-east-1 | us-east-1c | Windows | 0.306500 | 2026-12-23T07:07:36Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.651100 | 2026-12-23T07:07:36Z |
| us-east-1 | us-east-1d | Windows | 0.286500 | 2026-12-23T07:07:36Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.788200 | 2026-12-23T07:07:36Z |
| us-east-1 | us-east-1f | Windows | 0.295900 | 2026-12-23T07:07:36Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.674500 | 2026-12-23T07:07:36Z |
| us-east-2 | us-east-2a | Windows | 0.593300 | 2026-12-23T07:07:36Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.609400 | 2026-12-23T07:07:36Z |
| us-east-2 | us-east-2b | Windows | 0.601500 | 2026-12-23T07:07:36Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.553800 | 2026-12-23T07:07:36Z |
| us-east-2 | us-east-2c | Windows | 0.595600 | 2026-12-23T07:07:36Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.516100 | 2026-12-23T07:07:36Z |
| us-west-2 | us-west-2a | Windows | 0.286800 | 2026-12-23T07:07:36Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.671100 | 2026-12-23T07:07:36Z |
| us-west-2 | us-west-2b | Windows | 0.308200 | 2026-12-23T07:07:36Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.500600 | 2026-12-23T07:07:36Z |
| us-west-2 | us-west-2c | Windows | 0.288000 | 2026-12-23T07:07:36Z |
