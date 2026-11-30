# Spot placement score log

Generated 2026-11-30 08:22 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 637 | 48% | 5.1 | 9 (11-30 08:22Z) |
| ap-northeast-1 | 637 | 21% | 3.1 | 1 (11-30 08:22Z) |
| ap-northeast-2 | 637 | 68% | 6.9 | 9 (11-30 08:22Z) |
| ap-south-1 | 637 | 6% | 1.9 | 1 (11-30 08:22Z) |
| ap-southeast-2 | 637 | 5% | 1.3 | 1 (11-30 08:22Z) |
| ap-southeast-3 | 637 | 25% | 3.2 | 1 (11-30 08:22Z) |
| us-east-1 | 637 | 14% | 2.9 | 2 (11-30 08:22Z) |
| us-east-2 | 637 | 30% | 3.6 | 9 (11-30 08:22Z) |
| us-west-2 | 637 | 14% | 2.5 | 1 (11-30 08:22Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        119999999999999999999999999999999999999921111119
ap-northeast-1   123399999199999999999911995199999999993111111111
ap-northeast-2   119211199999999999999999999999999999999921111119
ap-south-1       111111211199899999999911111111399999899991111111
ap-southeast-2   112559113247586164599989999999618988611111111111
ap-southeast-3   138668783268889998448836899899898789888311111111
us-east-1        423345244444322333233225339996984382232355444332
us-east-2        114227222222222223218913998211112999999999999999
us-west-2        299999991113991999999999999999921196991249991111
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
| ap-east-1 ape1-az1 | 189 | 5% | 1.5 | 1 (11-30 05:17Z) |
| ap-east-1 ape1-az2 | 444 | 68% | 6.8 | 9 (11-30 08:22Z) |
| ap-northeast-1 apne1-az1 | 170 | 13% | 2.2 | 1 (11-30 08:22Z) |
| ap-northeast-1 apne1-az4 | 309 | 35% | 4.1 | 1 (11-30 05:17Z) |
| ap-northeast-2 apne2-az1 | 504 | 65% | 6.7 | 8 (11-30 08:22Z) |
| ap-northeast-2 apne2-az3 | 568 | 69% | 6.9 | 1 (11-30 07:20Z) |
| ap-northeast-2 apne2-az4 | 599 | 71% | 7.2 | 9 (11-30 08:22Z) |
| ap-south-1 aps1-az1 | 206 | 10% | 1.9 | 1 (11-30 07:20Z) |
| ap-south-1 aps1-az3 | 187 | 14% | 2.7 | 1 (11-30 05:17Z) |
| ap-southeast-2 apse2-az1 | 158 | 15% | 2.1 | 1 (11-30 08:22Z) |
| ap-southeast-2 apse2-az2 | 91 | 0% | 1.0 | 1 (11-28 07:14Z) |
| ap-southeast-3 apse3-az1 | 113 | 0% | 1.0 | 1 (11-30 05:17Z) |
| ap-southeast-3 apse3-az3 | 377 | 40% | 4.4 | 3 (11-30 00:38Z) |
| us-east-1 use1-az1 | 136 | 0% | 1.0 | 1 (11-28 17:11Z) |
| us-east-1 use1-az2 | 160 | 2% | 1.3 | 1 (11-30 02:21Z) |
| us-east-1 use1-az4 | 234 | 17% | 2.7 | 2 (11-30 07:20Z) |
| us-east-1 use1-az5 | 198 | 23% | 2.9 | 1 (11-30 08:22Z) |
| us-east-1 use1-az6 | 168 | 18% | 2.6 | 1 (11-30 07:20Z) |
| us-east-2 use2-az1 | 265 | 44% | 4.7 | 9 (11-30 08:22Z) |
| us-east-2 use2-az2 | 317 | 51% | 5.3 | 9 (11-30 08:22Z) |
| us-east-2 use2-az3 | 336 | 49% | 5.2 | 9 (11-30 08:22Z) |
| us-west-2 usw2-az1 | 223 | 33% | 3.9 | 1 (11-30 05:17Z) |
| us-west-2 usw2-az2 | 155 | 17% | 2.5 | 1 (11-30 08:22Z) |
| us-west-2 usw2-az3 | 263 | 24% | 3.2 | 1 (11-30 07:20Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 637 | 76% | 7.6 | 9 (11-30 08:22Z) |
| ap-northeast-1 | 637 | 74% | 7.1 | 2 (11-30 08:22Z) |
| ap-northeast-2 | 637 | 100% | 9.0 | 9 (11-30 08:22Z) |
| ap-south-1 | 637 | 58% | 5.9 | 1 (11-30 08:22Z) |
| ap-southeast-2 | 637 | 34% | 4.1 | 1 (11-30 08:22Z) |
| ap-southeast-3 | 637 | 25% | 3.2 | 1 (11-30 08:22Z) |
| us-east-1 | 637 | 76% | 6.8 | 9 (11-30 08:22Z) |
| us-east-2 | 637 | 69% | 6.7 | 9 (11-30 08:22Z) |
| us-west-2 | 637 | 57% | 6.0 | 3 (11-30 08:22Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999911112222
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       111112413999999999999922999113999999999999911111
ap-southeast-2   999999999999999999999999999999999999999991111111
ap-southeast-3   138668783268889998448836899899898789888311111111
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999995559998579999999999999999999999999999
us-west-2        999999999999999999999999999999999999999999999993
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-northeast-1 | 7 | 4 | 3 | 4 | 4 | 5 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 8 | 8 | 8 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 4 | 4 | 3 | 5 | 4 | 5 | 5 | 6 | 7 | 8 | 7 | 7 | 8 | 8 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 7 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 6 | 5 | 6 | 6 | 6 | 6 | 6 | 6 |
| us-east-2 | 7 | 6 | 6 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 5 | 6 |
| us-west-2 | 6 | 5 | 5 | 5 | 6 | 6 | 8 | 7 | 6 | 5 | 7 | 7 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 5 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 418 | 87% | 8.2 | 9 (11-30 08:22Z) |
| ap-east-1 ape1-az2 | 369 | 89% | 8.3 | 9 (11-30 08:22Z) |
| ap-east-1 ape1-az3 | 403 | 89% | 8.3 | 9 (11-30 08:22Z) |
| ap-northeast-1 apne1-az1 | 252 | 96% | 8.7 | 9 (11-29 23:12Z) |
| ap-northeast-1 apne1-az2 | 238 | 89% | 8.3 | 9 (11-29 21:12Z) |
| ap-northeast-1 apne1-az4 | 327 | 99% | 8.9 | 9 (11-29 23:12Z) |
| ap-northeast-2 apne2-az1 | 492 | 100% | 9.0 | 9 (11-30 08:22Z) |
| ap-northeast-2 apne2-az2 | 137 | 88% | 8.2 | 9 (11-30 08:22Z) |
| ap-northeast-2 apne2-az3 | 517 | 100% | 9.0 | 9 (11-30 08:22Z) |
| ap-northeast-2 apne2-az4 | 404 | 88% | 8.3 | 9 (11-30 08:22Z) |
| ap-south-1 aps1-az1 | 197 | 89% | 8.3 | 9 (11-30 01:17Z) |
| ap-south-1 aps1-az2 | 200 | 82% | 7.8 | 9 (11-30 03:19Z) |
| ap-south-1 aps1-az3 | 226 | 91% | 8.4 | 9 (11-30 03:19Z) |
| ap-southeast-2 apse2-az1 | 109 | 91% | 8.4 | 9 (11-30 01:17Z) |
| ap-southeast-2 apse2-az2 | 3 | 67% | 7.0 | 9 (10-31 19:10Z) |
| ap-southeast-2 apse2-az3 | 116 | 88% | 8.2 | 9 (11-29 19:11Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 75 | 40% | 5.2 | 9 (11-29 00:38Z) |
| us-east-1 use1-az1 | 39 | 62% | 6.2 | 9 (11-29 11:12Z) |
| us-east-1 use1-az2 | 153 | 99% | 9.0 | 9 (11-30 05:17Z) |
| us-east-1 use1-az4 | 184 | 91% | 8.4 | 9 (11-30 05:17Z) |
| us-east-1 use1-az5 | 130 | 98% | 8.9 | 9 (11-30 06:33Z) |
| us-east-1 use1-az6 | 173 | 94% | 8.6 | 9 (11-30 06:33Z) |
| us-east-2 use2-az1 | 232 | 99% | 8.9 | 9 (11-30 08:22Z) |
| us-east-2 use2-az2 | 244 | 99% | 8.9 | 9 (11-30 08:22Z) |
| us-east-2 use2-az3 | 277 | 97% | 8.8 | 9 (11-30 08:22Z) |
| us-west-2 usw2-az1 | 141 | 99% | 8.9 | 9 (11-30 07:20Z) |
| us-west-2 usw2-az2 | 126 | 93% | 8.5 | 9 (11-30 06:33Z) |
| us-west-2 usw2-az3 | 186 | 90% | 8.3 | 9 (11-30 07:20Z) |
| us-west-2 usw2-az4 | 1 | 100% | 9.0 | 9 (11-28 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.719800 | 2026-11-30T08:22:15Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.840600 | 2026-11-30T08:22:15Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.725100 | 2026-11-30T08:22:15Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.840600 | 2026-11-30T08:22:15Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.634500 | 2026-11-30T08:22:15Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.740700 | 2026-11-30T08:22:15Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.634000 | 2026-11-30T08:22:15Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.740700 | 2026-11-30T08:22:15Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.627900 | 2026-11-30T08:22:15Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.740700 | 2026-11-30T08:22:15Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.668800 | 2026-11-30T08:22:15Z |
| ap-south-1 | ap-south-1a | Windows | 0.370700 | 2026-11-30T08:22:15Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.672100 | 2026-11-30T08:22:15Z |
| ap-south-1 | ap-south-1b | Windows | 0.386100 | 2026-11-30T08:22:15Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.702700 | 2026-11-30T08:22:15Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.490600 | 2026-11-30T08:22:15Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.594000 | 2026-11-30T08:22:15Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.506500 | 2026-11-30T08:22:15Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.773900 | 2026-11-30T08:22:15Z |
| us-east-1 | us-east-1a | Windows | 0.291300 | 2026-11-30T08:22:15Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.936900 | 2026-11-30T08:22:15Z |
| us-east-1 | us-east-1b | Windows | 0.363600 | 2026-11-30T08:22:15Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.905000 | 2026-11-30T08:22:15Z |
| us-east-1 | us-east-1c | Windows | 0.292100 | 2026-11-30T08:22:15Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.897800 | 2026-11-30T08:22:15Z |
| us-east-1 | us-east-1d | Windows | 0.284600 | 2026-11-30T08:22:15Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.899300 | 2026-11-30T08:22:15Z |
| us-east-1 | us-east-1f | Windows | 0.284600 | 2026-11-30T08:22:15Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.549700 | 2026-11-30T08:22:15Z |
| us-east-2 | us-east-2a | Windows | 0.636700 | 2026-11-30T08:22:15Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.559800 | 2026-11-30T08:22:15Z |
| us-east-2 | us-east-2b | Windows | 0.636700 | 2026-11-30T08:22:15Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.551500 | 2026-11-30T08:22:15Z |
| us-east-2 | us-east-2c | Windows | 0.636700 | 2026-11-30T08:22:15Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.621600 | 2026-11-30T08:22:15Z |
| us-west-2 | us-west-2a | Windows | 0.288700 | 2026-11-30T08:22:15Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.859800 | 2026-11-30T08:22:15Z |
| us-west-2 | us-west-2b | Windows | 0.284600 | 2026-11-30T08:22:15Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.532600 | 2026-11-30T08:22:15Z |
| us-west-2 | us-west-2c | Windows | 0.284600 | 2026-11-30T08:22:15Z |
