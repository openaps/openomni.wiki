The 0x16 command is a follow-on command for the
[Command 0x1A Table 1](Command-1A-Table-1) case to set a fixed or percentage temporary basal rate.

```
16 0e 3c 00 AAAA 00c4 2f
```

Temp basal subcommand 0x16 looks quite consistent with a numbering, corresponding with for what is seems the hours and a specific following byte c, 18, a4, 30, 48

The 16 command's data is 8 bytes followed by 6-byte chunks (just one chunk in this case). Each chunk is a word followed by a dword. In this case $0bb8 (= decimal 3000) followed by $000927c0 (decimal 600000).
Note the nice round decimal values in the command.
I've found the code that parses the chunks and puts them into tables Tab9 and Tab11 (presumably for processing elsewhere).

It could be the time when the beep sounds when the temp basal is done?
 
```
       16 0e 3c 00 AAAA 00c4 2f
0,5hr: 16 0e 3c 00 008c 00c4 2f : 008c = 1.40U
1,0hr: 16 0e 3c 00 0118 00c4 2f : 0118 = 2.80U
1,5hr: 16 0e 3c 00 01a4 00c4 2f : 01A4 = 4.20U 
2,0hr: 16 0e 3c 00 0230 00c4 2f : 0230 = 4.6U
3,0hr: 16 0e 3c 00 0348 00c4 2f : 0348 = 8.4U
```


An other example : +5% for 30 minutes / (basal = 0.55)
```
1a 0e 154b8080 01 0083 01 3840 0005 0005 16 0e 00 0000 3901e1db43003901e1db43
CRC16=01d4/01d4#2 PDM 1a(14)->Insulin Schedule:Nonce:154b8080(-1) Type:01 Temp Basal 
#2 PDM 16(14)->Submessage not parsed :16(14) 0000 0039 01e1 db 43 0039 01e1 db 43 : 0039=0.57U -> 0.55+5%

1d2802469000002fbbff CRC16=03fc/03fc
#3 POD 1d(10)->Resp Status:Temp Basal running PODState:Normal running Insulin(total):58.25u PODMsg#2 Insulin not delivered:0.00u Alert:Normal POD Active for 2 days 2 hours 54 minutes 

```

## Examples
30U/H for 0.5 hrs:
```
16 0e 7c 00 0bb8 0009 27 c00bb8000927c0001e 
```

0.05U/H for 0.5 hrs:
```
16 0e 7c 00 0005 1575 2a 00000515752a00000b 
16 0e 7c 00 0005 1575 2a 00000515752a00819e 
16 0e 7c 00 0005 1575 2a 00000515752a00828e 
```

1.10U/H for 1.5 hours:
```
16 0e 7c 00 014a 00f9 b0 74014a00f9b0740175 
16 0e 7c 00 014a 00f9 b0 74014a00f9b0740096 (repeat)
```

1.0U/H for 0.5 hours:
```
16 0e 3c 0000 64 0112 a8 8000640112a88083e7
16 0e 3c 0000 64 0112 a8 8000640112a88083e7 
16 0e 3c 0000 64 0112 a8 8000640112a88083e7 
16 0e 3c 0000 64 0112 a8 8000640112a88083e7 
```

0.5H examples:
```
16 0e 3c 00 008c 00c4 2f (1,40U/H) 008c = 140
16 0e 3c 00 0046 0188 5e (0.7U/H)
16 0e 3c 00 0046 0188 5e (0.7U/H new pod)
16 0e 3c 00 0064 0112 a8 (1.0U/H)
```

1H examples:
```
16 0e 3c 00 0118 00c4 2f (1,40U/H)
16 0e 3c 00 00c8 0112 a8 (1,00U/H)
```

1.5H examples:
```
16 0e 3c 00 01a4 00c4 2f (1,40U/H) 
16 0e 3c 00 01c2 00b7 1b (1,50U/H)
```

2H example:
```
16 0e 3c 0002 30 00c4 2f (1,40U/H)
```

2.5H example:
```
16 0e 3c 0002 bc 00c4 2f (1,40U/H)
```

3H examples:
```
16 0e 3c 0003 48 00c4 2f (1,40U/H)
16 0e 3c 0003 48 00c4 2f (1,40U/H) with new pod
```

3.5H example:
```
16 0e 3c 0003 d4 00c4 2f (1,40U/H)
```

4H example:
```
16 0e 3c 0004 60 00c4 2f (1,40U/H)
```
