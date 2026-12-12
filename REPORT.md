# Spot placement score log

Generated 2026-12-12 17:58 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 676 | 49% | 5.2 | 9 (12-12 17:58Z) |
| ap-northeast-1 | 676 | 21% | 3.1 | 2 (12-12 17:58Z) |
| ap-northeast-2 | 676 | 69% | 6.9 | 9 (12-12 17:58Z) |
| ap-south-1 | 676 | 6% | 1.8 | 1 (12-12 17:58Z) |
| ap-southeast-2 | 676 | 5% | 1.3 | 1 (12-12 17:58Z) |
| ap-southeast-3 | 676 | 27% | 3.3 | 1 (12-12 17:58Z) |
| us-east-1 | 676 | 13% | 2.8 | 2 (12-12 17:58Z) |
| us-east-2 | 676 | 30% | 3.6 | 1 (12-12 17:58Z) |
| us-west-2 | 676 | 14% | 2.5 | 2 (12-12 17:58Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        921111119999999999999911292119199991299919111319
ap-northeast-1   111111111111119933999122114321111271512122111122
ap-northeast-2   921111119916911999999991999139999999999919119999
ap-south-1       991111111111111111221111111111111111111213111111
ap-southeast-2   111111111111111114651311111111111111111111111111
ap-southeast-3   311111111118899998689999611811418389915115111111
us-east-1        355444332333342432333111111223223211223322311112
us-east-2        999999999914922322232222112229489999999112122221
us-west-2        249991111111442211121233121212111259132333331232
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 201 | 4% | 1.4 | 1 (12-12 17:58Z) |
| ap-east-1 ape1-az2 | 472 | 69% | 6.8 | 9 (12-12 17:58Z) |
| ap-northeast-1 apne1-az1 | 183 | 12% | 2.1 | 1 (12-12 02:22Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 528 | 66% | 6.7 | 9 (12-12 17:58Z) |
| ap-northeast-2 apne2-az3 | 597 | 69% | 6.9 | 9 (12-12 17:58Z) |
| ap-northeast-2 apne2-az4 | 632 | 72% | 7.2 | 9 (12-12 17:58Z) |
| ap-south-1 aps1-az1 | 225 | 9% | 1.9 | 1 (12-12 17:58Z) |
| ap-south-1 aps1-az3 | 192 | 14% | 2.6 | 1 (12-10 16:44Z) |
| ap-southeast-2 apse2-az1 | 168 | 15% | 2.2 | 1 (12-11 08:28Z) |
| ap-southeast-2 apse2-az2 | 95 | 0% | 1.0 | 1 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 118 | 0% | 1.0 | 1 (12-12 17:58Z) |
| ap-southeast-3 apse3-az3 | 406 | 42% | 4.5 | 1 (12-11 08:28Z) |
| us-east-1 use1-az1 | 144 | 0% | 1.0 | 1 (12-11 08:28Z) |
| us-east-1 use1-az2 | 172 | 2% | 1.3 | 1 (12-12 17:58Z) |
| us-east-1 use1-az4 | 255 | 15% | 2.5 | 1 (12-11 08:28Z) |
| us-east-1 use1-az5 | 202 | 23% | 2.9 | 1 (12-09 00:01Z) |
| us-east-1 use1-az6 | 187 | 17% | 2.5 | 1 (12-12 02:22Z) |
| us-east-2 use2-az1 | 293 | 42% | 4.5 | 1 (12-12 02:22Z) |
| us-east-2 use2-az2 | 332 | 51% | 5.3 | 1 (12-08 13:05Z) |
| us-east-2 use2-az3 | 353 | 49% | 5.2 | 1 (12-10 16:44Z) |
| us-west-2 usw2-az1 | 235 | 31% | 3.8 | 1 (12-12 17:58Z) |
| us-west-2 usw2-az2 | 166 | 16% | 2.4 | 1 (12-12 02:22Z) |
| us-west-2 usw2-az3 | 283 | 22% | 3.0 | 1 (12-09 11:05Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 676 | 77% | 7.6 | 9 (12-12 17:58Z) |
| ap-northeast-1 | 676 | 74% | 7.2 | 9 (12-12 17:58Z) |
| ap-northeast-2 | 676 | 100% | 9.0 | 9 (12-12 17:58Z) |
| ap-south-1 | 676 | 55% | 5.7 | 1 (12-12 17:58Z) |
| ap-southeast-2 | 676 | 37% | 4.3 | 9 (12-12 17:58Z) |
| ap-southeast-3 | 676 | 27% | 3.3 | 1 (12-12 17:58Z) |
| us-east-1 | 676 | 77% | 6.9 | 9 (12-12 17:58Z) |
| us-east-2 | 676 | 71% | 6.9 | 9 (12-12 17:58Z) |
| us-west-2 | 676 | 58% | 6.1 | 9 (12-12 17:58Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   911112222259999999999999329991999999919199939399
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       999911111111111111991111111111411111191214111111
ap-southeast-2   991111111999999999999999119991999999919191919199
ap-southeast-3   311111111118899998689999611811418379915115111111
us-east-1        999999999999999999999889996889689999999964964879
us-east-2        999999999999999999999888878889999999999999995999
us-west-2        999999993949889849465566554548685999998499769999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 455 | 88% | 8.3 | 9 (12-12 17:58Z) |
| ap-east-1 ape1-az2 | 396 | 90% | 8.4 | 9 (12-12 02:22Z) |
| ap-east-1 ape1-az3 | 428 | 90% | 8.4 | 9 (12-12 17:58Z) |
| ap-northeast-1 apne1-az1 | 270 | 96% | 8.7 | 9 (12-12 17:58Z) |
| ap-northeast-1 apne1-az2 | 263 | 90% | 8.4 | 9 (12-12 17:58Z) |
| ap-northeast-1 apne1-az4 | 345 | 99% | 8.9 | 9 (12-10 16:44Z) |
| ap-northeast-2 apne2-az1 | 518 | 100% | 9.0 | 9 (12-12 17:58Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 538 | 100% | 9.0 | 9 (12-12 02:22Z) |
| ap-northeast-2 apne2-az4 | 427 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 201 | 82% | 7.8 | 9 (12-07 01:49Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 137 | 93% | 8.5 | 9 (12-12 17:58Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 122 | 89% | 8.3 | 9 (12-12 02:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 40 | 60% | 6.1 | 2 (12-08 01:50Z) |
| us-east-1 use1-az2 | 163 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-1 use1-az4 | 192 | 91% | 8.4 | 9 (12-07 01:49Z) |
| us-east-1 use1-az5 | 139 | 99% | 8.9 | 9 (12-12 17:58Z) |
| us-east-1 use1-az6 | 185 | 94% | 8.6 | 2 (12-10 01:27Z) |
| us-east-2 use2-az1 | 248 | 99% | 8.9 | 9 (12-10 01:27Z) |
| us-east-2 use2-az2 | 266 | 99% | 8.9 | 9 (12-12 17:58Z) |
| us-east-2 use2-az3 | 292 | 97% | 8.8 | 9 (12-12 02:22Z) |
| us-west-2 usw2-az1 | 155 | 98% | 8.9 | 9 (12-12 17:58Z) |
| us-west-2 usw2-az2 | 130 | 92% | 8.5 | 9 (12-12 17:58Z) |
| us-west-2 usw2-az3 | 194 | 91% | 8.4 | 9 (12-12 02:22Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.715600 | 2026-12-12T17:58:34Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-12T17:58:34Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.737200 | 2026-12-12T17:58:34Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-12T17:58:34Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.610700 | 2026-12-12T17:58:34Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-12T17:58:34Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.628000 | 2026-12-12T17:58:34Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-12T17:58:34Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.617300 | 2026-12-12T17:58:34Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-12T17:58:34Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.715600 | 2026-12-12T17:58:34Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2026-12-12T17:58:34Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.755500 | 2026-12-12T17:58:34Z |
| ap-south-1 | ap-south-1b | Windows | 0.350100 | 2026-12-12T17:58:34Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.674200 | 2026-12-12T17:58:34Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.419100 | 2026-12-12T17:58:34Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.623300 | 2026-12-12T17:58:34Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.431600 | 2026-12-12T17:58:34Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.741900 | 2026-12-12T17:58:34Z |
| us-east-1 | us-east-1a | Windows | 0.304100 | 2026-12-12T17:58:34Z |
| us-east-1 | us-east-1b | Linux/UNIX | 1.006000 | 2026-12-12T17:58:34Z |
| us-east-1 | us-east-1b | Windows | 0.353100 | 2026-12-12T17:58:34Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.877000 | 2026-12-12T17:58:34Z |
| us-east-1 | us-east-1c | Windows | 0.305600 | 2026-12-12T17:58:34Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.780400 | 2026-12-12T17:58:34Z |
| us-east-1 | us-east-1d | Windows | 0.286000 | 2026-12-12T17:58:34Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.934100 | 2026-12-12T17:58:34Z |
| us-east-1 | us-east-1f | Windows | 0.285300 | 2026-12-12T17:58:34Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.576700 | 2026-12-12T17:58:34Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-12T17:58:34Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.540800 | 2026-12-12T17:58:34Z |
| us-east-2 | us-east-2b | Windows | 0.637100 | 2026-12-12T17:58:34Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.536500 | 2026-12-12T17:58:34Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-12T17:58:34Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.608300 | 2026-12-12T17:58:34Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-12T17:58:34Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.837200 | 2026-12-12T17:58:34Z |
| us-west-2 | us-west-2b | Windows | 0.289500 | 2026-12-12T17:58:34Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.533800 | 2026-12-12T17:58:34Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-12T17:58:34Z |
