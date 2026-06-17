
## Local IP
```
192.168.45.226
```

## 🧭 Target Information

- **IP Address:**
```
192.168.233.211
```
- **Hostname:** 
- **OS:** 
- **Date:** 

---

## 🔍 Nmap Scans

### Full TCP Scan
```q
┌──(root㉿kali)-[/home/kali/Desktop]
└─# nmap -p- --min-rate 10000 -sCV 192.168.233.211
Starting Nmap 7.95 ( https://nmap.org ) at 2025-04-26 11:24 BST
Nmap scan report for 192.168.233.211
Host is up (0.032s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   2048 20:d1:ed:84:cc:68:a5:a7:86:f0:da:b8:92:3f:d9:67 (RSA)
|   256 78:89:b3:a2:75:12:76:92:2a:f9:8d:27:c1:08:a7:b9 (ECDSA)
|_  256 b8:f4:d6:61:cf:16:90:c5:07:18:99:b0:7c:70:fd:c0 (ED25519)
80/tcp open  http    Apache httpd 2.4.29 ((Ubuntu))
|_http-title: Apache2 Ubuntu Default Page: It works
|_http-server-header: Apache/2.4.29 (Ubuntu)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 18.56 seconds
```

### Service Detection
```
nmap -sCV -p <ports> -oN service-scan.txt <IP>
```

---

## 📌 Open Ports

| Port | Service      | Version | Notes |
| ---- | ------------ | ------- | ----- |
| 22   | SSH          |         |       |
| 80   | Apache httpd |  2.4.29 |       |

---

## 🧪 Service Enumeration
---

### SSH (22)
- Banner: 
- Notes: 
- Credentials Tried:

---

# HTTP (80, 8080, etc.)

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

- [x] Use:
  ```bash
  curl -I http(s)://target
  ```
- [x] Review headers:
  - [x] `Server`
  - [x] `X-Powered-By`
  - [x] `Set-Cookie`
  - [x] `Location`
  - [x] Custom headers or leak indicators

---

## 4️⃣ Technology Fingerprinting

- [x] Use tools like:
  - [x] **Wappalyzer** (browser extension)
  - [x] **BuiltWith**
  - [x] `whatweb`
- [x] Identify:
  - [x] Web server (Apache, Nginx, etc.)
  - [x] Backend language/framework
  - [x] CMS/platform (WordPress, Drupal, etc.)
  - [x] JS libraries (React, Angular, Vue, etc.)
```
PhpMyAdmin 4.6.6
Apache 2.4.29
PHP
```
---

## 5️⃣ Application Language Detection (For Brute-Forcing)

- [x] Confirm backend tech/language:
  - [x] PHP / Python / Node.js / Java / ASP.NET / Ruby
- [x] Use knowledge to guide brute-force strategy:
  - [x] Adjust file/directory wordlists
  - [x] Use tech-specific tools (e.g., `wpscan`, `droopescan`)

---

## 6️⃣ Manual Browsing & Content Discovery

- [x] Click **every link, button, and page**
- [x] Discover hidden or undocumented features
- [x] Watch XHR / JS-triggered content in DevTools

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


----

## 👤 Users

```
fauzantrif11
{
	"name": "Shards: Arctic Fox",
	"author": "Fauzan Tripath",
	"copyright": "Â© Copyright 2018 â€” DesignRevision"
}
{
  "id": "id-id",
  "locale": "id",
  "lang": "Bahasa Indonesia",
  "lang_short": "Bahasa Indonesia",
  "author": "Tripath Projects",
  "author_website": "http://fauzantrif.wordpress.com/",
  "author_email": "fauzantrif@gmail.com"
}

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


# Js Files

```
function showNotif(text,type,icon){
	if(icon === undefined) icon = 'notifications';
	if(type === undefined) type = 'primary';
	$.notify({
        icon: '',
        message: text
    }, {
        type: type,
        timer: 2000,
		    delay: 2000,
        placement: {
            from: 'top',
            align: 'right'
        },
        animate: {
          enter: 'animated fadeInRight',
          exit: 'animated fadeOutRight'
        }
    });
}

var readyVote = true;
function mulaiVote(){
  if(readyVote == false){
    showNotif(localize['alert_access_code_validating'],"warning","warning");
    return false;
  }
  var no_induk = $('#no_induk').val();
  if(no_induk.length < 5){
    $('#no_induk').focus();
    return false;
  }
  readyVote = false;
	$('#no_induk, #btn_pilih').prop("disabled", true);
  var sending = $.post("./admin/ajax/pemilihan.php",
  {
    step: "start",
    kode_akses: no_induk
  });
  sending.fail(function(){
    showNotif(localize['alert_system_error'],'danger','error');
    readyVote = true;
		$('#no_induk, #btn_pilih').prop("disabled", false);
  });
  sending.done(function(data){
    var output = JSON.parse(data);
    switch(output['code']){
      case "403":
        showNotif(output['error'],'danger');
				$('#no_induk, #btn_pilih').prop("disabled", false);
        $('#no_induk').focus();
      break;
      case "200":
        showNotif(localize['alert_access_code_success'],'success');
        setTimeout(function(){
          top.location = './pemilihan.php?_loggedin';
        },1000);
      break;
    }
    readyVote = true;
  });
}
function updateSelectedCandidate(){
  var selectedCount = $(".card.animated.selected").length;
  $("#count-selected").text(selectedCount);
}
```


/usr/bin/gettext.sh                                                                                           
/usr/bin/amuFormat.sh


