# The 1A command for Table 1: temporary basal command

When the 1A command is given a `TableNum` of 1,
the command specifies a temporary basal rate to be delivered.
This page documents the details of the 1A command for this case.
See the [Command 1A Insulin Schedule](Command-1A-Insulin-Schedule)
page for general background on the 1A Insulin Schedule command.

The $1A command format for a temporary basal command is as follows:
```
1a LL NNNNNNNN 01 CCCC DD SSSS RRRR NATT [NATT...]  16...
```
* `1a` (1 byte): *Mtype* value of $1a specifies a generic insulin schedule command
* `LL` (1 byte): *Length* of following bytes, $0e is a typical value
* `NNNNNNNN` (4 bytes): *Nonce*, the 32-bit validator (random looking numbers)
* `01` (1 byte): *TableNum* of $01 specifies this is a temp basal command
* `CCCC` (2 bytes): *CheckSum*, is the sum of the bytes in the following 3 fields along with the bytes in the generated insulin schedule table
* `DD` (1 byte): *Duration* of temp basal in half hours?
* `SSSS` (2 bytes): *SecsX8Left*, $3840 for fixed rates
* `RRRR` (2 bytes): TBD, typically a small value
* `NATT [NATT...]` (2 bytes per element): One or more *InsulinScheduleElements* to describe the temporary basal rate

* `16`... *Next Command* is always $16 for temp basals and is described here: [$16 Temp Basal](Command-16-Temp-Basal)

## Example Temporary Basal Using Fixed Rate
For example of a temporary basal using a fixed rate,
consider the following command for a 0.20 U/h basal rate for 0.5h:
```
1a 0e ea2d0a3b 01 007d 01 3840 0002 0002
```
This command is parsed as:
* `1a`: *mtype* of $1a specifies some insulin schedule command
* `0e`: command length is always $0e for a fixed rate temp basal?
* `ea2d0a3b`: The nonce value in this example
* `01`: A value of 1 for *TableNum* specifies this is a temp basal command
* `007d`: *CheckSum*, byte sum of the following 3 fields [$01 $38 $40 $00 $02] plus the bytes in the generated insulin schedule table which is [2]
* `01`: *Duration* of temp basal is for one half hour
* `3840`: *SecsX8Left* secs for 30 min x 8 (30*60*8=14,400 (decimal))
* `0002`: TBD
* `0002`: *InsulinScheduleElement* describes insulin delivery schedule table of [2] for the temporary bolus (one 1/2 hour entry with two 0.05U ticks)

## Example Temporary Basal Using Percentages
For example of a temporary basal using a percentage,
consider the following command for a temporary +5% basal rate for 1.5h:
```
1a 10 0796a885 01 00a5 04 1688 0000 1000 1801
```
This command is parsed as:
* `1a`: *mtype* of `1a` specifies some insulin schedule command
* `10`: command length of `10` (this temp basal command has two *InsulinScheduleElements*)
* `0796a885`: The nonce value in this example
* `01`: A value of 1 for *TableNum* specifies this is a temp basal command
* `00a5`: *CheckSum*, byte sum of of the following 3 fields [$04 $16 $88 $00 $00] plus the bytes in the generated insulin schedule table which is [0 0 1 2]
* `04`: *Duration*, 4*0.5hr = 2h, for percentage temp basals this value is sometimes one higher than the requested
* `1688`: *SecsX8*, divided by 8 gives $2d1 (=721 decimal) secs, its use is still TBD
* `0000`: TBD
* `1000 1801`: Two *InsulinScheduleElements* describing an insulin schedule table of [0 0 1 2]

The details of the temporary basal rates commands
using percentages is not understood at this time.

## CheckSum
For all cases of the [1A Insulin Schedule](Command-1A-Insulin-Schedule),
the *CheckSum* is the byte sum of the bytes
in 3 following fields in the command
along with the bytes in the generated insulin schedule table.
However for a temporary basal for a fixed rate command,
this value will end up being the same as sum of the
following bytes the command due to the fixed nature of the
bolus insulin schedule commands and the *InsulinScheduleElement* format.

In the example given above the *CheckSum* value was $007d.
The field bytes from the 3 following fields
in this example command are 01 38 40 00 02 which sum to $7b.
The insulin schedule table bytes for $0002 creates
a single insulin schedule table entry of [2].
$7b + 2 = $7d which matches the expected *CheckSum* value.

Because the fixed rate temp basal command
only seems to have an single *InsulinScheduleElement*
of the form `NATT` that will only have a single table entry (N=0)
with no alternating added ticks (a=0),
the single entry insulin schedule for a typical fixed rate basal command
will be of the form `00TT` and will generate a
single entry insulin schedule table with the value of [TT].
Since for this temp basal command the sum of the bytes for the
single *InsulinScheduleElement* `00TT` will be the same as the
sum of the bytes in the generated single entry insulin schedule table [TT],
the *CheckSum* for a fixed rate temp basal command will
also just be the sum of the remaining bytes in the command body.

### Example Temp Basal for Fixed Rates

##### 0.20 U/h for 1/2 hour
```
1a 0e ea2d0a3b 01 007d 01 3840 0002 0002 16...
```
The *InsulinScheduleElement* value of $0002 results in two 0.05U steps in one half hour or 0.20 U/r for 0.5 hour.

##### 0.25 U/h for 1/2 hour
```
1a 0e 5947ac48 01 007d 01 3840 0002 0002 16...
```
The *InsulinScheduleElement* value of $0002 is the same as for the
previous 0.20 U/h for 0.5 hour example above
as this is the best that the Omnipod can do as the pod
can only deliver an integral number of ticks each half hour.
If this same 0.25 U/h rate is requested for 1 hour,
this could exactly obtained with an *InsulinScheduleElement*
value of $1802 that would create an insulin schedule table of [2 3]
to deliver a total of five 0.05U ticks for a total of 2.5 U
over an hour as requested.

##### 0.05 U/h for 2.5 hours
```
1a 0e 4e2c2717 01 007f 05 3840 0000 4800 16...
```
The InsulinScheduleElement* value of $4800 generates an
insulin schedule table of [0 1 0 1 0] which will deliver
a total of 0.10 U over 2.5 hours which is 0.04 U/h for 2.5h.
This resulting 0.04 U/h rate is close, but different than,
the requested 0.05 U/h rate.


##### Various Fixed Rate Temporary Basal Examples
```
0.00 U/r for 0.5h Requested
1a 0e 3fa53f55 01 0079 01 3840 0000 0000 16...
$0000 -> zero 0.05U ticks = 0.00 U/h delivered for one half hour

0.30 U/h for 0.5h Requested
1a 0e a248b610 01 007f 01 3840 0003 0003 16...
$0003 -> three 0.05U ticks = 0.15U delivered over one half hour or 0.30 U/h for 0.5h

0.40 U/h for 0.5h Requested
1a 0e 1316396e 01 0081 01 3840 0004 0004 16...
$0004 -> four 0.05U ticks = 0.20U delivered over one half hour or 0.40 U/h for 0.5h

0.50 U/h for 0.5h Requested
1a 0e 93fe524d 01 0083 01 3840 0005 0005 16...
$0005 -> five 0.05U steps = 0.25U delivered over one half hour or 0.50 U/h for 0.5h

1.00 U/h for 0.5h Requested
1a 0e 8877e69d 01 008d 01 3840 000a 000a 16...
$000a -> ten 0.05U ticks = 0.50U delivered over one half hour or 1.00 U/h for 0.5h

2.00 U/h for 0.5h Requested
1a 0e 9f727081 01 00a1 01 3840 0014 0014 16...
$0014 -> twenty 0.05U ticks = 1.00U delivered over one half hour or 2.0 U/h for 0.5h

1.00 U/h for 1.0h Requested
1a 0e bb1a5b4e 01 0098 02 3840 000a 100a 16...
$100a -> [10 10] = 20 * 0.05U = 1.0 U total over 2 half hours or 1.0 U/h for 1h

2.00 U/h for 1.0h Requested
1a 0e 75958812 01 00b6 02 3840 0014 1014 16...
$1014 -> [20 20] = 40 * 0.05U = 2.0 U total over 2 half hours or 2.0 U/h for 1h

2.00 U/h for 1.5h Requested
1a 0e 87e8d03a 01 00cb 03 3840 0014 2014 16...
$2014 -> [20 20 20] = 60 * 0.05U = 3.0U total over 3 half hours or 2.0 U/h for 1.5h

0.05 U/h for 2.0h Requested
1a 0e 63cf4d8f 01 007e 04 3840 0000 3800 16...
$3800 -> [0 1 0 1] (0 + 1 alternating) = 2 * 0.05U = 0.10U total over for 4 half hours or 0.05U/h for 2h

0.05 U/h for 3.0h Requested
1a 0e 9ab753c7 01 0081 06 3840 0000 5800 16...
$5800 -> [0 1 0 1 0] (0 + 1 alternating) 2 * 0.05U = 0.10U total over 6 half hours or 0.03 U/h for 3h
Note that 0.03 U/h is the closest approximation possible to the requested 0.05 U/h rate over 3h

0.10 U/h for 3.5h Requested
1a 0e eff8e4e0 01 0087 07 3840 0001 6001 16...
$6001 -> [1 1 1 1 1 1 1] = 7 * 0.05U = 0.35U total over 7 half hours or 0.10 U/h for 3.5h

0.15 U/h for 4.0h Requested
1a 0e fc0fdf2b 01 008d 08 3840 0001 7801 16...
$7801 -> [1 2 1 2 1 2 1 2] (1 + 1 alternating) = 12 * 0.05U = 0.60U total over 8 half hours or 0.15 U/h for 4h
```

### Example Temp Basals in Percentages
More work is needed to understand how temporary basal rates
using percentages are generated.
Should document and vary the current basal rates that are in place
to see if this changes the generated *InsulinScheduleElements* values.
It appears that the PDM could just be calculating an alternate
replacement insulin basal schedule over the specified interval and
then replace the already active basal programming in the pod
which might account for the need for more than one
*InsulinScheduleElement* and the often bumped up *Duration* value.
```
1a 10 b09f0eed 01 0118 02 23f0 0001 0002 0000 16...  +5% 0.5h
Two *InsulinScheduleElements* of $0002 $0000 [2 0]
1a 10 200ea080 01 00ef 02 22c8 0001 0002 0000 16...  +10% 0.5h
Two *InsulinScheduleElements* of $0002 $0000 [2 0]
1a 10 e37fe873 01 00ae 02 2188 0001 0002 0000 16...  +25% 0.5h
Two *InsulinScheduleElements* of $0002 $0000 [2 0]
1a 10 b76cd971 01 0087 02 2060 0001 00030001 16...   +50% 0.5h
Two *InsulinScheduleElements* of $0003 $0001 [3 1]
1a 0e 2c336837 01 007b 02 3840 0000 1800 16...       +5% 1.0h
One *InsulinScheduleElements* of $1800 [0 1]
1a 10 0796a885 01 00a5 04 1688 0000 1000 1801 16...  +5% 1.5h
Two *InsulinScheduleElements* of $1000 $1801 [0 0 1 2]
```