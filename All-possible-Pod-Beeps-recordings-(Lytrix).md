# All possible beep types

Regarding alarms:
Many alarms (such as Auto-off) will escalate and result in deactivation of the active Pod if ignored. Be sure to respond to all alarms when they occur.


Following the https://github.com/openaps/openomni/wiki/Command-1F-Cancel-Request command:

These are all possible audio nibbles:
https://soundcloud.com/eelke-jager/sets/omnipod-beeps

* `0`  No sound
* `1` _BeepBeepBeepBeep_ https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-1.wav
* `2` _BipBeep BipBeep BipBeep BipBeep_ : **Pod End-of-Service** https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-2.wav
* `3` _BipBip_ **Pod start/Pod end** https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-3.wav
* `4` _Beep_ **Low Reservoir** https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-4.wav
* `5` _BeepBeepBeep_ **Suspend in progress** https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-5.wav
* `6` _Beeeeeep_ **Suspend time ended** https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-6.wav
* `7` _BipBipBip BipBipBip_ **Timer limit** https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-7.wav
* `8` _BeeepBeeep_ https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-8.wav