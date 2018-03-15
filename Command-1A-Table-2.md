# The 1A command for Table 2: bolus command

When the 1A command is given a `TableNum` of 2,
the command specifies a bolus to be delivered.
This page documents the details of the 1A command for this case.
See the [Command 1A Insulin Schedule](Command-1A-Insulin-Schedule)
page for general background on the 1A Insulin Schedule command.

The $1A command format for a bolus command is as follows:
```
1a 0e NNNNNNNN 02 CCCC 01 AAAA 0TTT 0TTT  17...
```
* `1a` (1 byte): *Mtype* value of $1a specifies a generic insulin schedule command
* `0e` (1 byte): *Length* of following bytes, always $0e for a bolus command
* `NNNNNNNN` (4 bytes): *Nonce*, the 32-bit validator (random looking numbers)
* `02` (1 byte): *TableNum* of $02 specifies this is a bolus command
* `CCCC` (2 bytes): *CheckSum*, byte sum of the remaining 7 bytes
* `01` (1 byte): Always `01` for a bolus command (duration 1/2 hour)
* `AAAA` (2 bytes): The *InsulinScheduleElement* value * $10 (`TTT0`) or * 8
* `0TTT` (2 bytes): Same as the *InsulinScheduleElement* value
* `0TTT` (2 bytes): An *InsulinScheduleElement* describing the insulin to be delivered in a single entry (i.e., which is just the # of 0.05U ticks)
with a maximum value of $0258 (a 30U max bolus / 0.05U per tick)

* `17`... The *Next Command* for a bolus is always $17 and is described here: [$17 Bolus Extra](Command-17-Bolus-extra)

For example, consider the following command for a 0.30U bolus:
```
1a 0e fcc35735 02 006d 01 0060 0006 0006
```
This command is parsed as:
* `1a`: *mtype* of $1a specifies some insulin schedule command
* `0e`: Fixed command length of $0e
* `fcc35735`: The nonce value in this example
* `02`: *TableNum* value of $02 specifies this is a bolus command
* `006d`: *CheckSum*, byte sum of remaining 7 bytes
* `01`: Always $01 for a bolus command
* `0060`: The *InsulinScheduleElement* value of `0006` * $10
* `0006`: Same as the *InsulinScheduleElement* value of `0006`
* `0006`: *InsulinScheduleElement* for a single six 0.05U tick element

## CheckSum
For all cases of the [1A Insulin Schedule](Command-1A-Insulin-Schedule),
the *CheckSum* is the byte sum of the bytes
in 3 following fields in the command
along with the bytes in the generated insulin schedule table.
However for a bolus command,
this value will end up being the same as sum of the
following 7 bytes the command due to the fixed nature of the
bolus insulin schedule command format which always uses a single *InsulinScheduleElement* which is just the number of 0.05U ticks.

The *CheckSum* value was $006d in the given example.
The field bytes from the 3 following fields
in this example command are 01 00 60 00 06 which sum to $67.
The insulin schedule table bytes for $0006 is just
a single insulin schedule table entry of [6].
$67 + 6 = $6d which matches the expected *CheckSum* value.
Because the bolus command always has a single
*InsulinScheduleElement* of the form `0TTT`
(where TTT is the number of 0.05U ticks up to a max of $258 or 30U max/0.05U),
this generates a single entry insulin schedule table with the value of [TTT].
Thus since for the bolus command the sum of the bytes for the single
*InsulinScheduleElement* `0TTT` is always the same as
the sum of the bytes in the generated single entry insulin schedule table [TTT],
the *CheckSum* for a bolus command turns out to just
be the sum of the remaining 7 bytes in the command.

One can verify that all of these bytes sum to $6d (=109 decimal)
as shown in python below:
```
hex_data = '010060000606'
b = bytearray.fromhex(hex_data)
checksum = sum((b))
print(checksum)  # 109
print(hex(checksum))  # 0x6d
```

## Example Captured Bolus Commands
```
1a 0e 92142003 02 0013 01 0010 0001 0001 17...  0.05U
1a 0e 03117123 02 0025 01 0020 0002 0002 17...  0.10U
1a 0e 464be60d 02 0037 01 0030 0003 0003 17...  0.15U
1a 0e 6c5412e1 02 0049 01 0040 0004 0004 17...  0.20U
1a 0e 8ef824bb 02 005b 01 0050 0005 0005 17...  0.25U
1a 0e fcc35735 02 006d 01 0060 0006 0006 17...  0.30U
1a 0e f4f0bfed 02 007f 01 0070 0007 0007 17...  0.35U
1a 0e 7cfd3642 02 0091 01 0080 0008 0008 17...  0.40U
1a 0e 1335474a 02 00a3 01 0090 0009 0009 17...  0.45U
1a 0e 84a6fb7f 02 00b5 01 00a0 000a 000a 17...  0.50U
1a 0e d9d7fb3f 02 011e 01 01e0 001e 001e 17...  1.50U
1a 0e ae89f72a 02 02fe 01 0ff0 00ff 00ff 17... 12.75U
1a 0e f3e10cc3 02 0013 01 1000 0100 0100 17... 12.80U
1a 0e c36ef335 02 0310 01 1ff0 01ff 01ff 17... 25.55U
```

In all of these examples, the `AAAA` field is
$10 times the *InsulinScheduleElement* value.
Need to have some examples of the `AAAA` field
with a value 8 * the *InsulinScheduleElement*
and understand what this field is actually used for.
