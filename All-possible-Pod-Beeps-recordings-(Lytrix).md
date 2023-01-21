# All possible beep types

The audio files can be listened to here:
https://soundcloud.com/eelke-jager/sets/omnipod-beeps

These were captured by using a Rileylink and changing the beep type nibble value and issuing a cancel command to test:
https://github.com/ps2/rileylink_ios/blob/dev/OmniKit/OmnipodCommon/MessageBlocks/CancelDeliveryCommand.swift#L37

* `0x1` _BeepBeepBeepBeep_ https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-1.wav
* `0x2` _BipBeep BipBeep BipBeep BipBeep_ https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-2.wav
* `0x3` _BipBip_  https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-3.wav
* `0x4` _Beep_ https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-4.wav
* `0x5` _BeepBeepBeep_  https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-5.wav
* `0x6` _Beeeeeep_ https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-6.wav
* `0x7` _BipBipBip BipBipBip_ https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-7.wav
* `0x8` _BeeepBeeep_ https://github.com/openaps/openomni/tree/master/analysis/audio_recordings/1f-nibble-8.wav

Byte types for 0xB (_BeepBeep_), 0xC (_Beeep_), 0xD (_BipBeeeeep_) and 0xE (five second continuous beep if pod is suspended) were not captured.

Beep types 0x0, 0x9 & 0xA are either silent (when used with [[Command-1F-Cancel-Request]]) or
returns an Error Response code 7 (when used with [[Command-19-Configure-Alerts]] or [[Command-1E-Beep-Configure]]).

Beep type 0xF will either create a screamer with a 055 pod fault
(when used with [[Command-1F-Cancel-Request]] or
emits no beeps (when used with [[Command-19-Configure-Alerts]] or [[Command-1E-Beep-Configure]]).