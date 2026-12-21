# Spot placement score log

Generated 2026-12-21 14:56 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 704 | 47% | 5.0 | 1 (12-21 14:56Z) |
| ap-northeast-1 | 704 | 20% | 3.0 | 2 (12-21 14:56Z) |
| ap-northeast-2 | 704 | 70% | 7.0 | 9 (12-21 14:56Z) |
| ap-south-1 | 704 | 6% | 1.8 | 2 (12-21 14:56Z) |
| ap-southeast-2 | 704 | 4% | 1.3 | 1 (12-21 14:56Z) |
| ap-southeast-3 | 704 | 26% | 3.2 | 1 (12-21 14:56Z) |
| us-east-1 | 704 | 13% | 2.8 | 1 (12-21 14:56Z) |
| us-east-2 | 704 | 31% | 3.7 | 2 (12-21 14:56Z) |
| us-west-2 | 704 | 15% | 2.6 | 2 (12-21 14:56Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        191999912999191113199991111111111111111111111111
ap-northeast-1   211112715121221111221122122121221112212222213222
ap-northeast-2   399999999999191199999996199999811999999999999999
ap-south-1       111111111112131111111111111122222221222222222222
ap-southeast-2   111111111111111111111111111111111111211111211111
ap-southeast-3   114183899151151111111111111111111111111111111111
us-east-1        232232112233223111123111111232222323391111123991
us-east-2        294899999991121222219962222642229223995329999992
us-west-2        121112591323333312329923424332323234562389999992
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
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 208 | 4% | 1.4 | 1 (12-21 14:56Z) |
| ap-east-1 ape1-az2 | 483 | 68% | 6.8 | 1 (12-19 23:49Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 325 | 35% | 4.1 | 1 (12-21 05:20Z) |
| ap-northeast-2 apne2-az1 | 547 | 66% | 6.8 | 9 (12-21 14:56Z) |
| ap-northeast-2 apne2-az3 | 618 | 68% | 6.8 | 2 (12-21 14:56Z) |
| ap-northeast-2 apne2-az4 | 658 | 73% | 7.3 | 9 (12-21 14:56Z) |
| ap-south-1 aps1-az1 | 234 | 9% | 1.8 | 1 (12-21 14:56Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 103 | 0% | 1.0 | 1 (12-19 20:12Z) |
| ap-southeast-3 apse3-az1 | 122 | 0% | 1.0 | 1 (12-20 04:47Z) |
| ap-southeast-3 apse3-az3 | 418 | 41% | 4.4 | 1 (12-20 16:04Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 181 | 3% | 1.3 | 1 (12-21 14:56Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 216 | 22% | 2.9 | 9 (12-21 05:20Z) |
| us-east-1 use1-az6 | 194 | 17% | 2.5 | 1 (12-21 14:56Z) |
| us-east-2 use2-az1 | 308 | 44% | 4.6 | 9 (12-21 05:20Z) |
| us-east-2 use2-az2 | 345 | 52% | 5.3 | 1 (12-21 14:56Z) |
| us-east-2 use2-az3 | 377 | 49% | 5.2 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az1 | 256 | 32% | 3.9 | 1 (12-21 14:56Z) |
| us-west-2 usw2-az2 | 175 | 17% | 2.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az3 | 294 | 23% | 3.1 | 1 (12-21 14:56Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 704 | 78% | 7.7 | 9 (12-21 14:56Z) |
| ap-northeast-1 | 704 | 75% | 7.2 | 9 (12-21 14:56Z) |
| ap-northeast-2 | 704 | 100% | 9.0 | 9 (12-21 14:56Z) |
| ap-south-1 | 704 | 53% | 5.5 | 2 (12-21 14:56Z) |
| ap-southeast-2 | 704 | 37% | 4.3 | 8 (12-21 14:56Z) |
| ap-southeast-3 | 704 | 26% | 3.2 | 1 (12-21 14:56Z) |
| us-east-1 | 704 | 78% | 7.0 | 9 (12-21 14:56Z) |
| us-east-2 | 704 | 72% | 6.9 | 9 (12-21 14:56Z) |
| us-west-2 | 704 | 60% | 6.2 | 7 (12-21 14:56Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   919999999191999393999999199199932999999999999949
ap-northeast-2   999999999999999999999999699999991999999999999999
ap-south-1       114111111912141111111911111122222222222222292922
ap-southeast-2   919999999191919191992191111111111919699999999118
ap-southeast-3   114183799151151111111111111111111111111111111111
us-east-1        896899999999649648799996589899999769999999999999
us-east-2        899999999999999959999999985997899789999999999999
us-west-2        486859999984997699999999997995677868999999999997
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
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 473 | 89% | 8.3 | 9 (12-21 14:56Z) |
| ap-east-1 ape1-az2 | 420 | 90% | 8.4 | 9 (12-21 14:56Z) |
| ap-east-1 ape1-az3 | 452 | 90% | 8.4 | 9 (12-21 14:56Z) |
| ap-northeast-1 apne1-az1 | 281 | 96% | 8.8 | 9 (12-21 14:56Z) |
| ap-northeast-1 apne1-az2 | 284 | 90% | 8.4 | 9 (12-21 14:56Z) |
| ap-northeast-1 apne1-az4 | 359 | 99% | 8.9 | 9 (12-21 14:56Z) |
| ap-northeast-2 apne2-az1 | 538 | 100% | 9.0 | 9 (12-21 14:56Z) |
| ap-northeast-2 apne2-az2 | 149 | 89% | 8.3 | 9 (12-19 23:49Z) |
| ap-northeast-2 apne2-az3 | 555 | 100% | 9.0 | 9 (12-21 14:56Z) |
| ap-northeast-2 apne2-az4 | 439 | 89% | 8.3 | 9 (12-21 14:56Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 141 | 93% | 8.6 | 9 (12-20 19:57Z) |
| ap-southeast-2 apse2-az2 | 4 | 75% | 7.5 | 9 (12-19 20:12Z) |
| ap-southeast-2 apse2-az3 | 127 | 89% | 8.3 | 9 (12-20 16:04Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 168 | 99% | 8.9 | 9 (12-20 23:25Z) |
| us-east-1 use1-az4 | 198 | 91% | 8.4 | 9 (12-20 23:25Z) |
| us-east-1 use1-az5 | 150 | 99% | 8.9 | 9 (12-21 05:20Z) |
| us-east-1 use1-az6 | 191 | 94% | 8.6 | 9 (12-21 05:20Z) |
| us-east-2 use2-az1 | 264 | 98% | 8.8 | 9 (12-21 14:56Z) |
| us-east-2 use2-az2 | 276 | 99% | 8.9 | 9 (12-21 05:20Z) |
| us-east-2 use2-az3 | 301 | 97% | 8.8 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az1 | 170 | 98% | 8.9 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az2 | 137 | 92% | 8.4 | 9 (12-20 23:25Z) |
| us-west-2 usw2-az3 | 210 | 91% | 8.4 | 9 (12-21 05:20Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714100 | 2026-12-21T14:56:38Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.812400 | 2026-12-21T14:56:38Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.735100 | 2026-12-21T14:56:38Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.801700 | 2026-12-21T14:56:38Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.609000 | 2026-12-21T14:56:38Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.714900 | 2026-12-21T14:56:38Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.621300 | 2026-12-21T14:56:38Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.709200 | 2026-12-21T14:56:38Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.601000 | 2026-12-21T14:56:38Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.710100 | 2026-12-21T14:56:38Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.603200 | 2026-12-21T14:56:38Z |
| ap-south-1 | ap-south-1a | Windows | 0.327600 | 2026-12-21T14:56:38Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.790100 | 2026-12-21T14:56:38Z |
| ap-south-1 | ap-south-1b | Windows | 0.372100 | 2026-12-21T14:56:38Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.643100 | 2026-12-21T14:56:38Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.442400 | 2026-12-21T14:56:38Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.624400 | 2026-12-21T14:56:38Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.401600 | 2026-12-21T14:56:38Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.619500 | 2026-12-21T14:56:38Z |
| us-east-1 | us-east-1a | Windows | 0.301500 | 2026-12-21T14:56:38Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.908500 | 2026-12-21T14:56:38Z |
| us-east-1 | us-east-1b | Windows | 0.339600 | 2026-12-21T14:56:38Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.736400 | 2026-12-21T14:56:38Z |
| us-east-1 | us-east-1c | Windows | 0.306400 | 2026-12-21T14:56:38Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.682300 | 2026-12-21T14:56:38Z |
| us-east-1 | us-east-1d | Windows | 0.289400 | 2026-12-21T14:56:38Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.824700 | 2026-12-21T14:56:38Z |
| us-east-1 | us-east-1f | Windows | 0.298700 | 2026-12-21T14:56:38Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.682900 | 2026-12-21T14:56:38Z |
| us-east-2 | us-east-2a | Windows | 0.612700 | 2026-12-21T14:56:38Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.589900 | 2026-12-21T14:56:38Z |
| us-east-2 | us-east-2b | Windows | 0.618300 | 2026-12-21T14:56:38Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.562100 | 2026-12-21T14:56:38Z |
| us-east-2 | us-east-2c | Windows | 0.608000 | 2026-12-21T14:56:38Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.537000 | 2026-12-21T14:56:38Z |
| us-west-2 | us-west-2a | Windows | 0.284900 | 2026-12-21T14:56:38Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.682700 | 2026-12-21T14:56:38Z |
| us-west-2 | us-west-2b | Windows | 0.310700 | 2026-12-21T14:56:38Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.506100 | 2026-12-21T14:56:38Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-21T14:56:38Z |
