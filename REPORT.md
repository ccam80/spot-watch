# Spot placement score log

Generated 2026-12-22 11:23 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 707 | 47% | 5.0 | 1 (12-22 11:23Z) |
| ap-northeast-1 | 707 | 20% | 3.0 | 1 (12-22 11:23Z) |
| ap-northeast-2 | 707 | 70% | 7.0 | 3 (12-22 11:23Z) |
| ap-south-1 | 707 | 6% | 1.8 | 2 (12-22 11:23Z) |
| ap-southeast-2 | 707 | 4% | 1.3 | 1 (12-22 11:23Z) |
| ap-southeast-3 | 707 | 26% | 3.2 | 1 (12-22 11:23Z) |
| us-east-1 | 707 | 13% | 2.8 | 2 (12-22 11:23Z) |
| us-east-2 | 707 | 31% | 3.7 | 3 (12-22 11:23Z) |
| us-west-2 | 707 | 15% | 2.6 | 9 (12-22 11:23Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999912999191113199991111111111111111111111111111
ap-northeast-1   112715121221111221122122121221112212222213222211
ap-northeast-2   999999999191199999996199999811999999999999999993
ap-south-1       111111112131111111111111122222221222222222222222
ap-southeast-2   111111111111111111111111111111111211111211111111
ap-southeast-3   183899151151111111111111111111111111111111111111
us-east-1        232112233223111123111111232222323391111123991392
us-east-2        899999991121222219962222642229223995329999992193
us-west-2        112591323333312329923424332323234562389999992599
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
| ap-east-1 ape1-az1 | 210 | 4% | 1.4 | 1 (12-22 11:23Z) |
| ap-east-1 ape1-az2 | 483 | 68% | 6.8 | 1 (12-19 23:49Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 325 | 35% | 4.1 | 1 (12-21 05:20Z) |
| ap-northeast-2 apne2-az1 | 548 | 66% | 6.8 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 619 | 68% | 6.8 | 1 (12-22 11:23Z) |
| ap-northeast-2 apne2-az4 | 661 | 73% | 7.3 | 3 (12-22 11:23Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 103 | 0% | 1.0 | 1 (12-19 20:12Z) |
| ap-southeast-3 apse3-az1 | 122 | 0% | 1.0 | 1 (12-20 04:47Z) |
| ap-southeast-3 apse3-az3 | 419 | 41% | 4.4 | 1 (12-21 22:31Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 183 | 3% | 1.3 | 1 (12-22 11:23Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 217 | 23% | 2.9 | 9 (12-22 03:51Z) |
| us-east-1 use1-az6 | 196 | 17% | 2.5 | 1 (12-22 11:23Z) |
| us-east-2 use2-az1 | 310 | 44% | 4.6 | 9 (12-22 03:51Z) |
| us-east-2 use2-az2 | 348 | 51% | 5.3 | 1 (12-22 11:23Z) |
| us-east-2 use2-az3 | 380 | 49% | 5.2 | 1 (12-22 11:23Z) |
| us-west-2 usw2-az1 | 259 | 33% | 3.9 | 9 (12-22 11:23Z) |
| us-west-2 usw2-az2 | 176 | 16% | 2.4 | 1 (12-21 22:31Z) |
| us-west-2 usw2-az3 | 296 | 23% | 3.1 | 1 (12-22 11:23Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 707 | 78% | 7.7 | 9 (12-22 11:23Z) |
| ap-northeast-1 | 707 | 75% | 7.2 | 9 (12-22 11:23Z) |
| ap-northeast-2 | 707 | 100% | 9.0 | 8 (12-22 11:23Z) |
| ap-south-1 | 707 | 53% | 5.5 | 2 (12-22 11:23Z) |
| ap-southeast-2 | 707 | 37% | 4.3 | 9 (12-22 11:23Z) |
| ap-southeast-3 | 707 | 26% | 3.2 | 1 (12-22 11:23Z) |
| us-east-1 | 707 | 78% | 7.0 | 9 (12-22 11:23Z) |
| us-east-2 | 707 | 72% | 6.9 | 9 (12-22 11:23Z) |
| us-west-2 | 707 | 60% | 6.2 | 9 (12-22 11:23Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999191999393999999199199932999999999999949939
ap-northeast-2   999999999999999999999699999991999999999999999998
ap-south-1       111111912141111111911111122222222222222292922922
ap-southeast-2   999999191919191992191111111111919699999999118119
ap-southeast-3   183799151151111111111111111111111111111111111111
us-east-1        899999999649648799996589899999769999999999999999
us-east-2        999999999999959999999985997899789999999999999899
us-west-2        859999984997699999999997995677868999999999997899
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 6 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 476 | 89% | 8.3 | 9 (12-22 11:23Z) |
| ap-east-1 ape1-az2 | 422 | 90% | 8.4 | 9 (12-22 03:51Z) |
| ap-east-1 ape1-az3 | 455 | 90% | 8.4 | 9 (12-22 11:23Z) |
| ap-northeast-1 apne1-az1 | 282 | 96% | 8.8 | 9 (12-21 22:31Z) |
| ap-northeast-1 apne1-az2 | 286 | 91% | 8.4 | 9 (12-22 11:23Z) |
| ap-northeast-1 apne1-az4 | 361 | 99% | 8.9 | 9 (12-22 11:23Z) |
| ap-northeast-2 apne2-az1 | 539 | 100% | 9.0 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 556 | 100% | 9.0 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az4 | 440 | 89% | 8.3 | 9 (12-22 03:51Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 142 | 93% | 8.6 | 9 (12-22 11:23Z) |
| ap-southeast-2 apse2-az2 | 4 | 75% | 7.5 | 9 (12-19 20:12Z) |
| ap-southeast-2 apse2-az3 | 127 | 89% | 8.3 | 9 (12-20 16:04Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 168 | 99% | 8.9 | 9 (12-20 23:25Z) |
| us-east-1 use1-az4 | 199 | 91% | 8.4 | 9 (12-22 11:23Z) |
| us-east-1 use1-az5 | 151 | 99% | 8.9 | 9 (12-22 03:51Z) |
| us-east-1 use1-az6 | 192 | 94% | 8.6 | 9 (12-22 11:23Z) |
| us-east-2 use2-az1 | 266 | 98% | 8.8 | 9 (12-22 11:23Z) |
| us-east-2 use2-az2 | 277 | 99% | 8.9 | 9 (12-22 03:51Z) |
| us-east-2 use2-az3 | 303 | 97% | 8.8 | 9 (12-22 11:23Z) |
| us-west-2 usw2-az1 | 171 | 98% | 8.9 | 9 (12-22 03:51Z) |
| us-west-2 usw2-az2 | 137 | 92% | 8.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az3 | 212 | 92% | 8.4 | 9 (12-22 11:23Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.709800 | 2026-12-22T11:23:51Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.794100 | 2026-12-22T11:23:51Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.723300 | 2026-12-22T11:23:51Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.789000 | 2026-12-22T11:23:51Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.613600 | 2026-12-22T11:23:51Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.713400 | 2026-12-22T11:23:51Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.626500 | 2026-12-22T11:23:51Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.706300 | 2026-12-22T11:23:51Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.601700 | 2026-12-22T11:23:51Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.700700 | 2026-12-22T11:23:51Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.592200 | 2026-12-22T11:23:51Z |
| ap-south-1 | ap-south-1a | Windows | 0.326500 | 2026-12-22T11:23:51Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.767200 | 2026-12-22T11:23:51Z |
| ap-south-1 | ap-south-1b | Windows | 0.369500 | 2026-12-22T11:23:51Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.638600 | 2026-12-22T11:23:51Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.447400 | 2026-12-22T11:23:51Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.616800 | 2026-12-22T11:23:51Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.399600 | 2026-12-22T11:23:51Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.611000 | 2026-12-22T11:23:51Z |
| us-east-1 | us-east-1a | Windows | 0.298100 | 2026-12-22T11:23:51Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.895900 | 2026-12-22T11:23:51Z |
| us-east-1 | us-east-1b | Windows | 0.343500 | 2026-12-22T11:23:51Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.724100 | 2026-12-22T11:23:51Z |
| us-east-1 | us-east-1c | Windows | 0.308200 | 2026-12-22T11:23:51Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.669000 | 2026-12-22T11:23:51Z |
| us-east-1 | us-east-1d | Windows | 0.288000 | 2026-12-22T11:23:51Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.809800 | 2026-12-22T11:23:51Z |
| us-east-1 | us-east-1f | Windows | 0.298400 | 2026-12-22T11:23:51Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.685700 | 2026-12-22T11:23:51Z |
| us-east-2 | us-east-2a | Windows | 0.603300 | 2026-12-22T11:23:51Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.599600 | 2026-12-22T11:23:51Z |
| us-east-2 | us-east-2b | Windows | 0.607600 | 2026-12-22T11:23:51Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.564300 | 2026-12-22T11:23:51Z |
| us-east-2 | us-east-2c | Windows | 0.598900 | 2026-12-22T11:23:51Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.526800 | 2026-12-22T11:23:51Z |
| us-west-2 | us-west-2a | Windows | 0.285400 | 2026-12-22T11:23:51Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.678700 | 2026-12-22T11:23:51Z |
| us-west-2 | us-west-2b | Windows | 0.309400 | 2026-12-22T11:23:51Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.507600 | 2026-12-22T11:23:51Z |
| us-west-2 | us-west-2c | Windows | 0.285600 | 2026-12-22T11:23:51Z |
