Fault events are non-recoverable fatal errors that result in a screeching faulted Pod.


### Important sidenote:
Pods always perform safety checks and if a potential problem is found, the pod will abort itself by screaming and stopping the insulin delivery.

_During our extensive tests after getting every command properly working, we had many failures after 2 days due to these safety checks. it needed to recover within 30 minutes else the the Pod would scream. This was mostly due to the much higher number of commands we are issuing to the Pod, without giving the Pod a 30 minute recover time (with a normal basal period for example). To solve this a new pod starts with a debug mode setting of a Pod which ignores ONLY the safety checks of this typical 30 minute time recovery. These are the 096-106 errors which we had mostly near the end of development of the rileylink_ios testing._


All fault event codes that have been found in the Pod's firmware are also located here to re-use in the issue report when a Pod fails:

https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/FaultEventCode.swift

There is also another wiki describing PDM Pod errors:
https://forum.fudiabetes.org/t/omnipod-alarm-explanations/3022

### PDM fault codes
Omnipod alarm codes on the PDM are displayed under Alarm History. The alarm number is a sequence of 2 digits, followed by 5 digits, followed by another 5 digits, and ending with 3 digits.

`XX-12345-12345-YYY`

The only numbers that matter are the first 2 (XX) and the last 3 (YYY). The middle numbers tell Lot number and Pod ID or something internal to Insulet. They don’t have anything to do with actually identifying the failure.

There are only 3 different prefixes (XX) you can get at the beginning:

* 17 - occlusion
* 19 - pod error
* 11 - PDM error

So 17, 19, or 11 tells you the general type of error.

Now, on the last 3 digits (YYY), it gets somewhat nebulous because Insulet tech support is not part of the Insulet company, it is outsourced. In the PDM column is a list gathered how to explain the error from previous discussions with tech support reps.

The digit YYY decimal value should for non-PDM faults be the same values as displayed in the current Replace Pod screen for Internal pod fault

Normal pod use can still give these 3 internal pod faults, which are not eligible for a replacement Pod:
* 028, Pod expired
* 024, Empty reservoir
* 000, Occlusion fault

In other cases you can use the PDM description below or just call it a Pod Error.

|Internal Pod Fault | Hex | Firmware discovery | PDM description |
| ---| ----- | --------------- | ----------- |
| 000 | 00 | | Occlusion |
| 001 | 01 | Flash erase failed |  |
| 002 | 02 | Flash store failed |  |
| 003 | 03 | Basal subcommand table corruption |  |
| 004 | 04 |  |  |
| 005 | 05 | Corruption in byte_720 |  |
| 006 | 06 | Data corruption error in test_RTC_interrupt or BE3 pump table |  |
| 007 | 07 | RTC interrupt handler called with inconsistent state |  |
| 008 | 08 | Bad value > 8 |  |
| 009 | 09 |  |  |
| 010 | 0A | Corruption in byte_BF0 |  |
| 011 | 0B | Temp basal subcommand table corruption |  |
| 012 | 0C |  |  |
| 013 | 0D | Reset due to COP |  |
| 014 | 0E | Reset due to illegal opcode |  |
| 015 | 0F | Reset due to illegal address |  |
| 016 | 10 | Reset due to SAWCOP | Safety check, insulin delivery stopped |
| 017 | 11 | Corruption in byte_866 |  |
| 018 | 12 | Reset due to LVD | static electricity |
| 019 | 13 | Message length too long |  |
| 020 | 14 | Problem in big_routine_3 | Occlusion detected |
| 021 | 15 | Corruption in word_129 table/word_86A/dword_86E |  |
| 022 | 16 | Corruption in byte_868 | Safety check, insulin delivery stopped |  |
| 023 | 17 | Corruption in a validated table |  |
| 024 | 18 | Reservoir empty or exceeded maximum pulse delivery | Empty reservoir |
| 025 | 19 | Bad Power Switch Array Status and Control Register value 1 before starting pump |  |
| 026 | 1A | Bad Power Switch Array Status and Control Register value 2 before starting pump |  |
| 027 | 1B | Bad LOADCNTH value when running pump |  |
| 028 | 1C | Exceeded maximum Pod life of 80 hours | Pod expired |
| 029 | 1D | Unexpected internal state command_1A_schedule_parse_routine_wrapper |  |
| 030 | 1E | Unexpected commissioned state in status and control register upon reset |  |
| 031 | 1F | Sum mismatch for word_129 table |  |
| 032 | 20 | Validate encoder count error when bolusing |  |
| 033 | 21 | Bad timer variable state |  |
| 034 | 22 | Unexpected RTC Modulo Register value during reset |  |
| 035 | 23 | Problem in calibrate_timer_case_3 |  |
| 036 | 24 |  |  |
| 037 | 25 | RTC interrupt handler unexpectedly called |  |
| 038 | 26 |  |  |
| 039 | 27 | Failed to set up 2 hour alert for tank fill operation |  |
| 040 | 28 | Bad arg or state in update_insulin_variables, verify_and_start_pump or main_loop_control_pump |  |
| 041 | 29 | Alert #0 auto-off timeout |  |
| 042 | 2A | Alert #1 auto-off timeout |  |
| 043 | 2B | Alert #2 auto-off timeout |  |
| 044 | 2C | Alert #3 auto-off timeout |  |
| 045 | 2D | Alert #4 auto-off timeout |  | 
| 046 | 2E | Alert #5 auto-off timeout |  |
| 047 | 2F | Alert #6 auto-off timeout |  |
| 048 | 30 | Alert #7 auto-off timeout |  |
| 049 | 31 | Incorrect pod state for command or error during insulin command setup |  |
| 050 | 32 | Bad value during startup testing |  |
| 051 | 33 | Connected Pod command timeout |  |
| 052 | 34 | Reset from unknown cause | static electricity |
| 053 | 35 |  |  |
| 054 | 36 | Flash initialization error |  |
| 055 | 37 |  |  |
| 056 | 38 | Unexpected byte_358 value |  |
| 057 | 39 | Problem with LOAD1/LOAD2 |  |
| 058 | 3A | A > 7 in message processing |  |
| 059 | 3B | SAW reset testing fail |  |
| 060 | 3C | 402D is 'Z' - test in progress |  |
| 061 | 3D | Problem with pump anchor |  |
| 062 | 3E | Flash initialization or write error |  |
| 063 | 3F |  |  |
| 064 | 40 | validate_encoder_count too high, mostly caused by low battery state after 3 days | interruption in the flow of insulin |
| 065 | 41 | validate_encoder_count excessive variance |  |
| 066 | 42 | validate_encoder_count too low | safety check, delivery problem inside the pod not on the site |
| 067 | 43 | validate_encoder_count problem |  |
| 068 | 44 | check_LOAD_voltage open wire 1 problem | unlabelled per tech support, insulin deliver stops |
| 069 | 45 | check_LOAD_voltage open wire 2 problem | software or hardware failure in pod |
| 070 | 46 | Problem with LOAD1/LOAD2 |  |
| 071 | 47 | Problem with LOAD1/LOAD2 |  |
| 072 | 48 | Bad timer calibration |  |
| 073 | 49 | Bad timer values, COP timer ratio bad |  |
| 074 | 4A | Bad timer values |  |
| 075 | 4B | ICS trim too close to 0x1FF |  |
| 076 | 4C | find_best_trim_value problem |  |
| 077 | 4D | Bad set_TPM1_multi_cases value |  |
| 078 | 4E | SAW trim error | safety check, delivery problem inside the pod not on the site |
| 079 | 4F | Unexpected TXSCR2 RF Tranmission Error Flag set during reset |  |
| 080 | 50 |  | static electricity |
| 081 | 51 | Bad check_SDIRH and byte_11F state before starting pump |  |
| 082 | 52 | TXOK issue in process_input_buffer |  |
| 083 | 53 | Wrong word_107 value during input message processing |  |
| 084 | 54 | Packet frame length too long |  |
| 085 | 55 | Unexpected IRQ high in timer_tick |  |
| 086 | 56 | unexpected IRQ low in timer_tick |  |
| 087 | 57 | Corrupt constants table at byte_37A[] or flash byte_4036[] |  |
| 088 | 58 | Bad argument to update_37A_table |  |
| 089 | 59 | Error updating constants byte_37A table |  |
| 090 | 5A | big_routine_1 too high for occlusion detection | Occlusion detected |
| 091 | 5B | Load table corruption |  |
| 092 | 5C | Prime open count too low | problem with a safety check occurred |
| 093 | 5D | Bad byte_109 value |  |
| 094 | 5E | Write flash byte to disable flash security failed |  |
| 095 | 5F | Two check_LOAD_voltage failures before starting pump |  |
| 096 | 60 | big_routine_1 startup problem 1 |  |
| 097 | 61 | big_routine_1 startup problem 2 |  |
| 098 | 62 | big_routine_1 excess timeouts 1 |  |
| 099 | 63 |  |  |
| 100 | 64 |  |  |
| 101 | 65 |  |  |
| 102 | 66 | big_routine_1 excess timeouts 2 | insulin delivery has stopped, change site |
| 103 | 67 | big_routine_1 excess timeouts 3 | insulin delivery has stopped, change site |
| 104 | 68 | big_routine_1 pulse issue | insulin delivery has stopped, change site |
| 105 | 69 | big_routine_1 bolus problem | insulin delivery has stopped, change site |
| 106 | 6A | big_routine_1 above threshold | insulin delivery has stopped, change site |
| 107 | 6B |  |
| 108 | 6C |  |
| 109 | 6D |  |
| 110 | 6E |  |
| 111 | 6F |  |
| 112 | 70 |  |
| 113 | 71 |  |
| 114 | 72 |  |
| 115 | 73 |  |
| 116 | 74 |  |
| 117 | 75 |  |
| 118 | 76 |  |
| 119 | 77 |  |
| 120 | 78 |  |
| 121 | 79 |  |
| 122 | 7A |  |  |
| 123 | 7B |  |  |
| 124 | 7C |  |  |
| 125 | 7D |  |  |
| 126 | 7E |  |  |
| 127 | 7F |  |  |
| 128 | 80 | Basal under infusion |  |
| 129 | 81 | Basal over infusion |  |
| 130 | 82 | Temp basal under infusion |  |
| 131 | 83 | Temp basal over infusion |  |
| 132 | 84 | Bolus under infusion |  |
| 133 | 85 | Bolus over infusion |  |
| 134 | 86 | Basal over infusion pulse |  |
| 135 | 87 | Temp basal over infusion pulse |  |
| 136 | 88 | Bolus over infusion pulse |  |
| 137 | 89 | Immediate bolus under infusion pulse |  |
| 138 | 8A | Extended bolus over infusion pulse |  |
| 139 | 8B | Corruption of $283/$2E3/$315 tables |  |
| 140 | 8C |  |  |
| 141 | 8D | Bad input value to verify_and_start_pump |  |
| 142 | 8E | Pump request 5 with basal IST not set or temp basal IST set |  |
| 143 | 8F | Command $1A parse routine unexpected failed |  |
| 144 | 90 | Bad value for $283/$2E3/$315 table specification |  |
| 145 | 91 | Pump request 1 with temp basal IST not set |  |
| 146 | 92 | Pump request 2 with temp basal IST not set |  |
| 147 | 93 | Pump request 3 and bolus IST not set when about to pulse |  |
| 148 | 94 | |  |
| 149 | 95 | Bad table specifier in 1A insulin command |  |
| 150 | 96 | Bad variable state in clear_Bolus_IST2_and_vars |  |
| 151 | 97 | Bad variable state in maybe_inc_33D |  |