The PDM sends Command 03 to the POD after the pairing 07 command and appears to make sure that the PDM and Pod are in agreement. This command comes in a short form and a long form. The long form echoes the Lot and TID back to the Pod for verification. It will also move Pod state from 02 to 03.

Command format:
 * byte 03: The mtype.
 * byte: 0x0B or 0x13. The length for the short form or long form. (Only the long form has been seen.)
 * dword: Pod address; stored in Flash.
 * byte: ignored.
 * byte: unknown meaning.
 * 5 bytes: date and time :  Month/Day/Year since 2000/Hour/Minutes stored in Flash.
 * dword: Lot (long form only).
 * dword: TID (long form only).

Examples:
```
0313 1f00ee87 14 04 04050d1634 0000a377 0003ab37
0313 1f08ced2 14 04 090b110b08 0000a640 00097c27
0313 1f0218c3 14 04 060c100d2f 0000a4be 0004e4a1
```

datetime example: 
* `06` =6 
* `0c` =12 (December)
* `10` =16 (+2000 = 2016)
* `0d` = 13 (Hour)
* `2f` = 47 (Minutes)