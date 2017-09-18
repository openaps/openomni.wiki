The 02 response provides status information, typically responding to a [[Command 0E]] status request. There are multiple types of 02 response, selected by the third byte (first data byte) of the 0E request.

## Type 0

The most common 0E status command is type 0. This returns a [[Status response 1D]], unless there is a fault event. In that case, a 02 response type 2 (below) is returned.

## Type 1

Response format: ```02 13 01 (8 words of internal data) (1 word of internal data)```

## Type 2

Response format:
 * 02
 * 16
 * 02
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


## Type 3

## Type 5

## Type 6
This status response is short and hardcoded.
Response format: ```02 05 06 01 00 3F A8```

## Type 0x46

## Type 0x50

## Type 0x51

