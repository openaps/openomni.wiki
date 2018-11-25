### Starting Basal 3.00U/h 24hour
```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T17:19:43.956 1a 12 a6eaaaf6 00 062f 22 1350 000a f01e f01e f01e 13 0e 40 00 0fa3 005b8d80 3840 005b8d80
Loop 2018-11-25 17:19:45.975 1a 12 38229705 00 062f 22 1350 000a f01e f01e f01e 13 0e 00 00 0fa3 00583245 3840 005b8d80
```
```
SSSS Loop = SSSS PDM

XXXXXXXX PDM  = 005b8d80 = 6.000.000
XXXXXXXX Loop = 00583245 = 5.780.037 -> 219.963 diff.
```

### Starting Basal 1.05U/h 24hours

```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T16:57:24.840 1a 12 a9f47a3d 00 02fe 21 04e0 0001 f80a f80a f80a 13 0e 40 00 05c8 001a2860 13b0 01059449
Loop 2018-11-25 16:57:26.818 1a 12 48f74fb1 00 02f6 21 04d8 0001 f80a f80a f80a 13 0e 00 00 05c8 000a03e7 13b0 01059449
```
```
SSSS = 04e0 = 1248/8 = 156 -> 2:36
SSSS = 04d8 = 1240/8 = 155 -> 2:35 -> 1 sec diff.
```
```
XXXXXXXX PDM : 001a2860 = 1.714.272 (temp basal half hour = 01059449: 001a2860 - 01059449 = 0xFFFFFFFFFF149417)
XXXXXXXX Loop: 000a03e7 =   656.359 -> 1.057.913 diff.
```


### Another 1.05U/h with SSSS matching

```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T17:40:20.216 1a 12 30478730 00 032d 23 24e8 0006 f80a f80a f80a 13 0e 40 00 0531 00e93dcd 13b0 01059449
Loop 2018-11-25 17:40:22.288 1a 12 24b1fba6 00 032d 23 24e8 0006 f80a f80a f80a 13 0e 00 00 0531 00ec5957 13b0 01059449
```
```
XXXXXXXX PDM  = 00e93dcd = 1.528.5709
XXXXXXXX Loop = 00ec5957 = 1.548.9367 -> 203.658 diff
```

### 1.05U/h with 2 seconds difference
```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T17:35:15.813 1a 12 0b67e8d4 00 02b9 23 2e68 0008 f80a f80a f80a 13 0e 40 00 0543 00a37cab 13b0 01059449
Loop 2018-11-25 17:35:17.947 1a 12 7560d430 00 02c1 23 2e70 0008 f80a f80a f80a 13 0e 00 00 0543 00b57f6c 13b0 01059449
```

### Starting Basal 1.0U/h 24hours

## Matching time and SSSS

PDM=Computer time example

```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T13:52:45.789 1a 12 51d99b84 00 02b2 1b 0da8 0002 f00a f00a f00a 13 0e 00 00 07e9 003d0900 12c0 0112a880 
Loop 2018-11-25 13:52:45.306 1a 12 51d99b84 00 02b2 1b 0da8 0002 f00a f00a f00a 13 0e 00 00 07e9 0049217e 12c0 0112a880
```

## Another matching SSSS and 2 second offset

PDM=Computer time example
```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T14:32:51.063 1a 12 198a1bf3 00 0328 1d 32f0 0009 f00a f00a f00a 13 0e 40 00 0763 00989680 12c0 0112a880
Loop 2018-11-25 14:32:53.213 1a 12 731249f3 00 0328 1d 32f0 0009 f00a f00a f00a 13 0e 00 00 0763 00960733 12c0 0112a880
```
```
XXXXXXXX PDM  = 00989680 = 10.000.000
XXXXXXXX Loop = 00960733 =  9.832.243 -> 167.757 diff.
```

PDM and Loop same timing start basal schedule XXXXXXXX difference:
```
SSSS Loop = SSSS PDM

XXXXXXXX PDM  = 003d0900 = 4.000.000
XXXXXXXX Loop = 0049217e = 4.792.702 0.792.700 diff.
```


## Other tried start Basal timings
PDM= -1 second Computer time

### A - 8 seconds offset
```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T12:30:27.270 1a 12 6ddc8991 00 02a1 19 3768 0009 f00a f00a f00a 13 0e 40 00 08fb 00895440 12c0 0112a880
Loop 2018-11-25 12:30:38.244 1a 12 564c20bd 00 0259 19 3720 0009 f00a f00a f00a 13 0e 00 00 08fb 0002101b 12c0 0112a880
```

```
SSSS PDM  = 0x3768 = 14184 dec / 8 seconds = 1773 seconds = 29:33 (PDM is 1 second earlier then computer time)
SSSS Loop = 0x3720 = 14112 dec / 8 seconds = 1764 seconds = 29:24 -> 8 seconds earlier then PDM.
```
```
XXXXXXXX PDM  = 00895440 = 9.000.000 (1 second earlier)
XXXXXXXX Loop = 0002101b = 0.135.195 9.135.195 diff?
```

### B - 1,6 second offset

```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T12:56:40.661 1a 12 fecbd4d8 00 0240 19 0640 0001 f00a f00a f00a 13 0e 40 00 08a4 001e8480 12c0 0112a880
Loop 2018-11-25 12:56:39.094 1a 12 e80da64b 00 0260 19 0660 0001 f00a f00a f00a 13 0e 00 00 08a4 0054ce7e 12c0 0112a880
```

```
SSSS PDM  = 0640 = 1600 = 1600 / 8 = 200 3:20
SSSS Loop = 0660 = 1632 = 1632 / 8 = 204 3:24 4 seconds more difference
```
```
XXXXXXXX PDM  = 001e8480 = 2.000.000 same time 
XXXXXXXX Loop = 0054ce7e = 5.557.886 3.557.886 diff.
```

### C - 2,3 seconds offset

```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T13:00:15.308 1a 12 936ccfcf 00 0303 1a 37c8 000a f00a f00a f00a 13 0e 40 00 0898 002dc6c0 12c0 0112a880 
Loop 2018-11-25 13:00:12.949 1a 12 b935d55f 00 0323 1a 37e8 000a f00a f00a f00a 13 0e 00 00 0898 00699e63 12c0 0112a880
```
```
SSSS PDM  = 37c8 = 14280 / 8 = 1785 = 29:45  
SSSS Loop = 37e8 = 14312 / 8 = 1789  = 29:49  4 seconds more difference
```
```
XXXXXXXX PDM  = 002dc6c0 = 3.000.000
XXXXXXXX Loop = 00699e63 = 6.921.827 -> 3.821.827 diff.
```
### D - 2,2 seconds offset
```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T13:22:36.184 1a 12 7b60d722 00 02f9 1a 0df0 0002 f00a f00a f00a 13 0e 40 00 080f 81c26ff3 0f81 c26f8605
Loop 2018-11-25 13:22:33.986 1a 12 b5dda02f 00 020a 1a 0e00 0002 f00a f00a f00a 13 0e 00 00 084d 00f6059e 12c0 0112a880
```
```
SSSS PDM  = 0df0 = 3568 / 8 = 446 =   7:26  
SSSS Loop = 0e00 = 3584 / 8 = 448  =  7:28  2 seconds more difference
```
```
XXXXXXXX PDM  = 81c26ff3 = 2.177.003.507 // Probably an rtlomni recording error: the 81 is part of the YYYY 0f81
XXXXXXXX Loop = 00f6059e =    16.123.294 -> ...not valid PDM recording.
```

### E - 2,2 seconds offset
```
     Time                    1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp 13 LL RR MM NNNN XXXXXXXX YYYY ZZZZZZZZ
PDM  2018-11-25T14:33:06.085 1a 12 51d58c75 00 02b0 1d 3278 0009 f00a f00a f00a 13 0e 40 00 0762 00c65d40 12c0 0112a880
Loop 2018-11-25 14:33:03.868 1a 12 6ea6796d 00 02c8 1d 3290 0009 f00a f00a f00a 13 0e 00 00 0762 00f0ddba 12c0 0112a880
```
```
XXXXXXXX PDM  = 00c65d40 = 13.000.000 
XXXXXXXX Loop = 00f0ddba = 15.785.402 -> 2.785.402 diff.
```