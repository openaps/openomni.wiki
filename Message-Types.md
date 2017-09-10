#### Messages can have multiple commands in them.  Each command starts with a single byte indicating the type of command, followed by a byte indicating the length of the command.

* 0e: Status
* 1d: POD Status Response
* 1a: [Insulin Schedule Command]([Insulin-Schedule-Command])
* 1f: Cancel Bolus
