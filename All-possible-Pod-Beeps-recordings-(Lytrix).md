# All possible beep types

Following the https://github.com/openaps/openomni/wiki/Command-1F-Cancel-Request command:

These are all possible audio nibbles:
https://soundcloud.com/eelke-jager/sets/omnipod-1f-cancel-beeps

* `0`  No sound
* `1` _BeepBeepBeepBeep_
`1f050505f9ab120304` https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-1.wav
* `2` _BipBeep BipBeep BipBeep BipBeep_ : **Pod End-of-Service**
`1f05bb6cc6ef220295` https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-2.wav
* `3` _BipBip_ **Pod start/Pod end**
`1f05330ca9ec320341` https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-3.wav
* `4` _Beep_ **Low Reservoir**
`1f057ac3649f420387` https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-4.wav
* `5` _BeepBeepBeep_ **Suspend in progress**
`1f05f6eef53c52804b` https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-5.wav
* `6` _Beeeeeep_ **Suspend time ended**
`1f05547cf99662028b` https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-6.wav
* `7` _BipBipBip BipBipBip_ **Timer limit**
  `1f05d9e33fff7200e7` https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-7.wav
* `8` _BeeepBeeep_`1f055d5225968201dd` https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-8.wav