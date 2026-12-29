# Spot placement score log

Generated 2026-12-29 19:12 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 776 | 51% | 5.3 | 9 (12-29 19:12Z) |
| ap-northeast-1 | 776 | 19% | 2.9 | 2 (12-29 19:12Z) |
| ap-northeast-2 | 776 | 72% | 7.1 | 9 (12-29 19:12Z) |
| ap-south-1 | 776 | 5% | 1.8 | 1 (12-29 19:12Z) |
| ap-southeast-2 | 776 | 5% | 1.4 | 1 (12-29 19:12Z) |
| ap-southeast-3 | 776 | 30% | 3.5 | 8 (12-29 19:12Z) |
| us-east-1 | 776 | 17% | 3.1 | 2 (12-29 19:12Z) |
| us-east-2 | 776 | 36% | 4.1 | 9 (12-29 19:12Z) |
| us-west-2 | 776 | 21% | 3.1 | 2 (12-29 19:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   111111111111222222222222222222222222222222222222
ap-northeast-2   999999999944289899999999999999999945676899999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   116311111111111118911111112111111111111118611111
ap-southeast-3   889891811731448599999988999998845571778899998868
us-east-1        999999999999922229992993999999999992222223222222
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999991913849999999699999999999992222
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 5 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 4 | 3 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 4 | 4 | 4 | 3 | 5 | 6 | 7 | 4 | 6 | 7 | 4 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 4 |
| us-west-2 | 3 | 3 | 4 | 4 | 3 | 3 | 4 | 4 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 218 | 4% | 1.4 | 1 (12-29 12:18Z) |
| ap-east-1 ape1-az2 | 549 | 72% | 7.0 | 9 (12-29 19:12Z) |
| ap-northeast-1 apne1-az1 | 199 | 11% | 2.0 | 1 (12-29 19:12Z) |
| ap-northeast-1 apne1-az4 | 333 | 35% | 4.1 | 1 (12-28 19:11Z) |
| ap-northeast-2 apne2-az1 | 565 | 66% | 6.7 | 2 (12-29 19:12Z) |
| ap-northeast-2 apne2-az3 | 630 | 68% | 6.8 | 3 (12-29 16:15Z) |
| ap-northeast-2 apne2-az4 | 727 | 75% | 7.4 | 9 (12-29 19:12Z) |
| ap-south-1 aps1-az1 | 243 | 9% | 1.8 | 1 (12-29 18:16Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 186 | 16% | 2.3 | 6 (12-29 14:14Z) |
| ap-southeast-2 apse2-az2 | 108 | 0% | 1.0 | 1 (12-29 19:12Z) |
| ap-southeast-3 apse3-az1 | 133 | 0% | 1.0 | 1 (12-29 17:12Z) |
| ap-southeast-3 apse3-az3 | 467 | 46% | 4.7 | 8 (12-29 19:12Z) |
| us-east-1 use1-az1 | 152 | 1% | 1.1 | 1 (12-29 19:12Z) |
| us-east-1 use1-az2 | 193 | 5% | 1.5 | 1 (12-29 12:18Z) |
| us-east-1 use1-az4 | 282 | 21% | 3.0 | 1 (12-29 14:14Z) |
| us-east-1 use1-az5 | 254 | 32% | 3.6 | 9 (12-29 05:22Z) |
| us-east-1 use1-az6 | 223 | 23% | 3.0 | 1 (12-29 18:16Z) |
| us-east-2 use2-az1 | 373 | 53% | 5.3 | 9 (12-29 19:12Z) |
| us-east-2 use2-az2 | 412 | 59% | 5.8 | 9 (12-29 19:12Z) |
| us-east-2 use2-az3 | 447 | 56% | 5.7 | 9 (12-29 19:12Z) |
| us-west-2 usw2-az1 | 313 | 43% | 4.6 | 9 (12-29 15:13Z) |
| us-west-2 usw2-az2 | 212 | 30% | 3.5 | 9 (12-29 11:13Z) |
| us-west-2 usw2-az3 | 346 | 33% | 3.8 | 1 (12-29 18:16Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 776 | 80% | 7.8 | 9 (12-29 19:12Z) |
| ap-northeast-1 | 776 | 76% | 7.3 | 9 (12-29 19:12Z) |
| ap-northeast-2 | 776 | 100% | 9.0 | 9 (12-29 19:12Z) |
| ap-south-1 | 776 | 48% | 5.1 | 1 (12-29 19:12Z) |
| ap-southeast-2 | 776 | 39% | 4.4 | 9 (12-29 19:12Z) |
| ap-southeast-3 | 776 | 30% | 3.5 | 8 (12-29 19:12Z) |
| us-east-1 | 776 | 80% | 7.2 | 9 (12-29 19:12Z) |
| us-east-2 | 776 | 75% | 7.1 | 9 (12-29 19:12Z) |
| us-west-2 | 776 | 64% | 6.4 | 9 (12-29 19:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999931229999999999999999999999999999999999
ap-northeast-2   999999999998699999999999999999999999899999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   926399111191119999951111132111191111999999999919
ap-southeast-3   889891811731448599999988999998845571778899998868
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 5 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 6 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 6 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 6 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 516 | 90% | 8.4 | 9 (12-29 19:12Z) |
| ap-east-1 ape1-az2 | 448 | 91% | 8.5 | 9 (12-29 18:16Z) |
| ap-east-1 ape1-az3 | 509 | 91% | 8.5 | 9 (12-29 19:12Z) |
| ap-northeast-1 apne1-az1 | 299 | 96% | 8.8 | 9 (12-29 19:12Z) |
| ap-northeast-1 apne1-az2 | 324 | 92% | 8.5 | 9 (12-29 19:12Z) |
| ap-northeast-1 apne1-az4 | 386 | 99% | 8.9 | 9 (12-29 19:12Z) |
| ap-northeast-2 apne2-az1 | 558 | 100% | 9.0 | 9 (12-29 19:12Z) |
| ap-northeast-2 apne2-az2 | 157 | 90% | 8.3 | 9 (12-29 19:12Z) |
| ap-northeast-2 apne2-az3 | 573 | 100% | 9.0 | 9 (12-29 18:16Z) |
| ap-northeast-2 apne2-az4 | 470 | 90% | 8.4 | 9 (12-29 18:16Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 153 | 93% | 8.6 | 9 (12-29 13:13Z) |
| ap-southeast-2 apse2-az2 | 6 | 83% | 8.0 | 9 (12-28 12:19Z) |
| ap-southeast-2 apse2-az3 | 140 | 90% | 8.4 | 9 (12-29 16:15Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 97 | 54% | 6.0 | 9 (12-29 14:14Z) |
| us-east-1 use1-az1 | 62 | 73% | 7.0 | 9 (12-29 14:14Z) |
| us-east-1 use1-az2 | 200 | 99% | 8.9 | 9 (12-29 17:12Z) |
| us-east-1 use1-az4 | 222 | 91% | 8.4 | 9 (12-29 17:12Z) |
| us-east-1 use1-az5 | 186 | 99% | 8.9 | 9 (12-29 17:12Z) |
| us-east-1 use1-az6 | 228 | 95% | 8.6 | 9 (12-29 18:16Z) |
| us-east-2 use2-az1 | 311 | 98% | 8.9 | 9 (12-29 19:12Z) |
| us-east-2 use2-az2 | 310 | 99% | 8.9 | 9 (12-29 17:12Z) |
| us-east-2 use2-az3 | 343 | 97% | 8.8 | 9 (12-29 19:12Z) |
| us-west-2 usw2-az1 | 197 | 98% | 8.9 | 9 (12-29 18:16Z) |
| us-west-2 usw2-az2 | 180 | 94% | 8.6 | 9 (12-29 19:12Z) |
| us-west-2 usw2-az3 | 251 | 93% | 8.5 | 9 (12-29 18:16Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.713100 | 2026-12-29T19:12:15Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.723200 | 2026-12-29T19:12:15Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.693500 | 2026-12-29T19:12:15Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.693600 | 2026-12-29T19:12:15Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.669700 | 2026-12-29T19:12:15Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.639700 | 2026-12-29T19:12:15Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.676000 | 2026-12-29T19:12:15Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.625400 | 2026-12-29T19:12:15Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596900 | 2026-12-29T19:12:15Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.622900 | 2026-12-29T19:12:15Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.610900 | 2026-12-29T19:12:15Z |
| ap-south-1 | ap-south-1a | Windows | 0.307400 | 2026-12-29T19:12:15Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.656500 | 2026-12-29T19:12:15Z |
| ap-south-1 | ap-south-1b | Windows | 0.340500 | 2026-12-29T19:12:15Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611100 | 2026-12-29T19:12:15Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.485200 | 2026-12-29T19:12:15Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-29T19:12:15Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.369300 | 2026-12-29T19:12:15Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.530800 | 2026-12-29T19:12:15Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-29T19:12:15Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.792800 | 2026-12-29T19:12:15Z |
| us-east-1 | us-east-1b | Windows | 0.320600 | 2026-12-29T19:12:15Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.620700 | 2026-12-29T19:12:15Z |
| us-east-1 | us-east-1c | Windows | 0.291100 | 2026-12-29T19:12:15Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.569900 | 2026-12-29T19:12:15Z |
| us-east-1 | us-east-1d | Windows | 0.286000 | 2026-12-29T19:12:15Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.672100 | 2026-12-29T19:12:15Z |
| us-east-1 | us-east-1f | Windows | 0.287900 | 2026-12-29T19:12:15Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.599200 | 2026-12-29T19:12:15Z |
| us-east-2 | us-east-2a | Windows | 0.546700 | 2026-12-29T19:12:15Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.571200 | 2026-12-29T19:12:15Z |
| us-east-2 | us-east-2b | Windows | 0.554500 | 2026-12-29T19:12:15Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.497100 | 2026-12-29T19:12:15Z |
| us-east-2 | us-east-2c | Windows | 0.539500 | 2026-12-29T19:12:15Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.496600 | 2026-12-29T19:12:15Z |
| us-west-2 | us-west-2a | Windows | 0.297700 | 2026-12-29T19:12:15Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.611800 | 2026-12-29T19:12:15Z |
| us-west-2 | us-west-2b | Windows | 0.298000 | 2026-12-29T19:12:15Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.489300 | 2026-12-29T19:12:15Z |
| us-west-2 | us-west-2c | Windows | 0.305300 | 2026-12-29T19:12:15Z |
