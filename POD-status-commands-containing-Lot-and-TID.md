The mtypes 01 and 03 appear to be status messages from the POD, which comes in several lengths. 

An example from [[Pod setup with known Lot and TID]]:

```
mtype 01 mlen 1b 13881008340a5002070002070002 03 0000a377 0003ab37 1f00ee87
```

This command consists of fixed, hardcoded bytes `13 88 ... 00 02` followed by a state byte, the Lot dword, TID dword, and pod address dword. These are 03, a377 (L41847), 3ab37 (# 240439) and 1f00ee87.

From [[Pairing 03]] and [[Pod setup with known Lot and TID]] we find more examples:
```
mtype 01 mlen 15 02070002070002020000a3770003ab379f1f00ee87
mtype 01 mlen 15 02070002070002020000a64000097c279c1f08ced2

mtype 03 mlen 13 1f00ee87140404050d16340000a3770003ab37
mtype 03 mlen 13 1f08ced21404090b110b080000a64000097c27
```
