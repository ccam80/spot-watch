# Spot placement score log

Generated 2026-12-19 06:06 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 693 | 48% | 5.1 | 1 (12-19 06:06Z) |
| ap-northeast-1 | 693 | 21% | 3.0 | 2 (12-19 06:06Z) |
| ap-northeast-2 | 693 | 69% | 7.0 | 9 (12-19 06:06Z) |
| ap-south-1 | 693 | 6% | 1.8 | 2 (12-19 06:06Z) |
| ap-southeast-2 | 693 | 4% | 1.3 | 2 (12-19 06:06Z) |
| ap-southeast-3 | 693 | 26% | 3.2 | 1 (12-19 06:06Z) |
| us-east-1 | 693 | 13% | 2.8 | 3 (12-19 06:06Z) |
| us-east-2 | 693 | 30% | 3.6 | 9 (12-19 06:06Z) |
| us-west-2 | 693 | 14% | 2.5 | 5 (12-19 06:06Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999991129211919999129991911131999911111111111111
ap-northeast-1   399912211432111127151212211112211221221212211122
ap-northeast-2   999999199913999999999991911999999961999998119999
ap-south-1       122111111111111111111121311111111111111222222212
ap-southeast-2   465131111111111111111111111111111111111111111112
ap-southeast-3   868999961181141838991511511111111111111111111111
us-east-1        233311111122322321122332231111231111112322223233
us-east-2        223222211222948999999911212222199622226422292239
us-west-2        112123312121211125913233333123299234243323232345
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 4 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 5 | 4 | 4 | 3 |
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
| ap-east-1 ape1-az1 | 204 | 4% | 1.4 | 1 (12-19 00:22Z) |
| ap-east-1 ape1-az2 | 482 | 68% | 6.8 | 1 (12-19 06:06Z) |
| ap-northeast-1 apne1-az1 | 192 | 11% | 2.0 | 1 (12-18 21:04Z) |
| ap-northeast-1 apne1-az4 | 322 | 36% | 4.1 | 1 (12-19 00:22Z) |
| ap-northeast-2 apne2-az1 | 539 | 66% | 6.7 | 9 (12-19 06:06Z) |
| ap-northeast-2 apne2-az3 | 609 | 68% | 6.8 | 9 (12-19 06:06Z) |
| ap-northeast-2 apne2-az4 | 647 | 72% | 7.2 | 9 (12-19 06:06Z) |
| ap-south-1 aps1-az1 | 231 | 9% | 1.8 | 1 (12-18 09:25Z) |
| ap-south-1 aps1-az3 | 193 | 14% | 2.6 | 1 (12-16 17:02Z) |
| ap-southeast-2 apse2-az1 | 178 | 14% | 2.1 | 2 (12-19 06:06Z) |
| ap-southeast-2 apse2-az2 | 102 | 0% | 1.0 | 1 (12-18 21:04Z) |
| ap-southeast-3 apse3-az1 | 120 | 0% | 1.0 | 1 (12-19 00:22Z) |
| ap-southeast-3 apse3-az3 | 415 | 41% | 4.5 | 1 (12-18 21:04Z) |
| us-east-1 use1-az1 | 146 | 0% | 1.0 | 1 (12-18 02:08Z) |
| us-east-1 use1-az2 | 177 | 2% | 1.3 | 1 (12-18 09:25Z) |
| us-east-1 use1-az4 | 259 | 15% | 2.5 | 1 (12-18 09:25Z) |
| us-east-1 use1-az5 | 211 | 22% | 2.8 | 1 (12-19 00:22Z) |
| us-east-1 use1-az6 | 191 | 16% | 2.4 | 1 (12-18 09:25Z) |
| us-east-2 use2-az1 | 300 | 43% | 4.6 | 9 (12-19 06:06Z) |
| us-east-2 use2-az2 | 338 | 51% | 5.3 | 3 (12-19 06:06Z) |
| us-east-2 use2-az3 | 368 | 48% | 5.1 | 9 (12-19 06:06Z) |
| us-west-2 usw2-az1 | 246 | 31% | 3.7 | 2 (12-19 06:06Z) |
| us-west-2 usw2-az2 | 172 | 15% | 2.3 | 1 (12-19 06:06Z) |
| us-west-2 usw2-az3 | 288 | 22% | 3.0 | 1 (12-18 09:25Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 693 | 78% | 7.7 | 9 (12-19 06:06Z) |
| ap-northeast-1 | 693 | 74% | 7.2 | 9 (12-19 06:06Z) |
| ap-northeast-2 | 693 | 100% | 9.0 | 9 (12-19 06:06Z) |
| ap-south-1 | 693 | 54% | 5.6 | 2 (12-19 06:06Z) |
| ap-southeast-2 | 693 | 37% | 4.3 | 6 (12-19 06:06Z) |
| ap-southeast-3 | 693 | 26% | 3.2 | 1 (12-19 06:06Z) |
| us-east-1 | 693 | 78% | 6.9 | 9 (12-19 06:06Z) |
| us-east-2 | 693 | 72% | 6.9 | 9 (12-19 06:06Z) |
| us-west-2 | 693 | 59% | 6.1 | 9 (12-19 06:06Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999932999199999991919993939999991991999329999
ap-northeast-2   999999999999999999999999999999999996999999919999
ap-south-1       199111111111141111119121411111119111111222222222
ap-southeast-2   999999911999199999991919191919921911111111119196
ap-southeast-3   868999961181141837991511511111111111111111111111
us-east-1        999988999688968999999996496487999965898999997699
us-east-2        999988887888999999999999999599999999859978997899
us-west-2        946556655454868599999849976999999999979956778689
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
| ap-east-1 ape1-az1 | 469 | 88% | 8.3 | 9 (12-19 00:22Z) |
| ap-east-1 ape1-az2 | 411 | 90% | 8.4 | 9 (12-19 06:06Z) |
| ap-east-1 ape1-az3 | 444 | 90% | 8.4 | 9 (12-19 06:06Z) |
| ap-northeast-1 apne1-az1 | 277 | 96% | 8.7 | 9 (12-18 21:04Z) |
| ap-northeast-1 apne1-az2 | 275 | 90% | 8.4 | 9 (12-19 06:06Z) |
| ap-northeast-1 apne1-az4 | 355 | 99% | 8.9 | 9 (12-19 00:22Z) |
| ap-northeast-2 apne2-az1 | 530 | 100% | 9.0 | 9 (12-19 06:06Z) |
| ap-northeast-2 apne2-az2 | 147 | 89% | 8.3 | 9 (12-19 00:22Z) |
| ap-northeast-2 apne2-az3 | 548 | 100% | 9.0 | 9 (12-19 06:06Z) |
| ap-northeast-2 apne2-az4 | 436 | 89% | 8.3 | 9 (12-18 21:04Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 202 | 82% | 7.9 | 9 (12-13 23:42Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 139 | 93% | 8.5 | 9 (12-19 00:22Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 123 | 89% | 8.3 | 9 (12-18 16:10Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 166 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-1 use1-az4 | 195 | 91% | 8.4 | 9 (12-18 09:25Z) |
| us-east-1 use1-az5 | 143 | 99% | 8.9 | 9 (12-19 06:06Z) |
| us-east-1 use1-az6 | 188 | 94% | 8.6 | 9 (12-19 00:22Z) |
| us-east-2 use2-az1 | 257 | 98% | 8.8 | 9 (12-19 06:06Z) |
| us-east-2 use2-az2 | 274 | 99% | 8.9 | 9 (12-18 09:25Z) |
| us-east-2 use2-az3 | 300 | 97% | 8.8 | 9 (12-18 09:25Z) |
| us-west-2 usw2-az1 | 162 | 98% | 8.9 | 9 (12-19 06:06Z) |
| us-west-2 usw2-az2 | 134 | 92% | 8.4 | 9 (12-19 06:06Z) |
| us-west-2 usw2-az3 | 202 | 91% | 8.4 | 9 (12-19 06:06Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.719900 | 2026-12-19T06:06:02Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.835200 | 2026-12-19T06:06:02Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.727600 | 2026-12-19T06:06:02Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.836100 | 2026-12-19T06:06:02Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.603000 | 2026-12-19T06:06:02Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740600 | 2026-12-19T06:06:02Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.614000 | 2026-12-19T06:06:02Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-12-19T06:06:02Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596100 | 2026-12-19T06:06:02Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.734000 | 2026-12-19T06:06:02Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.627900 | 2026-12-19T06:06:02Z |
| ap-south-1 | ap-south-1a | Windows | 0.335800 | 2026-12-19T06:06:02Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.832400 | 2026-12-19T06:06:02Z |
| ap-south-1 | ap-south-1b | Windows | 0.380800 | 2026-12-19T06:06:02Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.636700 | 2026-12-19T06:06:02Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.427900 | 2026-12-19T06:06:02Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.646400 | 2026-12-19T06:06:02Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.407800 | 2026-12-19T06:06:02Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.648900 | 2026-12-19T06:06:02Z |
| us-east-1 | us-east-1a | Windows | 0.308000 | 2026-12-19T06:06:02Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.950400 | 2026-12-19T06:06:02Z |
| us-east-1 | us-east-1b | Windows | 0.331500 | 2026-12-19T06:06:02Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.774900 | 2026-12-19T06:06:02Z |
| us-east-1 | us-east-1c | Windows | 0.300300 | 2026-12-19T06:06:02Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.715200 | 2026-12-19T06:06:02Z |
| us-east-1 | us-east-1d | Windows | 0.291400 | 2026-12-19T06:06:02Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.868800 | 2026-12-19T06:06:02Z |
| us-east-1 | us-east-1f | Windows | 0.293600 | 2026-12-19T06:06:02Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.679200 | 2026-12-19T06:06:02Z |
| us-east-2 | us-east-2a | Windows | 0.633800 | 2026-12-19T06:06:02Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.561300 | 2026-12-19T06:06:02Z |
| us-east-2 | us-east-2b | Windows | 0.635900 | 2026-12-19T06:06:02Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.546800 | 2026-12-19T06:06:02Z |
| us-east-2 | us-east-2c | Windows | 0.635500 | 2026-12-19T06:06:02Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.553700 | 2026-12-19T06:06:02Z |
| us-west-2 | us-west-2a | Windows | 0.284600 | 2026-12-19T06:06:02Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.704600 | 2026-12-19T06:06:02Z |
| us-west-2 | us-west-2b | Windows | 0.316800 | 2026-12-19T06:06:02Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.479800 | 2026-12-19T06:06:02Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-12-19T06:06:02Z |
