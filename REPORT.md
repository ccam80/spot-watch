# Spot placement score log

Generated 2026-12-27 20:13 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 729 | 48% | 5.1 | 9 (12-27 20:13Z) |
| ap-northeast-1 | 729 | 20% | 3.0 | 1 (12-27 20:13Z) |
| ap-northeast-2 | 729 | 71% | 7.0 | 9 (12-27 20:13Z) |
| ap-south-1 | 729 | 5% | 1.8 | 1 (12-27 20:13Z) |
| ap-southeast-2 | 729 | 5% | 1.3 | 1 (12-27 20:13Z) |
| ap-southeast-3 | 729 | 27% | 3.2 | 8 (12-27 20:13Z) |
| us-east-1 | 729 | 14% | 2.9 | 9 (12-27 20:13Z) |
| us-east-2 | 729 | 32% | 3.8 | 9 (12-27 20:13Z) |
| us-west-2 | 729 | 17% | 2.8 | 9 (12-27 20:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        111111111111111111111111111191999999999999999999
ap-northeast-1   221212211122122222132222112212211221122117211111
ap-northeast-2   999998119999999999999999939989939999999999999999
ap-south-1       111222222212222222222222222111122211111111111111
ap-southeast-2   111111111112111112111111111111111111111111911811
ap-southeast-3   111111111111111111111111111115713172869569996988
us-east-1        112322223233911111239913922212123199299911999999
us-east-2        226422292239953299999921932294199999999999999999
us-west-2        243323232345623899999925991197499299999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 5 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 6 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 3 | 3 | 2 | 2 | 2 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 4 | 3 | 3 | 5 | 6 | 7 | 4 | 5 | 7 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 4 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 215 | 4% | 1.4 | 1 (12-24 17:39Z) |
| ap-east-1 ape1-az2 | 502 | 70% | 6.8 | 9 (12-27 20:13Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 331 | 35% | 4.1 | 6 (12-26 16:15Z) |
| ap-northeast-2 apne2-az1 | 556 | 66% | 6.7 | 4 (12-26 16:15Z) |
| ap-northeast-2 apne2-az3 | 622 | 68% | 6.8 | 2 (12-26 16:15Z) |
| ap-northeast-2 apne2-az4 | 681 | 74% | 7.3 | 9 (12-27 20:13Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 181 | 14% | 2.1 | 9 (12-26 20:47Z) |
| ap-southeast-2 apse2-az2 | 106 | 0% | 1.0 | 1 (12-26 09:44Z) |
| ap-southeast-3 apse3-az1 | 127 | 0% | 1.0 | 1 (12-25 02:59Z) |
| ap-southeast-3 apse3-az3 | 432 | 42% | 4.5 | 9 (12-27 14:27Z) |
| us-east-1 use1-az1 | 148 | 1% | 1.1 | 9 (12-27 07:03Z) |
| us-east-1 use1-az2 | 191 | 5% | 1.5 | 9 (12-27 07:03Z) |
| us-east-1 use1-az4 | 269 | 17% | 2.7 | 9 (12-27 20:13Z) |
| us-east-1 use1-az5 | 230 | 26% | 3.1 | 9 (12-27 20:13Z) |
| us-east-1 use1-az6 | 199 | 18% | 2.5 | 9 (12-27 07:03Z) |
| us-east-2 use2-az1 | 327 | 46% | 4.8 | 9 (12-27 20:13Z) |
| us-east-2 use2-az2 | 365 | 53% | 5.4 | 9 (12-27 20:13Z) |
| us-east-2 use2-az3 | 401 | 51% | 5.3 | 9 (12-27 20:13Z) |
| us-west-2 usw2-az1 | 278 | 36% | 4.1 | 9 (12-27 20:13Z) |
| us-west-2 usw2-az2 | 189 | 22% | 2.9 | 9 (12-27 20:13Z) |
| us-west-2 usw2-az3 | 312 | 27% | 3.4 | 9 (12-27 20:13Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 729 | 79% | 7.7 | 9 (12-27 20:13Z) |
| ap-northeast-1 | 729 | 75% | 7.2 | 9 (12-27 20:13Z) |
| ap-northeast-2 | 729 | 100% | 9.0 | 9 (12-27 20:13Z) |
| ap-south-1 | 729 | 51% | 5.4 | 1 (12-27 20:13Z) |
| ap-southeast-2 | 729 | 38% | 4.4 | 9 (12-27 20:13Z) |
| ap-southeast-3 | 729 | 27% | 3.2 | 8 (12-27 20:13Z) |
| us-east-1 | 729 | 79% | 7.0 | 9 (12-27 20:13Z) |
| us-east-2 | 729 | 73% | 7.0 | 9 (12-27 20:13Z) |
| us-west-2 | 729 | 61% | 6.2 | 9 (12-27 20:13Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   991999329999999999999499399329923991999999999999
ap-northeast-2   999999919999999999999999989999999999999999999999
ap-south-1       111222222222222222929229222111122211111111111111
ap-southeast-2   111111119196999999991181199119119919954299991999
ap-southeast-3   111111111111111111111111111115713172869569996988
us-east-1        898999997699999999999999999898999999999999999999
us-east-2        859978997899999999999998998899799999999999999999
us-west-2        979956778689999999999978994999899999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 4 | 5 | 7 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 5 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 7 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 6 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 489 | 89% | 8.3 | 9 (12-27 20:13Z) |
| ap-east-1 ape1-az2 | 431 | 90% | 8.4 | 9 (12-27 07:03Z) |
| ap-east-1 ape1-az3 | 473 | 91% | 8.4 | 9 (12-27 20:13Z) |
| ap-northeast-1 apne1-az1 | 288 | 96% | 8.8 | 9 (12-27 20:13Z) |
| ap-northeast-1 apne1-az2 | 297 | 91% | 8.4 | 9 (12-27 19:38Z) |
| ap-northeast-1 apne1-az4 | 371 | 99% | 8.9 | 9 (12-27 20:13Z) |
| ap-northeast-2 apne2-az1 | 550 | 100% | 9.0 | 9 (12-27 20:13Z) |
| ap-northeast-2 apne2-az2 | 153 | 90% | 8.3 | 9 (12-27 20:13Z) |
| ap-northeast-2 apne2-az3 | 565 | 100% | 9.0 | 9 (12-27 19:38Z) |
| ap-northeast-2 apne2-az4 | 449 | 90% | 8.4 | 9 (12-27 20:13Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 146 | 93% | 8.6 | 9 (12-26 16:15Z) |
| ap-southeast-2 apse2-az2 | 5 | 80% | 7.8 | 9 (12-24 10:07Z) |
| ap-southeast-2 apse2-az3 | 131 | 89% | 8.3 | 9 (12-27 14:27Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 86 | 48% | 5.6 | 9 (12-27 14:27Z) |
| us-east-1 use1-az1 | 47 | 64% | 6.4 | 9 (12-27 07:03Z) |
| us-east-1 use1-az2 | 179 | 99% | 8.9 | 9 (12-27 19:38Z) |
| us-east-1 use1-az4 | 205 | 91% | 8.4 | 9 (12-27 07:03Z) |
| us-east-1 use1-az5 | 161 | 99% | 8.9 | 9 (12-27 19:38Z) |
| us-east-1 use1-az6 | 203 | 94% | 8.6 | 9 (12-27 19:38Z) |
| us-east-2 use2-az1 | 281 | 98% | 8.8 | 9 (12-27 20:13Z) |
| us-east-2 use2-az2 | 284 | 99% | 8.9 | 9 (12-27 07:03Z) |
| us-east-2 use2-az3 | 315 | 97% | 8.8 | 9 (12-27 20:13Z) |
| us-west-2 usw2-az1 | 176 | 98% | 8.9 | 9 (12-27 07:03Z) |
| us-west-2 usw2-az2 | 152 | 93% | 8.5 | 9 (12-27 20:13Z) |
| us-west-2 usw2-az3 | 222 | 92% | 8.4 | 9 (12-27 19:38Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.689300 | 2026-12-27T20:13:15Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.743100 | 2026-12-27T20:13:15Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.703800 | 2026-12-27T20:13:15Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.708300 | 2026-12-27T20:13:15Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.641700 | 2026-12-27T20:13:15Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.659500 | 2026-12-27T20:13:15Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.646000 | 2026-12-27T20:13:15Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.641200 | 2026-12-27T20:13:15Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.593300 | 2026-12-27T20:13:15Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.640800 | 2026-12-27T20:13:15Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.594500 | 2026-12-27T20:13:15Z |
| ap-south-1 | ap-south-1a | Windows | 0.314000 | 2026-12-27T20:13:15Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.686400 | 2026-12-27T20:13:15Z |
| ap-south-1 | ap-south-1b | Windows | 0.348000 | 2026-12-27T20:13:15Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.626900 | 2026-12-27T20:13:15Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.477400 | 2026-12-27T20:13:15Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.593300 | 2026-12-27T20:13:15Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.378600 | 2026-12-27T20:13:15Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.557900 | 2026-12-27T20:13:15Z |
| us-east-1 | us-east-1a | Windows | 0.286500 | 2026-12-27T20:13:15Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.828900 | 2026-12-27T20:13:15Z |
| us-east-1 | us-east-1b | Windows | 0.325000 | 2026-12-27T20:13:15Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.643500 | 2026-12-27T20:13:15Z |
| us-east-1 | us-east-1c | Windows | 0.296700 | 2026-12-27T20:13:15Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.593300 | 2026-12-27T20:13:15Z |
| us-east-1 | us-east-1d | Windows | 0.287100 | 2026-12-27T20:13:15Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.708600 | 2026-12-27T20:13:15Z |
| us-east-1 | us-east-1f | Windows | 0.292300 | 2026-12-27T20:13:15Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.613200 | 2026-12-27T20:13:15Z |
| us-east-2 | us-east-2a | Windows | 0.559800 | 2026-12-27T20:13:15Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.599400 | 2026-12-27T20:13:15Z |
| us-east-2 | us-east-2b | Windows | 0.563000 | 2026-12-27T20:13:15Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.516900 | 2026-12-27T20:13:15Z |
| us-east-2 | us-east-2c | Windows | 0.552000 | 2026-12-27T20:13:15Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.492600 | 2026-12-27T20:13:15Z |
| us-west-2 | us-west-2a | Windows | 0.296200 | 2026-12-27T20:13:15Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.634300 | 2026-12-27T20:13:15Z |
| us-west-2 | us-west-2b | Windows | 0.296000 | 2026-12-27T20:13:15Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.483900 | 2026-12-27T20:13:15Z |
| us-west-2 | us-west-2c | Windows | 0.298000 | 2026-12-27T20:13:15Z |
