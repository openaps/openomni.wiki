### Focussing on the schedule setup
```
Basal Extra Type:02 Bolus    4002 006b002dc6c0                          0280 015752a0     0596 01f3 60e8 0276 0262 5a00 
Basal Extra Type:03 All      4003 006801d905c0       002d 02625a00      0230 015752a0     0596 01f3 60e8 0276 0262 5a00 
```
If we take only the schedule BYTES:
### 0.4 : 0h00-4h ; 0.55 4-17h ;0.45 17h-00h
```
01f3 60e8 0276 0262
```
The schedule starts from 00:00

###  0.45:0 a 0h30
`01f3`
* `0`=1 x 0,5h
* `1`= << 1 
* `f`  not clear yet in this case 
* `3`= 3
calculation = 3 << 1 + 6 makes 

00:00 - 00:30 9x0.05 = 0.45 U

###  0.45:0 a 0h30
`60e8`
* `6` = 6+1 = 7x 0,5h = 3,5 hrs
* `0` = << 0
* `e` not known yet
* `8` = 8 x (0.05 units)

so for the next 7x 0.5 hours after the previous schedule:

* 00:30 - 01:00  8x0.05 = 0.4
* 01:00 - 01:30  8x0.05 = 0.4
*                  = 0.8 U/h
* 01:30 - 02:00 8x0.05 = 0.4
* 02:00 - 02:30 8x0.05 = 0.4
* 02:30 - 03:00 8x0.05 = 0.4
* 03:00 - 03:30 8x0.05 = 0.4
* 03:30 - 04:00 8x0.05 = 0.4