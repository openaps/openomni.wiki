Messages can have multiple commands in them.  Each command starts with a single byte indicating the type of command, followed by a byte indicating the length of the command.
* 03: [[Get Config3 Command|Command 03]]
* 07: [[Pairing|Command-07]]
* 0e: [[Get Status Command|Command 0E]]
* 1a: [Insulin Schedule Command](Insulin-Schedule-Command)
* 1f: [[Cancel Bolus|Command 1F]]
* 19: [[Cancel Basal|Command-19---Cancel-basal]]
* 1E: [[Diagnose command|Command-1E]]
* 1E: [[Desactive POD?|Command-1C]]

Responses:
 * Commands 03, 07, 30, 32, 35, 36, 29, 3a generate a [[Response 01]].
 * Command 0E with a type other than 0 generates a [[Response 02]].
 * Command 0E with type 0 and other commands normally generate a [[POD Status Response|Status response 1D]] which could be understand as an acknowledge for this layer.
 * A [[06|Response-06]] error response is returned if there is a nonce resynchronisation request or error.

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


