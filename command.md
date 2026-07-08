mtech@programminglab-55:~$ sudo apt install nmap -y
[sudo] password for mtech: 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages were automatically installed and are no longer required:
  apt-clone archdetect-deb dmraid gir1.2-goa-1.0 gir1.2-timezonemap-1.0
  gir1.2-xkl-1.0 kpartx kpartx-boot libdebian-installer4 libdmraid1.0.0.rc16
  libfwupdplugin1 libtimezonemap-data libtimezonemap1 libxmlb1
  linux-headers-oem-20.04c linux-image-oem-20.04c python3-icu python3-pam
  rdate
Use 'sudo apt autoremove' to remove them.
The following additional packages will be installed:
  libblas3 liblinear4 lua-lpeg nmap-common
Suggested packages:
  liblinear-tools liblinear-dev ncat ndiff zenmap
The following NEW packages will be installed:
  libblas3 liblinear4 lua-lpeg nmap nmap-common
0 upgraded, 5 newly installed, 0 to remove and 55 not upgraded.
Need to get 5,557 kB of archives.
After this operation, 26.3 MB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu focal/main amd64 libblas3 amd64 3.9.0-1build1 [142 kB]
Get:2 http://archive.ubuntu.com/ubuntu focal/universe amd64 liblinear4 amd64 2.3.0+dfsg-3build1 [41.7 kB]
Get:3 http://archive.ubuntu.com/ubuntu focal/universe amd64 lua-lpeg amd64 1.0.2-1 [31.4 kB]
Get:4 http://archive.ubuntu.com/ubuntu focal-updates/universe amd64 nmap-common all 7.80+dfsg1-2ubuntu0.1 [3,676 kB]
Get:5 http://archive.ubuntu.com/ubuntu focal-updates/universe amd64 nmap amd64 7.80+dfsg1-2ubuntu0.1 [1,666 kB]
Fetched 5,557 kB in 6s (1,001 kB/s)
Selecting previously unselected package libblas3:amd64.
(Reading database ... 220679 files and directories currently installed.)
Preparing to unpack .../libblas3_3.9.0-1build1_amd64.deb ...
Unpacking libblas3:amd64 (3.9.0-1build1) ...
Selecting previously unselected package liblinear4:amd64.
Preparing to unpack .../liblinear4_2.3.0+dfsg-3build1_amd64.deb ...
Unpacking liblinear4:amd64 (2.3.0+dfsg-3build1) ...
Selecting previously unselected package lua-lpeg:amd64.
Preparing to unpack .../lua-lpeg_1.0.2-1_amd64.deb ...
Unpacking lua-lpeg:amd64 (1.0.2-1) ...
Selecting previously unselected package nmap-common.
Preparing to unpack .../nmap-common_7.80+dfsg1-2ubuntu0.1_all.deb ...
Unpacking nmap-common (7.80+dfsg1-2ubuntu0.1) ...
Selecting previously unselected package nmap.
Preparing to unpack .../nmap_7.80+dfsg1-2ubuntu0.1_amd64.deb ...
Unpacking nmap (7.80+dfsg1-2ubuntu0.1) ...
Setting up lua-lpeg:amd64 (1.0.2-1) ...
Setting up libblas3:amd64 (3.9.0-1build1) ...
update-alternatives: using /usr/lib/x86_64-linux-gnu/blas/libblas.so.3 to provid
e /usr/lib/x86_64-linux-gnu/libblas.so.3 (libblas.so.3-x86_64-linux-gnu) in auto
 mode
Setting up nmap-common (7.80+dfsg1-2ubuntu0.1) ...
Setting up liblinear4:amd64 (2.3.0+dfsg-3build1) ...
Setting up nmap (7.80+dfsg1-2ubuntu0.1) ...
Processing triggers for man-db (2.9.1-1) ...
Processing triggers for libc-bin (2.31-0ubuntu9.18) ...
mtech@programminglab-55:~$ ip -a
Usage: ip [ OPTIONS ] OBJECT { COMMAND | help }
       ip [ -force ] -batch filename
where  OBJECT := { link | address | addrlabel | route | rule | neigh | ntable |
                   tunnel | tuntap | maddress | mroute | mrule | monitor | xfrm |
                   netns | l2tp | fou | macsec | tcp_metrics | token | netconf | ila |
                   vrf | sr | nexthop }
       OPTIONS := { -V[ersion] | -s[tatistics] | -d[etails] | -r[esolve] |
                    -h[uman-readable] | -iec | -j[son] | -p[retty] |
                    -f[amily] { inet | inet6 | mpls | bridge | link } |
                    -4 | -6 | -I | -D | -M | -B | -0 |
                    -l[oops] { maximum-addr-flush-attempts } | -br[ief] |
                    -o[neline] | -t[imestamp] | -ts[hort] | -b[atch] [filename] |
                    -rc[vbuf] [size] | -n[etns] name | -N[umeric] | -a[ll] |
                    -c[olor]}
mtech@programminglab-55:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 6c:3c:8c:08:47:e9 brd ff:ff:ff:ff:ff:ff
    inet 10.10.1.90/16 brd 10.10.255.255 scope global dynamic noprefixroute enp1s0
       valid_lft 25515sec preferred_lft 25515sec
    inet6 fe80::d55f:5a6b:5edd:233f/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
mtech@programminglab-55:~$ sudo nmap -A 10.10.2.1/16
Starting Nmap 7.80 ( https://nmap.org ) at 2026-07-08 14:53 IST

mtech@programminglab-55:~$ sudo nmap -A 127.0.0.1/8
Starting Nmap 7.80 ( https://nmap.org ) at 2026-07-08 14:54 IST

mtech@programminglab-55:~$ sudo nmap -A 127.0.0.1
Starting Nmap 7.80 ( https://nmap.org ) at 2026-07-08 14:54 IST
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000054s latency).
Not shown: 998 closed ports
PORT     STATE SERVICE     VERSION
631/tcp  open  ipp         CUPS 2.3
| http-robots.txt: 1 disallowed entry 
|_/
|_http-server-header: CUPS/2.3 IPP/2.1
|_http-title: Home - CUPS 2.3.1
3306/tcp open  nagios-nsca Nagios NSCA
| mysql-info: 
|   Protocol: 10
|   Version: 8.0.42-0ubuntu0.20.04.1
|   Thread ID: 10
|   Capabilities flags: 65535
|   Some Capabilities: LongColumnFlag, Speaks41ProtocolOld, ODBCClient, IgnoreSigpipes, DontAllowDatabaseTableColumn, SupportsTransactions, SupportsCompression, SupportsLoadDataLocal, LongPassword, FoundRows, Speaks41ProtocolNew, Support41Auth, SwitchToSSLAfterHandshake, InteractiveClient, ConnectWithDatabase, IgnoreSpaceBeforeParenthesis, SupportsMultipleStatments, SupportsAuthPlugins, SupportsMultipleResults
|   Status: Autocommit
|   Salt: 7`&#%/\x04s\x14o_\x1DdOeG4_'\x03
|_  Auth Plugin Name: caching_sha2_password
Device type: general purpose
Running: Linux 2.6.X
OS CPE: cpe:/o:linux:linux_kernel:2.6.32
OS details: Linux 2.6.32
Network Distance: 0 hops

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 8.02 seconds
mtech@programminglab-55:~$ sudo nmap -A 10.10.2.1
Starting Nmap 7.80 ( https://nmap.org ) at 2026-07-08 14:55 IST
Nmap scan report for 10.10.2.1
Host is up (0.00045s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 (Ubuntu Linux; protocol 2.0)
MAC Address: 6C:3C:8C:08:4D:56 (Unknown)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.80%E=4%D=7/8%OT=22%CT=1%CU=38589%PV=Y%DS=1%DC=D%G=Y%M=6C3C8C%TM
OS:=6A4E17A7%P=x86_64-pc-linux-gnu)SEQ(SP=102%GCD=1%ISR=10A%TI=Z%CI=Z%II=I%
OS:TS=A)OPS(O1=M5B4ST11NW7%O2=M5B4ST11NW7%O3=M5B4NNT11NW7%O4=M5B4ST11NW7%O5
OS:=M5B4ST11NW7%O6=M5B4ST11)WIN(W1=FE88%W2=FE88%W3=FE88%W4=FE88%W5=FE88%W6=
OS:FE88)ECN(R=Y%DF=Y%T=40%W=FAF0%O=M5B4NNSNW7%CC=Y%Q=)T1(R=Y%DF=Y%T=40%S=O%
OS:A=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0
OS:%Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=40%W=0%S
OS:=A%A=Z%F=R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)U1(R
OS:=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=Y%DFI=N
OS:%T=40%CD=S)

Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.45 ms 10.10.2.1

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 12.76 seconds
mtech@programminglab-55:~$ man nmap
mtech@programminglab-55:~$ sudo apt install tcpdump
[sudo] password for mtech: 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
tcpdump is already the newest version (4.9.3-4ubuntu0.3).
tcpdump set to manually installed.
The following packages were automatically installed and are no longer required:
  apt-clone archdetect-deb dmraid gir1.2-goa-1.0 gir1.2-timezonemap-1.0 gir1.2-xkl-1.0 kpartx kpartx-boot libdebian-installer4 libdmraid1.0.0.rc16 libfwupdplugin1
  libtimezonemap-data libtimezonemap1 libxmlb1 linux-headers-oem-20.04c linux-image-oem-20.04c python3-icu python3-pam rdate
Use 'sudo apt autoremove' to remove them.

0 upgraded, 0 newly installed, 0 to remove and 55 not upgraded.
mtech@programminglab-55:~$ 
student@programminglab-55:~$ man ifconfig
student@programminglab-55:~$ ifconfig -a
enp1s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether 6c:3c:8c:08:47:e9  txqueuelen 1000  (Ethernet)
        RX packets 14892  bytes 3177285 (3.1 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 390  bytes 69333 (69.3 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 10484  bytes 785788 (785.7 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 10484  bytes 785788 (785.7 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

student@programminglab-55:~$ ifconfig -v
enp1s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::d55f:5a6b:5edd:233f  prefixlen 64  scopeid 0x20<link>
        ether 6c:3c:8c:08:47:e9  txqueuelen 1000  (Ethernet)
        RX packets 15476  bytes 3307748 (3.3 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 408  bytes 72442 (72.4 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 10702  bytes 801770 (801.7 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 10702  bytes 801770 (801.7 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

student@programminglab-55:~$ ifconfig -s
Iface      MTU    RX-OK RX-ERR RX-DRP RX-OVR    TX-OK TX-ERR TX-DRP TX-OVR Flg
enp1s0    1500    15556      0      0 0           409      0      0      0 BMRU
lo       65536    10702      0      0 0         10702      0      0      0 LRU
student@programminglab-55:~$ man ipconfig
No manual entry for ipconfig
student@programminglab-55:~$ man ifconfig
student@programminglab-55:~$ man ip
student@programminglab-55:~$ ip-address

Command 'ip-address' not found, but can be installed with:

snap install ip-address
Please ask your administrator.

student@programminglab-55:~$ man ip
student@programminglab-55:~$ 
student@programminglab-55:~$ man ip
student@programminglab-55:~$ whois

Command 'whois' not found, but can be installed with:

apt install whois
Please ask your administrator.

student@programminglab-55:~$ whois www.goole.com

Command 'whois' not found, but can be installed with:

apt install whois
Please ask your administrator.

student@programminglab-55:~$ apt install whois
E: Could not open lock file /var/lib/dpkg/lock-frontend - open (13: Permission denied)
E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), are you root?
student@programminglab-55:~$ sudo apt install whois
[sudo] password for student: 
student is not in the sudoers file.  This incident will be reported.
student@programminglab-55:~$ whois google
% IANA WHOIS server
% for more information on IANA, visit http://www.iana.org
% This query returned 1 object

domain:       GOOGLE

organisation: Charleston Road Registry Inc.
address:      1600 Amphitheatre Parkway
address:      Mountain View CA 94043
address:      United States of America (the)

contact:      administrative
name:         TLD Admin
organisation: Google Inc.
address:      111 8th Avenue
address:      New York NY 10011
address:      United States of America (the)
phone:        +1 404 978 8419
fax-no:       +1 650 492 5631
e-mail:       iana-contact@google.com

contact:      technical
name:         TLD Engineering
organisation: Google Inc.
address:      76 Ninth Avenue, 4th Floor
address:      New York NY 10011
address:      United States of America (the)
phone:        +1 404 978 8419
fax-no:       +1 650 492 5631
e-mail:       crr-tech@google.com

nserver:      NS-TLD1.CHARLESTONROADREGISTRY.COM 2001:4860:4802:32:0:0:0:69 216.239.32.105
nserver:      NS-TLD2.CHARLESTONROADREGISTRY.COM 2001:4860:4802:34:0:0:0:69 216.239.34.105
nserver:      NS-TLD3.CHARLESTONROADREGISTRY.COM 2001:4860:4802:36:0:0:0:69 216.239.36.105
nserver:      NS-TLD4.CHARLESTONROADREGISTRY.COM 2001:4860:4802:38:0:0:0:69 216.239.38.105
nserver:      NS-TLD5.CHARLESTONROADREGISTRY.COM 2001:4860:4805:0:0:0:0:69 216.239.60.105
ds-rdata:     6125 8 2 80f8b78d23107153578bad3800e9543500474e5c30c29698b40a3db23ed9da9f

whois:        

status:       ACTIVE
remarks:      Registration information: https://www.registry.google

created:      2014-09-04
changed:      2025-04-11
source:       IANA

student@programminglab-55:~$ whois ksrtc
No whois server is known for this kind of object.
student@programminglab-55:~$ whois ksrtcbooking
No whois server is known for this kind of object.
student@programminglab-55:~$ whois irctc.com
   Domain Name: IRCTC.COM
   Registry Domain ID: 86976580_DOMAIN_COM-VRSN
   Registrar WHOIS Server: whois.PublicDomainRegistry.com
   Registrar URL: http://www.publicdomainregistry.com
   Updated Date: 2022-05-18T10:57:02Z
   Creation Date: 2002-05-27T08:18:54Z
   Registry Expiry Date: 2027-05-27T08:18:54Z
   Registrar: PDR Ltd. d/b/a PublicDomainRegistry.com
   Registrar IANA ID: 303
   Registrar Abuse Contact Email: abuse-contact@publicdomainregistry.com
   Registrar Abuse Contact Phone: +1.2013775952
   Domain Status: ok https://icann.org/epp#ok
   Name Server: NS1.RCIL.GOV.IN
   Name Server: NS2.RCIL.GOV.IN
   DNSSEC: unsigned
   URL of the ICANN Whois Inaccuracy Complaint Form: https://www.icann.org/wicf/
>>> Last update of whois database: 2026-07-08T08:57:21Z <<<

For more information on Whois status codes, please visit https://icann.org/epp

NOTICE: The expiration date displayed in this record is the date the
registrar's sponsorship of the domain name registration in the registry is
currently set to expire. This date does not necessarily reflect the expiration
date of the domain name registrant's agreement with the sponsoring
registrar.  Users may consult the sponsoring registrar's Whois database to
view the registrar's reported date of expiration for this registration.

TERMS OF USE: You are not authorized to access or query our Whois
database through the use of electronic processes that are high-volume and
automated except as reasonably necessary to register domain names or
modify existing registrations; the Data in VeriSign Global Registry
Services' ("VeriSign") Whois database is provided by VeriSign for
information purposes only, and to assist persons in obtaining information
about or related to a domain name registration record. VeriSign does not
guarantee its accuracy. By submitting a Whois query, you agree to abide
by the following terms of use: You agree that you may use this Data only
for lawful purposes and that under no circumstances will you use this Data
to: (1) allow, enable, or otherwise support the transmission of mass
unsolicited, commercial advertising or solicitations via e-mail, telephone,
or facsimile; or (2) enable high volume, automated, electronic processes
that apply to VeriSign (or its computer systems). The compilation,
repackaging, dissemination or other use of this Data is expressly
prohibited without the prior written consent of VeriSign. You agree not to
use electronic processes that are automated and high-volume to access or
query the Whois database except as reasonably necessary to register
domain names or modify existing registrations. VeriSign reserves the right
to restrict your access to the Whois database in its sole discretion to ensure
operational stability.  VeriSign may restrict or terminate your access to the
Whois database for failure to abide by these terms of use. VeriSign
reserves the right to modify these terms at any time.

The Registry database contains ONLY .COM, .NET, .EDU domains and
Registrars.
Domain Name: IRCTC.COM
Registry Domain ID: 86976580_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.publicdomainregistry.com
Registrar URL: www.publicdomainregistry.com
Updated Date: 2025-08-06T10:16:49Z
Creation Date: 2002-05-27T08:18:54Z
Registrar Registration Expiration Date: 2027-05-27T08:18:54Z
Registrar: PDR Ltd. d/b/a PublicDomainRegistry.com
Registrar IANA ID: 303
Domain Status: OK https://icann.org/epp#OK
Registry Registrant ID: Not Available From Registry
Registrant Name: IRCTC
Registrant Organization: REDACTED FOR PRIVACY
Registrant Street: IRCTC, 2nd Floor, Tower D World Trade Center, Nauroji Nagar   
Registrant City: new delhi
Registrant State/Province: Delhi
Registrant Postal Code: 110029
Registrant Country: IN
Registrant Phone: +91.35464079
Registrant Phone Ext: 
Registrant Fax: 
Registrant Fax Ext: 
Registrant Email: netops@irctc.co.in
Registry Admin ID: Not Available From Registry
Admin Name: IRCTC
Admin Organization: Indian Railway Catering and Tourism Corporation Ltd
Admin Street: IRCTC, 2nd Floor, Tower D World Trade Center, Nauroji Nagar  
Admin City: new delhi
Admin State/Province: Delhi
Admin Postal Code: 110029
Admin Country: IN
Admin Phone: +91.35464079
Admin Phone Ext: 
Admin Fax: 
Admin Fax Ext: 
Admin Email: netops@irctc.co.in
Registry Tech ID: Not Available From Registry
Tech Name: IRCTC
Tech Organization: Indian Railway Catering and Tourism Corporation Ltd
Tech Street: IRCTC, 2nd Floor, Tower D World Trade Center, Nauroji Nagar  
Tech City: new delhi
Tech State/Province: Delhi
Tech Postal Code: 110029
Tech Country: IN
Tech Phone: +91.35464079
Tech Phone Ext: 
Tech Fax: 
Tech Fax Ext: 
Tech Email: netops@irctc.co.in
Name Server: ns1.rcil.gov.in
Name Server: ns2.rcil.gov.in
DNSSEC: Unsigned
Registrar Abuse Contact Email: abuse-contact@publicdomainregistry.com
Registrar Abuse Contact Phone: +1.2013775952
URL of the ICANN WHOIS Data Problem Reporting System: http://wdprs.internic.net/
>>> Last update of WHOIS database: 2026-07-08T08:57:35Z <<<

For more information on Whois status codes, please visit https://icann.org/epp

Registration Service Provided By: BIGROCK

The data in this whois database is provided to you for information purposes 
only, that is, to assist you in obtaining information about or related to a 
domain name registration record. We make this information available "as is",
and do not guarantee its accuracy. By submitting a whois query, you agree 
that you will use this data only for lawful purposes and that, under no 
circumstances will you use this data to: 
(1) enable high volume, automated, electronic processes that stress or load 
this whois database system providing you this information; or 
(2) allow, enable, or otherwise support the transmission of mass unsolicited, 
commercial advertising or solicitations via direct mail, electronic mail, or 
by telephone. 
The compilation, repackaging, dissemination or other use of this data is 
expressly prohibited without prior written consent from us. The Registrar of 
record is PDR Ltd. d/b/a PublicDomainRegistry.com. 
We reserve the right to modify these terms at any time. 
By submitting this query, you agree to abide by these terms.


student@programminglab-55:~$ whois nssce
No whois server is known for this kind of object.
student@programminglab-55:~$ whois nssce.ac.in
getaddrinfo(whois.registry.in): Name or service not known
student@programminglab-55:~$ ip goole
Object "goole" is unknown, try "ip help".
student@programminglab-55:~$ ip google
Object "google" is unknown, try "ip help".
student@programminglab-55:~$ whois 103.252.142.27
% [whois.apnic.net]
% Whois data copyright terms    http://www.apnic.net/db/dbcopyright.html

% Information related to '103.252.142.0 - 103.252.143.255'

% Abuse contact for '103.252.142.0 - 103.252.143.255' is 'prakash@cris.org.in'

inetnum:        103.252.142.0 - 103.252.143.255
netname:        CRIS-ND-21-IN
descr:          Centre For Railway Information Systems
admin-c:        RC796-AP
tech-c:         RC796-AP
country:        IN
mnt-by:         MAINT-IN-IRINN
mnt-routes:     MAINT-CRIS-ND-21-IN
mnt-routes:     MAINT-IN-IRINN
mnt-irt:        IRT-CRIS-ND-21-IN
status:         ASSIGNED PORTABLE
last-modified:  2025-08-11T22:52:25Z
source:         APNIC

irt:            IRT-CRIS-ND-21-IN
address:        Centre For Railway Information Systems, Chanakyapuri, New Delhi-110021, INDIA
e-mail:         prakash@cris.org.in
abuse-mailbox:  prakash@cris.org.in
admin-c:        RC796-AP
tech-c:         RC796-AP
auth:           # Filtered
mnt-by:         MAINT-CRIS-ND-21-IN
mnt-by:         MAINT-IN-IRINN
last-modified:  2026-06-18T04:46:14Z
source:         APNIC

role:           Registrar Cris
address:        Centre For Railway Information Systems, Chanakyapuri, New Delhi-110021, INDIA
country:        IN
phone:          +91-11-26877894
fax-no:         +91-11-26877893
e-mail:         Registrar@cris.org.in
admin-c:        RC796-AP
tech-c:         RC796-AP
nic-hdl:        RC796-AP
mnt-by:         MAINT-CRIS-ND-21-IN
mnt-by:         MAINT-IN-IRINN
last-modified:  2025-09-27T09:42:54Z
source:         APNIC

% Information related to '103.252.142.0/24AS45596'

route:          103.252.142.0/24
descr:          Centre For Railway Information Systems
origin:         AS45596
mnt-by:         MAINT-CRIS-ND-21-IN
mnt-by:         MAINT-IN-IRINN
mnt-routes:     MAINT-IN-IRINN
last-modified:  2025-12-14T22:15:53Z
source:         APNIC

% This query was served by the APNIC Whois Service version 1.88.48 (WHOIS-SG1)


student@programminglab-55:~$ nmap 

Command 'nmap' not found, but can be installed with:

snap install nmap  # version 7.95, or
apt  install nmap  # version 7.80+dfsg1-2ubuntu0.1

See 'snap info nmap' for additional versions.

student@programminglab-55:~$ sudo apt install nmap -y
[sudo] password for student: 
student is not in the sudoers file.  This incident will be reported.
student@programminglab-55:~$ man top
student@programminglab-55:~$ 
student@programminglab-55:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 6c:3c:8c:08:47:e9 brd ff:ff:ff:ff:ff:ff
    inet 10.10.1.90/16 brd 10.10.255.255 scope global dynamic noprefixroute enp1s0
       valid_lft 25867sec preferred_lft 25867sec
    inet6 fe80::d55f:5a6b:5edd:233f/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
student@programminglab-55:~$ ^C
student@programminglab-55:~$ nmap 10.10.2.1/16
Starting Nmap 7.80 ( https://nmap.org ) at 2026-07-08 14:50 IST

student@programminglab-55:~$ sudo nmap -A 10.10.1.90/16
[sudo] password for student: 
student is not in the sudoers file.  This incident will be reported.
student@programminglab-55:~$ 
mtech@programminglab-55:~$ man nmap
mtech@programminglab-55:~$ sudo apt install tcpdump
[sudo] password for mtech: 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
tcpdump is already the newest version (4.9.3-4ubuntu0.3).
tcpdump set to manually installed.
The following packages were automatically installed and are no longer required:
  apt-clone archdetect-deb dmraid gir1.2-goa-1.0 gir1.2-timezonemap-1.0 gir1.2-xkl-1.0 kpartx kpartx-boot libdebian-installer4 libdmraid1.0.0.rc16 libfwupdplugin1
  libtimezonemap-data libtimezonemap1 libxmlb1 linux-headers-oem-20.04c linux-image-oem-20.04c python3-icu python3-pam rdate
Use 'sudo apt autoremove' to remove them.
0 upgraded, 0 newly installed, 0 to remove and 55 not upgraded.
mtech@programminglab-55:~$ sudo tcpdump -A tcp
[sudo] password for mtech: 
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on enp1s0, link-type EN10MB (Ethernet), capture size 262144 bytes
15:35:17.010085 IP 20.207.73.82.https > programminglab-55.49454: Flags [P.], seq 705106905:705106944, ack 1952496299, win 1540, options [nop,nop,TS val 1799966 ecr 3471883152], length 39
E..[.)@.@.....IR

.Z....*...t`.............
..w........."`_R...w.U...UN.&Y8.Q.].Z........E.
15:35:17.010317 IP programminglab-55.49454 > 20.207.73.82.https: Flags [P.], seq 1:40, ack 39, win 501, options [nop,nop,TS val 3471913152 ecr 1799966], length 39
E..[.>@.@.!.


