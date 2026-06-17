

## 🏠 **Local Info**
- [ ] **Local IP**:
  ```r
  192.168.45.236
  ```

---

## 🧭 **Target Information**
- [ ] **IP Address**
```bash
192.168.233.15
```
- [ ] **Hostname**: 
- [ ] **OS**: 
- [ ] **Date**: 

---

## 🔍 **Nmap Scans**
- [ ] **Full Scan**:
```q
┌──(root㉿kali)-[/home/kali/Desktop]
└─# nmap -p- --min-rate 10000 -sCV 192.168.233.15
Starting Nmap 7.95 ( https://nmap.org ) at 2025-04-26 17:43 BST
Nmap scan report for 192.168.233.15
Host is up (0.032s latency).
Not shown: 65534 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.29 ((Ubuntu))
|_http-server-header: Apache/2.4.29 (Ubuntu)
|_http-title: Site doesn't have a title (text/html; charset=UTF-8).

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 18.54 seconds
```

---

## 📌 **Open Ports**
- [ ] **Fill open ports**:

| Port | Service | Version                 | Notes |
| ---- | ------- | ----------------------- | ----- |
| 80   | http    | **Apache httpd 2.4.29** |       |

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
- [x] Access over **HTTP/HTTPS**
- [x] Check **standard and non-standard ports**
- [x] **Observe redirections**

---

## 2️⃣ **Page Source & JavaScript**
- [x] **View page source**
  - [x] Check for **HTML comments**, **credentials**
  - [x] Identify **JavaScript** files
- [x] **Analyze JavaScript**
  - [x] Deobfuscate if needed
  - [x] Extract **endpoints/secrets**
- [x] Identify **backend tech** (PHP, Flask, Node.js, etc.)

---

## 3️⃣ **HTTP Headers**
- [x] Use `curl`:
  ```bash
  curl -I http(s)://<target>
  ```
- [x] Review Headers:
  - [ ] **Server**
  - [ ] **X-Powered-By**
  - [ ] **Set-Cookie**
  - [ ] **Location**
  - [ ] **Custom headers/leaks**

---

## 4️⃣ **Technology Fingerprinting**
- [x] **Wappalyzer**
- [x] **BuiltWith**
- [x] **whatweb**
- [x] Identify:
  - [ ] **Web Server**
  - [ ] **Backend Language**
  - [ ] **CMS/Platform**
  - [ ] **JS Libraries**

---

**Php, Apache
## 5️⃣ **Application Language Detection**
- [x] Confirm **backend language**
- [x] Adjust **bruteforce strategy**

---

## 6️⃣ **Manual Browsing**
- [x] Click **every link, button, page**
- [x] Watch **DevTools** for **XHR/hidden content**

---

## 7️⃣ **Burp Suite**
- [x] Intercept **all traffic**
- [x] Test **different HTTP verbs** (GET, POST, PUT, HEAD)

---

## 8️⃣ **Execution After Redirect (EAR)**
- [x] Capture **redirections**
- [x] Check for **sensitive data** loading **before** redirect

---

## 9️⃣ **robots.txt & sitemap.xml**
- [x] Check:
  ```bash
  curl http://<target>/robots.txt
  curl http://<target>/sitemap.xml
  ```

---

## 🔟 **Sensitive File Discovery**
- [x] Check common files:
  - [x] `/phpinfo.php`
  - [x] `/config.php`
  - [x] `.env`
  - [x] `.git/config`
  - [x] `.htaccess`
- [x] Run directory bruteforce:
  ```bash
  gobuster dir -u http://<target> -w wordlist.txt
  ffuf -u http://<target>/FUZZ -w wordlist.txt
  ```

---

## 1️⃣1️⃣ **Version Disclosure**
- [x] Check:
  - [x] `/version`
  - [x] `/info.php`
  - [x] `/readme.html`
- [x] Look for **version leaks** in **headers/assets**

---

## 1️⃣2️⃣ **Form and Input Handling**
- [x] Test **form inputs**
- [x] Test **JS validation bypass**
- [x] Test **file uploads**:
  - [x] `.php`
  - [x] `.jpg.php`
  - [x] `.pHp`
- [x] Check **upload directory execution**

---

## 1️⃣3️⃣ **API Enumeration**
- [x] Search for **API endpoints** in **JavaScript**
- [x] Check for **Swagger**, **/graphql**
- [x] Test APIs with **Postman/Burp**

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
