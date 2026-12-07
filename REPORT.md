# Spot placement score log

Generated 2026-12-07 01:49 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 666 | 49% | 5.2 | 9 (12-07 01:49Z) |
| ap-northeast-1 | 666 | 21% | 3.1 | 1 (12-07 01:49Z) |
| ap-northeast-2 | 666 | 69% | 7.0 | 9 (12-07 01:49Z) |
| ap-south-1 | 666 | 6% | 1.8 | 1 (12-07 01:49Z) |
| ap-southeast-2 | 666 | 5% | 1.3 | 1 (12-07 01:49Z) |
| ap-southeast-3 | 666 | 27% | 3.3 | 1 (12-07 01:49Z) |
| us-east-1 | 666 | 13% | 2.9 | 2 (12-07 01:49Z) |
| us-east-2 | 666 | 30% | 3.6 | 9 (12-07 01:49Z) |
| us-west-2 | 666 | 14% | 2.5 | 3 (12-07 01:49Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999992111111999999999999991129211919999129
ap-northeast-1   999999999311111111111111993399912211432111127151
ap-northeast-2   999999999992111111991691199999999199913999999999
ap-south-1       139999989999111111111111111122111111111111111111
ap-southeast-2   961898861111111111111111111465131111111111111111
ap-southeast-3   989878988831111111111889999868999961181141838991
us-east-1        698438223235544433233334243233311111122322321122
us-east-2        111299999999999999991492232223222211222948999999
us-west-2        992119699124999111111144221112123312121211125913
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 7 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 198 | 5% | 1.4 | 1 (12-06 19:13Z) |
| ap-east-1 ape1-az2 | 466 | 69% | 6.8 | 9 (12-07 01:49Z) |
| ap-northeast-1 apne1-az1 | 177 | 12% | 2.1 | 1 (12-01 01:28Z) |
| ap-northeast-1 apne1-az4 | 319 | 36% | 4.2 | 6 (12-06 01:37Z) |
| ap-northeast-2 apne2-az1 | 521 | 65% | 6.7 | 9 (12-07 01:49Z) |
| ap-northeast-2 apne2-az3 | 591 | 69% | 6.9 | 5 (12-07 01:49Z) |
| ap-northeast-2 apne2-az4 | 624 | 72% | 7.2 | 9 (12-07 01:49Z) |
| ap-south-1 aps1-az1 | 220 | 10% | 1.9 | 1 (12-07 01:49Z) |
| ap-south-1 aps1-az3 | 189 | 14% | 2.7 | 1 (12-01 19:04Z) |
| ap-southeast-2 apse2-az1 | 165 | 15% | 2.2 | 1 (12-01 01:28Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 116 | 0% | 1.0 | 1 (12-01 19:04Z) |
| ap-southeast-3 apse3-az3 | 401 | 42% | 4.6 | 9 (12-06 19:13Z) |
| us-east-1 use1-az1 | 140 | 0% | 1.0 | 1 (12-03 18:02Z) |
| us-east-1 use1-az2 | 170 | 2% | 1.3 | 1 (12-06 19:13Z) |
| us-east-1 use1-az4 | 250 | 16% | 2.6 | 1 (12-06 10:14Z) |
| us-east-1 use1-az5 | 201 | 23% | 2.9 | 1 (12-01 19:04Z) |
| us-east-1 use1-az6 | 182 | 17% | 2.5 | 1 (12-07 01:49Z) |
| us-east-2 use2-az1 | 288 | 43% | 4.6 | 9 (12-07 01:49Z) |
| us-east-2 use2-az2 | 330 | 52% | 5.3 | 5 (12-07 01:49Z) |
| us-east-2 use2-az3 | 351 | 50% | 5.2 | 9 (12-07 01:49Z) |
| us-west-2 usw2-az1 | 231 | 32% | 3.8 | 2 (12-07 01:49Z) |
| us-west-2 usw2-az2 | 160 | 16% | 2.4 | 1 (12-01 01:28Z) |
| us-west-2 usw2-az3 | 279 | 23% | 3.0 | 1 (12-06 10:14Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 666 | 77% | 7.6 | 9 (12-07 01:49Z) |
| ap-northeast-1 | 666 | 74% | 7.2 | 1 (12-07 01:49Z) |
| ap-northeast-2 | 666 | 100% | 9.0 | 9 (12-07 01:49Z) |
| ap-south-1 | 666 | 56% | 5.7 | 9 (12-07 01:49Z) |
| ap-southeast-2 | 666 | 36% | 4.3 | 1 (12-07 01:49Z) |
| ap-southeast-3 | 666 | 27% | 3.3 | 1 (12-07 01:49Z) |
| us-east-1 | 666 | 77% | 6.9 | 9 (12-07 01:49Z) |
| us-east-2 | 666 | 71% | 6.8 | 9 (12-07 01:49Z) |
| us-west-2 | 666 | 58% | 6.0 | 9 (12-07 01:49Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999991111222225999999999999932999199999991
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       399999999999991111111111111199111111111141111119
ap-southeast-2   999999999999111111199999999999999911999199999991
ap-southeast-3   989878988831111111111889999868999961181141837991
us-east-1        999999999999999999999999999999988999688968999999
us-east-2        999999999999999999999999999999988887888999999999
us-west-2        999999999999999999394988984946556655454868599999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 7 | 7 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 4 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 4 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 7 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 445 | 88% | 8.3 | 9 (12-07 01:49Z) |
| ap-east-1 ape1-az2 | 389 | 89% | 8.4 | 9 (12-06 10:14Z) |
| ap-east-1 ape1-az3 | 421 | 90% | 8.4 | 9 (12-07 01:49Z) |
| ap-northeast-1 apne1-az1 | 267 | 96% | 8.7 | 9 (12-06 01:37Z) |
| ap-northeast-1 apne1-az2 | 257 | 89% | 8.4 | 9 (12-06 10:14Z) |
| ap-northeast-1 apne1-az4 | 342 | 99% | 8.9 | 9 (12-06 10:14Z) |
| ap-northeast-2 apne2-az1 | 512 | 100% | 9.0 | 9 (12-07 01:49Z) |
| ap-northeast-2 apne2-az2 | 145 | 89% | 8.3 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az3 | 532 | 100% | 9.0 | 9 (12-06 19:13Z) |
| ap-northeast-2 apne2-az4 | 419 | 89% | 8.3 | 9 (12-07 01:49Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 201 | 82% | 7.8 | 9 (12-07 01:49Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 131 | 92% | 8.5 | 9 (12-06 19:13Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 120 | 88% | 8.3 | 9 (12-05 10:33Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 81 | 44% | 5.5 | 6 (12-01 00:50Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 163 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-1 use1-az4 | 192 | 91% | 8.4 | 9 (12-07 01:49Z) |
| us-east-1 use1-az5 | 138 | 99% | 8.9 | 9 (12-05 10:33Z) |
| us-east-1 use1-az6 | 183 | 95% | 8.6 | 9 (12-07 01:49Z) |
| us-east-2 use2-az1 | 243 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-east-2 use2-az2 | 258 | 99% | 8.9 | 9 (12-06 01:37Z) |
| us-east-2 use2-az3 | 287 | 97% | 8.8 | 9 (12-07 01:49Z) |
| us-west-2 usw2-az1 | 149 | 99% | 8.9 | 9 (12-06 19:13Z) |
| us-west-2 usw2-az2 | 127 | 93% | 8.5 | 9 (12-07 01:49Z) |
| us-west-2 usw2-az3 | 190 | 91% | 8.3 | 9 (12-07 01:49Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.711600 | 2026-12-07T01:49:33Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-12-07T01:49:33Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.727800 | 2026-12-07T01:49:33Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-12-07T01:49:33Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.620500 | 2026-12-07T01:49:33Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-12-07T01:49:33Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.635100 | 2026-12-07T01:49:33Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-07T01:49:33Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.622000 | 2026-12-07T01:49:33Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-12-07T01:49:33Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.589500 | 2026-12-07T01:49:33Z |
| ap-south-1 | ap-south-1a | Windows | 0.329000 | 2026-12-07T01:49:33Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.688200 | 2026-12-07T01:49:33Z |
| ap-south-1 | ap-south-1b | Windows | 0.347200 | 2026-12-07T01:49:33Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.664900 | 2026-12-07T01:49:33Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.447100 | 2026-12-07T01:49:33Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.606900 | 2026-12-07T01:49:33Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.469000 | 2026-12-07T01:49:33Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.767500 | 2026-12-07T01:49:33Z |
| us-east-1 | us-east-1a | Windows | 0.325200 | 2026-12-07T01:49:33Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.959100 | 2026-12-07T01:49:33Z |
| us-east-1 | us-east-1b | Windows | 0.383600 | 2026-12-07T01:49:33Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.907400 | 2026-12-07T01:49:33Z |
| us-east-1 | us-east-1c | Windows | 0.325000 | 2026-12-07T01:49:33Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.908300 | 2026-12-07T01:49:33Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-12-07T01:49:33Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.938700 | 2026-12-07T01:49:33Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-12-07T01:49:33Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.577400 | 2026-12-07T01:49:33Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-12-07T01:49:33Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.538600 | 2026-12-07T01:49:33Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-12-07T01:49:33Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.532200 | 2026-12-07T01:49:33Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-12-07T01:49:33Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.539200 | 2026-12-07T01:49:33Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-07T01:49:33Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.729900 | 2026-12-07T01:49:33Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-12-07T01:49:33Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.509200 | 2026-12-07T01:49:33Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-07T01:49:33Z |
