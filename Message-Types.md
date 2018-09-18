Messages can have multiple commands in them.  Each command starts with a single byte indicating the type of command, followed by a byte indicating the length of the command. Below are the main commands and subcommands within 1 message.

| Command | Sub Cmd | Description | [Rileylink](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit) Swift|
[commands.py](https://github.com/openaps/openomni/blob/master/openomni/commands.py) Status | [rtlomni](https://github.com/F5OEO/rtlomni) Parsing | [rtlomni](https://github.com/F5OEO/rtlomni) Transmit | 
| ----------------- |---- | ----------- |----------- | ------------- | ----------- | ---------- | 
| `0x03` | | [Setup Pod](Command-03-Setup-Pod) | Complete | Partial | Complete | Not Started |  |
| `0x07` | | [Assign ID](Command-07-Assign-ID) | [Complete](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit/MessageBlocks/SetPodTimeCommand.swift) | Not Started | Complete | Partial |
| `0x0E` | | [Get Status](Command-0E-Status-Request) | [Complete](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit/MessageBlocks/GetStatusCommand.swift) | Not Started | Complete | Complete |
| `0x11` | | [Acknowledge Alerts](Command-11-Acknowledge-Alerts) | Not Started | Not Started | Not Started | Not Started
| `0x19` | | [Configure Alerts](Command-19-Configure-Alerts) | [Partial](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit/MessageBlocks/ConfigurePodCommand.swift) | Not Started | Partial | Not Started |
| `0x1A` | `Common` | [Insulin Schedule](Command-1A-Insulin-Schedule)| --See Below-- | --See Below-- | --See Below-- | --See Below-- |
| `0x1A` | | [Table 0: Basal](Command-1A-Table-0) | Complete |  Partial | Partial | Not Started |
| `0x1A` | `0x13` | [Basal Extra](Command-13-Extra-Basal)|  Complete |  Partial | Partial | Not Started |
| `0x1A` | | [Table 1: Temp Basal](Command-1A-Table-1) |  Complete |  Not Started | Not Started | Not Started |
| `0x1A` | `0x16` | [Temp Basal Extra](Command-16-Temp-Basal) |  [Complete](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit/MessageBlocks/BasalScheduleExtraCommand.swift)|  Not Started | Not Started | Not Started |
| `0x1A` | | [Table 2: Bolus](Command-1A-Table-2) |  Complete | Not Started | Complete | Complete |
| `0x1A` | `0x17` | [Bolus Extra](Command-17-Bolus-extra) |  [Complete](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit/MessageBlocks/BolusExtraCommand.swift) |  Not Started | Complete | Complete |
| `0x1C` | | [Deactivate Pod](Command-1C-Deactivate-Pod) | [Complete](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit/MessageBlocks/DeactivatePodCommand.swift) | Not Started | Complete | Not Started |
| `0x1E` | | [Diagnose Pod](Command-1E-Diagnose-Pod) | Not Started | Not Started | Partial | Not Started |
| `0x1F` | | [Cancel Delivery](Command-1F-Cancel-Request) | [Partial](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit/MessageBlocks/CancelBolusCommand.swift) | Partial | Complete | Not Started |


| Response |  Description | [Rileylink](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit) Swift| [commands.py](https://github.com/openaps/openomni/blob/master/openomni/commands.py) Status | [rtlomni](https://github.com/F5OEO/rtlomni) Parsing | [rtlomni](https://github.com/F5OEO/rtlomni) Transmit | Comment |
| ----------------- | ----------- | ----------- | ------------- | ----------- | ---------- | ----- |
| `0x01` |[Version Response](Command-01-Version-response)| Complete | Partial | Complete | Not Started | Commands 03, 07, 0x32, 0x35, 0x36, 0x39, 0x3A produce this |
| `0x02` |[Pod Information Response](Command-02-Pod-Information-Response) | [Complete](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit/MessageBlocks/StatusError.swift) | Not Started | Partial |  Not Started | Command 0x0E with a type other than 0 produces this |
| `0x06` |[Bad Nonce Error Response](Command-06-Error-response-bad-nonce) | Not Started | Not Started | Complete (nonce) | Not Started |  Returned if there is a nonce resynchronisation request or error |
| `0x1D` |[Pod Status Response](Command-1D-Status-response) | [Complete](https://github.com/ps2/rileylink_ios/blob/omnikit/OmniKit/PodState.swift) | Partial | Complete | Not Started |  Command 0x0E with a type = 0 and other commands produce this as an acknowledgement |


Many message types have currently unknown meanings. Some speculative notes:

| Command | Notes |
| ----------------- | ----------- |
| `0x08` | 8-byte request, used in 0x1d message to state >50 units |
| `0x09` | Used in 0x1d message to state <50 units |
| `0x18` | |
| `0x1B` | |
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