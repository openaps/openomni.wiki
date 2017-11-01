A response 06 typically indicates the PDM sent a bad nonce (PDM is intentionnaly send a fake nonce at each time it awakes). The PDM and Pod will both start a new nonce sequence to get back in sync, and the PDM will try the request again with the new nonce.

Response format:
 * byte 06: mtype.
 * byte 03: length.
 * byte: typically 0x14. Other values indicate a fault, rather than a bad nonce.
 * word: encoded value indicating offset for new nonce sequence.

Word is encoded with formula : (LSB Word of fake nonce + crc16_table[Message sequence number] + (LSB word)lot_number + (LSB word) serial_number) ^ NewSeed;

NewSeed could then be extracted knowing all other parameters (Lot,TID,MessageSeq,Fake nonce)
Fake nonce is always the same and depend only on PDM.

An example is at [[Temp Basal Packets 02]].