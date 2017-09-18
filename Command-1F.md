Command 1F is the "cancel" command. It has the following format:

 * byte 1F: mtype
 * byte 05: length
 * dword: nonce
 * byte with bits AAAA0BCD: Bits B, C, and D select the case (probably what gets canceled). Bits AAAA are a 4-bit value.

The Pod responds with a 1D status message.

An example from [[Temp Basal Packets]]:
```1f05 d88df895 62```

A cancel is also done as part of [[Deactivate POD]], apparently canceling all three cases:
```1f05 e1f78752 07```