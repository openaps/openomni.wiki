# All Beep Types

The [[0x19 Configure Alerts|Command-19-Configure-Alerts]],
[[0x1E Beep Configure|Command-1E-Beep-Configure]],
[[0x1F Cancel|Command-1F-Cancel-Request]]
commands all specify a beep type.
This document describes all the possible beep types and
has audio recordings for the more common values.
These audio files were captured by changing the beep type nibble value and issuing a
[cancel command](https://github.com/ps2/rileylink_ios/blob/dev/OmniKit/OmnipodCommon/MessageBlocks/CancelDeliveryCommand.swift#L37) to test.
These audio files recorded by Eelke Jager can be found [here](https://soundcloud.com/eelke-jager/sets/omnipod-beeps).

* `0x0` Silent or error response depending on command and circumstances (see below)
* `0x1` _BeepBeepBeepBeep_ [audio recording, beep type 1](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-1.wav)
* `0x2` _BipBeep BipBeep BipBeep BipBeep_ [audio recording, beep type 2](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-2.wav)
* `0x3` _BipBip_  [audio recording, beep type 3](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-3.wav)
* `0x4` _Beep_ [audio recording, beep type 4](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-4.wav)
* `0x5` _BeepBeepBeep_ [audio recording, beep type 5](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-5.wav)
* `0x6` _Beeeeeep_ [audio recording, beep type 6](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-6.wav)
* `0x7` _BipBipBip BipBipBip_ [audio recording, beep type 7](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-7.wav)
* `0x8` _BeeepBeeep_ [audio recording, beep type 8](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-8.wav)
* `0x9` Not used, but same behavior as `0x0`
* `0xA` Not used, but same behavior as `0x0`
* `0xB` _BeepBeep_ (no audio recording available)
* `0xC` _Beeep_ (no audio recording available)
* `0xD` _BipBeeeeep_ (no audio recording available)
* `0xE` Five second beep __if pod is currently suspended__ (no audio recording available)
* `0xF` Silent for [[0x1E Beep Configure|Command-1E-Beep-Configure]] & [[0x19 Configure Alerts|Command-19-Configure-Alerts]], but will generate a 0x37 pod fault for [[0x1F Cancel|Command-1F-Cancel-Request]]!

Beep types 0x0, 0x9 & 0xA (as well as 0xE when the pod isn't currently suspended) will have no beeps or errors when used
in a [[0x19 Configure Alerts Command|Command-19-Configure-Alerts]] with an `a` bit of 0 or
in a [[0x1F Cancel Command|Command-1F-Cancel-Request]],
but will return a [[0x6 Error Response|Command-06-Error-Response]], code 7
if used
in a [[0x19 Configure Alerts Command|Command-19-Configure-Alerts]] with an `a` bit of 1 or
in a [[0x1E Beep Configure Command|Command-1E-Beep-Configure]].