htb* **Extensions:**  
    * Target common file extensions (`.php`, `.txt`, `.html`, `.bak`, `.zip`, `.log`, `.old`, `.sql`).
* **Default Backup File Locations:**
    * Manually enumerate common backup file locations (e.g., `/backup`, `.bak`, `.old`).




### Directory bruteforcing
```
/usr/share/dirbuster/wordlists/directory-list-lowercase-2.3-small.txt
/usr/share/dirbuster/wordlists/directory-list-lowercase-2.3-medium.txt
/usr/share/wordlists/dirb/big.txt
/usr/share/seclists/Discovery/Web-Content/raft-large-files.txt
```

### General

```
dirsearch -u [IP]
```

### Gobuster

```
sudo gobuster dir -w /usr/share/seclists/Discovery/Web-Content/raft-large-files.txt -u [IP] -t 50 -f -x php,txt,aspx,asp,html
```
```
sudo gobuster dir -w /usr/share/seclists/Discovery/Web-Content/raft-large-directories.txt -u [IP] -t 50 -f -x php,txt,aspx,asp,html
```
```
sudo gobuster dir -w /usr/share/dirbuster/wordlists/directory-list-2.3-medium.txt -u [IP] -t 50 -f -x php,txt,aspx,asp,html
```

### Wfuzz
Directories
```
wfuzz -c -z file,/usr/share/seclists/Discovery/Web-Content/raft-large-directories.txt --hc 404 http://192.168.179.209/FUZZ/
```
```
wfuzz -c -z file,/usr/share/seclists/Discovery/Web-Content/raft-large-files.txt --hc 404 http://192.168.179.209/FUZZ
```

```
wfuzz -c -w httparchive_directories_1m_2024_05_28.txt -u http://[IP]/FUZZ --hc 404 --threads 50
```

##### Wfuzz follow redirect
```
wfuzz -c -w httparchive_directories_1m_2024_05_28.txt -u http://192.168.146.121/wordpress/FUZZ --hc 404 --follow
```

### Subdomain Bruteforce

With ignore 301
```
wfuzz -H "Host: FUZZ.soccer.htb" -w /usr/share/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --hh 30587 --hc 301 [IP]
```

```
wfuzz -H "Host: FUZZ.[Host].htb" -w /usr/share/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --hh 30587 http://[Host].htb
```


 Exclude 302 responses:

```
wfuzz -H "Host: FUZZ.[HOST].htb" -w /usr/share/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --hh 30587 --hc 302 http://[HOST].htb
```

Exclude results with specific response body length:

```
wfuzz -H "Host: FUZZ.[HOST].htb" -w /usr/share/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --hh 30587 --hc 302 --hl 85093 http://[HOST].htb`
```

Use when application is asp,php (Change Accordingly)
```
sudo gobuster dir -w Desktop/directory-list-2.3-medium.txt -u 10.129.184.32 -t 50 -f -x asp,aspx,cs
```

## **Generate Wordlist from Website (cewl)**

💡 **Cewl** scrapes words from a website and creates a wordlist.


```
cewl -w wordlist.txt -d 2 -m 8 http://IP
```

🔹 Extracts words (`-w darktower.txt`), minimum **8 characters** (`-m 8`), depth **2 links** (`-d 2`).

### Bruteforce Ssh,Mysql

```
hydra -L users.txt -P passwords.txt 192.168.1.181 ssh
```

```
hydra -l root -P /usr/share/wordlists/rockyou.txt 192.168.218.88 mysql -v
```




