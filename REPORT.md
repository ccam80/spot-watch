# Spot placement score log

Generated 2026-11-29 14:13 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 619 | 48% | 5.1 | 9 (11-29 14:13Z) |
| ap-northeast-1 | 619 | 21% | 3.0 | 9 (11-29 14:13Z) |
| ap-northeast-2 | 619 | 69% | 7.0 | 9 (11-29 14:13Z) |
| ap-south-1 | 619 | 5% | 1.8 | 1 (11-29 14:13Z) |
| ap-southeast-2 | 619 | 4% | 1.3 | 9 (11-29 14:13Z) |
| ap-southeast-3 | 619 | 24% | 3.1 | 9 (11-29 14:13Z) |
| us-east-1 | 619 | 13% | 2.9 | 6 (11-29 14:13Z) |
| us-east-2 | 619 | 28% | 3.5 | 1 (11-29 14:13Z) |
| us-west-2 | 619 | 13% | 2.4 | 9 (11-29 14:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        911111111191191111119999999999999999999999999999
ap-northeast-1   211161999111112212123399999199999999999911995199
ap-northeast-2   911999899999911115119211199999999999999999999999
ap-south-1       222111111111111111111111211199899999999911111111
ap-southeast-2   111111121111111111112559113247586164599989999999
ap-southeast-3   111111111111113111138668783268889998448836899899
us-east-1        434334333333444333423345244444322333233225339996
us-east-2        111111111111111111114227222222222223218913998211
us-west-2        211333397997999911299999991113991999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 7 | 4 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 3 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 8 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 2 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 2 | 5 | 5 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 187 | 5% | 1.5 | 1 (11-28 18:15Z) |
| ap-east-1 ape1-az2 | 435 | 68% | 6.7 | 9 (11-29 14:13Z) |
| ap-northeast-1 apne1-az1 | 162 | 12% | 2.1 | 5 (11-29 14:13Z) |
| ap-northeast-1 apne1-az4 | 300 | 34% | 4.0 | 9 (11-29 14:13Z) |
| ap-northeast-2 apne2-az1 | 495 | 64% | 6.7 | 9 (11-29 08:17Z) |
| ap-northeast-2 apne2-az3 | 556 | 69% | 6.9 | 9 (11-29 14:13Z) |
| ap-northeast-2 apne2-az4 | 584 | 71% | 7.2 | 9 (11-29 14:13Z) |
| ap-south-1 aps1-az1 | 195 | 7% | 1.7 | 9 (11-29 05:14Z) |
| ap-south-1 aps1-az3 | 179 | 11% | 2.5 | 8 (11-29 03:17Z) |
| ap-southeast-2 apse2-az1 | 149 | 13% | 2.1 | 9 (11-29 14:13Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 112 | 0% | 1.0 | 1 (11-28 18:15Z) |
| ap-southeast-3 apse3-az3 | 369 | 39% | 4.3 | 9 (11-29 14:13Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 159 | 3% | 1.3 | 1 (11-29 07:14Z) |
| us-east-1 use1-az4 | 226 | 17% | 2.7 | 2 (11-29 14:13Z) |
| us-east-1 use1-az5 | 195 | 23% | 2.9 | 8 (11-29 13:12Z) |
| us-east-1 use1-az6 | 165 | 19% | 2.7 | 1 (11-29 07:14Z) |
| us-east-2 use2-az1 | 253 | 41% | 4.5 | 1 (11-28 15:12Z) |
| us-east-2 use2-az2 | 302 | 49% | 5.1 | 9 (11-29 10:13Z) |
| us-east-2 use2-az3 | 321 | 47% | 5.0 | 4 (11-29 10:13Z) |
| us-west-2 usw2-az1 | 216 | 31% | 3.8 | 9 (11-29 14:13Z) |
| us-west-2 usw2-az2 | 151 | 17% | 2.5 | 9 (11-29 12:19Z) |
| us-west-2 usw2-az3 | 252 | 23% | 3.1 | 9 (11-29 14:13Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 619 | 75% | 7.5 | 9 (11-29 14:13Z) |
| ap-northeast-1 | 619 | 74% | 7.2 | 9 (11-29 14:13Z) |
| ap-northeast-2 | 619 | 100% | 9.0 | 9 (11-29 14:13Z) |
| ap-south-1 | 619 | 57% | 5.9 | 3 (11-29 14:13Z) |
| ap-southeast-2 | 619 | 33% | 4.1 | 9 (11-29 14:13Z) |
| ap-southeast-3 | 619 | 24% | 3.1 | 9 (11-29 14:13Z) |
| us-east-1 | 619 | 76% | 6.8 | 9 (11-29 14:13Z) |
| us-east-2 | 619 | 68% | 6.7 | 9 (11-29 14:13Z) |
| us-west-2 | 619 | 56% | 5.9 | 9 (11-29 14:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   992999999999999999999999999999999999999999999999
ap-northeast-2   992999999999999999999999999999999999999999999999
ap-south-1       292999999999919681111112413999999999999922999113
ap-southeast-2   991999999999999999999999999999999999999999999999
ap-southeast-3   111111111111113111138668783268889998448836899899
us-east-1        898778878789999999999999999999999999999999999999
us-east-2        929221222111299999999999999995559998579999999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 6 | 6 | 5 | 4 | 3 | 3 | 4 | 4 | 3 | 5 | 4 | 5 | 5 | 5 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 3 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 5 | 5 | 5 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 6 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 5 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 6 | 6 | 5 | 7 | 7 | 8 | 7 | 7 | 7 | 6 | 5 | 5 | 6 | 6 | 5 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 409 | 87% | 8.2 | 9 (11-29 13:12Z) |
| ap-east-1 ape1-az2 | 356 | 88% | 8.3 | 9 (11-29 14:13Z) |
| ap-east-1 ape1-az3 | 392 | 89% | 8.3 | 9 (11-29 13:12Z) |
| ap-northeast-1 apne1-az1 | 247 | 96% | 8.7 | 9 (11-29 13:12Z) |
| ap-northeast-1 apne1-az2 | 233 | 88% | 8.3 | 9 (11-29 13:12Z) |
| ap-northeast-1 apne1-az4 | 325 | 99% | 8.9 | 9 (11-29 12:19Z) |
| ap-northeast-2 apne2-az1 | 485 | 100% | 9.0 | 9 (11-29 13:12Z) |
| ap-northeast-2 apne2-az2 | 132 | 88% | 8.2 | 9 (11-29 08:17Z) |
| ap-northeast-2 apne2-az3 | 511 | 100% | 9.0 | 9 (11-29 14:13Z) |
| ap-northeast-2 apne2-az4 | 395 | 88% | 8.3 | 9 (11-29 14:13Z) |
| ap-south-1 aps1-az1 | 193 | 89% | 8.3 | 9 (11-29 11:12Z) |
| ap-south-1 aps1-az2 | 196 | 81% | 7.8 | 9 (11-29 05:14Z) |
| ap-south-1 aps1-az3 | 219 | 90% | 8.4 | 9 (11-29 10:13Z) |
| ap-southeast-2 apse2-az1 | 102 | 90% | 8.4 | 9 (11-29 14:13Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 114 | 88% | 8.2 | 9 (11-29 06:22Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 148 | 99% | 9.0 | 9 (11-29 14:13Z) |
| us-east-1 use1-az4 | 177 | 90% | 8.3 | 9 (11-29 14:13Z) |
| us-east-1 use1-az5 | 124 | 98% | 8.9 | 9 (11-29 10:13Z) |
| us-east-1 use1-az6 | 165 | 94% | 8.6 | 9 (11-29 14:13Z) |
| us-east-2 use2-az1 | 220 | 99% | 8.9 | 9 (11-29 14:13Z) |
| us-east-2 use2-az2 | 233 | 99% | 8.9 | 9 (11-29 13:12Z) |
| us-east-2 use2-az3 | 268 | 97% | 8.8 | 9 (11-29 14:13Z) |
| us-west-2 usw2-az1 | 129 | 98% | 8.9 | 9 (11-29 14:13Z) |
| us-west-2 usw2-az2 | 123 | 93% | 8.5 | 9 (11-29 12:19Z) |
| us-west-2 usw2-az3 | 175 | 90% | 8.3 | 9 (11-29 13:12Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.718000 | 2026-11-29T14:13:15Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-29T14:13:15Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.732500 | 2026-11-29T14:13:15Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-29T14:13:15Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.626900 | 2026-11-29T14:13:15Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-29T14:13:15Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.632200 | 2026-11-29T14:13:15Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-29T14:13:15Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.624300 | 2026-11-29T14:13:15Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-29T14:13:15Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.693500 | 2026-11-29T14:13:15Z |
| ap-south-1 | ap-south-1a | Windows | 0.379000 | 2026-11-29T14:13:15Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.673800 | 2026-11-29T14:13:15Z |
| ap-south-1 | ap-south-1b | Windows | 0.390300 | 2026-11-29T14:13:15Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.705000 | 2026-11-29T14:13:15Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.492700 | 2026-11-29T14:13:15Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.589200 | 2026-11-29T14:13:15Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.512100 | 2026-11-29T14:13:15Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.777500 | 2026-11-29T14:13:15Z |
| us-east-1 | us-east-1a | Windows | 0.286200 | 2026-11-29T14:13:15Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.928400 | 2026-11-29T14:13:15Z |
| us-east-1 | us-east-1b | Windows | 0.360600 | 2026-11-29T14:13:15Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.899800 | 2026-11-29T14:13:15Z |
| us-east-1 | us-east-1c | Windows | 0.289200 | 2026-11-29T14:13:15Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.886700 | 2026-11-29T14:13:15Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-29T14:13:15Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.894600 | 2026-11-29T14:13:15Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-29T14:13:15Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.548600 | 2026-11-29T14:13:15Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-29T14:13:15Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.557000 | 2026-11-29T14:13:15Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-29T14:13:15Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.550900 | 2026-11-29T14:13:15Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-29T14:13:15Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.643800 | 2026-11-29T14:13:15Z |
| us-west-2 | us-west-2a | Windows | 0.293000 | 2026-11-29T14:13:15Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.890300 | 2026-11-29T14:13:15Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-29T14:13:15Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.546000 | 2026-11-29T14:13:15Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-29T14:13:15Z |
