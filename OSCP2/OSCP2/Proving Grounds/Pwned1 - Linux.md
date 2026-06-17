
## Local IP
```
192.168.45.208
```

## 🧭 Target Information

- **IP Address:**
```
192.168.218.95
```
- **Hostname:** 
- **OS:** Linux


---

## 🔍 Nmap Scans

### Full TCP Scan
```q
┌──(root㉿kali)-[/home/kali/Desktop]
└─# nmap -p- --min-rate 10000 -sCV 192.168.218.95
Starting Nmap 7.95 ( https://nmap.org ) at 2025-04-20 18:17 BST
Nmap scan report for 192.168.218.95
Host is up (0.034s latency).
Not shown: 65532 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 3.0.3
22/tcp open  ssh     OpenSSH 7.9p1 Debian 10+deb10u2 (protocol 2.0)
| ssh-hostkey:
|   2048 fe:cd:90:19:74:91:ae:f5:64:a8:a5:e8:6f:6e:ef:7e (RSA)
|   256 81:32:93:bd:ed:9b:e7:98:af:25:06:79:5f:de:91:5d (ECDSA)
|_  256 dd:72:74:5d:4d:2d:a3:62:3e:81:af:09:51:e0:14:4a (ED25519)
80/tcp open  http    Apache httpd 2.4.38 ((Debian))
|_http-server-header: Apache/2.4.38 (Debian)
|_http-title: Pwned....!!
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 18.72 seconds
```

### Service Detection
```
nmap -sCV -p <ports> -oN service-scan.txt <IP>
```

---

## 📌 Open Ports

| Port | Service | Version                                        | Notes |
| ---- | ------- | ---------------------------------------------- | ----- |
| 21   | ftp     | vsftpd 3.0.3                                   |       |
| 22   | ssh     | OpenSSH 7.9p1 Debian 10+deb10u2 (protocol 2.0) |       |
| 80   | http    | Apache httpd 2.4.38                            |       |

---

## 🧪 Service Enumeration

### FTP (21)
- **Anonymous Login: 
```
```
- **Banner: 
- **Notes: 
```
```
- **Commands Tried:
```
```
---

### SSH (22)
- **Banner: 
- **Notes: 
- **Credentials Tried:
```
```

---

# HTTP (80, 8080, etc.)

## 1️⃣ Initial Access

- [x] Access the target over both `http://` and `https://`
- [x] Check standard ports (80, 443) and **non-standard ports**
- [x] Observe redirections (HTTP → HTTPS, custom ports, etc.)

---

## 2️⃣ Page Source & JavaScript Inspection

```

        A last note from Attacker :)

                   I am Annlynn. I am the hacker hacked your server with your employees but they don't know how i used them. 
                   Now they worry about this. Before finding me investigate your employees first. (LOL) then find me Boomers XD..!!****

I forgot to add this on last note
     You are pretty smart as i thought 
     so here i left it for you 
     She sings very well. l loved it
```
- [x] View page source
  - [x] Look for HTML comments, credentials, tokens, secrets
  - [x] Identify linked or embedded JavaScript files
- [x] Analyze JavaScript
  - [x] Deobfuscate if needed (use `de4js`, ChatGPT, etc.)
  - [x] Extract API endpoints, logic, hardcoded secrets
- [x] Identify backend tech (PHP, ASP.NET, Flask, Node.js, etc.)

**hidden_text/secret.dic
```
/hacked
/vanakam_nanba
/hackerman.gif 
/facebook
/whatsapp
/instagram
/pwned
/pwned.com
/pubg 
/cod
/fortnite
/youtube
/kali.org
/hacked.vuln
/users.vuln
/passwd.vuln
/pwned.vuln
/backup.vuln
/.ssh
/root
/home

```

---

## 3️⃣ HTTP Headers Analysis

- [ ] Use:
  ```bash
  curl -I http(s)://target
  ```
- [ ] Review headers:
  - [ ] `Server`
  - [ ] `X-Powered-By`
  - [ ] `Set-Cookie`
  - [ ] `Location`
  - [ ] Custom headers or leak indicators

---

## 4️⃣ Technology Fingerprinting

- [ ] Use tools like:
  - [ ] **Wappalyzer** (browser extension)
  - [ ] **BuiltWith**
  - [ ] `whatweb`
- [ ] Identify:
  - [ ] Web server (Apache, Nginx, etc.)
  - [ ] Backend language/framework
  - [ ] CMS/platform (WordPress, Drupal, etc.)
  - [ ] JS libraries (React, Angular, Vue, etc.)

---

## 5️⃣ Application Language Detection (For Brute-Forcing)

- [ ] Confirm backend tech/language:
  - [ ] PHP / Python / Node.js / Java / ASP.NET / Ruby
- [ ] Use knowledge to guide brute-force strategy:
  - [ ] Adjust file/directory wordlists
  - [ ] Use tech-specific tools (e.g., `wpscan`, `droopescan`)

---

## 6️⃣ Manual Browsing & Content Discovery

- [ ] Click **every link, button, and page**
- [ ] Discover hidden or undocumented features
- [ ] Watch XHR / JS-triggered content in DevTools

---

## 7️⃣ Burp Suite Traffic Interception

- [ ] Intercept all traffic
  - [ ] Analyze request/response pairs
  - [ ] Check headers, cookies, tokens, and method behavior
  - [ ] Replay with different verbs (e.g., `HEAD`, `PUT`)

---

## 8️⃣ Execution After Redirect (EAR)

- [ ] Capture redirections
  - [ ] Check if sensitive content is loaded **before** redirect
  - [ ] Look for preloaded data in early response

---

## 9️⃣ robots.txt & sitemap.xml

- [ ] Check for disallowed/hidden paths:
  ```bash
  curl http://target/robots.txt
  curl http://target/sitemap.xml
  ```

---

## 🔟 Common & Sensitive File Discovery

- [ ] Try accessing common sensitive files:
  - [ ] `/phpinfo.php`, `/test.php`, `/config.php`
  - [ ] `.env`, `.git/config`, `.htaccess`
- [ ] Use tools like:
  ```bash
  gobuster dir -u http://target -w wordlist.txt
  ffuf -u http://target/FUZZ -w wordlist.txt
  ```

---

## 1️⃣1️⃣ Version Disclosure

- [ ] Check for version leaks in:
  - [ ] `/version`, `/info.php`, `/readme.html`
  - [ ] JavaScript/CSS file paths
  - [ ] HTTP headers

---

## 1️⃣2️⃣ Form & Input Handling

- [ ] Test all form inputs:
  - [ ] Reflected input, unsanitized values
  - [ ] JS validation bypass
- [ ] File upload testing:
  - [ ] Bypass restrictions with `.php`, `.jpg.php`, `.pHp`, etc.
  - [ ] Look for execution or storage in public paths

---

## 1️⃣3️⃣ API Enumeration

- [ ] Look for API clues in:
  - [ ] JavaScript files
  - [ ] Swagger or `/api-docs`
  - [ ] `/graphql` endpoint
- [ ] Use Postman/Burp to test API requests

---

## 1️⃣4️⃣ Authentication Testing

- [ ] Try **default credentials** (admin/admin, root/toor, etc.)
- [ ] Look for authentication bypass via:
  - [ ] NoSQL Injection
    ```json
    {"user": "admin", "pass": {"$ne": null}}
    ```
  - [ ] JWT tampering (change alg to `none`)
  - [ ] Password reset flaws

---

## 1️⃣5️⃣ Functionality Enumeration

- [ ] Analyze app logic:
  - [ ] Click all buttons, tabs, and hidden options
  - [ ] Observe XHR/fetch requests
  - [ ] Check behavior based on user role, session state

---

## 1️⃣6️⃣ Data Size and Logic Testing

- [ ] Input fuzzing with:
  - [ ] Large payloads
  - [ ] Null, empty, encoded, unicode, special chars
- [ ] Observe changes in:
  - [ ] Status codes
  - [ ] Response sizes
  - [ ] Processing time

---

## 1️⃣7️⃣ Tools Used

- [ ] `curl`
- [ ] `Burp Suite`
- [ ] `Postman`
- [ ] `Wappalyzer`
- [ ] `BuiltWith`
- [ ] `gobuster`, `ffuf`, `feroxbuster`
- [ ] `whatweb`
- [ ] Tech-specific tools:
  - [ ] `wpscan` (WordPress)
  - [ ] `droopescan` (Drupal)
  - [ ] `nuclei`


---
# Brute-force

```
/icons/               (Status: 403) [Size: 279]
/nothing/             (Status: 200) [Size: 947]
/server-status/       (Status: 403) [Size: 279]
/hidden_text/         (Status: 200) [Size: 954]

[18:26:07] 200 -   61B  - /robots.txt 

```


---

# Other Ports
- Port:
- Protocol:
- Service:
- Notes:

---

## 👤 Users

```
```

---

## 🔐 Passwords

```
```

---

## 🗂️ Files / Downloads

- File: 
- Source Port/Service: 
- Analysis:

---

## 🧭 Next Steps

- [ ] 
- [ ] 
- [ ] 
