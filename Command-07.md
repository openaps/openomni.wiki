Command 07 is the pairing command. It has the following format:

* byte 07: mtype
* byte 04: length
* dword: the pod address / connection ID.

The Pod normally responds with a [[Response 01]] (length 05).