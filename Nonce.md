Many of the commands require a "nonce" in order to be accepted by the POD. This ensures that "dangerous" commands (such as insulin injection) are only sent by a valid PDM and only to the right POD.

The nonce is a four-byte pseudo-random number generated in sequence using the lot number (Lot) and serial number (TID) as a seed.
The PDM sends a nonce to the POD, which checks that the nonce is the expected value. If not, the command is rejected. The PDM and POD both run the nonce algorithm with the same seed so they normally stay in sync.
(The PDM receives the Lot and TID numbers from the POD during initial pairing.) If the two sides fall out of sync, the nonce generation may be restarted.

## The algorithm
In overview, one pseudo-random number sequence is generated from the Lot number and a second sequence is generated from the TID.
These numbers are combined to fill in a table of 16 pseudo-random values.
To generate a nonce, one row of the table is used as the nonce and this row is replaced with a new pseudo-random value. Thus, each nonce comes from a deterministic but pseudo-random sequence.

The following Python program will generate 3 nonces for the given Lot and TID:
```
def int32(n): return n & 0xFFFFFFFF
def upperWord(n): return n >> 16
def lowerWord(n): return n & 0xFFFF

rand = [0] * 2
table = [0] * 16
index = 0

def generateEntry():
  rand[0] = int32(upperWord(rand[0]) + lowerWord(rand[0]) * 0x5D7F)
  rand[1] = int32(upperWord(rand[1]) + lowerWord(rand[1]) * 0x8CA0)
  return int32(rand[1] + (rand[0] << 16))

def initializeTable(lot, tid):
  global index
  rand[0] = int32(lowerWord(lot) + 0x55543DC3 + upperWord(lot))
  rand[1] = int32(lowerWord(tid) + 0xAAAAE44E + upperWord(tid))

  for i in range(0, 16):
    table[i] = generateEntry()

  index = (rand[0] + rand[1]) & 0xF

def generateNonce():
    global index
    nonce = table[index]
    table[index] = generateEntry()
    index = nonce & 0xF
    return nonce

# Examples from traces
for lot, tid in [[41847, 240439], [42560, 621607], [42560, 661771]]:
  print 'Lot: %d, TID: %d' % (lot, tid)
  initializeTable(lot, tid)
  for i in range(0, 3):	# Generate 3 nonces
    print 'Nonce: %08x' % generateNonce()
  print
```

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
The commands that require a nonce are apparently:
* 0x8
* 0x11
* 0x19
* 0x1A ([[insulin schedule|https://github.com/openaps/openomni/wiki/Insulin-Schedule-Command]]
* 0x1C
* 0x1F (cancel bolus)
* 0x21
* 0x31
* 0x38
* 0x3B

The nonce appears as the first four bytes of the command (after the mtype and length).

## Random number algorithm

The underlying random number algorithm is very similar to the [[Marsaglia algorithm|https://www.math.uni-bielefeld.de/~sillke/ALGORITHMS/random/marsaglia-c]] with a bad choice of constants.