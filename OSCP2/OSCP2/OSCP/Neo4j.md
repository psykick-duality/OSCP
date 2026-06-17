## ✅ Resetting Neo4j Admin Password (BloodHound)

### 🔹 1. Stop Neo4j

bash

CopyEdit

`sudo neo4j stop`

---

### 🔹 2. Reset the Password to a New One

Run:

bash

CopyEdit

`sudo neo4j-admin set-initial-password yournewpassword`

> Replace `yournewpassword` with something you'll remember like `bloodhound123`.

✅ This will override the old one.

---

### 🔹 3. Start Neo4j Again

bash

CopyEdit

`sudo neo4j start`

---

### 🔹 4. Log into BloodHound

When prompted by BloodHound GUI:

- **Username**: `neo4j`
    
- **Password**: `yournewpassword` (whatever you just set)
    

---

## ✅ Optional: Check Neo4j Logs

If you're unsure where Neo4j is installed or if it's running, try:

bash

CopyEdit

`neo4j status sudo journalctl -u neo4j`

Or use:

bash

CopyEdit

`ps aux | grep neo4j`