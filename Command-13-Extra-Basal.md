
Looking at:
https://github.com/openaps/openomni/wiki/Enable-Different-Preset-Basal-%28Lytrix%29

The 0x13 command is a subcommand of 0x1A for Temp Basal.

### 0,85 U/h from 0:00-01:00 and 1,5 U/h from 01:00-24:00
```
1a142e9aa5ea0003d9091de800081808f00ff00fd00f 13 1440
```
* '13'
* '1440'

### 1,5 U/h from 0:00-08:00 and 1,0 U/h from 08:00-24:00
```
1a12bef5c42d0002e30518900006f00ff00af00a 13 1440 0006
```

* '13'
* '1440'
* '0006'