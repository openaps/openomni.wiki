> POD 01(21)->ResTid:PM 2.7.0/PI 2.7.0. State 02 Lot=a848(L43080) Tid=69202(T430594) RSSI=8d Pod Add=1f108959

***

The mtype 01 is a config response from the POD, which comes in several lengths. It can occur in response to request mtypes [[Command 03]], [[Command 07]], 30, 32, 35, 36, 39, 3A.

An example from [[Pod setup with known Lot and TID]]:

```
mtype 01 mlen 1b 13881008340a50 020700 020700 02 03 0000a377 0003ab37 1f00ee87
```

This message consists of fixed, hardcoded bytes `13 88 ... 0a 50` followed by PM version, PI version, 0x02, state byte, the Lot dword, TID dword, and pod address dword. These are 03, a377 (L41847), 3ab37 (# 240439) and 1f00ee87.

The mtype 01 message with len 15 is parsed slightly differently but also contains the Lot, TID, and pod address.  (Examples from [[Pairing 03]] and [[Pod setup with known Lot and TID]]):
```
mtype 01 mlen 15 020700 020700 02 02 0000a377 0003ab37 9f 1f00ee87
mtype 01 mlen 15 020700 020700 02 02 0000a640 00097c27 9c 1f08ced2
```
The 4 bytes `0207000` are the PM version, the following 4 bytes `0207000` are the PI version.
This is followed by 0x02, the status byte, Lot TID, a radio signal (RLG/RSSI) byte, and the pod address.

There is also a shorter mtype 01 message of length 0c, but I haven't seen that in a trace yet. The unseen mtype 01 message of length 04 has port data, not the Lot/TID.
