Command 0E requests status from the Pod.

Command format:
 * byte 0E: mtype
 * byte 01: length
 * byte: request type. 0, 1, 2, 3, 5, 6, 0x46, 0x50, or 0x51.

A request of type 0 (the usual PDM status request) yields a [[Status response 1D]]. Other requests yield a [[Response 02]], returning different data depending on the request type.

Examples can be found here: 
* [[Status-Packets]]
* [[Status-packets.-Reservoir-level-40U]]
* [[Status-packets--40U-in-reservoir]]