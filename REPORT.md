# Spot placement score log

Generated 2026-11-29 00:38 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 605 | 46% | 5.0 | 9 (11-29 00:38Z) |
| ap-northeast-1 | 605 | 19% | 2.9 | 9 (11-29 00:38Z) |
| ap-northeast-2 | 605 | 68% | 6.9 | 9 (11-29 00:38Z) |
| ap-south-1 | 605 | 4% | 1.7 | 9 (11-29 00:38Z) |
| ap-southeast-2 | 605 | 2% | 1.1 | 1 (11-29 00:38Z) |
| ap-southeast-3 | 605 | 23% | 3.0 | 9 (11-29 00:38Z) |
| us-east-1 | 605 | 13% | 2.8 | 3 (11-29 00:38Z) |
| us-east-2 | 605 | 28% | 3.5 | 2 (11-29 00:38Z) |
| us-west-2 | 605 | 11% | 2.3 | 9 (11-29 00:38Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111111111119111111111911911111199999999999999
ap-northeast-1   991292111111912111619991111122121233999991999999
ap-northeast-2   911111199999119119998999999111151192111999999999
ap-south-1       911211221111212221111111111111111111112111998999
ap-southeast-2   111111111111111111111211111111111125591132475861
ap-southeast-3   111111111111111111111111111131111386687832688899
us-east-1        544654554445354343343333334443334233452444443223
us-east-2        111111111191111111111111111111111142272222222222
us-west-2        213191121211232113333979979999112999999911139919
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 7 | 4 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 3 |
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
| ap-east-1 ape1-az2 | 421 | 67% | 6.6 | 9 (11-29 00:38Z) |
| ap-northeast-1 apne1-az1 | 157 | 11% | 2.0 | 5 (11-28 23:12Z) |
| ap-northeast-1 apne1-az4 | 290 | 31% | 3.8 | 9 (11-29 00:38Z) |
| ap-northeast-2 apne2-az1 | 488 | 64% | 6.6 | 9 (11-29 00:38Z) |
| ap-northeast-2 apne2-az3 | 542 | 68% | 6.9 | 9 (11-29 00:38Z) |
| ap-northeast-2 apne2-az4 | 570 | 70% | 7.1 | 9 (11-29 00:38Z) |
| ap-south-1 aps1-az1 | 190 | 5% | 1.5 | 9 (11-29 00:38Z) |
| ap-south-1 aps1-az3 | 176 | 10% | 2.4 | 8 (11-29 00:38Z) |
| ap-southeast-2 apse2-az1 | 137 | 7% | 1.5 | 6 (11-28 23:12Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 112 | 0% | 1.0 | 1 (11-28 18:15Z) |
| ap-southeast-3 apse3-az3 | 358 | 37% | 4.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 158 | 3% | 1.3 | 1 (11-28 13:12Z) |
| us-east-1 use1-az4 | 220 | 17% | 2.7 | 2 (11-28 21:12Z) |
| us-east-1 use1-az5 | 192 | 22% | 2.9 | 1 (11-28 07:14Z) |
| us-east-1 use1-az6 | 164 | 19% | 2.7 | 1 (11-28 23:12Z) |
| us-east-2 use2-az1 | 253 | 41% | 4.5 | 1 (11-28 15:12Z) |
| us-east-2 use2-az2 | 299 | 49% | 5.1 | 1 (11-28 18:15Z) |
| us-east-2 use2-az3 | 319 | 47% | 5.0 | 2 (11-28 14:12Z) |
| us-west-2 usw2-az1 | 202 | 27% | 3.4 | 9 (11-29 00:38Z) |
| us-west-2 usw2-az2 | 148 | 16% | 2.4 | 6 (11-28 15:12Z) |
| us-west-2 usw2-az3 | 240 | 19% | 2.8 | 2 (11-29 00:38Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 605 | 75% | 7.5 | 9 (11-29 00:38Z) |
| ap-northeast-1 | 605 | 74% | 7.1 | 9 (11-29 00:38Z) |
| ap-northeast-2 | 605 | 100% | 9.0 | 9 (11-29 00:38Z) |
| ap-south-1 | 605 | 57% | 5.9 | 9 (11-29 00:38Z) |
| ap-southeast-2 | 605 | 32% | 4.0 | 9 (11-29 00:38Z) |
| ap-southeast-3 | 605 | 23% | 3.0 | 9 (11-29 00:38Z) |
| us-east-1 | 605 | 75% | 6.7 | 9 (11-29 00:38Z) |
| us-east-2 | 605 | 68% | 6.6 | 9 (11-29 00:38Z) |
| us-west-2 | 605 | 55% | 5.9 | 9 (11-29 00:38Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999992919919929999999999999999999999999999999
ap-northeast-2   999999999999999929999999999999999999999999999999
ap-south-1       911211221411512929999999999196811111124139999999
ap-southeast-2   991999191919119919999999999999999999999999999999
ap-southeast-3   111111111111111111111111111131111386687832688899
us-east-1        998999987888788987788787899999999999999999999999
us-east-2        111994939993399292212221112999999999999999955599
us-west-2        956999959699499999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 4 | 4 | 5 | 5 | 5 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 4 | 3 | 3 | 3 | 3 | 3 | 5 | 4 | 5 | 5 | 5 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 3 | 3 | 2 | 2 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 5 | 5 | 5 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 6 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 5 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 4 | 5 | 6 | 6 | 8 | 6 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 5 | 5 | 6 | 6 | 5 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 396 | 86% | 8.2 | 9 (11-29 00:38Z) |
| ap-east-1 ape1-az2 | 350 | 88% | 8.3 | 9 (11-28 21:12Z) |
| ap-east-1 ape1-az3 | 386 | 89% | 8.3 | 9 (11-28 18:15Z) |
| ap-northeast-1 apne1-az1 | 244 | 95% | 8.7 | 9 (11-29 00:38Z) |
| ap-northeast-1 apne1-az2 | 226 | 88% | 8.3 | 9 (11-28 18:15Z) |
| ap-northeast-1 apne1-az4 | 316 | 99% | 8.9 | 9 (11-29 00:38Z) |
| ap-northeast-2 apne2-az1 | 476 | 100% | 9.0 | 9 (11-28 19:11Z) |
| ap-northeast-2 apne2-az2 | 131 | 88% | 8.2 | 9 (11-28 02:18Z) |
| ap-northeast-2 apne2-az3 | 501 | 100% | 9.0 | 9 (11-28 23:12Z) |
| ap-northeast-2 apne2-az4 | 392 | 88% | 8.3 | 9 (11-29 00:38Z) |
| ap-south-1 aps1-az1 | 190 | 88% | 8.3 | 9 (11-28 23:12Z) |
| ap-south-1 aps1-az2 | 194 | 81% | 7.8 | 9 (11-29 00:38Z) |
| ap-south-1 aps1-az3 | 213 | 90% | 8.4 | 9 (11-28 23:12Z) |
| ap-southeast-2 apse2-az1 | 95 | 89% | 8.3 | 9 (11-28 23:12Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 113 | 88% | 8.2 | 9 (11-29 00:38Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 38 | 61% | 6.1 | 9 (11-28 22:12Z) |
| us-east-1 use1-az2 | 139 | 99% | 9.0 | 9 (11-28 23:12Z) |
| us-east-1 use1-az4 | 172 | 90% | 8.3 | 9 (11-29 00:38Z) |
| us-east-1 use1-az5 | 120 | 98% | 8.9 | 9 (11-28 23:12Z) |
| us-east-1 use1-az6 | 159 | 94% | 8.5 | 9 (11-28 21:12Z) |
| us-east-2 use2-az1 | 216 | 99% | 8.9 | 9 (11-28 14:12Z) |
| us-east-2 use2-az2 | 230 | 99% | 8.9 | 9 (11-28 23:12Z) |
| us-east-2 use2-az3 | 261 | 97% | 8.8 | 9 (11-28 19:11Z) |
| us-west-2 usw2-az1 | 121 | 98% | 8.9 | 9 (11-28 23:12Z) |
| us-west-2 usw2-az2 | 119 | 92% | 8.5 | 9 (11-29 00:38Z) |
| us-west-2 usw2-az3 | 172 | 90% | 8.3 | 9 (11-29 00:38Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.712000 | 2026-11-29T00:38:01Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-29T00:38:01Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.731800 | 2026-11-29T00:38:01Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-29T00:38:01Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.620700 | 2026-11-29T00:38:01Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-29T00:38:01Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.628800 | 2026-11-29T00:38:01Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-29T00:38:01Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.618800 | 2026-11-29T00:38:01Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-29T00:38:01Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.715500 | 2026-11-29T00:38:01Z |
| ap-south-1 | ap-south-1a | Windows | 0.383100 | 2026-11-29T00:38:01Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.675000 | 2026-11-29T00:38:01Z |
| ap-south-1 | ap-south-1b | Windows | 0.394400 | 2026-11-29T00:38:01Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.707000 | 2026-11-29T00:38:01Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.497500 | 2026-11-29T00:38:01Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.584100 | 2026-11-29T00:38:01Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.514100 | 2026-11-29T00:38:01Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.782200 | 2026-11-29T00:38:01Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-11-29T00:38:01Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.923100 | 2026-11-29T00:38:01Z |
| us-east-1 | us-east-1b | Windows | 0.350900 | 2026-11-29T00:38:01Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.893900 | 2026-11-29T00:38:01Z |
| us-east-1 | us-east-1c | Windows | 0.287400 | 2026-11-29T00:38:01Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.883400 | 2026-11-29T00:38:01Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-29T00:38:01Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.887700 | 2026-11-29T00:38:01Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-29T00:38:01Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.548800 | 2026-11-29T00:38:01Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-29T00:38:01Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.562100 | 2026-11-29T00:38:01Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-29T00:38:01Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.550900 | 2026-11-29T00:38:01Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-29T00:38:01Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.653500 | 2026-11-29T00:38:01Z |
| us-west-2 | us-west-2a | Windows | 0.289600 | 2026-11-29T00:38:01Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.905500 | 2026-11-29T00:38:01Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-29T00:38:01Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.551000 | 2026-11-29T00:38:01Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-29T00:38:01Z |
