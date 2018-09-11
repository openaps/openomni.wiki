# 0x1D Status Response

The $1D status response is sent from the Pod to provide information on its internal state, including pod active time, and reservoir level (when reservoir level is <= 50U), etc.
This page explains how the different values are packed into the $1D status response.

The $1D status response has the following form:

```
00 01 02030405 06070809
1d SS 0PPPSNNN SSTTTTRR
```
 * `1d` byte $1d: The message type
 * `SS` byte: bits `abcdeeee`
   * 4-bit `abcd` nibble is a bit mask for active insulin delivery
     * `a` 8: Extended bolus active, exclusive of 4 bit
     * `b` 4: Immediate bolus active, exclusive of 8 bit
     * `c` 2: Temp basal active, exclusive of 1 bit
     * `d` 1: Basal active, exclusive of 2 bit
   * 4-bit `eeee` nibble is Pod progress value (0 to $F)
     * 0: Initial value (or reset by $38 command)
     * 1: Tank power activated
     * 2: Tank fill completed
     * 3: Pairing success
     * 4: Purging
     * 5: Ready for injection
     * 6: Injection done
     * 7: Priming cannula
     * 8: Running (Typical value)
     * 9: Running with <= 50U left in reservoir
     * $A: Not used (except possibly after a $33 command)
     * $B: Not used (except possibly after a $33 command)
     * $C: Not used (except possibly after a $33 command)
     * $D: Error event logged, shutting down
     * $E: Alert expired during initialization, shutting down
     * $F: Pod inactive (after $1C Deactivate Pod or packet header mismatch)
 * `0PPPSNNN` dword = `0000 pppp pppp pppp psss snnn nnnn nnnn`
   * `0000` 4 zero bits
   * `ppppppppppppp` 13 bits, Total 0.05U insulin pulses
   * `ssss` 4 bits, message sequence number (saved B9>>2)
   * `nnn nnnn nnnn` 11 bits, 0.05U Insulin pulses not delivered if cancelled by user
 * `SSTTTTRR` dword = `abcd efg0 0ttt tttt tttt ttrr rrrr rrrr`
   * `SS` 8 bit mask `abcdefg0` (Alarm to PDM: preemption):
      * `a` $80: Event $14 logged
      * `b` $40: Pod expired
      * `c` $20: Insulin Suspend Period Ended
      * `d` $10: Insulin Suspended
      * `e` $80: <= 50U left
      * `f` $40: Pod expires in 1 hour
      * `g` $20: Pod deactivated
      * `0` $10: Not used, always zero
   * `0ttttttttttttt` 1+13 bits, Pod active time in minutes
   * `rrrrrrrrrr` 10 bits, Reservoir 0.05U pulses remaining (if <= 50U) or $3ff (if > 50U left)

Unlike other messages,
the second byte for a $1D status response
does not contain the message length.
The reason for this different format is not understood.

The $1D status response appears to be sent in response to commands
8, 9, 0xE, 0x11, 0x13, 0x16, 0x17, 0x19, 0x1A, 0x1C,
0x1E, 0x1F, 0x21, 0x31, 0x33, 0x38, 0x3B, 0x3C.

## Detailed Example
PDM: press `Home` then `Status`:
```
2017-09-29T17:03:54.111984 ID1:1f0b3557 PTYPE:PDM SEQ:27 ID2:1f0b3557 B9:34 BLEN:3 BODY:0e0100808f CRC:da
2017-09-29T17:03:54.396382 ID1:1f0b3557 PTYPE:PDM SEQ:27 ID2:1f0b3557 B9:34 BLEN:3 BODY:0e0100808f CRC:da
2017-09-29T17:03:54.463921 ID1:1f0b3557 PTYPE:POD SEQ:28 ID2:1f0b3557 B9:38 BLEN:10 BODY:1d180258f80000146fff81f8 CRC:ce
2017-09-29T17:03:54.501481 ID1:1f0b3557 PTYPE:ACK SEQ:29 ID2:00000000 CRC:60

1d SS 0PPPSNNN SSTTTTRR
1d 18 0258f800 00146fff

$18: $10 => Basal active, $08 = Running

0PPPSNNN = 0258f800 => 0000|0010 0101 1000 1|111 1|000 0000 0000
PPP = $4B1 (13 bits) = 1201 decimal pulses x 0.05U/pulse = 60U
S = $F (4 bits), sequence #
NNN = 0 (11 bits), no units of insulin not delivered

SSTTTTRR = 00146fff => 0000 0000|0001 0100 0110 11|11 1111 1111
SS = (8 bits) 0
TTTT = $51B (13 bits) = 1307 minutes = Pod active 21 hours, 47 minutes
RR = $3FF (10 bits) = 1023 (the default value when > 50U insulin left)
```

## Other Example Responses Grouped by Pod progress:

```
1d 03 00001000 000003ff
  Pod progress = 3
  Sequence # = 2
  Pod alive time = 0 minutes
  Insulin remaining = $3ff (> 50U)
1d 03 00002000 000003ff
  Pod progress = 3
  Sequence # = 4
  Pod alive time = 0 minutes
  Insulin remaining = $3ff (> 50U)


1d 44 00003034 000003ff
  Immediate bolus activate
  Pod progress = 4
  Sequence # = 6
  Pod alive time = 0 minutes
  Insulin remaining = $3ff (> 50U)


1d 05 00174000 000007ff
  Pod progress = 5
  Insulin = 2 x 0.05U = 0.10U
  Sequence # = 8
  Pod alive time = 1 minute
  Insulin remaining = $3ff (> 50U)


1d 16 00175000 000007ff
  Basal active
  Pod progress = 6
  Insulin = 2 x 0.05U = 0.10U
  Sequence # = $A
  Pod alive time = 1 minute
  Insulin remaining = $3ff (> 50U)
1d 16 00176000 00000bff
  Basal active
  Pod progress = 6
  Insulin = 2 x 0.05U = 0.10U
  Sequence # = $C
  Pod alive time = 2 Minutes
  Insulin remaining = $3ff (> 50U)


1d 57 0017700a 00000bff
  Basal activate
  Immediate bolus active
  Pod progress = 7
  Insulin = 2 x 0.05U = 0.10U
  Sequence # = $E
  Pod alive time = 2 Minutes
  Insulin remaining = $3ff (> 50U)


1d 18 001c7000 00000bff
  Basal active
  Pod progress = 8 (Running)
  Insulin = 3 x 0.05U = 0.15U
  Sequence # = $E
  Pod alive time = 2 Minutes
  Insulin remaining = $3ff (> 50U)
1d 18 001c7000 000017ff
  Basal active
  Pod progress = 8 (Running)
  Insulin = 3 x 0.05U = 0.15U
  Sequence # = $E
  Pod alive time = 5 Minutes
  Insulin remaining = $3ff (> 50U)
1d 18 001c7000 000017ff
  Basal active
  Pod progress = 8 (Running)
  Insulin = 3 x 0.05U = 0.15U
  Sequence # = $E
  Pod alive time = 5 Minutes
  Insulin remaining = $3ff (> 50U)
```

Many $1D status response examples can be found in [[Status Response 1D long run (Lytrix)]].
