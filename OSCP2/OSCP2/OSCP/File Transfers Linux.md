

### HTTP(S)
- [ ] **Download Files**  
  - Using `wget`:  
    ```bash
    wget http://example.com/file.txt
    ```
  - Using `curl`:  
    ```bash
    curl -O http://example.com/file.txt
    ```
- [ ] **Upload Files**  
  - Using `curl`:  
    ```bash
    curl -T file.txt http://example.com/upload
    ```

---

### FTP
- [ ] **Connect and Transfer Files**  
  - Using the `ftp` command:  
    ```bash
    ftp example.com
    ```
  - Using a graphical FTP client (e.g., Filezilla).  

---

### SCP (Secure Copy)
- [ ] **Transfer Files Over SSH**  
  - From local to remote:  
    ```bash
    scp file.txt user@remote_host:/path/to/destination
    ```
  - From remote to local:  
    ```bash
    scp user@remote_host:/path/to/file.txt /local/path
    ```

---

### Netcat (nc)
- [ ] **Transfer Files Over a Raw TCP Connection**  
  - **Receiver** (listens for the file):  
    ```bash
    nc -lvp 1234 > received_file.txt
    ```
  - **Sender** (sends the file):  
    ```bash
    nc remote_host 1234 < file_to_send.txt
    ```


