This page lists the messages exchanged for various operations.
While the raw traces show the packets, this page condenses that down to show the high-level operations that can be obscured by the details of packet retransmissions and continuations.

The message sequence numbers are the key to determining what messages are being exchanged.
(The message sequence numbers are the 4 bits in the middle of B9, and are different from the packet sequence numbers.)
The request and response have message sequence numbers in order. For instance, a request will have message sequence number 8 and the response will have message sequence number 9. The next request will have message sequence number 10, and so on. Except sometimes during pairing, the message to the pod apparently has an even sequence number, and the response has an odd sequence number. 

The numbers below are the mtype and mlength.

# Init
```
0704 to pod, 0115 response: pairing, config.
0313 to pod, 011b response: config, config.
190a to pod, 1d03 response: command, status. The pod address is now used, message numbering restarts at 2.
190a to pod, 1d03 response: command, status.
1a0e/170d to pod, 1d44 response: command, status.
```

# Fill / priming
```
190a to pod, 1d05 response.
```

# Start
```
1a22(or 1a12)/0613 to pod, 1d16 response.
? to pod, 1d16 response. 
1a03/170d to pod, 1d57 response.
```
The (?) message to the pod above was missing from 4 separate traces.
The message sequence number show there should have been a message 12. 
It's unclear if the message got lost in the tracing (which occasionally happens) or if the pod sends a response without a request at this point in the sequence.

# Ok question or status query
```
0e01 to pod, 1d18 response.
```

# Bolus
```
1a0e/170d to pod, 1d58 response.
```

# Temp basal
```
1a0e/160e to pod, 1d28 response.
```

# Cancel
```
1f05 to pod, 1e28 response.
```

This analysis is based on the traces in [[Pairing 02]], [[Pairing 03]], [[Pod setup with known Lot and TID]] and [[Wedding Priming and Deploying New Pod]].
