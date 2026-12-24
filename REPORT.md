# Spot placement score log

Generated 2026-12-24 10:07 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 714 | 47% | 5.0 | 9 (12-24 10:07Z) |
| ap-northeast-1 | 714 | 20% | 3.0 | 1 (12-24 10:07Z) |
| ap-northeast-2 | 714 | 70% | 7.0 | 9 (12-24 10:07Z) |
| ap-south-1 | 714 | 5% | 1.8 | 2 (12-24 10:07Z) |
| ap-southeast-2 | 714 | 4% | 1.3 | 1 (12-24 10:07Z) |
| ap-southeast-3 | 714 | 26% | 3.2 | 3 (12-24 10:07Z) |
| us-east-1 | 714 | 13% | 2.8 | 3 (12-24 10:07Z) |
| us-east-2 | 714 | 31% | 3.7 | 9 (12-24 10:07Z) |
| us-west-2 | 714 | 16% | 2.6 | 9 (12-24 10:07Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        991911131999911111111111111111111111111111191999
ap-northeast-1   212211112211221221212211122122222132222112212211
ap-northeast-2   991911999999961999998119999999999999999939989939
ap-south-1       121311111111111111222222212222222222222222111122
ap-southeast-2   111111111111111111111111112111112111111111111111
ap-southeast-3   511511111111111111111111111111111111111111115713
us-east-1        332231111231111112322223233911111239913922212123
us-east-2        911212222199622226422292239953299999921932294199
us-west-2        233333123299234243323232345623899999925991197499
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 5 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 6 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 6 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 6 | 8 | 6 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 2 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 2 | 3 | 3 | 3 |
| us-east-2 | 3 | 4 | 3 | 3 | 3 | 5 | 6 | 6 | 4 | 5 | 6 | 4 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 4 |
| us-west-2 | 3 | 2 | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 2 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 2 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 214 | 4% | 1.4 | 1 (12-24 02:27Z) |
| ap-east-1 ape1-az2 | 487 | 69% | 6.8 | 9 (12-24 10:07Z) |
| ap-northeast-1 apne1-az1 | 196 | 11% | 2.0 | 2 (12-20 19:57Z) |
| ap-northeast-1 apne1-az4 | 329 | 35% | 4.1 | 1 (12-24 02:27Z) |
| ap-northeast-2 apne2-az1 | 553 | 66% | 6.7 | 7 (12-23 21:15Z) |
| ap-northeast-2 apne2-az3 | 621 | 68% | 6.8 | 8 (12-23 15:42Z) |
| ap-northeast-2 apne2-az4 | 667 | 73% | 7.3 | 9 (12-24 10:07Z) |
| ap-south-1 aps1-az1 | 237 | 9% | 1.8 | 1 (12-22 11:23Z) |
| ap-south-1 aps1-az3 | 194 | 14% | 2.6 | 1 (12-23 00:23Z) |
| ap-southeast-2 apse2-az1 | 180 | 14% | 2.1 | 2 (12-20 10:44Z) |
| ap-southeast-2 apse2-az2 | 105 | 0% | 1.0 | 1 (12-23 15:42Z) |
| ap-southeast-3 apse3-az1 | 126 | 0% | 1.0 | 1 (12-24 02:27Z) |
| ap-southeast-3 apse3-az3 | 423 | 41% | 4.4 | 3 (12-24 10:07Z) |
| us-east-1 use1-az1 | 147 | 0% | 1.0 | 1 (12-23 07:07Z) |
| us-east-1 use1-az2 | 186 | 3% | 1.3 | 1 (12-24 10:07Z) |
| us-east-1 use1-az4 | 263 | 16% | 2.6 | 9 (12-21 05:20Z) |
| us-east-1 use1-az5 | 219 | 22% | 2.9 | 1 (12-23 15:42Z) |
| us-east-1 use1-az6 | 197 | 17% | 2.5 | 1 (12-22 19:12Z) |
| us-east-2 use2-az1 | 314 | 44% | 4.7 | 8 (12-24 10:07Z) |
| us-east-2 use2-az2 | 352 | 52% | 5.3 | 9 (12-24 10:07Z) |
| us-east-2 use2-az3 | 386 | 49% | 5.2 | 9 (12-24 10:07Z) |
| us-west-2 usw2-az1 | 265 | 33% | 3.9 | 9 (12-24 10:07Z) |
| us-west-2 usw2-az2 | 179 | 17% | 2.5 | 9 (12-24 10:07Z) |
| us-west-2 usw2-az3 | 300 | 24% | 3.1 | 9 (12-24 10:07Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 714 | 79% | 7.7 | 9 (12-24 10:07Z) |
| ap-northeast-1 | 714 | 74% | 7.2 | 3 (12-24 10:07Z) |
| ap-northeast-2 | 714 | 100% | 9.0 | 9 (12-24 10:07Z) |
| ap-south-1 | 714 | 53% | 5.5 | 2 (12-24 10:07Z) |
| ap-southeast-2 | 714 | 37% | 4.3 | 9 (12-24 10:07Z) |
| ap-southeast-3 | 714 | 26% | 3.2 | 3 (12-24 10:07Z) |
| us-east-1 | 714 | 79% | 7.0 | 9 (12-24 10:07Z) |
| us-east-2 | 714 | 73% | 6.9 | 9 (12-24 10:07Z) |
| us-west-2 | 714 | 61% | 6.2 | 9 (12-24 10:07Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   919993939999991991999329999999999999499399329923
ap-northeast-2   999999999999996999999919999999999999999989999999
ap-south-1       121411111119111111222222222222222929229222111122
ap-southeast-2   919191919921911111111119196999999991181199119119
ap-southeast-3   511511111111111111111111111111111111111111115713
us-east-1        996496487999965898999997699999999999999999898999
us-east-2        999999599999999859978997899999999999998998899799
us-west-2        849976999999999979956778689999999999978994999899
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 8 | 7 | 6 | 5 | 6 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 5 | 5 | 7 | 7 | 7 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | 5 | 5 | 5 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 7 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 7 | 6 | 6 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 6 | 6 | 6 | 7 | 5 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 5 | 6 | 6 | 7 | 8 | 7 | 6 | 5 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 5 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 482 | 89% | 8.3 | 9 (12-24 02:27Z) |
| ap-east-1 ape1-az2 | 426 | 90% | 8.4 | 9 (12-24 10:07Z) |
| ap-east-1 ape1-az3 | 462 | 90% | 8.4 | 9 (12-24 10:07Z) |
| ap-northeast-1 apne1-az1 | 285 | 96% | 8.8 | 9 (12-23 21:15Z) |
| ap-northeast-1 apne1-az2 | 289 | 91% | 8.4 | 9 (12-23 21:15Z) |
| ap-northeast-1 apne1-az4 | 364 | 99% | 8.9 | 9 (12-23 21:15Z) |
| ap-northeast-2 apne2-az1 | 542 | 100% | 9.0 | 9 (12-23 21:15Z) |
| ap-northeast-2 apne2-az2 | 150 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-northeast-2 apne2-az3 | 560 | 100% | 9.0 | 9 (12-23 21:15Z) |
| ap-northeast-2 apne2-az4 | 444 | 89% | 8.4 | 9 (12-24 10:07Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 144 | 93% | 8.6 | 9 (12-23 15:42Z) |
| ap-southeast-2 apse2-az2 | 5 | 80% | 7.8 | 9 (12-24 10:07Z) |
| ap-southeast-2 apse2-az3 | 128 | 89% | 8.3 | 9 (12-24 10:07Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 82 | 45% | 5.5 | 5 (12-09 00:01Z) |
| us-east-1 use1-az1 | 42 | 60% | 6.1 | 2 (12-16 05:52Z) |
| us-east-1 use1-az2 | 171 | 99% | 8.9 | 9 (12-24 10:07Z) |
| us-east-1 use1-az4 | 201 | 91% | 8.4 | 9 (12-24 02:27Z) |
| us-east-1 use1-az5 | 152 | 99% | 8.9 | 9 (12-23 21:15Z) |
| us-east-1 use1-az6 | 195 | 94% | 8.6 | 9 (12-24 10:07Z) |
| us-east-2 use2-az1 | 270 | 98% | 8.8 | 9 (12-24 10:07Z) |
| us-east-2 use2-az2 | 279 | 99% | 8.9 | 9 (12-24 02:27Z) |
| us-east-2 use2-az3 | 308 | 97% | 8.8 | 9 (12-24 10:07Z) |
| us-west-2 usw2-az1 | 173 | 98% | 8.9 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az2 | 141 | 92% | 8.4 | 9 (12-24 10:07Z) |
| us-west-2 usw2-az3 | 214 | 92% | 8.4 | 9 (12-23 07:07Z) |
| us-west-2 usw2-az4 | 2 | 100% | 9.0 | 9 (12-24 02:27Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.694300 | 2026-12-24T10:07:29Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.767400 | 2026-12-24T10:07:29Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.723800 | 2026-12-24T10:07:29Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.763700 | 2026-12-24T10:07:29Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.610100 | 2026-12-24T10:07:29Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.685700 | 2026-12-24T10:07:29Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.627500 | 2026-12-24T10:07:29Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.675500 | 2026-12-24T10:07:29Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596400 | 2026-12-24T10:07:29Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.669800 | 2026-12-24T10:07:29Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.585800 | 2026-12-24T10:07:29Z |
| ap-south-1 | ap-south-1a | Windows | 0.322400 | 2026-12-24T10:07:29Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.733900 | 2026-12-24T10:07:29Z |
| ap-south-1 | ap-south-1b | Windows | 0.362000 | 2026-12-24T10:07:29Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.632100 | 2026-12-24T10:07:29Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.459400 | 2026-12-24T10:07:29Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.604000 | 2026-12-24T10:07:29Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.392100 | 2026-12-24T10:07:29Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.599300 | 2026-12-24T10:07:29Z |
| us-east-1 | us-east-1a | Windows | 0.293400 | 2026-12-24T10:07:29Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.877200 | 2026-12-24T10:07:29Z |
| us-east-1 | us-east-1b | Windows | 0.339800 | 2026-12-24T10:07:29Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.702100 | 2026-12-24T10:07:29Z |
| us-east-1 | us-east-1c | Windows | 0.304000 | 2026-12-24T10:07:29Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.635500 | 2026-12-24T10:07:29Z |
| us-east-1 | us-east-1d | Windows | 0.285900 | 2026-12-24T10:07:29Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.776000 | 2026-12-24T10:07:29Z |
| us-east-1 | us-east-1f | Windows | 0.295700 | 2026-12-24T10:07:29Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.660900 | 2026-12-24T10:07:29Z |
| us-east-2 | us-east-2a | Windows | 0.585900 | 2026-12-24T10:07:29Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.630200 | 2026-12-24T10:07:29Z |
| us-east-2 | us-east-2b | Windows | 0.594400 | 2026-12-24T10:07:29Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.550100 | 2026-12-24T10:07:29Z |
| us-east-2 | us-east-2c | Windows | 0.588100 | 2026-12-24T10:07:29Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.501800 | 2026-12-24T10:07:29Z |
| us-west-2 | us-west-2a | Windows | 0.288900 | 2026-12-24T10:07:29Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.657800 | 2026-12-24T10:07:29Z |
| us-west-2 | us-west-2b | Windows | 0.305500 | 2026-12-24T10:07:29Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.501400 | 2026-12-24T10:07:29Z |
| us-west-2 | us-west-2c | Windows | 0.290600 | 2026-12-24T10:07:29Z |
