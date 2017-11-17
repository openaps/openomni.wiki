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

## Suspend

1F is also used for "suspend". Currently omni_listen_rfcat is not outputting the suspend command from the PDM, just the response from the POD. Used `rtlomni` to capture the transaction though: `1f108958a11f10895800030e010000220e`, which looks like another variation of the cancel command.

**Resume**:
```
2017-11-17T15:00:58.382990 ID1:1f068f54 PTYPE:PDM SEQ:28 ID2:1f068f54 B9:a0 BLEN:58 BODY:1a168fa118cf0001f21d01400000b806900af0095009300713 CRC:d3
```