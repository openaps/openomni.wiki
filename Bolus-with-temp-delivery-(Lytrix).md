```
"2017-12-27T22:50:48.279311 ID1:1f05e708 PTYPE:PDM SEQ:19 ID2:1f05e708 B9:18 BLEN:3 BODY:0e0100814d CRC:62", 
"2017-12-27T22:50:48.405218 ID1:1f05e708 PTYPE:POD SEQ:20 ID2:1f05e708 B9:1c BLEN:10 BODY:1d18040b1075003053ff80fc CRC:15", 
"2017-12-27T22:50:48.409955 ID1:1f05e708 PTYPE:ACK SEQ:21 ID2:00000000 CRC:56", 
"2017-12-27T22:50:48.800266 ID1:1f05e708 PTYPE:PDM SEQ:22 ID2:1f05e708 B9:20 BLEN:39 BODY:1a1601e475cb02012907028000280028100d000e100d000e17 CRC:89", 
"2017-12-27T22:50:49.330686 ID1:1f05e708 PTYPE:CON SEQ:24 CON:0d3c019000030d40032000cdfe6002be CRC:df", 
"2017-12-27T22:50:49.401773 ID1:1f05e708 PTYPE:POD SEQ:25 ID2:1f05e708 B9:24 BLEN:10 BODY:1d58040b4078003053ff0065 CRC:8d",  
"2017-12-27T22:50:49.781228 ID1:1f05e708 PTYPE:ACK SEQ:26 ID2:00000000 CRC:66"
```

# Temp bolus

2,0 Units immediate, 4,0 Units over 4 hours

```
1a 16 01e475cb 02 0129 07 0280 0028 0028 100d 000e 100d 000e 17
```
* `1a` Insulin Schedule
* `16` length of bytes
* `01e475cb` Nonce
* `02` Bolus type
* `0129` Checksum
* `07` Duration (7x30min.= 3 hr + 30min direct bolus)
* `0280` Field A 
* `0028` UnitRate
* `0028` (0=1x)(0=1x)(28=40) 1x1x40x0,05 = 2,0  immediate
* `100d` (1=2x)(0=1x)(0d=13) 2x1x13x0,05 = 0,75 30 minutes
*                                          0,75 30 minutes
* `000e` (0=1x)(0=1x)(0e=14) 1x1x14x0,05 = 0,70 30 minutes
* `100d` (1=2x)(0=1x)(0d=13) 2x1x13x0,05 = 0,75 30 minutes
*                                          0,75 30 minutes
* `000e` (0=1x)(0=1x)(0e=14) 1x1x14x0,05 = 0,70 30 minutes 
*                                          4,0  over 4 hours
* '17' next command

3 hr = 6 x 30 minutes
4 units/6 = 0,66667 units
0,05 per unit = 0,6667/0,05 = 13,33 = 0d