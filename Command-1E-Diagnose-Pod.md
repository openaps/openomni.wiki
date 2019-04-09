# 0x1E Diagnose Pod Command

Command 0x1E is a reminder configuration and also tests the alarms from the Pod.

On the PDM you issue this command by going to:
 * settings->system settings->signals/reminders->confirmation reminder on PDM
 * settings->system settings->signals/reminders->program reminder
 * settings->diagnostic->check alarms

The $1e Diagnose Pod Command has the following format:

```
1e 04 AABBCCDD
```
 * `1e` (1 byte): mtype of Diagnose Pod Command is $1e
 * `04` (1 byte): length (fixed)
 * `AABBCCDD` (4 bytes)

The lower 4 bits of `AA` are the type of beep:
 * `02` : BipBeep BipBeep  BipBeep BipBeep
 * `0e` : Beeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeep  
 * `0f` : Beep Beep (on PDM)

The `BB` byte corresponds to the `BO` Beep-Options-byte & ~0x80 (i.e., `0crrrrrr`)
in the [[$13 Basal Schedule|Command-13-Extra-Basal]] subcommand.

The `CC` byte corresponds to the `BO` Beep-Options-byte & ~0x80 (i.e., `0crrrrrr`)
in the [[$16 Temp Basal|Command-16-Temp-Basal]] subcommand.

The `DD` byte corresponds to the `BO` Beep-Option-byte & ~0x80 (i.e., `0crrrrrr`)
in the [[$17 Bolus Extra|Command-17-Bolus-extra]] subcommand.


### Some observed value are:

* `1e 04 02407c7c`
* `1e 04 0e407c7c`
* `1e 04 02404040` Test replace pod sound (beep beep beep beep)
* `1e 04 0e404040` Test faulty pod (beeeeeeeep)
* `1e 04 0f404040` Confirmation reminder on PDM on
* `1e 04 0f400000` Confirmation reminder on PDM off
* `1e 04 0f403c3c` Program reminder on
* `1e 04 0f400000` Program reminder off

## Program reminder on/off with new pod
```
1e 04 0f400000  // off
1e 04 0f403c3c  // on
```

### Confirmation reminder
Off
```
2018-06-18T01:09:32.643711 ID1:1f05e70a PTYPE:PDM SEQ:04 ID2:1f05e70a B9:20 BLEN:6 BODY:1e040f40000003e2 CRC:e2
2018-06-18T01:09:32.763665 ID1:1f05e70a PTYPE:POD SEQ:05 ID2:1f05e70a B9:24 BLEN:10 BODY:1d18002d40000018abff8303 CRC:c9
2018-06-18T01:09:32.764450 ID1:1f05e70a PTYPE:ACK SEQ:06 ID2:00000000 CRC:90
```
On
```
2018-06-18T01:09:58.385109 ID1:1f05e70a PTYPE:PDM SEQ:07 ID2:1f05e70a B9:28 BLEN:6 BODY:1e040f404040803a CRC:e1
2018-06-18T01:09:58.659311 ID1:1f05e70a PTYPE:PDM SEQ:07 ID2:1f05e70a B9:28 BLEN:6 BODY:1e040f404040803a CRC:e1
2018-06-18T01:09:58.775562 ID1:1f05e70a PTYPE:POD SEQ:08 ID2:1f05e70a B9:2c BLEN:10 BODY:1d18002d50000018afff00f3 CRC:e9
2018-06-18T01:09:58.775901 ID1:1f05e70a PTYPE:ACK SEQ:09 ID2:00000000 CRC:a0
```


### Program reminder
Off
```
2018-06-16T23:01:35.550877 ID1:1f05e70a PTYPE:PDM SEQ:17 ID2:1f05e70a B9:10 BLEN:6 BODY:1e040f40000081ed CRC:ec
2018-06-16T23:05:43.660183 ID1:1f05e70a PTYPE:PDM SEQ:23 ID2:1f05e70a B9:20 BLEN:6 BODY:1e040f40000003e2 CRC:5b
2018-06-16T23:01:35.620822 ID1:1f05e70a PTYPE:POD SEQ:18 ID2:1f05e70a B9:14 BLEN:10 BODY:1d1800212000000027ff8315 CRC:28
2018-06-16T23:05:43.726745 ID1:1f05e70a PTYPE:POD SEQ:24 ID2:1f05e70a B9:24 BLEN:10 BODY:1d1800214000000037ff03ba CRC:88
```
On
```
2018-06-16T23:03:58.197667 ID1:1f05e70a PTYPE:PDM SEQ:20 ID2:1f05e70a B9:18 BLEN:6 BODY:1e040f403c3c0386 CRC:1a
2018-06-16T23:06:29.653897 ID1:1f05e70a PTYPE:PDM SEQ:26 ID2:1f05e70a B9:28 BLEN:6 BODY:1e040f403c3c8189 CRC:1e
2018-06-16T23:03:58.267884 ID1:1f05e70a PTYPE:POD SEQ:21 ID2:1f05e70a B9:1c BLEN:10 BODY:1d1800213000000033ff012f CRC:0b
2018-06-16T23:06:29.773413 ID1:1f05e70a PTYPE:POD SEQ:27 ID2:1f05e70a B9:2c BLEN:10 BODY:1d180021500000003bff8060 CRC:96
```

### Confirmation reminder off
```
2018-06-16T23:09:39.238951 ID1:1f05e70a PTYPE:PDM SEQ:10 ID2:1f05e70a B9:08 BLEN:6 BODY:1e040f4040408241 CRC:52
2018-06-16T23:09:39.308667 ID1:1f05e70a PTYPE:POD SEQ:11 ID2:1f05e70a B9:0c BLEN:10 BODY:1d1800211000000047ff0306 CRC:9b
```


## Test alarms
### Replace sound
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
### Flatline sound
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

## Restrictions

This command can only be used when the current [[Pod Progress State]] is between 3 and 12.
