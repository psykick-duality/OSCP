### ✅ Step 1: Access the MongoDB Shell

Run:

`mongosh`

If you see a prompt like `test>`, you're inside the MongoDB shell.

> If `mongosh` doesn't work, try:
> 
> `mongo`

---

### ✅ Step 2: Show All Databases

`show dbs`

Look for the name of the database your app uses (e.g., `lab`, `devlab`, etc.).

---

### ✅ Step 3: Switch to Your App's Database

`use your_database_name`

Example:

`use devlab`

---

### ✅ Step 4: Show All Collections

`show collections`

You’ll likely see something like:

`results`

---

### ✅ Step 5: View Data

To see all entries in the collection:

`db.results.find().pretty()`

---

### ✅ Step 6: Remove All Data

To **delete all documents** in the `results` collection:

`db.results.deleteMany({})`

---

### ✅ Step 7 (Optional): Drop Entire Collection or Database

- Drop **just the `results` collection**:
    
    `db.results.drop()`
    
- Drop the **entire database**:
    
    `db.dropDatabase()`
    

---

### 🔁 Exit MongoDB Shell

`exit`