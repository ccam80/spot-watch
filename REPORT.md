# Spot placement score log

Generated 2026-12-17 18:20 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 686 | 49% | 5.1 | 1 (12-17 18:20Z) |
| ap-northeast-1 | 686 | 21% | 3.0 | 1 (12-17 18:20Z) |
| ap-northeast-2 | 686 | 69% | 7.0 | 9 (12-17 18:20Z) |
| ap-south-1 | 686 | 6% | 1.8 | 2 (12-17 18:20Z) |
| ap-southeast-2 | 686 | 5% | 1.3 | 1 (12-17 18:20Z) |
| ap-southeast-3 | 686 | 26% | 3.2 | 1 (12-17 18:20Z) |
| us-east-1 | 686 | 13% | 2.8 | 2 (12-17 18:20Z) |
| us-east-2 | 686 | 30% | 3.6 | 2 (12-17 18:20Z) |
| us-west-2 | 686 | 14% | 2.5 | 2 (12-17 18:20Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999112921191999912999191113199991111111
ap-northeast-1   111199339991221143211112715121221111221122122121
ap-northeast-2   169119999999919991399999999999191199999996199999
ap-south-1       111111112211111111111111111112131111111111111122
ap-southeast-2   111111146513111111111111111111111111111111111111
ap-southeast-3   188999986899996118114183899151151111111111111111
us-east-1        333424323331111112232232112233223111123111111232
us-east-2        149223222322221122294899999991121222219962222642
us-west-2        114422111212331212121112591323333312329923424332
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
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
| ap-east-1 ape1-az1 | 202 | 4% | 1.4 | 1 (12-17 05:40Z) |
| ap-east-1 ape1-az2 | 478 | 69% | 6.8 | 1 (12-17 18:20Z) |
| ap-northeast-1 apne1-az1 | 189 | 12% | 2.1 | 1 (12-17 12:51Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 534 | 66% | 6.7 | 9 (12-17 18:20Z) |
| ap-northeast-2 apne2-az3 | 604 | 68% | 6.9 | 8 (12-17 18:20Z) |
| ap-northeast-2 apne2-az4 | 641 | 72% | 7.2 | 9 (12-17 18:20Z) |
| ap-south-1 aps1-az1 | 229 | 9% | 1.8 | 1 (12-17 12:51Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 173 | 14% | 2.1 | 1 (12-17 18:20Z) |
| ap-southeast-2 apse2-az2 | 100 | 0% | 1.0 | 1 (12-17 12:51Z) |
| ap-southeast-3 apse3-az1 | 119 | 0% | 1.0 | 1 (12-14 13:53Z) |
| ap-southeast-3 apse3-az3 | 411 | 42% | 4.5 | 1 (12-17 18:20Z) |
| us-east-1 use1-az1 | 145 | 0% | 1.0 | 1 (12-16 17:02Z) |
| us-east-1 use1-az2 | 175 | 2% | 1.3 | 1 (12-17 18:20Z) |
| us-east-1 use1-az4 | 258 | 15% | 2.5 | 1 (12-16 17:02Z) |
| us-east-1 use1-az5 | 206 | 22% | 2.9 | 1 (12-17 18:20Z) |
| us-east-1 use1-az6 | 190 | 16% | 2.4 | 1 (12-17 05:40Z) |
| us-east-2 use2-az1 | 298 | 42% | 4.5 | 1 (12-16 17:02Z) |
| us-east-2 use2-az2 | 336 | 51% | 5.3 | 1 (12-17 05:40Z) |
| us-east-2 use2-az3 | 361 | 49% | 5.2 | 1 (12-17 18:20Z) |
| us-west-2 usw2-az1 | 241 | 32% | 3.8 | 1 (12-17 12:51Z) |
| us-west-2 usw2-az2 | 169 | 15% | 2.4 | 1 (12-17 18:20Z) |
| us-west-2 usw2-az3 | 287 | 22% | 3.0 | 1 (12-17 05:40Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 686 | 78% | 7.7 | 9 (12-17 18:20Z) |
| ap-northeast-1 | 686 | 74% | 7.2 | 9 (12-17 18:20Z) |
| ap-northeast-2 | 686 | 100% | 9.0 | 9 (12-17 18:20Z) |
| ap-south-1 | 686 | 54% | 5.6 | 2 (12-17 18:20Z) |
| ap-southeast-2 | 686 | 36% | 4.3 | 1 (12-17 18:20Z) |
| ap-southeast-3 | 686 | 26% | 3.2 | 1 (12-17 18:20Z) |
| us-east-1 | 686 | 78% | 6.9 | 9 (12-17 18:20Z) |
| us-east-2 | 686 | 71% | 6.9 | 7 (12-17 18:20Z) |
| us-west-2 | 686 | 59% | 6.1 | 5 (12-17 18:20Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   599999999999993299919999999191999393999999199199
ap-northeast-2   999999999999999999999999999999999999999999699999
ap-south-1       111111119911111111114111111912141111111911111122
ap-southeast-2   999999999999991199919999999191919191992191111111
ap-southeast-3   188999986899996118114183799151151111111111111111
us-east-1        999999999998899968896899999999649648799996589899
us-east-2        999999999998888788899999999999999959999999985997
us-west-2        498898494655665545486859999984997699999999997995
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 463 | 88% | 8.3 | 9 (12-17 18:20Z) |
| ap-east-1 ape1-az2 | 404 | 90% | 8.4 | 9 (12-17 18:20Z) |
| ap-east-1 ape1-az3 | 437 | 90% | 8.4 | 9 (12-17 18:20Z) |
| ap-northeast-1 apne1-az1 | 274 | 96% | 8.7 | 9 (12-17 18:20Z) |
| ap-northeast-1 apne1-az2 | 270 | 90% | 8.4 | 9 (12-17 18:20Z) |
| ap-northeast-1 apne1-az4 | 350 | 99% | 8.9 | 9 (12-17 18:20Z) |
| ap-northeast-2 apne2-az1 | 525 | 100% | 9.0 | 9 (12-17 18:20Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 544 | 100% | 9.0 | 9 (12-17 18:20Z) |
| ap-northeast-2 apne2-az4 | 433 | 89% | 8.3 | 9 (12-17 18:20Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 138 | 93% | 8.5 | 9 (12-14 13:53Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 122 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 165 | 99% | 8.9 | 5 (12-17 18:20Z) |
| us-east-1 use1-az4 | 193 | 91% | 8.4 | 9 (12-13 07:29Z) |
| us-east-1 use1-az5 | 140 | 99% | 8.9 | 9 (12-13 07:29Z) |
| us-east-1 use1-az6 | 185 | 94% | 8.6 | 2 (12-10 01:27Z) |
| us-east-2 use2-az1 | 253 | 98% | 8.9 | 9 (12-17 12:51Z) |
| us-east-2 use2-az2 | 272 | 99% | 8.9 | 9 (12-17 12:51Z) |
| us-east-2 use2-az3 | 298 | 97% | 8.8 | 9 (12-17 12:51Z) |
| us-west-2 usw2-az1 | 161 | 98% | 8.9 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az2 | 132 | 92% | 8.5 | 9 (12-16 05:52Z) |
| us-west-2 usw2-az3 | 201 | 91% | 8.4 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.724600 | 2026-12-17T18:20:02Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-17T18:20:02Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.731600 | 2026-12-17T18:20:02Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-17T18:20:02Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.606000 | 2026-12-17T18:20:02Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-17T18:20:02Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.619000 | 2026-12-17T18:20:02Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-17T18:20:02Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.608800 | 2026-12-17T18:20:02Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-17T18:20:02Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.668500 | 2026-12-17T18:20:02Z |
| ap-south-1 | ap-south-1a | Windows | 0.334700 | 2026-12-17T18:20:02Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.856100 | 2026-12-17T18:20:02Z |
| ap-south-1 | ap-south-1b | Windows | 0.368700 | 2026-12-17T18:20:02Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.641200 | 2026-12-17T18:20:02Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.424500 | 2026-12-17T18:20:02Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.661100 | 2026-12-17T18:20:02Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.412200 | 2026-12-17T18:20:02Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.684100 | 2026-12-17T18:20:02Z |
| us-east-1 | us-east-1a | Windows | 0.305100 | 2026-12-17T18:20:02Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.961600 | 2026-12-17T18:20:02Z |
| us-east-1 | us-east-1b | Windows | 0.332200 | 2026-12-17T18:20:02Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.827900 | 2026-12-17T18:20:02Z |
| us-east-1 | us-east-1c | Windows | 0.298200 | 2026-12-17T18:20:02Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.739800 | 2026-12-17T18:20:02Z |
| us-east-1 | us-east-1d | Windows | 0.291000 | 2026-12-17T18:20:02Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.903500 | 2026-12-17T18:20:02Z |
| us-east-1 | us-east-1f | Windows | 0.292100 | 2026-12-17T18:20:02Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.667600 | 2026-12-17T18:20:02Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-17T18:20:02Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.550300 | 2026-12-17T18:20:02Z |
| us-east-2 | us-east-2b | Windows | 0.637300 | 2026-12-17T18:20:02Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.542400 | 2026-12-17T18:20:02Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-17T18:20:02Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.585400 | 2026-12-17T18:20:02Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-17T18:20:02Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.738500 | 2026-12-17T18:20:02Z |
| us-west-2 | us-west-2b | Windows | 0.311800 | 2026-12-17T18:20:02Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.500300 | 2026-12-17T18:20:02Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-17T18:20:02Z |
