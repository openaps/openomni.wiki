The 1D status response is sent from the Pod to provide information on its internal state, including pod active time, and reservoir level (when reservoir level is < 50U).
The meanings of these state values needs to be determined, but this page explains how the different values are packed into the response.

The 1D response has the following form:

 * byte 1D: The message type.
 * byte: bits ABCDEEEE.
   * Bits ABCD (table 7):is the Insulin status
     * 0 : Interupt basal
     * 1 : Running basal
     * 2 : Temp basal running
     * 4: Purging 
     * 5: Delivering Bolus
   * 4-bit value EEEE is the General POD Status
     * 3:Pairing success
     * 4:Purging"
     * 5:Ready for injection
     * 6:Injection done
     * 7:Priming canula
     * 8:Normal running
     * 9:Running with low insulin
     * 15:Inactive (after a cancel POD) 
 * dword: 4 zero bits.
   * 13 bits with Table1[2]:Total insulin (in 0.05U)
   * 4 bits (message sequence number)
   * 11 bits Insulin not delivered if cancelled by user(in 0.05U)
 * dword: 
   * 1 bit (indicates event 0x14 was logged): never seen yet
   * 8 bits (Alarm to PDM : peremption): ABCDEFGH
      * A: Pod expired
      * B: Insulin Suspend Period Ended
      * C: Insulin Suspended
      * D: <50u left
      * E: Pod expires in 1 hour
      * F: Pod deactivated
      * G&H: 0, may be part of active time
   * 13 bits Pod time active (Tab1[1]) 
   * 10 bits Reservoir level (Tab1[0]) if less than 50U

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
CAN THE FOLLOWING BE DELETED, ASSUMING IT'S COVERED ABOVE?

On closer inspection of [[Status Response 1D long run (Lytrix)]] some state and other values were discovered:

Freshly started started POD's first response:
```
1d 18 001b f0 0000 000b ff 0 3 9a
```

 * `1d` status response command
 * `1` 4bitMSB can have values:      
      * `0` interrupted insulin schedule
      * `1` Basal running
      * `2` Temp basal running
      * `4` Purging
      * `5` Cannot read while applying Bolus 
 * `8` 4bitLSB can have values:
      * `8` +50 Units
      * `9` <50 Units
 * `0001b` sequence? not sure yet
 * `f0` part of sequence?
 * `0000` Important state commands, can have values:
      *  `0000` Normal running state
      *  `0100` Bolus running? Not sure yet
      *  `0004` Replace POD state announcement to PDM
      *  `4900` Fail to Read error state when in replace status `4` and `9` low on insulin. Not sure yet (`1d 59 0635 58 4900 4475 bc 8 2 41`)
      *  `0500` Fail to Read error state? Not sure yet
* `000b` time counter
* `ff` starts at 255 goes to 0 every 4 minutes
* '0'  4bitMSB: switches between 0 and 8 after every 4 steps (3,2,1,0) of the 4bitLSB:
* '3`  4bitLSB: counts down probably every 4 minutes to 0, then switches the above 0 to 8. Could be the 32 sequence together
* `9a` checksum?
---
Example: PDM: press "Home" then "Status":
```
2017-09-29T17:03:54.111984 ID1:1f0b3557 PTYPE:PDM SEQ:27 ID2:1f0b3557 B9:34 BLEN:3 BODY:0e0100808f CRC:da
2017-09-29T17:03:54.396382 ID1:1f0b3557 PTYPE:PDM SEQ:27 ID2:1f0b3557 B9:34 BLEN:3 BODY:0e0100808f CRC:da
2017-09-29T17:03:54.463921 ID1:1f0b3557 PTYPE:POD SEQ:28 ID2:1f0b3557 B9:38 BLEN:10 BODY:1d180258f80000146fff81f8 CRC:ce
2017-09-29T17:03:54.501481 ID1:1f0b3557 PTYPE:ACK SEQ:29 ID2:00000000 CRC:60
```