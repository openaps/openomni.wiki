## Temp Basal in U - Message Body Structure - Need an update!
```
9891474a01008101384000040004160e4000002802aea5 40002802aea540800e (TB 0.40U/h 0.5h)
9891474a 0100 81 01 384000 04 00 041 60e4000 002802ae a5 40002802aea540 800e
```

Above Message Body  break down into parts, in order:
* Nonce (4 bytes): `9891474a`
* ??? (2 bytes): `0100`
* TB Total Insulin (1 byte): `81` Approximately calculated with (`81` - 122) / 32 = 0.22U
* TB LEN 1 (1 byte): `01` Temp Basal Length in steps of 0.5h `01` * 0.5h = 0.5h
* ??? (3 bytes): `384000`
* TB Rate 2 (1 byte): `04` Temp Basal Rate * 10. Calc with  `04` / 10 = 0.40U/h
* TB LEN 2 (1 byte): `00` Temp Basal Length. Approx calc with `00` / 32 + 0,5 = 0.5h
* TB Rate 1 (1 byte and 4 bits): `041` Temp Basal Rate. Approx calc with `041` / 8 * 0,05 = 0.40U/h
* ??? (4 bits and 3 bytes): `60e4000`
* ??? (4 bytes): `002802ae`
* ??? (1 byte): `a5`
* ??? (7 bytes): `40002802aea540`
* CRC16 (2 bytes): `800e`

```
bd7e233501008d08384000017801160e4000007807270e 00007807270e0000b4 (TB 0.15U/h 4.0h)
bd7e2335 0100 8d 08 384000 01 78 011 60e4000 00780727 0e 00007807270e00 00b4
```

Above Message Body  break down into parts, in order:
* Nonce (4 bytes): `bd7e2335`
* ??? (2 bytes): `0100`
* TB Total Insulin (1 byte): `8d` Approximately calculated with (`8d` - 122) / 32 = 0.59U
* TB LEN 1 (1 byte): `08` Temp Basal Length in steps of 0.5h `08` * 0.5h = 4.0h
* ??? (3 bytes): `384000`
* TB Rate 2 (1 byte): `01` Temp Basal Rate * 10. Calc with  `01` / 10 = 0.10U/h
* TB LEN 2 (1 byte): `78` Temp Basal Length. Approx calc with `78` / 32 + 0,5 = 4.25h
* TB Rate 1 (1 byte and 4 bits): `011` Temp Basal Rate. Approx calc with `011` / 8 * 0,05 = 0.10U/h
* ??? (4 bits and 3 bytes): `60e4000`
* ??? (4 bytes): `00780727`
* ??? (1 byte): `0e`
* ??? (7 bytes): `00007807270e00`
* CRC16 (2 bytes): `00b4`


### More knowledge to update above
```
"...how the 1A0E submessage gets parsed (but not the semantic meaning of the pieces.
A typical submessage is 1A 0E 2A FE 19 89 01 00 D3 01 38 40 01 2C 01 2C. It starts with 1A (mtype) and 0E (length of remainder of message). Next is the 4-byte nonce 2A FE 19 89.
This is followed by a selector byte 00, 01, or 02. The next word is 00D3, followed by 01.
The next field 38 40 (decimal 14400) must be <= 14400, so it's at the maximum.
The next field 01 2C (decimal 900) must be <= 900 so it is also at the maximum.
The final field 01 2C appears once here, but can be a repeated word. The length (0E) indicates how many times the last field is repeated.
Hopefully someone can look at multiple messages with various insulin values and figure out what these fields do.
The 1A submessage is followed (in the same message) by a 16 submessage (the bolus commands I've seen), a 13 submessage, or a 17 submessage."

"..the field before 3840 is the time in 30 minute units (e.g. 01 = 0.5 hours). The field after the 3840 is the U/h * 10. E.g. 2.00U/h = 2*10 = 20 = 0x0014. The field after that handles U/h under 0.1, which appear to be implemented separately."

"...more on the command 1A format, which is trickier than you'd expect.
From the structure analysis page is the command: 0.15U/h for 4.0h: 1a 0efc0fdf2b01 008d 08 3840 0001 7801
The tricky thing is that the device apparently only handles increments of 0.1 U/h. The word 0001 indicates 0.1 U/h. So how does it handle 0.05?
The 7801 word has three parts. The top nibble 7, the flag bit 8, and the value 001.
7 indicates 7 extra repetitions. The flag bit indicates add 1 to every other repetition. The value 001 is 0.1 U/h, while adding 1 will make 0.2 U/h. Putting this all together, there are 8 schedule entries (30 minutes long each) indicating 4 hours. It will alternate between 0.1 U/h for 30 minutes and 0.2 U/h for 30 minutes, averaging 0.15 U/h.
Finally, the 008d is a byte checksum of the 5 following bytes and then the table entries generated from the last word.
And the last word can be repeated, so you can have arbitrary unit rates changing every 30 minutes.
To explain the checksum on the above: 0x008d = 0x8+0x38+0x40+1 + 1+2+1+2+1+2+1+2"
```

### Test TB in U
```
1f08ced0b31f08ced020201a0eb253639201007d01384000020002160e40000019044aa252 0.25U/h 0.5h
1f08ced0be1f08ced038201a0e5e891a9a01007d01384000020002160e40000019044aa205 0.25U/h 0.5h
1f08ced0a61f08ced008201a0e93fe524d01008301384000050005160e4000003202255118 0.50U/h 0.5h
1f08ced0b11f08ced020201a0e3fa53f5501007901384000000000160e7c0000006b49d287 0.0/Off 0.5h
1f08ced0bc1f08ced038201a0e8877e69d01008d013840000a000a160e400000640112a8d6 1.00U/h 0.5h
1f08ced0ba1f08ced038201a0e1316396e01008101384000040004160e4000002802aea564 0.40U/h 0.5h
1f08ced0a51f08ced010201a0ea248b61001007f01384000030003160e4000001e03938758 0.30U/h 0.5h
1f08ced0b01f08ced028201a0e9f7270810100a101384000140014160e400000c800895460 2.00U/h 0.5h
1f08ced0bb1f08ced000201a0ec7ed05da0100a101384000140014160e400000c80089545f 2.00U/h 0.5h
1f08ced0a61f08ced018201a0e759588120100b602384000141014160e400001900089546f 2.00U/h 1.0h
1f08ced0ae1f08ced028201a0e87e8d03a0100cb03384000142014160e400002580089542c 2.00U/h 1.5h
1f08ced0b91f08ced000201a0ebb1a5b4e010098023840000a100a160e400000c80112a88b 1.00U/h 1.0h
1f08ced0a41f08ced018201a0e63cf4d8f01007e04384000003800160e4000001415752a00 0.05U/h 2.0h
1f08ced0aa1f08ced028201a0e4e2c271701007f05384000004800160e4000001915752a62 0.05U/h 2.5h
1f08ced0a21f08ced018201a0e9ab753c701008106384000005800160e4000001e15752ae3 0.05U/h 3.0h
1f08ced0aa1f08ced028201a0eeff8e4e001008707384000016001160e400000460aba95c7 0.10U/h 3.5h
1f08ced0b81f08ced008201a0efc0fdf2b01008d08384000017801160e4000007807270e24 0.15U/h 4.0h
```

### Test TB in %
```
1f08ced0b71f08ced020281a10b09f0eed0101180223f000010002000016144000000e0291  +5% 0.5h
1f08ced0bf1f08ced030281a10200ea0800100ef0222c800010002000016144000000e02f5 +10% 0.5h
1f08ced0a71f08ced000281a10e37fe8730100ae02218800010002000016144000000f037a +25% 0.5h
1f08ced0af1f08ced010281a10b76cd97101008702206000010003000116144000001200b0 +50% 0.5h
1f08ced0a41f08ced018201a0e2c33683701007b02384000001800160e4000000a15752ae5  +5% 1.0h
1f08ced0bf1f08ced010201a0e33045d4301007b02384000001800160e4000000a15752a7b  +5% 1.0h
1f08ced0b41f08ced038281a100796a8850100a504168800001000180116144000000d00fa  +5% 1.5h
```

#### Analys to find TB (in U) Len
```
PodID       PodID    B9 L  Cmd  Nonce                                              CRC16
1f08ced0 b1 1f08ced0 20 20 1a0e 3fa53f55 010079 01 3840 0000 00001 60e7c000 0006b4 9d287 0.0/Off 0.5h
1f08ced0 b3 1f08ced0 20 20 1a0e b2536392 01007d 01 3840 0002 00021 60e40000 019044 aa252 0.25U/h 0.5h
1f08ced0 be 1f08ced0 38 20 1a0e 5e891a9a 01007d 01 3840 0002 00021 60e40000 019044 aa205 0.25U/h 0.5h
1f08ced0 a5 1f08ced0 10 20 1a0e a248b610 01007f 01 3840 0003 00031 60e40000 01e039 38758 0.30U/h 0.5h
1f08ced0 ba 1f08ced0 38 20 1a0e 1316396e 010081 01 3840 0004 00041 60e40000 02802a ea564 0.40U/h 0.5h
1f08ced0 a6 1f08ced0 08 20 1a0e 93fe524d 010083 01 3840 0005 00051 60e40000 032022 55118 0.50U/h 0.5h
1f08ced0 bc 1f08ced0 38 20 1a0e 8877e69d 01008d 01 3840 000a 000a1 60e40000 064011 2a8d6 1.00U/h 0.5h
1f08ced0 b9 1f08ced0 00 20 1a0e bb1a5b4e 010098 02 3840 000a 100a1 60e40000 0c8011 2a88b 1.00U/h 1.0h
1f08ced0 b0 1f08ced0 28 20 1a0e 9f727081 0100a1 01 3840 0014 00141 60e40000 0c8008 95460 2.00U/h 0.5h
1f08ced0 bb 1f08ced0 00 20 1a0e c7ed05da 0100a1 01 3840 0014 00141 60e40000 0c8008 9545f 2.00U/h 0.5h
1f08ced0 a6 1f08ced0 18 20 1a0e 75958812 0100b6 02 3840 0014 10141 60e40000 190008 9546f 2.00U/h 1.0h
1f08ced0 ae 1f08ced0 28 20 1a0e 87e8d03a 0100cb 03 3840 0014 20141 60e40000 258008 9542c 2.00U/h 1.5h
1f08ced0 a4 1f08ced0 18 20 1a0e 63cf4d8f 01007e 04 3840 0000 38001 60e40000 014157 52a00 0.05U/h 2.0h
1f08ced0 aa 1f08ced0 28 20 1a0e 4e2c2717 01007f 05 3840 0000 48001 60e40000 019157 52a62 0.05U/h 2.5h
1f08ced0 a2 1f08ced0 18 20 1a0e 9ab753c7 010081 06 3840 0000 58001 60e40000 01e157 52ae3 0.05U/h 3.0h
1f08ced0 aa 1f08ced0 28 20 1a0e eff8e4e0 010087 07 3840 0001 60011 60e40000 0460ab a95c7 0.10U/h 3.5h
1f08ced0 b8 1f08ced0 08 20 1a0e fc0fdf2b 01008d 08 3840 0001 78011 60e40000 078072 70e24 0.15U/h 4.0h
```

#### Analys to find TB Message bytes
```
Index                                                                          0           8            10         18        20        22        26        34     36     38        40       42     46     46      48        50       52        55          63          70      74    Input!                            Test                 Test                Test                   Test                     Test    Test      122                                     
RAW                                                                            PodID 1     Typ / SEC    PodID 2    B9        Len       Cmd       Nonce                   Tot Ins   Len 1                          Rate 2    Len 2    Rate 1                            CRC??         Rate    Len     Tot Insuling      Len 1    Diff        Len 2    Diff       Rate 1    Diff         Rate 2    Diff           Tot Ins Tot Ins   Diff 1          2,5 Diff 2       3,3875 
1f08ced0b31f08ced020201a0eb253639201007d01384000020002160e40000019044aa252     1f08ced0    b3           1f08ced0   20        20        1a0e      b2536392  01     00     7d        01       3840          00      02        00       021       60e40000    019044a     a252          0,25    0,5     0,125             0,5      0,0         0,50     0,000      0,20      -0,05        0,20      -0,05          125     0,09      -0,03     0,03125   -0,00625  0,00625   
1f08ced0be1f08ced038201a0e5e891a9a01007d01384000020002160e40000019044aa205     1f08ced0    be           1f08ced0   38        20        1a0e      5e891a9a  01     00     7d        01       3840          00      02        00       021       60e40000    019044a     a205          0,25    0,5     0,125             0,5      0,0         0,50     0,000      0,20      -0,05        0,20      -0,05          125     0,09      -0,03     0,03125   -0,00625  0,00625   
1f08ced0a61f08ced008201a0e93fe524d01008301384000050005160e4000003202255118     1f08ced0    a6           1f08ced0   08        20        1a0e      93fe524d  01     00     83        01       3840          00      05        00       051       60e40000    0320225     5118          0,50    0,5     0,250             0,5      0,0         0,50     0,000      0,50      0,00         0,50      0,00           131     0,28      0,03      0,03125   0,03125   0,03125   
1f08ced0b11f08ced020201a0e3fa53f5501007901384000000000160e7c0000006b49d287     1f08ced0    b1           1f08ced0   20        20        1a0e      3fa53f55  01     00     79        01       3840          00      00        00       001       60e7c000    0006b49     d287          0,00    0,5     0,000             0,5      0,0         0,50     0,000      0,00      0,00         0,00      0,00           121     -0,03     -0,03     0,03125   -0,03125  0,03125   
1f08ced0bc1f08ced038201a0e8877e69d01008d013840000a000a160e400000640112a8d6     1f08ced0    bc           1f08ced0   38        20        1a0e      8877e69d  01     00     8d        01       3840          00      0a        00       0a1       60e40000    0640112     a8d6          1,00    0,5     0,500             0,5      0,0         0,50     0,000      1,00      0,00         1,00      0,00           141     0,59      0,09      0,09375   0,09375   0,09375   
1f08ced0ba1f08ced038201a0e1316396e01008101384000040004160e4000002802aea564     1f08ced0    ba           1f08ced0   38        20        1a0e      1316396e  01     00     81        01       3840          00      04        00       041       60e40000    02802ae     a564          0,40    0,5     0,200             0,5      0,0         0,50     0,000      0,40      0,00         0,40      0,00           129     0,22      0,02      0,01875   0,01875   0,01875   
1f08ced0a51f08ced010201a0ea248b61001007f01384000030003160e4000001e03938758     1f08ced0    a5           1f08ced0   10        20        1a0e      a248b610  01     00     7f        01       3840          00      03        00       031       60e40000    01e0393     8758          0,30    0,5     0,150             0,5      0,0         0,50     0,000      0,30      0,00         0,30      0,00           127     0,16      0,01      0,00625   0,00625   0,00625   
1f08ced0b01f08ced028201a0e9f7270810100a101384000140014160e400000c800895460     1f08ced0    b0           1f08ced0   28        20        1a0e      9f727081  01     00     a1        01       3840          00      14        00       141       60e40000    0c80089     5460          2,00    0,5     1,000             0,5      0,0         0,50     0,000      2,00      0,00         2,00      0,00           161     1,22      0,22      0,21875   0,21875   0,21875   
1f08ced0bb1f08ced000201a0ec7ed05da0100a101384000140014160e400000c80089545f     1f08ced0    bb           1f08ced0   00        20        1a0e      c7ed05da  01     00     a1        01       3840          00      14        00       141       60e40000    0c80089     545f          2,00    0,5     1,000             0,5      0,0         0,50     0,000      2,00      0,00         2,00      0,00           161     1,22      0,22      0,21875   0,21875   0,21875   
1f08ced0a61f08ced018201a0e759588120100b602384000141014160e400001900089546f     1f08ced0    a6           1f08ced0   18        20        1a0e      75958812  01     00     b6        02       3840          00      14        10       141       60e40000    1900089     546f          2,00    1,0     2,000             1,0      0,0         1,00     0,000      2,00      0,00         2,00      0,00           182     1,88      -0,13     0,125     -0,125    0,125     
1f08ced0ae1f08ced028201a0e87e8d03a0100cb03384000142014160e400002580089542c     1f08ced0    ae           1f08ced0   28        20        1a0e      87e8d03a  01     00     cb        03       3840          00      14        20       141       60e40000    2580089     542c          2,00    1,5     3,000             1,5      0,0         1,50     0,000      2,00      0,00         2,00      0,00           203     2,53      -0,47     0,46875   -0,46875  0,46875   
1f08ced0b91f08ced000201a0ebb1a5b4e010098023840000a100a160e400000c80112a88b     1f08ced0    b9           1f08ced0   00        20        1a0e      bb1a5b4e  01     00     98        02       3840          00      0a        10       0a1       60e40000    0c80112     a88b          1,00    1,0     1,000             1,0      0,0         1,00     0,000      1,00      0,00         1,00      0,00           152     0,94      -0,06     0,0625    -0,0625   0,0625    
1f08ced0a41f08ced018201a0e63cf4d8f01007e04384000003800160e4000001415752a00     1f08ced0    a4           1f08ced0   18        20        1a0e      63cf4d8f  01     00     7e        04       3840          00      00        38       001       60e40000    0141575     2a00          0,05    2,0     0,100             2,0      0,0         2,25     0,250      0,00      -0,05        0,00      -0,05          126     0,13      0,03      0,025     0,125     0,125     
1f08ced0aa1f08ced028201a0e4e2c271701007f05384000004800160e4000001915752a62     1f08ced0    aa           1f08ced0   28        20        1a0e      4e2c2717  01     00     7f        05       3840          00      00        48       001       60e40000    0191575     2a62          0,05    2,5     0,125             2,5      0,0         2,75     0,250      0,00      -0,05        0,00      -0,05          127     0,16      0,03      0,03125   0,15625   0,15625   
1f08ced0a21f08ced018201a0e9ab753c701008106384000005800160e4000001e15752ae3     1f08ced0    a2           1f08ced0   18        20        1a0e      9ab753c7  01     00     81        06       3840          00      00        58       001       60e40000    01e1575     2ae3          0,05    3,0     0,150             3,0      0,0         3,25     0,250      0,00      -0,05        0,00      -0,05          129     0,22      0,07      0,06875   0,21875   0,21875   
1f08ced0aa1f08ced028201a0eeff8e4e001008707384000016001160e400000460aba95c7     1f08ced0    aa           1f08ced0   28        20        1a0e      eff8e4e0  01     00     87        07       3840          00      01        60       011       60e40000    0460aba     95c7          0,10    3,5     0,350             3,5      0,0         3,50     0,000      0,10      0,00         0,10      0,00           135     0,41      0,06      0,05625   0,05625   0,05625   
1f08ced0b81f08ced008201a0efc0fdf2b01008d08384000017801160e4000007807270e24     1f08ced0    b8           1f08ced0   08        20        1a0e      fc0fdf2b  01     00     8d        08       3840          00      01        78       011       60e40000    0780727     0e24          0,15    4,0     0,600             4,0      0,0         4,25     0,250      0,10      -0,05        0,10      -0,05          141     0,59      -0,01     0,00625   0,16875   0,16875   
1f08ced1af1f08ced110201a0ece7f2ee60100b602384000141014160e400001900089544c     1f08ced1    af           1f08ced1   10        20        1a0e      ce7f2ee6  01     00     b6        02       3840          00      14        10       141       60e40000    1900089     544c          2,00    1,0     2,000             1,0      0,0         1,00     0,000      2,00      0,00         2,00      0,00           182     1,88      -0,13     0,125     -0,125    0,125     
1f08ced1b71f08ced120201a0ecd6e57350100ae043840000a300a160e400001900112a84b     1f08ced1    b7           1f08ced1   20        20        1a0e      cd6e5735  01     00     ae        04       3840          00      0a        30       0a1       60e40000    1900112     a84b          1,00    2,0     2,000             2,0      0,0         2,00     0,000      1,00      0,00         1,00      0,00           174     1,63      -0,38     0,375     -0,375    0,375     
1f08ced1a21f08ced138201a0efa21fb7f01008a0c38400000b800160e4000003c15752ad6     1f08ced1    a2           1f08ced1   38        20        1a0e      fa21fb7f  01     00     8a        0c       3840          00      00        b8       001       60e40000    03c1575     2ad6          0,05    6,0     0,300             6,0      0,0         6,25     0,250      0,00      -0,05        0,00      -0,05          138     0,50      0,20      0,2       0,5       0,5       
1f08ced1ad1f08ced110221a104aba4fe40100a91838400001f0017001160e400000f00aa7     1f08ced1    ad           1f08ced1   10        22        1a10      4aba4fe4  01     00     a9        18       3840          00      01        f0       017       001160e4    00000f0     0aa7          0,10    12,0    1,200             12,0     0,0         8,00     -4,000     0,14      0,04         0,10      0,00           169     1,47      0,27      0,26875   0,36875   0,36875   
1f08ced1ba1f08ced128201a0ec65ec0fe01007f01384000030003160e4000001e03938756     1f08ced1    ba           1f08ced1   28        20        1a0e      c65ec0fe  01     00     7f        01       3840          00      03        00       031       60e40000    01e0393     8756          0,30    0,5     0,150             0,5      0,0         0,50     0,000      0,30      0,00         0,30      0,00           127     0,16      0,01      0,00625   0,00625   0,00625        
```

#### Test Bolus
```
9214200302001301001000010001170d40000a00030d40 000000000000006f 0.05U
0311712302002501002000020002170d40001400030d40 00000000000001cb 0.10U
464be60d02003701003000030003170d40001e00030d40 000000000000838b 0.15U
6c5412e102004901004000040004170d40002800030d40 000000000000834c 0.20U
8ef824bb02005b01005000050005170d40003200030d40 00000000000080ad 0.25U
fcc3573502006d01006000060006170d40003c00030d40 000000000000831c 0.30U
f4f0bfed02007f01007000070007170d40004600030d40 000000000000819e 0.35U
7cfd364202009101008000080008170d40005000030d40 0000000000000338 0.40U
1335474a0200a301009000090009170d40005a00030d40 0000000000000271 0.45U
84a6fb7f0200b50100a0000a000a170d40006400030d40 000000000000839d 0.50U
d9d7fb3f02011e0101e0001e001e170d40012c00030d40 000000000000009d 1.50U
```