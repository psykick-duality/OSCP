
### All Ports
```q
└─# nmap -p- --min-rate 10000 -sCV 192.168.218.84
Starting Nmap 7.95 ( https://nmap.org ) at 2025-04-19 07:21 BST
Nmap scan report for 192.168.218.84
Host is up (0.026s latency).
Not shown: 65532 closed tcp ports (reset)
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 7.9p1 Debian 10+deb10u2 (protocol 2.0)
| ssh-hostkey:
|   2048 99:1a:ea:d7:d7:b3:48:80:9f:88:82:2a:14:eb:5f:0e (RSA)
|   256 f4:f6:9c:db:cf:d4:df:6a:91:0a:81:05:de:fa:8d:f8 (ECDSA)
|_  256 ed:b9:a9:d7:2d:00:f8:1b:d3:99:d6:02:e5:ad:17:9f (ED25519)
80/tcp   open  http    Apache httpd 2.4.38 ((Debian))
|_http-title: Tre
|_http-server-header: Apache/2.4.38 (Debian)
8082/tcp open  http    nginx 1.14.2
|_http-server-header: nginx/1.14.2
|_http-title: Tre
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 14.43 seconds
```


### Sus 🧐
```diff
-8082/tcp open  blackice-alerts  
```


## Bruteforce port-80
```d
┌──(root㉿kali)-[/home/kali/Desktop/scripts]
└─# wfuzz -c -w httparchive_directories_1m_2024_05_28.txt -u http://192.168.218.84/FUZZ --hc 404 --follow
 /usr/lib/python3/dist-packages/wfuzz/__init__.py:34: UserWarning:Pycurl is not compiled against Openssl. Wfuzz might not work correctly when fuzzing SSL sites. Check Wfuzz's documentation for more information.
********************************************************
* Wfuzz 3.1.0 - The Web Fuzzer                         *
********************************************************

Target: http://192.168.218.84/FUZZ
Total requests: 692777

=====================================================================
ID           Response   Lines    Word       Chars       Payload                                      
=====================================================================

000000001:   200        8 L      15 W       164 Ch      "/"                                          
000002244:   401        14 L     54 W       461 Ch      "/system"                                    
000002300:   401        14 L     54 W       461 Ch      "/system/resource/js"                        
000002381:   200        355 L    1097 W     12540 Ch    "/cms"                                       
000002949:   401        14 L     54 W       461 Ch      "/system/web"                                
000004181:   401        14 L     54 W       461 Ch      "/system/application/modules/lnwshop/_js"    

Total time: 0
Processed Requests: 4634
Filtered Requests: 4628
Requests/sec.: 0

 /usr/lib/python3/dist-packages/wfuzz/wfuzz.py:88: UserWarning:Unhandled exception: Invalid IPv6 URL

```

### /cms port-80
```D

```


### Blackice-alerts

