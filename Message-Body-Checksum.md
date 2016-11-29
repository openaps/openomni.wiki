The two bytes at the end of a message appear to be a checksum or crc of some sort. The sixteen bits appear to be masked by 0b1000001111111111 (0x83FF), leaving 5 bits always blank. This means that the second to last byte is always one of: 0x80, 0x81, 0x82, 0x83, 0x00, 0x01, 0x02, 0x03.

ID (either one or both of them), B9 and BODY all affect the checksum. Unclear if PTYPE and MTYPE does as well. The packet sequence counter (SEQ) does not seem to have any effect.

B9 appears to act as a data layer counter, always incrementing by 4 and wrapping around at 0x3F. Thus every 16th message.