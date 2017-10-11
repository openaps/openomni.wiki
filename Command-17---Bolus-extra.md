The PDM sends message 0x17 to the POD after the insulin schedule 0x1A message. Unlike 0x1A, this command is not repeated, so presumably, this message either contains non-vital information or is duplicated in part in the 0x1A message. This command comes in a short form and a long form. The short form is used for immediate bolus and its purpose is unknown. The long form is used for combo bolus and presumably will contain details on the immediate and delayed bolus portion.

Command format:

byte 17: The mtype.
byte: 0x0D or 0x10. The length for the short form or long form. (Short form is used for immediate bolus, and long for combo bolus.)
byte 7C: unknown
dword: checksum?
00 03 0D 40 00 00 00 00 00 00: (short form) unknown, but this bitstream appears for all immediate boluses
dword: unknown