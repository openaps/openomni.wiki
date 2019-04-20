# Fault event error codes

Fault events are non-recoverable fatal errors that result in a screeching faulted Pod.

All fault event codes that have been found in the Pod's firmware are also located here to re-use in the issue report when a Pod fails:

https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/FaultEventCode.swift

There is also another wiki describing PDM Pod errors:
https://forum.fudiabetes.org/t/omnipod-alarm-explanations/3022

This wiki describes the following:
Omnipod alarm codes on the PDM are displayed under Alarm History. The alarm number is a sequence of 2 digits, followed by 5 digits, followed by another 5 digits, and ending with 3 digits.

`XX-12345-12345-YYY`

The only numbers that matter are the first 2 (XX) and the last 3 (YYY). The middle numbers tell Lot number and Pod ID or something internal to Insulet. They don’t have anything to do with actually identifying the failure.

There are only 3 different prefixes (XX) you can get at the beginning:

* 17 - occlusion
* 19 - pod error
* 11 - PDM error

So 17, 19, or 11 tells you the general type of error.

Now, on the last 3 digits (YYY), it gets somewhat nebulous because Insulet tech support is not part of the Insulet company, it is outsourced. Here is a list gathered from previous discussions with tech support reps:

* 000 - occlusion
* 016 - safety check, insulin delivery stopped
* 064 - interruption in the flow of insulin
* 066 - safety check, delivery problem inside the pod not on the site; (pod software or hardware error)
* 068 - unlabeled per tech support, insulin deliver stops, siren ON
* 069 - software or hardware failure in pod
* 078 - safety check, delivery problem inside the pod not on the site
* 080, 018, 052 - static electricity
* 092 - problem with a safety check occurred
* (pods always perform safety checks and if a potential problem is found, the pod will abort itself)
* 103,104,105,106 - insulin delivery has stopped, change site
(the pod is not able to keep delivering, the error indicates a site issue, but that is not definite)

The digit YYY decimal value should for non-PDM faults be the same values as displayed in the current Replace Pod screen for Internal pod fault DDD in case when the fault was not for:
* Pod expired
* Empty reservoir
* Occlusion fault

| Pod fault | Description |
| ----- | --------------- |
| 01 | Flash erase failed |
| 02 | Flash store failed |
| 03 | Basal subcommand table corruption |
| 04 |  |
| 05 | Corruption in byte_720 |
| 06 | Data corruption error in test_RTC_interrupt or BE3 pump table |
| 07 | RTC interrupt handler called with inconsistent state |
| 08 | Bad value > 8 |
| 09 |  |
| 0A | Corruption in byte_BF0 |
| 0B | Temp basal subcommand table corruption |
| 0C |  |
| 0D | Reset due to COP |
| 0E | Reset due to illegal opcode |
| 0F | Reset due to illegal address |
| 10 | Reset due to SAWCOP |
| 11 | Corruption in byte_866 |
| 12 | Reset due to LVD |
| 13 | Message length too long |
| 14 | Problem in big_routine_3 |
| 15 | Corruption in word_129 table/word_86A/dword_86E |
| 16 | Corruption in byte_868 |
| 17 | Corruption in a validated table |
| 18 | Reservoir empty or exceeded maximum pulse delivery |
| 19 | Bad Power Switch Array Status and Control Register value 1 before starting pump |
| 1A | Bad Power Switch Array Status and Control Register value 2 before starting pump |
| 1B | Bad LOADCNTH value when running pump |
| 1C | Exceeded maximum Pod life of 80 hours |
| 1D | Unexpected internal state command_1A_schedule_parse_routine_wrapper |
| 1E | Unexpected commissioned state in status and control register upon reset |
| 1F | Sum mismatch for word_129 table |
| 20 | Validate encoder count error when bolusing |
| 21 | Bad timer variable state |
| 22 | Unexpected RTC Modulo Register value during reset |
| 23 | Problem in calibrate_timer_case_3 |
| 24 |  |
| 25 | RTC interrupt handler unexpectedly called |
| 27 | Failed to set up 2 hour alert for tank fill operation |
| 28 | Bad arg or state in update_insulin_variables, verify_and_start_pump or main_loop_control_pump |
| 29 | Alert #0 auto-off timeout |
| 2A | Alert #1 auto-off timeout |
| 2B | Alert #2 auto-off timeout |
| 2C | Alert #3 auto-off timeout |
| 2D | Alert #4 auto-off timeout |
| 2E | Alert #5 auto-off timeout |
| 2F | Alert #6 auto-off timeout |
| 30 | Alert #7 auto-off timeout |
| 31 | Incorrect pod state for command or error during insulin command setup |
| 32 | Bad value during startup testing |
| 33 | Connected Pod command timeout |
| 34 | Reset from unknown cause |
| 35 |  |
| 36 | Flash initialization error |
| 38 | Unexpected byte_358 value |
| 39 | Problem with LOAD1/LOAD2 |
| 3A | A > 7 in message processing |
| 3B | SAW reset testing fail |
| 3C | 402D is 'Z' - test in progress |
| 3D | Problem with pump anchor |
| 3E | Flash initialization or write error |
| 3F |  |
| 40 | validate_encoder_count too high |
| 41 | validate_encoder_count excessive variance |
| 42 | validate_encoder_count too low |
| 43 | validate_encoder_count problem |
| 44 | check_LOAD_voltage open wire 1 problem |
| 45 | check_LOAD_voltage open wire 2 problem |
| 46 | Problem with LOAD1/LOAD2 |
| 47 | Problem with LOAD1/LOAD2 |
| 48 | Bad timer calibration |
| 49 | Bad timer values | COP timer ratio bad |
| 4A | Bad timer values |
| 4B | ICS trim too close to 0x1FF |
| 4C | find_best_trim_value problem |
| 4D | Bad set_TPM1_multi_cases value |
| 4E | SAW trim error |
| 4F | Unexpected TXSCR2 RF Tranmission Error Flag set during reset |
| 50 |  |
| 51 | Bad check_SDIRH and byte_11F state before starting pump |
| 52 | TXOK issue in process_input_buffer |
| 53 | Wrong word_107 value during input message processing |
| 54 | Packet frame length too long |
| 55 | Unexpected IRQ high in timer_tick |
| 56 | unexpected IRQ low in timer_tick |
| 57 | Corrupt constants table at byte_37A[] or flash byte_4036[] |
| 58 | Bad argument to update_37A_table |
| 59 | Error updating constants byte_37A table |
| 5A | big_routine_1 too high for occlusion detection |
| 5B | Load table corruption |
| 5C | Prime open count too low |
| 5D | Bad byte_109 value |
| 5E | Write flash byte to disable flash security failed |
| 5F | Two check_LOAD_voltage failures before starting pump |
| 60 | big_routine_1 startup problem 1 |
| 61 | big_routine_1 startup problem 2 |
| 62 | big_routine_1 excess timeouts 1 |
| 63 |  |
| 64 |  |
| 65 |  |
| 66 | big_routine_1 excess timeouts 2 |
| 67 | big_routine_1 excess timeouts 3 |
| 68 | big_routine_1 pulse issue |
| 69 | big_routine_1 bolus problem |
| 6A | big_routine_1 above threshold |
| 6B |  |
| 6C |  |
| 6D |  |
| 6E |  |
| 6F |  |
| 70 |  |
| 71 |  |
| 72 |  |
| 73 |  |
| 74 |  |
| 75 |  |
| 76 |  |
| 77 |  |
| 78 |  |
| 79 |  |
| 7A |  |
| 7B |  |
| 7C |  |
| 7D |  |
| 7E |  |
| 7F |  |
| 80 | Basal under infusion |
| 81 | Basal over infusion |
| 82 | Temp basal under infusion |
| 83 | Temp basal over infusion  |
| 84 | Bolus under infusion |
| 85 | Bolus over infusion |
| 86 | Basal over infusion pulse |
| 87 | Temp basal over infusion pulse |
| 88 | Bolus over infusion pulse |
| 89 | Immediate bolus under infusion pulse |
| 8A | Extended bolus over infusion pulse |
| 8B | Corruption of $283/$2E3/$315 tables |
| 8D | Bad input value to verify_and_start_pump |
| 8E | Pump request 5 with basal IST not set or temp basal IST set |
| 8F | Command $1A parse routine unexpected failed |
| 90 | Bad value for $283/$2E3/$315 table specification |
| 91 | Pump request 1 with temp basal IST not set |
| 92 | Pump request 2 with temp basal IST not set |
| 93 | Pump request 3 and bolus IST not set when about to pulse |
| 94 | |
| 95 | Bad table specifier in 1A insulin command |
| 96 | Bad variable state in clear_Bolus_IST2_and_vars |
| 97 | Bad variable state in maybe_inc_33D |