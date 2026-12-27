# Spot placement score log

Generated 2026-12-27 00:36 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 725 | 48% | 5.1 | 9 (12-27 00:36Z) |
| ap-northeast-1 | 725 | 20% | 3.0 | 1 (12-27 00:36Z) |
| ap-northeast-2 | 725 | 70% | 7.0 | 9 (12-27 00:36Z) |
| ap-south-1 | 725 | 5% | 1.8 | 1 (12-27 00:36Z) |
| ap-southeast-2 | 725 | 4% | 1.3 | 1 (12-27 00:36Z) |
| ap-southeast-3 | 725 | 26% | 3.2 | 9 (12-27 00:36Z) |
| us-east-1 | 725 | 14% | 2.9 | 9 (12-27 00:36Z) |
| us-east-2 | 725 | 32% | 3.8 | 9 (12-27 00:36Z) |
| us-west-2 | 725 | 17% | 2.7 | 9 (12-27 00:36Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        991111111111111111111111111111119199999999999999
ap-northeast-1   122122121221112212222213222211221221122112211721
ap-northeast-2   996199999811999999999999999993998993999999999999
ap-south-1       111111122222221222222222222222211112221111111111
ap-southeast-2   111111111111111211111211111111111111111111111191
ap-southeast-3   111111111111111111111111111111111571317286956999
us-east-1        111111232222323391111123991392221212319929991199
us-east-2        962222642229223995329999992193229419999999999999
us-west-2        923424332323234562389999992599119749929999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 6 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 3 | 3 | 2 | 2 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 4 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 7 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 4 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 215 | 4% | 1.4 | 1 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 498 | 69% | 6.8 | 9 (12-27 00:36Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 331 | 35% | 4.1 | 6 (12-26 16:15Z) |
| ap-northeast-2 apne2-az1 | 556 | 66% | 6.7 | 4 (12-26 16:15Z) |
| ap-northeast-2 apne2-az3 | 622 | 68% | 6.8 | 2 (12-26 16:15Z) |
| ap-northeast-2 apne2-az4 | 678 | 74% | 7.3 | 9 (12-27 00:36Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 181 | 14% | 2.1 | 9 (12-26 20:47Z) |
| ap-southeast-2 apse2-az2 | 106 | 0% | 1.0 | 1 (12-26 09:44Z) |
| ap-southeast-3 apse3-az1 | 127 | 0% | 1.0 | 1 (12-25 02:59Z) |
| ap-southeast-3 apse3-az3 | 431 | 42% | 4.5 | 9 (12-27 00:36Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 190 | 4% | 1.5 | 9 (12-27 00:36Z) |
| us-east-1 use1-az4 | 267 | 17% | 2.6 | 9 (12-27 00:36Z) |
| us-east-1 use1-az5 | 227 | 25% | 3.0 | 9 (12-27 00:36Z) |
| us-east-1 use1-az6 | 198 | 17% | 2.5 | 9 (12-26 20:47Z) |
| us-east-2 use2-az1 | 323 | 46% | 4.8 | 9 (12-27 00:36Z) |
| us-east-2 use2-az2 | 361 | 53% | 5.4 | 9 (12-26 20:47Z) |
| us-east-2 use2-az3 | 397 | 50% | 5.3 | 9 (12-27 00:36Z) |
| us-west-2 usw2-az1 | 274 | 35% | 4.0 | 9 (12-27 00:36Z) |
| us-west-2 usw2-az2 | 185 | 20% | 2.7 | 9 (12-27 00:36Z) |
| us-west-2 usw2-az3 | 308 | 26% | 3.3 | 9 (12-26 20:47Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 725 | 79% | 7.7 | 9 (12-27 00:36Z) |
| ap-northeast-1 | 725 | 74% | 7.2 | 9 (12-27 00:36Z) |
| ap-northeast-2 | 725 | 100% | 9.0 | 9 (12-27 00:36Z) |
| ap-south-1 | 725 | 52% | 5.4 | 1 (12-27 00:36Z) |
| ap-southeast-2 | 725 | 38% | 4.4 | 9 (12-27 00:36Z) |
| ap-southeast-3 | 725 | 26% | 3.2 | 9 (12-27 00:36Z) |
| us-east-1 | 725 | 79% | 7.0 | 9 (12-27 00:36Z) |
| us-east-2 | 725 | 73% | 7.0 | 9 (12-27 00:36Z) |
| us-west-2 | 725 | 61% | 6.2 | 9 (12-27 00:36Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999199199932999999999999949939932992399199999999
ap-northeast-2   999699999991999999999999999998999999999999999999
ap-south-1       911111122222222222222292922922211112221111111111
ap-southeast-2   191111111111919699999999118119911911991995429999
ap-southeast-3   111111111111111111111111111111111571317286956999
us-east-1        996589899999769999999999999999989899999999999999
us-east-2        999985997899789999999999999899889979999999999999
us-west-2        999997995677868999999999997899499989999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 4 | 5 | 7 | 7 | 7 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 7 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 6 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 488 | 89% | 8.3 | 9 (12-27 00:36Z) |
| ap-east-1 ape1-az2 | 430 | 90% | 8.4 | 9 (12-26 16:15Z) |
| ap-east-1 ape1-az3 | 470 | 91% | 8.4 | 9 (12-27 00:36Z) |
| ap-northeast-1 apne1-az1 | 287 | 96% | 8.8 | 9 (12-27 00:36Z) |
| ap-northeast-1 apne1-az2 | 295 | 91% | 8.4 | 9 (12-27 00:36Z) |
| ap-northeast-1 apne1-az4 | 369 | 99% | 8.9 | 9 (12-27 00:36Z) |
| ap-northeast-2 apne2-az1 | 546 | 100% | 9.0 | 9 (12-26 20:47Z) |
| ap-northeast-2 apne2-az2 | 151 | 89% | 8.3 | 9 (12-25 22:45Z) |
| ap-northeast-2 apne2-az3 | 563 | 100% | 9.0 | 9 (12-26 02:54Z) |
| ap-northeast-2 apne2-az4 | 448 | 90% | 8.4 | 9 (12-26 09:44Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 146 | 93% | 8.6 | 9 (12-26 16:15Z) |
| ap-southeast-2 apse2-az2 | 5 | 80% | 7.8 | 9 (12-24 10:07Z) |
| ap-southeast-2 apse2-az3 | 130 | 89% | 8.3 | 9 (12-26 16:15Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 85 | 47% | 5.6 | 9 (12-27 00:36Z) |
| us-east-1 use1-az1 | 46 | 63% | 6.3 | 9 (12-26 16:15Z) |
| us-east-1 use1-az2 | 178 | 99% | 8.9 | 9 (12-26 20:47Z) |
| us-east-1 use1-az4 | 204 | 91% | 8.4 | 9 (12-26 16:15Z) |
| us-east-1 use1-az5 | 158 | 99% | 8.9 | 9 (12-27 00:36Z) |
| us-east-1 use1-az6 | 202 | 94% | 8.6 | 9 (12-26 20:47Z) |
| us-east-2 use2-az1 | 278 | 98% | 8.8 | 9 (12-27 00:36Z) |
| us-east-2 use2-az2 | 283 | 99% | 8.9 | 9 (12-27 00:36Z) |
| us-east-2 use2-az3 | 314 | 97% | 8.8 | 9 (12-26 09:44Z) |
| us-west-2 usw2-az1 | 175 | 98% | 8.9 | 9 (12-26 16:15Z) |
| us-west-2 usw2-az2 | 149 | 93% | 8.5 | 9 (12-27 00:36Z) |
| us-west-2 usw2-az3 | 219 | 92% | 8.4 | 9 (12-26 20:47Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.687900 | 2026-12-27T00:36:42Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.749800 | 2026-12-27T00:36:42Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.710400 | 2026-12-27T00:36:42Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.718000 | 2026-12-27T00:36:42Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.628200 | 2026-12-27T00:36:42Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.662900 | 2026-12-27T00:36:42Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.637800 | 2026-12-27T00:36:42Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.650900 | 2026-12-27T00:36:42Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.594100 | 2026-12-27T00:36:42Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.649900 | 2026-12-27T00:36:42Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.584500 | 2026-12-27T00:36:42Z |
| ap-south-1 | ap-south-1a | Windows | 0.315400 | 2026-12-27T00:36:42Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.702200 | 2026-12-27T00:36:42Z |
| ap-south-1 | ap-south-1b | Windows | 0.350300 | 2026-12-27T00:36:42Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.629100 | 2026-12-27T00:36:42Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.475200 | 2026-12-27T00:36:42Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.597600 | 2026-12-27T00:36:42Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.382600 | 2026-12-27T00:36:42Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.564400 | 2026-12-27T00:36:42Z |
| us-east-1 | us-east-1a | Windows | 0.287800 | 2026-12-27T00:36:42Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.837200 | 2026-12-27T00:36:42Z |
| us-east-1 | us-east-1b | Windows | 0.327000 | 2026-12-27T00:36:42Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.659000 | 2026-12-27T00:36:42Z |
| us-east-1 | us-east-1c | Windows | 0.299000 | 2026-12-27T00:36:42Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.597000 | 2026-12-27T00:36:42Z |
| us-east-1 | us-east-1d | Windows | 0.287500 | 2026-12-27T00:36:42Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.734200 | 2026-12-27T00:36:42Z |
| us-east-1 | us-east-1f | Windows | 0.294100 | 2026-12-27T00:36:42Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.619700 | 2026-12-27T00:36:42Z |
| us-east-2 | us-east-2a | Windows | 0.569900 | 2026-12-27T00:36:42Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.608500 | 2026-12-27T00:36:42Z |
| us-east-2 | us-east-2b | Windows | 0.573300 | 2026-12-27T00:36:42Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.522200 | 2026-12-27T00:36:42Z |
| us-east-2 | us-east-2c | Windows | 0.559700 | 2026-12-27T00:36:42Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.495200 | 2026-12-27T00:36:42Z |
| us-west-2 | us-west-2a | Windows | 0.294500 | 2026-12-27T00:36:42Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.640000 | 2026-12-27T00:36:42Z |
| us-west-2 | us-west-2b | Windows | 0.298600 | 2026-12-27T00:36:42Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.487500 | 2026-12-27T00:36:42Z |
| us-west-2 | us-west-2c | Windows | 0.295900 | 2026-12-27T00:36:42Z |
