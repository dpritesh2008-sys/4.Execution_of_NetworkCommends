# 4.Execution_of_NetworkCommands
## Name : Ritesh DP
## Reg. No. : 212225040339
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
## Procedure: To do this EXPERIMENT- follows these steps:
<BR>
In this EXPERIMENT- students have to understand basic networking commands e.g cpdump, netstat, ifconfig, nslookup ,traceroute and also Capture ping and traceroute PDUs using a network protocol analyzer 
<BR>
All commands related to Network configuration which includes how to switch to privilege mode
<BR>
and normal mode and how to configure router interface and how to save this configuration to
<BR>
flash memory or permanent memory.
<BR>
This commands includes
<BR>
• Configuring the Router commands
<BR>
• General Commands to configure network
<BR>
• Privileged Mode commands of a router 
<BR>
• Router Processes & Statistics
<BR>
• IP Commands
<BR>
• Other IP Commands e.g. show ip route etc.
<BR>

## Output
~~~
Microsoft Windows [Version 10.0.26300.9974]
(c) Microsoft Corporation. All rights reserved.

C:\Users\acer>ipconfig /all

Windows IP Configuration

   Host Name . . . . . . . . . . . . : Hack
   Primary Dns Suffix  . . . . . . . :
   Node Type . . . . . . . . . . . . : Mixed
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No

Wireless LAN adapter Local Area Connection* 9:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter
   Physical Address. . . . . . . . . : FC-6D-77-89-7D-3B
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Intel(R) Wi-Fi 6E AX211 160MHz
   Physical Address. . . . . . . . . : FC-6D-77-89-7D-3A
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   IPv6 Address. . . . . . . . . . . : 2401:4900:7b7a:bfc9:3336:a5bf:799c:81fe(Preferred)
   Temporary IPv6 Address. . . . . . : 2401:4900:7b7a:bfc9:b41a:1baa:7808:2783(Preferred)
   Link-local IPv6 Address . . . . . : fe80::e4fb:c77b:20f7:e770%16(Preferred)
   IPv4 Address. . . . . . . . . . . : 10.111.91.32(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Saturday, December 5, 2026 1:38:30 PM
   Lease Expires . . . . . . . . . . : Saturday, December 5, 2026 4:35:39 PM
   Default Gateway . . . . . . . . . : fe80::cc7c:31ff:fe52:c5ea%16
                                       10.111.91.221
   DHCP Server . . . . . . . . . . . : 10.111.91.221
   DHCPv6 IAID . . . . . . . . . . . : 150760823
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-30-48-6D-BD-74-D4-DD-CF-7E-23
   DNS Servers . . . . . . . . . . . : 10.111.91.221
                                       2401:4900:7b7a:bfc9::13
   NetBIOS over Tcpip. . . . . . . . : Enabled

Ethernet adapter Ethernet:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Realtek PCIe GbE Family Controller
   Physical Address. . . . . . . . . : 74-D4-DD-CF-7E-23
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

C:\Users\acer>ping google.com

Pinging google.com [2404:6800:4007:80f::200e] with 32 bytes of data:
Reply from 2404:6800:4007:80f::200e: time=61ms
Reply from 2404:6800:4007:80f::200e: time=47ms
Reply from 2404:6800:4007:80f::200e: time=47ms
Reply from 2404:6800:4007:80f::200e: time=61ms

Ping statistics for 2404:6800:4007:80f::200e:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 47ms, Maximum = 61ms, Average = 54ms

C:\Users\acer>tracert google.com

Tracing route to google.com [2404:6800:4007:80f::200e]
over a maximum of 30 hops:

  1     9 ms     3 ms     2 ms  2401:4900:7b7a:bfc9::13
  2     *        *        *     Request timed out.
  3    45 ms    30 ms    35 ms  2401:4900:0:fc7::1
  4    35 ms    28 ms    45 ms  2401:4900:0:6fb::2
  5    61 ms    39 ms    50 ms  2401:4900:0:6f5::1
  6    40 ms     *       49 ms  2404:a800:3a00:1::7da
  7    33 ms    80 ms    43 ms  2404:a800:3a00:1::7d9
  8    31 ms    30 ms    38 ms  2404:a800::92
  9    43 ms    33 ms    34 ms  2001:4860:1:1::674
 10    26 ms    65 ms    24 ms  2001:4860:0:1::9fd3
 11    37 ms    62 ms    21 ms  2001:4860:0:1::55c9
 12    22 ms   150 ms   114 ms  maa05s05-in-x0e.1e100.net [2404:6800:4007:80f::200e]

Trace complete.

C:\Users\acer>nslookup wikipedia.org
Server:  UnKnown
Address:  10.111.91.221

Non-authoritative answer:
Name:    wikipedia.org
Addresses:  2001:df2:e500:ed1a::1
          103.102.166.224


C:\Users\acer>netstat -ano

Active Connections

  Proto  Local Address          Foreign Address        State           PID
  TCP    0.0.0.0:80             0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       2020
  TCP    0.0.0.0:445            0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:1309           0.0.0.0:0              LISTENING       5528
  TCP    0.0.0.0:5040           0.0.0.0:0              LISTENING       11448
  TCP    0.0.0.0:49664          0.0.0.0:0              LISTENING       1760
  TCP    0.0.0.0:49665          0.0.0.0:0              LISTENING       1588
  TCP    0.0.0.0:49666          0.0.0.0:0              LISTENING       2396
  TCP    0.0.0.0:49667          0.0.0.0:0              LISTENING       3636
  TCP    0.0.0.0:49668          0.0.0.0:0              LISTENING       4592
  TCP    0.0.0.0:49671          0.0.0.0:0              LISTENING       1704
  TCP    0.0.0.0:58995          0.0.0.0:0              LISTENING       4900
  TCP    10.111.91.32:139       0.0.0.0:0              LISTENING       4
  TCP    10.111.91.32:49187     13.107.5.93:443        TIME_WAIT       0
  TCP    10.111.91.32:50281     140.82.113.26:443      ESTABLISHED     5892
  TCP    10.111.91.32:51412     140.82.113.21:443      ESTABLISHED     35884
  TCP    10.111.91.32:52427     140.82.113.21:443      CLOSE_WAIT      35884
  TCP    10.111.91.32:52906     111.91.50.6:443        CLOSE_WAIT      34344
  TCP    10.111.91.32:55662     140.82.113.21:443      ESTABLISHED     35004
  TCP    10.111.91.32:55663     74.151.238.97:443      ESTABLISHED     10420
  TCP    10.111.91.32:56037     74.151.238.140:443     ESTABLISHED     35884
  TCP    10.111.91.32:57131     13.107.6.254:443       ESTABLISHED     16468
  TCP    10.111.91.32:57890     204.79.197.222:443     ESTABLISHED     16468
  TCP    10.111.91.32:58651     13.107.5.93:443        TIME_WAIT       0
  TCP    10.111.91.32:59206     52.140.63.241:443      ESTABLISHED     35884
  TCP    10.111.91.32:59403     74.151.238.140:443     ESTABLISHED     35884
  TCP    10.111.91.32:59469     20.199.39.224:443      ESTABLISHED     35884
  TCP    10.111.91.32:59620     140.82.113.21:443      CLOSE_WAIT      35884
  TCP    10.111.91.32:60007     140.82.113.21:443      CLOSE_WAIT      35884
  TCP    10.111.91.32:60013     20.184.175.15:443      ESTABLISHED     18972
  TCP    10.111.91.32:60015     74.151.238.97:443      TIME_WAIT       0
  TCP    10.111.91.32:60018     13.107.5.93:443        TIME_WAIT       0
  TCP    10.111.91.32:60020     74.151.238.97:443      TIME_WAIT       0
  TCP    10.111.91.32:60382     52.140.63.241:443      ESTABLISHED     35884
  TCP    10.111.91.32:62097     20.207.73.85:443       ESTABLISHED     35884
  TCP    10.111.91.32:62134     140.82.113.21:443      TIME_WAIT       0
  TCP    10.111.91.32:62290     13.107.5.93:443        ESTABLISHED     35884
  TCP    10.111.91.32:62291     74.151.238.140:443     TIME_WAIT       0
  TCP    10.111.91.32:62482     20.207.73.85:443       TIME_WAIT       0
  TCP    10.111.91.32:62483     74.151.238.140:443     TIME_WAIT       0
  TCP    10.111.91.32:63032     140.82.113.21:443      ESTABLISHED     35884
  TCP    10.111.91.32:63202     13.107.5.93:443        ESTABLISHED     35884
  TCP    10.111.91.32:63684     20.190.146.39:443      TIME_WAIT       0
  TCP    10.111.91.32:64075     140.82.113.21:443      ESTABLISHED     35884
  TCP    10.111.91.32:64979     20.207.73.85:443       ESTABLISHED     35884
  TCP    127.0.0.1:4343         0.0.0.0:0              LISTENING       4952
  TCP    127.0.0.1:4449         0.0.0.0:0              LISTENING       4976
  TCP    127.0.0.1:4709         0.0.0.0:0              LISTENING       34344
  TCP    127.0.0.1:5141         0.0.0.0:0              LISTENING       4928
  TCP    127.0.0.1:5141         127.0.0.1:63098        ESTABLISHED     4928
  TCP    127.0.0.1:9993         0.0.0.0:0              LISTENING       18092
  TCP    127.0.0.1:15152        0.0.0.0:0              LISTENING       8316
  TCP    127.0.0.1:19443        0.0.0.0:0              LISTENING       4944
  TCP    127.0.0.1:46753        0.0.0.0:0              LISTENING       9904
  TCP    127.0.0.1:46760        0.0.0.0:0              LISTENING       9904
  TCP    127.0.0.1:46934        0.0.0.0:0              LISTENING       27200
  TCP    127.0.0.1:46935        0.0.0.0:0              LISTENING       27200
  TCP    127.0.0.1:46935        127.0.0.1:54775        ESTABLISHED     27200
  TCP    127.0.0.1:46936        0.0.0.0:0              LISTENING       13024
  TCP    127.0.0.1:46936        127.0.0.1:57052        ESTABLISHED     13024
  TCP    127.0.0.1:46937        0.0.0.0:0              LISTENING       13024
  TCP    127.0.0.1:46937        127.0.0.1:57055        ESTABLISHED     13024
  TCP    127.0.0.1:49669        127.0.0.1:49670        ESTABLISHED     5000
  TCP    127.0.0.1:49670        127.0.0.1:49669        ESTABLISHED     5000
  TCP    127.0.0.1:49674        127.0.0.1:49675        ESTABLISHED     9904
  TCP    127.0.0.1:49675        127.0.0.1:49674        ESTABLISHED     9904
  TCP    127.0.0.1:49691        127.0.0.1:58995        ESTABLISHED     5580
  TCP    127.0.0.1:51779        0.0.0.0:0              LISTENING       5000
  TCP    127.0.0.1:51780        0.0.0.0:0              LISTENING       5000
  TCP    127.0.0.1:51781        0.0.0.0:0              LISTENING       5000
  TCP    127.0.0.1:51782        0.0.0.0:0              LISTENING       5000
  TCP    127.0.0.1:54769        127.0.0.1:54770        ESTABLISHED     27200
  TCP    127.0.0.1:54770        127.0.0.1:54769        ESTABLISHED     27200
  TCP    127.0.0.1:54771        127.0.0.1:54772        ESTABLISHED     27200
  TCP    127.0.0.1:54772        127.0.0.1:54771        ESTABLISHED     27200
  TCP    127.0.0.1:54773        127.0.0.1:54774        ESTABLISHED     33068
  TCP    127.0.0.1:54774        127.0.0.1:54773        ESTABLISHED     33068
  TCP    127.0.0.1:54775        127.0.0.1:46935        ESTABLISHED     33068
  TCP    127.0.0.1:57046        127.0.0.1:57047        ESTABLISHED     13024
  TCP    127.0.0.1:57047        127.0.0.1:57046        ESTABLISHED     13024
  TCP    127.0.0.1:57048        127.0.0.1:57049        ESTABLISHED     13024
  TCP    127.0.0.1:57049        127.0.0.1:57048        ESTABLISHED     13024
  TCP    127.0.0.1:57050        127.0.0.1:57051        ESTABLISHED     13008
  TCP    127.0.0.1:57051        127.0.0.1:57050        ESTABLISHED     13008
  TCP    127.0.0.1:57052        127.0.0.1:46936        ESTABLISHED     13008
  TCP    127.0.0.1:57053        127.0.0.1:57054        ESTABLISHED     13008
  TCP    127.0.0.1:57054        127.0.0.1:57053        ESTABLISHED     13008
  TCP    127.0.0.1:57055        127.0.0.1:46937        ESTABLISHED     13008
  TCP    127.0.0.1:58995        127.0.0.1:49691        ESTABLISHED     4900
  TCP    127.0.0.1:58995        127.0.0.1:61145        ESTABLISHED     4900
  TCP    127.0.0.1:61145        127.0.0.1:58995        ESTABLISHED     18092
  TCP    127.0.0.1:62098        0.0.0.0:0              LISTENING       10420
  TCP    127.0.0.1:63098        127.0.0.1:5141         ESTABLISHED     12712
  TCP    [::]:80                [::]:0                 LISTENING       4
  TCP    [::]:135               [::]:0                 LISTENING       2020
  TCP    [::]:445               [::]:0                 LISTENING       4
  TCP    [::]:49664             [::]:0                 LISTENING       1760
  TCP    [::]:49665             [::]:0                 LISTENING       1588
  TCP    [::]:49666             [::]:0                 LISTENING       2396
  TCP    [::]:49667             [::]:0                 LISTENING       3636
  TCP    [::]:49668             [::]:0                 LISTENING       4592
  TCP    [::]:49671             [::]:0                 LISTENING       1704
  TCP    [::]:58995             [::]:0                 LISTENING       4900
  TCP    [::1]:15161            [::]:0                 LISTENING       18092
  TCP    [::1]:15161            [::1]:54837            ESTABLISHED     18092
  TCP    [::1]:15161            [::1]:61104            ESTABLISHED     18092
  TCP    [::1]:15161            [::1]:63689            TIME_WAIT       0
  TCP    [::1]:15161            [::1]:63690            TIME_WAIT       0
  TCP    [::1]:24642            [::]:0                 LISTENING       20044
  TCP    [::1]:42050            [::]:0                 LISTENING       16476
  TCP    [::1]:54837            [::1]:15161            ESTABLISHED     8424
  TCP    [::1]:61104            [::1]:15161            ESTABLISHED     18092
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:49186  [2603:1061:14:154::1]:443  ESTABLISHED     35884
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:49673  [2606:4700:83b1:d8b7:9a3b:628:ccf5:ac50]:443  ESTABLISHED     5892
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:49901  [2600:140f:5e00:a89::3114]:443  ESTABLISHED     16468
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:50405  [2603:1061:14:153::1]:443  ESTABLISHED     16468
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:52814  [2603:1040:a06:3::13]:443  ESTABLISHED     11960
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:55128  [2a03:2880:f334:120:face:b00c:0:167]:443  ESTABLISHED     20712
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:55429  [2603:1040:a06:6::2]:443  ESTABLISHED     5924
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:55614  [2606:4700:83b1:d8b7:9a3b:625:ccf5:ac50]:443  ESTABLISHED     5892
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:55824  [2603:1061:14:154::1]:443  ESTABLISHED     35884
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:56604  [2600:140f:2400:192::ae0]:443  ESTABLISHED     16468
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:56958  [2606:4700:83b1:d8b7:9a3b:625:ccf5:ac50]:443  TIME_WAIT       0
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:58246  [2603:1061:14:154::1]:443  ESTABLISHED     35884
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:58278  [2603:1030:504:2::608]:443  ESTABLISHED     35884
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:58650  [2603:1061:10::16]:443  ESTABLISHED     35884
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:59608  [2620:1ec:50::254]:443  ESTABLISHED     16468
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:60260  [2606:4700:83b2:7cbc:c23b:628:5ff2:75c4]:443  ESTABLISHED     5892
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:61509  [2600:140f:2400:192::ae0]:443  ESTABLISHED     16468
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:61650  [2404:6800:4003:c03::bc]:5228  ESTABLISHED     5892
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:62466  [2606:4700:83b2:7cbc:c2fe:625:5ff2:75c4]:443  ESTABLISHED     5892
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:62467  [2603:1046:c06:c51::2]:443  ESTABLISHED     34464
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:63683  [2620:1ec:27:e685::cafe:e685]:443  ESTABLISHED     16468
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:63687  [2620:117:c004:320:107:167:96:44]:443  TIME_WAIT       0
  TCP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:65299  [2600:140f:2400:192::ae0]:443  ESTABLISHED     16468
  UDP    0.0.0.0:5050           *:*                                    11448
  UDP    0.0.0.0:5353           *:*                                    5892
  UDP    0.0.0.0:5353           *:*                                    2112
  UDP    0.0.0.0:5353           *:*                                    2304
  UDP    0.0.0.0:5353           *:*                                    2112
  UDP    0.0.0.0:5353           *:*                                    5892
  UDP    0.0.0.0:5355           *:*                                    2304
  UDP    0.0.0.0:50336          *:*                                    5580
  UDP    0.0.0.0:54219          *:*                                    5892
  UDP    10.111.91.32:137       *:*                                    4
  UDP    10.111.91.32:138       *:*                                    4
  UDP    10.111.91.32:1900      *:*                                    8068
  UDP    10.111.91.32:2177      *:*                                    28288
  UDP    10.111.91.32:57753     *:*                                    8068
  UDP    127.0.0.1:1900         *:*                                    8068
  UDP    127.0.0.1:49664        127.0.0.1:49664                        5396
  UDP    127.0.0.1:50335        *:*                                    5580
  UDP    127.0.0.1:57754        *:*                                    8068
  UDP    [::]:5353              *:*                                    5892
  UDP    [::]:5353              *:*                                    2112
  UDP    [::]:5353              *:*                                    2304
  UDP    [::]:5355              *:*                                    2304
  UDP    [::]:54219             [2001:4860:4826:7700::]:443                  5892
  UDP    [::1]:1900             *:*                                    8068
  UDP    [::1]:57752            *:*                                    8068
  UDP    [2401:4900:7b7a:bfc9:3336:a5bf:799c:81fe]:2177  *:*                                    28288
  UDP    [2401:4900:7b7a:bfc9:b41a:1baa:7808:2783]:2177  *:*                                    28288
  UDP    [fe80::e4fb:c77b:20f7:e770%16]:1900  *:*                                    8068
  UDP    [fe80::e4fb:c77b:20f7:e770%16]:2177  *:*                                    28288
  UDP    [fe80::e4fb:c77b:20f7:e770%16]:57751  *:*                                    8068

C:\Users\acer>arp -a

Interface: 10.111.91.32 --- 0x10
  Internet Address      Physical Address      Type
  10.111.91.221         ce-7c-31-52-c5-ea     dynamic
  10.111.91.255         ff-ff-ff-ff-ff-ff     static
  224.0.0.2             01-00-5e-00-00-02     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static

C:\Users\acer>route print
===========================================================================
Interface List
  6...fc 6d 77 89 7d 3b ......Microsoft Wi-Fi Direct Virtual Adapter
 16...fc 6d 77 89 7d 3a ......Intel(R) Wi-Fi 6E AX211 160MHz
 10...74 d4 dd cf 7e 23 ......Realtek PCIe GbE Family Controller
  1...........................Software Loopback Interface 1
===========================================================================

IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0    10.111.91.221     10.111.91.32     35
      10.111.91.0    255.255.255.0         On-link      10.111.91.32    291
     10.111.91.32  255.255.255.255         On-link      10.111.91.32    291
    10.111.91.255  255.255.255.255         On-link      10.111.91.32    291
        127.0.0.0        255.0.0.0         On-link         127.0.0.1    331
        127.0.0.1  255.255.255.255         On-link         127.0.0.1    331
  127.255.255.255  255.255.255.255         On-link         127.0.0.1    331
        224.0.0.0        240.0.0.0         On-link         127.0.0.1    331
        224.0.0.0        240.0.0.0         On-link      10.111.91.32    291
  255.255.255.255  255.255.255.255         On-link         127.0.0.1    331
  255.255.255.255  255.255.255.255         On-link      10.111.91.32    291
===========================================================================
Persistent Routes:
  None

IPv6 Route Table
===========================================================================
Active Routes:
 If Metric Network Destination      Gateway
 16     51 ::/0                     fe80::cc7c:31ff:fe52:c5ea
  1    331 ::1/128                  On-link
 16     51 2401:4900:7b7a:bfc9::/64 On-link
 16    291 2401:4900:7b7a:bfc9:3336:a5bf:799c:81fe/128
                                    On-link
 16    291 2401:4900:7b7a:bfc9:b41a:1baa:7808:2783/128
                                    On-link
 16    291 fe80::/64                On-link
 16    291 fe80::e4fb:c77b:20f7:e770/128
                                    On-link
  1    331 ff00::/8                 On-link
 16    291 ff00::/8                 On-link
===========================================================================
Persistent Routes:
  None

C:\Users\acer>hostname
Hack

C:\Users\acer>getmac

Physical Address    Transport Name
=================== ==========================================================
FC-6D-77-89-7D-3A   \Device\Tcpip_{C2F08C49-97BC-4ADC-9D19-62E2DF1CF9B9}
74-D4-DD-CF-7E-23   Media disconnected

C:\Users\acer>systeminfo
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
Host Name:                     HACK
OS Name:                       Microsoft Windows 11 Home Single Language
OS Version:                    10.0.26300 N/A Build 26300
OS Manufacturer:               Microsoft Corporation
OS Configuration:              Standalone Workstation
OS Build Type:                 Multiprocessor Free
Registered Owner:              acer
Registered Organization:       N/A
Product ID:                    00342-42784-08437-AAOEM
Original Install Date:         9/1/2025, 3:21:05 PM
System Boot Time:              12/2/2026, 8:05:53 AM
System Manufacturer:           Acer
System Model:                  TravelMate P215-75-G2-TCO
System Type:                   x64-based PC
Processor(s):                  1 Processor(s) Installed.
                               [01]: Intel64 Family 6 Model 170 Stepping 4 GenuineIntel ~1200 Mhz
BIOS Version:                  INSYDE Corp. V1.05tt01a, 9/1/2025
Windows Directory:             C:\Windows
System Directory:              C:\Windows\system32
Boot Device:                   \Device\HarddiskVolume1
System Locale:                 en-us;English (United States)
Input Locale:                  00004009
Time Zone:                     (UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi
Total Physical Memory:         15,869 MB
Available Physical Memory:     4,602 MB
Virtual Memory: Max Size:      26,109 MB
Virtual Memory: Available:     9,685 MB
Virtual Memory: In Use:        16,424 MB
Page File Location(s):         C:\pagefile.sys
Domain:                        WORKGROUP
Logon Server:                  \\HACK
Hotfix(s):                     5 Hotfix(s) Installed.
                               [01]: KB5127694
                               [02]: KB5054156
                               [03]: KB5121794
                               [04]: KB5132061
                               [05]: KB5132688
Network Card(s):               2 NIC(s) Installed.
                               [01]: Intel(R) Wi-Fi 6E AX211 160MHz
                                     Connection Name: Wi-Fi
                                     DHCP Enabled:    Yes
                                     DHCP Server:     10.111.91.221
                                     IP address(es)
                                     [01]: 10.111.91.32
                                     [02]: fe80::e4fb:c77b:20f7:e770
                                     [03]: 2401:4900:7b7a:bfc9:b41a:1baa:7808:2783
                                     [04]: 2401:4900:7b7a:bfc9:3336:a5bf:799c:81fe
                               [02]: Realtek PCIe GbE Family Controller
                                     Connection Name: Ethernet
                                     Status:          Media disconnected
Virtualization-based security: Status: Running
                               Required Security Properties:
                                     Base Virtualization Support
                               Available Security Properties:
                                     Base Virtualization Support
                                     Secure Boot
                                     DMA Protection
                                     UEFI Code Readonly
                                     SMM Security Mitigations 1.0
                                     Mode Based Execution Control
                                     APIC Virtualization
                               Services Configured:
                                     Hypervisor enforced Code Integrity
                               Services Running:
                                     Hypervisor enforced Code Integrity
                               App Control for Business policy: Enforced
                               App Control for Business user mode policy: Off
                               Security Features Enabled:
Hyper-V Requirements:          A hypervisor has been detected. Features required for Hyper-V will not be displayed.
~~~
## Result
Thus Execution of Network commands Performed 
