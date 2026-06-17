# Vulnerability Identification & Exploitation Checklist

## Vulnerability Identification & Research
- [ ] **Analyze Findings**
  - Review results from enumeration to identify potential vulnerabilities.
- [ ] **Research CVEs**
  - Search for exploits and proof-of-concept (PoC) code for identified vulnerabilities.
  - **Resources:**
    - [Exploit-DB](https://www.exploit-db.com/)
    - Google Search
    - [National Vulnerability Database (NVD)](https://nvd.nist.gov/)
- [ ] **Understand Exploit Requirements**
  - Determine if the exploit requires:
    - Authentication
    - Specific user roles
    - Other conditions or prerequisites

---

## Exploiting Unrestricted File Upload
- [ ] Use upload functionality to upload malicious files (e.g., web shells, reverse shells) if there are no file type validations or restrictions.

---

## Chaining Multiple Vulnerabilities
- [ ] Combine multiple vulnerabilities for successful exploitation.
  - Example: Use SQL injection to obtain credentials, then exploit a file upload vulnerability with the obtained credentials.

---

## Exploiting Backup/Restore Functionalities
- [ ] Abuse backup and restore features to:
  - Access sensitive files
  - Execute commands

---

## Bypassing File Upload Restrictions
- [ ] **Manipulating Magic Bytes**
  - Append magic bytes of allowed file types to a malicious file to bypass validation.
- [ ] **Exploiting Filename Manipulation**
  - Append malicious extensions to bypass filters (e.g., `shell.php.jpg`).
- [ ] **Using Unicode Characters**
  - Exploit encoding differences to bypass filters (e.g., using Unicode characters for dots).

---

## Exploit Modification & Execution

### 1. Modify Exploit Code (If Needed)
- [ ] Adjust exploit code to match the target environment:
  - IP address
  - Listening port
  - File paths

### 2. Select Suitable Payload
- [ ] Choose an appropriate payload based on the vulnerability and desired outcome:
  - Reverse shell
  - Command execution
- **Tools:**
  - Payload Generation:
    - [Metasploit (msfvenom)](https://www.metasploit.com/)
    - [revshells.com](https://revshells.com/)
    - [pentestmonkey.net](http://pentestmonkey.net/)

### 3. Execute Exploit
- [ ] Launch the modified exploit, ensuring all necessary conditions are met.

### 4. Verify Success
- [ ] Confirm exploit execution:
  - Check for reverse shell connection
  - Validate command output


### Github
