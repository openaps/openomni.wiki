#### Messages can have multiple commands in them.  Each command starts with a single byte indicating the type of command, followed by a byte indicating the length of the command.

* 01: [Get Config1 Command](POD-config-messages-containing-Lot-and-TID)
* 03: [[Get Config3 Command|Command 03]]
* 07: Pairing
* 0e: [[Get Status Command|Command 0E]]
* 1d: [[POD Status Response|Status response 1D]]
* 1a: [Insulin Schedule Command](Insulin-Schedule-Command)
* 1f: [[Cancel Bolus|Command 1F]]

Many message types have currently unknown meanings. Some speculative notes:
 * 8: 8-byte request.
 * 9
 * 11
 * 13
 * 16
 * 17
 * 18
 * 19
 * 1B
 * 1C
 * 1E
 * 21
 * 30: 8-byte request. Returns data from info log?
 * 31: Sets a lot of parameters. 7-byte request.
 * 32: 23-byte response, mostly fixed data, along with Lot, TID and state.
 * 33: Changes state. 3-byte request.
 * 34
 * 35: Two-byte request. Returns hardware pin input values.
 * 36: Two-byte request. Returns pod address, Lot, TID.
 * 37
 * 38: Six-byte request. Resets pod address?
 * 39: 4-byte request. RF-related?
 * 3A: RF-related?
 * 3B: Sets a lot of parameters. 15-byte request.
 * 3C


