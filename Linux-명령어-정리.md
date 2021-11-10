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
-t 숫자로 개수를 조정 한다.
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

## Bonding 설정 방법
* CentOS 7 버전 
ens224, ens256 두개의 NIC를 bond0로 묶는 설정이다.
<pre>
[root@cskwak_centos7 network-scripts]# cat ifcfg-bond0
DEVICE=bond0
NAME=bond0
TYPE=Bond
BONDING_MASTER=yes
BONDING_OPTS="mode=active-backup miimon=100"
IPADDR=192.168.101.112
PREFIX=24
[root@cskwak_centos7 network-scripts]# 
[root@cskwak_centos7 network-scripts]# cat ifcfg-ens224
NAME=ens224
DEVICE=ens224
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
MASTER=bond0
SLAVE=yes
[root@cskwak_centos7 network-scripts]# cat ifcfg-ens256
NAME=ens256
DEVICE=ens256
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
MASTER=bond0
SLAVE=yes
[root@cskwak_centos7 network-scripts]#
</pre>
설정이 된 결과는 아래와 같은 방식으로 확인 한다.
<pre>
[root@cskwak_centos7 network-scripts]# cat /proc/net/bonding/bond0 
Ethernet Channel Bonding Driver: v3.7.1 (April 27, 2011)

Bonding Mode: fault-tolerance (active-backup)
Primary Slave: None
Currently Active Slave: ens224
MII Status: up
MII Polling Interval (ms): 100
Up Delay (ms): 0
Down Delay (ms): 0

Slave Interface: ens224
MII Status: up
Speed: 10000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: 00:50:56:a9:21:ba
Slave queue ID: 0

Slave Interface: ens256
MII Status: up
Speed: 10000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: 00:50:56:a9:c6:a8
Slave queue ID: 0
[root@cskwak_centos7 network-scripts]# 
</pre>
* Ubunt 18.04 버전 
ens224, ens256 두개의 NIC를 bond0로 묶는 설정이다.

<pre>
</pre>