
# 5. Enumerating AWS Cloud Infrastructure

## 5.1 Learning Module Overview
- **Objective**: techniques for reconnaissance and enumeration in AWS cloud environments.
- **Scope**:
  - External: passive discovery of public-facing resources (domains, subdomains, IPs, S3 buckets).
  - Internal: API-based enumeration using AWS CLI (IAM, S3, EC2, etc).
- **Recursion**: enumeration continues after gaining new access to discover further resources.

## 5.2 Public Cloud Labs Context
- Labs run in OffSec Public Cloud environment via internet; not via VPN.
- Labs reset after 10 hrs or inactivity; no persistent state.
- Activities outside module scope or targeting external assets prohibited.

## 5.3 Reconnaissance of Cloud Resources on the Internet

### 5.3.1 DNS & Domain Reconnaissance
- Query authoritative nameservers:
  ```bash
  host -t ns offseclab.io
  ```
  → NS are `awsdns`, indicating AWS Route 53.
- Lookup website IP:
  ```bash
  host www.offseclab.io
  whois <IP> | grep OrgName
  ```
  → EC2 instance on AWS (`amazonaws.com`, OrgName “Amazon Technologies Inc.”).

### 5.3.2 Service‑specific Domains
- Inspect assets via browser dev tools → find S3 image URLs like:
  ```
  s3.amazonaws.com/offseclab-assets-public-xxxxxxxx/…/saphire.jpg
  ```
- Test bucket listing:
  - Public bucket → XML listing visible.
  - Try mutated bucket names (`dev`, `private`) to discover existence but no public listing.

### 5.3.3 Automating DNS & S3 Recon
- Use `dnsenum` for passive subdomain enumeration:
  ```bash
  dnsenum offseclab.io --threads 100
  ```
- Use `cloud-enum`:
  ```bash
  cloud_enum -k offseclab-assets-public-xxxxxxxx --quickscan --disable-azure --disable-gcp
  ```
- Generate custom dictionary and scan:
  ```bash
  for key in public private dev prod …; do echo offseclab-assets-$key-xxxxxxxx; done | tee /tmp/keyfile.txt
  cloud_enum -kf /tmp/keyfile.txt -qs --disable-azure --disable-gcp
  ```

## 5.4 Reconnaissance via CSP API

### 5.4.1 AWS CLI Setup
- Install AWS CLI:
  ```bash
  sudo apt update && sudo apt install -y awscli
  ```
- Configure attacker profile:
  ```bash
  aws configure --profile attacker
  aws --profile attacker sts get-caller-identity
  ```

### 5.4.2 Enumerate Public AMIs and Snapshots
- List AWS-owned public AMIs:
  ```bash
  aws --profile attacker ec2 describe-images --owners amazon --executable-users all
  ```
- Filter for custom AMIs:
  ```bash
  aws --profile attacker ec2 describe-images --executable-users all --filters Name=name,Values=*Offseclab*
  ```
  → reveals `ami-…` owned by target account.
- Similarly, search for public EBS snapshots.

### 5.4.3 Extract Account ID via S3 Bucket/Object
- Public bucket/object name from HTML via:
  ```bash
  curl -s www.offseclab.io | grep -o -P 'offseclab-assets-public-\w{8}'
  ```
- Confirm listing as attacker:
  ```bash
  aws --profile attacker s3 ls <bucket-name>
  ```
- Create new IAM user (`enum`) with no permissions, generate access keys, configure CLI.
- Attach inline policy (`policy-s3-read.json`) using `s3:ResourceAccount` condition to brute‑force account ID digits:
  ```json
  {
    "Version": "2012-10-17",
    "Statement":[
      {
        "Effect":"Allow",
        "Action":["s3:ListBucket","s3:GetObject"],
        "Resource":"*",
        "Condition":{"StringLike":{"s3:ResourceAccount":["1*"]}}
      }
    ]
  }
  ```
- Iterate condition filters (0*, 1*, ... 9*) until listing is permitted.
- Once prefix known, iterate next digits (`10*`, `11*`, etc) to get full account ID.
- Technique generalizes to role-based enumeration tools like `s3-account-search`.

## 5.5 Summary of Section
- External reconnaissance: DNS, subdomains, PTR, service domains (AWS, Azure, GCP), S3 bucket enumeration.
- Internal enumeration: AWS API for AMIs, snapshots, IAM resources.
- Innovative method: brute-forcing `s3:ResourceAccount` via condition to recover account ID.
- Process is repeatable/recursive: discovered IDs and resources guide next enumeration steps.

# 25.3.4 Enumerating IAM Users in Other Accounts

## Summary
This section explores abusing AWS APIs to enumerate IAM identities (users/roles/groups) in a target account when you know the account ID. This is done by crafting policies with cross-account principals and observing AWS error messages to confirm existence.

---

## Core Concepts

- **Cross-account IAM access**: Permissions granted to another AWS account's identity.
- **IAM ARN Format**: `arn:aws:iam::<ACCOUNT_ID>:user/<USERNAME>`
- **Error-based Enumeration**: Relying on AWS error responses to confirm if an identity exists.

---

## Step-by-Step: IAM User Enumeration via S3 Bucket Policy

1. **Create an S3 bucket** (attacker's account):
   ```bash
   aws --profile attacker s3 mb s3://offseclab-dummy-bucket-$RANDOM-$RANDOM-$RANDOM
   ```

2. **Define a policy granting `s3:ListBucket` to a target user**:
   `grant-s3-bucket-read.json`
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AllowUserToListBucket",
         "Effect": "Allow",
         "Principal": {
           "AWS": ["arn:aws:iam::123456789012:user/cloudadmin"]
         },
         "Action": "s3:ListBucket",
         "Resource": "arn:aws:s3:::offseclab-dummy-bucket-<RANDOMIZED-NAME>"
       }
     ]
   }
   ```

3. **Attach the policy**:
   ```bash
   aws --profile attacker s3api put-bucket-policy --bucket <bucket-name> --policy file://grant-s3-bucket-read.json
   ```

4. **If no error → user exists. If `InvalidPrincipal` → user does NOT exist**.

---

## Negative Test (nonexistent user)
Create another policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowUserToListBucket",
      "Effect": "Allow",
      "Principal": {
        "AWS": ["arn:aws:iam::123456789012:user/nonexistant"]
      },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::offseclab-dummy-bucket-<RANDOMIZED-NAME>"
    }
  ]
}
```

Command:
```bash
aws --profile attacker s3api put-bucket-policy --bucket <bucket-name> --policy file://grant-s3-bucket-read-userDoNotExist.json
```

Output:
```
An error occurred (MalformedPolicy) when calling the PutBucketPolicy operation: Invalid principal in policy
```

---

## Technique 2: Enumerating Roles via AssumeRole Trust Policy

- Use tool: **pacu**
- Wordlist:
  ```bash
  echo -n "lab_admin
  security_auditor
  content_creator
  student_access
  lab_builder
  instructor
  network_config
  monitoring_logging
  backup_restore
  content_editor" > /tmp/role-names.txt
  ```

### Install Pacu
```bash
sudo apt update
sudo apt install pacu
```

### Start Pacu
```bash
pacu
> new session: offseclab
> import_keys attacker
```

### List modules
```bash
ls
# Find: iam__enum_roles
```

### Run the module
```bash
run iam__enum_roles --word-list /tmp/role-names.txt --account-id 123456789012
```

### Example output
```
[iam__enum_roles] Found role: arn:aws:iam::123456789012:role/lab_admin
[iam__enum_roles] Successfully assumed role for 1 hour
```

---

## Automation Potential
- This approach can be scripted for both users and roles.
- Commonly used to brute-force internal identity names.
- Can enumerate:
  - `user/username`
  - `role/rolename`
  - `group/groupname`

---

## Defensive Note
- This enumeration technique **does not leave logs in the target account**.
- Errors and actions are recorded **in the attacker's CloudTrail**, not the target’s.

---

## Lab Task
Enumerate roles using prefixes:
- `ruby-lab_admin`
- `saphire-security_auditor`
- `amethyst-content_editor`

→ Find an assumable role

---

## Key Takeaways

- Using AWS's internal validation of principals for existence checking
- Policy crafting as a side-channel information leak
- Abuse of error messages (`MalformedPolicy`, `InvalidPrincipal`)
- Enumeration via `AssumeRole` policies for roles
- Automation with tools like **pacu**


# 26. Attacking AWS Cloud Infrastructure

## Overview
Continuous Integration (CI) and Continuous Delivery (CD) systems are vital to AWS environments. They automate deployments and require access to code, secrets, and cloud infrastructure.

This integration increases the attack surface. A compromised CI/CD system can lead to:
- Privilege escalation
- Secret theft
- Further lateral movement in cloud

### OWASP CI/CD Top 10 Risks
- **CICD-SEC-1**: Insufficient Flow Control Mechanisms
- **CICD-SEC-2**: Inadequate Identity and Access Management
- **CICD-SEC-3**: Dependency Chain Abuse
- **CICD-SEC-4**: Poisoned Pipeline Execution (PPE)
- **CICD-SEC-5**: Insufficient PBAC (Pipeline-Based Access Controls)
- **CICD-SEC-6**: Insufficient Credential Hygiene
- **CICD-SEC-7**: Insecure System Configuration
- **CICD-SEC-8**: Ungoverned 3rd Party Usage (not covered)
- **CICD-SEC-9**: Improper Artifact Integrity Validation
- **CICD-SEC-10**: Insufficient Logging & Visibility (not covered)

---

## Focus Areas in Module

### First Half:
- CICD-SEC-4: PPE
- CICD-SEC-5: PBAC
- CICD-SEC-6: Credential Hygiene

→ Exploiting S3 misconfig → Gain Git credentials → Modify pipeline → Steal secrets.

### Second Half:
- CICD-SEC-3: Dependency Chain Abuse
- CICD-SEC-5: PBAC (again)
- CICD-SEC-7: Misconfig
- CICD-SEC-9: Artifact Tampering

→ Publish malicious package → Run in prod → Lateral move → Jenkins plugin → Steal AWS keys.

---

## 26.1 About the Public Cloud Labs

- Labs use OffSec's **Public Cloud Lab** platform.
- No VPN required.
- Direct cloud interaction via Internet.

**Guidelines:**
- Do not attack non-lab assets.
- Do not share credentials or lab contents.
- Labs monitored; abuse = ban.

**Persistence:**
- Progress NOT saved between sessions.
- Labs auto-reset after 1 hr idle (max 10 hrs/session).
- Take notes to replicate steps across sessions.

---

## 26.2 Leaked Secrets to Poisoned Pipeline - Lab Design

**Lab Components:**
- Gitea → Source Code Management
- Jenkins → Automation
- Application → Target
- Kali Instance → Shell catcher, DNS preconfigured (CLI only)
- Custom DNS server → Used to resolve lab hostnames

**Host Mappings:**
| Component   | Subdomain              |
|-------------|------------------------|
| Gitea       | git.offseclab.io       |
| Jenkins     | automation.offseclab.io|
| Application | app.offseclab.io       |

---

## 26.2.1 Accessing the Labs

**Lab Setup Provides:**
- DNS server IP
- Kali IP + Password
- AWS account (zero permissions initially)

**DNS Configuration on Personal Kali:**

1. **Check active connections**
```bash
nmcli connection
```

2. **Set DNS server (example IP: 203.0.113.84)**
```bash
sudo nmcli connection modify "Wired connection 1" ipv4.dns "203.0.113.84"
sudo systemctl restart NetworkManager
```

3. **Optional: Add fallback DNS**
```bash
"203.0.113.84,1.1.1.1,8.8.8.8"
```

4. **Verify Configuration**
```bash
cat /etc/resolv.conf
nslookup git.offseclab.io
```

Example Output:
```
Server:         203.0.113.84
Address:        203.0.113.84#53

Non-authoritative answer:
Name:   git.offseclab.io
Address: 198.18.53.73
```

---

**Reminder:** New DNS IP issued every lab start. Remove DNS with:
```bash
sudo nmcli connection modify "Wired connection 1" ipv4.dns ""
```

---