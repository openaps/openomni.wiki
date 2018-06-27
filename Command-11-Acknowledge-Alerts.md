# The $11 Acknowledge Alerts Command

Command `$11` is the Acknowledge Alerts command. It has the following format:
```
11 05 NNNNNNNN MM
```
 * `11` (1 byte): *Mtype* value of $11 specifies an acknowledge alert command
 * `05` (1 byte): The acknowledge alert command has a fixed length of `05`
 * `NNNNNNNN` (4 bytes): *Nonce*, the 32-bit validator (random looking numbers)
 * `MM` (1 byte): mask of alert(s) to acknowledge (1 << alert#)

The alert #'s are those as set in [[Command 19 Configure Alerts]].

## Acknowledging a Low Reservoir Alert

In this example from [[Reservoir almost empty (50U) (Heltzel)]],
a Pod has dropped below its set 50U low reservoir alert limit
and displays
"Alarm shows: "Low reservoir: 48U. Click OK to cancel alarm."
Upon clicking OK, the PDM sends the following $11 command:
```
11 05 NNNNNNNN MM
11 05 2f9b5b2f 10
```
In this example, `MM` is `$10` or 1 << 4
and thus alert #4 is acknowledged (silenced).
Alert #4 corresponds to the alert that is
used for the low reservoir alert as configured during
Pod startup and low reservoir alert configuration
with an $19 command `IVXX` value of `$4c00` which has
alert # == '4', 'a' == 1 (active), 'b' == 1 (reservoir).
