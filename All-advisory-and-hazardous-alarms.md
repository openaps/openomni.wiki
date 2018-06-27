# All advisory and hazardous alarms

| Type | Nibble | Phonetic name | Alarm description | Beep pattern | Audio file |
| ---- | ---- | ---- | ---- | --- | --- |
| -  | `0` | No sound |  | | |
| - | `1` |_BeepBeepBeepBeep_ | | | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-1.wav |
| Advisory | `2` |_BipBeep BipBeep BipBeep BipBeep_ | **End of insulin suspend. Press OK to resume basalrate delivery.** | 2 sets of beeps every minute for 3 minutes. | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-2.wav |
| Advisory | `2` |_BipBeep BipBeep BipBeep BipBeep_ | **Auto off. Remove Pod now.** |  2 sets of beeps every minute for 15 minutes. Escalates to Auto-off hazard alarm if not acknowledged within 15 minutes. | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-2.wav |
| Advisory | `2` |_BipBeep BipBeep BipBeep BipBeep_ | **Low reservoir. Replace Pod soon.** | 2 sets of beeps every minute for 3 minutes. Repeats every 60 minutes until acknowledged. Escalates to Empty reservoir hazard alarm when empty. |https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-2.wav |
| Advisory | `2` |_BipBeep BipBeep BipBeep BipBeep_ | **Pod expiration advisory. Change Pod now.** | 2 sets of beeps repeat periodically. Repeats every 15 minutes during the last hour of the Pod' s life and is independent of the Expiration notification that you can set. Escalates to Pod expired hazard alarm. | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-2.wav |
| Acknowledge | `3` |_BipBip_ | **Pod start/Pod end** | | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-3.wav |
| - | `4` |_Beep_ | **Pod in Suspended mode** | Beeps every 15 minutes | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-4.wav |
| - | `5` |_BeepBeepBeep_ | **Suspend in progress** | | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-5.wav |
| Acknowledge | `6` | _Beeeeeep_ | **Cancel Temp Basal** | | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-6.wav
| - | `7` |_BipBipBip BipBipBip_ | **Timer limit** | | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-7.wav |
| - | `8`| _BeeepBeeep_ | | | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-8.wav |
| Hazardous | | _Beeeee...eeep_ | **Replace pod** | Continuous tone |  https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-F.wav|
| Hazardous | | _Beeeee...eeep_ | **Empty reservoir. Insulin delivery stopped.** | Continuous tone |  https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-F.wav|
| Hazardous | | _Beeeee...eeep_ | **Pod expired. Insulin delivery stopped. Change Pod now.** | Continuous tone |  https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-F.wav|
| Hazardous | | _Beeeee...eeep_ | **Occlusion detected. Insulin delivery stopped. Change Pod now.** | Continuous tone | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-F.wav|
| Hazardous | | _Beeeee...eeep_ | **Pod Error. Insulin delivery stopped. Change Pod now.** | Continuous tone | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-F.wav|
| Hazardous | | _Beeeee...eeep_ | **System Error. Remove Pod now.** | Continuous tone | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-F.wav|
| Hazardous | | _Beeeee...eeep_ | **Pod deactivation required. Press "Ok" to deactivate. This alarm occurs after a PDM error occurs that requires the user to reset the date and time.** | Continuous tone | https://github.com/openaps/openomni/blob/master/audio_recordings/1f-nibble-F.wav|