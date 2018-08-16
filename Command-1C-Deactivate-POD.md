The PDM sends Command 1C to the POD after request (1E type of several status from the POD ).
This command deactivates the POD completely.

Body : 4 bytes . Nonce 

Example of last messages before deactivate:
* #11 PDM 0e(1)->Get Status type 01
* #12 POD 02(19)->Resp02:01000000000000000000000000000000000000
* #11 PDM 0e(1)->Get Status type 46
* #11 PDM 0e(1)->Get Status type 50
* #11 PDM 0e(1)->Get Status type 51
* #11 PDM 1c(4)->0x1C:Deactivate POD Nonce:a1dc7c8a(0) 

Some examples:
* `1c 04 ee6c fd72 8352` [[normal deactivation|https://github.com/openaps/openomni/wiki/Full-life-of-a-pod-%28omni-flo%29]]
* `1c 04 96cd dee7 81e4` [[normal deactivation|https://github.com/openaps/openomni/wiki/Change-and-activate-new-Pod-packets-%28yeagerm%29]]
* `1c 04 0f7d c405 8344` [[normal deactivation|Deactivate-POD-Normally-(Lytrix)]]
* `1c 04 5615 71ca 8061` [[running out of insulin|Deactivate-POD-after-running-out-of-Insulin-(Lytrix)]]
* `1c 04 9171 dd42 0280` [[deactivate after 8 hours|https://github.com/openaps/openomni/wiki/Shutdown-screaming-pod-%28ps2%29]]
* `1c 04 9df6 1349 8049` [[deactivate after 8 hours|https://github.com/openaps/openomni/wiki/Shutdown-screaming-pod-%28ps2%29]]
* `1c 04 1793 f587 82e8` [[deactivate when flatline pump|https://github.com/openaps/openomni/wiki/Flatline-Beeeeeep-POD-%28Lytrix%29]]