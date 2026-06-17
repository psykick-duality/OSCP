
## FTP (Port 21)

### Enumeration

*   **Banner Grabbing:**
    *   `nc -vn <IP> 21` - Simple connection to see the initial banner.
    *   `openssl s_client -connect <IP>:21 -starttls ftp` - Attempt to initiate TLS and grab the certificate (if any).
    *   **StartTLS Connection:**  Allows encrypting the session after initial connection (useful when the target is attempting to make you not send authentication in the clear.)
        *   ```bash
            lftp
            lftp :~> set ftp:ssl-force true
            lftp :~> set ssl:verify-certificate no
            lftp :~> connect <IP>
            lftp <IP>:~> login username Password
            ```
*   **Nmap:**
    *   `sudo nmap -sV -p21 -sC -A <IP>` - Comprehensive scan including service version detection, default scripts, and OS detection.
*   **FTP Commands for Information Gathering:**
    *   `HELP` -  Lists supported commands.
    *   `FEAT` - Lists supported features (e.g., `AUTH TLS`, `UTF8`, `MLST`).
    *   `STAT` -  Provides information about the FTP server (version, configuration, status).

### Anonymous Login

*   **Attempt Anonymous Login:**
    *   `ftp <IP>`
    *   `anonymous` (username)
    *   `anonymous` (password)
    *   `ls -a` (list all files, including hidden)
    *   `binary` (set binary transfer mode)
    *   `ascii` (set ASCII transfer mode)
    *   `bye` (exit)
*   **Browser Connection:**
    *   `ftp://anonymous:anonymous@<IP>`



## Passive mode
```
passive off
```
### Brute Force

*   Use a password list for default FTP credentials:  [https://github.com/danielmiessler/SecLists/blob/master/Passwords/Default-Credentials/ftp-betterdefaultpasslist.txt](https://github.com/danielmiessler/SecLists/blob/master/Passwords/Default-Credentials/ftp-betterdefaultpasslist.txt)

### Automated Enumeration with Nmap

*   `nmap --script ftp-* -p 21 <IP>` -  Runs FTP-specific Nmap scripts (anonymous login, bounce, etc.).

### Downloading Files

*   `wget -m ftp://anonymous:anonymous@<IP>` - Download all files recursively.
*   `wget -m --no-passive ftp://anonymous:anonymous@<IP>` -  Download all files recursively, disabling passive mode.
*   `wget -r --user="USERNAME" --password="PASSWORD" ftp://server.com/` - Download with custom credentials.

### Useful FTP Commands

*   `USER username` - Specify username.
*   `PASS password` - Specify password.
*   `HELP` - Get help.
*   `PORT 127,0,0,1,0,80` -  Request server connects to 127.0.0.1 on port 80 (FTP Bounce attack potential).  5th char is always zero and the 6th represents the port.  Example is port 80.
*   `EPRT |2|127.0.0.1|80|` -  Similar to `PORT`, supports IPv6.
*   `LIST` - List files in current directory.
*   `LIST -R` - List files recursively.
*   `APPE /path/something.txt` - Append data to the specified file.
*   `STOR /path/something.txt` - Store data in the specified file (overwrites).
*   `STOU /path/something.txt` - Store data (only if the file doesn't exist).
*   `RETR /path/to/file` - Retrieve the specified file.
*   `REST 6` - Restart transfer from byte 6.
*   `TYPE i` - Set transfer to binary mode.
*   `PASV` - Enter passive mode.
*   `PUT /tmp/file.txt` - Upload file to the FTP.

### FTP Bounce Attack

*   **Concept:** Abuse the `PORT` command to make the FTP server connect to arbitrary ports on other hosts, effectively using the FTP server as a port scanner or proxy.

*   **Exploitation:**

    1.  Upload a file containing a crafted request (HTTP, FTP, etc.) to the vulnerable server. Pay attention to line endings (0x0d 0x0a)
    2.  Use `REST X` to skip unwanted data in the uploaded file.
    3.  Use `PORT` to connect to the target server and port.
    4.  Use `RETR` to send the crafted request.

    *   **Mitigation:** The connection might be too short.  Try these:
        *   Repeat the crafted request many times.
        *   Fill the request with junk data or null characters.

*   **URL Encoding trick:** If a web application sends user data directly to a FTP server:
    *   Use double URL encoding (`%250d%250a`) to inject arbitrary FTP commands.

### Filezilla Server Vulnerability

*   FileZilla's administrative service (port 14147) may be accessible.  If tunneled, try connecting with a blank password to create new users.

### Config Files

*   `ftpusers`
*   `ftp.conf`
*   `proftpd.conf`
*   `vsftpd.conf`

### Post-Exploitation (vsftpd.conf Example)

*   The default `vsftpd.conf` file (usually in `/etc/vsftpd.conf`) can reveal configuration flaws:

    *   `anonymous_enable=YES` - Enables anonymous login.
    *   `anon_upload_enable=YES` - Allows anonymous uploads.
    *   `anon_mkdir_write_enable=YES` - Allows anonymous to create directories.
    *   `anon_root=/home/username/ftp` - Anonymous user's root directory.
    *   `chown_uploads=YES` - Change ownership of anonymously uploaded files.
    *   `chown_username=username` - User who takes ownership of anonymous uploads.
    *   `local_enable=YES` -  Allows local system users to login.
    *   `no_anon_password=YES` - Disables password prompt for anonymous login.
    *   `write_enable=YES` - Enables write commands (STOR, DELE, etc.).