#### Messages can have multiple commands in them.  Each command starts with a single byte indicating the type of command, followed by a byte indicating the length of the command.

* 01: [Get Config1 Command](POD-config-messages-containing-Lot-and-TID)
* 03: [Get Config3 Command](POD-config-messages-containing-Lot-and-TID)
* 0e: [Get Status Command](Get-Status-Command)
* 1d: [[POD Status Response|Status response 1D]]
* 1a: [Insulin Schedule Command](Insulin-Schedule-Command)
* 1f: Cancel Bolus
