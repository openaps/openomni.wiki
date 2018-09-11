# 0x06 Bad Nonce Error Response

A Pod 06 response typically indicates the PDM sent a bad nonce
(PDM intentionally sends a fake nonce at each time it awakes).
The PDM and Pod will both start a new nonce sequence to get back
in sync and the PDM will try the request again with a new nonce.

```
06 03 EE WWWW
```
 * `06` (1 byte): *mtype* of this response is `06`
 * `03` (1 byte): *mlen* for this response is always `03`
 * `EE` (1 byte): error code, typically $14 for bad nonce; other values indicate a fault event
 * `WWWW` (2 bytes): interpretation depends on `EE` value
   * if `EE` == $14: encoded value indicating offset for new nonce sequence (typical)
   * if `EE` != $14: logged event byte followed by a Pod progress byte (0..$F)

For the `EE` == $14 case, `WWWW` is a word value encoded with formula:
```
(LSB Word of FakeNonce + crc16_table[Message sequence number] + (LSB word)Lot + (LSB word)TID) ^ NewSeed
```
NewSeed can be extracted knowing the other parameters (Lot, TID, MessageSeq, FakeNonce).


### Example

Taken from
[Shutdown screaming pod](Shutdown-screaming-pod-(ps2)):
```
1c 04 NNNNNNNN
1c 04 9171dd42    PDM attempts to deactivate Pod with command 0x1c

06 03 EE WWWW
06 03 14 af95     POD responses with 06 Bad Nonce with new seed

1c 04 NNNNNNNN
1c 04 9df61349    PDM deactivates Pod using the re-seeded nonce
```
In this example,
the first attempted Pod deactivate command from the PDM generates
the 06 bad nonce response from the Pod with a `WWWW` value of `$af95`
which the PDM uses to re-seed its nonce calculation.
The PDM then resubmits the Pod deactivate command using the new nonce.