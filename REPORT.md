# Spot placement score log

Generated 2026-11-30 11:15 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 640 | 48% | 5.1 | 9 (11-30 11:15Z) |
| ap-northeast-1 | 640 | 21% | 3.1 | 1 (11-30 11:15Z) |
| ap-northeast-2 | 640 | 68% | 6.9 | 6 (11-30 11:15Z) |
| ap-south-1 | 640 | 6% | 1.9 | 1 (11-30 11:15Z) |
| ap-southeast-2 | 640 | 5% | 1.3 | 1 (11-30 11:15Z) |
| ap-southeast-3 | 640 | 25% | 3.2 | 8 (11-30 11:15Z) |
| us-east-1 | 640 | 14% | 2.9 | 3 (11-30 11:15Z) |
| us-east-2 | 640 | 30% | 3.6 | 4 (11-30 11:15Z) |
| us-west-2 | 640 | 14% | 2.5 | 1 (11-30 11:15Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999921111119999
ap-northeast-1   399999199999999999911995199999999993111111111111
ap-northeast-2   211199999999999999999999999999999999921111119916
ap-south-1       111211199899999999911111111399999899991111111111
ap-southeast-2   559113247586164599989999999618988611111111111111
ap-southeast-3   668783268889998448836899899898789888311111111118
us-east-1        345244444322333233225339996984382232355444332333
us-east-2        227222222222223218913998211112999999999999999914
us-west-2        999991113991999999999999999921196991249991111111
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 5 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 3 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 5 | 4 | 3 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 3 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| us-west-2 | 3 | 2 | 3 | 3 | 3 | 2 | 4 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 190 | 5% | 1.5 | 1 (11-30 11:15Z) |
| ap-east-1 ape1-az2 | 447 | 68% | 6.8 | 9 (11-30 11:15Z) |
| ap-northeast-1 apne1-az1 | 171 | 13% | 2.2 | 1 (11-30 10:16Z) |
| ap-northeast-1 apne1-az4 | 309 | 35% | 4.1 | 1 (11-30 05:17Z) |
| ap-northeast-2 apne2-az1 | 505 | 65% | 6.7 | 1 (11-30 10:16Z) |
| ap-northeast-2 apne2-az3 | 569 | 69% | 6.9 | 1 (11-30 09:21Z) |
| ap-northeast-2 apne2-az4 | 601 | 71% | 7.2 | 1 (11-30 10:16Z) |
| ap-south-1 aps1-az1 | 207 | 10% | 1.9 | 1 (11-30 11:15Z) |
| ap-south-1 aps1-az3 | 187 | 14% | 2.7 | 1 (11-30 05:17Z) |
| ap-southeast-2 apse2-az1 | 159 | 14% | 2.1 | 1 (11-30 10:16Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 114 | 0% | 1.0 | 1 (11-30 10:16Z) |
| ap-southeast-3 apse3-az3 | 379 | 40% | 4.4 | 8 (11-30 11:15Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 162 | 2% | 1.3 | 1 (11-30 11:15Z) |
| us-east-1 use1-az4 | 236 | 17% | 2.6 | 2 (11-30 11:15Z) |
| us-east-1 use1-az5 | 199 | 23% | 2.9 | 1 (11-30 10:16Z) |
| us-east-1 use1-az6 | 170 | 18% | 2.6 | 1 (11-30 11:15Z) |
| us-east-2 use2-az1 | 267 | 44% | 4.7 | 1 (11-30 11:15Z) |
| us-east-2 use2-az2 | 318 | 51% | 5.3 | 9 (11-30 09:21Z) |
| us-east-2 use2-az3 | 339 | 49% | 5.2 | 2 (11-30 11:15Z) |
| us-west-2 usw2-az1 | 223 | 33% | 3.9 | 1 (11-30 05:17Z) |
| us-west-2 usw2-az2 | 156 | 17% | 2.5 | 1 (11-30 10:16Z) |
| us-west-2 usw2-az3 | 265 | 24% | 3.2 | 1 (11-30 11:15Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 640 | 76% | 7.6 | 9 (11-30 11:15Z) |
| ap-northeast-1 | 640 | 74% | 7.1 | 9 (11-30 11:15Z) |
| ap-northeast-2 | 640 | 100% | 9.0 | 9 (11-30 11:15Z) |
| ap-south-1 | 640 | 57% | 5.9 | 1 (11-30 11:15Z) |
| ap-southeast-2 | 640 | 35% | 4.2 | 9 (11-30 11:15Z) |
| ap-southeast-3 | 640 | 25% | 3.2 | 8 (11-30 11:15Z) |
| us-east-1 | 640 | 76% | 6.8 | 9 (11-30 11:15Z) |
| us-east-2 | 640 | 69% | 6.8 | 9 (11-30 11:15Z) |
| us-west-2 | 640 | 57% | 6.0 | 9 (11-30 11:15Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999911112222259
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       112413999999999999922999113999999999999911111111
ap-southeast-2   999999999999999999999999999999999999991111111999
ap-southeast-3   668783268889998448836899899898789888311111111118
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999995559998579999999999999999999999999999999
us-west-2        999999999999999999999999999999999999999999993949
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 5 | 4 | 5 | 5 | 6 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 421 | 87% | 8.2 | 9 (11-30 11:15Z) |
| ap-east-1 ape1-az2 | 370 | 89% | 8.3 | 9 (11-30 10:16Z) |
| ap-east-1 ape1-az3 | 406 | 89% | 8.3 | 9 (11-30 11:15Z) |
| ap-northeast-1 apne1-az1 | 252 | 96% | 8.7 | 9 (11-29 23:12Z) |
| ap-northeast-1 apne1-az2 | 239 | 89% | 8.3 | 9 (11-30 11:15Z) |
| ap-northeast-1 apne1-az4 | 327 | 99% | 8.9 | 9 (11-29 23:12Z) |
| ap-northeast-2 apne2-az1 | 494 | 100% | 9.0 | 9 (11-30 11:15Z) |
| ap-northeast-2 apne2-az2 | 137 | 88% | 8.2 | 9 (11-30 08:22Z) |
| ap-northeast-2 apne2-az3 | 517 | 100% | 9.0 | 9 (11-30 08:22Z) |
| ap-northeast-2 apne2-az4 | 404 | 88% | 8.3 | 9 (11-30 08:22Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 226 | 91% | 8.4 | 9 (11-30 03:19Z) |
| ap-southeast-2 apse2-az1 | 112 | 91% | 8.4 | 9 (11-30 11:15Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 116 | 88% | 8.2 | 9 (11-29 19:11Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 155 | 99% | 9.0 | 9 (11-30 10:16Z) |
| us-east-1 use1-az4 | 187 | 91% | 8.4 | 9 (11-30 11:15Z) |
| us-east-1 use1-az5 | 133 | 98% | 8.9 | 9 (11-30 11:15Z) |
| us-east-1 use1-az6 | 174 | 94% | 8.6 | 9 (11-30 10:16Z) |
| us-east-2 use2-az1 | 233 | 99% | 8.9 | 9 (11-30 10:16Z) |
| us-east-2 use2-az2 | 247 | 99% | 8.9 | 9 (11-30 11:15Z) |
| us-east-2 use2-az3 | 277 | 97% | 8.8 | 9 (11-30 08:22Z) |
| us-west-2 usw2-az1 | 143 | 99% | 8.9 | 9 (11-30 11:15Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 188 | 90% | 8.3 | 9 (11-30 11:15Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.719800 | 2026-11-30T11:15:35Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-30T11:15:35Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.725100 | 2026-11-30T11:15:35Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-30T11:15:35Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.633300 | 2026-11-30T11:15:35Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-30T11:15:35Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.634000 | 2026-11-30T11:15:35Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-30T11:15:35Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.624600 | 2026-11-30T11:15:35Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-30T11:15:35Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.660000 | 2026-11-30T11:15:35Z |
| ap-south-1 | ap-south-1a | Windows | 0.370200 | 2026-11-30T11:15:35Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.672100 | 2026-11-30T11:15:35Z |
| ap-south-1 | ap-south-1b | Windows | 0.386100 | 2026-11-30T11:15:35Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.702700 | 2026-11-30T11:15:35Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.490600 | 2026-11-30T11:15:35Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.594000 | 2026-11-30T11:15:35Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.506500 | 2026-11-30T11:15:35Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.773000 | 2026-11-30T11:15:35Z |
| us-east-1 | us-east-1a | Windows | 0.291400 | 2026-11-30T11:15:35Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.937900 | 2026-11-30T11:15:35Z |
| us-east-1 | us-east-1b | Windows | 0.366600 | 2026-11-30T11:15:35Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.905000 | 2026-11-30T11:15:35Z |
| us-east-1 | us-east-1c | Windows | 0.294300 | 2026-11-30T11:15:35Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.897800 | 2026-11-30T11:15:35Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-30T11:15:35Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.899300 | 2026-11-30T11:15:35Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-30T11:15:35Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.549800 | 2026-11-30T11:15:35Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-30T11:15:35Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.559800 | 2026-11-30T11:15:35Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-30T11:15:35Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.551700 | 2026-11-30T11:15:35Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-30T11:15:35Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.610200 | 2026-11-30T11:15:35Z |
| us-west-2 | us-west-2a | Windows | 0.288700 | 2026-11-30T11:15:35Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.852000 | 2026-11-30T11:15:35Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-30T11:15:35Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.532600 | 2026-11-30T11:15:35Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-30T11:15:35Z |
