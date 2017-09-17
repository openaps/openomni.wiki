The two bytes at the end of a message are CRC16 generated from:

```python
def crc16(msg):
    acc = 0x00
    for x in msg:
        acc = (acc >> 8) ^ crc_table16[(acc ^ ord(x)) & 0xff]
    return acc
```

ID2, B9, LEN and BODY all affect the checksum.

B9 appears to act as a data layer counter, always incrementing by 4 and wrapping around at 0x3F. Thus every 16th message.