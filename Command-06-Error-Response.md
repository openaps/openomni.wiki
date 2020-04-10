# 06 Error Response

A Pod 06 Response is returned for any non-fatal command error.
The most typical error response is for a bad nonce which can happen
for any command using a nonce which is sent after an earlier command
using a nonce was not received by the Pod because it was out of range.
For a bad nonce error, the PDM and Pod will start a new nonce sequence to get back
in sync and the PDM can then retry the request with a new nonce.

```
06 03 EE WWWW
```
 * `06` (1 byte): *mtype* of this response is `06`
 * `03` (1 byte): *mlen* for this response is always `03`
 * `EE` (1 byte): error code, typically $14 for a retryable bad nonce error; other values indicate some other non-retryable command error
 * `WWWW` (2 bytes): interpretation depends on `EE` value
   * if `EE` == $14: encoded value with encoded sync word for new nonce sequence (typical)
   * if `EE` != $14: logged event byte followed by a [[Pod Progress State]] byte (0..$F)

For the `EE` == $14 bad nonce case, `WWWW` is a word value encoded with formula:
```
(LSB Word of FailedNonce + crc16_table[MessageSequenceNum] + (LSB word)Lot + (LSB word)TID) ^ NewSeed
```
NewSeed can be extracted knowing the other parameters (Lot, TID, MessageSeqNum, FailedNonce).


### Example

Taken from
[Shutdown screaming pod](Shutdown-screaming-pod-(ps2)):
```
1c 04 NNNNNNNN
1c 04 9171dd42    PDM attempts to deactivate Pod with command 0x1c with an invalid nonce

06 03 EE WWWW
06 03 14 af95     POD responses with 06 Bad Nonce with nonce sync word

1c 04 NNNNNNNN
1c 04 9df61349    PDM deactivates Pod using the re-seeded nonce
```
In this example,
the first attempted Pod deactivate command from the PDM generates
the 06 error for a bad nonce from the Pod with a `WWWW` value of `$af95`
which the PDM uses to re-seed its nonce calculation.
The PDM then resubmits the Pod deactivate command using the new nonce.