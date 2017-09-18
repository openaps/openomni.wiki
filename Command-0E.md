Command 0E requests status from the Pod.

Command format:
 * byte 0E: mtype
 * byte 01: length
 * byte: status type. 0, 1, 2, 3, 5, 6, 0x46, 0x50, or 0x51.

A request of type 0 (the usual PDM status request) yields a Pod response of type 1D. Other requests yield a Pod response of type 02, returning different data depending on the request type.