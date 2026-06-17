
## Local IP
```
192.168.45.236
```

## 🧭 Target Information

- **IP Address:**
```
192.168.233.50
```
- **Hostname:** 
- **OS:** 
- **Date:** 

---

## 🔍 Nmap Scans

### Full TCP Scan
```
nmap -p- --min-rate 10000 -oN full-tcp.txt <IP>
```

### Service Detection
```
nmap -sCV -p <ports> -oN service-scan.txt <IP>
```

---

## 📌 Open Ports

| Port | Service | Version | Notes |
|------|---------|---------|-------|
|      |         |         |       |

---

## 🧪 Service Enumeration

### FTP (21)
- **Anonymous Login:  Yes 
- **Banner: 
- **Notes: 
- **Commands Tried: Nothing 

---

### SSH (22)
- Banner: 
- Notes: 
- Credentials Tried:

---

# Web Application Enumeration and Analysis Checklist


> Treat it like a full web app pentest — **click everywhere**, explore everything.

---

## 1️⃣ Initial Access

- [x] Access the target over both `http://` and `https://`
- [x] Check standard ports (80, 443) and **non-standard ports**
- [x] Observe redirections (HTTP → HTTPS, custom ports, etc.)

---

## 2️⃣ Page Source & JavaScript Inspection

- [x] View page source
  - [x] Look for HTML comments, credentials, tokens, secrets
  - [x] Identify linked or embedded JavaScript files
- [x] Analyze JavaScript
  - [x] Deobfuscate if needed (use `de4js`, ChatGPT, etc.)
  - [x] Extract API endpoints, logic, hardcoded secrets
- [x] Identify backend tech (PHP, ASP.NET, Flask, Node.js, etc.)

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

> 🧠 Tip: Combine passive enumeration (headers, source code, meta info) with active attacks (form fuzzing, upload testing, endpoint bruteforce) for full surface coverage.

---

### Other Ports
- Port:
- Protocol:
- Service:
- Notes:

---

## 👤 Users

```
BTRisk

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
