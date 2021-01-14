# 01 Version Response

This response is sent by the Pod to the two pairing commands
([[07 Assign ID Command|Command-07-Assign-ID]] and [[03 Setup Pod Command|Command-03-Setup-Pod]])
using during Pod startup and has two formats of different lengths for the two cases.

## Command 07 Short Version Response (*mlen* $15)
The 01 Version Response message with *mlen* of $15 is returned from the first pairing command
[[07 Command|Command-07-Assign-ID]] and has the following format:
```
OFF 1  2 3 4  5 6 7  8  9 10111213 14151617 18 19202122
01 15 MXMYMZ IXIYIZ 02 0J LLLLLLLL TTTTTTTT GS IIIIIIII
```
* `01` (1 byte) [0]: *mtype* value of 01 specifies the Version Response command
* `15` (1 byte) [1]: *mlen* of $15 is this format (the [[07 Command|Command-07-Assign-ID]] response)
* `MXMYMZ` (3 bytes) [2:4]: PM MX.MY.MZ
* `IXIYIZ` (3 bytes) [5:7]: PI IX.IY.IZ
* `02` (1 byte) [8]: always 2 (at least for PM == PI == 2.7.0)
* `0J` (1 byte) [9]: [[Pod Progress State]], typically 02 (but possibly 01) for this shorter response
* `LLLLLLLL` (4 bytes) [$A:$D]: Pod Lot
* `TTTTTTTT` (4 bytes) [$E:$11]: Pod TID
* `GS` (1 byte): [$12]: bits `ggssssss` containing Pod radio information
   * `gg`: Pod's current receiver low gain, observed minimum gain is at 2 & observed maximum gain is at 0
   * `ssssss`: Pod's current Received Signal Strength Indictor (RSSI) value, observed maximum & minimum values of 61 & 8
* `IIIIIIII` (4 bytes) [$13:$16]: ID (Pod address) as given in the [[07 Command|Command-07-Assign-ID]]

When pairing using a 433 MHz RileyLink it has been observed that when the reported RSSI value is too high or too low,
there is a significant increase in odds of 01 Version Response packets being dropped which can potentially
lead to pairing difficulties &/or pods that won't get their radio ID register properly initialized.

### Example #1 for Command 07 Short Version Response (mlen $15)
Taken from [[Pairing 03]]:
```
01 15 MXMYMZ IXIYIZ 02 0J LLLLLLLL TTTTTTTT GS IIIIIIII
01 15 020700 020700 02 02 0000a377 0003ab37 9f 1f00ee87
```
* PM = 2.7.0
* PI = 2.7.0
* Pod progress = 2 (Reminder initialized)
* Lot = `$0000a377` = L41847
* TID = `$0003ab37` = 240439
* GS = $9f: Receiver Low Gain = 2, RSSI = $1f (31)
* Pod connection ID (address) = `$1f00ee87`

### Example #2 for Command 07 Short Version Response (mlen $15)
Taken from [[Pod setup with known Lot and TID]]:
```
01 15 MXMYMZ IXIYIZ 02 0J LLLLLLLL TTTTTTTT GS IIIIIIII
01 15 020700 020700 02 02 0000a640 00097c27 9c 1f08ced2
```
* PM = 2.7.0
* PI = 2.7.0
* Pod progress = 2 (Reminder initialized)
* Lot = `$0000a640` = L42560
* TID = `$00087c27` = 556071
* GS = $9c: Receiver Low Gain = 2, RSSI = $1c (28)
* Connection ID (Pod address) = `$1f08ced2`

Because this format 01 Response is used to reply to
[[07 Command|Command-07-Assign-ID]]
that is used as the first step of activating a new Pod,
the Pod progress byte `0J` must be less than `03` (Pairing completed) for this format
and except in rare cases will always be `02` (Reminder initialized).

## Command 03 Long Version Response (*mlen* $1b)

The 01 Version Response message with a *mlen* of $1b is returned from the
Pod for the second pairing command [[03 Command|Command-03-Setup-Pod]].
```
OFF 1  2 3 4 5 6 7 8  91011 121314 15 16 17181920 21222324 25262728
01 1b 13881008340A50 MXMYMZ IXIYIZ 02 0J LLLLLLLL TTTTTTTT IIIIIIII
```
* `01` (1 byte) [0]: *mtype* value of 01 specifies the Version Response command
* `1b` (1 byte) [1]: *mlen* of $1b is this format (the [[03 Command|Command-03-Setup-Pod]] response)
* `13881008340A50` (7 bytes) [2:8]: fixed byte sequence of unknown meaning
* `MXMYMZ` (3 bytes) [9:$B]: PM MX.MY.MZ
* `IXIYIZ` (3 bytes) [$C:$E]: PI IX.IY.IZ
* `02` (1 byte) [$F]: always 2 (for PM == PI == 2.7.0)
* `0J` (1 byte) [9]: [[Pod Progress State]], should always be `03` for this response
* `LLLLLLLL` (4 bytes) [$11:$14]: Pod Lot
* `TTTTTTTT` (4 bytes) [$15:$18]: Pod TID
* `IIIIIIII` (4 bytes) [$19:$1C]: Connection ID (Pod address)


### Example for Command 03 Long Version Response (*mlen* $1b)

Taken from [[Pod setup with known Lot and TID]]:
```
01 1b 13881008340A50 MXMYMZ IXIYIZ 02 0J LLLLLLLL TTTTTTTT PPPPPPPP
01 1b 13881008340a50 020700 020700 02 03 0000a377 0003ab37 1f00ee87
```
* PM = 2.7.0
* PI = 2.7.0
* Pod progress = 3 (Pairing completed)
* Lot = `$0000a377` = L41847
* TID = `$0003ab37` = 240439
* Pod address = `$1f00ee87`

Because this format 01 Response is used as a response to a
[[03 Command|Command-03-Setup-Pod]]
that is used as part of a fixed sequence when activating a new Pod,
the Pod progress byte `0J`
should always be `03` (Pairing success) for this response format.

## Observations

The shorter *mlen* $15 format message is the response for the
first pairing command [[07 Command|Command-07-Assign-ID]]
and fits in a single packet.
This shorter format contains the `GS` byte with the pod's radio information which can be used to verify suitable
communication quality by the PDM or other controlling software before proceeding with the second step of pairing.

The longer *mlen* $1b format message is the response for the
second pairing command [[03 Command|Command-03-Setup-Pod]]
and requires two packets.
This longer format actually contains less information than the shorter format
since it doesn't contain the `GS` byte, but has a fixed byte
sequence of `13881008340a50` (at least for PM == PI == 2.7.0).
It is speculated that the longer 01 response was padded to span a packet on purpose because
of the Pod radio configuration work that is performed at the end of the two step pairing process.