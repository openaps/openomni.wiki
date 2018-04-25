Command 1E is a diagnose command: check alarm from the POD. It has the following format:

```
1e 04 AABBCCDD
```
 * `1e` (1 byte): mtype
 * `04` (1 byte): length (fixed)
 * `AABBCCDD` (4 bytes), some observed value are $02407c7c or $0e407c7c

The last 4 bits of `AA` seems to be type of alarm:
 * 2 : Beeeeep Beep Beeeeep Beep
 * E : Beeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeep  


The `BB` byte corresponds to `RR` Reminder byte in the [$13 Basal Schedule](Command-13-Extra-Basal) command.

The `CC` byte corresponds to `RR` Reminder byte in the [$16 Temp Basal](Command-16-Temp-Basal) command.

The `DD` byte corresponds to `RR` Reminder byte in the [$17 Bolus Extra](Command-17-Bolus-extra) command.
