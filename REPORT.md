# Spot placement score log

Generated 2026-12-18 09:25 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 689 | 48% | 5.1 | 1 (12-18 09:25Z) |
| ap-northeast-1 | 689 | 21% | 3.0 | 1 (12-18 09:25Z) |
| ap-northeast-2 | 689 | 69% | 6.9 | 1 (12-18 09:25Z) |
| ap-south-1 | 689 | 6% | 1.8 | 2 (12-18 09:25Z) |
| ap-southeast-2 | 689 | 4% | 1.3 | 1 (12-18 09:25Z) |
| ap-southeast-3 | 689 | 26% | 3.2 | 1 (12-18 09:25Z) |
| us-east-1 | 689 | 13% | 2.8 | 2 (12-18 09:25Z) |
| us-east-2 | 689 | 30% | 3.6 | 9 (12-18 09:25Z) |
| us-west-2 | 689 | 14% | 2.5 | 3 (12-18 09:25Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999112921191999912999191113199991111111111
ap-northeast-1   199339991221143211112715121221111221122122121221
ap-northeast-2   119999999919991399999999999191199999996199999811
ap-south-1       111112211111111111111111112131111111111111122222
ap-southeast-2   111146513111111111111111111111111111111111111111
ap-southeast-3   999986899996118114183899151151111111111111111111
us-east-1        424323331111112232232112233223111123111111232222
us-east-2        223222322221122294899999991121222219962222642229
us-west-2        422111212331212121112591323333312329923424332323
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 203 | 4% | 1.4 | 1 (12-18 09:25Z) |
| ap-east-1 ape1-az2 | 479 | 69% | 6.8 | 1 (12-18 02:08Z) |
| ap-northeast-1 apne1-az1 | 190 | 12% | 2.1 | 1 (12-17 22:44Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 535 | 65% | 6.7 | 1 (12-18 02:08Z) |
| ap-northeast-2 apne2-az3 | 605 | 68% | 6.9 | 1 (12-17 22:44Z) |
| ap-northeast-2 apne2-az4 | 643 | 72% | 7.2 | 1 (12-18 02:08Z) |
| ap-south-1 aps1-az1 | 231 | 9% | 1.8 | 1 (12-18 09:25Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 175 | 14% | 2.1 | 1 (12-18 02:08Z) |
| ap-southeast-2 apse2-az2 | 101 | 0% | 1.0 | 1 (12-17 22:44Z) |
| ap-southeast-3 apse3-az1 | 119 | 0% | 1.0 | 1 (12-14 13:53Z) |
| ap-southeast-3 apse3-az3 | 413 | 41% | 4.5 | 1 (12-18 02:08Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 177 | 2% | 1.3 | 1 (12-18 09:25Z) |
| us-east-1 use1-az4 | 259 | 15% | 2.5 | 1 (12-18 09:25Z) |
| us-east-1 use1-az5 | 208 | 22% | 2.8 | 1 (12-18 02:08Z) |
| us-east-1 use1-az6 | 191 | 16% | 2.4 | 1 (12-18 09:25Z) |
| us-east-2 use2-az1 | 299 | 42% | 4.5 | 9 (12-18 09:25Z) |
| us-east-2 use2-az2 | 337 | 51% | 5.3 | 5 (12-18 09:25Z) |
| us-east-2 use2-az3 | 364 | 49% | 5.2 | 9 (12-18 09:25Z) |
| us-west-2 usw2-az1 | 243 | 31% | 3.8 | 1 (12-18 09:25Z) |
| us-west-2 usw2-az2 | 170 | 15% | 2.3 | 1 (12-18 02:08Z) |
| us-west-2 usw2-az3 | 288 | 22% | 3.0 | 1 (12-18 09:25Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 689 | 78% | 7.7 | 9 (12-18 09:25Z) |
| ap-northeast-1 | 689 | 74% | 7.1 | 2 (12-18 09:25Z) |
| ap-northeast-2 | 689 | 100% | 9.0 | 1 (12-18 09:25Z) |
| ap-south-1 | 689 | 54% | 5.6 | 2 (12-18 09:25Z) |
| ap-southeast-2 | 689 | 36% | 4.3 | 1 (12-18 09:25Z) |
| ap-southeast-3 | 689 | 26% | 3.2 | 1 (12-18 09:25Z) |
| us-east-1 | 689 | 78% | 6.9 | 9 (12-18 09:25Z) |
| us-east-2 | 689 | 72% | 6.9 | 9 (12-18 09:25Z) |
| us-west-2 | 689 | 59% | 6.1 | 7 (12-18 09:25Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999993299919999999191999393999999199199932
ap-northeast-2   999999999999999999999999999999999999999699999991
ap-south-1       111119911111111114111111912141111111911111122222
ap-southeast-2   999999999991199919999999191919191992191111111111
ap-southeast-3   999986899996118114183799151151111111111111111111
us-east-1        999999998899968896899999999649648799996589899999
us-east-2        999999998888788899999999999999959999999985997899
us-west-2        898494655665545486859999984997699999999997995677
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 466 | 88% | 8.3 | 9 (12-18 09:25Z) |
| ap-east-1 ape1-az2 | 407 | 90% | 8.4 | 9 (12-18 09:25Z) |
| ap-east-1 ape1-az3 | 440 | 90% | 8.4 | 9 (12-18 09:25Z) |
| ap-northeast-1 apne1-az1 | 275 | 96% | 8.7 | 9 (12-17 22:44Z) |
| ap-northeast-1 apne1-az2 | 271 | 90% | 8.4 | 9 (12-17 22:44Z) |
| ap-northeast-1 apne1-az4 | 352 | 99% | 8.9 | 2 (12-18 02:08Z) |
| ap-northeast-2 apne2-az1 | 526 | 100% | 9.0 | 9 (12-17 22:44Z) |
| ap-northeast-2 apne2-az2 | 146 | 89% | 8.3 | 9 (12-17 22:44Z) |
| ap-northeast-2 apne2-az3 | 545 | 100% | 9.0 | 9 (12-17 22:44Z) |
| ap-northeast-2 apne2-az4 | 434 | 89% | 8.3 | 8 (12-17 22:44Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 138 | 93% | 8.5 | 9 (12-14 13:53Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 122 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 166 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-1 use1-az4 | 195 | 91% | 8.4 | 9 (12-18 09:25Z) |
| us-east-1 use1-az5 | 141 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-1 use1-az6 | 187 | 94% | 8.6 | 9 (12-18 09:25Z) |
| us-east-2 use2-az1 | 255 | 98% | 8.9 | 9 (12-18 09:25Z) |
| us-east-2 use2-az2 | 274 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-2 use2-az3 | 300 | 97% | 8.8 | 9 (12-18 09:25Z) |
| us-west-2 usw2-az1 | 161 | 98% | 8.9 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az2 | 133 | 92% | 8.4 | 2 (12-18 02:08Z) |
| us-west-2 usw2-az3 | 201 | 91% | 8.4 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.722700 | 2026-12-18T09:25:26Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-18T09:25:26Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.730200 | 2026-12-18T09:25:26Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-18T09:25:26Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.604300 | 2026-12-18T09:25:26Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-18T09:25:26Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.619100 | 2026-12-18T09:25:26Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-18T09:25:26Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.604500 | 2026-12-18T09:25:26Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-18T09:25:26Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.654000 | 2026-12-18T09:25:26Z |
| ap-south-1 | ap-south-1a | Windows | 0.339300 | 2026-12-18T09:25:26Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.852400 | 2026-12-18T09:25:26Z |
| ap-south-1 | ap-south-1b | Windows | 0.379600 | 2026-12-18T09:25:26Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.636700 | 2026-12-18T09:25:26Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.427400 | 2026-12-18T09:25:26Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.657600 | 2026-12-18T09:25:26Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.410200 | 2026-12-18T09:25:26Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.664800 | 2026-12-18T09:25:26Z |
| us-east-1 | us-east-1a | Windows | 0.307800 | 2026-12-18T09:25:26Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.962000 | 2026-12-18T09:25:26Z |
| us-east-1 | us-east-1b | Windows | 0.330900 | 2026-12-18T09:25:26Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.795100 | 2026-12-18T09:25:26Z |
| us-east-1 | us-east-1c | Windows | 0.298800 | 2026-12-18T09:25:26Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.736100 | 2026-12-18T09:25:26Z |
| us-east-1 | us-east-1d | Windows | 0.291800 | 2026-12-18T09:25:26Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.880800 | 2026-12-18T09:25:26Z |
| us-east-1 | us-east-1f | Windows | 0.293000 | 2026-12-18T09:25:26Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.674400 | 2026-12-18T09:25:26Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-18T09:25:26Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.552100 | 2026-12-18T09:25:26Z |
| us-east-2 | us-east-2b | Windows | 0.637100 | 2026-12-18T09:25:26Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.544300 | 2026-12-18T09:25:26Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-18T09:25:26Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.563800 | 2026-12-18T09:25:26Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-18T09:25:26Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.717400 | 2026-12-18T09:25:26Z |
| us-west-2 | us-west-2b | Windows | 0.316900 | 2026-12-18T09:25:26Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.481700 | 2026-12-18T09:25:26Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-18T09:25:26Z |
