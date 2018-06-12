Command 19 is sent from the PDM during initial setup, it stops normally scheduled basal (aka Suspend).
This command can also follow a [[Command-1F-Cancel-Request]], when the user issues a suspend.

The message starts with a 4-byte nonce.

The remainder of the message is structured as three words.
 * Word 1: IIIIAB?N|NNNNNNNN: The top 4 bits (IIII) are an index selecting one of 8 tables. Bits A and B control something. The bottom 9 bits (N) form a number (e.g. 0, 55, 110) that is multiplied by 60, so it could be hours or minutes. 

Cancel duration in minutes = N(9bits)+15

 * Word 2: ??NNNNNN|NNNNNNNN: The N bits form a 14-bit number (e.g. 5, 10, 100, 200). If bit B is set in word 1, this value is doubled and must not exceed 1000 (after doubling). If bit B is clear, this value must not exceed 4800.
* Word 3:  Two separate bytes, generally small (1 to 8).

The three-word entries can be repeated an arbitrary number of times (to set different tables), but typically there is just one entry.

Example messages, showing the mtype/mlen, the nonce, and the three words. Examples can be found at [[Pod setup with known Lot and TID]], [[Pairing 02]] and [[Pairing 03]]. The initialization sequence typically sends command 19 three times, for indices 4, 7 and 3. Different initialization sequences are very similar, but can differ in word 2.
```
190a 8c61ee59 4c00 00c8 0102
190a c0256620 7837 0005 0802
190a acf076ca 3800 10a4 0302
190a b83db892 4c00 0064 0102
190a d14d9c49 7837 0005 0802
190a fddb8e55 3800 0ff0 0302
190a c8a1e987 4c00 00c8 0102
190a e3955e60 7837 0005 0802
190a b76fae1a 3800 10a4 0302
```

## During pairing

Command 19 also occurs during pairing, with $16 as the length byte.  A couple of examples:

### After address assignment:
```
19 0a ae01a66c 4c00 0064 0102
19 0a 305a108b 7837 0005 0802
```

### After prime:
```
19 0a 365deab7 3800 0ff0 0302
```

### After set basal schedule:
```
19 16 ba952b8b 79a4 10df 0502 280012830602020f00000202
```

### And a couple more from other pairing sessions after the set basal schedule:
```
19 16 4aa23e25 79a4 10df 0502 280012830602020f00000202
19 16 feb6268b 79a4 10de 0502 280012820602020f00000202
```

## Update time/units setting when to make sound to Replace Pod right after starting new pod

`4c00` Setting by Unit
`3800` Setting by Hour

Using the captured data:
* [[Change settings when to beep for replacement by Units (Lytrix)]]
* [[Change settings when to beep for replacement by Hours (Lytrix)]]

### By units (1HR standard)
```
10U 19 0a 76305e3b 4c00 0064 01 02 8 1 44
15U 19 0a 84e4ce3d 4c00 0096 01 02 0 3 d5
20U 19 0a 25ceba2b 4c00 00c8 01 02 0 0 9f
25U 19 0a 260744b0 4c00 00fa 01 02 0 2 16
30U 19 0a 483d195a 4c00 012c 01 02 0 1 d7
35U 19 0a 701a7f18 4c00 015e 01 02 0 3 07
40U 19 0a c70532a2 4c00 0190 01 02 0 2 53
45U 19 0a 29363c0a 4c00 01c2 01 02 0 2 a3
50U 19 0a df72f66d 4c00 01f4 01 02 8 1 f9
```

### By Hour ((10 Units standard)
```
01H 19 0a 997f9642 3800 10 a0 0302 8 0 ac
02H 19 0a 9d18848d 3800 10 65 0302 8 0 de
03H 19 0a 681a38bc 3800 10 29 0302 8 1 22
04H 19 0a cd665f5c 3800 0f ed 0302 0 0 cc
05H 19 0a 13ae006c 3800 0f b1 0302 0 2 ce
06H 19 0a 71fcc666 3800 0f 75 0302 8 0 ca
07H 19 0a f3a41f97 3800 0f 39 0302 0 3 4b
08H 19 0a 0cde7b40 3800 0e fd 0302 8 3 f9
09H 19 0a 9d827ce7 3800 0e c1 0302 8 3 28
10H 19 0a 5c67daba 3800 0e 85 0302 8 2 c3
11H 19 0a 48843a93 3800 0e 49 0302 8 0 cb
12H 19 0a a767d583 3800 0e 0d 0302 8 0 d4
13H 19 0a ea764dd7 3800 0d d1 0302 8 0 4b
14H 19 0a 15bad026 3800 0d 95 0302 0 3 df
15H 19 0a 476eaddb 3800 0d 59 0302 0 2 83
16H 19 0a a7318e50 3800 0d 1d 0302 8 3 66
17H 19 0a 2935cbc0 3800 0c e1 0302 8 1 e5
18H 19 0a 6500694d 3800 0c a5 0302 0 2 72
19H 19 0a 6012d12a 3800 0c 69 0302 8 3 4e
20H 19 0a ca334fac 3800 0c 2d 0302 0 0 65
21H 19 0a 3372c7fb 3800 0b f0 0302 0 2 c6
22H 19 0a 5239fe3f 3800 0b b4 0302 0 3 7c
23H 19 0a bf4723b3 3800 0b 78 0302 0 2 0a
24H 19 0a 8f266624 3800 0b 3c 0302 0 3 a4
```