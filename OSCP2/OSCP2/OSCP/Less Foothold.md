## Web Application Files
- [ ] **Check HTTP Server Details**  
  - Review HTTP headers.
  - Identify server type and version.
- [ ] **Inspect Source Code and robots.txt**  
  - Analyze source code for comments or sensitive information.
  - Review `robots.txt` for disallowed paths or sensitive directories.
- [ ] **Download Files and Check for Vulnerabilities**  
  - **IDOR (Insecure Direct Object References)**: Test for direct access to objects without authorization checks.
  - **Configuration Files**: Look for hardcoded passwords or sensitive settings.
  - **Sensitive Information**: Search for information in:
    - `.bash_history`
    - `.env` files
    - `/var/mail/` directory.
  - **Temporary Files**: Investigate `/dev/shm` and `/tmp` for leftover or temporary files.

---

## Configuration and Credential Hunting
- [ ] **Check CRM Configuration Files and Their Locations**  
  - Identify and review configuration files for customer relationship management systems.
- [ ] **Hunt for Passwords**  
  - Search mail files and configuration files for hardcoded passwords.
  - Review environmental variables (`.env`) for sensitive information.
- [ ] **Example SQL Server Credential Testing**  
  - Use example credentials to test database access:
    ```bash
    mysql -h localhost -u lewis -p'P4ntherg0t1n5r3c0n##'
    ```
```
mysql -u floris -p'mYsQ!P4ssw0rd$yea!' -h localhost
```
- [ ] **Test Passwords for Access**  
  - Try recovered passwords for:
    - SSH login.
    - Database accounts.
- [ ] Check SQL database file, or passwords
		For sqlite3 dbname.db

### Analysing Password Dumps

- [ ] Password Dumps
- [ ] Config Files(Based on web server)
- [ ] Desktop Files
- [ ] /var/www check (Application Files)
- [ ] 