## Network bandwidth
* Server side
<pre>
[root@cskwak_centos7 ~]# iperf -s -i 1
------------------------------------------------------------
Server listening on TCP port 5001
TCP window size: 85.3 KByte (default)
------------------------------------------------------------
[  4] local 172.16.105.253 port 5001 connected with 172.16.105.254 port 48688
[ ID] Interval       Transfer     Bandwidth
[  4]  0.0- 1.0 sec  3.56 GBytes  30.6 Gbits/sec
[  4]  1.0- 2.0 sec  2.13 GBytes  18.3 Gbits/sec
[  4]  2.0- 3.0 sec  1.79 GBytes  15.4 Gbits/sec
[  4]  3.0- 4.0 sec  1.81 GBytes  15.6 Gbits/sec
[  4]  4.0- 5.0 sec  1.67 GBytes  14.4 Gbits/sec
[  4]  5.0- 6.0 sec  1.71 GBytes  14.7 Gbits/sec
[  4]  6.0- 7.0 sec  1.80 GBytes  15.4 Gbits/sec
[  4]  7.0- 8.0 sec  1.79 GBytes  15.4 Gbits/sec
[  4]  8.0- 9.0 sec  1.82 GBytes  15.7 Gbits/sec
[  4]  9.0-10.0 sec  1.82 GBytes  15.6 Gbits/sec
[  4]  0.0-10.0 sec  19.9 GBytes  17.1 Gbits/sec
</pre>

* Client side
<pre>
cskwak@cskwak_ubuntu:~$ iperf -c 172.16.105.253 -i 1 -f g -t 10
------------------------------------------------------------
Client connecting to 172.16.105.253, TCP port 5001
TCP window size: 0.00 GByte (default)
------------------------------------------------------------
[  3] local 172.16.105.254 port 48688 connected with 172.16.105.253 port 5001
[ ID] Interval       Transfer     Bandwidth
[  3]  0.0- 1.0 sec  3.56 GBytes  30.6 Gbits/sec
[  3]  1.0- 2.0 sec  2.13 GBytes  18.3 Gbits/sec
[  3]  2.0- 3.0 sec  1.79 GBytes  15.4 Gbits/sec
[  3]  3.0- 4.0 sec  1.81 GBytes  15.6 Gbits/sec
[  3]  4.0- 5.0 sec  1.67 GBytes  14.4 Gbits/sec
[  3]  5.0- 6.0 sec  1.71 GBytes  14.7 Gbits/sec
[  3]  6.0- 7.0 sec  1.80 GBytes  15.4 Gbits/sec
[  3]  7.0- 8.0 sec  1.79 GBytes  15.4 Gbits/sec
[  3]  8.0- 9.0 sec  1.82 GBytes  15.7 Gbits/sec
[  3]  9.0-10.0 sec  1.82 GBytes  15.6 Gbits/sec
[  3]  0.0-10.0 sec  19.9 GBytes  17.1 Gbits/sec
cskwak@cskwak_ubuntu:~$
</pre>