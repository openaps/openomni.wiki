The 0x16 command is a follow-on command for the
[Command 0x1A Table 1](Command-1A-Table-1) case to set a fixed or percentage temporary basal rate.

Temp basal subcommand Command 0x16 looks quite consistent with a numbering, corresponding with for what is seems the hours and a specific following byte c, 18, a4, 30, 48

The 16 command's data is 8 bytes followed by 6-byte chunks (just one chunk in this case). Each chunk is a word followed by a dword. In this case $0bb8 (= decimal 3000) followed by $000927c0 (decimal 600000).
Note the nice round decimal values in the command.
I've found the code that parses the chunks and puts them into tables Tab9 and Tab11 (presumably for processing elsewhere).


It could be the time when the beep sounds when the temp basal is done?
 
```
0,5hr 1a 0e 673190a4 01 0095 01 3840 000e 000e 16 0e 3c 0000 8c 00c4 2f : 008c = 1.40U
1,0hr 1a 0e 7f48b8b4 01 00a4 02 3840 000e 100e 16 0e 3c 0001 18 00c4 2f : 0118 = 2.80U
1,5hr 1a 0e 2f26136b 01 00b3 03 3840 000e 200e 16 0e 3c 0001 a4 00c4 2f : 01A4 = 4.20U 
2,0hr 1a 0e 41b2d054 01 00c2 04 3840 000e 300e 16 0e 3c 0002 30 00c4 2f : 0230 = 4.6U
3,0hr 1a 0e 5810d610 01 00e0 06 3840 000e 500e 16 0e 3c 0003 48 00c4 2f : 0348 = 8.4U
```


An other example : +5% for 30 minutes / (basal = 0.55)
```
1a 0e 154b8080 01 0083 01 3840 0005 0005 16 0e 00 0000 3901e1db43003901e1db43
CRC16=01d4/01d4#2 PDM 1a(14)->Insulin Schedule:Nonce:154b8080(-1) Type:01 Temp Basal 
#2 PDM 16(14)->Submessage not parsed :16(14) 0000 0039 01e1 db 43 0039 01e1 db 43 : 0039=0.57U -> 0.55+5%

1d2802469000002fbbff CRC16=03fc/03fc
#3 POD 1d(10)->Resp Status:Temp Basal running PODState:Normal running Insulin(total):58.25u PODMsg#2 Insulin not delivered:0.00u Alert:Normal POD Active for 2 days 2 hours 54 minutes 

```