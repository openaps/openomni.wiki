```
17 0d 3c 0190 0003 0d40
```
The PDM sends message 0x17 to the POD after the insulin schedule 0x1A message. Unlike 0x1A, this command is not repeated, so presumably, this message either contains non-vital information or is duplicated in part in the 0x1A message. This command comes in a short form and a long form. The short form is used for immediate bolus and its purpose is unknown. The long form is used for combo bolus and presumably will contain details on the immediate and delayed bolus portion.

Command format:

* byte `17`: The mtype.
* byte: `0D` or `10`. The length for the short form or long form. (Short form is used for immediate bolus, and long for combo bolus.)
* byte `3C` or `7C`: 3C looks like sync word, 7C is unknown
* dword `0190`: Checksum? It Gives a 10x UnitRate x 0,05
* 00 03 0D 40 00 00 00 00 00 00: (short form) unknown, but this bitstream appears for all immediate boluses
* dword: unknown

## Immediate boluses examples
### 2.0 Unit on different times:
```
1a 0e 0b9da677 02 00d3 01 0280 0028 0028 17 0d 3c 0190 0003 0d40
1a 0e a467bb37 02 00d3 01 0280 0028 0028 17 0d 3c 0190 0003 0d40
1a 0e 30bfc04b 02 00d3 01 0280 0028 0028 17 0d 3c 0190 0003 0d40
1a 0e bca175cb 02 00d3 01 0280 0028 0028 17 0d 3c 0190 0003 0d40
```
0190 = 400 x 0,05 = 20 (= same sort of checksum used for 0140 which is also 10xUnitRate)

### 1.0 Unit
```
1a 0e 5c9c201d 02 006a 01 0140 0014 0014 17 0d 3c 00c8 0003 0d40
```
00c8 = 200 x 0,05 = 10 
### 0.5 Unit
```
1a 0e 83705d7b 02 00b5 01 00a0 000a 000a 17 0d 3c 0064 0003 0d40
```
0064 = 100 decimal


## More examples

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