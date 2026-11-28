# Spot placement score log

Generated 2026-11-28 21:12 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 602 | 46% | 5.0 | 9 (11-28 21:12Z) |
| ap-northeast-1 | 602 | 19% | 2.9 | 9 (11-28 21:12Z) |
| ap-northeast-2 | 602 | 68% | 6.9 | 9 (11-28 21:12Z) |
| ap-south-1 | 602 | 3% | 1.7 | 8 (11-28 21:12Z) |
| ap-southeast-2 | 602 | 1% | 1.1 | 5 (11-28 21:12Z) |
| ap-southeast-3 | 602 | 23% | 3.0 | 8 (11-28 21:12Z) |
| us-east-1 | 602 | 13% | 2.8 | 3 (11-28 21:12Z) |
| us-east-2 | 602 | 28% | 3.5 | 2 (11-28 21:12Z) |
| us-west-2 | 602 | 11% | 2.3 | 9 (11-28 21:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111111111111119111111111911911111199999999999
ap-northeast-1   999991292111111912111619991111122121233999991999
ap-northeast-2   999911111199999119119998999999111151192111999999
ap-south-1       111911211221111212221111111111111111111112111998
ap-southeast-2   111111111111111111111111211111111111125591132475
ap-southeast-3   111111111111111111111111111111131111386687832688
us-east-1        667544654554445354343343333334443334233452444443
us-east-2        111111111111191111111111111111111111142272222222
us-west-2        115213191121211232113333979979999112999999911139
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 7 | 4 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 8 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 1 | 1 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 4 | 5 | 6 | 4 | 5 | 6 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 2 | 3 | 2 | 2 | 4 | 2 | 3 | 2 | 3 | 2 | 3 | 3 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 187 | 5% | 1.5 | 1 (11-28 18:15Z) |
| ap-east-1 ape1-az2 | 418 | 66% | 6.6 | 9 (11-28 21:12Z) |
| ap-northeast-1 apne1-az1 | 156 | 10% | 2.0 | 3 (11-28 20:13Z) |
| ap-northeast-1 apne1-az4 | 287 | 31% | 3.8 | 9 (11-28 21:12Z) |
| ap-northeast-2 apne2-az1 | 487 | 64% | 6.6 | 9 (11-28 16:14Z) |
| ap-northeast-2 apne2-az3 | 539 | 68% | 6.9 | 9 (11-28 21:12Z) |
| ap-northeast-2 apne2-az4 | 567 | 70% | 7.1 | 9 (11-28 21:12Z) |
| ap-south-1 aps1-az1 | 187 | 3% | 1.4 | 7 (11-28 21:12Z) |
| ap-south-1 aps1-az3 | 173 | 8% | 2.3 | 3 (11-28 21:12Z) |
| ap-southeast-2 apse2-az1 | 135 | 5% | 1.4 | 5 (11-28 21:12Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 112 | 0% | 1.0 | 1 (11-28 18:15Z) |
| ap-southeast-3 apse3-az3 | 355 | 37% | 4.2 | 8 (11-28 21:12Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 158 | 3% | 1.3 | 1 (11-28 13:12Z) |
| us-east-1 use1-az4 | 220 | 17% | 2.7 | 2 (11-28 21:12Z) |
| us-east-1 use1-az5 | 192 | 22% | 2.9 | 1 (11-28 07:14Z) |
| us-east-1 use1-az6 | 162 | 19% | 2.7 | 1 (11-28 15:12Z) |
| us-east-2 use2-az1 | 253 | 41% | 4.5 | 1 (11-28 15:12Z) |
| us-east-2 use2-az2 | 299 | 49% | 5.1 | 1 (11-28 18:15Z) |
| us-east-2 use2-az3 | 319 | 47% | 5.0 | 2 (11-28 14:12Z) |
| us-west-2 usw2-az1 | 200 | 26% | 3.4 | 9 (11-28 21:12Z) |
| us-west-2 usw2-az2 | 148 | 16% | 2.4 | 6 (11-28 15:12Z) |
| us-west-2 usw2-az3 | 239 | 19% | 2.8 | 1 (11-28 17:11Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 602 | 75% | 7.5 | 9 (11-28 21:12Z) |
| ap-northeast-1 | 602 | 74% | 7.1 | 9 (11-28 21:12Z) |
| ap-northeast-2 | 602 | 100% | 9.0 | 9 (11-28 21:12Z) |
| ap-south-1 | 602 | 57% | 5.9 | 9 (11-28 21:12Z) |
| ap-southeast-2 | 602 | 32% | 3.9 | 9 (11-28 21:12Z) |
| ap-southeast-3 | 602 | 23% | 3.0 | 8 (11-28 21:12Z) |
| us-east-1 | 602 | 75% | 6.7 | 9 (11-28 21:12Z) |
| us-east-2 | 602 | 67% | 6.6 | 5 (11-28 21:12Z) |
| us-west-2 | 602 | 54% | 5.8 | 9 (11-28 21:12Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999992919919929999999999999999999999999999
ap-northeast-2   999999999999999999929999999999999999999999999999
ap-south-1       111911211221411512929999999999196811111124139999
ap-southeast-2   999991999191919119919999999999999999999999999999
ap-southeast-3   111111111111111111111111111111131111386687832688
us-east-1        999998999987888788987788787899999999999999999999
us-east-2        329111994939993399292212221112999999999999999955
us-west-2        449956999959699499999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 6 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 4 | 4 | 5 | 5 | 5 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 4 | 3 | 3 | 3 | 3 | 3 | 5 | 4 | 5 | 5 | 5 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 3 | 3 | 3 | 2 | 2 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 5 | 5 | 5 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 6 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 5 | 6 | 7 | 5 | 5 | 5 | 5 |
| us-west-2 | 6 | 5 | 4 | 5 | 6 | 6 | 8 | 6 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 5 | 5 | 6 | 6 | 5 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 394 | 86% | 8.2 | 9 (11-28 21:12Z) |
| ap-east-1 ape1-az2 | 350 | 88% | 8.3 | 9 (11-28 21:12Z) |
| ap-east-1 ape1-az3 | 386 | 89% | 8.3 | 9 (11-28 18:15Z) |
| ap-northeast-1 apne1-az1 | 242 | 95% | 8.7 | 9 (11-28 21:12Z) |
| ap-northeast-1 apne1-az2 | 226 | 88% | 8.3 | 9 (11-28 18:15Z) |
| ap-northeast-1 apne1-az4 | 314 | 99% | 8.9 | 9 (11-28 21:12Z) |
| ap-northeast-2 apne2-az1 | 476 | 100% | 9.0 | 9 (11-28 19:11Z) |
| ap-northeast-2 apne2-az2 | 131 | 88% | 8.2 | 9 (11-28 02:18Z) |
| ap-northeast-2 apne2-az3 | 500 | 100% | 9.0 | 9 (11-28 19:11Z) |
| ap-northeast-2 apne2-az4 | 390 | 88% | 8.3 | 9 (11-28 21:12Z) |
| ap-south-1 aps1-az1 | 189 | 88% | 8.3 | 9 (11-28 19:11Z) |
| ap-south-1 aps1-az2 | 192 | 81% | 7.8 | 9 (11-28 20:13Z) |
| ap-south-1 aps1-az3 | 212 | 90% | 8.4 | 9 (11-28 05:14Z) |
| ap-southeast-2 apse2-az1 | 94 | 89% | 8.3 | 9 (11-28 21:12Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 111 | 87% | 8.2 | 9 (11-28 19:11Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 74 | 39% | 5.2 | 9 (10-31 22:12Z) |
| us-east-1 use1-az1 | 37 | 59% | 6.1 | 9 (11-28 17:11Z) |
| us-east-1 use1-az2 | 138 | 99% | 9.0 | 9 (11-28 21:12Z) |
| us-east-1 use1-az4 | 169 | 90% | 8.3 | 9 (11-28 17:11Z) |
| us-east-1 use1-az5 | 119 | 98% | 8.9 | 9 (11-28 15:12Z) |
| us-east-1 use1-az6 | 159 | 94% | 8.5 | 9 (11-28 21:12Z) |
| us-east-2 use2-az1 | 216 | 99% | 8.9 | 9 (11-28 14:12Z) |
| us-east-2 use2-az2 | 229 | 99% | 8.9 | 9 (11-28 15:12Z) |
| us-east-2 use2-az3 | 261 | 97% | 8.8 | 9 (11-28 19:11Z) |
| us-west-2 usw2-az1 | 120 | 98% | 8.9 | 9 (11-28 21:12Z) |
| us-west-2 usw2-az2 | 117 | 92% | 8.5 | 9 (11-28 17:11Z) |
| us-west-2 usw2-az3 | 169 | 89% | 8.3 | 9 (11-28 21:12Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.712000 | 2026-11-28T21:12:21Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-28T21:12:21Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.731800 | 2026-11-28T21:12:21Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-28T21:12:21Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.620900 | 2026-11-28T21:12:21Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-28T21:12:21Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.628800 | 2026-11-28T21:12:21Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-28T21:12:21Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.621200 | 2026-11-28T21:12:21Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-28T21:12:21Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.715500 | 2026-11-28T21:12:21Z |
| ap-south-1 | ap-south-1a | Windows | 0.384000 | 2026-11-28T21:12:21Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.675900 | 2026-11-28T21:12:21Z |
| ap-south-1 | ap-south-1b | Windows | 0.394600 | 2026-11-28T21:12:21Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.707000 | 2026-11-28T21:12:21Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.498100 | 2026-11-28T21:12:21Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.584000 | 2026-11-28T21:12:21Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.516700 | 2026-11-28T21:12:21Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.782200 | 2026-11-28T21:12:21Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-11-28T21:12:21Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.923100 | 2026-11-28T21:12:21Z |
| us-east-1 | us-east-1b | Windows | 0.350900 | 2026-11-28T21:12:21Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.893900 | 2026-11-28T21:12:21Z |
| us-east-1 | us-east-1c | Windows | 0.287400 | 2026-11-28T21:12:21Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.883400 | 2026-11-28T21:12:21Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-28T21:12:21Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.881200 | 2026-11-28T21:12:21Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-28T21:12:21Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.548800 | 2026-11-28T21:12:21Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-28T21:12:21Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.562100 | 2026-11-28T21:12:21Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-28T21:12:21Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.550900 | 2026-11-28T21:12:21Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-28T21:12:21Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.653500 | 2026-11-28T21:12:21Z |
| us-west-2 | us-west-2a | Windows | 0.289600 | 2026-11-28T21:12:21Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.905700 | 2026-11-28T21:12:21Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-28T21:12:21Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.550000 | 2026-11-28T21:12:21Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-28T21:12:21Z |
