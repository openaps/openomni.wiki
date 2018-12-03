## 6a and 67 failures

All 3 Pods failed in the second basal entry after a last successful status response (without ACK instead of response).

Pete 6a Error:
The last 1/2 hour error with a 2.5 hour basal entry, 
[issue report](https://loop.zulipchat.com/user_uploads/8196/433yL4nZrQJ0lZ1Di05dIPpQ/Loop-Report-2018-11-26-045114-0600.md)

Joe 6a Error:
The first half hour with a 4.0 hour basal entry.
[issue report](https://loop.zulipchat.com/user_uploads/8196/GpC1C4Axpi97RH1y8c8c65JH/Loop-Report-2018-12-01-231323-0800.md)

Joe 67 Error:
2 hours before the end of 8h hour basal entry.
[issue report](https://loop.zulipchat.com/user_uploads/8196/sdfHEbZyCozZijaVrBsuhurp/Loop-Report-2018-12-02-105807-0800_0x69.md)

## 6a Error of Pete:

```
GMT+0000   GMT-0600	Event
           20:30:00	Basal entry (0.60U for 3,5 hours)
03:31:52   21:31:52	Start Pod
05:44:05   23:44:05	Last successful Status response
05:49:47   23:49:47	response with ACK
           00:00:00	1st Basal entry after ACK (0.45U for 2 hours)
           02:00:00	2nd Basal entry after ACK (0.30U for 2.5 hours)
10:10:15   04:10:15	Pod failure $6a (first pulse in last 1/2 hour)
           04:30:00	Basal entry (0.45U for 2.5 hours)
```

## 6a error of Joe:

```
GMT+0000   GMT-0800	Event
           05:00:00	Basal entry 0.85U for 7,5 hours
22:09:52   14:09:52     Start Pod
           15:00:00	Basal entry 0.70U for 1 hour
00:36:03   16:36:03	Last successful status response
00:41:07   16:41:07	response with ACK
	   18:00:00	1st Basal entry after ACK (0.90U for 2 hours)
           20:00:00	2nd Basal entry after ACK (1.10U for 4 hours)
04:36:04   20:36:04	Pod failure $6a (first pulse in first 1/2 hour)
	   00:00:00	Basal entry (0.80U for 2,5 hours)
```

## 67 error of Joe:
```
GMT+0000   GMT-0800     Event
           20:00        1.1 U/h for 4 hours
06:46:18   22:46:18     Message Log start
           00:00        0.8 U/h for 3 hours
10:26:02   02:26:02     one status request command with no response
10:26:03   02:26:03     send status request command with B9 == 04 (ACK instead of response)
           03:00        0.9 U/h for 2 hours
           05:00        0.85 U/h for 8 hours alternating
13:58:04   05:58:04     start of 7 request commands with no response
14:04:09   06:04:09     send status request command with B9 == 04 (ACK instead of response)
16:48:59   08:48:59     start of 4 request commands with no response
16:51:53   08:51:53     send status request command with B9 == 04 (ACK instead of response)
18:52:38   10:52:38     receive Pod failure $67 response
           13:00:00     0.85 U/h for 2 hours alternating
```

## Basal schedule Joe
```
hour 	U/h
00:00	0.80
03:00	0.90
05:00	0.85
07:30	0.85
12:30	0.85
15:00	0.70
18:00	0.90
20:00	1.10
```

## Basal schedule Pete
```
hour 	U/h
00:00	0.45
02:00	0.3
04:30	0.45
07:00	0.6
10:00	0.4
12:00	0.4
15:00	0.4
20:30	0.6
```

## Basal schedule entries/segments Pete 
```
                                    0.45 0.3  0.45 0.6  0.4  0.4  0.6
                                                        8h   2.5h
1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp napp napp napp napp
1a 1a 318a1e4a 00 0190 1f 0098 0000 3804 4003 4804 5006 f004 4004 6006
```
## Basal schedule entries/segments Joe
```
                                    0.80 0.90 0.85 0.85 0.70 0.90 1.10 
                                              8h   2h
1a LL NNNNNNNN 00 CCCC HH SSSS PPPP napp napp napp napp napp napp napp
1a 1a 851072aa 00 0242 2a 1e50 0006 5008 3009 f808 3808 5007 3009 700b
```