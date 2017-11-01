Command 1E is a diagnose command : check alarm from the POD. It has the following format:

 * byte 1E: mtype
 * byte 04: length
 * DWORD : 02407c7c or 0e407c7c

On first Byte of DWORD, the last 4 bits seems to be type of alarm : 
 * 2 : Beeeeep Beep Beeeeep Beep
 * E : Beeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeep  