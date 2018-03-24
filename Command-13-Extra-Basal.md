
The 0x13 command is a follow-on command of 0x1A for Basal schedule.

The generic format of the 0x13 basal schedule follow-on command format is:

13 LL 40 MM NNNN ...

* LL = length of message
* 40 = ?
* MM = ? often, but not always, increases with # of schedule entries
* NNNN = For a basal schedule that is 3.0U/hr for 24 hours, this field is 10 * number of minutes left in the day. It is correlated with rate of delivery (3.0U/hr = 1 tick per minute). It gets smaller for smaller single rates per day, matching 10 * number of ticks left in the day.

## Examples

### 1,0 U/h from 0:00-24:00
```
1a1252fd9e120002430315480003f00af00af00a 
130e4000115600e4e1c012c00112a88003a6
```

### 1,5 U/h from 0:00-24:00
```
1a123728d58b000322052a18000bf00ff00ff00f 
130e4000190d002dc6c01c2000b71b0081f0
```

### 1,5 U/h from 0:00-08:00 and 1,0 U/h from 08:00-24:00
```
1a12bef5c42d0002e30518900006f00ff00af00a 
13144000061e005b8d80096000b71b000c800112a88080b12e012dcc49cc107b5a47db55531e005b8d80096000b71b000c800112a88080b1
```

### 1,5 U/h from 0:00-04:00 and 1,0 U/h from 04:00-24:00
```
1a1437286f0400027b050b600003700ff00af00a700a 
13144000014b003d090004b000b71b000fa00112a8808042
```

### 0,15 U/h from 0:00-04:00 and 1,0 U/h from 04:00-24:00
```
1a14b415a62e00020307372800017801f00af00a700a 
13144000000f0510ff40007807270e000fa00112a880008b14
```

### 0,90 U/h from 0:00-01:00 and 1,0 U/h from 01:00-24:00
```
1a1456b1962e0002ca070bd800021009f00af00ad00a 
131440010fb6000f424000b401312d0011f80112a88080b0
```

### 0,75 U/h from 0:00-01:00 and 1,5 U/h from 01:00-24:00
```
1a14d201e0ce00038a0702c000001807f00ff00fd00f 
131440011778003d09000096016e36001af400b71b0080bb
```

### 0,95 U/h from 0:00-01:00 and 1,5 U/h from 01:00-24:00
```
1a14410f857b00022709281000071809f00af00ad00a 
131440010f20003d090000be01211d2811f80112a8808322
```

### 0,85 U/h from 0:00-01:00 and 1,5 U/h from 01:00-24:00
```
1a142e9aa5ea0003d9091de800081808f00ff00fd00f 
1314400116940089544000aa014320961af400b71b008263
```

## an other Record
```
(0:0)	Command 1a->1a->ee3a1351000182111c70000210049803f8055805d804#14 PDM 1a(22)->[34mInsulin Schedule:Nonce:ee3a1351(-1) Type:00 Basal Duration:11(510 minutes) FiledA:1c70(22.75U) Unit schedules:5/5 
Schedule 0:1004 :  Duration 60min Alternate0 Basal 0.40
Schedule 1:9803 :  Duration 300min Alternate1 Basal 0.35
Schedule 2:f805 :  Duration 480min Alternate1 Basal 0.55
Schedule 3:5805 :  Duration 180min Alternate1 Basal 0.55
Schedule 4:d804 :  Duration 420min Alternate1 Basal 0.45CheckSum:0182/0180 

(0:1)	Command 13->13->4002038c019246e0002d02625a0001810310bcdb04ba01f360e8027602625a00#14 PDM 13(32)-[34mBasal Extra Type:02 Bolus  CheckSum:9246/01cb Duration:e0(6720 minutes) 
002d02625a00
01810310bcdb
04ba01f360e8
027602625a00

```

```
4002 01db 01cd ecc8 002d 0262 5a00 01b8 02ae a540 04ba 01f3 60e8 0276 0262 5a00
```
* '400' Insulin Type




## Status when injection is ok:
```
40800037009f00a580b5009b00a 13 6020 4930 4840 a2cd ca36 1ed6 a8
40800037009f00a580b5009b00a 13 6006 a662 83ff 53b6 992f da66 98
```
