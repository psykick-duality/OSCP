
### Important

- [ ]  Understand CVE's, programming language difference, context difference before attempting



# Shell Upgrade and Exploitation Techniques

#### Shell Upgrade (If Needed)
- [ ] **Check for Python**  
  - Verify Python installation:  
    ```bash
    which python
    which python3
    ```
- [ ] **Spawn TTY Shell (Python)**  
  - Upgrade to a TTY shell:  
    ```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

```
python -c 'import pty; pty.spawn("/bin/bash")'
```
- [ ] **Stabilize Shell**  
  - Using `script`:  
    ```bash
script /dev/null -c bash
    ```
  - Using `stty` and `fg`:  
    ```bash
	Ctrl + Z
	stty raw -echo; fg
    ```
    Press `Enter` twice.

---

## Establish Persistence (If Needed)
- [ ] **Add SSH Key**  
  - Generate an SSH key pair and add the public key to the target's `authorized_keys` file:  
    ```bash
    ssh-keygen -t rsa
    echo "your_public_key" >> ~/.ssh/authorized_keys
    ```

---

## Analyzing Passwords 
- [ ] **Hash Identification**  
  - Identify hash type using tools like `hashid`:  
    ```bash
    hashid hash_to_identify
    ```
- [ ] **Hash Cracking**  
  - Crack password hashes using `hashcat`:  
    ```bash
    echo '62def4866937f08cc13bab43bb14e6f7:5a599ef579066807' > jkrhash.txt
    hashcat -a 0 -m 20 jkrhash.txt /usr/share/wordlists/rockyou.txt
    ```
  - Use `john` for hash cracking.
- [ ] **Password Reuse**  
  - Test discovered passwords for reuse across different services or accounts.

---

## Exploiting File Permission Misconfigurations
- [ ] **World-Writable Files**  
  - Modify files with write permissions for all users.
- [ ] **Group Permissions**  
  - Exploit files writable by a group the current user belongs to.

---

## Bypassing Process Snooping Restrictions
- [ ] **File Descriptors**  
  - Analyze open file descriptors for processes to bypass `hidepid` restrictions:  
    ```bash
    ls -l /proc/<pid>/fd
    ```

---

## Exploiting Configuration Files
- [ ] **Git Configuration Files**  
  - Use the `fsmonitor` option in Git configuration files to trigger commands:  
    ```bash
    git config core.fsmonitor /path/to/command
    ```

---

## Exploiting Insecure Deserialization
- [ ] **Identify Libraries**  
  - Check for libraries like Python's `pickle`, Ruby's `YAML.load`, or NodeJS's `node-serialize`.
- [ ] **Craft Payloads**  
  - Use publicly available payloads or generate your own for deserialization exploits.

---

## Bypassing AppArmor Restrictions
- [ ] **Shebang Exploitation**  
  - Execute scripts with the same shebang as a restricted binary to bypass AppArmor profiles.

---

## Core Dump Analysis
- [ ] **Generate Core Dumps**  
  - Intentionally crash a program reading sensitive files to generate core dumps:  
    ```bash
    gcore <pid>
    ```
- [ ] **Analyze Core Dumps**  
  - Use tools like `strings` or `apport-unpack`:  
    ```bash
    strings core
    apport-unpack core_file output_dir
    ```

---

## SSH Tunneling
- [ ] **Port Forwarding**  
  - Access localhost services on the target machine using SSH tunneling:  
    ```bash
    ssh -L <local_port>:localhost:<remote_port> user@target_host
    ```


SSH key-based authentication for the `strapi` user and access `/home/developer/user.txt` via SSH:

### **Step 1: Create the `.ssh` Directory on the Remote Machine**

1. SSH into the remote machine or access it directly:
    
    bash
    
    CopyEdit
    
    `cd /opt/strapi mkdir .ssh`
    
    This ensures that the `strapi` user has a directory to store SSH keys.

### **Step 2: Generate an SSH Key Pair on Your Local Machine**

2. Run the following command on your local machine:
    
    bash
    
    CopyEdit
    
    `ssh-keygen`
    
3. When prompted, specify a filename to save the key (e.g., `strapi`):
    
    bash
    
    CopyEdit
    
    `Enter file in which to save the key (/root/.ssh/id_rsa): strapi`
    
4. (Optional) Set a passphrase for added security or press **Enter** for no passphrase.
    
5. The key pair will be generated:
    
    vbnet
    
    CopyEdit
    
    `Your identification has been saved in strapi Your public key has been saved in strapi.pub`
    

### **Step 3: Copy the Public Key to the Remote Machine**

6. Copy the contents of `strapi.pub` to `/opt/strapi/.ssh/authorized_keys` on the remote machine:
    
    bash
    
    CopyEdit
    
    `cat strapi.pub >> /opt/strapi/.ssh/authorized_keys`
    

### **Step 4: Set Correct Permissions**

7. Ensure that the permissions are correctly set on the remote machine:
    
    bash
    
    CopyEdit
    
    `chmod 700 /opt/strapi/.ssh chmod 600 /opt/strapi/.ssh/authorized_keys`
    

### **Step 5: Connect to the Remote Machine via SSH**

8. Use SSH to connect as `strapi`:
    
    bash
    
    CopyEdit
    
    `ssh -i strapi strapi@remote-ip`
    
    Replace `remote-ip` with the actual IP address or hostname of the remote machine.

### **Step 6: Read `user.txt`**

9. Once logged in, read the `user.txt` file located at `/home/developer/user.txt`:
    
    bash
    
    CopyEdit
    
    `cat /home/developer/user.txt`
    

This should give you access to the target file. Let me know if you need any modifications! 🚀