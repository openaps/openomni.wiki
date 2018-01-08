The 02 response provides status information, typically responding to a [[Command 0E]] status request. There are multiple types of 02 response, selected by the third byte (first data byte) of the 0E request. This type is echoed in the third byte (first data byte) of the 02 response.

## Type 0

The most common 0E status command is type 0. This returns a [[Command-1D-Status-response]], unless there is a fault event. In that case, a 02 response type 2 (below) is returned.

## Type 1

Response format: ```02 13 01 (8 words of internal data) (1 word of internal data)```

[[Example|Deactivate POD]]: ```021301000000000000000000000000000000000000```

## Type 2

This response provides information on a fault event.

Response format:
 * 02
 * 16: length. (The last two bytes are apparently unused.)
 * 02: type
 * byte: internal state
 * byte: bitmask of internal states
 * word: some table entries divided by 10
 * byte: message sequence number?
 * word: Table1 entry 2
 * byte: logged fault event, if any
 * word: time of logged fault?
 * word: Table1 entry 0
 * word: Table1 entry 1
 * byte: unknown meaning
 * 00
 * byte: bits ABBCDDDD with information about any logged fault event
 * byte: bits AABBBBBB where AA is receiver low gain and BBBBBB is radio RSSI
 * byte: state at time of any logged fault event
 * word: unused?

[[Examples|Insulin Delivery Error during priming]]:
```
021602 0d 00 0000 06 0034 5c 0001 03ff 0001 00 00 05 a1 05 0186
021602 0f 00 0000 09 0034 5c 0001 03ff 0001 00 00 05 ae 05 6029
```

## Type 3

This response returns contents of an internal data log, similar to type 0x50/0x51.

Response format:
 * 02
 * byte: length.
 * 03: type
 * byte: fault event
 * word: fault event time?
 * word: Table1 entry 1
 * 04
 * 3c
 * dword[n]: Logged data

## Type 5

This response returns information on a fault along with the pod initialization time.

Response format:
 * 02
 * 11: length.
 * 05: type
 * byte: fault event
 * word: fault event time?
 * word: Table1 entry 1
 * 8 bytes: 00
 * 5 bytes: date/time of Pod initialization: Month, day, hour, minute, second.

## Type 6
This status response is short and hardcoded.

Response format: ```02 05 06 01 00 3F A8```

## Type 0x46

This response dumps flash variables including state, initialization time, Lot, TID, any faults.

Response format:
 * 02
 * 7c: length.
 * 46: type
 * 00
 * 79
 * byte[0x79]: variables from flash storage.

[[Example|Deactivate POD]]: ```027c460079 1f00ee841f00ee84ff00ff00ffffffffffff0000...```

## Type 0x50

This response dumps data from the flash log. It's unclear what this logs; some sort of analog data.
0x50 dumps the last 50 entries from the log (or less, depending on log length).

Response format:
 * 02
 * byte: length = 4*N + 3, where N is the number of log entries in the response.
 * 50: type
 * word: index of last log entry
 * dword*N: the log entries

[[Example|Deactivate POD]]: ```02cb50 0090 00632980 05622f80 08622980 0d622f80...```

## Type 0x51
This is similar to 0x50, except it dumps the (up to ) 50 entries before the last 50 dumped by 0x50.

Response format:
 * 02
 * byte: length = 4*N + 3, where N is the number of log entries in the response.
 * 51: type
 * word: N: the number of log entries
 * dword*N: the log entries

[[Example|Deactivate POD]]: ```02cb51 0032 00612280 05632680 08602280 0d612680 10612180...```

