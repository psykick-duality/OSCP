
## Local IP
```
192.168.45.208
```

## 🧭 Target Information

- **IP Address:**
```
192.168.233.209
```
- **Hostname:** 
- **OS:** 
- **Date:** 

---

## 🔍 Nmap Scans

### Full TCP Scan
```q
┌──(root㉿kali)-[/home/kali/Desktop]
└─# nmap -p- --min-rate 10000 -sCV 192.168.233.209
Starting Nmap 7.95 ( https://nmap.org ) at 2025-04-24 17:57 BST
Nmap scan report for 192.168.233.209
Host is up (0.037s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE    SERVICE VERSION
22/tcp filtered ssh
80/tcp open     http    Apache httpd 2.4.38 ((Debian))
|_http-title: Example.com - Staff Details - Welcome
|_http-server-header: Apache/2.4.38 (Debian)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 18.79 seconds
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
- Anonymous Login: 
- Banner: 
- Notes: 
- Commands Tried:

---

### SSH (22)
- Banner: 
- Notes: 
- Credentials Tried:

---

### HTTP (80, 8080, etc.)
- Title: 
- Tech Stack: 
- Tools Used:
    - `gobuster`
    - `whatweb`
    - `nikto`
- Interesting Paths:
    - 
    - 
- Notes:

---

### SMB (139/445)
- Shares:
- Access:
- Enum Commands:
    - `smbclient`
    - `enum4linux`
    - `smbmap`
- Notes:

---

### MySQL (3306)
- Version:
- Notes:
- Auth Attempts:

---

### Other Ports
- Port:
- Protocol:
- Service:
- Notes:

---

## 👤 Users

```
marym
julied
fredf
barneyr
tomc
jerrym
wilmaf
bettyr
chandlerb
joeyt
rachelg
rossg
monicag
phoebeb
scoots
janitor
janitor2
```

---

## 🔐 Passwords

```
3kfs86sfd
468sfdfsd2
4sfd87sfd1
RocksOff
TC&TheBoyz
B8m#48sd
Pebbles
BamBam01
UrAG0D!
Passw0rd
yN72#dsd
ILoveRachel
3248dsds7s
smellycats
YR3BVxxxw87
Ilovepeepee
Hawaii-Five-0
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


```
ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: julied:468sfdfsd2<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: fredf:4sfd87sfd1<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: barneyr:RocksOff<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: tomc:TC&TheBoyz<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: jerrym:B8m#48sd<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: wilmaf:Pebbles<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: bettyr:BamBam01<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: chandlerb:UrAG0D!<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: joeyt:Passw0rd<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: rachelg:yN72#dsd<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: rossg:ILoveRachel<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: monicag:3248dsds7s<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: phoebeb:smellycats<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: scoots:YR3BVxxxw87<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: janitor:Ilovepeepee<br/><br/>ID: 1<br/>Name: 2 3<br/>Position: 4<br />Phone No: 5<br />Email: janitor2:Hawaii-Five-0<br/><br/>					
					<br /><br />
```