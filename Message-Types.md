### Main/Sub Commands
Messages can have multiple commands in them.  Each command starts with a single byte indicating the type of command: `0x1E` for example, followed by a byte indicating the length of the command.

### Type
For status request, you can request different types of pod information, each of which have their own set of returning bytes.

The set insulin schedule uses 3 different table numbers (shown in the type column) and the extra command.

### Example Code
Because we started with the implementation of these commands to be used as a omnipod pump manager framework in [Loop](https://www.loopdocs.org) first, we added links to the files used for each command to aid other developers to see how a first working example is implemented to guide development for other platforms or programming languages. Development of earlier code like [commands.py](https://github.com/openaps/openomni/blob/master/rfcatomni/openomni/commands.py) or [rtlomni](https://github.com/F5OEO/rtlomni) were stopped halfway during our development, so they are still missing a lot of parts.

### Model
Some commands also implements a specific model. This can be function to set a hex code or a list with a fixed set of values to create fault descriptions, a basal entry in the application.

| Main Cmd | Extra Cmd | Type | Wiki page | [Rileylink_ios](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit)| Model | Request Command |
| --- | ------- | ---- | --------- |--------------------------------------------------------------------------------------------- | ------------------- | ------------ |
| `0x01` | | | [Version Response](Command-01-Version-response)| [VersionResponse](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/VersionResponse.swift) | | [0x03](Command-03-Setup-Pod), [0x07](Command-07-Assign-ID), 0x32, 0x35, 0x36, 0x39, 0x3A |
| `0x02` | | `Common` | [Pod Information Response](Command-02-Pod-Information-Response) | [PodInfo](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/StatusError.swift) | |  [0x0E](Command-0E-Status-Request) with a type != 0x00 |
| `0x02` | |`0x01` | | [PodInfoConfiguredAlerts](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/PodInfoConfiguredAlerts.swift) | |
| `0x02` | |`0x02` | | [PodInfoFaultEvent](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/PodInfoFaultEvent.swift) | [FaultEventCode](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/FaultEventCode), [LogEventErrorCode](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/LogEventErrorCode.swift) |
| `0x02` | |`0x03` | | [PodInfoDataLog](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/PodInfoDataLog.swift) | | |
| `0x02` | |`0x05` | | [PodInfoFault](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/PodInfoFault.swift) | | | |
| `0x02` | |`0x06` | | [PodInfoTester](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/PodInfoTester.swift) | | |
| `0x02` | |`0x46` | | [PodInfoResetStatus](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/PodInfoResetStatus.swift) | | |
| `0x02` | |`0x50` | | [PodInfoFlashLogRecent](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/PodInfoFlashLogRecent.swift) | | |
| `0x02` | |`0x51` | | [PodInfoFlashLogRecent](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/PodInfoFlashLogRecent.swift) | | |
| `0x03` | | | [Setup Pod](Command-03-Setup-Pod) | [ConfigurePodCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/ConfigurePodCommand.swift) | | |
| `0x06` | | | [Bad Nonce Error Response](Command-06-Error-response-bad-nonce) | [ErrorResponse](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/ErrorResponse.swift) | | Returned if there is a nonce resynchronisation request or error |
| `0x07` | | | [Assign ID](Command-07-Assign-ID) | [AssignAddressCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/AssignAddressCommand.swift) | |
| `0x08` | | | [Configure Delivery Flags](Command-08-Configure-Delivery-Flags) | [FaultConfigCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/FaultConfigCommand.swift)| | |
| `0x0E` | | `0x00` `0x01` `0x02` `0x03` `0x05` `0x06` `0x46` | [Get Status](Command-0E-Status-Request) | [GetStatusCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/GetStatusCommand.swift) | | |
| `0x11` | | | [Acknowledge Alerts](Command-11-Acknowledge-Alerts) | [AcknowledgeAlertCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/AcknowledgeAlertCommand.swift) | [AlertSlot](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/AlertSlot.swift) |
| `0x19` | | | [Configure Alerts](Command-19-Configure-Alerts) | [ConfigureAlertsCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/ConfigureAlertsCommand.swift) | [AlertSlot](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/AlertSlot.swift) | |
| `0x1A` | | `Common` | [Insulin Schedule](Command-1A-Insulin-Schedule)|[SetInsulinScheduleCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/SetInsulinScheduleCommand.swift) | | |
| `0x1A` | | `0x00` | [Basal](Command-1A-Table-0) | | [BasalSchedule](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/BasalSchedule.swift), [BasalDeliveryTable](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/BasalDeliveryTable.swift) | |
| `0x1A` | `0x13` | | [Basal Extra](Command-13-Extra-Basal) | [BasalScheduleExtraCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/BasalScheduleExtraCommand.swift) | | |
| `0x1A` | | `0x01` | [Temp Basal](Command-1A-Table-1) | | [BasalDeliveryTable](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/BasalDeliveryTable.swift) | | |
| `0x1A` | `0x16`  | | [Temp Basal Extra](Command-16-Temp-Basal) | [TempBasalExtraCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/TempBasalExtraCommand.swift)| | | |
| `0x1A` | | `0x02` | [Bolus](Command-1A-Table-2) | | | |
| `0x1A` | `0x17` | | [Bolus Extra](Command-17-Bolus-extra) | [BolusExtraCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/BolusExtraCommand.swift) | | |
| `0x1C` | | | [Deactivate Pod](Command-1C-Deactivate-Pod) | [DeactivatePodCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/DeactivatePodCommand.swift) | | |
| `0x1D` | | |[Pod Status Response](Command-1D-Status-response) | [StatusResponse](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/StatusResponse.swift) | |[0x0E](Command-0E-Status-Request) with type = 0x00, [0x1A](Command-1A-Insulin-Schedule) | 
| `0x1E` | | | [Diagnose Pod](Command-1E-Diagnose-Pod) | Not implemented | | |
| `0x1F` | | | [Cancel Delivery](Command-1F-Cancel-Request) | [CancelDeliveryCommand](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/MessageTransport/MessageBlocks/CancelDeliveryCommand.swift) | [AlertSlot](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/AlertSlot.swift) | |
