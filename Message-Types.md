#### Current understanding of the first two bytes of the message body:

* Status: 0e01
* POD Status Response: 1d18
* POD Status Response with Temp Basal Running: 1d28
* [[Insulin Delivery Command]]: 1a0e
* Resume Basal Insulin: 1a1e
* Basal Program: 1a1# 
* Cancel Bolus: 1f05
* Change time and/or restart basal delivery: 1a12

Update: the first byte is the type of command, and the second byte is the length of the command. A message may have multiple commands, e.g. a 1A command followed by a 16 command.