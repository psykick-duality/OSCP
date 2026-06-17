**Nmap Output:** 
    * Carefully analyze the Nmap output for service names and versions. 
* **Manual Service Verification:**
    * Access services manually (e.g., browse websites, connect to FTP) to verify Nmap's identification. 

```plaintext
autorecon [IP]
```

### RustScan
```
rustscan -a [IP] -b 500 --ulimit 5000 -r 1-65535 -- -oG rustscan_grepable.txt
```
### All ports

```
nmap -p- --min-rate 10000 -sCV [IP]
```


```
nmap -p 445 --script "smb-vuln-*" -Pn <IP>
```

### TCP

```
nmap -p- -T4 --min-rate=1000 [IP]
```

### UDP

```
nmap -sU -p- --min-rate=1000 -T4 [IP]
```

### SNMP 

```
nmap -sU -p 161 --script snmp-brute [IP]
```

### SMB

```
nmap -p 139,445 -sC -sV [IP]
```

