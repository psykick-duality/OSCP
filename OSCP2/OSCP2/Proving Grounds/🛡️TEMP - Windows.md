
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
192.168.160.63
```
- [ ] **Hostname**: 
- [ ] **OS**: 
- [ ] **Date**: 

---

## 🔍 **Nmap Scans**
- [ ] **Full Scan**:
  ```bash
  nmap -p- --min-rate 10000 -oN full-tcp.txt <IP>
  ```

---

## 📌 **Open Ports**
- [ ] **Fill open ports**:

| Port | Service | Version | Notes |
| ---- | ------- | ------- | ----- |
| 21   | ftp     |         |       |
| 25   | smtp    |         |       |
| 135  | msrpc   |         |       |
| 139  | netbios |         |       |
| 445  |         |         |       |
| 450  | http    |         |       |
| 5985 | http    |         |       |

---

# 🎯 **Service Enumeration**

## 📂 **FTP (21)**
- [x] **Anonymous Login** checked [DENIED]
- [x] **Banner captured**
- [x] **Notes added**
- [x] **Commands tried**

---
##  **SMTP (25)**
- [x] **Banner captured** (**Microsoft ESMTP MAIL Service, Version: 10.0.17763.1)
- [ ] **Notes added**
- 
- [ ] **Credentials tried**

----

##  **MSRPC (135,139)**
- [ ] **Banner captured**
- [ ] **Notes added**
- [ ] **Credentials tried**

------
## **SMB (445)**
- [x] **Banner captured**

- [ ] **Notes added**
- [ ] **Credentials tried**
![[Pasted image 20250609180057.png]]
---

# 🌐 **HTTP -(450)**

## 1️⃣ **Initial Access**
- [ ] Access over **HTTP/HTTPS**
- [ ] Check **standard and non-standard ports**
- [ ] **Observe redirections**

![[Pasted image 20250609174418.png]]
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

## 🛢️ ## ** RDP-(5985)**
- [ ] **Banner captured**
- [ ] **Notes added**
- [ ] **Credentials tried**


---

# 📚 **Loot Collection**
If you already have a big userlist (e.g. from enum or spray sources), just preprocess it:

##### Prefix Usernames with `.\` in Your Userlist
```bash
sed 's/^/.\//' users.txt > local_users.txt
```
This forces CME to treat them as **local users**, not domain users.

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
