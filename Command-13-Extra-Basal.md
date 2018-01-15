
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

#14 PDM 1a(24)->Insulin Schedule:Nonce:742c3a4d(-1) Type:00 Basal CheckSum:01df/071a Duration:19(750 minutes) FiledA:23b8 Unit schedules:6/6 


Schedule 0:b004 :  Duration 360min Alternate0 Basal 0.40

Schedule 1:0006 :  Duration 30min Alternate0 Basal 0.60

Schedule 2:f805 :  Duration 480min Alternate1 Basal 0.55

Schedule 3:4805 :  Duration 150min Alternate1 Basal 0.55

Schedule 4:0005 :  Duration 30min Alternate0 Basal 0.50

Schedule 5:c804 :  Duration 390min Alternate1 Basal 0.45

Min total=1440

Raw= 742c3a4d0001df1923b80003b0040006f80548050005c804
#14 PDM 13(32)->Basal Extra Type:02 Bolus  

Raw= 400201db01cdecc8002d02625a0001b802aea54004ba01f360e8027602625a00

```
4002 01db 01cd ecc8 002d 0262 5a00 01b8 02ae a540 04ba 01f3 60e8 0276 0262 5a00
```
* '400' Insulin Type
* '1D' Length of message

## Status when injection is ok:
```
1f05e70ba71f05e70ba8401a1679478aa90001fb01140800037009f00a580b5009b00a 13 6020 4930 4840 a2cd ca36 1ed6 a8
1f05e70ba71f05e70ba8401a1679478aa90001fb01140800037009f00a580b5009b00a 13 6006 a662 83ff 53b6 992f da66 98
```