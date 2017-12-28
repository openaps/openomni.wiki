Command 07 is the pairing command. Like in this pairing statement for a new POD:

```
"2017-12-28T20:46:37.321135 ID1:ffffffff PTYPE:PDM SEQ:26 ID2:ffffffff B9:00 BLEN:6 BODY:07041f05e7090343 CRC:ce", 
"2017-12-28T20:46:37.331135 ID1:ffffffff PTYPE:POD SEQ:27 ID2:ffffffff B9:04 BLEN:23 BODY:011502070002070002020000a9220005f99a9a1f05e7090348 CRC:67", 
```

It has the following format:
```
07 04 1f05e709 0343
```
* byte 07: mtype
* byte 04: length
* dword: the pod address / connection ID.
* unknown

The Pod normally responds with a [[Response 01]] (length 05).
```
01 15 020700 020700 02 02 0000a9 220005f99a9a 1f05e709 0348
```