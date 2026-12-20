# Spot placement score log

Generated 2026-12-20 16:04 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 700 | 48% | 5.1 | 1 (12-20 16:04Z) |
| ap-northeast-1 | 700 | 20% | 3.0 | 1 (12-20 16:04Z) |
| ap-northeast-2 | 700 | 70% | 7.0 | 9 (12-20 16:04Z) |
| ap-south-1 | 700 | 6% | 1.8 | 2 (12-20 16:04Z) |
| ap-southeast-2 | 700 | 4% | 1.3 | 1 (12-20 16:04Z) |
| ap-southeast-3 | 700 | 26% | 3.2 | 1 (12-20 16:04Z) |
| us-east-1 | 700 | 13% | 2.8 | 2 (12-20 16:04Z) |
| us-east-2 | 700 | 30% | 3.7 | 9 (12-20 16:04Z) |
| us-west-2 | 700 | 14% | 2.6 | 9 (12-20 16:04Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        292119199991299919111319999111111111111111111111
ap-northeast-1   114321111271512122111122112212212122111221222221
ap-northeast-2   999139999999999919119999999619999981199999999999
ap-south-1       111111111111111213111111111111112222222122222222
ap-southeast-2   111111111111111111111111111111111111111121111121
ap-southeast-3   611811418389915115111111111111111111111111111111
us-east-1        111223223211223322311112311111123222232339111112
us-east-2        112229489999999112122221996222264222922399532999
us-west-2        121212111259132333331232992342433232323456238999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 207 | 4% | 1.4 | 1 (12-20 04:47Z) |
| ap-east-1 ape1-az2 | 483 | 68% | 6.8 | 1 (12-19 23:49Z) |
| ap-northeast-1 apne1-az1 | 195 | 11% | 2.0 | 1 (12-20 16:04Z) |
| ap-northeast-1 apne1-az4 | 324 | 35% | 4.1 | 1 (12-20 04:47Z) |
| ap-northeast-2 apne2-az1 | 544 | 66% | 6.7 | 9 (12-20 16:04Z) |
| ap-northeast-2 apne2-az3 | 616 | 69% | 6.9 | 9 (12-20 16:04Z) |
| ap-northeast-2 apne2-az4 | 654 | 73% | 7.2 | 9 (12-20 16:04Z) |
| ap-south-1 aps1-az1 | 233 | 9% | 1.8 | 1 (12-19 16:55Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 103 | 0% | 1.0 | 1 (12-19 20:12Z) |
| ap-southeast-3 apse3-az1 | 122 | 0% | 1.0 | 1 (12-20 04:47Z) |
| ap-southeast-3 apse3-az3 | 418 | 41% | 4.4 | 1 (12-20 16:04Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 179 | 2% | 1.3 | 1 (12-19 16:55Z) |
| us-east-1 use1-az4 | 261 | 15% | 2.5 | 1 (12-19 16:55Z) |
| us-east-1 use1-az5 | 214 | 21% | 2.8 | 1 (12-20 04:47Z) |
| us-east-1 use1-az6 | 192 | 17% | 2.5 | 9 (12-19 11:55Z) |
| us-east-2 use2-az1 | 305 | 43% | 4.6 | 9 (12-20 16:04Z) |
| us-east-2 use2-az2 | 341 | 51% | 5.3 | 8 (12-20 16:04Z) |
| us-east-2 use2-az3 | 374 | 49% | 5.1 | 9 (12-20 16:04Z) |
| us-west-2 usw2-az1 | 252 | 32% | 3.8 | 9 (12-20 16:04Z) |
| us-west-2 usw2-az2 | 173 | 16% | 2.4 | 9 (12-20 10:44Z) |
| us-west-2 usw2-az3 | 291 | 23% | 3.0 | 9 (12-20 16:04Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 700 | 78% | 7.7 | 9 (12-20 16:04Z) |
| ap-northeast-1 | 700 | 75% | 7.2 | 9 (12-20 16:04Z) |
| ap-northeast-2 | 700 | 100% | 9.0 | 9 (12-20 16:04Z) |
| ap-south-1 | 700 | 53% | 5.6 | 9 (12-20 16:04Z) |
| ap-southeast-2 | 700 | 37% | 4.3 | 9 (12-20 16:04Z) |
| ap-southeast-3 | 700 | 26% | 3.2 | 1 (12-20 16:04Z) |
| us-east-1 | 700 | 78% | 7.0 | 9 (12-20 16:04Z) |
| us-east-2 | 700 | 72% | 6.9 | 9 (12-20 16:04Z) |
| us-west-2 | 700 | 60% | 6.1 | 9 (12-20 16:04Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   329991999999919199939399999919919993299999999999
ap-northeast-2   999999999999999999999999999969999999199999999999
ap-south-1       111111411111191214111111191111112222222222222229
ap-southeast-2   119991999999919191919199219111111111191969999999
ap-southeast-3   611811418379915115111111111111111111111111111111
us-east-1        996889689999999964964879999658989999976999999999
us-east-2        878889999999999999995999999998599789978999999999
us-west-2        554548685999998499769999999999799567786899999999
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
| ap-east-1 ape1-az1 | 470 | 89% | 8.3 | 9 (12-19 20:12Z) |
| ap-east-1 ape1-az2 | 417 | 90% | 8.4 | 9 (12-20 16:04Z) |
| ap-east-1 ape1-az3 | 449 | 90% | 8.4 | 9 (12-20 16:04Z) |
| ap-northeast-1 apne1-az1 | 279 | 96% | 8.7 | 9 (12-19 23:49Z) |
| ap-northeast-1 apne1-az2 | 282 | 90% | 8.4 | 9 (12-20 16:04Z) |
| ap-northeast-1 apne1-az4 | 357 | 99% | 8.9 | 9 (12-19 23:49Z) |
| ap-northeast-2 apne2-az1 | 536 | 100% | 9.0 | 9 (12-20 16:04Z) |
| ap-northeast-2 apne2-az2 | 149 | 89% | 8.3 | 9 (12-19 23:49Z) |
| ap-northeast-2 apne2-az3 | 553 | 100% | 9.0 | 9 (12-20 16:04Z) |
| ap-northeast-2 apne2-az4 | 436 | 89% | 8.3 | 9 (12-18 21:04Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 140 | 93% | 8.6 | 9 (12-19 16:55Z) |
| ap-southeast-2 apse2-az2 | 4 | 75% | 7.5 | 9 (12-19 20:12Z) |
| ap-southeast-2 apse2-az3 | 127 | 89% | 8.3 | 9 (12-20 16:04Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 167 | 99% | 8.9 | 9 (12-19 20:12Z) |
| us-east-1 use1-az4 | 197 | 91% | 8.4 | 9 (12-19 23:49Z) |
| us-east-1 use1-az5 | 149 | 99% | 8.9 | 9 (12-20 16:04Z) |
| us-east-1 use1-az6 | 189 | 94% | 8.6 | 9 (12-19 20:12Z) |
| us-east-2 use2-az1 | 261 | 98% | 8.8 | 9 (12-20 16:04Z) |
| us-east-2 use2-az2 | 274 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-2 use2-az3 | 300 | 97% | 8.8 | 9 (12-18 09:25Z) |
| us-west-2 usw2-az1 | 168 | 98% | 8.9 | 9 (12-20 16:04Z) |
| us-west-2 usw2-az2 | 136 | 92% | 8.4 | 9 (12-20 10:44Z) |
| us-west-2 usw2-az3 | 208 | 91% | 8.4 | 9 (12-20 16:04Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.714900 | 2026-12-20T16:04:05Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.815800 | 2026-12-20T16:04:05Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.730400 | 2026-12-20T16:04:05Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.813400 | 2026-12-20T16:04:05Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.605000 | 2026-12-20T16:04:05Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.724300 | 2026-12-20T16:04:05Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.616300 | 2026-12-20T16:04:05Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.723800 | 2026-12-20T16:04:05Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.599700 | 2026-12-20T16:04:05Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.714200 | 2026-12-20T16:04:05Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.615100 | 2026-12-20T16:04:05Z |
| ap-south-1 | ap-south-1a | Windows | 0.330300 | 2026-12-20T16:04:05Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.805500 | 2026-12-20T16:04:05Z |
| ap-south-1 | ap-south-1b | Windows | 0.375500 | 2026-12-20T16:04:05Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.637500 | 2026-12-20T16:04:05Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.435400 | 2026-12-20T16:04:05Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.635200 | 2026-12-20T16:04:05Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.404400 | 2026-12-20T16:04:05Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.627100 | 2026-12-20T16:04:05Z |
| us-east-1 | us-east-1a | Windows | 0.304200 | 2026-12-20T16:04:05Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.921400 | 2026-12-20T16:04:05Z |
| us-east-1 | us-east-1b | Windows | 0.337200 | 2026-12-20T16:04:05Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.752800 | 2026-12-20T16:04:05Z |
| us-east-1 | us-east-1c | Windows | 0.302700 | 2026-12-20T16:04:05Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.696500 | 2026-12-20T16:04:05Z |
| us-east-1 | us-east-1d | Windows | 0.291200 | 2026-12-20T16:04:05Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.839700 | 2026-12-20T16:04:05Z |
| us-east-1 | us-east-1f | Windows | 0.296800 | 2026-12-20T16:04:05Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.686300 | 2026-12-20T16:04:05Z |
| us-east-2 | us-east-2a | Windows | 0.619800 | 2026-12-20T16:04:05Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.580500 | 2026-12-20T16:04:05Z |
| us-east-2 | us-east-2b | Windows | 0.625600 | 2026-12-20T16:04:05Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.548700 | 2026-12-20T16:04:05Z |
| us-east-2 | us-east-2c | Windows | 0.622200 | 2026-12-20T16:04:05Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.537000 | 2026-12-20T16:04:05Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-20T16:04:05Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.690600 | 2026-12-20T16:04:05Z |
| us-west-2 | us-west-2b | Windows | 0.312500 | 2026-12-20T16:04:05Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.491000 | 2026-12-20T16:04:05Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-20T16:04:05Z |
