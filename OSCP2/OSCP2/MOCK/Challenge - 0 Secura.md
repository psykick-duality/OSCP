
## Start Time: 140mins

kali

**Use Machine Name, username, password, directory, hosts etc
## 🏠 **Local Info**
- [ ] **Local IP**:
  ```r
  192.168.45.184
  ```

---

## Challenge0 - VM 1 OS Credentials: **192.168.199.97**

```
No credentials were provided for this machine
```

## Challenge0 - VM 2 OS Credentials: **192.168.199.96**
```
No credentials were provided for this machine
```

## Challenge0 - VM 3 OS Credentials: **192.168.199.95**

```
Eric.Wallows / EricLikesRunning800
```

---

## 🔍 **Nmap Scans** VM 1
- [ ] **Full Scan**:
  ```bash
  └─# nmap -p- --min-rate 10000 -sCV 192.168.199.97
Starting Nmap 7.95 ( https://nmap.org ) at 2025-07-20 13:22 BST
Nmap scan report for 192.168.199.97
Host is up (0.028s latency).
Not shown: 65514 filtered tcp ports (no-response)
PORT      STATE SERVICE      VERSION
53/tcp    open  domain       Simple DNS Plus
88/tcp    open  kerberos-sec Microsoft Windows Kerberos (server time: 2025-07-20 12:23:02Z)
135/tcp   open  msrpc        Microsoft Windows RPC
139/tcp   open  netbios-ssn  Microsoft Windows netbios-ssn
389/tcp   open  ldap         Microsoft Windows Active Directory LDAP (Domain: secura.yzx, Site: Default-First-Site-Name)
445/tcp   open  microsoft-ds Windows Server 2016 Standard 14393 microsoft-ds (workgroup: SECURA)
464/tcp   open  kpasswd5?
593/tcp   open  ncacn_http   Microsoft Windows RPC over HTTP 1.0
636/tcp   open  tcpwrapped
3268/tcp  open  ldap         Microsoft Windows Active Directory LDAP (Domain: secura.yzx, Site: Default-First-Site-Name)
3269/tcp  open  tcpwrapped
5985/tcp  open  http         Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-server-header: Microsoft-HTTPAPI/2.0
|_http-title: Not Found
9389/tcp  open  mc-nmf       .NET Message Framing
49665/tcp open  msrpc        Microsoft Windows RPC
49666/tcp open  msrpc        Microsoft Windows RPC
49668/tcp open  msrpc        Microsoft Windows RPC
49677/tcp open  ncacn_http   Microsoft Windows RPC over HTTP 1.0
49678/tcp open  msrpc        Microsoft Windows RPC
49681/tcp open  msrpc        Microsoft Windows RPC
49708/tcp open  msrpc        Microsoft Windows RPC
49797/tcp open  msrpc        Microsoft Windows RPC
Service Info: Host: DC01; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode: 
|   3:1:1: 
|_    Message signing enabled and required
|_clock-skew: mean: 1s, deviation: 2s, median: 0s
| smb2-time: 
|   date: 2025-07-20T12:23:52
|_  start_date: 2025-02-20T21:05:47
| smb-security-mode: 
|   account_used: guest
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: required
| smb-os-discovery: 
|   OS: Windows Server 2016 Standard 14393 (Windows Server 2016 Standard 6.3)
|   Computer name: dc01
|   NetBIOS computer name: DC01\x00
|   Domain name: secura.yzx
|   Forest name: secura.yzx
|   FQDN: dc01.secura.yzx
|_  System time: 2025-07-20T12:23:54+00:00

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 108.59 seconds

  ```

---
##  🔍 **Nmap Scans** - VM 2
- [ ] **Full Scan**:
  ```bash
  └─# nmap -p- --min-rate 10000 -sCV 192.168.199.96
Starting Nmap 7.95 ( https://nmap.org ) at 2025-07-20 13:22 BST
Nmap scan report for 192.168.199.96
Host is up (0.031s latency).
Not shown: 65519 closed tcp ports (reset)
PORT      STATE SERVICE       VERSION
135/tcp   open  msrpc         Microsoft Windows RPC
139/tcp   open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds?
3306/tcp  open  mysql         MariaDB 10.3.24 or later (unauthorized)
5040/tcp  open  unknown
5985/tcp  open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
7680/tcp  open  pando-pub?
47001/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-server-header: Microsoft-HTTPAPI/2.0
|_http-title: Not Found
49664/tcp open  msrpc         Microsoft Windows RPC
49665/tcp open  msrpc         Microsoft Windows RPC
49666/tcp open  msrpc         Microsoft Windows RPC
49667/tcp open  msrpc         Microsoft Windows RPC
49668/tcp open  msrpc         Microsoft Windows RPC
49669/tcp open  msrpc         Microsoft Windows RPC
49670/tcp open  msrpc         Microsoft Windows RPC
49671/tcp open  msrpc         Microsoft Windows RPC
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode: 
|   3:1:1: 
|_    Message signing enabled but not required
| smb2-time: 
|   date: 2025-07-20T12:25:16
|_  start_date: N/A

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 181.82 seconds

  ```

---
## 🔍 **Nmap Scans** VM 3
- [ ] **Full Scan**:
  ```powershell
  └─# nmap -p- --min-rate 10000 -sCV 192.168.199.95
Starting Nmap 7.95 ( https://nmap.org ) at 2025-07-20 13:22 BST
Nmap scan report for 192.168.199.95
Host is up (0.025s latency).
Not shown: 65509 closed tcp ports (reset)
PORT      STATE SERVICE         VERSION
135/tcp   open  msrpc           Microsoft Windows RPC
139/tcp   open  netbios-ssn     Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds?
3389/tcp  open  ms-wbt-server   Microsoft Terminal Services
| ssl-cert: Subject: commonName=secure.secura.yzx
| Not valid before: 2025-07-19T12:20:24
|_Not valid after:  2026-01-18T12:20:24
|_ssl-date: 2025-07-20T12:26:22+00:00; 0s from scanner time.
| rdp-ntlm-info: 
|   Target_Name: SECURA
|   NetBIOS_Domain_Name: SECURA
|   NetBIOS_Computer_Name: SECURE
|   DNS_Domain_Name: secura.yzx
|   DNS_Computer_Name: secure.secura.yzx
|   DNS_Tree_Name: secura.yzx
|   Product_Version: 10.0.19041
|_  System_Time: 2025-07-20T12:25:01+00:00
5001/tcp  open  commplex-link?
| fingerprint-strings: 
|   SIPOptions: 
|     HTTP/1.1 200 OK
|     Content-Type: text/html; charset=ISO-8859-1
|     Content-Length: 132
|_    MAINSERVER_RESPONSE:<serverinfo method="setserverinfo" mainserver="5001" webserver="44444" pxyname="192.168.45.184" startpage=""/>
5040/tcp  open  unknown
5985/tcp  open  http            Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
7680/tcp  open  pando-pub?
8443/tcp  open  ssl/https-alt   AppManager
|_ssl-date: 2025-07-20T12:26:22+00:00; 0s from scanner time.
| ssl-cert: Subject: commonName=APPLICATIONSMANAGER/organizationName=WebNMS/stateOrProvinceName=Pleasanton/countryName=US
| Not valid before: 2019-02-27T11:03:03
|_Not valid after:  2050-02-27T11:03:03
|_http-server-header: AppManager
|_http-title: Site doesn't have a title (text/html).
| fingerprint-strings: 
|   FourOhFourRequest: 
|     HTTP/1.1 404 
|     Set-Cookie: JSESSIONID_APM_44444=661D158E0167658CDC20C2C779A68D7E; Path=/; Secure; HttpOnly
|     Content-Type: text/html;charset=UTF-8
|     Content-Length: 973
|     Date: Sun, 20 Jul 2025 12:22:38 GMT
|     Connection: close
|     Server: AppManager
|     <!DOCTYPE html>
|     <meta http-equiv="X-UA-Compatible" content="IE=edge">
|     <html>
|     <head>
|     <title>Applications Manager</title>
|     <link REL="SHORTCUT ICON" HREF="/favicon.ico">
|     <!-- Includes commonstyle CSS and dynamic style sheet bases on user selection -->
|     <link href="/images/commonstyle.css?rev=14440" rel="stylesheet" type="text/css">
|     <link href="/images/newUI/newCommonstyle.css?rev=14260" rel="stylesheet" type="text/css">
|     <link href="/images/Grey/style.css?rev=14030" rel="stylesheet" type="text/css">
|     <meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1">
|     </head>
|     <body bgcolor="#FFFFFF" leftmarg
|   GetRequest: 
|     HTTP/1.1 200 
|     Set-Cookie: JSESSIONID_APM_44444=666FB2FE0F1ADEE11965F9ABAC92CB1B; Path=/; Secure; HttpOnly
|     Accept-Ranges: bytes
|     ETag: W/"261-1591621693000"
|     Last-Modified: Mon, 08 Jun 2020 13:08:13 GMT
|     Content-Type: text/html
|     Content-Length: 261
|     Date: Sun, 20 Jul 2025 12:22:36 GMT
|     Connection: close
|     Server: AppManager
|     <!-- $Id$ -->
|     <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
|     <html>
|     <head>
|     <!-- This comment is for Instant Gratification to work applications.do -->
|     <script>
|     window.open("/webclient/common/jsp/home.jsp", "_top");
|     </script>
|     </head>
|     </html>
|   HTTPOptions: 
|     HTTP/1.1 403 
|     Set-Cookie: JSESSIONID_APM_44444=9D715E7953EDACC2987363C9010A7A0C; Path=/; Secure; HttpOnly
|     Cache-Control: private
|     Expires: Thu, 01 Jan 1970 00:00:00 GMT
|     Content-Type: text/html;charset=UTF-8
|     Content-Length: 1810
|     Date: Sun, 20 Jul 2025 12:22:37 GMT
|     Connection: close
|     Server: AppManager
|     <meta http-equiv="X-UA-Compatible" content="IE=edge">
|     <meta http-equiv="Content-Type" content="UTF-8">
|     <!--$Id$-->
|     <html>
|     <head>
|     <title>Applications Manager</title>
|     <link REL="SHORTCUT ICON" HREF="/favicon.ico">
|     </head>
|     <body style="background-color:#fff;">
|     <style type="text/css">
|     #container-error
|     border:1px solid #c1c1c1;
|     background: #fff; font:11px Arial, Helvetica, sans-serif; width:90%; margin:80px;
|     #header-error
|     background: #ededed; line-height:18px;
|     padding: 15px; color:#000; font-size:8px;
|     #header-error h1
|_    margin: 0; color:#000;
12000/tcp open  cce4x?
44444/tcp open  cognex-dataman?
| fingerprint-strings: 
|   GetRequest: 
|     HTTP/1.1 200 
|     Set-Cookie: JSESSIONID_APM_44444=530A23A2B22B337525791A7274553C18; Path=/; HttpOnly
|     Accept-Ranges: bytes
|     ETag: W/"261-1591621693000"
|     Last-Modified: Mon, 08 Jun 2020 13:08:13 GMT
|     Content-Type: text/html
|     Content-Length: 261
|     Date: Sun, 20 Jul 2025 12:22:34 GMT
|     Connection: close
|     Server: AppManager
|     <!-- $Id$ -->
|     <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
|     <html>
|     <head>
|     <!-- This comment is for Instant Gratification to work applications.do -->
|     <script>
|     window.open("/webclient/common/jsp/home.jsp", "_top");
|     </script>
|     </head>
|     </html>
|   HTTPOptions: 
|     HTTP/1.1 403 
|     Set-Cookie: JSESSIONID_APM_44444=3DF444BBDD169390788273DE4EBDC546; Path=/; HttpOnly
|     Cache-Control: private
|     Expires: Thu, 01 Jan 1970 00:00:00 GMT
|     Content-Type: text/html;charset=UTF-8
|     Content-Length: 1810
|     Date: Sun, 20 Jul 2025 12:22:34 GMT
|     Connection: close
|     Server: AppManager
|     <meta http-equiv="X-UA-Compatible" content="IE=edge">
|     <meta http-equiv="Content-Type" content="UTF-8">
|     <!--$Id$-->
|     <html>
|     <head>
|     <title>Applications Manager</title>
|     <link REL="SHORTCUT ICON" HREF="/favicon.ico">
|     </head>
|     <body style="background-color:#fff;">
|     <style type="text/css">
|     #container-error
|     border:1px solid #c1c1c1;
|     background: #fff; font:11px Arial, Helvetica, sans-serif; width:90%; margin:80px;
|     #header-error
|     background: #ededed; line-height:18px;
|     padding: 15px; color:#000; font-size:8px;
|     #header-error h1
|     margin: 0; color:#000;
|     font-
|   RTSPRequest: 
|     HTTP/1.1 505 
|     vary: accept-encoding
|     Content-Type: text/html;charset=utf-8
|     Content-Language: en
|     Content-Length: 2142
|     Date: Sun, 20 Jul 2025 12:22:34 GMT
|     Server: AppManager
|     <!doctype html><html lang="en"><head><title>HTTP Status 505 
|_    HTTP Version Not Supported</title><style type="text/css">h1 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:22px;} h2 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:16px;} h3 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:14px;} body {font-family:Tahoma,Arial,sans-serif;color:black;background-color:white;} b {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;} p {font-family:Tahoma,Arial,sans-serif;background:white;color:black;font-size:12px;} a {color:black;} a.name {color:black;} .line {height:1px;background-color:#
47001/tcp open  http            Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
49664/tcp open  msrpc           Microsoft Windows RPC
49665/tcp open  msrpc           Microsoft Windows RPC
49666/tcp open  msrpc           Microsoft Windows RPC
49667/tcp open  msrpc           Microsoft Windows RPC
49668/tcp open  msrpc           Microsoft Windows RPC
49669/tcp open  msrpc           Microsoft Windows RPC
49670/tcp open  msrpc           Microsoft Windows RPC
49671/tcp open  msrpc           Microsoft Windows RPC
49672/tcp open  msrpc           Microsoft Windows RPC
49673/tcp open  tcpwrapped
54549/tcp open  unknown
| fingerprint-strings: 
|   SMBProgNeg, X11Probe, ms-sql-s: 
|_    CLOSE_SESSION
54550/tcp open  unknown
| fingerprint-strings: 
|   SMBProgNeg, X11Probe, ms-sql-s: 
|_    CLOSE_SESSION
63961/tcp open  java-rmi        Java RMI
63991/tcp open  unknown
5 services unrecognized despite returning data. If you know the service/version, please submit the following fingerprints at https://nmap.org/cgi-bin/submit.cgi?new-service :
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port5001-TCP:V=7.95%I=7%D=7/20%Time=687CDFE5%P=aarch64-unknown-linux-gn
SF:u%r(SIPOptions,DB,"HTTP/1\.1\x20200\x20OK\r\nContent-Type:\x20text/html
SF:;\x20charset=ISO-8859-1\r\nContent-Length:\x20132\r\n\r\nMAINSERVER_RES
SF:PONSE:<serverinfo\x20method=\"setserverinfo\"\x20mainserver=\"5001\"\x2
SF:0webserver=\"44444\"\x20pxyname=\"192\.168\.45\.184\"\x20startpage=\"\"
SF:/>\n\0\r\n");
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port8443-TCP:V=7.95%T=SSL%I=7%D=7/20%Time=687CDF8D%P=aarch64-unknown-li
SF:nux-gnu%r(GetRequest,24E,"HTTP/1\.1\x20200\x20\r\nSet-Cookie:\x20JSESSI
SF:ONID_APM_44444=666FB2FE0F1ADEE11965F9ABAC92CB1B;\x20Path=/;\x20Secure;\
SF:x20HttpOnly\r\nAccept-Ranges:\x20bytes\r\nETag:\x20W/\"261-159162169300
SF:0\"\r\nLast-Modified:\x20Mon,\x2008\x20Jun\x202020\x2013:08:13\x20GMT\r
SF:\nContent-Type:\x20text/html\r\nContent-Length:\x20261\r\nDate:\x20Sun,
SF:\x2020\x20Jul\x202025\x2012:22:36\x20GMT\r\nConnection:\x20close\r\nSer
SF:ver:\x20AppManager\r\n\r\n<!--\x20\$Id\$\x20-->\n<!DOCTYPE\x20HTML\x20P
SF:UBLIC\x20\"-//W3C//DTD\x20HTML\x204\.01\x20Transitional//EN\">\n<html>\
SF:n<head>\n<!--\x20This\x20comment\x20is\x20for\x20Instant\x20Gratificati
SF:on\x20to\x20work\x20applications\.do\x20-->\n<script>\n\n\twindow\.open
SF:\(\"/webclient/common/jsp/home\.jsp\",\x20\"_top\"\);\n\n</script>\n\n<
SF:/head>\n</html>\n")%r(HTTPOptions,849,"HTTP/1\.1\x20403\x20\r\nSet-Cook
SF:ie:\x20JSESSIONID_APM_44444=9D715E7953EDACC2987363C9010A7A0C;\x20Path=/
SF:;\x20Secure;\x20HttpOnly\r\nCache-Control:\x20private\r\nExpires:\x20Th
SF:u,\x2001\x20Jan\x201970\x2000:00:00\x20GMT\r\nContent-Type:\x20text/htm
SF:l;charset=UTF-8\r\nContent-Length:\x201810\r\nDate:\x20Sun,\x2020\x20Ju
SF:l\x202025\x2012:22:37\x20GMT\r\nConnection:\x20close\r\nServer:\x20AppM
SF:anager\r\n\r\n<meta\x20http-equiv=\"X-UA-Compatible\"\x20content=\"IE=e
SF:dge\">\n<meta\x20http-equiv=\"Content-Type\"\x20content=\"UTF-8\">\n<!-
SF:-\$Id\$-->\n\n\n\n\n\n\n\n\n\n<html>\n<head>\n<title>Applications\x20Ma
SF:nager</title>\n\n<link\x20REL=\"SHORTCUT\x20ICON\"\x20HREF=\"/favicon\.
SF:ico\">\n\n</head>\n\n<body\x20style=\"background-color:#fff;\">\n\n<sty
SF:le\x20type=\"text/css\">\n\t#container-error\n\t{\n\t\tborder:1px\x20so
SF:lid\x20#c1c1c1;\n\t\tbackground:\x20#fff;\x20font:11px\x20Arial,\x20Hel
SF:vetica,\x20sans-serif;\x20width:90%;\x20margin:80px;\n\t\x20\t\n\t}\n\n
SF:\t#header-error\n\t{\n\t\tbackground:\x20#ededed;\x20line-height:18px;\
SF:n\t\tpadding:\x2015px;\x20color:#000;\x20font-size:8px;\n\t}\n\n\t#head
SF:er-error\x20h1\n\t{\n\t\tmargin:\x200;\x20\x20color:#000;")%r(FourOhFou
SF:rRequest,4C3,"HTTP/1\.1\x20404\x20\r\nSet-Cookie:\x20JSESSIONID_APM_444
SF:44=661D158E0167658CDC20C2C779A68D7E;\x20Path=/;\x20Secure;\x20HttpOnly\
SF:r\nContent-Type:\x20text/html;charset=UTF-8\r\nContent-Length:\x20973\r
SF:\nDate:\x20Sun,\x2020\x20Jul\x202025\x2012:22:38\x20GMT\r\nConnection:\
SF:x20close\r\nServer:\x20AppManager\r\n\r\n<!DOCTYPE\x20html>\n\n<meta\x2
SF:0http-equiv=\"X-UA-Compatible\"\x20content=\"IE=edge\">\n\n\n\n\n\n\n\n
SF:\n\n\n<html>\n<head>\n<title>Applications\x20Manager</title>\n\n<link\x
SF:20REL=\"SHORTCUT\x20ICON\"\x20HREF=\"/favicon\.ico\">\n\n<!--\x20Includ
SF:es\x20commonstyle\x20CSS\x20and\x20dynamic\x20style\x20sheet\x20bases\x
SF:20on\x20user\x20selection\x20-->\n\n<link\x20href=\"/images/commonstyle
SF:\.css\?rev=14440\"\x20rel=\"stylesheet\"\x20type=\"text/css\">\n\n\x20\
SF:x20\x20\x20\n\x20\x20\x20\x20\n\x20\x20\x20\x20\x20\x20\x20\x20<link\x2
SF:0href=\"/images/newUI/newCommonstyle\.css\?rev=14260\"\x20rel=\"stylesh
SF:eet\"\x20type=\"text/css\">\n\x20\x20\x20\x20\n\n<link\x20href=\"/image
SF:s/Grey/style\.css\?rev=14030\"\x20rel=\"stylesheet\"\x20type=\"text/css
SF:\">\n\n<meta\x20http-equiv=\"Content-Type\"\x20content=\"text/html;\x20
SF:charset=iso-8859-1\">\n</head>\n\n<body\x20bgcolor=\"#FFFFFF\"\x20leftm
SF:arg");
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port44444-TCP:V=7.95%I=7%D=7/20%Time=687CDF8A%P=aarch64-unknown-linux-g
SF:nu%r(GetRequest,246,"HTTP/1\.1\x20200\x20\r\nSet-Cookie:\x20JSESSIONID_
SF:APM_44444=530A23A2B22B337525791A7274553C18;\x20Path=/;\x20HttpOnly\r\nA
SF:ccept-Ranges:\x20bytes\r\nETag:\x20W/\"261-1591621693000\"\r\nLast-Modi
SF:fied:\x20Mon,\x2008\x20Jun\x202020\x2013:08:13\x20GMT\r\nContent-Type:\
SF:x20text/html\r\nContent-Length:\x20261\r\nDate:\x20Sun,\x2020\x20Jul\x2
SF:02025\x2012:22:34\x20GMT\r\nConnection:\x20close\r\nServer:\x20AppManag
SF:er\r\n\r\n<!--\x20\$Id\$\x20-->\n<!DOCTYPE\x20HTML\x20PUBLIC\x20\"-//W3
SF:C//DTD\x20HTML\x204\.01\x20Transitional//EN\">\n<html>\n<head>\n<!--\x2
SF:0This\x20comment\x20is\x20for\x20Instant\x20Gratification\x20to\x20work
SF:\x20applications\.do\x20-->\n<script>\n\n\twindow\.open\(\"/webclient/c
SF:ommon/jsp/home\.jsp\",\x20\"_top\"\);\n\n</script>\n\n</head>\n</html>\
SF:n")%r(HTTPOptions,841,"HTTP/1\.1\x20403\x20\r\nSet-Cookie:\x20JSESSIONI
SF:D_APM_44444=3DF444BBDD169390788273DE4EBDC546;\x20Path=/;\x20HttpOnly\r\
SF:nCache-Control:\x20private\r\nExpires:\x20Thu,\x2001\x20Jan\x201970\x20
SF:00:00:00\x20GMT\r\nContent-Type:\x20text/html;charset=UTF-8\r\nContent-
SF:Length:\x201810\r\nDate:\x20Sun,\x2020\x20Jul\x202025\x2012:22:34\x20GM
SF:T\r\nConnection:\x20close\r\nServer:\x20AppManager\r\n\r\n<meta\x20http
SF:-equiv=\"X-UA-Compatible\"\x20content=\"IE=edge\">\n<meta\x20http-equiv
SF:=\"Content-Type\"\x20content=\"UTF-8\">\n<!--\$Id\$-->\n\n\n\n\n\n\n\n\
SF:n\n<html>\n<head>\n<title>Applications\x20Manager</title>\n\n<link\x20R
SF:EL=\"SHORTCUT\x20ICON\"\x20HREF=\"/favicon\.ico\">\n\n</head>\n\n<body\
SF:x20style=\"background-color:#fff;\">\n\n<style\x20type=\"text/css\">\n\
SF:t#container-error\n\t{\n\t\tborder:1px\x20solid\x20#c1c1c1;\n\t\tbackgr
SF:ound:\x20#fff;\x20font:11px\x20Arial,\x20Helvetica,\x20sans-serif;\x20w
SF:idth:90%;\x20margin:80px;\n\t\x20\t\n\t}\n\n\t#header-error\n\t{\n\t\tb
SF:ackground:\x20#ededed;\x20line-height:18px;\n\t\tpadding:\x2015px;\x20c
SF:olor:#000;\x20font-size:8px;\n\t}\n\n\t#header-error\x20h1\n\t{\n\t\tma
SF:rgin:\x200;\x20\x20color:#000;\n\t\tfont-")%r(RTSPRequest,912,"HTTP/1\.
SF:1\x20505\x20\r\nvary:\x20accept-encoding\r\nContent-Type:\x20text/html;
SF:charset=utf-8\r\nContent-Language:\x20en\r\nContent-Length:\x202142\r\n
SF:Date:\x20Sun,\x2020\x20Jul\x202025\x2012:22:34\x20GMT\r\nServer:\x20App
SF:Manager\r\n\r\n<!doctype\x20html><html\x20lang=\"en\"><head><title>HTTP
SF:\x20Status\x20505\x20\xe2\x80\x93\x20HTTP\x20Version\x20Not\x20Supporte
SF:d</title><style\x20type=\"text/css\">h1\x20{font-family:Tahoma,Arial,sa
SF:ns-serif;color:white;background-color:#525D76;font-size:22px;}\x20h2\x2
SF:0{font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525
SF:D76;font-size:16px;}\x20h3\x20{font-family:Tahoma,Arial,sans-serif;colo
SF:r:white;background-color:#525D76;font-size:14px;}\x20body\x20{font-fami
SF:ly:Tahoma,Arial,sans-serif;color:black;background-color:white;}\x20b\x2
SF:0{font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525
SF:D76;}\x20p\x20{font-family:Tahoma,Arial,sans-serif;background:white;col
SF:or:black;font-size:12px;}\x20a\x20{color:black;}\x20a\.name\x20{color:b
SF:lack;}\x20\.line\x20{height:1px;background-color:#");
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port54549-TCP:V=7.95%I=7%D=7/20%Time=687CDFC7%P=aarch64-unknown-linux-g
SF:nu%r(SMBProgNeg,1A,"\0\0\0\x16\0\rCLOSE_SESSION\0\x010\0\0\0\0")%r(X11P
SF:robe,1A,"\0\0\0\x16\0\rCLOSE_SESSION\0\x010\0\0\0\0")%r(ms-sql-s,1A,"\0
SF:\0\0\x16\0\rCLOSE_SESSION\0\x010\0\0\0\0");
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port54550-TCP:V=7.95%I=7%D=7/20%Time=687CDFC8%P=aarch64-unknown-linux-g
SF:nu%r(SMBProgNeg,1A,"\0\0\0\x16\0\rCLOSE_SESSION\0\x010\0\0\0\0")%r(X11P
SF:robe,1A,"\0\0\0\x16\0\rCLOSE_SESSION\0\x010\0\0\0\0")%r(ms-sql-s,1A,"\0
SF:\0\0\x16\0\rCLOSE_SESSION\0\x010\0\0\0\0");
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-time: 
|   date: 2025-07-20T12:25:03
|_  start_date: N/A
| smb2-security-mode: 
|   3:1:1: 
|_    Message signing enabled but not required

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 249.41 seconds

```

---

## 📌 **Open Ports**
- [ ] **Fill open ports**:

| Port | Service | Version | Notes |
|------|---------|---------|-------|
|      |         |         |       |

---

# 🎯 **Service Enumeration**

## 📂 **FTP (21)**
- [ ] **Anonymous Login** checked
- [ ] **Banner captured**
- [ ] **Notes added**
- [ ] **Commands tried**

---

## 🔐 **SSH (22)**
- [ ] **Banner captured**
- [ ] **Notes added**
- [ ] **Credentials tried**

---

# 🌐 **HTTP/HTTPS (80, 443, 8080, etc.)**

## 1️⃣ **Initial Access**
- [ ] Access over **HTTP/HTTPS**
- [ ] Check **standard and non-standard ports**
- [ ] **Observe redirections**

---

## 2️⃣ **Page Source & JavaScript**
- [ ] **View page source**
  - [ ] Check for **HTML comments**, **credentials**
  - [ ] Identify **JavaScript** files
- [ ] **Analyze JavaScript**
  - [ ] Deobfuscate if needed
  - [ ] Extract **endpoints/secrets**
- [ ] Identify **backend tech** (PHP, Flask, Node.js, etc.)

---

## 3️⃣ **HTTP Headers**
- [ ] Use `curl`:
  ```bash
  curl -I http(s)://<target>
  ```
- [ ] Review Headers:
  - [ ] **Server**
  - [ ] **X-Powered-By**
  - [ ] **Set-Cookie**
  - [ ] **Location**
  - [ ] **Custom headers/leaks**

---

## 4️⃣ **Technology Fingerprinting**
- [ ] **Wappalyzer**
- [ ] **BuiltWith**
- [ ] **whatweb**
- [ ] Identify:
  - [ ] **Web Server**
  - [ ] **Backend Language**
  - [ ] **CMS/Platform**
  - [ ] **JS Libraries**

---

## 5️⃣ **Application Language Detection**
- [ ] Confirm **backend language**
- [ ] Adjust **bruteforce strategy**

---

## 6️⃣ **Manual Browsing**
- [ ] Click **every link, button, page**
- [ ] Watch **DevTools** for **XHR/hidden content**

---

## 7️⃣ **Burp Suite**
- [ ] Intercept **all traffic**
- [ ] Test **different HTTP verbs** (GET, POST, PUT, HEAD)

---

## 8️⃣ **Execution After Redirect (EAR)**
- [ ] Capture **redirections**
- [ ] Check for **sensitive data** loading **before** redirect

---

## 9️⃣ **robots.txt & sitemap.xml**
- [ ] Check:
  ```bash
  curl http://<target>/robots.txt
  curl http://<target>/sitemap.xml
  ```

---

## 🔟 **Sensitive File Discovery**
- [ ] Check common files:
  - [ ] `/phpinfo.php`
  - [ ] `/config.php`
  - [ ] `.env`
  - [ ] `.git/config`
  - [ ] `.htaccess`
- [ ] Run directory bruteforce:
  ```bash
  gobuster dir -u http://<target> -w wordlist.txt
  ffuf -u http://<target>/FUZZ -w wordlist.txt
  ```

---

## 1️⃣1️⃣ **Version Disclosure**
- [ ] Check:
  - [ ] `/version`
  - [ ] `/info.php`
  - [ ] `/readme.html`
- [ ] Look for **version leaks** in **headers/assets**

---

## 1️⃣2️⃣ **Form and Input Handling**
- [ ] Test **form inputs**
- [ ] Test **JS validation bypass**
- [ ] Test **file uploads**:
  - [ ] `.php`
  - [ ] `.jpg.php`
  - [ ] `.pHp`
- [ ] Check **upload directory execution**

---

## 1️⃣3️⃣ **API Enumeration**
- [ ] Search for **API endpoints** in **JavaScript**
- [ ] Check for **Swagger**, **/graphql**
- [ ] Test APIs with **Postman/Burp**

---

## 1️⃣4️⃣ **Authentication Testing**
- [ ] Try **default credentials**
- [ ] Test bypasses:
  - [ ] **NoSQL Injection**:
    ```json
    {"user": "admin", "pass": {"$ne": null}}
    ```
  - [ ] **JWT tampering** (alg set to `none`)
  - [ ] **Password reset flaws**

---

## 1️⃣5️⃣ **Functionality Enumeration**
- [ ] Explore **application logic**
- [ ] Test **different user/session states**

---

## 1️⃣6️⃣ **Input Fuzzing**
- [ ] Fuzz with:
  - [ ] **Large payloads**
  - [ ] **Null/empty input**
  - [ ] **Special/unicode characters**
- [ ] Observe:
  - [ ] **Status codes**
  - [ ] **Response size**
  - [ ] **Processing times**

---

## 1️⃣7️⃣ **Tools Checklist**
- [ ] `curl`
- [ ] `Burp Suite`
- [ ] `Postman`
- [ ] `gobuster` / `ffuf` / `feroxbuster`
- [ ] `Wappalyzer` / `BuiltWith` / `whatweb`
- [ ] `wpscan` (WordPress)
- [ ] `droopescan` (Drupal)
- [ ] `nuclei`

---

> 🧠 **Tip:** Combine **passive** (headers, page source) + **active** (fuzzing, upload testing, brute-forcing) for **maximum surface coverage**.

---

# 📡 **Other Services**

---

## 🖥️ **SMB (139/445)**
- [ ] List **Shares**
- [ ] Access **Shares**
- [ ] Enum commands:
  ```bash
  smbclient -L //<IP> -N
  enum4linux -a <IP>
  smbmap -H <IP>
  ```

---

## 🛢️ **MySQL (3306)**
- [ ] Capture **Version**
- [ ] Attempt **Authentication**


---

# 📚 **Loot Collection**

- [ ] **Usernames**:pass
  ```bash
Eric.Wallows
apache
Administrator            
charlotte                
DefaultAccount
eric.wallows             
Guest                    
krbtgt
michael
sa
  ```

- [ ] **Passwords**:
  ```bash
EricLikesRunning800
New2Era4.!
AppManager123
appmanager
Almost4There8.?
Game2On4.!
  ```

- [ ] **Downloaded Files**:


---

# 📋 **Next Steps**
- [ ] We are Local Admin (Eric.Wallows)
- [ ] 
- [ ] 

---
## Challenge0 - VM 3
#### - [ ]  **Domain**:
  ```bash
  secura
  ```

#### - [ ]  **Users**:
  ```bash
  Administrator            charlotte                DefaultAccount
eric.wallows             Guest                    krbtgt
michael
  ```

#### - [ ]  **Domain** Controller:
  ```bash
  dc01.secura.yzx
  ```

#### - [ ]  **Domain**:
  ```bash
  secura
  ```

#### - [ ]  **Domain**:
  ```bash
  secura
  ```

#### - [ ]  **Domain**:
  ```bash
  secura
  ```

#### - [ ]  **Domain**:
  ```bash
  secura
  ```

