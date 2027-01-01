# Spot placement score log

Generated 2027-01-01 23:11 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 852 | 56% | 5.7 | 9 (01-01 23:11Z) |
| ap-northeast-1 | 852 | 17% | 2.8 | 2 (01-01 23:11Z) |
| ap-northeast-2 | 852 | 74% | 7.2 | 9 (01-01 23:11Z) |
| ap-south-1 | 852 | 5% | 1.7 | 1 (01-01 23:11Z) |
| ap-southeast-2 | 852 | 4% | 1.3 | 1 (01-01 23:11Z) |
| ap-southeast-3 | 852 | 32% | 3.6 | 9 (01-01 23:11Z) |
| us-east-1 | 852 | 19% | 3.2 | 9 (01-01 23:11Z) |
| us-east-2 | 852 | 42% | 4.6 | 9 (01-01 23:11Z) |
| us-west-2 | 852 | 27% | 3.5 | 9 (01-01 23:11Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222222222222222222222222
ap-northeast-2   999999987999999999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111111111
ap-southeast-2   111111111111141111111111111111111111142111111111
ap-southeast-3   311111111314112562564689744674311226244675788899
us-east-1        239999991111999911111911221119992333393399999999
us-east-2        999999999999999999999999999999999999299999999999
us-west-2        991999999999999999999999229999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 5 | 6 | 6 | 5 | 5 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 7 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 3 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 7 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 4 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 5 | 5 | 4 | 5 | 5 |
| us-east-1 | 3 | 3 | 3 | 4 | 3 | 4 | 4 | 4 | 3 | 2 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 5 | 5 | 4 | 6 | 6 | 7 | 5 | 6 | 7 | 5 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 4 | 4 | 4 |
| us-west-2 | 4 | 3 | 4 | 5 | 4 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 3 | 3 | 3 | 2 | 3 | 3 | 3 | 4 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 625 | 76% | 7.3 | 9 (01-01 23:11Z) |
| ap-northeast-1 apne1-az1 | 212 | 10% | 1.9 | 1 (01-01 08:17Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 611 | 67% | 6.8 | 9 (01-01 21:11Z) |
| ap-northeast-2 apne2-az3 | 651 | 68% | 6.7 | 9 (01-01 20:13Z) |
| ap-northeast-2 apne2-az4 | 799 | 77% | 7.4 | 9 (01-01 22:12Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 201 | 13% | 2.6 | 1 (01-01 00:35Z) |
| ap-southeast-2 apse2-az1 | 196 | 15% | 2.2 | 1 (01-01 00:35Z) |
| ap-southeast-2 apse2-az2 | 116 | 0% | 1.0 | 1 (01-01 00:35Z) |
| ap-southeast-3 apse3-az1 | 134 | 0% | 1.0 | 1 (12-31 17:12Z) |
| ap-southeast-3 apse3-az3 | 521 | 48% | 4.8 | 9 (01-01 23:11Z) |
| us-east-1 use1-az1 | 163 | 2% | 1.2 | 9 (01-01 23:11Z) |
| us-east-1 use1-az2 | 207 | 8% | 1.8 | 9 (01-01 23:11Z) |
| us-east-1 use1-az4 | 305 | 24% | 3.2 | 9 (01-01 23:11Z) |
| us-east-1 use1-az5 | 283 | 37% | 4.0 | 9 (01-01 23:11Z) |
| us-east-1 use1-az6 | 246 | 26% | 3.2 | 9 (01-01 23:11Z) |
| us-east-2 use2-az1 | 402 | 55% | 5.5 | 1 (01-01 12:18Z) |
| us-east-2 use2-az2 | 486 | 65% | 6.3 | 9 (01-01 23:11Z) |
| us-east-2 use2-az3 | 521 | 62% | 6.2 | 9 (01-01 22:12Z) |
| us-west-2 usw2-az1 | 372 | 50% | 5.2 | 9 (01-01 23:11Z) |
| us-west-2 usw2-az2 | 258 | 37% | 4.1 | 9 (01-01 23:11Z) |
| us-west-2 usw2-az3 | 402 | 40% | 4.4 | 9 (01-01 22:12Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 852 | 82% | 7.9 | 9 (01-01 23:11Z) |
| ap-northeast-1 | 852 | 78% | 7.4 | 9 (01-01 23:11Z) |
| ap-northeast-2 | 852 | 100% | 9.0 | 9 (01-01 23:11Z) |
| ap-south-1 | 852 | 44% | 4.8 | 9 (01-01 23:11Z) |
| ap-southeast-2 | 852 | 44% | 4.8 | 9 (01-01 23:11Z) |
| ap-southeast-3 | 852 | 32% | 3.6 | 9 (01-01 23:11Z) |
| us-east-1 | 852 | 82% | 7.3 | 9 (01-01 23:11Z) |
| us-east-2 | 852 | 77% | 7.3 | 9 (01-01 23:11Z) |
| us-west-2 | 852 | 67% | 6.6 | 9 (01-01 23:11Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111111991499
ap-southeast-2   912999999996999999999999999999969999999999449999
ap-southeast-3   311111111314112562564689744674311226244675788899
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999999999999
us-west-2        997999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 9 | 8 | 8 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 6 | 7 | 6 | 5 | 5 | 5 | 4 | 3 | 3 | 2 | 3 | 3 | 2 | 4 | 3 | 4 | 4 | 4 | 6 | 6 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 4 | 4 | 3 | 3 | 4 | 3 | 4 | 4 | 6 | 6 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 4 |
| ap-southeast-3 | 4 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 3 | 4 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 5 | 5 | 4 | 5 | 5 |
| us-east-1 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 7 | 7 | 8 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 7 | 7 | 7 | 6 | 7 | 6 | 6 | 6 | 6 |
| us-west-2 | 6 | 6 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 8 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 560 | 90% | 8.4 | 9 (01-01 23:11Z) |
| ap-east-1 ape1-az2 | 487 | 92% | 8.5 | 9 (01-01 22:12Z) |
| ap-east-1 ape1-az3 | 544 | 92% | 8.5 | 9 (01-01 23:11Z) |
| ap-northeast-1 apne1-az1 | 344 | 97% | 8.8 | 9 (01-01 22:12Z) |
| ap-northeast-1 apne1-az2 | 363 | 93% | 8.5 | 9 (01-01 23:11Z) |
| ap-northeast-1 apne1-az4 | 430 | 99% | 8.9 | 9 (01-01 23:11Z) |
| ap-northeast-2 apne2-az1 | 567 | 100% | 9.0 | 9 (01-01 11:12Z) |
| ap-northeast-2 apne2-az2 | 170 | 91% | 8.4 | 9 (01-01 21:11Z) |
| ap-northeast-2 apne2-az3 | 591 | 100% | 9.0 | 9 (01-01 14:14Z) |
| ap-northeast-2 apne2-az4 | 516 | 91% | 8.4 | 9 (01-01 23:11Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 228 | 91% | 8.5 | 9 (01-01 22:12Z) |
| ap-southeast-2 apse2-az1 | 175 | 94% | 8.6 | 9 (01-01 22:12Z) |
| ap-southeast-2 apse2-az2 | 9 | 89% | 8.3 | 9 (01-01 02:18Z) |
| ap-southeast-2 apse2-az3 | 176 | 92% | 8.5 | 9 (01-01 17:12Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 100 | 55% | 6.1 | 9 (12-30 23:12Z) |
| us-east-1 use1-az1 | 78 | 78% | 7.4 | 9 (01-01 23:11Z) |
| us-east-1 use1-az2 | 230 | 99% | 8.9 | 9 (01-01 23:11Z) |
| us-east-1 use1-az4 | 252 | 92% | 8.5 | 9 (01-01 22:12Z) |
| us-east-1 use1-az5 | 216 | 99% | 8.9 | 9 (01-01 22:12Z) |
| us-east-1 use1-az6 | 262 | 95% | 8.7 | 9 (01-01 23:11Z) |
| us-east-2 use2-az1 | 351 | 99% | 8.9 | 9 (01-01 23:11Z) |
| us-east-2 use2-az2 | 345 | 99% | 8.9 | 9 (01-01 22:12Z) |
| us-east-2 use2-az3 | 394 | 97% | 8.8 | 9 (01-01 20:13Z) |
| us-west-2 usw2-az1 | 227 | 99% | 8.9 | 9 (01-01 22:12Z) |
| us-west-2 usw2-az2 | 213 | 95% | 8.6 | 9 (01-01 23:11Z) |
| us-west-2 usw2-az3 | 283 | 94% | 8.6 | 9 (01-01 22:12Z) |
| us-west-2 usw2-az4 | 7 | 100% | 9.0 | 9 (01-01 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.711900 | 2027-01-01T23:11:44Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.690500 | 2027-01-01T23:11:44Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.679100 | 2027-01-01T23:11:44Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.656900 | 2027-01-01T23:11:44Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.710000 | 2027-01-01T23:11:44Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.614100 | 2027-01-01T23:11:44Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.720500 | 2027-01-01T23:11:44Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.593700 | 2027-01-01T23:11:44Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.589300 | 2027-01-01T23:11:44Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.590800 | 2027-01-01T23:11:44Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.667900 | 2027-01-01T23:11:44Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2027-01-01T23:11:44Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.663200 | 2027-01-01T23:11:44Z |
| ap-south-1 | ap-south-1b | Windows | 0.333600 | 2027-01-01T23:11:44Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611600 | 2027-01-01T23:11:44Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.509700 | 2027-01-01T23:11:44Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.591100 | 2027-01-01T23:11:44Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.357700 | 2027-01-01T23:11:44Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.495300 | 2027-01-01T23:11:44Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2027-01-01T23:11:44Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.740500 | 2027-01-01T23:11:44Z |
| us-east-1 | us-east-1b | Windows | 0.311500 | 2027-01-01T23:11:44Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.581400 | 2027-01-01T23:11:44Z |
| us-east-1 | us-east-1c | Windows | 0.286100 | 2027-01-01T23:11:44Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.526700 | 2027-01-01T23:11:44Z |
| us-east-1 | us-east-1d | Windows | 0.285000 | 2027-01-01T23:11:44Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.633000 | 2027-01-01T23:11:44Z |
| us-east-1 | us-east-1f | Windows | 0.285500 | 2027-01-01T23:11:44Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.568500 | 2027-01-01T23:11:44Z |
| us-east-2 | us-east-2a | Windows | 0.522700 | 2027-01-01T23:11:44Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.537400 | 2027-01-01T23:11:44Z |
| us-east-2 | us-east-2b | Windows | 0.531800 | 2027-01-01T23:11:44Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.489700 | 2027-01-01T23:11:44Z |
| us-east-2 | us-east-2c | Windows | 0.517200 | 2027-01-01T23:11:44Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.500300 | 2027-01-01T23:11:44Z |
| us-west-2 | us-west-2a | Windows | 0.303500 | 2027-01-01T23:11:44Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.571700 | 2027-01-01T23:11:44Z |
| us-west-2 | us-west-2b | Windows | 0.308600 | 2027-01-01T23:11:44Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.491900 | 2027-01-01T23:11:44Z |
| us-west-2 | us-west-2c | Windows | 0.312800 | 2027-01-01T23:11:44Z |
