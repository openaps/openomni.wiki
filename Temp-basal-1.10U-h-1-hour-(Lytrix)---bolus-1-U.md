## Temp basal 1.10U/h 1hr
```
1a 0e 4b52 1bfe 01 009b 02 3840 000b 100b 16 0e 3c 0000 dc00 f9b0
```
## Added 1U bolus on top of temp basal
```
1a 0e 7df6 d6f3 02 006a 01 0140 0014 0014 17 0d 3c 00c8 0003 0d40
```

* `1a` insulin schedule
* `0e` length of message
* `4b521bfe` nonce
* `01` Temp basal `02` bolus
* `009b` `006a` checksum
* `02` / `01` Duration in x 0.5 hr
* `3840` standard basal setting (=max 14400 decimal= 4 hr) or `0140` 
* `000b` unit = 11x0.05 = 0.55 x 2 = 1.10 U/h or 0014 = 1x20*0,05 = 1 Unit
* `100b` schedule = 1 + 1 + 0 x 11 x 0.05 = 1.10 for 1 hour from now
* `16` temp basal sub message
* `0e` message length

* `3c` sync check?
* `0000` no bolus or `00c8`
* `dc00` or `0003`
* `f9b0` or `0d40`