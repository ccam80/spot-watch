# Spot placement score log

Generated 2027-01-01 21:11 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 850 | 56% | 5.7 | 9 (01-01 21:11Z) |
| ap-northeast-1 | 850 | 17% | 2.8 | 2 (01-01 21:11Z) |
| ap-northeast-2 | 850 | 74% | 7.2 | 9 (01-01 21:11Z) |
| ap-south-1 | 850 | 5% | 1.7 | 1 (01-01 21:11Z) |
| ap-southeast-2 | 850 | 4% | 1.3 | 1 (01-01 21:11Z) |
| ap-southeast-3 | 850 | 32% | 3.6 | 8 (01-01 21:11Z) |
| us-east-1 | 850 | 18% | 3.2 | 9 (01-01 21:11Z) |
| us-east-2 | 850 | 42% | 4.5 | 9 (01-01 21:11Z) |
| us-west-2 | 850 | 26% | 3.5 | 9 (01-01 21:11Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222222222222222222222222
ap-northeast-2   999999999879999999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111111111111111411111111111111111111111421111111
ap-southeast-3   993111111113141125625646897446743112262446757888
us-east-1        912399999911119999111119112211199923333933999999
us-east-2        999999999999999999999999999999999999992999999999
us-west-2        349919999999999999999999992299999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 5 | 6 | 6 | 5 | 5 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 7 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 3 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 7 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 4 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 5 | 5 | 4 | 5 | 4 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 4 | 4 | 3 | 2 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 5 | 5 | 4 | 6 | 6 | 7 | 5 | 6 | 7 | 5 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 4 | 4 | 4 |
| us-west-2 | 4 | 3 | 4 | 5 | 4 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 3 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 623 | 75% | 7.3 | 9 (01-01 21:11Z) |
| ap-northeast-1 apne1-az1 | 212 | 10% | 1.9 | 1 (01-01 08:17Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 611 | 67% | 6.8 | 9 (01-01 21:11Z) |
| ap-northeast-2 apne2-az3 | 651 | 68% | 6.7 | 9 (01-01 20:13Z) |
| ap-northeast-2 apne2-az4 | 798 | 77% | 7.4 | 9 (01-01 21:11Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 201 | 13% | 2.6 | 1 (01-01 00:35Z) |
| ap-southeast-2 apse2-az1 | 196 | 15% | 2.2 | 1 (01-01 00:35Z) |
| ap-southeast-2 apse2-az2 | 116 | 0% | 1.0 | 1 (01-01 00:35Z) |
| ap-southeast-3 apse3-az1 | 134 | 0% | 1.0 | 1 (12-31 17:12Z) |
| ap-southeast-3 apse3-az3 | 519 | 48% | 4.8 | 6 (01-01 15:13Z) |
| us-east-1 use1-az1 | 162 | 1% | 1.1 | 9 (01-01 17:12Z) |
| us-east-1 use1-az2 | 206 | 8% | 1.7 | 9 (01-01 21:11Z) |
| us-east-1 use1-az4 | 304 | 24% | 3.2 | 9 (01-01 20:13Z) |
| us-east-1 use1-az5 | 281 | 37% | 4.0 | 9 (01-01 21:11Z) |
| us-east-1 use1-az6 | 244 | 25% | 3.1 | 9 (01-01 21:11Z) |
| us-east-2 use2-az1 | 402 | 55% | 5.5 | 1 (01-01 12:18Z) |
| us-east-2 use2-az2 | 484 | 65% | 6.3 | 9 (01-01 21:11Z) |
| us-east-2 use2-az3 | 520 | 62% | 6.2 | 9 (01-01 21:11Z) |
| us-west-2 usw2-az1 | 370 | 49% | 5.1 | 9 (01-01 21:11Z) |
| us-west-2 usw2-az2 | 256 | 36% | 4.0 | 8 (01-01 16:14Z) |
| us-west-2 usw2-az3 | 401 | 40% | 4.4 | 9 (01-01 21:11Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 850 | 82% | 7.9 | 9 (01-01 21:11Z) |
| ap-northeast-1 | 850 | 78% | 7.4 | 9 (01-01 21:11Z) |
| ap-northeast-2 | 850 | 100% | 9.0 | 9 (01-01 21:11Z) |
| ap-south-1 | 850 | 44% | 4.8 | 4 (01-01 21:11Z) |
| ap-southeast-2 | 850 | 43% | 4.8 | 9 (01-01 21:11Z) |
| ap-southeast-3 | 850 | 32% | 3.6 | 8 (01-01 21:11Z) |
| us-east-1 | 850 | 82% | 7.3 | 9 (01-01 21:11Z) |
| us-east-2 | 850 | 77% | 7.3 | 9 (01-01 21:11Z) |
| us-west-2 | 850 | 67% | 6.6 | 9 (01-01 21:11Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111119914
ap-southeast-2   999129999999969999999999999999999699999999994499
ap-southeast-3   993111111113141125625646897446743112262446757888
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        599979999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 9 | 8 | 8 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 6 | 7 | 6 | 5 | 5 | 5 | 4 | 3 | 3 | 2 | 3 | 3 | 2 | 4 | 3 | 4 | 4 | 4 | 6 | 6 | 6 | 6 | 6 | 7 |
| ap-southeast-2 | 4 | 4 | 4 | 4 | 3 | 3 | 4 | 3 | 4 | 4 | 6 | 6 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 4 |
| ap-southeast-3 | 4 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 5 | 5 | 4 | 5 | 4 |
| us-east-1 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 7 | 7 | 8 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 7 | 7 | 7 | 6 | 7 | 6 | 6 | 6 | 6 |
| us-west-2 | 6 | 6 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 8 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 559 | 90% | 8.4 | 9 (01-01 20:13Z) |
| ap-east-1 ape1-az2 | 486 | 92% | 8.5 | 9 (01-01 21:11Z) |
| ap-east-1 ape1-az3 | 543 | 92% | 8.5 | 9 (01-01 19:11Z) |
| ap-northeast-1 apne1-az1 | 343 | 97% | 8.8 | 9 (01-01 21:11Z) |
| ap-northeast-1 apne1-az2 | 362 | 93% | 8.5 | 9 (01-01 19:11Z) |
| ap-northeast-1 apne1-az4 | 429 | 99% | 8.9 | 9 (01-01 20:13Z) |
| ap-northeast-2 apne2-az1 | 567 | 100% | 9.0 | 9 (01-01 11:12Z) |
| ap-northeast-2 apne2-az2 | 170 | 91% | 8.4 | 9 (01-01 21:11Z) |
| ap-northeast-2 apne2-az3 | 591 | 100% | 9.0 | 9 (01-01 14:14Z) |
| ap-northeast-2 apne2-az4 | 515 | 91% | 8.4 | 9 (01-01 20:13Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 174 | 94% | 8.6 | 9 (01-01 21:11Z) |
| ap-southeast-2 apse2-az2 | 9 | 89% | 8.3 | 9 (01-01 02:18Z) |
| ap-southeast-2 apse2-az3 | 176 | 92% | 8.5 | 9 (01-01 17:12Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 100 | 55% | 6.1 | 9 (12-30 23:12Z) |
| us-east-1 use1-az1 | 76 | 78% | 7.4 | 9 (01-01 20:13Z) |
| us-east-1 use1-az2 | 229 | 99% | 8.9 | 9 (01-01 20:13Z) |
| us-east-1 use1-az4 | 251 | 92% | 8.5 | 9 (01-01 21:11Z) |
| us-east-1 use1-az5 | 215 | 99% | 8.9 | 9 (01-01 21:11Z) |
| us-east-1 use1-az6 | 261 | 95% | 8.7 | 9 (01-01 19:11Z) |
| us-east-2 use2-az1 | 350 | 99% | 8.9 | 9 (01-01 21:11Z) |
| us-east-2 use2-az2 | 344 | 99% | 8.9 | 9 (01-01 21:11Z) |
| us-east-2 use2-az3 | 394 | 97% | 8.8 | 9 (01-01 20:13Z) |
| us-west-2 usw2-az1 | 226 | 99% | 8.9 | 9 (01-01 21:11Z) |
| us-west-2 usw2-az2 | 212 | 95% | 8.6 | 9 (01-01 20:13Z) |
| us-west-2 usw2-az3 | 282 | 94% | 8.6 | 9 (01-01 21:11Z) |
| us-west-2 usw2-az4 | 7 | 100% | 9.0 | 9 (01-01 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.711900 | 2027-01-01T21:11:33Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.690500 | 2027-01-01T21:11:33Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.679100 | 2027-01-01T21:11:33Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.661600 | 2027-01-01T21:11:33Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.710000 | 2027-01-01T21:11:33Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.614100 | 2027-01-01T21:11:33Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.720500 | 2027-01-01T21:11:33Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.597500 | 2027-01-01T21:11:33Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.589800 | 2027-01-01T21:11:33Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.591700 | 2027-01-01T21:11:33Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.667900 | 2027-01-01T21:11:33Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2027-01-01T21:11:33Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.663200 | 2027-01-01T21:11:33Z |
| ap-south-1 | ap-south-1b | Windows | 0.333900 | 2027-01-01T21:11:33Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2027-01-01T21:11:33Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.508500 | 2027-01-01T21:11:33Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.591000 | 2027-01-01T21:11:33Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.357700 | 2027-01-01T21:11:33Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.495300 | 2027-01-01T21:11:33Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2027-01-01T21:11:33Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.740500 | 2027-01-01T21:11:33Z |
| us-east-1 | us-east-1b | Windows | 0.311500 | 2027-01-01T21:11:33Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.584000 | 2027-01-01T21:11:33Z |
| us-east-1 | us-east-1c | Windows | 0.286100 | 2027-01-01T21:11:33Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.527400 | 2027-01-01T21:11:33Z |
| us-east-1 | us-east-1d | Windows | 0.285000 | 2027-01-01T21:11:33Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.634000 | 2027-01-01T21:11:33Z |
| us-east-1 | us-east-1f | Windows | 0.285500 | 2027-01-01T21:11:33Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.570000 | 2027-01-01T21:11:33Z |
| us-east-2 | us-east-2a | Windows | 0.522700 | 2027-01-01T21:11:33Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.537400 | 2027-01-01T21:11:33Z |
| us-east-2 | us-east-2b | Windows | 0.531800 | 2027-01-01T21:11:33Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.489700 | 2027-01-01T21:11:33Z |
| us-east-2 | us-east-2c | Windows | 0.520300 | 2027-01-01T21:11:33Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.500100 | 2027-01-01T21:11:33Z |
| us-west-2 | us-west-2a | Windows | 0.303500 | 2027-01-01T21:11:33Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.572000 | 2027-01-01T21:11:33Z |
| us-west-2 | us-west-2b | Windows | 0.308600 | 2027-01-01T21:11:33Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.491900 | 2027-01-01T21:11:33Z |
| us-west-2 | us-west-2c | Windows | 0.312800 | 2027-01-01T21:11:33Z |
