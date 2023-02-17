# All possible beep types

The audio files can be listened to here:
https://soundcloud.com/eelke-jager/sets/omnipod-beeps

These were captured by using a Rileylink and changing the beep type nibble value and issuing a cancel command to test:
https://github.com/ps2/rileylink_ios/blob/dev/OmniKit/OmnipodCommon/MessageBlocks/CancelDeliveryCommand.swift#L37

* `0x1` _BeepBeepBeepBeep_ [audio recording, beep type 1](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-1.wav)
* `0x2` _BipBeep BipBeep BipBeep BipBeep_ [audio recording, beep type 2](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-2.wav)
* `0x3` _BipBip_  [audio recording, beep type 3](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-3.wav)
* `0x4` _Beep_ [audio recording, beep type 4](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-4.wav)
* `0x5` _BeepBeepBeep_ [audio recording, beep type 5](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-5.wav)
* `0x6` _Beeeeeep_ [audio recording, beep type 6](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-6.wav)
* `0x7` _BipBipBip BipBipBip_ [audio recording, beep type 7](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-7.wav)
* `0x8` _BeeepBeeep_ [audio recording, beep type 8](https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-8.wav)
* `0xB` _BeepBeep_ (no audio recording)
* `0xC` _Beeep_ (no audio recording)
* `0xD` _BipBeeeeep_ (no audio recording)
* `0xE` five second beep _only if pod currently suspended_ (no audio recording)

Beep types 0x0, 0x9 & 0xA will have no beeps or errors (when used with the [[0x1F Cancel Command|Command-1F-Cancel-Request]])
or will return an [[0x6 Error Response|Command-06-Error-Response]], code 7
(when used with either
the [[0x19 Configure Alerts Command|Command-19-Configure-Alerts]] or
the [[0x1E Beep Configure Command|Command-1E-Beep-Configure]]).

Beep type 0xF will generate a 0x37 pod fault
(when used with the [[0x1F Cancel Command|Command-1F-Cancel-Request]] or
will have no beeps or errors (when used with either
the [[0x19 Configure Alerts Command|Command-19-Configure-Alerts]] or
the [[0x1E Beep Configure Command|Command-1E-Beep-Configure]]).