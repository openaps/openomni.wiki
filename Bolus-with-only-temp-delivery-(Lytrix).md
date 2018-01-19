### Temp bolus 1,0 after canceling every temps
4th schema adds temp bolus setting (Lytrix)
```
1a 10 c50d9eec 02 0017 03 0000 0000 0000 100a 17 0d 3c 0000 0003 70 0b 2f54 e348 5a06 2cdd 0e00 62 1,0 bolus, 0,50 temp 1 hr
1a 10 2d312781 02 0017 03 0000 0000 0000 100a 17 0d 3c 0000 0003 5c 04 2ff3 40ca ca2d 3b4b 6f33 ac 1,0 bolus temp 1 hr
1a 10 2d312781 02 0017 03 0000 0000 0000 100a 17 0d 3c 0000 0003 5c 13 bc3a 997e 3a43 3340 34eb e1
```
* `0000` 8hr nothing
* `0000` 8hr nothing
* `0000` 8hr nothing
* `100a` 1+1 * 10 (=a)*0,05 unit = 1,0 unit for 2x0,5hr

### add temp basal 1,0 1HR
```
1a 0e 5b00d0da 01 0098 02 3840 000a 100a 160e 3c 0000 c801 12a8 2718 0274 716e 6d6a 138b 7e7d 85
```