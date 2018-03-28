
The 0x13 command is a follow-on command of 0x1A for Basal schedule.

The generic format of the 0x13 basal schedule follow-on command format is:

13 LL 40 MM NNNN XXXXXXXX YYYYYYYYYYYY ...

* LL = length of command
* 40 = Always this value
* MM = Number of YYYYYYYYYYYY fields in the command
* NNNN = Remaining insulin to deliver for current entry * 200.  i.e. if rate is 0.05U/hr, and there is 14.1 hours left at the current rate, then this field will be 0.05 * 14.1 * 200 = 141 (0x008d)
* XXXXXXXX = almost nonce-like, but have seen repeating values
* YYYYYYYYYYYY = some representation of the schedule; always the same with the same schedule.

Extra YYYYYYYYYYYY fields are added with more entries in the schedule

## Examples

### 0.05 U/hr for 24 hours
```
2018-03-09T21:47:44 130e40 00 0017 01036640 00f015752a00 8269
2018-03-09T21:52:31 130e40 00 0016 055d4a80 00f015752a00 01e3
2018-03-09T22:04:07 130e40 00 0014 06dac2c0 00f015752a00 824b
2018-03-09T22:23:32 130e40 00 0011 01ba8140 00f015752a00 80ac
2018-03-09T22:47:44 130e40 00 000d 0112a880 00f015752a00 0017
2018-03-09T23:13:28 130e40 00 0008 1054e880 00f015752a00 00ec
2018-03-09T23:20:01 130e40 00 0007 0e4e1c00 00f015752a00 80e1
2018-03-24T00:48:35 130e40 00 00e8 13ab6680 00f015752a00 81e6
```

### 3.0U/hr - 24 hours
```
2018-03-10T12:31:07 130e40 00 1aea 001e8480 3840005b8d80 83d1
2018-03-10T22:03:09 130e40 00 0492 000f4240 3840005b8d80 80af
2018-03-10T22:08:03 130e40 00 0461 001e8480 3840005b8d80 8123
2018-03-10T22:27:39 130e40 00 039d 000f4240 3840005b8d80 8347
2018-03-24T00:50:25 130e40 00 3649 002dc6c0 3840005b8d80 83f9
2018-03-24T11:01:12 130e40 00 1e6d 005b8d80 3840005b8d80 024f
2018-03-24T17:44:23 130e40 00 0eae 001e8480 3840005b8d80 0126
2018-03-24T17:48:23 130e40 00 0e86 001e8480 3840005b8d80 017d
2018-03-24T17:54:38 130e40 00 0e47 004c4b40 3840005b8d80 037c
```

### 3.0U/hr for 1 hour, 0.05U/hr for 23 hours
```
2018-03-24T01:24:37 131440 01 00e2 138ce200 0258005b8d80 00e615752a00 808f
2018-03-24T01:34:22 131440 01 00e1 0623a7c0 0258005b8d80 00e615752a00 01df
```

### 0.05U/hr for 1 hour, 3U/hr for 23 hours
```
2018-03-24T01:32:07 131440 01 34a8 003d0900 000a15752a00 35e8005b8d80 027a
```

### 3.0U/hr for 1 hour, 0.1 for 1 hour, 0.05U/hr for 22 hours
```
2018-03-24T09:59:51 131a40 02 008d 00d59f80 0258005b8d80 00140aba9500 00dc15752a00 0168
```

### 3.0U/hr for 1 hour, 0.1 for 1 hour, 0.05U/hr for 21 hours, 3.0U/hr for 1 hour
```
2018-03-24T10:05:42 132040 02 0082 016e3600 0258005b8d80 00140aba9500 00d215752a00 0258005b8d80 0208
```