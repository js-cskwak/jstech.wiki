## IP setup
* Static or DHCP
> BMC(IPMI) IP 설정은 'static' or 'dhcp' 설정이 가능하다.
<pre>
[root@localhost ~]# ipmitool lan set 1 ipsrc static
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
> Sensor 현재 value 및 threshold 확인
<pre>
[root@localhost ~]# ipmitool sensor
CPU0_TEMP        | 33.000     | degrees C  | ok    | na        | 0.000     | 5.000     | 102.000   | 104.000   | na        
CPU0_DTS         | 71.000     | degrees C  | ok    | na        | na        | na        | na        | na        | na        
CPU1_TEMP        | 31.000     | degrees C  | ok    | na        | 0.000     | 5.000     | 102.000   | 104.000   | na        
CPU1_DTS         | 73.000     | degrees C  | ok    | na        | na        | na        | na        | na        | na        
DIMMG0_TEMP      | 28.000     | degrees C  | ok    | na        | 0.000     | 5.000     | 84.000    | 87.000    | na 
</pre>
> Sensor type 별로 확인하는 방법 (type 명시하지 않으면 전체 출력)
<pre>
[root@localhost ~]# ipmitool sdr type temperature
CPU0_TEMP        | 01h | ok  |  3.1 | 32 degrees C
CPU0_DTS         | 0Ch | ok  |  3.2 | 72 degrees C
CPU1_TEMP        | 02h | ok  |  3.3 | 30 degrees C
CPU1_DTS         | 0Dh | ok  |  3.4 | 74 degrees C
DIMMG0_TEMP      | 04h | ok  |  7.1 | 28 degrees C

[root@localhost ~]# ipmitool sdr type fan
BPB_FAN_1A       | A0h | ok  | 29.1 | 4800 RPM
BPB_FAN_2A       | A2h | ok  | 29.2 | 5550 RPM
BPB_FAN_3A       | A4h | ok  | 29.3 | 4950 RPM
BPB_FAN_4A       | A6h | ok  | 29.4 | 5550 RPM
[root@localhost ~]#

[root@localhost ~]# ipmitool sdr type "power supply"
PS1_Status       | E6h | ok  | 10.1 | Presence detected
PS2_Status       | E7h | ok  | 10.2 | Presence detected
[root@localhost ~]# 
</pre>