The PDM sends Command 1C to the POD after request (1E type of several status from the POD ).
This command deactivates the POD completely.

`1c041793f587`

* `1c` Deactive pump command
* `04` body 4 bytes length of message
* `1793f587` nonce

Example of last messages before deactivate:
* #11 PDM 0e(1)->Get Status type 01
* #12 POD 02(19)->Resp02:01000000000000000000000000000000000000
* #11 PDM 0e(1)->Get Status type 46
* #11 PDM 0e(1)->Get Status type 50
* #11 PDM 0e(1)->Get Status type 51
* #11 PDM 1c(4)->0x1C:Deactivate POD Nonce:a1dc7c8a(0) 

Some examples:
* `1c 04 ee6cfd72` [[normal deactivation|https://github.com/openaps/openomni/wiki/Full-life-of-a-pod-%28omni-flo%29]]
* `1c 04 96cddee7` [[normal deactivation|https://github.com/openaps/openomni/wiki/Change-and-activate-new-Pod-packets-%28yeagerm%29]]
* `1c 04 0f7dc405` [[normal deactivation|Deactivate-POD-Normally-(Lytrix)]]
* `1c 04 561571ca` [[running out of insulin|Deactivate-POD-after-running-out-of-Insulin-(Lytrix)]]
* `1c 04 9171dd42` [[deactivate after 8 hours|https://github.com/openaps/openomni/wiki/Shutdown-screaming-pod-%28ps2%29]]
* `1c 04 9df61349` [[deactivate after 8 hours|https://github.com/openaps/openomni/wiki/Shutdown-screaming-pod-%28ps2%29]]
* `1c 04 1793f587` [[deactivate when flatline pump|https://github.com/openaps/openomni/wiki/Flatline-Beeeeeep-POD-%28Lytrix%29]]