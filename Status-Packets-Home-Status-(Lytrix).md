https://en.wikipedia.org/wiki/Hexadecimal_time 1 
1 Hexadecimal second = 1.318359375 sec
030f0
0e 01 008287               difference between last status request?
* ```1d 18 003 0 f0 0000 02 4 7 ff 8039```  2018-01-04T03:13:19  4+7 =11 47=71
* ```1d 18 003 0 f0 0000 02 3 f ff 8350```  2018-01-04T03:10:46  3+15=18 3f=63
* ```1d 18 003 0 70 0000 02 2 f ff 80e3```  2018-01-04T03:07:09  2+15=17 2f=47 022f = 559 hex second x 1,31835 = 737 seconds = 12 minutes
* ```1d 18 002 f f0 0000 02 2 7 ff 80b2```  2018-01-04T03:05:06  2+7     27=39
* ```1d 18 002 f 70 0000 02 1 3 ff 81d1```  2018-01-04T03:00:38          13=19
* ```1d 18 002 e f0 0000 02 0 b ff 81f0```  2018-01-04T02:58:43          0b=11
* ```1d 18 002 e f0 0000 02 0 7 ff 038e```  2018-01-04T02:56:56          07= 7
* ```1d 18 002 d f0 0000 01 f 3 ff 02fb```                               f3=243
* ```1d 18 002 c 70 0000 01 c f ff 01dd```
* ```1d 18 002 c 70 0000 01 c b ff 0155```
* ```1d 18 002 c 70 0000 01 c b ff 820c```
* ```1d 18 002 c 70 0000 01 c b ff 0082```
* ```1d 18 002 c 70 0000 01 c b ff 83db```
* ```1d 18 002 b f0 0000 01 b f ff 011a```
* ```1d 18 002 b f0 0000 01 b f ff 8243```
* ```1d 18 002 b f0 0000 01 b f ff 00cd```
*             kept bf after schreen went off.
* ```1d 18 002 b f0 0000 01 b 7 ff 83be```
* ```1d 18 002 b 70 0000 01 b 3 ff 8098```
*              kept 11
* ```1d 18 002 b     70 0000 01 ab ff 0 2 21```
*              b=11
* ```1d 18 002 a     f0 0000 01 9b ff 8 2 fc```
*              a=10
* ```1d 18 002 8 f0 0000 01 73 ff 8 0 54```
* ```1d 18 002 6 70 0000 01 2b ff 0 2 58```

* ```1d 18 002 5 70 0000 01 13 ff 8 1 83```
*              144
* ```1d 18 002 4 f0 0000 01 03 ff 8 1 da```        1:05 hour
*       nextstatusreq           hours

* ```1d 18 002 3 f0 0000 00 e3 ff  0 3 a4```
*         23   240    277 255 0 3 164
*         623                               57 minutes=3420
* ```1d 18 002 0 f0 0000 00 9b ff  0 2 72```
*         20 240       155 255 0 2 144      39 minutes=2340 seconds
*         527                  626
* warning replace pod 33 left:
* ```1d 19 05 d4 68 00 40 44 96 97 8 2 ff```
*       14 146 response   660
* warning 40 left:
* ```1d 29 05 b1 e8 00 00 49 0b 28 8 1 3f```

* `44` = 68 hours
* `1d` status response
* `18` status type
* `00` or `05`
* `25` statusrequest sequence number
* `f0` is 240 Units?
* `0000`
* `01` hours Pod active
