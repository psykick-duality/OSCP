
**Use Machine Name, username, password, directory, hosts etc
## 🏠 **Local Info**
- [ ] **Local IP**:
  ```r
192.168.45.184
  ```

---

## 🧭 **Target Information**
- [ ] **IP Address**
```bash
192.168.199.250
```
- [ ] **Hostname**: 
- [ ] **OS**: 
- [ ] **Date**: 

---

## 🔍 **Nmap Scans**
- [ ] **Full Scan**:
  ```bash
  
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

- [ ] **Usernames**:
  ```bash
  # Collected users
  ```

- [ ] **Passwords**:
  ```bash
  # Found passwords
  ```

- [ ] **Downloaded Files**:


---

# 📋 **Next Steps**
- [ ] 
- [ ] 
- [ ] 

---

# 🔍 **Nmap Scans**  192.168.144.144
- [ ] **Full Scan**:
  ```bash
└─# nmap -p- --min-rate 10000 -sCV 192.168.144.144
Starting Nmap 7.95 ( https://nmap.org ) at 2025-07-26 07:52 BST
Nmap scan report for 192.168.144.144
Host is up (0.030s latency).
Not shown: 65532 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 3.0.5
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 fb:ea:e1:18:2f:1d:7b:5e:75:96:5a:98:df:3d:17:e4 (ECDSA)
|_  256 66:f4:54:42:1f:25:16:d7:f3:eb:f7:44:9f:5a:1a:0b (ED25519)
80/tcp open  http    Apache httpd 2.4.52 ((Ubuntu))
|_http-server-header: Apache/2.4.52 (Ubuntu)
|_http-title: Home
|_http-generator: Nicepage 4.21.12, nicepage.com
| http-git: 
|   192.168.144.144:80/.git/
|     Git repository found!
|     Repository description: Unnamed repository; edit this file 'description' to name the...
|     Last commit message: Security Update 
|     Remotes:
|_      https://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@github.com/PWK-Challenge-Lab/dev.git
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 17.96 seconds
                                                               
  ```

```
/var/www/html/cms
```

```
stuart
dean
```
```
BreakingBad92
```

# 🔍 **Nmap Scans** MAILSRV1 **192.168.144.141**
- [ ] **Full Scan**:
  ```bash
└─# nmap -p- --min-rate 10000 -sCV 192.168.144.141

Starting Nmap 7.95 ( https://nmap.org ) at 2025-07-26 07:53 BST
Nmap scan report for 192.168.144.141
Host is up (0.030s latency).
Not shown: 65515 closed tcp ports (reset)
PORT      STATE SERVICE       VERSION
22/tcp    open  ssh           OpenSSH for_Windows_8.1 (protocol 2.0)
| ssh-hostkey: 
|   3072 e0:3a:63:4a:07:83:4d:0b:6f:4e:8a:4d:79:3d:6e:4c (RSA)
|   256 3f:16:ca:33:25:fd:a2:e6:bb:f6:b0:04:32:21:21:0b (ECDSA)
|_  256 fe:b0:7a:14:bf:77:84:9a:b3:26:59:8d:ff:7e:92:84 (ED25519)
80/tcp    open  http          Apache httpd 2.4.51 ((Win64) PHP/7.4.26)
| http-methods: 
|_  Potentially risky methods: TRACE
|_http-title: Home
|_http-server-header: Apache/2.4.51 (Win64) PHP/7.4.26
|_http-generator: Nicepage 4.8.2, nicepage.com
81/tcp    open  http          Apache httpd 2.4.51 ((Win64) PHP/7.4.26)
|_http-server-header: Apache/2.4.51 (Win64) PHP/7.4.26
|_http-title: Attendance and Payroll System
| http-cookie-flags: 
|   /: 
|     PHPSESSID: 
|_      httponly flag not set
135/tcp   open  msrpc         Microsoft Windows RPC
139/tcp   open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds?
3306/tcp  open  mysql         MySQL (unauthorized)
3307/tcp  open  mysql         MariaDB 10.3.24 or later (unauthorized)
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
64484/tcp open  msrpc         Microsoft Windows RPC
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode: 
|   3:1:1: 
|_    Message signing enabled but not required
|_clock-skew: -1s
| smb2-time: 
|   date: 2025-07-26T06:56:25
|_  start_date: N/A

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 190.31 seconds

  ```

```
Eric.Wallows
Mary.Williams
support
Administrator
Administrator            
Aimee.Hunt               
Carol.Webb               
celia.almeda             
Chelsea.Byrne            
Donna.Johnson            
Emily.Bishop             
eric.wallows             
Frank.Farrell            
Georgina.Begum           
Guest                    
Jamie.Thomas             
Jane.Booth               
Janice.Turner            
Joan.North               
john.dorian              
Kenneth.Coles            
krbtgt                   
Lawrence.Kay             
Leonard.Morris           
Linda.Patel              
Luke.Martin              
Oliver.Gray              
Sandra.Craig             
Shane.Mitchell           
sql_svc                  
Thomas.Robinson          
tom.kinney               
tom_admin                
web_svc
```

```
Mary.Williams [9a3121977ee93af56ebd0ef4f527a35e]
celia.almeda  [e728ecbadfb02f51ce8eed753f3ff3fd]
Diamond1
```
# 🔍 **Nmap Scans** WEBSRV1 **192.168.144.145**
- [ ] **Full Scan**:
  ```bash
 ┌──(root㉿kali)-[/home/kali/Desktop/Tools]
└─# nmap -p- --min-rate 10000 -sCV 192.168.144.145
Starting Nmap 7.95 ( https://nmap.org ) at 2025-07-26 07:52 BST
Nmap scan report for 192.168.144.145
Host is up (0.027s latency).
Not shown: 65527 filtered tcp ports (no-response)
PORT     STATE SERVICE       VERSION
21/tcp   open  ftp           Microsoft ftpd
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_Can't get directory listing: TIMEOUT
| ftp-syst: 
|_  SYST: Windows_NT
80/tcp   open  http          Microsoft IIS httpd 10.0
|_http-title: Samuel's Personal Site
|_http-server-header: Microsoft-IIS/10.0
| http-methods: 
|_  Potentially risky methods: TRACE
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp  open  microsoft-ds?
1978/tcp open  unisql?
| fingerprint-strings: 
|   DNSStatusRequestTCP, DNSVersionBindReqTCP, FourOhFourRequest, GenericLines, GetRequest, HTTPOptions, Help, JavaRMI, Kerberos, LANDesk-RC, LDAPBindReq, LDAPSearchReq, LPDString, NCP, NULL, NotesRPC, RPCCheck, RTSPRequest, SIPOptions, SMBProgNeg, SSLSessionReq, TLSSessionReq, TerminalServer, TerminalServerCookie, WMSRequest, X11Probe, afp, giop, ms-sql-s, oracle-tns: 
|_    system windows 6.2
3389/tcp open  ms-wbt-server Microsoft Terminal Services
|_ssl-date: 2025-07-26T06:56:14+00:00; 0s from scanner time.
| rdp-ntlm-info: 
|   Target_Name: OSCP
|   NetBIOS_Domain_Name: OSCP
|   NetBIOS_Computer_Name: OSCP
|   DNS_Domain_Name: oscp
|   DNS_Computer_Name: oscp
|   Product_Version: 10.0.19041
|_  System_Time: 2025-07-26T06:55:34+00:00
| ssl-cert: Subject: commonName=oscp
| Not valid before: 2025-07-25T06:50:30
|_Not valid after:  2026-01-24T06:50:30
7680/tcp open  pando-pub?
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port1978-TCP:V=7.95%I=7%D=7/26%Time=68847B4F%P=aarch64-unknown-linux-gn
SF:u%r(NULL,14,"system\x20windows\x206\.2\n\n")%r(GenericLines,14,"system\
SF:x20windows\x206\.2\n\n")%r(GetRequest,14,"system\x20windows\x206\.2\n\n
SF:")%r(HTTPOptions,14,"system\x20windows\x206\.2\n\n")%r(RTSPRequest,14,"
SF:system\x20windows\x206\.2\n\n")%r(RPCCheck,14,"system\x20windows\x206\.
SF:2\n\n")%r(DNSVersionBindReqTCP,14,"system\x20windows\x206\.2\n\n")%r(DN
SF:SStatusRequestTCP,14,"system\x20windows\x206\.2\n\n")%r(Help,14,"system
SF:\x20windows\x206\.2\n\n")%r(SSLSessionReq,14,"system\x20windows\x206\.2
SF:\n\n")%r(TerminalServerCookie,14,"system\x20windows\x206\.2\n\n")%r(TLS
SF:SessionReq,14,"system\x20windows\x206\.2\n\n")%r(Kerberos,14,"system\x2
SF:0windows\x206\.2\n\n")%r(SMBProgNeg,14,"system\x20windows\x206\.2\n\n")
SF:%r(X11Probe,14,"system\x20windows\x206\.2\n\n")%r(FourOhFourRequest,14,
SF:"system\x20windows\x206\.2\n\n")%r(LPDString,14,"system\x20windows\x206
SF:\.2\n\n")%r(LDAPSearchReq,14,"system\x20windows\x206\.2\n\n")%r(LDAPBin
SF:dReq,14,"system\x20windows\x206\.2\n\n")%r(SIPOptions,14,"system\x20win
SF:dows\x206\.2\n\n")%r(LANDesk-RC,14,"system\x20windows\x206\.2\n\n")%r(T
SF:erminalServer,14,"system\x20windows\x206\.2\n\n")%r(NCP,14,"system\x20w
SF:indows\x206\.2\n\n")%r(NotesRPC,14,"system\x20windows\x206\.2\n\n")%r(J
SF:avaRMI,14,"system\x20windows\x206\.2\n\n")%r(WMSRequest,14,"system\x20w
SF:indows\x206\.2\n\n")%r(oracle-tns,14,"system\x20windows\x206\.2\n\n")%r
SF:(ms-sql-s,14,"system\x20windows\x206\.2\n\n")%r(afp,14,"system\x20windo
SF:ws\x206\.2\n\n")%r(giop,14,"system\x20windows\x206\.2\n\n");
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode: 
|   3:1:1: 
|_    Message signing enabled but not required
| smb2-time: 
|   date: 2025-07-26T06:55:35
|_  start_date: N/A

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 212.67 seconds


  ```

```
samuel haynes
zachary
```
```
Th3R@tC@tch3r
```
# 🔍 **Nmap Scans** WEBSRV1 **192.168.144.143**
- [ ] **Full Scan**:
```bash
┌──(root㉿kali)-[/home/kali/Desktop/Challenge1]
└─# nmap -p- --min-rate 10000 -sCV 192.168.144.143
Starting Nmap 7.95 ( https://nmap.org ) at 2025-07-26 07:53 BST
Nmap scan report for 192.168.144.143
Host is up (0.030s latency).
Not shown: 65525 filtered tcp ports (no-response)
PORT     STATE SERVICE    VERSION
21/tcp   open  ftp        vsftpd 3.0.3
22/tcp   open  ssh        OpenSSH 8.2p1 Ubuntu 4ubuntu0.4 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   3072 23:4c:6f:ff:b8:52:29:65:3d:d1:4e:38:eb:fe:01:c1 (RSA)
|   256 0d:fd:36:d8:05:69:83:ef:ae:a0:fe:4b:82:03:32:ed (ECDSA)
|_  256 cc:76:17:1e:8e:c5:57:b2:1f:45:28:09:05:5a:eb:39 (ED25519)
80/tcp   open  http       Apache httpd 2.4.41 ((Ubuntu))
|_http-title: Apache2 Ubuntu Default Page: It works
|_http-server-header: Apache/2.4.41 (Ubuntu)
81/tcp   open  http       Apache httpd 2.4.41 ((Ubuntu))
|_http-server-header: Apache/2.4.41 (Ubuntu)
|_http-title: Test Page for the Nginx HTTP Server on Fedora
443/tcp  open  http       Apache httpd 2.4.41
|_http-title: Apache2 Ubuntu Default Page: It works
|_http-server-header: Apache/2.4.41 (Ubuntu)
3000/tcp open  ppp?
3001/tcp open  nessus?
3003/tcp open  cgms?
3306/tcp open  mysql      MySQL (unauthorized)
5432/tcp open  postgresql PostgreSQL DB 12.9 - 12.13
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=aero
| Subject Alternative Name: DNS:aero
| Not valid before: 2021-05-10T22:20:48
|_Not valid after:  2031-05-08T22:20:48
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port3003-TCP:V=7.95%I=7%D=7/26%Time=68847B79%P=aarch64-unknown-linux-gn
SF:u%r(GenericLines,1,"\n")%r(GetRequest,1,"\n")%r(HTTPOptions,1,"\n")%r(R
SF:TSPRequest,1,"\n")%r(Help,1,"\n")%r(SSLSessionReq,1,"\n")%r(TerminalSer
SF:verCookie,1,"\n")%r(Kerberos,1,"\n")%r(FourOhFourRequest,1,"\n")%r(LPDS
SF:tring,1,"\n")%r(LDAPSearchReq,1,"\n")%r(SIPOptions,1,"\n");
Service Info: Host: 127.0.0.2; OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 174.99 seconds
                                                                                  
```

## 🔍 **Nmap Scans** WEBSRV1 **192.168.144.145**
- [ ] **Full Scan**:
```

```

## 🔍 **Nmap Scans** WEBSRV1 **192.168.144.145**
- [ ] **Full Scan**:

## 🔍 **Nmap Scans** WEBSRV1 **192.168.144.145**
- [ ] **Full Scan**:

## 🔍 **Nmap Scans** WEBSRV1 **192.168.144.145**
- [ ] **Full Scan**:

## 🔍 **Nmap Scans** WEBSRV1 **192.168.144.145**
- [ ] **Full Scan**:



### Usernames
stuart@challenge.lab
```
dean
stuart
```

### Passwords
```
BreakingBad92

```


----
### Inside AD

```
Administrator            beccy                    daniela                  
Guest                    john                     krbtgt                   
marcus                   
```

### Winpeas 96 Actionables

- [ ] C:\Users\apache.ERA : apache [Allow: AllAccess]
- [ ] Apache Server(Apache Software Foundation - Apache Server)["C:\xampp\apache\bin\httpd.exe" -k runservice]
- [ ] MySQL(MySQL)[C:\xampp\mysql\bin\mysqld.exe MySQL] - Autoload - No quotes and Space detected

