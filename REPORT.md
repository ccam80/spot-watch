# Spot placement score log

Generated 2026-12-18 02:08 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 688 | 48% | 5.1 | 1 (12-18 02:08Z) |
| ap-northeast-1 | 688 | 21% | 3.0 | 2 (12-18 02:08Z) |
| ap-northeast-2 | 688 | 69% | 7.0 | 1 (12-18 02:08Z) |
| ap-south-1 | 688 | 6% | 1.8 | 2 (12-18 02:08Z) |
| ap-southeast-2 | 688 | 5% | 1.3 | 1 (12-18 02:08Z) |
| ap-southeast-3 | 688 | 26% | 3.2 | 1 (12-18 02:08Z) |
| us-east-1 | 688 | 13% | 2.8 | 2 (12-18 02:08Z) |
| us-east-2 | 688 | 30% | 3.6 | 2 (12-18 02:08Z) |
| us-west-2 | 688 | 14% | 2.5 | 2 (12-18 02:08Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999911292119199991299919111319999111111111
ap-northeast-1   119933999122114321111271512122111122112212212122
ap-northeast-2   911999999991999139999999999919119999999619999981
ap-south-1       111111221111111111111111111213111111111111112222
ap-southeast-2   111114651311111111111111111111111111111111111111
ap-southeast-3   899998689999611811418389915115111111111111111111
us-east-1        342432333111111223223211223322311112311111123222
us-east-2        922322232222112229489999999112122221996222264222
us-west-2        442211121233121212111259132333331232992342433232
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
| ap-east-1 ape1-az1 | 202 | 4% | 1.4 | 1 (12-17 05:40Z) |
| ap-east-1 ape1-az2 | 479 | 69% | 6.8 | 1 (12-18 02:08Z) |
| ap-northeast-1 apne1-az1 | 190 | 12% | 2.1 | 1 (12-17 22:44Z) |
| ap-northeast-1 apne1-az4 | 321 | 36% | 4.1 | 1 (12-12 17:58Z) |
| ap-northeast-2 apne2-az1 | 535 | 65% | 6.7 | 1 (12-18 02:08Z) |
| ap-northeast-2 apne2-az3 | 605 | 68% | 6.9 | 1 (12-17 22:44Z) |
| ap-northeast-2 apne2-az4 | 643 | 72% | 7.2 | 1 (12-18 02:08Z) |
| ap-south-1 aps1-az1 | 230 | 9% | 1.8 | 1 (12-17 22:44Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 175 | 14% | 2.1 | 1 (12-18 02:08Z) |
| ap-southeast-2 apse2-az2 | 101 | 0% | 1.0 | 1 (12-17 22:44Z) |
| ap-southeast-3 apse3-az1 | 119 | 0% | 1.0 | 1 (12-14 13:53Z) |
| ap-southeast-3 apse3-az3 | 413 | 41% | 4.5 | 1 (12-18 02:08Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 176 | 2% | 1.3 | 1 (12-18 02:08Z) |
| us-east-1 use1-az4 | 258 | 15% | 2.5 | 1 (12-16 17:02Z) |
| us-east-1 use1-az5 | 208 | 22% | 2.8 | 1 (12-18 02:08Z) |
| us-east-1 use1-az6 | 190 | 16% | 2.4 | 1 (12-17 05:40Z) |
| us-east-2 use2-az1 | 298 | 42% | 4.5 | 1 (12-16 17:02Z) |
| us-east-2 use2-az2 | 336 | 51% | 5.3 | 1 (12-17 05:40Z) |
| us-east-2 use2-az3 | 363 | 48% | 5.2 | 1 (12-18 02:08Z) |
| us-west-2 usw2-az1 | 242 | 31% | 3.8 | 1 (12-17 22:44Z) |
| us-west-2 usw2-az2 | 170 | 15% | 2.3 | 1 (12-18 02:08Z) |
| us-west-2 usw2-az3 | 287 | 22% | 3.0 | 1 (12-17 05:40Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 688 | 78% | 7.7 | 9 (12-18 02:08Z) |
| ap-northeast-1 | 688 | 74% | 7.2 | 3 (12-18 02:08Z) |
| ap-northeast-2 | 688 | 100% | 9.0 | 9 (12-18 02:08Z) |
| ap-south-1 | 688 | 54% | 5.6 | 2 (12-18 02:08Z) |
| ap-southeast-2 | 688 | 36% | 4.3 | 1 (12-18 02:08Z) |
| ap-southeast-3 | 688 | 26% | 3.2 | 1 (12-18 02:08Z) |
| us-east-1 | 688 | 78% | 6.9 | 9 (12-18 02:08Z) |
| us-east-2 | 688 | 72% | 6.9 | 9 (12-18 02:08Z) |
| us-west-2 | 688 | 59% | 6.1 | 7 (12-18 02:08Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999329991999999919199939399999919919993
ap-northeast-2   999999999999999999999999999999999999999969999999
ap-south-1       111111991111111111411111191214111111191111112222
ap-southeast-2   999999999999119991999999919191919199219111111111
ap-southeast-3   899998689999611811418379915115111111111111111111
us-east-1        999999999889996889689999999964964879999658989999
us-east-2        999999999888878889999999999999995999999998599789
us-west-2        889849465566554548685999998499769999999999799567
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 7 | 8 | 7 | 6 | 5 | 6 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 465 | 88% | 8.3 | 9 (12-18 02:08Z) |
| ap-east-1 ape1-az2 | 406 | 90% | 8.4 | 9 (12-18 02:08Z) |
| ap-east-1 ape1-az3 | 439 | 90% | 8.4 | 9 (12-18 02:08Z) |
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
| us-east-1 use1-az2 | 165 | 99% | 8.9 | 5 (12-17 18:20Z) |
| us-east-1 use1-az4 | 194 | 91% | 8.4 | 3 (12-18 02:08Z) |
| us-east-1 use1-az5 | 140 | 99% | 8.9 | 9 (12-13 07:29Z) |
| us-east-1 use1-az6 | 186 | 94% | 8.5 | 4 (12-18 02:08Z) |
| us-east-2 use2-az1 | 254 | 98% | 8.9 | 9 (12-18 02:08Z) |
| us-east-2 use2-az2 | 273 | 99% | 8.9 | 9 (12-18 02:08Z) |
| us-east-2 use2-az3 | 299 | 97% | 8.8 | 9 (12-18 02:08Z) |
| us-west-2 usw2-az1 | 161 | 98% | 8.9 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az2 | 133 | 92% | 8.4 | 2 (12-18 02:08Z) |
| us-west-2 usw2-az3 | 201 | 91% | 8.4 | 9 (12-17 05:40Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.723500 | 2026-12-18T02:08:35Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-18T02:08:35Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.731100 | 2026-12-18T02:08:35Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-18T02:08:35Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.607700 | 2026-12-18T02:08:35Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-18T02:08:35Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.619100 | 2026-12-18T02:08:35Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-18T02:08:35Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.606900 | 2026-12-18T02:08:35Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-18T02:08:35Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.662200 | 2026-12-18T02:08:35Z |
| ap-south-1 | ap-south-1a | Windows | 0.337100 | 2026-12-18T02:08:35Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.852400 | 2026-12-18T02:08:35Z |
| ap-south-1 | ap-south-1b | Windows | 0.370500 | 2026-12-18T02:08:35Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.638200 | 2026-12-18T02:08:35Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.424700 | 2026-12-18T02:08:35Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.659100 | 2026-12-18T02:08:35Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.410200 | 2026-12-18T02:08:35Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.665600 | 2026-12-18T02:08:35Z |
| us-east-1 | us-east-1a | Windows | 0.305800 | 2026-12-18T02:08:35Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.961600 | 2026-12-18T02:08:35Z |
| us-east-1 | us-east-1b | Windows | 0.331000 | 2026-12-18T02:08:35Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.805000 | 2026-12-18T02:08:35Z |
| us-east-1 | us-east-1c | Windows | 0.298800 | 2026-12-18T02:08:35Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.736400 | 2026-12-18T02:08:35Z |
| us-east-1 | us-east-1d | Windows | 0.291500 | 2026-12-18T02:08:35Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.897100 | 2026-12-18T02:08:35Z |
| us-east-1 | us-east-1f | Windows | 0.292800 | 2026-12-18T02:08:35Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.671300 | 2026-12-18T02:08:35Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-18T02:08:35Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.551200 | 2026-12-18T02:08:35Z |
| us-east-2 | us-east-2b | Windows | 0.637200 | 2026-12-18T02:08:35Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.543200 | 2026-12-18T02:08:35Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-18T02:08:35Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.572800 | 2026-12-18T02:08:35Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-18T02:08:35Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.724900 | 2026-12-18T02:08:35Z |
| us-west-2 | us-west-2b | Windows | 0.314900 | 2026-12-18T02:08:35Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.488000 | 2026-12-18T02:08:35Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-18T02:08:35Z |
