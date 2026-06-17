
**Use Machine Name, username, password, directory, hosts etc
## 🏠 **Local Info**
- [ ] **Local IP**:
  ```r
 10.10.15.252
  ```

---
```
S@Ss!K@*t13
```

```
Tikkycoll_431012284
```
## 🧭 **Target Information**
- [ ] **IP Address**
```bash
10.129.229.17
```
- [ ] **Hostname**: 
- [ ] **OS**: 
- [ ] **Date**: 

---

## 🔍 **Nmap Scans**
- [ ] **Full Scan**:
  ```bash
Starting Nmap 7.95 ( https://nmap.org ) at 2026-04-19 09:25 BST
Nmap scan report for 10.129.229.17
Host is up (0.029s latency).
Not shown: 65527 filtered tcp ports (no-response)
PORT     STATE SERVICE       VERSION
53/tcp   open  domain        Simple DNS Plus
88/tcp   open  kerberos-sec  Microsoft Windows Kerberos (server time: 2026-04-19 15:26:17Z)
135/tcp  open  msrpc         Microsoft Windows RPC
389/tcp  open  ldap          Microsoft Windows Active Directory LDAP (Domain: BLACKFIELD.local0., Site: Default-First-Site-Name)
445/tcp  open  microsoft-ds?
593/tcp  open  ncacn_http    Microsoft Windows RPC over HTTP 1.0
3268/tcp open  ldap          Microsoft Windows Active Directory LDAP (Domain: BLACKFIELD.local0., Site: Default-First-Site-Name)
5985/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
Service Info: Host: DC01; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode:
|   3:1:1:
|_    Message signing enabled and required
| smb2-time:
|   date: 2026-04-19T15:26:20
|_  start_date: N/A
|_clock-skew: 7h00m00s

  ```

---
## Users
```
audit2020@blackfield.local
support@blackfield.local
svc_backup@blackfield.local
```

```
audit2020
support
svc_backup
lydericlefebvre
```

```
#00^BlackKnight
```
```
Lydericle@12
```