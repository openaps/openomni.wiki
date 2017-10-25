The 1D status response is sent from the Pod to provide information on its internal state, including pod active time, and reservoir level (when reservoir level is < 50U).
The meanings of these state values needs to be determined, but this page explains how the different values are packed into the response.

The 1D response has the following form:

 * byte 1D: The message type.
 * byte: bits ABCDEEEE. Bits A, B, C, D indicate values of internal table 7. 4-bit value EEEE is an important internal state value.
 * dword: 4 zero bits. 13 bits with Table1[2]. 4 bits (maybe message sequence number). 11 bits (sum of various Table entries divided by 10 and rounded up).
 * dword: 
   * 1 bit (indicates event 0x14 was logged)
   * 8 bits (internal value)
   * 13 bits Pod time active (Tab1[1]) 
   * 10 bits Reservoir level (Tab1[0])

Unlike other messages, the second byte holds data rather than the message length. The reason for this is unknown.

If a fault event has been logged, a longer version of the 1D status message is sent.

The 1D status response appears to be sent in response to commands 8, 9, 0xE, 0x11, 0x13, 0x16, 0x17, 0x19, 0x1A, 0x1C, 0x1E, 0x1F, 0x21, 0x31, 0x33, 0x38, 0x3B, 0x3C.

Example 1D responses:
```
1d 03 00001000 000003ff 
1d 03 00002000 000003ff 
1d 44 00003034 000003ff 
1d 05 00174000 000007ff 
1d 16 00175000 000007ff 
1d 16 00176000 00000bff 
1d 57 0017700a 00000bff 
1d 18 001c7000 00000bff 
1d 18 001c7000 000017ff 
1d 18 001c7000 000017ff 
```

---
PDM: press "Home" then "Status":
```
2017-09-29T17:03:54.111984 ID1:1f0b3557 PTYPE:PDM SEQ:27 ID2:1f0b3557 B9:34 BLEN:3 BODY:0e0100808f CRC:da
2017-09-29T17:03:54.396382 ID1:1f0b3557 PTYPE:PDM SEQ:27 ID2:1f0b3557 B9:34 BLEN:3 BODY:0e0100808f CRC:da
2017-09-29T17:03:54.463921 ID1:1f0b3557 PTYPE:POD SEQ:28 ID2:1f0b3557 B9:38 BLEN:10 BODY:1d180258f80000146fff81f8 CRC:ce
2017-09-29T17:03:54.501481 ID1:1f0b3557 PTYPE:ACK SEQ:29 ID2:00000000 CRC:60
```