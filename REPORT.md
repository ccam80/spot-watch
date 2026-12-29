# Spot placement score log

Generated 2026-12-29 03:23 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 760 | 50% | 5.3 | 9 (12-29 03:23Z) |
| ap-northeast-1 | 760 | 19% | 2.9 | 2 (12-29 03:23Z) |
| ap-northeast-2 | 760 | 71% | 7.1 | 9 (12-29 03:23Z) |
| ap-south-1 | 760 | 5% | 1.8 | 1 (12-29 03:23Z) |
| ap-southeast-2 | 760 | 5% | 1.3 | 1 (12-29 03:23Z) |
| ap-southeast-3 | 760 | 29% | 3.4 | 4 (12-29 03:23Z) |
| us-east-1 | 760 | 17% | 3.1 | 9 (12-29 03:23Z) |
| us-east-2 | 760 | 35% | 4.0 | 9 (12-29 03:23Z) |
| us-west-2 | 760 | 20% | 3.0 | 9 (12-29 03:23Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   112211221172111111111111111122222222222222222222
ap-northeast-2   399999999999999999999999994428989999999999999999
ap-south-1       222111111111111111111111111111111111111111111111
ap-southeast-2   111111111119118111631111111111111891111111211111
ap-southeast-3   131728695699969888989181173144859999998899999884
us-east-1        231992999119999999999999999992222999299399999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        992999999999999999999999999999999191384999999969
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 4 | 6 | 5 | 4 | 5 | 4 | 5 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 6 | 8 | 7 | 8 | 7 | 7 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 3 | 3 | 3 | 5 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 4 | 4 | 3 | 4 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 4 | 4 | 4 | 3 | 5 | 6 | 7 | 4 | 6 | 7 | 4 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 4 | 4 | 3 | 3 | 4 |
| us-west-2 | 3 | 3 | 4 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 217 | 4% | 1.4 | 1 (12-28 16:15Z) |
| ap-east-1 ape1-az2 | 533 | 71% | 7.0 | 9 (12-29 03:23Z) |
| ap-northeast-1 apne1-az1 | 197 | 11% | 2.0 | 1 (12-28 13:15Z) |
| ap-northeast-1 apne1-az4 | 333 | 35% | 4.1 | 1 (12-28 19:11Z) |
| ap-northeast-2 apne2-az1 | 560 | 66% | 6.7 | 1 (12-28 19:11Z) |
| ap-northeast-2 apne2-az3 | 627 | 68% | 6.8 | 1 (12-28 20:12Z) |
| ap-northeast-2 apne2-az4 | 711 | 75% | 7.3 | 9 (12-29 03:23Z) |
| ap-south-1 aps1-az1 | 238 | 9% | 1.8 | 1 (12-29 02:29Z) |
| ap-south-1 aps1-az3 | 195 | 14% | 2.6 | 1 (12-24 17:39Z) |
| ap-southeast-2 apse2-az1 | 184 | 15% | 2.2 | 2 (12-28 22:13Z) |
| ap-southeast-2 apse2-az2 | 107 | 0% | 1.0 | 1 (12-28 18:15Z) |
| ap-southeast-3 apse3-az1 | 132 | 0% | 1.0 | 1 (12-28 17:12Z) |
| ap-southeast-3 apse3-az3 | 454 | 44% | 4.6 | 4 (12-29 03:23Z) |
| us-east-1 use1-az1 | 149 | 1% | 1.1 | 1 (12-28 23:13Z) |
| us-east-1 use1-az2 | 192 | 5% | 1.5 | 1 (12-28 17:12Z) |
| us-east-1 use1-az4 | 279 | 20% | 2.9 | 9 (12-28 06:30Z) |
| us-east-1 use1-az5 | 252 | 31% | 3.6 | 9 (12-29 03:23Z) |
| us-east-1 use1-az6 | 215 | 23% | 2.9 | 9 (12-29 02:29Z) |
| us-east-2 use2-az1 | 357 | 51% | 5.2 | 9 (12-29 03:23Z) |
| us-east-2 use2-az2 | 396 | 57% | 5.7 | 9 (12-29 03:23Z) |
| us-east-2 use2-az3 | 432 | 54% | 5.6 | 9 (12-29 03:23Z) |
| us-west-2 usw2-az1 | 301 | 41% | 4.5 | 9 (12-29 03:23Z) |
| us-west-2 usw2-az2 | 205 | 28% | 3.3 | 9 (12-29 03:23Z) |
| us-west-2 usw2-az3 | 334 | 31% | 3.7 | 9 (12-29 03:23Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 760 | 80% | 7.8 | 9 (12-29 03:23Z) |
| ap-northeast-1 | 760 | 75% | 7.2 | 9 (12-29 03:23Z) |
| ap-northeast-2 | 760 | 100% | 9.0 | 9 (12-29 03:23Z) |
| ap-south-1 | 760 | 49% | 5.2 | 1 (12-29 03:23Z) |
| ap-southeast-2 | 760 | 38% | 4.4 | 9 (12-29 03:23Z) |
| ap-southeast-3 | 760 | 29% | 3.4 | 4 (12-29 03:23Z) |
| us-east-1 | 760 | 80% | 7.1 | 9 (12-29 03:23Z) |
| us-east-2 | 760 | 74% | 7.1 | 9 (12-29 03:23Z) |
| us-west-2 | 760 | 63% | 6.4 | 9 (12-29 03:23Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   239919999999999999999999993122999999999999999999
ap-northeast-2   999999999999999999999999999869999999999999999999
ap-south-1       222111111111111111111111111111111111111111111111
ap-southeast-2   199199542999919992639911119111999995111113211119
ap-southeast-3   131728695699969888989181173144859999998899999884
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 7 | 9 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 8 |
| ap-northeast-1 | 7 | 4 | 4 | 5 | 4 | 5 | 5 | 4 | 5 | 4 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 7 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 7 | 7 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 5 | 6 | 7 | 5 | 6 | 6 | 6 | 6 | 6 | 4 | 4 | 3 | 3 |
| ap-southeast-3 | 3 | 2 | 2 | 1 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 4 | 5 | 5 | 5 | 4 | 4 | 3 | 4 | 5 | 4 | 4 | 4 |
| us-east-1 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 6 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 6 | 6 | 6 | 6 | 7 | 6 | 5 | 6 | 6 |
| us-west-2 | 6 | 5 | 6 | 6 | 6 | 7 | 8 | 7 | 6 | 6 | 7 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 5 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 509 | 89% | 8.4 | 9 (12-29 02:29Z) |
| ap-east-1 ape1-az2 | 441 | 91% | 8.4 | 9 (12-29 03:23Z) |
| ap-east-1 ape1-az3 | 497 | 91% | 8.5 | 9 (12-29 03:23Z) |
| ap-northeast-1 apne1-az1 | 293 | 96% | 8.8 | 9 (12-28 23:13Z) |
| ap-northeast-1 apne1-az2 | 312 | 91% | 8.5 | 9 (12-29 03:23Z) |
| ap-northeast-1 apne1-az4 | 382 | 99% | 8.9 | 9 (12-28 23:13Z) |
| ap-northeast-2 apne2-az1 | 555 | 100% | 9.0 | 9 (12-28 20:12Z) |
| ap-northeast-2 apne2-az2 | 156 | 90% | 8.3 | 9 (12-28 19:11Z) |
| ap-northeast-2 apne2-az3 | 571 | 100% | 9.0 | 9 (12-28 22:13Z) |
| ap-northeast-2 apne2-az4 | 463 | 90% | 8.4 | 9 (12-29 03:23Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 150 | 93% | 8.6 | 9 (12-28 14:14Z) |
| ap-southeast-2 apse2-az2 | 6 | 83% | 8.0 | 9 (12-28 12:19Z) |
| ap-southeast-2 apse2-az3 | 136 | 90% | 8.4 | 9 (12-28 14:14Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 95 | 53% | 5.9 | 9 (12-29 00:36Z) |
| us-east-1 use1-az1 | 58 | 71% | 6.9 | 9 (12-29 01:19Z) |
| us-east-1 use1-az2 | 193 | 99% | 8.9 | 9 (12-29 01:19Z) |
| us-east-1 use1-az4 | 212 | 91% | 8.4 | 9 (12-29 03:23Z) |
| us-east-1 use1-az5 | 181 | 99% | 8.9 | 9 (12-29 02:29Z) |
| us-east-1 use1-az6 | 222 | 95% | 8.6 | 9 (12-29 03:23Z) |
| us-east-2 use2-az1 | 301 | 98% | 8.9 | 9 (12-29 03:23Z) |
| us-east-2 use2-az2 | 302 | 99% | 8.9 | 9 (12-29 02:29Z) |
| us-east-2 use2-az3 | 335 | 97% | 8.8 | 9 (12-29 03:23Z) |
| us-west-2 usw2-az1 | 187 | 98% | 8.9 | 9 (12-29 03:23Z) |
| us-west-2 usw2-az2 | 171 | 94% | 8.5 | 9 (12-29 02:29Z) |
| us-west-2 usw2-az3 | 238 | 92% | 8.5 | 9 (12-29 03:23Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.702800 | 2026-12-29T03:23:51Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.730000 | 2026-12-29T03:23:51Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.698600 | 2026-12-29T03:23:51Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.696700 | 2026-12-29T03:23:51Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.661300 | 2026-12-29T03:23:51Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.644700 | 2026-12-29T03:23:51Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.657100 | 2026-12-29T03:23:51Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.627600 | 2026-12-29T03:23:51Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.596900 | 2026-12-29T03:23:51Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.630100 | 2026-12-29T03:23:51Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.601100 | 2026-12-29T03:23:51Z |
| ap-south-1 | ap-south-1a | Windows | 0.309500 | 2026-12-29T03:23:51Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.667400 | 2026-12-29T03:23:51Z |
| ap-south-1 | ap-south-1b | Windows | 0.342300 | 2026-12-29T03:23:51Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.617800 | 2026-12-29T03:23:51Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.482400 | 2026-12-29T03:23:51Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2026-12-29T03:23:51Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.372100 | 2026-12-29T03:23:51Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.536600 | 2026-12-29T03:23:51Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2026-12-29T03:23:51Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.799200 | 2026-12-29T03:23:51Z |
| us-east-1 | us-east-1b | Windows | 0.321600 | 2026-12-29T03:23:51Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.625300 | 2026-12-29T03:23:51Z |
| us-east-1 | us-east-1c | Windows | 0.292200 | 2026-12-29T03:23:51Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.577400 | 2026-12-29T03:23:51Z |
| us-east-1 | us-east-1d | Windows | 0.285900 | 2026-12-29T03:23:51Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.685200 | 2026-12-29T03:23:51Z |
| us-east-1 | us-east-1f | Windows | 0.289900 | 2026-12-29T03:23:51Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.607100 | 2026-12-29T03:23:51Z |
| us-east-2 | us-east-2a | Windows | 0.553300 | 2026-12-29T03:23:51Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.584600 | 2026-12-29T03:23:51Z |
| us-east-2 | us-east-2b | Windows | 0.557400 | 2026-12-29T03:23:51Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.504100 | 2026-12-29T03:23:51Z |
| us-east-2 | us-east-2c | Windows | 0.544300 | 2026-12-29T03:23:51Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.497300 | 2026-12-29T03:23:51Z |
| us-west-2 | us-west-2a | Windows | 0.296100 | 2026-12-29T03:23:51Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.617700 | 2026-12-29T03:23:51Z |
| us-west-2 | us-west-2b | Windows | 0.296000 | 2026-12-29T03:23:51Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.486200 | 2026-12-29T03:23:51Z |
| us-west-2 | us-west-2c | Windows | 0.302700 | 2026-12-29T03:23:51Z |
