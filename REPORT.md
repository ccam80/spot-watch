# Spot placement score log

Generated 2027-01-02 12:16 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 865 | 56% | 5.7 | 9 (01-02 12:16Z) |
| ap-northeast-1 | 865 | 17% | 2.8 | 2 (01-02 12:16Z) |
| ap-northeast-2 | 865 | 74% | 7.3 | 9 (01-02 12:16Z) |
| ap-south-1 | 865 | 5% | 1.7 | 2 (01-02 12:16Z) |
| ap-southeast-2 | 865 | 5% | 1.3 | 8 (01-02 12:16Z) |
| ap-southeast-3 | 865 | 33% | 3.6 | 9 (01-02 12:16Z) |
| us-east-1 | 865 | 19% | 3.3 | 2 (01-02 12:16Z) |
| us-east-2 | 865 | 41% | 4.5 | 1 (01-02 12:16Z) |
| us-west-2 | 865 | 28% | 3.6 | 9 (01-02 12:16Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222222222222111112222222
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111222222222
ap-southeast-2   411111111111111111111111421111111111111111111118
ap-southeast-3   125625646897446743112262446757888998898881159989
us-east-1        999111119112211199923333933999999999999999922222
us-east-2        999999999999999999999992999999999991111222221211
us-west-2        999999999992299999999999999999999998899999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 5 | 6 | 6 | 5 | 5 | 5 | 6 | 7 | 6 | 6 | 7 | 5 | 7 | 6 | 6 | 6 | 5 | 7 | 5 | 5 | 6 | 4 | 5 | 5 |
| ap-northeast-1 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 2 | 4 | 4 | 5 | 4 | 3 | 2 | 4 | 4 | 4 | 3 | 2 |
| ap-northeast-2 | 7 | 8 | 8 | 7 | 6 | 7 | 6 | 7 | 7 | 7 | 8 | 6 | 8 | 7 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 7 | 7 | 7 |
| ap-south-1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| ap-southeast-2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 | 1 | 2 | 1 | 2 | 2 | 1 | 1 | 1 |
| ap-southeast-3 | 4 | 2 | 3 | 2 | 2 | 3 | 2 | 1 | 2 | 2 | 4 | 4 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 5 | 5 | 4 | 5 | 5 |
| us-east-1 | 3 | 3 | 4 | 5 | 4 | 5 | 4 | 4 | 3 | 2 | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| us-east-2 | 4 | 5 | 5 | 4 | 4 | 5 | 6 | 7 | 5 | 6 | 7 | 5 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 5 | 4 | 4 | 4 | 4 |
| us-west-2 | 4 | 3 | 4 | 5 | 4 | 4 | 5 | 4 | 4 | 4 | 5 | 4 | 4 | 4 | 4 | 3 | 3 | 3 | 2 | 3 | 3 | 3 | 4 | 3 |

![g5.xlarge heatmap](report/heatmap-g5.xlarge.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 221 | 4% | 1.4 | 1 (12-30 09:14Z) |
| ap-east-1 ape1-az2 | 638 | 76% | 7.3 | 9 (01-02 12:16Z) |
| ap-northeast-1 apne1-az1 | 214 | 10% | 1.9 | 1 (01-02 12:16Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 624 | 68% | 6.8 | 9 (01-02 12:16Z) |
| ap-northeast-2 apne2-az3 | 663 | 68% | 6.8 | 7 (01-02 12:16Z) |
| ap-northeast-2 apne2-az4 | 811 | 77% | 7.5 | 9 (01-02 12:16Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 202 | 13% | 2.6 | 1 (01-02 11:11Z) |
| ap-southeast-2 apse2-az1 | 199 | 16% | 2.2 | 8 (01-02 12:16Z) |
| ap-southeast-2 apse2-az2 | 116 | 0% | 1.0 | 1 (01-01 00:35Z) |
| ap-southeast-3 apse3-az1 | 134 | 0% | 1.0 | 1 (12-31 17:12Z) |
| ap-southeast-3 apse3-az3 | 532 | 49% | 4.9 | 9 (01-02 12:16Z) |
| us-east-1 use1-az1 | 169 | 4% | 1.3 | 1 (01-02 10:11Z) |
| us-east-1 use1-az2 | 209 | 9% | 1.8 | 1 (01-02 09:12Z) |
| us-east-1 use1-az4 | 312 | 25% | 3.3 | 1 (01-02 07:12Z) |
| us-east-1 use1-az5 | 291 | 39% | 4.2 | 9 (01-02 07:12Z) |
| us-east-1 use1-az6 | 250 | 27% | 3.3 | 1 (01-02 09:12Z) |
| us-east-2 use2-az1 | 405 | 55% | 5.4 | 1 (01-02 10:11Z) |
| us-east-2 use2-az2 | 486 | 65% | 6.3 | 9 (01-01 23:11Z) |
| us-east-2 use2-az3 | 521 | 62% | 6.2 | 9 (01-01 22:12Z) |
| us-west-2 usw2-az1 | 383 | 51% | 5.3 | 9 (01-02 12:16Z) |
| us-west-2 usw2-az2 | 270 | 40% | 4.3 | 9 (01-02 12:16Z) |
| us-west-2 usw2-az3 | 412 | 42% | 4.5 | 9 (01-02 12:16Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 865 | 82% | 7.9 | 9 (01-02 12:16Z) |
| ap-northeast-1 | 865 | 78% | 7.4 | 9 (01-02 12:16Z) |
| ap-northeast-2 | 865 | 100% | 9.0 | 9 (01-02 12:16Z) |
| ap-south-1 | 865 | 44% | 4.8 | 2 (01-02 12:16Z) |
| ap-southeast-2 | 865 | 44% | 4.8 | 9 (01-02 12:16Z) |
| ap-southeast-3 | 865 | 33% | 3.6 | 9 (01-02 12:16Z) |
| us-east-1 | 865 | 82% | 7.4 | 9 (01-02 12:16Z) |
| us-east-2 | 865 | 77% | 7.3 | 9 (01-02 12:16Z) |
| us-west-2 | 865 | 67% | 6.6 | 9 (01-02 12:16Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       111111111111111111111111111119914991113222222222
ap-southeast-2   999999999999999999699999999994499999999999999999
ap-southeast-3   125625646897446743112262446757888998898881159989
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999994999999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 9 | 8 | 8 | 8 | 9 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
| ap-northeast-1 | 7 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 6 | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-northeast-2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 9 |
| ap-south-1 | 6 | 7 | 5 | 5 | 5 | 5 | 4 | 3 | 3 | 2 | 3 | 3 | 2 | 4 | 3 | 4 | 4 | 4 | 6 | 6 | 6 | 6 | 7 | 7 |
| ap-southeast-2 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 3 | 4 | 4 | 6 | 6 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 | 5 | 4 | 4 | 4 |
| ap-southeast-3 | 4 | 2 | 3 | 2 | 2 | 3 | 2 | 1 | 2 | 2 | 4 | 4 | 4 | 5 | 5 | 5 | 5 | 4 | 3 | 5 | 5 | 4 | 5 | 5 |
| us-east-1 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 |
| us-east-2 | 7 | 7 | 7 | 7 | 8 | 9 | 9 | 9 | 8 | 9 | 9 | 9 | 8 | 8 | 7 | 7 | 7 | 7 | 6 | 7 | 6 | 6 | 6 | 6 |
| us-west-2 | 7 | 6 | 6 | 6 | 6 | 7 | 8 | 7 | 7 | 6 | 7 | 8 | 8 | 8 | 7 | 8 | 6 | 7 | 6 | 7 | 6 | 6 | 6 | 6 |

![g-xlarge-trio heatmap](report/heatmap-g-xlarge-trio.svg)

### Best single AZ per sample

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 ape1-az1 | 569 | 91% | 8.4 | 9 (01-02 12:16Z) |
| ap-east-1 ape1-az2 | 489 | 92% | 8.5 | 9 (01-02 11:11Z) |
| ap-east-1 ape1-az3 | 546 | 92% | 8.5 | 9 (01-02 07:12Z) |
| ap-northeast-1 apne1-az1 | 356 | 97% | 8.8 | 9 (01-02 12:16Z) |
| ap-northeast-1 apne1-az2 | 364 | 93% | 8.5 | 9 (01-02 09:12Z) |
| ap-northeast-1 apne1-az4 | 439 | 99% | 8.9 | 9 (01-02 12:16Z) |
| ap-northeast-2 apne2-az1 | 568 | 100% | 9.0 | 9 (01-02 09:12Z) |
| ap-northeast-2 apne2-az2 | 175 | 91% | 8.4 | 9 (01-02 07:12Z) |
| ap-northeast-2 apne2-az3 | 594 | 100% | 9.0 | 9 (01-02 09:12Z) |
| ap-northeast-2 apne2-az4 | 527 | 91% | 8.5 | 9 (01-02 12:16Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 228 | 91% | 8.5 | 9 (01-01 22:12Z) |
| ap-southeast-2 apse2-az1 | 177 | 94% | 8.6 | 9 (01-02 11:11Z) |
| ap-southeast-2 apse2-az2 | 11 | 91% | 8.5 | 9 (01-02 12:16Z) |
| ap-southeast-2 apse2-az3 | 188 | 93% | 8.5 | 9 (01-02 12:16Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 103 | 56% | 6.2 | 9 (01-02 12:16Z) |
| us-east-1 use1-az1 | 90 | 81% | 7.6 | 9 (01-02 12:16Z) |
| us-east-1 use1-az2 | 234 | 99% | 8.9 | 9 (01-02 07:12Z) |
| us-east-1 use1-az4 | 256 | 93% | 8.5 | 9 (01-02 11:11Z) |
| us-east-1 use1-az5 | 218 | 99% | 8.9 | 9 (01-02 11:11Z) |
| us-east-1 use1-az6 | 265 | 95% | 8.7 | 9 (01-02 09:12Z) |
| us-east-2 use2-az1 | 352 | 99% | 8.9 | 9 (01-02 09:12Z) |
| us-east-2 use2-az2 | 349 | 99% | 8.9 | 9 (01-02 11:11Z) |
| us-east-2 use2-az3 | 402 | 98% | 8.8 | 9 (01-02 12:16Z) |
| us-west-2 usw2-az1 | 231 | 99% | 8.9 | 9 (01-02 11:11Z) |
| us-west-2 usw2-az2 | 224 | 95% | 8.7 | 9 (01-02 12:16Z) |
| us-west-2 usw2-az3 | 286 | 94% | 8.6 | 9 (01-02 11:11Z) |
| us-west-2 usw2-az4 | 7 | 100% | 9.0 | 9 (01-01 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.711200 | 2027-01-02T12:16:37Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.685900 | 2027-01-02T12:16:37Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.677700 | 2027-01-02T12:16:37Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.650100 | 2027-01-02T12:16:37Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.716600 | 2027-01-02T12:16:37Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.611600 | 2027-01-02T12:16:37Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.708200 | 2027-01-02T12:16:37Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.590500 | 2027-01-02T12:16:37Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.588000 | 2027-01-02T12:16:37Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.587700 | 2027-01-02T12:16:37Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.675200 | 2027-01-02T12:16:37Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2027-01-02T12:16:37Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.669900 | 2027-01-02T12:16:37Z |
| ap-south-1 | ap-south-1b | Windows | 0.332500 | 2027-01-02T12:16:37Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611700 | 2027-01-02T12:16:37Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.512600 | 2027-01-02T12:16:37Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.591100 | 2027-01-02T12:16:37Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.354800 | 2027-01-02T12:16:37Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.489800 | 2027-01-02T12:16:37Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2027-01-02T12:16:37Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.738200 | 2027-01-02T12:16:37Z |
| us-east-1 | us-east-1b | Windows | 0.309100 | 2027-01-02T12:16:37Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.579600 | 2027-01-02T12:16:37Z |
| us-east-1 | us-east-1c | Windows | 0.285200 | 2027-01-02T12:16:37Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.520900 | 2027-01-02T12:16:37Z |
| us-east-1 | us-east-1d | Windows | 0.285100 | 2027-01-02T12:16:37Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.626500 | 2027-01-02T12:16:37Z |
| us-east-1 | us-east-1f | Windows | 0.285300 | 2027-01-02T12:16:37Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.556200 | 2027-01-02T12:16:37Z |
| us-east-2 | us-east-2a | Windows | 0.516400 | 2027-01-02T12:16:37Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.533800 | 2027-01-02T12:16:37Z |
| us-east-2 | us-east-2b | Windows | 0.528700 | 2027-01-02T12:16:37Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.489500 | 2027-01-02T12:16:37Z |
| us-east-2 | us-east-2c | Windows | 0.516500 | 2027-01-02T12:16:37Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.501400 | 2027-01-02T12:16:37Z |
| us-west-2 | us-west-2a | Windows | 0.305100 | 2027-01-02T12:16:37Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.566200 | 2027-01-02T12:16:37Z |
| us-west-2 | us-west-2b | Windows | 0.310100 | 2027-01-02T12:16:37Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.493000 | 2027-01-02T12:16:37Z |
| us-west-2 | us-west-2c | Windows | 0.313300 | 2027-01-02T12:16:37Z |
