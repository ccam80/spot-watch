# Spot placement score log

Generated 2026-12-28 01:15 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 734 | 49% | 5.1 | 9 (12-28 01:15Z) |
| ap-northeast-1 | 734 | 20% | 2.9 | 1 (12-28 01:15Z) |
| ap-northeast-2 | 734 | 71% | 7.1 | 9 (12-28 01:15Z) |
| ap-south-1 | 734 | 5% | 1.8 | 1 (12-28 01:15Z) |
| ap-southeast-2 | 734 | 5% | 1.3 | 1 (12-28 01:15Z) |
| ap-southeast-3 | 734 | 27% | 3.3 | 1 (12-28 01:15Z) |
| us-east-1 | 734 | 15% | 3.0 | 9 (12-28 01:15Z) |
| us-east-2 | 734 | 33% | 3.9 | 9 (12-28 01:15Z) |
| us-west-2 | 734 | 18% | 2.8 | 9 (12-28 01:15Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111111111111111111119199999999999999999999999
ap-northeast-1   221112212222213222211221221122112211721111111111
ap-northeast-2   811999999999999999993998993999999999999999999999
ap-south-1       222221222222222222222211112221111111111111111111
ap-southeast-2   111111211111211111111111111111111111191181116311
ap-southeast-3   111111111111111111111111571317286956999698889891
us-east-1        222323391111123991392221212319929991199999999999
us-east-2        229223995329999992193229419999999999999999999999
us-west-2        323234562389999992599119749929999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 6 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 3 | 3 | 2 | 2 | 2 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 4 | 4 | 3 | 3 | 5 | 6 | 7 | 4 | 5 | 7 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 4 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 215 | 4% | 1.4 | 1 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 507 | 70% | 6.9 | 9 (12-28 01:15Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 331 | 35% | 4.1 | 6 (12-26 16:15Z) |
| ap-northeast-2 apne2-az1 | 556 | 66% | 6.7 | 4 (12-26 16:15Z) |
| ap-northeast-2 apne2-az3 | 622 | 68% | 6.8 | 2 (12-26 16:15Z) |
| ap-northeast-2 apne2-az4 | 686 | 74% | 7.3 | 9 (12-28 01:15Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 181 | 14% | 2.1 | 9 (12-26 20:47Z) |
| ap-southeast-2 apse2-az2 | 106 | 0% | 1.0 | 1 (12-26 09:44Z) |
| ap-southeast-3 apse3-az1 | 127 | 0% | 1.0 | 1 (12-25 02:59Z) |
| ap-southeast-3 apse3-az3 | 434 | 42% | 4.5 | 9 (12-28 00:34Z) |
| us-east-1 use1-az1 | 148 | 1% | 1.1 | 9 (12-27 07:03Z) |
| us-east-1 use1-az2 | 191 | 5% | 1.5 | 9 (12-27 07:03Z) |
| us-east-1 use1-az4 | 274 | 19% | 2.8 | 9 (12-28 01:15Z) |
| us-east-1 use1-az5 | 234 | 27% | 3.2 | 9 (12-28 01:15Z) |
| us-east-1 use1-az6 | 199 | 18% | 2.5 | 9 (12-27 07:03Z) |
| us-east-2 use2-az1 | 332 | 47% | 4.9 | 9 (12-28 01:15Z) |
| us-east-2 use2-az2 | 370 | 54% | 5.5 | 9 (12-28 01:15Z) |
| us-east-2 use2-az3 | 406 | 51% | 5.4 | 9 (12-28 01:15Z) |
| us-west-2 usw2-az1 | 283 | 37% | 4.2 | 9 (12-28 01:15Z) |
| us-west-2 usw2-az2 | 193 | 23% | 3.0 | 9 (12-28 01:15Z) |
| us-west-2 usw2-az3 | 317 | 28% | 3.5 | 9 (12-28 01:15Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 734 | 79% | 7.7 | 9 (12-28 01:15Z) |
| ap-northeast-1 | 734 | 75% | 7.2 | 9 (12-28 01:15Z) |
| ap-northeast-2 | 734 | 100% | 9.0 | 9 (12-28 01:15Z) |
| ap-south-1 | 734 | 51% | 5.4 | 1 (12-28 01:15Z) |
| ap-southeast-2 | 734 | 38% | 4.4 | 9 (12-28 01:15Z) |
| ap-southeast-3 | 734 | 27% | 3.3 | 1 (12-28 01:15Z) |
| us-east-1 | 734 | 79% | 7.1 | 9 (12-28 01:15Z) |
| us-east-2 | 734 | 73% | 7.0 | 9 (12-28 01:15Z) |
| us-west-2 | 734 | 62% | 6.3 | 9 (12-28 01:15Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   932999999999999949939932992399199999999999999999
ap-northeast-2   991999999999999999998999999999999999999999999999
ap-south-1       222222222222292922922211112221111111111111111111
ap-southeast-2   111919699999999118119911911991995429999199926399
ap-southeast-3   111111111111111111111111571317286956999698889891
us-east-1        999769999999999999999989899999999999999999999999
us-east-2        899789999999999999899889979999999999999999999999
us-west-2        677868999999999997899499989999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 4 | 5 | 7 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 5 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 6 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 490 | 89% | 8.3 | 9 (12-28 00:34Z) |
| ap-east-1 ape1-az2 | 433 | 91% | 8.4 | 9 (12-27 22:12Z) |
| ap-east-1 ape1-az3 | 476 | 91% | 8.4 | 9 (12-28 01:15Z) |
| ap-northeast-1 apne1-az1 | 289 | 96% | 8.8 | 9 (12-27 22:12Z) |
| ap-northeast-1 apne1-az2 | 300 | 91% | 8.4 | 9 (12-28 01:15Z) |
| ap-northeast-1 apne1-az4 | 372 | 99% | 8.9 | 9 (12-27 21:11Z) |
| ap-northeast-2 apne2-az1 | 552 | 100% | 9.0 | 9 (12-27 23:11Z) |
| ap-northeast-2 apne2-az2 | 154 | 90% | 8.3 | 9 (12-27 21:11Z) |
| ap-northeast-2 apne2-az3 | 566 | 100% | 9.0 | 9 (12-27 23:11Z) |
| ap-northeast-2 apne2-az4 | 450 | 90% | 8.4 | 9 (12-27 22:12Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 147 | 93% | 8.6 | 9 (12-28 00:34Z) |
| ap-southeast-2 apse2-az2 | 5 | 80% | 7.8 | 9 (12-24 10:07Z) |
| ap-southeast-2 apse2-az3 | 131 | 89% | 8.3 | 9 (12-27 14:27Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 88 | 49% | 5.7 | 9 (12-28 00:34Z) |
| us-east-1 use1-az1 | 49 | 65% | 6.5 | 9 (12-27 22:12Z) |
| us-east-1 use1-az2 | 182 | 99% | 8.9 | 9 (12-28 01:15Z) |
| us-east-1 use1-az4 | 206 | 91% | 8.4 | 9 (12-27 21:11Z) |
| us-east-1 use1-az5 | 166 | 99% | 8.9 | 9 (12-28 01:15Z) |
| us-east-1 use1-az6 | 206 | 94% | 8.6 | 9 (12-28 01:15Z) |
| us-east-2 use2-az1 | 284 | 98% | 8.8 | 9 (12-28 01:15Z) |
| us-east-2 use2-az2 | 287 | 99% | 8.9 | 9 (12-28 00:34Z) |
| us-east-2 use2-az3 | 316 | 97% | 8.8 | 9 (12-28 01:15Z) |
| us-west-2 usw2-az1 | 178 | 98% | 8.9 | 9 (12-27 22:12Z) |
| us-west-2 usw2-az2 | 155 | 93% | 8.5 | 9 (12-28 01:15Z) |
| us-west-2 usw2-az3 | 226 | 92% | 8.4 | 9 (12-28 01:15Z) |
| us-west-2 usw2-az4 | 3 | 100% | 9.0 | 9 (12-28 01:15Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.690400 | 2026-12-28T01:15:07Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.742100 | 2026-12-28T01:15:07Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.701100 | 2026-12-28T01:15:07Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.703900 | 2026-12-28T01:15:07Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.642500 | 2026-12-28T01:15:07Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.657000 | 2026-12-28T01:15:07Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.650300 | 2026-12-28T01:15:07Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.639100 | 2026-12-28T01:15:07Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.593700 | 2026-12-28T01:15:07Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.640800 | 2026-12-28T01:15:07Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.594500 | 2026-12-28T01:15:07Z |
| ap-south-1 | ap-south-1a | Windows | 0.313600 | 2026-12-28T01:15:07Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.684300 | 2026-12-28T01:15:07Z |
| ap-south-1 | ap-south-1b | Windows | 0.347800 | 2026-12-28T01:15:07Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.626900 | 2026-12-28T01:15:07Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.477400 | 2026-12-28T01:15:07Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.593300 | 2026-12-28T01:15:07Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.378500 | 2026-12-28T01:15:07Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.552000 | 2026-12-28T01:15:07Z |
| us-east-1 | us-east-1a | Windows | 0.286500 | 2026-12-28T01:15:07Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.822300 | 2026-12-28T01:15:07Z |
| us-east-1 | us-east-1b | Windows | 0.325000 | 2026-12-28T01:15:07Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.639600 | 2026-12-28T01:15:07Z |
| us-east-1 | us-east-1c | Windows | 0.296700 | 2026-12-28T01:15:07Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.590700 | 2026-12-28T01:15:07Z |
| us-east-1 | us-east-1d | Windows | 0.287300 | 2026-12-28T01:15:07Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.708600 | 2026-12-28T01:15:07Z |
| us-east-1 | us-east-1f | Windows | 0.292300 | 2026-12-28T01:15:07Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.613000 | 2026-12-28T01:15:07Z |
| us-east-2 | us-east-2a | Windows | 0.559800 | 2026-12-28T01:15:07Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.595400 | 2026-12-28T01:15:07Z |
| us-east-2 | us-east-2b | Windows | 0.563000 | 2026-12-28T01:15:07Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.514900 | 2026-12-28T01:15:07Z |
| us-east-2 | us-east-2c | Windows | 0.550700 | 2026-12-28T01:15:07Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.492500 | 2026-12-28T01:15:07Z |
| us-west-2 | us-west-2a | Windows | 0.296700 | 2026-12-28T01:15:07Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.634300 | 2026-12-28T01:15:07Z |
| us-west-2 | us-west-2b | Windows | 0.295400 | 2026-12-28T01:15:07Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.484300 | 2026-12-28T01:15:07Z |
| us-west-2 | us-west-2c | Windows | 0.299800 | 2026-12-28T01:15:07Z |
