## IP setup
* Static or DHCP
> `[root@localhost ~]# ipmitool lan set 1 ipsrc static`
<pre>
[root@localhost ~]# ipmitool lan set 1 ipaddr 172.16.105.111
Setting LAN IP Address to 172.16.105.111
[root@localhost ~]#
[root@localhost ~]# ipmitool lan set 1 netmask 255.255.0.0
Setting LAN Subnet Mask to 255.255.0.0
[root@localhost ~]#
[root@localhost ~]# ipmitool lan set 1 defgw ipaddr 172.16.200.1
Setting LAN Default Gateway IP to 172.16.200.1
[root@localhost ~]#
</pre>
> 설정 내용 확인
<pre>
[root@localhost ~]# ipmitool lan print 1
Set in Progress         : Set Complete
Auth Type Support       : NONE MD2 MD5 PASSWORD OEM 
Auth Type Enable        : Callback : MD2 MD5 PASSWORD OEM 
                        : User     : MD2 MD5 PASSWORD OEM 
                        : Operator : MD2 MD5 PASSWORD OEM 
                        : Admin    : MD2 MD5 PASSWORD OEM 
                        : OEM      : 
IP Address Source       : Static Address
IP Address              : 172.16.105.111
Subnet Mask             : 255.255.0.0
MAC Address             : b4:2e:99:53:4c:0f
SNMP Community String   : public
IP Header               : TTL=0x40 Flags=0x40 Precedence=0x00 TOS=0x10
BMC ARP Control         : ARP Responses Enabled, Gratuitous ARP Disabled
Gratituous ARP Intrvl   : 0.0 seconds
Default Gateway IP      : 172.16.200.1
Default Gateway MAC     : 00:00:00:00:00:00
Backup Gateway IP       : 0.0.0.0
Backup Gateway MAC      : 00:00:00:00:00:00
802.1q VLAN ID          : Disabled
802.1q VLAN Priority    : 0
RMCP+ Cipher Suites     : 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15
Cipher Suite Priv Max   : Not Available
Bad Password Threshold  : 0
Invalid password disable: no
Attempt Count Reset Int.: 0
User Lockout Interval   : 0
[root@localhost ~]#
</pre>
## Sensor monitoring