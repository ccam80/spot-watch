# Spot placement score log

Generated 2027-01-02 10:11 UTC. Scores are 1–10; a region counts as available at ≥ 5. The single-type set is scored low by design (EC2 wants three or more instance types); read it relative to itself over time and use the trio set as the calibrated reference.

## g5.xlarge (g5.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 863 | 56% | 5.7 | 9 (01-02 10:11Z) |
| ap-northeast-1 | 863 | 17% | 2.8 | 2 (01-02 10:11Z) |
| ap-northeast-2 | 863 | 74% | 7.3 | 9 (01-02 10:11Z) |
| ap-south-1 | 863 | 5% | 1.7 | 2 (01-02 10:11Z) |
| ap-southeast-2 | 863 | 4% | 1.3 | 1 (01-02 10:11Z) |
| ap-southeast-3 | 863 | 33% | 3.6 | 9 (01-02 10:11Z) |
| us-east-1 | 863 | 19% | 3.3 | 2 (01-02 10:11Z) |
| us-east-2 | 863 | 41% | 4.5 | 2 (01-02 10:11Z) |
| us-west-2 | 863 | 27% | 3.5 | 9 (01-02 10:11Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   222222222222222222222222222222222222221111122222
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       111111111111111111111111111111111111111112222222
ap-southeast-2   114111111111111111111111114211111111111111111111
ap-southeast-3   411256256468974467431122624467578889988988811599
us-east-1        199991111191122111999233339339999999999999999222
us-east-2        999999999999999999999999929999999999911112222212
us-west-2        999999999999922999999999999999999999988999999999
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
| ap-east-1 ape1-az2 | 636 | 76% | 7.3 | 9 (01-02 10:11Z) |
| ap-northeast-1 apne1-az1 | 213 | 10% | 1.9 | 1 (01-02 08:15Z) |
| ap-northeast-1 apne1-az4 | 339 | 34% | 4.0 | 1 (12-31 03:16Z) |
| ap-northeast-2 apne2-az1 | 622 | 68% | 6.8 | 9 (01-02 10:11Z) |
| ap-northeast-2 apne2-az3 | 661 | 68% | 6.8 | 9 (01-02 10:11Z) |
| ap-northeast-2 apne2-az4 | 809 | 77% | 7.5 | 9 (01-02 10:11Z) |
| ap-south-1 aps1-az1 | 249 | 8% | 1.8 | 1 (12-31 02:18Z) |
| ap-south-1 aps1-az3 | 201 | 13% | 2.6 | 1 (01-01 00:35Z) |
| ap-southeast-2 apse2-az1 | 197 | 15% | 2.2 | 1 (01-02 01:13Z) |
| ap-southeast-2 apse2-az2 | 116 | 0% | 1.0 | 1 (01-01 00:35Z) |
| ap-southeast-3 apse3-az1 | 134 | 0% | 1.0 | 1 (12-31 17:12Z) |
| ap-southeast-3 apse3-az3 | 530 | 49% | 4.9 | 9 (01-02 10:11Z) |
| us-east-1 use1-az1 | 169 | 4% | 1.3 | 1 (01-02 10:11Z) |
| us-east-1 use1-az2 | 209 | 9% | 1.8 | 1 (01-02 09:12Z) |
| us-east-1 use1-az4 | 312 | 25% | 3.3 | 1 (01-02 07:12Z) |
| us-east-1 use1-az5 | 291 | 39% | 4.2 | 9 (01-02 07:12Z) |
| us-east-1 use1-az6 | 250 | 27% | 3.3 | 1 (01-02 09:12Z) |
| us-east-2 use2-az1 | 405 | 55% | 5.4 | 1 (01-02 10:11Z) |
| us-east-2 use2-az2 | 486 | 65% | 6.3 | 9 (01-01 23:11Z) |
| us-east-2 use2-az3 | 521 | 62% | 6.2 | 9 (01-01 22:12Z) |
| us-west-2 usw2-az1 | 381 | 51% | 5.3 | 9 (01-02 10:11Z) |
| us-west-2 usw2-az2 | 268 | 39% | 4.2 | 9 (01-02 10:11Z) |
| us-west-2 usw2-az3 | 410 | 41% | 4.5 | 9 (01-02 10:11Z) |

## g-xlarge-trio (g5.xlarge, g4dn.xlarge, g6.xlarge)

| region | samples | hours ≥ 5 | mean score | latest |
|---|---|---|---|---|
| ap-east-1 | 863 | 82% | 7.9 | 9 (01-02 10:11Z) |
| ap-northeast-1 | 863 | 78% | 7.4 | 9 (01-02 10:11Z) |
| ap-northeast-2 | 863 | 100% | 9.0 | 9 (01-02 10:11Z) |
| ap-south-1 | 863 | 44% | 4.8 | 2 (01-02 10:11Z) |
| ap-southeast-2 | 863 | 44% | 4.8 | 9 (01-02 10:11Z) |
| ap-southeast-3 | 863 | 33% | 3.6 | 9 (01-02 10:11Z) |
| us-east-1 | 863 | 82% | 7.3 | 9 (01-02 10:11Z) |
| us-east-2 | 863 | 77% | 7.3 | 9 (01-02 10:11Z) |
| us-west-2 | 863 | 67% | 6.6 | 9 (01-02 10:11Z) |

### Last 48 samples

```
region           oldest → newest (48 h, one char per sample)
ap-east-1        999999999999999999999999999999999999999999999999
ap-northeast-1   999999999999999999999999999999999999999999999999
ap-northeast-2   999999999999999999999999999999999999999999999999
ap-south-1       111111111111111111111111111111199149911132222222
ap-southeast-2   699999999999999999996999999999944999999999999999
ap-southeast-3   411256256468974467431122624467578889988988811599
us-east-1        999999999999999999999999999999999999999999999999
us-east-2        999999999999999999999999999999999999999949999999
us-west-2        999999999999999999999999999999999999999999999999
```

### Mean score by UTC hour

| region | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ap-east-1 | 7 | 8 | 9 | 9 | 7 | 8 | 8 | 9 | 9 | 8 | 8 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 7 | 8 | 8 | 8 | 8 | 8 |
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
| ap-east-1 ape1-az1 | 568 | 90% | 8.4 | 9 (01-02 10:11Z) |
| ap-east-1 ape1-az2 | 488 | 92% | 8.5 | 9 (01-02 09:12Z) |
| ap-east-1 ape1-az3 | 546 | 92% | 8.5 | 9 (01-02 07:12Z) |
| ap-northeast-1 apne1-az1 | 354 | 97% | 8.8 | 9 (01-02 10:11Z) |
| ap-northeast-1 apne1-az2 | 364 | 93% | 8.5 | 9 (01-02 09:12Z) |
| ap-northeast-1 apne1-az4 | 438 | 99% | 8.9 | 9 (01-02 10:11Z) |
| ap-northeast-2 apne2-az1 | 568 | 100% | 9.0 | 9 (01-02 09:12Z) |
| ap-northeast-2 apne2-az2 | 175 | 91% | 8.4 | 9 (01-02 07:12Z) |
| ap-northeast-2 apne2-az3 | 594 | 100% | 9.0 | 9 (01-02 09:12Z) |
| ap-northeast-2 apne2-az4 | 526 | 91% | 8.5 | 9 (01-02 10:11Z) |
| ap-south-1 aps1-az1 | 198 | 89% | 8.3 | 9 (12-21 22:31Z) |
| ap-south-1 aps1-az2 | 203 | 82% | 7.9 | 9 (12-20 23:25Z) |
| ap-south-1 aps1-az3 | 228 | 91% | 8.5 | 9 (01-01 22:12Z) |
| ap-southeast-2 apse2-az1 | 176 | 94% | 8.6 | 9 (01-02 09:12Z) |
| ap-southeast-2 apse2-az2 | 10 | 90% | 8.4 | 9 (01-02 09:12Z) |
| ap-southeast-2 apse2-az3 | 186 | 92% | 8.5 | 9 (01-02 10:11Z) |
| ap-southeast-3 apse3-az1 | 1 | 0% | 1.0 | 1 (11-26 04:56Z) |
| ap-southeast-3 apse3-az3 | 102 | 56% | 6.2 | 9 (01-02 10:11Z) |
| us-east-1 use1-az1 | 88 | 81% | 7.6 | 9 (01-02 10:11Z) |
| us-east-1 use1-az2 | 234 | 99% | 8.9 | 9 (01-02 07:12Z) |
| us-east-1 use1-az4 | 255 | 93% | 8.5 | 9 (01-02 05:13Z) |
| us-east-1 use1-az5 | 217 | 99% | 8.9 | 9 (01-02 09:12Z) |
| us-east-1 use1-az6 | 265 | 95% | 8.7 | 9 (01-02 09:12Z) |
| us-east-2 use2-az1 | 352 | 99% | 8.9 | 9 (01-02 09:12Z) |
| us-east-2 use2-az2 | 348 | 99% | 8.9 | 9 (01-02 10:11Z) |
| us-east-2 use2-az3 | 401 | 98% | 8.8 | 9 (01-02 10:11Z) |
| us-west-2 usw2-az1 | 230 | 99% | 8.9 | 9 (01-02 09:12Z) |
| us-west-2 usw2-az2 | 223 | 95% | 8.7 | 9 (01-02 10:11Z) |
| us-west-2 usw2-az3 | 285 | 94% | 8.6 | 9 (01-02 03:14Z) |
| us-west-2 usw2-az4 | 7 | 100% | 9.0 | 9 (01-01 12:18Z) |

## Latest spot prices

| region | az | product | $/h | sampled |
|---|---|---|---|---|
| ap-northeast-1 | ap-northeast-1a | Linux/UNIX | 0.711200 | 2027-01-02T10:11:27Z |
| ap-northeast-1 | ap-northeast-1a | Windows | 0.685900 | 2027-01-02T10:11:27Z |
| ap-northeast-1 | ap-northeast-1c | Linux/UNIX | 0.677700 | 2027-01-02T10:11:27Z |
| ap-northeast-1 | ap-northeast-1c | Windows | 0.650100 | 2027-01-02T10:11:27Z |
| ap-northeast-2 | ap-northeast-2a | Linux/UNIX | 0.716600 | 2027-01-02T10:11:27Z |
| ap-northeast-2 | ap-northeast-2a | Windows | 0.611600 | 2027-01-02T10:11:27Z |
| ap-northeast-2 | ap-northeast-2c | Linux/UNIX | 0.714400 | 2027-01-02T10:11:27Z |
| ap-northeast-2 | ap-northeast-2c | Windows | 0.590500 | 2027-01-02T10:11:27Z |
| ap-northeast-2 | ap-northeast-2d | Linux/UNIX | 0.588000 | 2027-01-02T10:11:27Z |
| ap-northeast-2 | ap-northeast-2d | Windows | 0.587700 | 2027-01-02T10:11:27Z |
| ap-south-1 | ap-south-1a | Linux/UNIX | 0.675200 | 2027-01-02T10:11:27Z |
| ap-south-1 | ap-south-1a | Windows | 0.304800 | 2027-01-02T10:11:27Z |
| ap-south-1 | ap-south-1b | Linux/UNIX | 0.669900 | 2027-01-02T10:11:27Z |
| ap-south-1 | ap-south-1b | Windows | 0.332500 | 2027-01-02T10:11:27Z |
| ap-southeast-2 | ap-southeast-2a | Linux/UNIX | 0.611700 | 2027-01-02T10:11:27Z |
| ap-southeast-2 | ap-southeast-2a | Windows | 0.510500 | 2027-01-02T10:11:27Z |
| ap-southeast-2 | ap-southeast-2c | Linux/UNIX | 0.591100 | 2027-01-02T10:11:27Z |
| ap-southeast-2 | ap-southeast-2c | Windows | 0.354800 | 2027-01-02T10:11:27Z |
| us-east-1 | us-east-1a | Linux/UNIX | 0.492600 | 2027-01-02T10:11:27Z |
| us-east-1 | us-east-1a | Windows | 0.284600 | 2027-01-02T10:11:27Z |
| us-east-1 | us-east-1b | Linux/UNIX | 0.739000 | 2027-01-02T10:11:27Z |
| us-east-1 | us-east-1b | Windows | 0.309100 | 2027-01-02T10:11:27Z |
| us-east-1 | us-east-1c | Linux/UNIX | 0.580700 | 2027-01-02T10:11:27Z |
| us-east-1 | us-east-1c | Windows | 0.285200 | 2027-01-02T10:11:27Z |
| us-east-1 | us-east-1d | Linux/UNIX | 0.520900 | 2027-01-02T10:11:27Z |
| us-east-1 | us-east-1d | Windows | 0.285100 | 2027-01-02T10:11:27Z |
| us-east-1 | us-east-1f | Linux/UNIX | 0.632400 | 2027-01-02T10:11:27Z |
| us-east-1 | us-east-1f | Windows | 0.285300 | 2027-01-02T10:11:27Z |
| us-east-2 | us-east-2a | Linux/UNIX | 0.556200 | 2027-01-02T10:11:27Z |
| us-east-2 | us-east-2a | Windows | 0.518700 | 2027-01-02T10:11:27Z |
| us-east-2 | us-east-2b | Linux/UNIX | 0.533800 | 2027-01-02T10:11:27Z |
| us-east-2 | us-east-2b | Windows | 0.528700 | 2027-01-02T10:11:27Z |
| us-east-2 | us-east-2c | Linux/UNIX | 0.489400 | 2027-01-02T10:11:27Z |
| us-east-2 | us-east-2c | Windows | 0.516500 | 2027-01-02T10:11:27Z |
| us-west-2 | us-west-2a | Linux/UNIX | 0.501400 | 2027-01-02T10:11:27Z |
| us-west-2 | us-west-2a | Windows | 0.304900 | 2027-01-02T10:11:27Z |
| us-west-2 | us-west-2b | Linux/UNIX | 0.571600 | 2027-01-02T10:11:27Z |
| us-west-2 | us-west-2b | Windows | 0.309300 | 2027-01-02T10:11:27Z |
| us-west-2 | us-west-2c | Linux/UNIX | 0.492600 | 2027-01-02T10:11:27Z |
| us-west-2 | us-west-2c | Windows | 0.313300 | 2027-01-02T10:11:27Z |
