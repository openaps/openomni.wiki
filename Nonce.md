Many of the commands require a "nonce" in order to be accepted by the POD. This ensures that "dangerous" commands (such as insulin injection) are only sent by a valid PDM and only to the right POD.

The nonce is a four-byte pseudo-random number generated in sequence using the lot number (Lot) and serial number (TID) as a seed.
The PDM sends a nonce to the POD, which checks that the nonce is the expected value. If not, the command is rejected. The PDM and POD both run the nonce algorithm with the same seed so they normally stay in sync.
(The PDM receives the Lot and TID numbers from the POD during initial pairing.) If the two sides fall out of sync, the nonce generation may be restarted.

## Example nonces

Example nonces corresponding to known Lot and TID values can be extracted from traces.

Nonces from [[Pod setup with known Lot and TID|https://github.com/openaps/openomni/wiki/Pod-setup-with-known-Lot-and-TID]] with Lot 41847 & TID 240439: B83DB892 D14D9C49 CE629E28  
Nonces from [[Pairing 03|https://github.com/openaps/openomni/wiki/Pairing-03]] with Lot 42560 & TID 0621607: C8A1E987 E3955E60 BED2E16B  
Nonces from [[Pairing 02|https://github.com/openaps/openomni/wiki/Pairing-02]] with Lot 42560 & TID 0661771: 8C61EE59 C0256620 15022C8A

To see how the nonces appear in the messages, look at [[Pod setup with known Lot and TID|https://github.com/openaps/openomni/wiki/Pod-setup-with-known-Lot-and-TID]]:

MTYPE:190a BODY:*b83db892*4c000...  
MTYPE:190a BODY:*d14d9c49*7837...  
MTYPE:1a0e BODY:*ce629e28*0201...

The Lot and TID are in an earlier message:  
MTYPE:0115 BODY:0207000207000202<i>0000a377</i> <i>0003ab37</i>9f1f00ee87

## Commands
The commands that are known to require a nonce are:
* 0x8
* 0x11
* 0x19 [Configure Alerts](Command-19-Configure-Alerts)
* 0x1A [Insulin Schedule](Command-1A-Insulin-Schedule)
* 0x1C [Deactivate Pod](Command-1C-Deactivate-POD)
* 0x1F [Cancel Bolus](Command-1F-Cancel-Request)
* 0x21
* 0x31
* 0x38
* 0x3B

The nonce appears as the first four bytes of the command (after the mtype and length).