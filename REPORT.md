# Spot placement score log

Generated 2027-01-01 02:18 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 831 | 55% | 5.6 | 9 (01-01 02:18Z) |
| ap-northeast-1 | 831 | 17% | 2.8 | 2 (01-01 02:18Z) |
| ap-northeast-2 | 831 | 73% | 7.2 | 9 (01-01 02:18Z) |
| ap-south-1 | 831 | 5% | 1.7 | 1 (01-01 02:18Z) |
| ap-southeast-2 | 831 | 5% | 1.3 | 1 (01-01 02:18Z) |
| ap-southeast-3 | 831 | 32% | 3.5 | 4 (01-01 02:18Z) |
| us-east-1 | 831 | 18% | 3.1 | 1 (01-01 02:18Z) |
| us-east-2 | 831 | 41% | 4.5 | 9 (01-01 02:18Z) |
| us-west-2 | 831 | 25% | 3.3 | 9 (01-01 02:18Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222211122222222222222222222222222222222222
ap-northeast-2   987212569879999999999999999987999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111111111111111111111111111111111141111111111111
ap-southeast-3   448411578775667357799311111111314112562564689744
us-east-1        119911122211111115991239999991111999911111911221
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999222244334991999999999999999999999229
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 5 | 6 | 6 | 5 | 5 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 6 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 3 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 6 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 4 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 3 | 3 | 3 | 5 | 3 | 4 | 4 | 3 | 3 | 2 | 3 | 3 | 4 | 3 | 4 | 3 | 2 | 2 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 5 | 4 | 4 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 5 | 4 | 3 | 4 | 4 | 4 | 4 | 5 | 4 | 4 | 4 | 4 |
| us-west-2 | 4 | 3 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 | 3 | 3 | 2 | 3 | 2 | 3 | 3 | 3 | 3 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 604 | 75% | 7.2 | 9 (01-01 02:18Z) |
| ap-northeast-1 apne1-az1 | 211 | 10% | 2.0 | 1 (01-01 02:18Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 592 | 66% | 6.7 | 9 (01-01 02:18Z) |
| ap-northeast-2 apne2-az3 | 641 | 68% | 6.8 | 1 (01-01 02:18Z) |
| ap-northeast-2 apne2-az4 | 779 | 76% | 7.4 | 9 (01-01 02:18Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 201 | 13% | 2.6 | 1 (01-01 00:35Z) |
| ap-southeast-2 apse2-az1 | 196 | 15% | 2.2 | 1 (01-01 00:35Z) |
| ap-southeast-2 apse2-az2 | 116 | 0% | 1.0 | 1 (01-01 00:35Z) |
| ap-southeast-3 apse3-az1 | 134 | 0% | 1.0 | 1 (12-31 17:12Z) |
| ap-southeast-3 apse3-az3 | 510 | 48% | 4.8 | 4 (01-01 02:18Z) |
| us-east-1 use1-az1 | 160 | 1% | 1.1 | 1 (01-01 02:18Z) |
| us-east-1 use1-az2 | 201 | 5% | 1.5 | 9 (12-31 14:14Z) |
| us-east-1 use1-az4 | 297 | 23% | 3.1 | 1 (01-01 01:15Z) |
| us-east-1 use1-az5 | 273 | 35% | 3.9 | 9 (12-31 21:12Z) |
| us-east-1 use1-az6 | 240 | 25% | 3.1 | 1 (12-31 22:12Z) |
| us-east-2 use2-az1 | 400 | 56% | 5.5 | 1 (01-01 01:15Z) |
| us-east-2 use2-az2 | 467 | 64% | 6.2 | 9 (01-01 02:18Z) |
| us-east-2 use2-az3 | 502 | 61% | 6.1 | 9 (01-01 02:18Z) |
| us-west-2 usw2-az1 | 352 | 47% | 4.9 | 9 (01-01 02:18Z) |
| us-west-2 usw2-az2 | 243 | 34% | 3.8 | 2 (01-01 00:35Z) |
| us-west-2 usw2-az3 | 382 | 37% | 4.2 | 9 (12-31 23:12Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 831 | 82% | 7.9 | 9 (01-01 02:18Z) |
| ap-northeast-1 | 831 | 77% | 7.4 | 9 (01-01 02:18Z) |
| ap-northeast-2 | 831 | 100% | 9.0 | 9 (01-01 02:18Z) |
| ap-south-1 | 831 | 45% | 4.9 | 1 (01-01 02:18Z) |
| ap-southeast-2 | 831 | 42% | 4.7 | 9 (01-01 02:18Z) |
| ap-southeast-3 | 831 | 32% | 3.5 | 4 (01-01 02:18Z) |
| us-east-1 | 831 | 82% | 7.3 | 9 (01-01 02:18Z) |
| us-east-2 | 831 | 76% | 7.2 | 9 (01-01 02:18Z) |
| us-west-2 | 831 | 66% | 6.6 | 9 (01-01 02:18Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999969999999999999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   999999999999999998999912999999996999999999999999
ap-southeast-3   447411578775667357799311111111314112562564689744
us-east-1        999999999999999979999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        999999999999999997559997999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 9 | 8 | 8 | 7 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 6 | 7 | 6 | 5 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 2 | 4 | 4 | 4 | 4 | 4 | 6 | 6 | 6 | 6 | 6 | 7 |
| ap-southeast-2 | 4 | 4 | 4 | 4 | 3 | 3 | 4 | 3 | 3 | 4 | 5 | 5 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 4 |
| ap-southeast-3 | 4 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 3 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 4 | 5 | 4 | 5 | 4 |
| us-east-1 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 7 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 7 | 6 | 6 | 6 | 6 |
| us-west-2 | 6 | 6 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 8 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 548 | 90% | 8.4 | 9 (01-01 02:18Z) |
| ap-east-1 ape1-az2 | 478 | 91% | 8.5 | 9 (01-01 00:35Z) |
| ap-east-1 ape1-az3 | 534 | 92% | 8.5 | 9 (12-31 21:12Z) |
| ap-northeast-1 apne1-az1 | 334 | 97% | 8.8 | 9 (01-01 01:15Z) |
| ap-northeast-1 apne1-az2 | 353 | 92% | 8.5 | 9 (12-31 23:12Z) |
| ap-northeast-1 apne1-az4 | 417 | 99% | 8.9 | 9 (01-01 02:18Z) |
| ap-northeast-2 apne2-az1 | 564 | 100% | 9.0 | 9 (12-31 17:12Z) |
| ap-northeast-2 apne2-az2 | 163 | 90% | 8.4 | 9 (12-31 22:12Z) |
| ap-northeast-2 apne2-az3 | 586 | 100% | 9.0 | 9 (01-01 01:15Z) |
| ap-northeast-2 apne2-az4 | 501 | 91% | 8.4 | 9 (01-01 02:18Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 227 | 91% | 8.4 | 9 (11-30 19:13Z) |
| ap-southeast-2 apse2-az1 | 172 | 94% | 8.6 | 9 (01-01 00:35Z) |
| ap-southeast-2 apse2-az2 | 9 | 89% | 8.3 | 9 (01-01 02:18Z) |
| ap-southeast-2 apse2-az3 | 168 | 92% | 8.5 | 9 (01-01 02:18Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 100 | 55% | 6.1 | 9 (12-30 23:12Z) |
| us-east-1 use1-az1 | 69 | 75% | 7.2 | 9 (01-01 01:15Z) |
| us-east-1 use1-az2 | 221 | 99% | 8.9 | 9 (01-01 02:18Z) |
| us-east-1 use1-az4 | 245 | 92% | 8.5 | 9 (01-01 00:35Z) |
| us-east-1 use1-az5 | 210 | 99% | 8.9 | 9 (01-01 00:35Z) |
| us-east-1 use1-az6 | 251 | 95% | 8.7 | 9 (01-01 01:15Z) |
| us-east-2 use2-az1 | 338 | 99% | 8.9 | 9 (01-01 00:35Z) |
| us-east-2 use2-az2 | 338 | 99% | 8.9 | 9 (01-01 02:18Z) |
| us-east-2 use2-az3 | 383 | 97% | 8.8 | 9 (01-01 02:18Z) |
| us-west-2 usw2-az1 | 217 | 99% | 8.9 | 9 (12-31 23:12Z) |
| us-west-2 usw2-az2 | 201 | 95% | 8.6 | 9 (01-01 02:18Z) |
| us-west-2 usw2-az3 | 276 | 93% | 8.5 | 9 (01-01 02:18Z) |
| us-west-2 usw2-az4 | 5 | 100% | 9.0 | 9 (12-28 09:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.713400 | 2027-01-01T02:18:48Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.699100 | 2027-01-01T02:18:48Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.680100 | 2027-01-01T02:18:48Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.667600 | 2027-01-01T02:18:48Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.698200 | 2027-01-01T02:18:48Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.619300 | 2027-01-01T02:18:48Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.706700 | 2027-01-01T02:18:48Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.601400 | 2027-01-01T02:18:48Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.592300 | 2027-01-01T02:18:48Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.600100 | 2027-01-01T02:18:48Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.652000 | 2027-01-01T02:18:48Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2027-01-01T02:18:48Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.658200 | 2027-01-01T02:18:48Z |
| ap-south-1 | ap-south-1b | Windows | 0.335800 | 2027-01-01T02:18:48Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2027-01-01T02:18:48Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.505300 | 2027-01-01T02:18:48Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.590000 | 2027-01-01T02:18:48Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.360200 | 2027-01-01T02:18:48Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.510500 | 2027-01-01T02:18:48Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2027-01-01T02:18:48Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.758300 | 2027-01-01T02:18:48Z |
| us-east-1 | us-east-1b | Windows | 0.313200 | 2027-01-01T02:18:48Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.595700 | 2027-01-01T02:18:48Z |
| us-east-1 | us-east-1c | Windows | 0.287300 | 2027-01-01T02:18:48Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.540900 | 2027-01-01T02:18:48Z |
| us-east-1 | us-east-1d | Windows | 0.285100 | 2027-01-01T02:18:48Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.643500 | 2027-01-01T02:18:48Z |
| us-east-1 | us-east-1f | Windows | 0.285600 | 2027-01-01T02:18:48Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.574100 | 2027-01-01T02:18:48Z |
| us-east-2 | us-east-2a | Windows | 0.527800 | 2027-01-01T02:18:48Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.548700 | 2027-01-01T02:18:48Z |
| us-east-2 | us-east-2b | Windows | 0.539200 | 2027-01-01T02:18:48Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.490500 | 2027-01-01T02:18:48Z |
| us-east-2 | us-east-2c | Windows | 0.527100 | 2027-01-01T02:18:48Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.499600 | 2027-01-01T02:18:48Z |
| us-west-2 | us-west-2a | Windows | 0.301000 | 2027-01-01T02:18:48Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.581200 | 2027-01-01T02:18:48Z |
| us-west-2 | us-west-2b | Windows | 0.305900 | 2027-01-01T02:18:48Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.490800 | 2027-01-01T02:18:48Z |
| us-west-2 | us-west-2c | Windows | 0.310400 | 2027-01-01T02:18:48Z |
