I think this is just part of the convo some packets, with a bunch of packets dropped because the signal strength of the pod was too high, and the signal was clipped.
This is 10% for 30m
```
2733ms: 1f01482baa1f01482b2c201a0eae5c260c010097013840000f000f160e0000009a00b2598c
3105ms: 1f01482b8c77009a00b2597782a4c0
3350ms: 1f01482b4e0000000005
```

Here is a better capture.  5% for 30m.  Based on signal strength, I've broken them down by which device it was sent from.
```
PDM: 1418ms: 1f01482bb51f01482b20201a0e46081e26010095013840000e000e160e0000009300bad7d6
POD: 1642ms: 1f01482b561f01482bd2
PDM: 1794ms: 1f01482b97a1009300bad7a183789d
POD: 1891ms: 1f01482bf81f01482b2405060314a4b6817161
PDM: 1913ms: 1f01482b59000000001e
PDM: 2047ms: 1f01482bba1f01482b20201a0e6a16e526010095013840000e000e160e0000009300bad7b3
POD: 2266ms: 1f01482b5b1f01482b26
PDM: 2419ms: 1f01482b9ca1009300bad7a183cf60
POD: 2516ms: 1f01482bfd1f01482b240a1d2802bcc000002dc3ff026431
(missed packet?) - small bit of garbled data; looks like the PDM just chirped.
POD: 2640ms: 1f01482bfd1f01482b240a1d2802bcc000002dc3ff026431
PDM 2664ms: 1f01482b5e0000000037
```
