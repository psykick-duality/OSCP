## Telnet (Port 23)

**WARNING: Telnet is inherently insecure because it transmits data in plaintext. Avoid using it whenever possible. Use SSH instead.**

### Enumeration

*   **Banner Grabbing:**
    *   `nc -vn <IP> 23` - Connect to the Telnet port and observe the banner.  A banner reveals the Telnet server version and sometimes the underlying operating system.
    *   `telnet <IP>` -  Basic Telnet connection.

### Default Credentials

*   Telnet often uses default credentials. Try these common combinations:
    *   `root / root`
    *   `admin / admin`
    *   `user / password`
    *   `(blank) / (blank)`
    *   Consult default credential lists (e.g., SecLists):  [https://github.com/danielmiessler/SecLists/blob/master/Passwords/Default-Credentials/telnet-betterdefaultpasslist.txt](https://github.com/danielmiessler/SecLists/blob/master/Passwords/Default-Credentials/telnet-betterdefaultpasslist.txt)

### Exploitation

*   **Default Credentials:** If successful, you gain direct command-line access to the system.
*   **Command Injection:**  If the Telnet server is part of a poorly written application, you *might* find command injection vulnerabilities.  This is rare.  Analyze any input fields or prompts carefully.
*   **Denial of Service (DoS):** Telnet servers are often vulnerable to basic DoS attacks due to resource exhaustion.

### Post-Exploitation

*   **Privilege Escalation:** Once connected, try to escalate your privileges to `root` or administrator.  Common techniques include:
    *   Exploiting kernel vulnerabilities.
    *   Exploiting SUID/SGID binaries.
    *   Abusing misconfigured services.
    *   Exploiting weak file permissions.

*   **Information Gathering:** Gather information about the system:
    *   `uname -a` (kernel version)
    *   `id` (user ID and groups)
    *   `ifconfig` or `ip addr` (network interfaces)
    *   `ps aux` (running processes)
    *   `cat /etc/passwd` (user accounts - if accessible)
    *   `cat /etc/shadow` (password hashes - if accessible, extremely valuable!)
    *   `find / -perm -4000 -ls` (SUID binaries)
    *   `find / -perm -2000 -ls` (SGID binaries)

*   **Persistence:** Establish persistence to maintain access:
    *   Add a new user account with `root` privileges.
    *   Create a backdoor (e.g., a reverse shell).
    *   Modify system startup scripts.
    *   Install an SSH server (if not already present and if you have the means to do so).  **Important:** Secure the SSH server properly!

### Security Considerations (on the rare occasions you *must* use Telnet)

*   **NEVER use Telnet over a public network.**
*   **If possible, use SSH instead.**  SSH provides encryption and authentication.
*   **Restrict Telnet access:**  Limit access to specific IP addresses or networks using firewall rules.
*   **Monitor Telnet traffic:** Use network monitoring tools to detect suspicious activity.
*   **Disable Telnet if not needed.**

### Nmap Scripts

*   `nmap -sV -p 23 <IP>` - Service version detection.
*   `nmap --script telnet-* -p 23 <IP>` - Run Telnet-specific scripts.

