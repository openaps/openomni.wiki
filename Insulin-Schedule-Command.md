# Insulin Schedule Command (mtype=1a, length=0e)

For a detailed explanation, see [[Message Body Structure Data analysis]].

Both bolus and set temp basal share the same command mtype. They also share the property that there is a 4 byte field at the beginning of the body (after mtype) that appears to have cryptographic properties; i.e. it appears to be statistically fairly random. We've taken to calling it a 'nonce', on the theory that it may be present to prevent replay attacks.

Take an example message `1a0e2afe19890100d3013840012c012c160e7c000bb8000927c00bb8000927c0001e`.  The nonce is `2afe1989` in this case.

## Set Temp Basal 

#### 30U/hr - 30min duration

`1a0e2afe19890100d3013840012c012c160e7c000bb8000927c00bb8000927c0001e`
Response: `1d28002cb000000117ff01af`

#### 0.05U/hr - 30min duration

`1a0e9746c65b01007901384000000000160e7c00000515752a00000515752a00000b`
Response: `1d2800478000000167ff03f4`

#### 0.05U/hr - 30min duration

`1a0e04e47e1901007901384000000000160e7c00000515752a00000515752a00819e`
Response: `1d280048200000021fff03fc`

#### 0.05U/hr - 30min duration

`1a0e36518ae101007901384000000000160e7c00000515752a00000515752a00828e`
Response: `1d280048500000023fff03b9`

