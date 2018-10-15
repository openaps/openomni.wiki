### Pulse timing of Basal 1.05 for half hour with suspend/resume
Offset PDM clock was 15 seconds, which was used on all values below to compensate time of recording vs real time PDM.

Set basal schedule @ 12:56:01:01

```1a 14 4f600fdc 00 01ec 19 07d8 0000 f800 9800 f80a 580a 13 14 40 00 0001 0ef5f4c0 0082 15752a00```

| pulse | time |seconds | diff |
| ---- | --- | --- | --- |
| 10 | 00:00:00:000 | 0 | 0 |
| 9 | 00:02:07.964 | 127.964 | 127.964 |
| 8 | 00:04:59.181 | 299.181 | 171.217 |
| 7 | 00:07:50.364 | 470.364 | 171.183 |
| suspend | 00:00:15.440 | | |
| resume | 00:20:23.760 | 1223.76 | 0 |
| 5 | 00:21:03.582 | 1263.582 | 39.822 |
| 4 | 00:23:54.878 | 1434.878 | 171.296 |
| 3 | 00:27:38.350 | 1658.350 | 223.472 |
| end segment | 00:30:00.000 | 1800.0 |

Basal schedule for resume command @ 13:24:45	

```1a 1a 4a561211 0001 d01a 1b98 0005 f800 9800 000a 0015 000b f80a 280a 13 20 40 01 0034 0084f826 0082 15752a00 0069 01 059449```

The schedule above states:
`PPPP` = 5 pulses, but 3 are given. That corresponds with the firmware stated +/- 2 Pulses