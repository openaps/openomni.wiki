The mtypes 01 and 03 appear to be config messages from the POD, which comes in several lengths. 

An example from [[Pod setup with known Lot and TID]]:

```
mtype 01 mlen 1b 13881008340a5002070002070002 03 0000a377 0003ab37 1f00ee87
```

This message consists of fixed, hardcoded bytes `13 88 ... 00 02` followed by a state byte, the Lot dword, TID dword, and pod address dword. These are 03, a377 (L41847), 3ab37 (# 240439) and 1f00ee87.

The mtype 01 message with len 15 is parsed slightly differently but also contains the Lot, TID, and pod address.  (Examples from [[Pairing 03]] and [[Pod setup with known Lot and TID]]):
```
mtype 01 mlen 15 02070002070002 02 0000a377 0003ab37 9f 1f00ee87
mtype 01 mlen 15 02070002070002 02 0000a640 00097c27 9c 1f08ced2
```
The bytes `02 ... 00 02` are hardcoded. This is followed by a status byte, Lot TID, a radio signal (RLG/RSSI) byte, and the pod address.

There is also a shorter mtype 01 message of length 0c, but I haven't seen that in a trace yet. The unseen mtype 01 message of length 04 has port data, not the Lot/TID.

The mtype 03 message contains the pod address, Lot, and TID in a different order:
```
mtype 03 mlen 13 1f00ee87 140404050d1634 0000a377 0003ab37
mtype 03 mlen 13 1f08ced2 1404090b110b08 0000a640 00097c27
```
The meaning of the middle bytes is not yet determined.

