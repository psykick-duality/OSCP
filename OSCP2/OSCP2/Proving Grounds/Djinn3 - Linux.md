

## 🏠 **Local Info**
- [ ] **Local IP**:
  ```r
  192.168.45.236
  ```

---

## 🧭 **Target Information**
- [ ] **IP Address**
```q
192.168.131.102
```
- [ ] **Hostname**: 
- [ ] **OS**: 
- [ ] **Date**: 

---

## 🔍 **Nmap Scans**
- [ ] **Full Scan**:
  ```q
┌──(root㉿kali)-[/home/kali/Desktop]
└─# nmap -p- --min-rate 10000 -sCV 192.168.131.102
Starting Nmap 7.95 ( https://nmap.org ) at 2025-05-01 08:34 BST
Nmap scan report for 192.168.131.102
Host is up (0.032s latency).
Not shown: 65531 closed tcp ports (reset)
PORT      STATE SERVICE VERSION
22/tcp    open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   2048 e6:44:23:ac:b2:d9:82:e7:90:58:15:5e:40:23:ed:65 (RSA)
|   256 ae:04:85:6e:cb:10:4f:55:4a:ad:96:9e:f2:ce:18:4f (ECDSA)
|_  256 f7:08:56:19:97:b5:03:10:18:66:7e:7d:2e:0a:47:42 (ED25519)
80/tcp    open  http    lighttpd 1.4.45
|_http-server-header: lighttpd/1.4.45
|_http-title: Custom-ers
5000/tcp  open  http    Werkzeug httpd 1.0.1 (Python 3.6.9)
|_http-server-header: Werkzeug/1.0.1 Python/3.6.9
|_http-title: Site doesn't have a title (text/html; charset=utf-8).
31337/tcp open  Elite?
| fingerprint-strings:
|   DNSStatusRequestTCP, DNSVersionBindReqTCP, NULL:
|     username>
|   GenericLines, GetRequest, HTTPOptions, RTSPRequest, SIPOptions:
|     username> password> authentication failed
|   Help:
|     username> password>
|   RPCCheck:
|     username> Traceback (most recent call last):
|     File "/opt/.tick-serv/tickets.py", line 105, in <module>
|     main()
|     File "/opt/.tick-serv/tickets.py", line 93, in main
|     username = input("username> ")
|     File "/usr/lib/python3.6/codecs.py", line 321, in decode
|     (result, consumed) = self._buffer_decode(data, self.errors, final)
|     UnicodeDecodeError: 'utf-8' codec can't decode byte 0x80 in position 0: invalid start byte
|   SSLSessionReq:
|     username> Traceback (most recent call last):
|     File "/opt/.tick-serv/tickets.py", line 105, in <module>
|     main()
|     File "/opt/.tick-serv/tickets.py", line 93, in main
|     username = input("username> ")
|     File "/usr/lib/python3.6/codecs.py", line 321, in decode
|     (result, consumed) = self._buffer_decode(data, self.errors, final)
|     UnicodeDecodeError: 'utf-8' codec can't decode byte 0xd7 in position 13: invalid continuation byte
|   TerminalServerCookie:
|     username> Traceback (most recent call last):
|     File "/opt/.tick-serv/tickets.py", line 105, in <module>
|     main()
|     File "/opt/.tick-serv/tickets.py", line 93, in main
|     username = input("username> ")
|     File "/usr/lib/python3.6/codecs.py", line 321, in decode
|     (result, consumed) = self._buffer_decode(data, self.errors, final)
|_    UnicodeDecodeError: 'utf-8' codec can't decode byte 0xe0 in position 5: invalid continuation byte
1 service unrecognized despite returning data. If you know the service/version, please submit the following fi
ngerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port31337-TCP:V=7.95%I=7%D=5/1%Time=68132406%P=aarch64-unknown-linux-gn
SF:u%r(NULL,A,"username>\x20")%r(GetRequest,2A,"username>\x20password>\x20
SF:authentication\x20failed\n")%r(SIPOptions,2A,"username>\x20password>\x2
SF:0authentication\x20failed\n")%r(GenericLines,2A,"username>\x20password>
SF:\x20authentication\x20failed\n")%r(HTTPOptions,2A,"username>\x20passwor
SF:d>\x20authentication\x20failed\n")%r(RTSPRequest,2A,"username>\x20passw
SF:ord>\x20authentication\x20failed\n")%r(RPCCheck,1A9,"username>\x20Trace
SF:back\x20\(most\x20recent\x20call\x20last\):\n\x20\x20File\x20\"/opt/\.t
SF:ick-serv/tickets\.py\",\x20line\x20105,\x20in\x20<module>\n\x20\x20\x20
SF:\x20main\(\)\n\x20\x20File\x20\"/opt/\.tick-serv/tickets\.py\",\x20line
SF:\x2093,\x20in\x20main\n\x20\x20\x20\x20username\x20=\x20input\(\"userna
SF:me>\x20\"\)\n\x20\x20File\x20\"/usr/lib/python3\.6/codecs\.py\",\x20lin
SF:e\x20321,\x20in\x20decode\n\x20\x20\x20\x20\(result,\x20consumed\)\x20=
SF:\x20self\._buffer_decode\(data,\x20self\.errors,\x20final\)\nUnicodeDec
SF:odeError:\x20'utf-8'\x20codec\x20can't\x20decode\x20byte\x200x80\x20in\
SF:x20position\x200:\x20invalid\x20start\x20byte\n")%r(DNSVersionBindReqTC
SF:P,A,"username>\x20")%r(DNSStatusRequestTCP,A,"username>\x20")%r(Help,14
SF:,"username>\x20password>\x20")%r(SSLSessionReq,1B1,"username>\x20Traceb
SF:ack\x20\(most\x20recent\x20call\x20last\):\n\x20\x20File\x20\"/opt/\.ti
SF:ck-serv/tickets\.py\",\x20line\x20105,\x20in\x20<module>\n\x20\x20\x20\
SF:x20main\(\)\n\x20\x20File\x20\"/opt/\.tick-serv/tickets\.py\",\x20line\
SF:x2093,\x20in\x20main\n\x20\x20\x20\x20username\x20=\x20input\(\"usernam
SF:e>\x20\"\)\n\x20\x20File\x20\"/usr/lib/python3\.6/codecs\.py\",\x20line
SF:\x20321,\x20in\x20decode\n\x20\x20\x20\x20\(result,\x20consumed\)\x20=\
SF:x20self\._buffer_decode\(data,\x20self\.errors,\x20final\)\nUnicodeDeco
SF:deError:\x20'utf-8'\x20codec\x20can't\x20decode\x20byte\x200xd7\x20in\x
SF:20position\x2013:\x20invalid\x20continuation\x20byte\n")%r(TerminalServ
SF:erCookie,1B0,"username>\x20Traceback\x20\(most\x20recent\x20call\x20las
SF:t\):\n\x20\x20File\x20\"/opt/\.tick-serv/tickets\.py\",\x20line\x20105,
SF:\x20in\x20<module>\n\x20\x20\x20\x20main\(\)\n\x20\x20File\x20\"/opt/\.
SF:tick-serv/tickets\.py\",\x20line\x2093,\x20in\x20main\n\x20\x20\x20\x20
SF:username\x20=\x20input\(\"username>\x20\"\)\n\x20\x20File\x20\"/usr/lib
SF:/python3\.6/codecs\.py\",\x20line\x20321,\x20in\x20decode\n\x20\x20\x20
SF:\x20\(result,\x20consumed\)\x20=\x20self\._buffer_decode\(data,\x20self
SF:\.errors,\x20final\)\nUnicodeDecodeError:\x20'utf-8'\x20codec\x20can't\
SF:x20decode\x20byte\x200xe0\x20in\x20position\x205:\x20invalid\x20continu
SF:ation\x20byte\n");
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 73.43 seconds

┌──(root㉿kali)-[/home/kali/Desktop]
└─#
  ```

---

## 📌 **Open Ports**
- [ ] **Fill open ports**:

| Port | Service | Version | Notes |
|------|---------|---------|-------|
|      |         |         |       |

---

# 🎯 **Service Enumeration**

---

## 🔐 **SSH (22)**
- [ ] **Banner captured**
- [ ] **Notes added**
- [ ] **Credentials tried**

##  🌐**HTTP (5000)**
- 

##  🌐**HTTP (31337)**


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
  Djinn3
  jason
  david
  freddy
  umang
  jack
  ```

- [ ] **Passwords**:
  ```bash
  # Found passwords
  ```

- [ ] **Downloaded Files**:


---

# 📋 **Next Steps**
- [ ] /opt/.tick-serv/tickets.sh
- [ ] Pwnkit
- [ ] /opt/.web/data.json
- [ ] /var/lib/mlocate/mlocate.db
- [ ] 

---
