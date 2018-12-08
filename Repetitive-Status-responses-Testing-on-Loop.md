Stress test by issuing status requests continuously.

rtlomni capture: [[repeating-get-status-command-Loop]]

#### Restart request < 10 seconds after timeout
```
====== 14:51 Restarted testcommand  < 10 seconds ========
------ 13:55 timeout RL -------
====== 13:55 Restarted testcommand  < 10 seconds ========
------ 14:00 timeout RL -------
====== 14:01 Restarted testcommand  < 10 seconds ========
------ 14:02 timeout RL -------
====== 14:03 Restarted testcommand  < 10 seconds ========
------ 14:04 timeout RL -------
====== 14:04 Restarted testcommand  > 10 seconds  ========
------ 14:05 Got podinsteadofAck error message, testcommand stopped ------
```

#### Restart request > 10 seconds after timeout
```
====== 14:04 Restarted testcommand  < 10 seconds ========
------ 14:07 timeout RL -------
====== 14:07 Restarted testcommand  > 10 seconds ========
------ 14:10 timeout RL -------
====== 14:09 Restarted testcommand  > 10 seconds ========
------ 14:09 Got podinsteadofAck error message, testcommand stopped ------
```

#### Restart request > 10 seconds after timeout with pulse
```
====== 14:18 Restarted testcommand  <  3 seconds ========
------ 14:18 timeout RL -------
====== 14:18 Restarted testcommand  > 10 seconds ========														   pulse just before
------ 14:21 timeout RL -------
====== 14:21 Restarted testcommand  > 10 seconds ======== 
------ 14:26 timeout RL -------
====== 14:26 Restarted testcommand  > 10 seconds ========
------ 14:26 Got podinsteadofAck error message, testcommand stopped ------
```

#### Restart request > 10 seconds after timeouts with pulse
```
====== 14:28 Restarted testcommand  > 10 seconds ========
pulse
------ 14:28 timeout RL -------
====== 14:28 Restarted testcommand  > 10 seconds ======== 
------ 14:28 Got podinsteadofAck error message, testcommand stopped ------
```

#### Restart request > 10 seconds after timeouts
```
====== 14:29 Restarted testcommand  > 10 seconds ======== 
 pulse 14:30
 pulse 14:33
------ 14:34 timeout RL -------
====== 14:34 Restarted testcommand  > 10 seconds ======== 
------ 14:37 timeout RL -------
====== 14:38 Restarted testcommand  > 10 seconds ======== 
------ 14:28 Got podinsteadofAck error message, testcommand stopped ------
```

#### Restart request > 10 seconds after timeouts
```
====== 14:38 Restarted testcommand  > 10 seconds ======== 
------ 14:37 timeout RL -------
====== 14:39 Restarted testcommand  > 10 seconds ======== 
------ 14:39 Got podinsteadofAck error message, testcommand stopped ------
```

#### Restart request > 10 seconds after timeouts no pulse
```
====== 17:25 Restarted testcommand ======== 
------ 17:25 timeout RL -------
====== 17:25 Restarted testcommand  > 10 seconds ======== 
------ 17:26 timeout RL -------
------ 17:26 Got podinsteadofAck error message, testcommand stopped ------
```

#### Restart request > 10 seconds after timeouts no pulse
```
====== 17:26 Restarted testcommand  > 10 seconds ======== 
------ 17:30 timeout RL -------
====== 17:30 Restarted testcommand  > 10 seconds ======== 
------ 17:30 Got podinsteadofAck error message, testcommand stopped ------
```

#### Restart request > 10 seconds after timeouts
```
====== 17:31 Restarted testcommand  > 10 seconds ======== 
------ 17:33 timeout RL -------
====== 17:33 Restarted testcommand  > 10 seconds ======== 
------ 17:34 timeout RL -------
====== 17:34 Restarted testcommand  > 10 seconds ======== 
------ 17:34 timeout RL -------
====== 17:34 Restarted testcommand  > 10 seconds ======== 
------ 17:34 Got podinsteadofAck error message, testcommand stopped ------
```

#### Restart request < 10 seconds after timeouts
```
====== 17:35 Restarted testcommand  > 10 seconds ======== 
------ 17:36 Got podinsteadofAck error message, testcommand stopped ------

====== 17:36 Restarted testcommand  < 10 seconds ======== 
------ 17:37 timeout RL -------
====== 17:37 Restarted testcommand  < 10 seconds ======== 
------ 17:37 timeout RL -------
====== 17:37 Restarted testcommand  < 10 seconds ======== 
------ 17:38 timeout RL -------
====== 17:37 Restarted testcommand  < 10 seconds ======== 
------ 17:47 timeout RL -------
====== 17:47 Restarted testcommand  > 10 seconds ======== 
------ 17:47 Got podinsteadofAck error message, testcommand stopped ------
```

#### Restart request > 1 minute after timeouts
```
====== 17:50 Restarted testcommand  = 3 minutes ======== 
------ 17:53 timeout RL -------
====== 17:54 Restarted testcommand  = 1 minute ======== 
------ 17:57 timeout RL -------
====== 17:57 Restarted testcommand  > 10 seconds ======== 
------ 17:47 Got podinsteadofAck error message, testcommand stopped ------
```