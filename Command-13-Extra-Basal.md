
Looking at:
https://github.com/openaps/openomni/wiki/Enable-Different-Preset-Basal-%28Lytrix%29

The 0x13 command is a subcommand of 0x1A for Temp Basal.

### 0,85 U/h from 0:00-01:00 and 1,5 U/h from 01:00-24:00
```
1a142e9aa5ea0003d9091de800081808f00ff00fd00f 13 1440
```
* '13'
* '1440'

### 1,5 U/h from 0:00-08:00 and 1,0 U/h from 08:00-24:00
```
1a12bef5c42d0002e30518900006f00ff00af00a 13 1440 0006
```

* '13'
* '1440'
* '0006'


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