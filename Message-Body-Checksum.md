# Message Body Checksum

The two bytes at the end of a message appear to be a checksum or crc of some sort. The sixteen bits appear to be masked by 0b1000001111111111, leaving 5 bits always blank.  This means that the second to last byte is always one of: 0x80, 0x81, 0x82, 0x83, 0x00, 0x01, 0x02, 0x03.

The packet sequence counter does not seem to affect the checksum.