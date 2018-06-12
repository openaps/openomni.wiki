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

## Send setting when to make sound to Replace Pod right after starting new pod

### By units
Looking at the captured data 
```
10U 4c00 0064 01 02 8 1 44
15U 4c00 0096 01 02 0 3 d5
20U 4c00 00c8 01 02 0 0 9f
25U 4c00 00fa 01 02 0 2 16
30U 4c00 012c 01 02 0 1 d7
35U 4c00 015e 01 02 0 3 07
40U 4c00 0190 01 02 0 2 53
45U 4c00 01c2 01 02 0 2 a3
50U 4c00 01f4 01 02 8 1 f9
```

### By Hour
```
01H 3800 10 a0 0302 8 0 ac
02H 3800 10 65 0302 8 0 de
03H 3800 10 29 0302 8 1 22
04H 3800 0f ed 0302 0 0 cc
05H 3800 0f b1 0302 0 2 ce
06H 3800 0f 75 0302 8 0 ca
07H 3800 0f 39 0302 0 3 4b
08H 3800 0e fd 0302 8 3 f9
09H 3800 0e c1 0302 8 3 28
10H 3800 0e 85 0302 8 2 c3
11H 3800 0e 49 0302 8 0 cb
12H 3800 0e 0d 0302 8 0 d4
13H 3800 0d d1 0302 8 0 4b
14H 3800 0d 95 0302 0 3 df
15H 3800 0d 59 0302 0 2 83
16H 3800 0d 1d 0302 8 3 66
17H 3800 0c e1 0302 8 1 e5
18H 3800 0c a5 0302 0 2 72
19H 3800 0c 69 0302 8 3 4e
20H 3800 0c 2d 0302 0 0 65
21H 3800 0b f0 0302 0 2 c6
22H 3800 0b b4 0302 0 3 7c
23H 3800 0b 78 0302 0 2 0a
24H 3800 0b 3c 0302 0 3 a4

```