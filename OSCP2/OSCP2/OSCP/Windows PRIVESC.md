
## **Checklists**
- [ ] **Swiss Key Repo**
- [ ] **Winpeas (even with admin)/ PrivEscChk.ps1**
- [ ] **BloodHound (Check Object Information RBCD)**
- [ ] **Manual Enumeration**
- [ ] **Ligolo Forwarding (Alt: Add SSH keys)**
- [ ] **Password Reuse (zip, users etc , any)**
- [ ] **Whoami/Priv -- Sudo -l**
- [ ] **Check for other WebPorts running service, sql etc**
- [ ] **ls -lsaht(hidden Files)** 
- [ ] **Pspy**
- [ ] **Home Directories owned by you (Can replace and run)**
- [ ] **SymLink**
- [ ] **PowerUP, SharpUP, Seatbelt, AccessChk, SharpGPOAbuse**
- [ ] **Use DNSpy for checking Binary Files**


## 1️⃣ Local Privilege Escalation (from foothold → SYSTEM)

These are about escalating **on a single Windows box** once you get a user shell.  
Common for OSCP footholds → SYSTEM → dump creds → move laterally.

* **Service Misconfigurations**
    
    * Weak service permissions (`sc qc`, `accesschk.exe`)
        
    * Unquoted service paths (inject malicious exe in writable path)
        
    * Service DLL hijacking
        
* **Registry Permissions**
    
    * Writable `HKLM\SYSTEM\CurrentControlSet\Services\…`
        
    * Auto-run entries
        
* **AlwaysInstallElevated**
    
    * `reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer`
        
* **Token Impersonation**
    
    * SeImpersonatePrivilege (Juicy Potato / PrintSpoofer / RoguePotato)
        
* **Scheduled Tasks / Startup Items**
    
    * Weak file permissions → replace executable
        
* **DLL Hijacking**
    
    * Hijack DLL in PATH searched by privileged program
        
* **Kernel Exploits**
    
    * If lab machine unpatched (MS16-032, PrintNightmare, etc.)
        
* **SeBackupPrivilege**
    
    * Dump SAM/NTDS with backup privileges
        

* * *

## 2️⃣ Credential Access (needed for lateral movement)

After SYSTEM, extract creds from memory or disk.  
Key for **AD escalation** in OSCP.

* **LSASS Dumping**
    
    * `procdump.exe -ma lsass.exe lsass.dmp`
        
    * Mimikatz → `sekurlsa::logonpasswords`
        
* **SAM / SYSTEM Hive Dump**
    
    * Copy registry hives + parse with `secretsdump.py`
        
* **NTDS.dit Dump**
    
    * Via Volume Shadow Copy or `secretsdump.py`
        
* **Mimikatz Modules**
    
    * `lsadump::sam`
        
    * `lsadump::secrets`
        
    * `lsadump::dcsync`
        
* **Browser / App creds**
    
    * Seatbelt / SharpChrome to dump saved passwords
        

* * *

## 3️⃣ Lateral Movement (move across domain)

How to reuse creds/hashes/tickets to pivot to other systems.

* **Pass-the-Hash (PtH)**
    
    * Use NTLM hash with Impacket (`psexec.py`, `wmiexec.py`, `smbexec.py`)
        
* **Pass-the-Ticket (PtT)**
    
    * Inject Kerberos TGT/TGS with Mimikatz → `kerberos::ptt`
        
* **Overpass-the-Hash**
    
    * NTLM hash → Kerberos TGT → lateral via Rubeus
        
* **Remote Execution Methods**
    
    * SMB/Impacket (`psexec.py`, `wmiexec.py`, `smbexec.py`)
        
    * WinRM (`evil-winrm`)
        
    * WMI (`wmic /node:<IP> process call create`)
        
    * Scheduled Tasks (`schtasks /create /S <IP>`)
        
* **PsExec Clone (Sysinternals)**
    
    * Sometimes PsExec.exe works directly if SMB accessible
        
* **Remote PowerShell**
    
    * `Enter-PSSession -ComputerName <target>`
        

* * *

## 4️⃣ Kerberos Abuse (ticket-based attacks)

OSCP loves to include **Kerberoasting** and **AS-REP Roasting**.

* **Kerberoasting**
    
    * Request TGS for SPN accounts, crack with hashcat
        
    * Tools: `GetUserSPNs.py`, `Rubeus kerberoast`
        
* **AS-REP Roasting**
    
    * Request AS-REP for users with no pre-auth, crack offline
        
    * Tools: `GetNPUsers.py`, `Rubeus asreproast`
        
* **Silver Ticket**
    
    * Forge TGS for service (using service account hash)
        
* **Golden Ticket**
    
    * Forge TGT with KRBTGT hash (ultimate persistence, often overkill for OSCP)
        
* **Overpass-the-Hash**
    
    * Convert NTLM hash → Kerberos ticket (Rubeus `asktgt`)
        

* * *

## 5️⃣ Privilege Escalation in the Domain

Once inside AD, escalating to **Domain Admin** is the win condition.

* **DCSync Attack**
    
    * Simulate DC replication, dump NTLM hashes
        
    * `impacket-secretsdump` / `mimikatz lsadump::dcsync`
        
* **Dump NTDS.dit**
    
    * Copy database + SYSTEM hive → extract all domain creds
        
* **Delegation Abuse**
    
    * Unconstrained Delegation
        
    * Constrained Delegation (s4u2self)
        
    * Resource-Based Constrained Delegation (RBCD)
        
* **Privileged Group Membership**
    
    * Check nested groups → see if compromised user has hidden DA rights
        
* **AdminSDHolder Abuse**
    
    * Modify ACL to grant persistence
        
* **SeBackupPrivilege (Domain Controllers)**
    
    * Dump sensitive files from DC
        

* * *

## 6️⃣ Persistence Techniques (light OSCP use)

Not heavily tested, but useful if you need re-entry after DA compromise.

* **Golden Ticket / Silver Ticket**
    
* **SID History Injection**
    
* **AdminSDHolder GPO Abuse**
    
* **Startup/Logon Scripts in SYSVOL**
    
* **Skeleton Key (patch LSASS with master password)**
    

* * *

## 7️⃣ Key Toolset for OSCP Windows AD

* **Linux Side**
    
    * Impacket suite (`psexec.py`, `wmiexec.py`, `GetNPUsers.py`, `GetUserSPNs.py`, `secretsdump.py`)
        
    * CrackMapExec (CME)
        
    * BloodHound + SharpHound
        
* **Windows Side**
    
    * Mimikatz
        
    * Rubeus
        
    * PowerView
        
    * Seatbelt
        
    * Evil-WinRM
        
    * SharpHound
        

* * *