A response 06 typically indicates the PDM sent a bad nonce. The PDM and Pod will both start a new nonce sequence to get back in sync, and the PDM will try the request again with the new nonce.

Response format:
 * byte 06: mtype.
 * byte 03: length.
 * byte: typically 0x14. Other values indicate a fault, rather than a bad nonce.
 * word: encoded value indicating offset for new nonce sequence.

An example is at [[Temp Basal Packets 02]].