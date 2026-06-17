### 🕵️‍♂️ **How Do We Find SNMP on a Network?**

#### 🔹 With `nmap`:



```bash
sudo nmap -sU --open -p 161 192.168.50.1-254 -oG open-snmp.txt
```

- `-sU` = UDP scan (SNMP runs on UDP)
    
- `--open` = Only show IPs with open SNMP
    
- `-p 161` = Port 161 (SNMP)
    
- `-oG` = Save in grepable format
    

`161/udp open snmp`

That host is **exposing SNMP**.

---

### 🔑 **What's a Community String?**

Think of it like a **password**, but for SNMP. It controls **read access** to MIB data.

Default community strings are often:

- `public` (read-only)
    
- `private` (read-write)
    

If someone hasn’t changed these — **you can read everything**.

---

### 🧨 **Brute-Forcing SNMP Strings with `onesixtyone`**



```bash
onesixtyone -c community -i ips
```

- `-c` = file with guessed community strings (like `public`, `private`, `manager`)
    
- `-i` = file with IP addresses
    

If a match is found, you'll get a response like:

cpp

CopyEdit

`192.168.50.151 [public] Hardware: Intel64 ... Windows Version 6.3`

Boom — you've **accessed the SNMP agent**.

---

### 📂 **Dumping the SNMP MIB with `snmpwalk`**
```bash
snmpwalk -c public -v1 -t 10 192.168.50.151
```

- `-c` = Community string
    
- `-v1` = SNMP version (v1 is common)
    
- `-t 10` = 10-second timeout
    
- `192.168.50.151` = Target IP
    

This command walks the whole MIB tree and reveals sensitive data like:

text

CopyEdit

`"admin@megacorptwo.com" "dc01.megacorptwo.com" Software: Windows Version 6.3 User Accounts, Open Ports, Storage Info...`

---

### 🎯 **Why Is This Important for Pentesting / Red Teaming?**

SNMP enumeration can reveal:

- Internal hostnames and domain structure
    
- Email addresses for phishing
    
- Running services/processes
    
- Software versions (for exploitation)
    
- Logged in users
    
- Shared storage


## **Standard MIB Documentation (RFCs)**

Most useful OIDs are **defined by standards** — especially under `1.3.6.1.2.1`, which is the base for **standard SNMP MIBs** (called **MIB-II**). For example:

- `1.3.6.1.2.1.1` = **System** (sysDescr, sysName, sysContact, etc.)
    
- `1.3.6.1.2.1.25` = **HOST-RESOURCES-MIB**
    
    - `25.4.2.1.2` = Running processes
        
    - `25.6.3.1.2` = Installed software

## 🧪 **Practical SNMP Enumeration Examples**

### 1. **Enumerating Local User Accounts**

```bash
snmpwalk -c public -v1 192.168.50.151 1.3.6.1.4.1.77.1.2.25
```
- OID: `1.3.6.1.4.1.77.1.2.25`
    
- 🎯 Reveals local usernames:
    
    - `Guest`, `krbtgt`, `student`, `Administrator`
        
- ✅ Helps identify user accounts for **brute force** or **privilege escalation**.

### 2. **Enumerating Running Processes**
```
snmpwalk -c public -v1 192.168.50.151 1.3.6.1.2.1.25.4.2.1.2
```

- OID: `1.3.6.1.2.1.25.4.2.1.2`
    
- 🎯 Reveals current processes:
    
    - `smss.exe`, `svchost.exe`, `lsass.exe`, etc.
        
- ✅ May show vulnerable software or **running antivirus**.

### 3. **Enumerating Installed Software**



```
snmpwalk -c public -v1 192.168.50.151 1.3.6.1.2.1.25.6.3.1.2
```

- OID: `1.3.6.1.2.1.25.6.3.1.2`
    
- 🎯 Reveals installed programs:
    
    - `VMware Tools`, `Visual C++ Redistributables`, etc.
        
- ✅ Helps in **vulnerability identification** (e.g., old software).
    

---

### 4. **Enumerating Open TCP Ports**


```bash
snmpwalk -c public -v1 192.168.50.151 1.3.6.1.2.1.6.13.1.3
```

- OID: `1.3.6.1.2.1.6.13.1.3`
    
- 🎯 Lists TCP ports that are **listening**, including:
    
    - `88`, `389`, `445`, `5985`, etc.
        
- ✅ May uncover **locally-bound services** that `nmap` missed (e.g., `127.0.0.1` only).