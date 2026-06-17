
## IP
```
192.168.166.87
```

SELF -IP

```
192.168.45.183
```
### Nmap -All
```
┌──(root㉿kali)-[/home/kali]
└─# nmap -p- --min-rate 10000 -sCV 192.168.166.87
Starting Nmap 7.95 ( https://nmap.org ) at 2025-03-30 11:10 BST
Nmap scan report for 192.168.166.87
Host is up (0.034s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 5.9p1 Debian 5ubuntu1.10 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   1024 06:cb:9e:a3:af:f0:10:48:c4:17:93:4a:2c:45:d9:48 (DSA)
|   2048 b7:c5:42:7b:ba:ae:9b:9b:71:90:e7:47:b4:a4:de:5a (RSA)
|_  256 fa:81:cd:00:2d:52:66:0b:70:fc:b8:40:fa:db:18:30 (ECDSA)
80/tcp open  http    Apache httpd 2.2.22 ((Ubuntu))
|_http-server-header: Apache/2.2.22 (Ubuntu)
|_http-title: Site doesn't have a title (text/html).
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 14.30 seconds
```

## Port - 80

```
<html><body><h1>It works!</h1>
<p>This is the default web page for this server.</p>
<p>The web server software is running but no content has been added, yet.</p>
</body></html>
```

### Gobuster

```
┌──(root㉿kali)-[/home/kali/Desktop]
└─# sudo gobuster dir -w directory-list-2.3-medium.txt -u 192.168.166.87 -t 50 -f
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://192.168.166.87
[+] Method:                  GET
[+] Threads:                 50
[+] Wordlist:                directory-list-2.3-medium.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Add Slash:               true
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/cgi-bin/             (Status: 403) [Size: 290]
/icons/               (Status: 403) [Size: 288]
/doc/                 (Status: 403) [Size: 286]
/server-status/       (Status: 403) [Size: 296]
Progress: 220560 / 220561 (100.00%)
===============================================================
Finished
===============================================================

```


### LinPEAS

```
═══════════════════════════════╣ Basic information ╠═══════════════════════════════                           
                               ╚═══════════════════╝                                                          
OS: Linux version 3.2.0-23-generic (buildd@crested) (gcc version 4.6.3 (Ubuntu/Linaro 4.6.3-1ubuntu4) ) #36-Ubuntu SMP Tue Apr 10 20:39:51 UTC 2012
User & Groups: uid=33(www-data) gid=33(www-data) groups=33(www-data)
Hostname: ubuntu

[+] /bin/ping is available for network discovery (LinPEAS can discover hosts, learn more with -h)
[+] /bin/bash is available for network discovery, port scanning and port forwarding (LinPEAS can discover hosts, scan ports, and forward ports. Learn more with -h)                                                         
[+] /bin/nc is available for network discovery & port scanning (LinPEAS can discover hosts and scan ports, learn more with -h)                                                                                              
                                                                                                              

Caching directories . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . DONE
                                                                                                              
                              ╔════════════════════╗
══════════════════════════════╣ System Information ╠══════════════════════════════                            
                              ╚════════════════════╝                                                          
╔══════════╣ Operative system
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#kernel-exploits                            
Linux version 3.2.0-23-generic (buildd@crested) (gcc version 4.6.3 (Ubuntu/Linaro 4.6.3-1ubuntu4) ) #36-Ubuntu SMP Tue Apr 10 20:39:51 UTC 2012
Distributor ID: Ubuntu
Description:    Ubuntu 12.04 LTS
Release:        12.04
Codename:       precise

╔══════════╣ Sudo version
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#sudo-version                               
Sudo version 1.8.3p1                                                                                          


╔══════════╣ PATH
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#writable-path-abuses                       
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin                                                  

╔══════════╣ Date & uptime
Sun Mar 30 03:40:57 PDT 2025                                                                                  
 03:40:57 up 35 min,  0 users,  load average: 0.00, 0.45, 0.75

╔══════════╣ Unmounted file-system?
╚ Check if you can mount umounted devices                                                                     
proc            /proc           proc    nodev,noexec,nosuid 0       0                                         
UUID=ec3561c9-1d89-41f7-bcce-8dd3862b64a6 /               ext4    errors=remount-ro 0       1
UUID=5ae79b69-dfc0-43bf-89e4-b2c2b0238a61 none            swap    sw              0       0
/dev/fd0        /media/floppy0  auto    rw,user,noauto,exec,utf8 0       0

╔══════════╣ Any sd*/disk* disk in /dev? (limit 20)
disk                                                                                                          
sda
sda1
sda2
sda5

╔══════════╣ Environment
╚ Any private information inside environment variables?                                                       
SHLVL=1                                                                                                       
OLDPWD=/home/sumo
HTTP_HOST=192.168.166.87
_=./linpeas.sh
HTTP_ACCEPT_ENCODING=identity
PWD=/tmp

╔══════════╣ Searching Signature verification failed in dmesg
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#dmesg-signature-verification-failed        
dmesg Not Found                                                                                               
                                                                                                              
╔══════════╣ Executing Linux Exploit Suggester
╚ https://github.com/mzet-/linux-exploit-suggester                                                            
cat: write error: Broken pipe                                                                                 
cat: write error: Broken pipe
cat: write error: Broken pipe
cat: write error: Broken pipe
cat: write error: Broken pipe
cat: write error: Broken pipe
[+] [CVE-2016-5195] dirtycow

   Details: https://github.com/dirtycow/dirtycow.github.io/wiki/VulnerabilityDetails
   Exposure: highly probable
   Tags: debian=7|8,RHEL=5{kernel:2.6.(18|24|33)-*},RHEL=6{kernel:2.6.32-*|3.(0|2|6|8|10).*|2.6.33.9-rt31},RHEL=7{kernel:3.10.0-*|4.2.0-0.21.el7},[ ubuntu=16.04|14.04|12.04 ]
   Download URL: https://www.exploit-db.com/download/40611
   Comments: For RHEL/CentOS see exact vulnerable versions here: https://access.redhat.com/sites/default/files/rh-cve-2016-5195_5.sh

[+] [CVE-2016-5195] dirtycow 2

   Details: https://github.com/dirtycow/dirtycow.github.io/wiki/VulnerabilityDetails
   Exposure: highly probable
   Tags: debian=7|8,RHEL=5|6|7,[ ubuntu=14.04|12.04 ],ubuntu=10.04{kernel:2.6.32-21-generic},ubuntu=16.04{kernel:4.4.0-21-generic}
   Download URL: https://www.exploit-db.com/download/40839
   ext-url: https://www.exploit-db.com/download/40847
   Comments: For RHEL/CentOS see exact vulnerable versions here: https://access.redhat.com/sites/default/files/rh-cve-2016-5195_5.sh

[+] [CVE-2013-2094] perf_swevent

   Details: http://timetobleed.com/a-closer-look-at-a-recent-privilege-escalation-bug-in-linux-cve-2013-2094/
   Exposure: highly probable
   Tags: RHEL=6,[ ubuntu=12.04{kernel:3.2.0-(23|29)-generic} ],fedora=16{kernel:3.1.0-7.fc16.x86_64},fedora=17{kernel:3.3.4-5.fc17.x86_64},debian=7{kernel:3.2.0-4-amd64}
   Download URL: https://www.exploit-db.com/download/26131
   Comments: No SMEP/SMAP bypass

[+] [CVE-2013-2094] perf_swevent 2

   Details: http://timetobleed.com/a-closer-look-at-a-recent-privilege-escalation-bug-in-linux-cve-2013-2094/
   Exposure: highly probable
   Tags: [ ubuntu=12.04{kernel:3.(2|5).0-(23|29)-generic} ]
   Download URL: https://cyseclabs.com/exploits/vnik_v1.c
   Comments: No SMEP/SMAP bypass

[+] [CVE-2015-3202] fuse (fusermount)

   Details: http://seclists.org/oss-sec/2015/q2/520
   Exposure: probable
   Tags: debian=7.0|8.0,[ ubuntu=* ]
   Download URL: https://www.exploit-db.com/download/37089
   Comments: Needs cron or system admin interaction

[+] [CVE-2014-4699] ptrace/sysret

   Details: http://www.openwall.com/lists/oss-security/2014/07/08/16
   Exposure: probable
   Tags: [ ubuntu=12.04 ]
   Download URL: https://www.exploit-db.com/download/34134

[+] [CVE-2014-4014] inode_capable

   Details: http://www.openwall.com/lists/oss-security/2014/06/10/4
   Exposure: probable
   Tags: [ ubuntu=12.04 ]
   Download URL: https://www.exploit-db.com/download/33824

[+] [CVE-2022-32250] nft_object UAF (NFT_MSG_NEWSET)

   Details: https://research.nccgroup.com/2022/09/01/settlers-of-netlink-exploiting-a-limited-uaf-in-nf_tables-cve-2022-32250/
https://blog.theori.io/research/CVE-2022-32250-linux-kernel-lpe-2022/
   Exposure: less probable
   Tags: ubuntu=(22.04){kernel:5.15.0-27-generic}
   Download URL: https://raw.githubusercontent.com/theori-io/CVE-2022-32250-exploit/main/exp.c
   Comments: kernel.unprivileged_userns_clone=1 required (to obtain CAP_NET_ADMIN)

[+] [CVE-2021-3156] sudo Baron Samedit

   Details: https://www.qualys.com/2021/01/26/cve-2021-3156/baron-samedit-heap-based-overflow-sudo.txt
   Exposure: less probable
   Tags: mint=19,ubuntu=18|20, debian=10
   Download URL: https://codeload.github.com/blasty/CVE-2021-3156/zip/main

[+] [CVE-2021-3156] sudo Baron Samedit 2

   Details: https://www.qualys.com/2021/01/26/cve-2021-3156/baron-samedit-heap-based-overflow-sudo.txt
   Exposure: less probable
   Tags: centos=6|7|8,ubuntu=14|16|17|18|19|20, debian=9|10
   Download URL: https://codeload.github.com/worawit/CVE-2021-3156/zip/main

[+] [CVE-2021-22555] Netfilter heap out-of-bounds write

   Details: https://google.github.io/security-research/pocs/linux/cve-2021-22555/writeup.html
   Exposure: less probable
   Tags: ubuntu=20.04{kernel:5.8.0-*}
   Download URL: https://raw.githubusercontent.com/google/security-research/master/pocs/linux/cve-2021-22555/exploit.c
   ext-url: https://raw.githubusercontent.com/bcoles/kernel-exploits/master/CVE-2021-22555/exploit.c
   Comments: ip_tables kernel module must be loaded

[+] [CVE-2019-18634] sudo pwfeedback

   Details: https://dylankatz.com/Analysis-of-CVE-2019-18634/
   Exposure: less probable
   Tags: mint=19
   Download URL: https://github.com/saleemrashid/sudo-cve-2019-18634/raw/master/exploit.c
   Comments: sudo configuration requires pwfeedback to be enabled.

[+] [CVE-2019-15666] XFRM_UAF

   Details: https://duasynt.com/blog/ubuntu-centos-redhat-privesc
   Exposure: less probable
   Download URL: 
   Comments: CONFIG_USER_NS needs to be enabled; CONFIG_XFRM needs to be enabled

[+] [CVE-2018-1000001] RationalLove

   Details: https://www.halfdog.net/Security/2017/LibcRealpathBufferUnderflow/
   Exposure: less probable
   Tags: debian=9{libc6:2.24-11+deb9u1},ubuntu=16.04.3{libc6:2.23-0ubuntu9}
   Download URL: https://www.halfdog.net/Security/2017/LibcRealpathBufferUnderflow/RationalLove.c
   Comments: kernel.unprivileged_userns_clone=1 required

[+] [CVE-2017-7308] af_packet

   Details: https://googleprojectzero.blogspot.com/2017/05/exploiting-linux-kernel-via-packet.html
   Exposure: less probable
   Tags: ubuntu=16.04{kernel:4.8.0-(34|36|39|41|42|44|45)-generic}
   Download URL: https://raw.githubusercontent.com/xairy/kernel-exploits/master/CVE-2017-7308/poc.c
   ext-url: https://raw.githubusercontent.com/bcoles/kernel-exploits/master/CVE-2017-7308/poc.c
   Comments: CAP_NET_RAW cap or CONFIG_USER_NS=y needed. Modified version at 'ext-url' adds support for additional kernels

[+] [CVE-2017-6074] dccp

   Details: http://www.openwall.com/lists/oss-security/2017/02/22/3
   Exposure: less probable
   Tags: ubuntu=(14.04|16.04){kernel:4.4.0-62-generic}
   Download URL: https://www.exploit-db.com/download/41458
   Comments: Requires Kernel be built with CONFIG_IP_DCCP enabled. Includes partial SMEP/SMAP bypass

[+] [CVE-2017-1000366,CVE-2017-1000379] linux_ldso_hwcap_64

   Details: https://www.qualys.com/2017/06/19/stack-clash/stack-clash.txt
   Exposure: less probable
   Tags: debian=7.7|8.5|9.0,ubuntu=14.04.2|16.04.2|17.04,fedora=22|25,centos=7.3.1611
   Download URL: https://www.qualys.com/2017/06/19/stack-clash/linux_ldso_hwcap_64.c
   Comments: Uses "Stack Clash" technique, works against most SUID-root binaries

[+] [CVE-2017-1000253] PIE_stack_corruption

   Details: https://www.qualys.com/2017/09/26/linux-pie-cve-2017-1000253/cve-2017-1000253.txt
   Exposure: less probable
   Tags: RHEL=6,RHEL=7{kernel:3.10.0-514.21.2|3.10.0-514.26.1}
   Download URL: https://www.qualys.com/2017/09/26/linux-pie-cve-2017-1000253/cve-2017-1000253.c

[+] [CVE-2016-2384] usb-midi

   Details: https://xairy.github.io/blog/2016/cve-2016-2384
   Exposure: less probable
   Tags: ubuntu=14.04,fedora=22
   Download URL: https://raw.githubusercontent.com/xairy/kernel-exploits/master/CVE-2016-2384/poc.c
   Comments: Requires ability to plug in a malicious USB device and to execute a malicious binary as a non-privileged user

[+] [CVE-2015-9322] BadIRET

   Details: http://labs.bromium.com/2015/02/02/exploiting-badiret-vulnerability-cve-2014-9322-linux-kernel-privilege-escalation/
   Exposure: less probable
   Tags: RHEL<=7,fedora=20
   Download URL: http://site.pi3.com.pl/exp/p_cve-2014-9322.tar.gz

[+] [CVE-2015-8660] overlayfs (ovl_setattr)

   Details: http://www.halfdog.net/Security/2015/UserNamespaceOverlayfsSetuidWriteExec/
   Exposure: less probable
   Tags: ubuntu=(14.04|15.10){kernel:4.2.0-(18|19|20|21|22)-generic}
   Download URL: https://www.exploit-db.com/download/39166

[+] [CVE-2015-8660] overlayfs (ovl_setattr)

   Details: http://www.halfdog.net/Security/2015/UserNamespaceOverlayfsSetuidWriteExec/
   Exposure: less probable
   Download URL: https://www.exploit-db.com/download/39230

[+] [CVE-2014-5207] fuse_suid

   Details: https://www.exploit-db.com/exploits/34923/
   Exposure: less probable
   Download URL: https://www.exploit-db.com/download/34923

[+] [CVE-2014-0196] rawmodePTY

   Details: http://blog.includesecurity.com/2014/06/exploit-walkthrough-cve-2014-0196-pty-kernel-race-condition.html
   Exposure: less probable
   Download URL: https://www.exploit-db.com/download/33516

[+] [CVE-2013-2094] semtex

   Details: http://timetobleed.com/a-closer-look-at-a-recent-privilege-escalation-bug-in-linux-cve-2013-2094/
   Exposure: less probable
   Tags: RHEL=6
   Download URL: https://www.exploit-db.com/download/25444

[+] [CVE-2013-1959] userns_root_sploit

   Details: http://www.openwall.com/lists/oss-security/2013/04/29/1
   Exposure: less probable
   Download URL: https://www.exploit-db.com/download/25450

[+] [CVE-2013-0268] msr

   Details: https://www.exploit-db.com/exploits/27297/
   Exposure: less probable
   Download URL: https://www.exploit-db.com/download/27297

[+] [CVE-2012-0809] death_star (sudo)

   Details: http://seclists.org/fulldisclosure/2012/Jan/att-590/advisory_sudo.txt
   Exposure: less probable
   Tags: fedora=16
   Download URL: https://www.exploit-db.com/download/18436


╔══════════╣ Protections
═╣ AppArmor enabled? .............. You do not have enough privilege to read the profile set.                 
apparmor module is loaded.
═╣ AppArmor profile? .............. unconfined
═╣ is linuxONE? ................... s390x Not Found
═╣ grsecurity present? ............ grsecurity Not Found                                                      
═╣ PaX bins present? .............. PaX Not Found                                                             
═╣ Execshield enabled? ............ Execshield Not Found                                                      
═╣ SELinux enabled? ............... sestatus Not Found                                                        
═╣ Seccomp enabled? ............... disabled                                                                  
═╣ User namespace? ................ disabled
═╣ Cgroup2 enabled? ............... disabled
═╣ Is ASLR enabled? ............... Yes
═╣ Printer? ....................... No
═╣ Is this a virtual machine? ..... Yes                                                                       

                                   ╔═══════════╗
═══════════════════════════════════╣ Container ╠═══════════════════════════════════                           
                                   ╚═══════════╝                                                              
╔══════════╣ Container related tools present (if any):
╔══════════╣ Container details                                                                                
═╣ Is this a container? ........... No                                                                        
═╣ Any running containers? ........ No                                                                        
                                                                                                              

                                     ╔═══════╗
═════════════════════════════════════╣ Cloud ╠═════════════════════════════════════                           
                                     ╚═══════╝                                                                
./linpeas.sh: 2214: ./linpeas.sh: check_aliyun_ecs: not found
grep: /etc/cloud/cloud.cfg: No such file or directory
═╣ GCP Virtual Machine? ................. No
═╣ GCP Cloud Funtion? ................... No
═╣ AWS ECS? ............................. No
═╣ AWS EC2? ............................. No
═╣ AWS EC2 Beanstalk? ................... No
═╣ AWS Lambda? .......................... No
═╣ AWS Codebuild? ....................... No
═╣ DO Droplet? .......................... No
═╣ IBM Cloud VM? ........................ No
═╣ Azure VM? ............................ No
═╣ Azure APP? ........................... No
═╣ Aliyun ECS? .......................... 
═╣ Tencent CVM? ......................... No                                                                  



                ╔════════════════════════════════════════════════╗
════════════════╣ Processes, Crons, Timers, Services and Sockets ╠════════════════                            
                ╚════════════════════════════════════════════════╝                                            
╔══════════╣ Running processes (cleaned)
╚ Check weird & unexpected proceses run by root: https://book.hacktricks.xyz/linux-hardening/privilege-escalation#processes                                                                                                 
root         1  0.0  0.1  24204  2168 ?        Ss   03:05   0:00 /sbin/init                                   
root       343  0.0  0.0  17372   636 ?        S    03:05   0:00 upstart-udev-bridge --daemon[0m
root       347  0.0  0.0  21676  1472 ?        Ss   03:05   0:00 /sbin/udevd --daemon[0m
root       559  0.0  0.0  21736  1128 ?        S    03:05   0:00  _ /sbin/udevd --daemon[0m
root       560  0.0  0.0  21736  1096 ?        S    03:05   0:00  _ /sbin/udevd --daemon[0m
102        577  0.0  0.0  23820   700 ?        Ss   03:05   0:00 dbus-daemon[0m --system --fork --activation=upstart
syslog     579  0.0  0.0 249476  1464 ?        Sl   03:05   0:00 rsyslogd -c5
root       636  0.0  0.0  15196   388 ?        S    03:05   0:00 upstart-socket-bridge --daemon[0m
root       728  0.0  0.0  15788   968 tty4     Ss+  03:07   0:00 /sbin/getty -8 38400 tty4
root       732  0.0  0.0  15788   964 tty5     Ss+  03:07   0:00 /sbin/getty -8 38400 tty5
root       736  0.0  0.0  15788   972 tty2     Ss+  03:07   0:00 /sbin/getty -8 38400 tty2
root       737  0.0  0.0  15788   968 tty3     Ss+  03:07   0:00 /sbin/getty -8 38400 tty3
root       739  0.0  0.0  15788   968 tty6     Ss+  03:07   0:00 /sbin/getty -8 38400 tty6
root       741  0.0  0.0  19116   872 ?        Ss   03:07   0:00 cron
daemon[0m     742  0.0  0.0  16912   376 ?        Ss   03:07   0:00 atd
root       824  0.0  0.2 164464  4656 ?        Sl   03:07   0:00 /usr/bin/vmtoolsd
root       949  0.0  0.1  72092  3072 ?        Ss   03:07   0:00 /usr/sbin/apache2 -k start
www-data   952  0.0  0.1  71824  2124 ?        S    03:07   0:00  _ /usr/sbin/apache2 -k start
www-data  1383  1.9  0.2 822088  5860 ?        Sl   03:17   0:27  _ /usr/sbin/apache2 -k start
www-data  1648  0.0  0.0   9412  1156 ?        S    03:36   0:00  |   _ /bin/bash /usr/lib/cgi-bin/test
www-data  1649  0.0  0.0   4408   660 ?        S    03:36   0:00  |       _ /bin/sh -i
www-data  1663  0.0  0.2  39788  5604 ?        S    03:38   0:00  |           _ python -c import pty; pty.spawn("/bin/bash")
www-data  1664  0.0  0.0  18040  1948 pts/0    Ss   03:38   0:00  |               _ /bin/bash
www-data  1677  0.4  0.0   5064  1360 pts/0    S+   03:40   0:00  |                   _ /bin/sh ./linpeas.sh
www-data  6281  0.0  0.0   5064   760 pts/0    S+   03:40   0:00  |                       _ /bin/sh ./linpeas.sh
www-data  6285  0.0  0.0  15420  1156 pts/0    R+   03:40   0:00  |                       |   _ ps fauxwww
www-data  6284  0.0  0.0   5064   760 pts/0    S+   03:40   0:00  |                       _ /bin/sh ./linpeas.sh
www-data  1412  1.9  0.2 822064  5820 ?        Sl   03:17   0:27  _ /usr/sbin/apache2 -k start
www-data  1525  2.3  0.2 822112  5940 ?        Sl   03:26   0:20  _ /usr/sbin/apache2 -k start
root      1035  0.0  0.0  15788   972 tty1     Ss+  03:07   0:00 /sbin/getty -8 38400 tty1
root      1188  0.0  0.2  60088  5864 ?        S    03:07   0:00 /usr/lib/vmware-vgauth/VGAuthService -s
root      1336  0.0  0.1  49964  2844 ?        Ss   03:08   0:00 /usr/sbin/sshd -D


╔══════════╣ Processes with credentials in memory (root req)
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#credentials-from-process-memory            
gdm-password Not Found                                                                                        
gnome-keyring-daemon Not Found                                                                                
lightdm Not Found                                                                                             
vsftpd Not Found                                                                                              
apache2 process found (dump creds from memory as root)                                                        
sshd Not Found
                                                                                                              
╔══════════╣ Processes whose PPID belongs to a different user (not root)
╚ You will know if a user can somehow spawn processes as a different user                                     
Proc 577 with ppid 1 is run by user messagebus but the ppid user is root                                      
Proc 579 with ppid 1 is run by user syslog but the ppid user is root
Proc 742 with ppid 1 is run by user daemon but the ppid user is root
Proc 952 with ppid 949 is run by user www-data but the ppid user is root
Proc 1383 with ppid 949 is run by user www-data but the ppid user is root
Proc 1412 with ppid 949 is run by user www-data but the ppid user is root
Proc 1525 with ppid 949 is run by user www-data but the ppid user is root

╔══════════╣ Files opened by processes belonging to other users
╚ This is usually empty because of the lack of privileges to read other user processes information            
COMMAND    PID       USER   FD      TYPE DEVICE SIZE/OFF    NODE NAME                                         

╔══════════╣ Systemd PATH
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#systemd-path-relative-paths                
                                                                                                              
╔══════════╣ Cron jobs
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#scheduled-cron-jobs                        
/usr/bin/crontab                                                                                              
incrontab Not Found
-rw-r--r-- 1 root root     722 Apr  2  2012 /etc/crontab                                                      

/etc/cron.d:
total 12
drwxr-xr-x  2 root root 4096 May 11  2020 .
drwxr-xr-x 84 root root 4096 Aug  2  2024 ..
-rw-r--r--  1 root root  102 Apr  2  2012 .placeholder

/etc/cron.daily:
total 68
drwxr-xr-x  2 root root  4096 May 11  2020 .
drwxr-xr-x 84 root root  4096 Aug  2  2024 ..
-rw-r--r--  1 root root   102 Apr  2  2012 .placeholder
-rwxr-xr-x  1 root root   633 Jul 15  2016 apache2
-rwxr-xr-x  1 root root 15399 Apr 20  2012 apt
-rwxr-xr-x  1 root root   314 Mar 30  2012 aptitude
-rwxr-xr-x  1 root root   502 Mar 31  2012 bsdmainutils
-rwxr-xr-x  1 root root   256 Apr 12  2012 dpkg
-rwxr-xr-x  1 root root   372 Oct  4  2011 logrotate
-rwxr-xr-x  1 root root  1365 Mar 31  2012 man-db
-rwxr-xr-x  1 root root   606 Aug 17  2011 mlocate
-rwxr-xr-x  1 root root   249 Apr  8  2012 passwd
-rwxr-xr-x  1 root root  2417 Jul  1  2011 popularity-contest
-rwxr-xr-x  1 root root  2947 Apr  2  2012 standard

/etc/cron.hourly:
total 12
drwxr-xr-x  2 root root 4096 May 11  2020 .
drwxr-xr-x 84 root root 4096 Aug  2  2024 ..
-rw-r--r--  1 root root  102 Apr  2  2012 .placeholder

/etc/cron.monthly:
total 12
drwxr-xr-x  2 root root 4096 May 11  2020 .
drwxr-xr-x 84 root root 4096 Aug  2  2024 ..
-rw-r--r--  1 root root  102 Apr  2  2012 .placeholder

/etc/cron.weekly:
total 20
drwxr-xr-x  2 root root 4096 May 11  2020 .
drwxr-xr-x 84 root root 4096 Aug  2  2024 ..
-rw-r--r--  1 root root  102 Apr  2  2012 .placeholder
-rwxr-xr-x  1 root root  730 Dec 30  2011 apt-xapian-index
-rwxr-xr-x  1 root root  907 Mar 31  2012 man-db

SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

17 *    * * *   root    cd / && run-parts --report /etc/cron.hourly
25 6    * * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.daily )
47 6    * * 7   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.weekly )
52 6    1 * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.monthly )

╔══════════╣ System timers
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#timers                                     
                                                                                                              
╔══════════╣ Analyzing .timer files
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#timers                                     
                                                                                                              
╔══════════╣ Analyzing .service files
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#services                                   
You can't write on systemd PATH                                                                               

╔══════════╣ Analyzing .socket files
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#sockets                                    
/lib/systemd/system/dbus.socket is calling this writable listener: /var/run/dbus/system_bus_socket            
/lib/systemd/system/dbus.target.wants/dbus.socket is calling this writable listener: /var/run/dbus/system_bus_socket                                                                                                        
/lib/systemd/system/sockets.target.wants/dbus.socket is calling this writable listener: /var/run/dbus/system_bus_socket                                                                                                     

╔══════════╣ Unix Sockets Listening
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#sockets                                    
sed: -e expression #1, char 0: no previous regular expression                                                 
/com/ubuntu/upstart
/dev/log
  └─(Read Write)
/run/apache2/cgisock.949
  └─(Read Write)
/run/dbus/system_bus_socket
  └─(Read Write)
/run/udev/control
  └─(Read )
/run/vmware/guestServicePipe
  └─(Read Write)
/var/run/apache2/cgisock.949
  └─(Read Write)
/var/run/dbus/system_bus_socket
  └─(Read Write)
/var/run/vmware/guestServicePipe
  └─(Read Write)

╔══════════╣ D-Bus Service Objects list
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#d-bus                                      
busctl Not Found                                                                                              
╔══════════╣ D-Bus config files                                                                               
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#d-bus                                      
                                                                                                              


                              ╔═════════════════════╗
══════════════════════════════╣ Network Information ╠══════════════════════════════                           
                              ╚═════════════════════╝                                                         
╔══════════╣ Interfaces
# symbolic names for networks, see networks(5) for more information                                           
link-local 169.254.0.0
eth0      Link encap:Ethernet  HWaddr 00:50:56:9e:b2:b4  
          inet addr:192.168.166.87  Bcast:192.168.166.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:1544760 errors:0 dropped:201 overruns:0 frame:0
          TX packets:1088899 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:207251501 (207.2 MB)  TX bytes:488828368 (488.8 MB)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          UP LOOPBACK RUNNING  MTU:16436  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)


╔══════════╣ Hostname, hosts and DNS
ubuntu                                                                                                        
127.0.0.1       localhost
127.0.1.1       ubuntu

::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
nameserver 192.168.166.254

╔══════════╣ Active Ports
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#open-ports                                 
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      -                             
tcp6       0      0 :::80                   :::*                    LISTEN      -               
tcp6       0      0 :::22                   :::*                    LISTEN      -               

╔══════════╣ Can I sniff with tcpdump?
No                                                                                                            
                                                                                                              


                               ╔═══════════════════╗
═══════════════════════════════╣ Users Information ╠═══════════════════════════════                           
                               ╚═══════════════════╝                                                          
╔══════════╣ My user
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#users                                      
uid=33(www-data) gid=33(www-data) groups=33(www-data)                                                         

╔══════════╣ Do I have PGP keys?
/usr/bin/gpg                                                                                                  
netpgpkeys Not Found
netpgp Not Found                                                                                              
                                                                                                              
╔══════════╣ Checking 'sudo -l', /etc/sudoers, and /etc/sudoers.d
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#sudo-and-suid                              
                                                                                                              
./linpeas.sh: 3390: ./linpeas.sh: get_current_user_privot_pid: not found
╔══════════╣ Checking sudo tokens
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation#reusing-sudo-tokens                        
ptrace protection is enabled (1)                                                                              

╔══════════╣ Checking Pkexec policy
╚ https://book.hacktricks.xyz/linux-hardening/privilege-escalation/interesting-groups-linux-pe#pe-method-2    
                                                                                                              
╔══════════╣ Superusers
root:x:0:0:root:/root:/bin/bash                                                                               

╔══════════╣ Users with console
backup:x:34:34:backup:/var/backups:/bin/sh                                                                    
bin:x:2:2:bin:/bin:/bin/sh
daemon:x:1:1:daemon:/usr/sbin:/bin/sh
games:x:5:60:games:/usr/games:/bin/sh
gnats:x:41:41:Gnats Bug-Reporting System (admin):/var/lib/gnats:/bin/sh
irc:x:39:39:ircd:/var/run/ircd:/bin/sh
libuuid:x:100:101::/var/lib/libuuid:/bin/sh
list:x:38:38:Mailing List Manager:/var/list:/bin/sh
lp:x:7:7:lp:/var/spool/lpd:/bin/sh
mail:x:8:8:mail:/var/mail:/bin/sh
man:x:6:12:man:/var/cache/man:/bin/sh
news:x:9:9:news:/var/spool/news:/bin/sh
nobody:x:65534:65534:nobody:/nonexistent:/bin/sh
proxy:x:13:13:proxy:/bin:/bin/sh
root:x:0:0:root:/root:/bin/bash
sumo:x:1000:1000:sumo,,,:/home/sumo:/bin/bash
sys:x:3:3:sys:/dev:/bin/sh
uucp:x:10:10:uucp:/var/spool/uucp:/bin/sh
www-data:x:33:33:www-data:/var/www:/bin/sh

╔══════════╣ All users & groups
uid=0(root) gid=0(root) groups=0(root)                                                                        
uid=1(daemon[0m) gid=1(daemon[0m) groups=1(daemon[0m)
uid=10(uucp) gid=10(uucp) groups=10(uucp)
uid=100(libuuid) gid=101(libuuid) groups=101(libuuid)
uid=1000(sumo) gid=1000(sumo) groups=1000(sumo),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),108(lpadmin),109(sambashare)
uid=101(syslog) gid=103(syslog) groups=103(syslog)
uid=102(messagebus) gid=104(messagebus) groups=104(messagebus)
uid=103(sshd) gid=65534(nogroup) groups=65534(nogroup)
uid=13(proxy) gid=13(proxy) groups=13(proxy)
uid=2(bin) gid=2(bin) groups=2(bin)
uid=3(sys) gid=3(sys) groups=3(sys)
uid=33(www-data) gid=33(www-data) groups=33(www-data)
uid=34(backup) gid=34(backup) groups=34(backup)
uid=38(list) gid=38(list) groups=38(list)
uid=39(irc) gid=39(irc) groups=39(irc)
uid=4(sync) gid=65534(nogroup) groups=65534(nogroup)
uid=41(gnats) gid=41(gnats) groups=41(gnats)
uid=5(games) gid=60(games) groups=60(games)
uid=6(man) gid=12(man) groups=12(man)
uid=65534(nobody) gid=65534(nogroup) groups=65534(nogroup)
uid=7(lp) gid=7(lp) groups=7(lp)
uid=8(mail) gid=8(mail) groups=8(mail)
uid=9(news) gid=9(news) groups=9(news)

╔══════════╣ Login now
 03:41:01 up 35 min,  0 users,  load average: 0.08, 0.45, 0.75                                                
USER     TTY      FROM              LOGIN@   IDLE   JCPU   PCPU WHAT

╔══════════╣ Last logons
reboot   system boot  Fri Aug  2 00:48:03 2024 - Sun Mar 30 03:41:01 2025 (240+02:52)  0.0.0.0                

wtmp begins Thu Aug 20 06:07:40 2020

╔══════════╣ Last time logon each user
                                                                                                              
╔══════════╣ Do not forget to test 'su' as any other user with shell: without password and with their names as password (I don't do it in FAST mode...)                                                                     
                                                                                                              
╔══════════╣ Do not forget to execute 'sudo -l' without password or with valid password (if you know it)!!
                                                                                                              


                             ╔══════════════════════╗
═════════════════════════════╣ Software Information ╠═════════════════════════════                            
                             ╚══════════════════════╝                                                         
╔══════════╣ Useful software
/usr/bin/base64                                                                                               
/usr/bin/gcc
/usr/bin/make
/bin/nc
/bin/netcat
/usr/bin/perl
/bin/ping
/usr/bin/python
/usr/bin/python2
/usr/bin/python2.7
/usr/bin/sudo
/usr/bin/wget

╔══════════╣ Installed Compilers
ii  gcc                             4:4.6.3-1ubuntu5             GNU C compiler                               
ii  gcc-4.6                         4.6.3-1ubuntu5               GNU C compiler
/usr/bin/gcc

╔══════════╣ Analyzing Apache-Nginx Files (limit 70)
Apache version: Server version: Apache/2.2.22 (Ubuntu)                                                        
Server built:   Jul 15 2016 15:32:45
httpd Not Found
                                                                                                              
Nginx version: nginx Not Found
                                                                                                              
══╣ PHP exec extensions
drwxr-xr-x 2 root root 4096 May 11  2020 /etc/apache2/sites-enabled                                           
drwxr-xr-x 2 root root 4096 May 11  2020 /etc/apache2/sites-enabled
lrwxrwxrwx 1 root root 26 May 11  2020 /etc/apache2/sites-enabled/000-default -> ../sites-available/default
<VirtualHost *:80>
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www
        <Directory />
                Options FollowSymLinks
                AllowOverride None
        </Directory>
        <Directory /var/www/>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride None
                Order allow,deny
                allow from all
        </Directory>
        ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
        <Directory "/usr/lib/cgi-bin">
                AllowOverride None
                Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
                Order allow,deny
                Allow from all
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        LogLevel warn
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    Alias /doc/ "/usr/share/doc/"
    <Directory "/usr/share/doc/">
        Options Indexes MultiViews FollowSymLinks
        AllowOverride None
        Order deny,allow
        Deny from all
        Allow from 127.0.0.0/255.0.0.0 ::1/128
    </Directory>
</VirtualHost>






╔══════════╣ Analyzing Rsync Files (limit 70)
-rw-r--r-- 1 root root 937 Nov  8  2011 /usr/share/doc/rsync/examples/rsyncd.conf                             
[ftp]
        comment = public archive
        path = /var/www/pub
        use chroot = yes
        lock file = /var/lock/rsyncd
        read only = yes
        list = yes
        uid = nobody
        gid = nogroup
        strict modes = yes
        ignore errors = no
        ignore nonreadable = yes
        transfer logging = no
        timeout = 600
        refuse options = checksum dry-run
        dont compress = *.gz *.tgz *.zip *.z *.rpm *.deb *.iso *.bz2 *.tbz


╔══════════╣ Analyzing PAM Auth Files (limit 70)
drwxr-xr-x 2 root root 4096 Jul  3  2020 /etc/pam.d                                                           
-rw-r--r-- 1 root root 1287 Mar 26  2013 /etc/pam.d/sshd
account    required     pam_nologin.so
session    optional     pam_motd.so # [1]
session    optional     pam_mail.so standard noenv # [1]
session    required     pam_limits.so
session    required     pam_env.so # [1]
session    required     pam_env.so user_readenv=1 envfile=/etc/default/locale


╔══════════╣ Analyzing Ldap Files (limit 70)
The password hash is from the {SSHA} to 'structural'                                                          
drwxr-xr-x 2 root root 4096 May 11  2020 /etc/ldap


╔══════════╣ Analyzing Keyring Files (limit 70)
drwxr-xr-x 2 root root 4096 May 11  2020 /usr/share/keyrings                                                  
drwxr-xr-x 2 root root 4096 May 11  2020 /var/lib/apt/keyrings




╔══════════╣ Analyzing Postfix Files (limit 70)
-rw-r--r-- 1 root root 5117 Mar 30  2012 /etc/bash_completion.d/postfix                                       


╔══════════╣ Analyzing Http conf Files (limit 70)
-rw-r--r-- 1 root root 0 May 11  2020 /etc/apache2/httpd.conf                                                 

╔══════════╣ Analyzing Other Interesting Files (limit 70)
-rw-r--r-- 1 root root 3486 Apr  3  2012 /etc/skel/.bashrc                                                    
-rw-r--r-- 1 sumo sumo 3486 May 11  2020 /home/sumo/.bashrc





-rw-r--r-- 1 root root 675 Apr  3  2012 /etc/skel/.profile
-rw-r--r-- 1 sumo sumo 675 May 11  2020 /home/sumo/.profile





╔══════════╣ Searching mysql credentials and exec
                                                                                                              
╔══════════╣ Analyzing PGP-GPG Files (limit 70)
/usr/bin/gpg                                                                                                  
gpg Not Found
netpgpkeys Not Found                                                                                          
netpgp Not Found                                                                                              
                                                                                                              
-rw------- 1 root root 1200 May 11  2020 /etc/apt/trustdb.gpg
-rw-r--r-- 1 root root 6713 May 11  2020 /etc/apt/trusted.gpg
-rw-r--r-- 1 root root 1724 Apr 20  2012 /usr/share/apt/ubuntu-archive.gpg
-rw-r--r-- 1 root root 6713 Nov 21  2011 /usr/share/keyrings/ubuntu-archive-keyring.gpg
-rw-r--r-- 1 root root 0 Nov 21  2011 /usr/share/keyrings/ubuntu-archive-removed-keys.gpg
-rw-r--r-- 1 root root 1227 Nov 21  2011 /usr/share/keyrings/ubuntu-master-keyring.gpg
-rw-r--r-- 1 root root 6713 May 11  2020 /var/lib/apt/keyrings/ubuntu-archive-keyring.gpg
-rw-r--r-- 1 root root 198 Apr 25  2012 /var/lib/apt/lists/us.archive.ubuntu.com_ubuntu_dists_precise_Release.gpg                                                                                                           
-----BEGIN PGP SIGNATURE-----
Version: GnuPG v1.4.10 (GNU/Linux)
iEYEABECAAYFAk+Yf4YACgkQQJdur0N9BbVHsgCfR7AVn0dpd488Ge5cYlOCv5GA
g8wAmwaLRc0PwlYfNr3MbsgQ5T+RBbbd
=J4xr
-----END PGP SIGNATURE-----


╔══════════╣ Searching uncommon passwd files (splunk)
passwd file: /etc/pam.d/passwd                                                                                
passwd file: /etc/passwd
passwd file: /usr/share/lintian/overrides/passwd

╔══════════╣ Searching ssl/ssh files
╔══════════╣ Analyzing SSH Files (limit 70)                                                                   
                                                                                                              




-rw-r--r-- 1 root root 601 May 11  2020 /etc/ssh/ssh_host_dsa_key.pub
-rw-r--r-- 1 root root 173 May 11  2020 /etc/ssh/ssh_host_ecdsa_key.pub
-rw-r--r-- 1 root root 393 May 11  2020 /etc/ssh/ssh_host_rsa_key.pub

Port 22
PermitRootLogin yes
PubkeyAuthentication yes
PermitEmptyPasswords no
ChallengeResponseAuthentication no
UsePAM yes


```