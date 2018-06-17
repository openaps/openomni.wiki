Command 1E is a diagnose command: check alarm from the POD. It has the following format:

```
1e 04 AABBCCDD
```
 * `1e` (1 byte): mtype
 * `04` (1 byte): length (fixed)
 * `AABBCCDD` (4 bytes), some observed value are $02407c7c or $0e407c7c

The last 4 bits of `AA` seems to be type of alarm:
 * 2 : Beeeeep Beep Beeeeep Beep
 * E : Beeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeep  


The `BB` byte corresponds to `RR` Reminder byte in the [$13 Basal Schedule](Command-13-Extra-Basal) command.

The `CC` byte corresponds to `RR` Reminder byte in the [$16 Temp Basal](Command-16-Temp-Basal) command.

The `DD` byte corresponds to `RR` Reminder byte in the [$17 Bolus Extra](Command-17-Bolus-extra) command.

# Test alarms
## Replace sound
```
2018-06-16T23:13:47.371034 ID1:1f05e70a PTYPE:PDM SEQ:26 ID2:1f05e70a B9:28 BLEN:6 BODY:1e040240404001ea CRC:03
2018-06-16T23:13:47.492896 ID1:1f05e70a PTYPE:POD SEQ:27 ID2:1f05e70a B9:2c BLEN:10 BODY:1d0800215000000057ff00aa CRC:12
2018-06-16T23:13:47.493569 ID1:1f05e70a PTYPE:ACK SEQ:28 ID2:1f05e70a CRC:14
```
```
2018-06-16T23:13:47.371034 ID1:1f05e70a PTYPE:PDM SEQ:26 ID2:1f05e70a B9:28 BLEN:6 BODY:1e040240404001ea CRC:03
2018-06-16T23:13:47.492896 ID1:1f05e70a PTYPE:POD SEQ:27 ID2:1f05e70a B9:2c BLEN:10 BODY:1d0800215000000057ff00aa CRC:12
2018-06-16T23:13:47.493569 ID1:1f05e70a PTYPE:ACK SEQ:28 ID2:1f05e70a CRC:14
```
## Flatline sound
```
2018-06-16T23:12:03.155785 ID1:1f05e70a PTYPE:PDM SEQ:23 ID2:1f05e70a B9:20 BLEN:6 BODY:1e040e40404000f8 CRC:16
2018-06-16T23:12:03.190095 ID1:1f05e70a PTYPE:POD SEQ:24 ID2:1f05e70a B9:24 BLEN:10 BODY:1d0800214000000053ff835a CRC:6a
2018-06-16T23:12:03.207168 ID1:1f05e70a PTYPE:ACK SEQ:25 ID2:1f05e70a CRC:f9
```
```
2018-06-16T23:13:49.810934 ID1:1f05e70a PTYPE:PDM SEQ:29 ID2:1f05e70a B9:30 BLEN:6 BODY:1e040e404040808c CRC:a7
2018-06-16T23:13:50.138448 ID1:1f05e70a PTYPE:PDM SEQ:29 ID2:1f05e70a B9:30 BLEN:6 BODY:1e040e404040808c CRC:a7
2018-06-16T23:13:50.204532 ID1:1f05e70a PTYPE:POD SEQ:30 ID2:1f05e70a B9:34 BLEN:10 BODY:1d080021600000005bff01cb CRC:56
```