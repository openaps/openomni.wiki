# Percent Temporary Basal Rates

A percent temporary basal rate on a PDM is implemented as a
$1A command with `TableNum` of 1 for temporary basal.
Unlike with a fixed rate temporary basal,
for a percent temporary basal rate the PDM
calculates a new replacement temporary insulin schedule table based on:
* The requested percentage decrease or increase
* The requested duration of the temporary basal rate
* The current basal pattern
* The current time of day

The PDM sends this new temporary replacement insulin schedule
to override the default basal pattern in effect using
the generic $1A command for a temporary basal rate.


## Basal Programming
The PDM insulin schedule delivered for a percentage temporary basal
is based on the basal Programming in effect and the time of the request,
so it is important to document the basal program for any percent temp basal testing.
The basal program that was active
for all of the following percent temp basal examples is
1.0 U/h at midnight, 1.1 U/h at 1 am, etc to 3.2 U/h at 11 pm.
This generates an internal 48 entry insulin schedule table of:
```
[$0a $0a] at 12 am (10 ticks per each half hour or 20 x 0.05U = 1.0U in 1 hour)
[$0b $0b] at 1 am (11 ticks per each half hour or 22 x 0.05U = 1.1U in 1 hour)
[$0c $0c] at 2 am (12 ticks per each half hour or 24 x 0.05U = 1.2U in 1 hour)
...
[$1f $1f] at 9 pm (31 ticks per each half hour or 62 x 0.05U = 3.1U in 1 hour)
[$20 $20] at 10 pm (32 ticks per each half hour or 64 x 0.05U = 3.2U in 1 hour)
[$21 $21] at 11 pm (33 ticks per each half hour or 66 x 0.05U = 3.3U in 1 hour)
```
When looking at the following examples,
the tick count of interest in the insulin schedule table is the
starting hour *HH* x 2
(since each internal insulin schedule table entry describes one half hour),
and the base tick count for hour *HH* for this Nth will be $a + *HH*.
Thus for 2 am,
the base 3rd entry value is $a + *2* = $c
while for 10 pm (*HH* = 21 decimal or 0x15),
the base 42nd entry value is $a + $15 = $1F.

## Temporary Basal Timing Considerations  
Generally times temporary boluses will not be issued
on exact half hour boundaries,
so the PDM will need to account for insulin already delivered
in the first half hour segment that the temp bolus starts
and for the last half hour segment that the temp basal ends in
when constructing a new temporary insulin schedule for the pod.
In the examples below
'**x**' represents the # of ticks delivered before
the start of the temp basal interval in the first half hour segment and
'**y**' represents the # of ticks that would normally would have been
delivered within the final half hour segment that the temp basal interval ends in.


### Example +20% temp basal for 1.0 hour run at 12:01 am
```
1a 10 01ec4830 01 00f1 03 3298 000a 100c 0002  16...
```
In this example two *InsulinScheduleElements* of `100c` and `0002`
generate a 3 entry (*Duration* = `03`) insulin schedule table of [$c $c 2].
Since this command was run at 12:01 am,
*HH* = 0 and the normal 0th entry value will be $a + 0 = $a.
```
                                       Number of 0.05U ticks
                                  Original                +20%
00: 00:01-00:29                 $a-x = 10-x            $c-x = 12-x
01: 00:30-00:59                   $a = 10                $c = 12
02: 01:00-01:00                      y                      2
Total ticks in 1.0 hour           20-x+y                  26-x
```
If x = y = 2 in this example,
(i.e., 2 ticks would normally have been delivered at 00:00 and at 01:00),
then a total of 20 ticks would have been delivered without the temp basal
and a total of 24 ticks would have been delivered during the
1 hour temp basal interval starting at 12:01 am.
20 ticks x 120% = 24 ticks which is exactly what would be delivered.


### Example -20% temp basal for 1.0 hour run at 12:01 am
```
1a 10 4bb101b6 01 0131 03 36e0 0007 1008 0001  16...
```
In this example the two *InsulinScheduleElements* values of `1008` and `0001`
generates a 3 entry (*Duration* = `03`) insulin schedule table of [8 8 1].
Since this command was run at 12:01 am,
*HH* = 0 and the normal 0th entry value will be $a + 0 = $a.
```
                                       Number of 0.05U ticks
                                  Original                -20%
00: 00:01-00:29                 $a-x = 10-x                8-x
01: 00:30-00:59                   $a = 10                   8
02: 01:00-01:00                      y                      2
Total ticks in 1.0 hour:          20-x+y                  18-x
```
In this example with x = y = 2,
a total of 20 ticks and 16 ticks would have been delivered
without and with this 1 hour temp basal period which is
exactly a -20% change as requested.


### Example +20% temp basal for 2.5 hours run at 8:02 am
```
1a 14 90ee6b15 01 00f1 06 3530 0014 1815 1816 0018 0002  16...
```
In this example the four *InsulinScheduleElements* of
`1815`, `1816`, `0018` and `0002`
generate a six entry (*Duration* = `06`)
insulin schedule table of [$15 $16 $16 $17 $18 2].
Since this command was run at 8:02 am,
*HH* = 8 and the base 16th entry value will be $a + 8 = $12 or 18 decimal.
```
                                       Number of 0.05U ticks
                                  Original                +20%
16: 08:02-08:29                  $12 = 18-x             $15 = 21-x
17: 08:30-08:59                  $12 = 18               $16 = 22
18: 09:00-09:29                  $13 = 19               $16 = 22
19: 09:30-09:59                  $13 = 19               $17 = 23
20: 10:00-10:29                  $14 = 20               $18 = 24
21: 10:30-10:31                      y                      2
Total ticks in 2.5 hours:         94-x+y                  114-x
```
In this example with x = y = 2,
for the 2.5 hour temp basal interval starting at 8:02 am,
a total of 94 ticks would have been delivered without the temp basal
and a total of 112 ticks would have been delivered with the temp basal
and 94 ticks x 120% = 112.8 ticks.
Instead of rounding to the nearest tick value
(for an effective basal rate change of (113/94)-1 = +20.2%),
the Insulet software rounded down to nearest whole tick value
for an effective basal rate change of (112/94)-1 = +19.1%.
This is closest the pod can deliver with its fixed
half hour based insulin scheduling using 0.05U ticks
without exceeding the requested delivery rate.



### Example -20% temp basal for 2.5 hours run at 8:05 am
```
1a 14 fc929c7b 01 0155 06 2ec8 000c 100e 100f 0010 0003  16...
```
In this example the four *InsulinScheduleElements* of
`100e`, `100f`, `0010` and `0003`
generate a six entry (*Duration* = `06`)
insulin schedule table of [$e $e $f $f $10 $3].
Since this command was run at 8:05 am,
*HH* = 8 and the base 16th entry value will be $0a + 8 = $12 or 18 decimal.
```
                                       Number of 0.05U ticks
                                  Original                -20%
16: 08:05-08:29                  $12 = 18-x             $0e = 14-x
17: 08:30-08:59                  $12 = 18               $0e = 14
18: 09:00-09:29                  $13 = 19               $0f = 15
19: 09:30-09:59                  $13 = 19               $0f = 15
20: 10:00-10:29                  $14 = 20               $10 = 16
21: 10:30-10:34                      y                      3
Total ticks in 2.5 hours:         94-x+y                   77-x
```
With x = y = 2 a total of 75 ticks will be delivered during the
2.5 hour temp basal interval starting at 8:05 am and
94 ticks x 80% = 75.2 ticks.
These values give an effective basal rate change of (75/94) = 1 = -20.2%.

Interestingly the 3 tick delivery in the last half hour segment for the -20% rate
is actually a higher value than the 2 tick delivery
for this same segment for the +20% rate!
This could be due to a couple of different factors:

* The small difference of 8:02 am and 8:05 am in the two test example test runs
perhaps meant that an extra tick might be needed due to the extra 3 minutes
between 10:32 am & 10:34 am. In this case, x = 2 & y = 3.

* Using 3 ticks for the last segment makes 75 total ticks which
is the whole closest value less than the targets 75.2 ticks
while if only 2 ticks were used for this last segment the effective
basal rate would be further from the target and result in
an effective basal rates of (74/94 - 1) = -21.3%.



### Example +20% temp basal for 5.0 hours run at 9:01 pm
```
1a 18 a1259057 01 0233 0b 34b8 0022 1825 1026 1028 100c 100d 0001  16...
```
In this example the six *InsulinScheduleElements* of
`1825`, `1026` `1028`, `100c`, `100d` and `0001`
generate an eleven entry (*Duration* = `0b`)
insulin schedule table of [$25 $26 $26 $26 $28 $28 $c $c $d $d $1].
Since this command was run at 9:01 pm,
*HH* = 21 and the base 42th entry value will be 10 + 21 = 31 decimal or $1f.
Since this temp basal starts at 9:01 am and lasts for 5 hours,
it crosses 6 different basal rates and also crosses a 24-hour boundary.
```
                                       Number of 0.05U ticks
                                  Original                +20%
42: 21:01-21:29                  $1f = 31-x             $25 = 37-x
43: 21:30-21:59                  $1f = 31               $26 = 38
44: 22:00-22:29                  $20 = 32               $26 = 38
45: 22:30-22:59                  $20 = 32               $26 = 38
46: 23:00-23:29                  $21 = 33               $28 = 40
47: 23:30-23:59                  $21 = 33               $28 = 40
00: 00:00-00:29                  $0a = 10               $0c = 12
01: 00:30-00:59                  $0a = 10               $0c = 12
02: 01:00-01:29                  $0b = 11               $0d = 13
03: 01:30-01:59                  $0b = 11               $0d = 13
04: 02:00-02:00                      y                      1
Total ticks in 5.0 hours:        234-x+y                  282-x
```
If x = y = 1, then the ticks totals would be 234 and 281 for an
effective basal rate change of (281/234) - 1 = +20.0%


### Example -20% temp basal for 5.0 hours run at 9:03 pm
```
1a 1c 9c7dbf58 01 019d 0b 3190 0015 1818 001a 0019 001b 001a 1008 1009 0001  16...
```
In this example eight *InsulinScheduleElements* of
`1818`, `001a`, `0019`, `001b` `001a`, `1008`, `1009` and `0001` are specified
which generates an eleven entry (*Duration* = `0b`)
insulin schedule table of [$18 $19 $1a $19 $1b $1a $8 $8 $9 $9 $1].
```
                                       Number of 0.05U ticks
                                  Original                -20%
42: 21:03-21:29                  $1f = 31-x             $18 = 24-x
43: 21:30-21:59                  $1f = 31               $19 = 25
44: 22:00-22:29                  $20 = 32               $1a = 26
45: 22:30-22:59                  $20 = 32               $19 = 25
46: 23:00-23:29                  $21 = 33               $1b = 27
47: 23:30-23:59                  $21 = 33               $1a = 26
00: 00:00-00:29                  $0a = 10                   8
01: 00:30-00:59                  $0a = 10                   8
02: 01:00-01:29                  $0b = 11                   9
03: 01:30-01:59                  $0b = 11                   9
04: 02:00-02:02                      y                      1
Total ticks in 5.0 hours:        234-x+y                  188-x
```
If x = 2 and y = 1 as in the +20% for 5 hours at 9:01 pm above example,
then the normal and temp basal tick totals would be 235 and 186 respectively
for an effective basal rate change of 186/235 - 1 = -20.8%.


## Detailed Packet Information

Packet information detail for percent temporary basal runs taken from @paul's
postings on the Slack \#capture-packets channel on March 21, 2018.

```
12:01 a.m.  Temp basal: +20% for 1 hour:
1f152a2ea91f152a2e20281a1001ec48300100f1033298000a100c000216147c0000e400d90ac29ef29c30da52f0512b47
2018-03-21T20:28:55.562798 ID1:1f152a2e PTYPE:PDM SEQ:09 ID2:1f152a2e B9:20 BLEN:40 BODY:1a1001ec48300100f1033298000a100c000216147c0000e400 CRC:d9
1f152a2e4a1f152a2e10123ab3e032613175188f0d2a5afd0592c80827e75f342c571102174aca48895869cfeb31ad0369
2018-03-21T20:28:55.638244 ID1:1f152a2e PTYPE:ACK SEQ:10 ID2:1f152a2e CRC:10
1f152a2e8bd59f8000f000e4e1c0000d00d4730481f15d
2018-03-21T20:28:55.821563 ID1:1f152a2e PTYPE:CON SEQ:11 CON:d59f8000f000e4e1c0000d00d4730481f1 CRC:5d
1f152a2eec1f152a2e240a1d280021c00000008fff03060a029984cd673263a0406013284428d807aec3c85e5e46f47721
2018-03-21T20:28:55.903406 ID1:1f152a2e PTYPE:POD SEQ:12 ID2:1f152a2e B9:24 BLEN:10 BODY:1d280021c00000008fff0306 CRC:0a
1f152a2e8bd59f8000f000e4e1c0000d00d4730481f15d
2018-03-21T20:28:55.904397 ID1:1f152a2e PTYPE:CON SEQ:11 CON:d59f8000f000e4e1c0000d00d4730481f1 CRC:5d
1f152a2eec1f152a2e240a1d280021c00000008fff03060a0a4dbcae433f07add8c9ad5650947b00e407d0ca8ac0275395
2018-03-21T20:28:56.040733 ID1:1f152a2e PTYPE:POD SEQ:12 ID2:1f152a2e B9:24 BLEN:10 BODY:1d280021c00000008fff0306 CRC:0a
1f152a2eec1f152a2e240a1d280021c00000008fff03060a028f569e9340666c56b212eca7bdb57035cbfa20a5c49b1a60
2018-03-21T20:28:56.167267 ID1:1f152a2e PTYPE:POD SEQ:12 ID2:1f152a2e B9:24 BLEN:10 BODY:1d280021c00000008fff0306 CRC:0a
1f152a2eec1f152a2e240a1d280021c00000008fff03060a0a76b4c8881e5d56ed593c457feeccadd0d99163c34e558300
2018-03-21T20:28:56.288948 ID1:1f152a2e PTYPE:POD SEQ:12 ID2:1f152a2e B9:24 BLEN:10 BODY:1d280021c00000008fff0306 CRC:0a
1f152a2e4d1f152a2e3935e94b950a90409e5ccdc77c02e895b70443ac84f9cc9504eb238fc02d9cfa57a6bfc8ae00d949
2018-03-21T20:28:56.289945 ID1:1f152a2e PTYPE:ACK SEQ:13 ID2:1f152a2e CRC:39

12:01 a.m.    Temp basal: -20% for 1 hour
1f152a2ea41f152a2e2c281a104bb101b60101310336e000071008000116147c00009f002e33c56c8561c02ee6e4a17530
2018-03-22T13:01:52.983935 ID1:1f152a2e PTYPE:PDM SEQ:04 ID2:1f152a2e B9:2c BLEN:40 BODY:1a104bb101b60101310336e000071008000116147c00009f00 CRC:2e 1f152a2e451f152a2e2010cf55583e34e3a6ffb726e8bc41c18515b36a5e4c60375442b06f969120284095cf343f25883e
2018-03-22T13:01:53.024306 ID1:1f152a2e PTYPE:ACK SEQ:05 ID2:1f152a2e CRC:20
1f152a2ee71f152a2e300a1d280140d800001017ff80912a114f32d62a519f08ba1452a944384f4241ad888581bfadc611
2018-03-22T13:01:53.283088 ID1:1f152a2e PTYPE:POD SEQ:07 ID2:1f152a2e B9:30 BLEN:10 BODY:1d280140d800001017ff8091 CRC:2a 1f152a2ee71f152a2e300a1d280140d800001017ff80912a12d3a87c225cd468ee5a7e4961982c3eab401d0d388369a3a9
2018-03-22T13:01:53.406260 ID1:1f152a2e PTYPE:POD SEQ:07 ID2:1f152a2e B9:30 BLEN:10 BODY:1d280140d800001017ff8091 CRC:2a 1f152a2e481f152a2ed4210d1e46b41498423616bd9ed70a74bd4915181ded6f78a685604c8fc42f91268b1ac07aa82331
2018-03-22T13:01:53.408091 ID1:1f152a2e PTYPE:ACK SEQ:08 ID2:1f152a2e CRC:d4

8:02 a.m.   Temp basal: +20% for 2.5 hour
1f152a2ebd1f152a2e30381a1490ee6b150100f10635300014181518160018000216207cbd3881a2c770f4f3d12871cddc
2018-03-21T20:40:04.050747 ID1:1f152a2e PTYPE:PDM SEQ:29 ID2:1f152a2e B9:30 BLEN:56 BODY:1a1490ee6b150100f10635300014181518160018000216207c CRC:bd
1f152a2e5e1f152a2ead02e51d8f4204c412e8b84ce5297081653231ec9f1423f16e3aca271418d24ba7d315e01af8760c
2018-03-21T20:40:04.089024 ID1:1f152a2e PTYPE:ACK SEQ:30 ID2:1f152a2e CRC:ad
1f152a2ebf1f152a2e30381a1490ee6b150100f10635300014181518160018000216207cb518aa6cec5ef998339901069d
2018-03-21T20:40:04.436490 ID1:1f152a2e PTYPE:PDM SEQ:31 ID2:1f152a2e B9:30 BLEN:56 BODY:1a1490ee6b150100f10635300014181518160018000216207c CRC:b5
1f152a2e401f152a2ecd110e38eb082279529a2b255d6c365b8d64282589042093ce2fd60bb28a703096e03e424cd0469c
2018-03-21T20:40:04.474520 ID1:1f152a2e PTYPE:ACK SEQ:00 ID2:1f152a2e CRC:cd
1f152a2e810001a5001e847c01b0007f281501c8007876d000f0007270e0000d0073071d7d
2018-03-21T20:40:04.652359 ID1:1f152a2e PTYPE:CON SEQ:01 CON:0001a5001e847c01b0007f281501c8007876d000f0007270e0000d0073071d CRC:7d
1f152a2e421f152a2e090214b9c29a2dc06c3a116d4917ede1edd3e9020ad7ce265e1979578859dfc63c4fa59cb3d4c52e
2018-03-21T20:40:04.724742 ID1:1f152a2e PTYPE:ACK SEQ:02 ID2:1f152a2e CRC:09
1f152a2ee41f152a2e340a1d280022e0000000bbff8018150ee2775301dd92b38f3c5cdabc72d259a75443800f628a633d
2018-03-21T20:40:04.980529 ID1:1f152a2e PTYPE:POD SEQ:04 ID2:1f152a2e B9:34 BLEN:10 BODY:1d280022e0000000bbff8018 CRC:15
1f152a2ee41f152a2e340a1d280022e0000000bbff8018150c4bd18b7c07c2520c9b5dbb6a1f908d928039adeb2a2a1440
2018-03-21T20:40:05.105386 ID1:1f152a2e PTYPE:POD SEQ:04 ID2:1f152a2e B9:34 BLEN:10 BODY:1d280022e0000000bbff8018 CRC:15
1f152a2e451f152a2e20055c0d2893aa1b504aed9aa7b3a2fbf113ac1816ba21b7e501afc3b550a6074722d74d13b5b7c6
2018-03-21T20:40:05.107254 ID1:1f152a2e PTYPE:ACK SEQ:05 ID2:1f152a2e CRC:20

8:05 a.m.   Temp basal: -20% for 2.5 hour
1f152a2ebe1f152a2e28381a14fc929c7b010155062ec8000c100e100f0010000316207c910a708461b4110c4d6179e8ec
2018-03-21T20:43:29.414889 ID1:1f152a2e PTYPE:PDM SEQ:30 ID2:1f152a2e B9:28 BLEN:56 BODY:1a14fc929c7b010155062ec8000c100e100f0010000316207c CRC:91
1f152a2ebe1f152a2e28381a14fc929c7b010155062ec8000c100e100f0010000316207c910962bd96e06450702a672e3e
2018-03-21T20:43:29.759350 ID1:1f152a2e PTYPE:PDM SEQ:30 ID2:1f152a2e B9:28 BLEN:56 BODY:1a14fc929c7b010155062ec8000c100e100f0010000316207c CRC:91
1f152a2e5f1f152a2ecf1c838fa23b150e3a13d96a26c9f7cdd21fcd4e056802b006a295faf0c63442a38dda0b1d06a497
2018-03-21T20:43:29.780022 ID1:1f152a2e PTYPE:ACK SEQ:31 ID2:1f152a2e CRC:cf
1f152a2e800001080090f560012000bebc20013000b4b23900a000aba950001a00b1d2d6c6
2018-03-21T20:43:29.958953 ID1:1f152a2e PTYPE:CON SEQ:00 CON:0001080090f560012000bebc20013000b4b23900a000aba950001a00b1d2d6 CRC:c6
1f152a2e411f152a2eaf0986a8b669718c867fe0e5d93e29cff5fa1bae2c03d65b0a6585f61fcc4e747b682884dc42adea
2018-03-21T20:43:30.035405 ID1:1f152a2e PTYPE:ACK SEQ:01 ID2:1f152a2e CRC:af
1f152a2ee31f152a2e2c0a1d280023d0000000cbff80a55603b162da5e8e71804728735ae6351202281a00064a1112817b
2018-03-21T20:43:30.303173 ID1:1f152a2e PTYPE:POD SEQ:03 ID2:1f152a2e B9:2c BLEN:10 BODY:1d280023d0000000cbff80a5 CRC:56
1f152a2ee31f152a2e2c0a1d280023d0000000cbff80a5560a0f2d90730fd0240da4a194c21af859483e7c01f7fcc79e8d
2018-03-21T20:43:30.429019 ID1:1f152a2e PTYPE:POD SEQ:03 ID2:1f152a2e B9:2c BLEN:10 BODY:1d280023d0000000cbff80a5 CRC:56
1f152a2e441f152a2e423cafa67166427d82a49e63265fd2ef296e5e9f5f140e186eac483c96ab4ff32d96c20aa73db4cc
2018-03-21T20:43:30.430055 ID1:1f152a2e PTYPE:ACK SEQ:04 ID2:1f152a2e CRC:42

9:01 p.m.   Temp basal: +20% for 5 hours
1f152a2ebb1f152a2e00481a18a12590570102330b34b80022182510261028100c100d00371f8b2f6e3864b53fb60db24d
2018-03-21T20:50:13.891762 ID1:1f152a2e PTYPE:PDM SEQ:27 ID2:1f152a2e B9:00 BLEN:72 BODY:1a18a12590570102330b34b80022182510261028100c100d00 CRC:37
1f152a2ebb1f152a2e00481a18a12590570102330b34b80022182510261028100c100d00371de9b4b45ffa44f4da55a7fe
2018-03-21T20:50:14.232909 ID1:1f152a2e PTYPE:PDM SEQ:27 ID2:1f152a2e B9:00 BLEN:72 BODY:1a18a12590570102330b34b80022182510261028100c100d00 CRC:37
1f152a2e5c1f152a2e691add40c94426215836a598e85550afc1b3b01824aff055cee929b27272b2581142e33047936381
2018-03-21T20:50:14.235048 ID1:1f152a2e PTYPE:ACK SEQ:28 ID2:1f152a2e CRC:69
1f152a2e9d01162c7c0002d1002fbeb802e80049d53503000047868c031800455bae00f0d7
2018-03-21T20:50:14.416863 ID1:1f152a2e PTYPE:CON SEQ:29 CON:01162c7c0002d1002fbeb802e80049d53503000047868c031800455bae00f0 CRC:d7
1f152a2e5e1f152a2ead003646760f466cdcb99e202ba6712a82ca156a4b41702a25740d7b5c707b03a8c66d68c682395a
2018-03-21T20:50:14.494756 ID1:1f152a2e PTYPE:ACK SEQ:30 ID2:1f152a2e CRC:ad
1f152a2ee01f152a2e040a1d28002480000000e3ff03def01755c0d701c7838f8acc40e1aa20019ee7c85144a4d0227e44
2018-03-21T20:50:14.783734 ID1:1f152a2e PTYPE:POD SEQ:00 ID2:1f152a2e B9:04 BLEN:10 BODY:1d28002480000000e3ff03de CRC:f0
1f152a2ee01f152a2e040a1d28002480000000e3ff03def01dde25ac76c0e9105c84e8eff7fd8b1d912414434ffce74666
2018-03-21T20:50:14.906468 ID1:1f152a2e PTYPE:POD SEQ:00 ID2:1f152a2e B9:04 BLEN:10 BODY:1d28002480000000e3ff03de CRC:f0
1f152a2e411f152a2eaf03a0816fe143589f0826680d1ca910f2f84566305583c6a338a017699e9f3fd7d23aaa89641c7a
2018-03-21T20:50:14.907453 ID1:1f152a2e PTYPE:ACK SEQ:01 ID2:1f152a2e CRC:af

9:03 p.m.   Temp basal: -20% for 5 hours
1f152a2ea81f152a2e184c1a1c9c7dbf5801019d0b319000151818001a0019001b001a10bb2e321bbf9a493121526792b0
2018-03-21T20:51:54.133538 ID1:1f152a2e PTYPE:PDM SEQ:08 ID2:1f152a2e B9:18 BLEN:76 BODY:1a1c9c7dbf5801019d0b319000151818001a0019001b001a10 CRC:bb
1f152a2e491f152a2eb6086842086f80b00159995d62ba9910f10205019c6307bd29c359e32c72ef5505c7a5c76ca93ba1
2018-03-21T20:51:54.209429 ID1:1f152a2e PTYPE:ACK SEQ:09 ID2:1f152a2e CRC:b6
1f152a2e8a0810090001162c7c0001d3003918e001f0006ebfd00200006b49d2021000686e
2018-03-21T20:51:54.388662 ID1:1f152a2e PTYPE:CON SEQ:10 CON:0810090001162c7c0001d3003918e001f0006ebfd00200006b49d202100068 CRC:6e
1f152a2e4b1f152a2e720d85f657089c39168abb230830c4785a226f89bad463448d9225a3393f4b7ad2126d58db79ab30
2018-03-21T20:51:54.464161 ID1:1f152a2e PTYPE:ACK SEQ:11 ID2:1f152a2e CRC:72
1f152a2e8c098500a0015752a000b001381c91000b0128da51015ee0
2018-03-21T20:51:54.645361 ID1:1f152a2e PTYPE:CON SEQ:12 CON:098500a0015752a000b001381c91000b0128da51015e CRC:e0
1f152a2eed1f152a2e1c0a1d28002530000000ebff80af64084133a0a30a8ebae05d2623a8a64e0098951278f85ac1387b
2018-03-21T20:51:54.722456 ID1:1f152a2e PTYPE:POD SEQ:13 ID2:1f152a2e B9:1c BLEN:10 BODY:1d28002530000000ebff80af CRC:64
1f152a2eed1f152a2e1c0a1d28002530000000ebff80af6404040694e30c017aa9ed82ad4adc6c0ab561fb7132173254f7
2018-03-21T20:51:54.849847 ID1:1f152a2e PTYPE:POD SEQ:13 ID2:1f152a2e B9:1c BLEN:10 BODY:1d28002530000000ebff80af CRC:64
1f152a2e4e1f152a2e9f358b42044038b5e1e12981a5d475660254f22a52d098cf2dc4c0218aa68e08835f2b420c78971e
2018-03-21T20:51:54.851779 ID1:1f152a2e PTYPE:ACK SEQ:14 ID2:1f152a2e CRC:9f
```