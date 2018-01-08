Messages can have multiple commands in them.  Each command starts with a single byte indicating the type of command, followed by a byte indicating the length of the command. Below are the main commands and subcommands within 1 message.

| Command Type Byte | Part of | Description | [Implementation](https://github.com/openaps/openomni/blob/master/openomni/commands.py) Status | Comment |
| ----------------- | -- | ----------- | --------------------- | ----- |
| `0x03` |  | [Verify paired POD](Command-03-Verify-POD) | Partial | |
| `0x07` |  | [Pairing](Command-07-Pairing-new-POD) | Not Started | |
| `0x0E` |  | [Get Status](Command-0E-Status-Request) | Not Started |  |
| `0x1A` |  | [Insulin Schedule](Command-1A-Insulin-Schedule) | Partial | |
| `0x16` | `0x1A` | [Temp Basal](Command-16-Temp-Basal) |  Not Started | |
| `0x17` | `0x1A` | [Temp Bolus extra](Command-17-Bolus-extra) |  Not Started | |
| `0x1F` |  | [Cancel Bolus](Command-1F-Cancel-Request) | Framework Only |  |
| `0x19` |  | [Cancel Basal](Command-19-Cancel-basal) | Not Started | |
| `0x1E` |  | [Diagnose POD](Command-1E-Diagnose-POD) | Not Started | |
| `0x1C` |  | [Deactivate POD](Command-1C-Deactivate-POD) | Not Started | |

Responses:

| Command Type Byte | Description | [Implementation](https://github.com/openaps/openomni/blob/master/openomni/commands.py) Status | Comment |
| ----------------- | ----------- | --------------------- | ----- |
| `0x01` | [Version response](Command-01-Version-response) | Partial | Commands 03, 07, 30, 32, 35, 36, 29, 3a produce this |
| `0x02` | [Status Error response](Command-02-Status-Error-response) | Not Started | Command 0E with a type other than 0 produces this |
| `0x1D` | [POD Status Response](Command-1D-Status-response) | Partial | Command 0E with a type = 0 and other commands produce this as an acknowledgement |
| `0x06` | [Status Error response bad nonce](Command-06-Error-response-bad-nonce) | Not Started | Returned if there is a nonce resynchronisation request or error |



Many message types have currently unknown meanings. Some speculative notes:


| Command Type Byte | Notes |
| ----------------- | ----------- |
| `0x08` | 8-byte request |
| `0x09` | |
| `0x11` | |
| `0x13` | |
| `0x18` | |
| `0x19` | |
| `0x1B` | |
| `0x1C` | |
| `0x21` | |
| `0x30` | 8-byte request. Returns data from info log? |
| `0x31` | Sets a lot of parameters. 7-byte request. |
| `0x32` | 23-byte response, mostly fixed data, along with Lot, TID and state. |
| `0x33` | Changes state. 3-byte request. |
| `0x34` | |
| `0x35` | Two-byte request. Returns hardware pin input values. |
| `0x36` | Two-byte request. Returns pod address, Lot, TID. |
| `0x37` | |
| `0x38` | Six-byte request. Resets pod address? |
| `0x39` | 4-byte request. RF-related? | 
| `0x3A` | RF-related? |
| `0x3B` | Sets a lot of parameters. 15-byte request. |
| `0x3C` | Subcommand used in temp basal statement |