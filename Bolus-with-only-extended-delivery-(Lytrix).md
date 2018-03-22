Originally named "Bolus with only temp delivery" 

## 1,0U Bolus with only Extended Delivery of 1,0U for 1 Hour
Original comment was "Temp bolus 1,0 after canceling every temps"
```
Originally commented as "1,0 bolus, 0,50 temp 1 hr", appears to be a 1,0U extended bolus for 1 hour
1a 10 c50d9eec 02 0017 03 0000 0000 0000 100a 17 0d 3c 0000 0003 70 0b 2f54 e348 5a06 2cdd 0e00 62

Originally commented as "1,0 bolus temp 1 hr", a 1,0U extended bolus for 1 hour
1a 10 2d312781 02 0017 03 0000 0000 0000 100a 17 0d 3c 0000 0003 5c 04 2ff3 40ca ca2d 3b4b 6f33 ac

No original commenting, appears to be another example 1,0U extended bolus for 1 hour
1a 10 2d312781 02 0017 03 0000 0000 0000 100a 17 0d 3c 0000 0003 5c 13 bc3a 997e 3a43 3340 34eb e1
```

All of these 1A bolus command examples have a length of $10 and
thus have 2 *InsulinScheduleElements* (($10 - $C) / 2).
The first *InsulinScheduleElement* of `0000` specifies no immediate bolus amount to deliver
(which also means that previous two fields are also going to be `0000`).
The second *InsulinScheduleElement* of `100a` delivers
10 * 0,50U = 0,5U for two half hours which is the extended bolus of 1,0U over 1 hour.
The two *InsulinScheduleElements* values of `0000` & `100a`
generate an insulin schedule table of [0 10 10].

### Add temp basal 1,0 U/h for 1 Hour
Original comment above: "4th schema adds temp bolus setting (Lytrix)",
but this is actually a temp basal command (*TableNum* = `01`)
and doesn't seem like this example should be included in this file.
```
1a 0e 5b00d0da 01 0098 02 3840 000a 100a 160e 3c 0000 c801 12a8 2718 0274 716e 6d6a 138b 7e7d 85
```