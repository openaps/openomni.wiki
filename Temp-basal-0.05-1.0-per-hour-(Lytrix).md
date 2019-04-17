Different examples of really small basals to solve $6a and $69 event faults.

Basal rate is set to 0.1U/h

Issued a 0.05U/h basal for 0.5h at 20:32:35 and canceled after 1 minute (which will deliver effectively 0U)
```
1a LL NNNNNNNN 01 CCCC HH SSSS PPPP napp 16 LL BO MM NNNN XXXXXXXX YYYY ZZZZZZZZ
1a 0e b238ca0b 01 0079 01 3840 0000 0000 16 0e 3c 00 0005 15752a00 0005 15752a00
```

Issued a 0.1U/h basal for 0.5H at 20:37:45
```
1a LL NNNNNNNN 01 CCCC HH SSSS PPPP napp 16 LL BO MM NNNN XXXXXXXX YYYY ZZZZZZZZ
1a 0e 7f2bcdfb 01 007b 01 3840 0001 0001 16 0e 3c 00 000a 0aba9500 000a 0aba9500
```
Interestingly, the 0.05U was delivered 1 minute before the 30 minutes were over. The PDM stated: 0:01 when I heard the click.

Immediately canceled the temp basal and issued another 0.1U/h basal for 0.5h:
```
1a LL NNNNNNNN 01 CCCC HH SSSS PPPP napp 16 LL BO MM NNNN XXXXXXXX YYYY ZZZZZZZZ
1a 0e fbc856a6 01 007b 01 3840 0001 0001 16 0e 3c 00 000a 0aba9500 000a 0aba9500
```

Canceled the temp basal 1 minute before delivering, got this status command back with an extra CON(tinued):
```
1d SS 0PPPSNNN SSTTTTRR
1d 28 001a0800 00010bff 003c0f82f3857d0f82f3850e050e94000d0400000085ff801e
```

Immediately issued a 0.20U/h temp basal for 0.5h :
```
1a LL NNNNNNNN 01 CCCC HH SSSS PPPP napp 16 LL BO MM NNNN XXXXXXXX YYYY ZZZZZZZZ
1a 0e 0002163a 01 007d 01 3840 0002 0002 16 0e 3c 00 0014 055d4a80 0014 055d4a80
```

Canceled after delivering the first pulse and immediately issued the same 0.20U/h temp basal for 0.5h:
```
1a LL NNNNNNNN 01 CCCC HH SSSS PPPP napp 16 LL BO MM NNNN XXXXXXXX YYYY ZZZZZZZZ
1a 0e b68cf7a9 01 007d 01 3840 0002 0002 16 0e 3c 00 0014 055d4a80 0014 055d4a80
```