The PDM sends Command 1C to the POD after request (1E type of several status from the POD .
It maybe the command to deactivate completely the POD.

Body : 4 bytes . Probably nonce (to be checked).

Example of last messages before deactivate:
* #11 PDM 0e(1)->Get Status type 01
* #12 POD 02(19)->Resp02:01000000000000000000000000000000000000
* #11 PDM 0e(1)->Get Status type 46
* #11 PDM 0e(1)->Get Status type 50
* #11 PDM 0e(1)->Get Status type 51
* #11 PDM 1c(4)->0x1C:Command unknown Could be a Nonce ? a1dc7c8a(-1) 