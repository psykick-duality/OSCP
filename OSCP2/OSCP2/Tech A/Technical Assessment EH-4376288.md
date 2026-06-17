```
source venv/bin/activate
```

## Initial Setup

#### Start MongoDB

`sudo systemctl start mongodb sudo systemctl enable mongodb`

#### Set Up Python Backend

`cd backend python3 -m venv venv source venv/bin/activate  pip install --upgrade pip pip install -r requirements.txt`

Start the backend:

`python3 run.py web`

#### Set Up React Frontend

Open a **new terminal**, then:

`cd ~/Desktop/dev-lab-main/web npm install npm run dev`

Access: 
```
http://127.0.0.1:5015
```


### ✅ Summary of Additional Security Observations

|#|Issue|Risk Level|Notes|
|---|---|---|---|
|1|Stored XSS|🚨 Critical|Already known|
|2|No input validation|🚨 High|Both client + server|
|3|No auth on APIs|🚨 High|Open to anyone|
|4|No CSRF protection|⚠️ Medium|Risk in public deployment|
|5|No rate limiting|⚠️ Medium|Allows abuse|
|6|Wildcard CORS|⚠️ Medium|Bad in production|
|7|Data privacy (future fields)|⚠️ Medium|Depends on feature scope|

## Additional Security Concerns

| #   | Vulnerability                       | Severity  | Fix Recommendation          |
| --- | ----------------------------------- | --------- | --------------------------- |
| 1   | Stored XSS in name                  | 🔴 High   | Escaping/sanitization       |
| 2   | Missing input validation            | 🔴 High   | Use `pydantic` models       |
| 3   | Open CORS policy                    | 🔴 High   | Restrict `allow_origins`    |
| 4   | `innerHTML` used for rendering      | 🔴 High   | Use DOM-safe rendering      |
| 5   | No CSRF or rate limiting            | ⚠️ Medium | Add CSRF tokens, throttling |
| 6   | Wide HTTP method allowance          | ⚠️ Medium | Restrict methods in CORS    |
| 7   | No authentication or access control | ⚠️ Medium | Add user/session system     |
## **Issue 1: Fix New Button Misalignment**
#### ✅ Problem Description:

On the `/new` page, the **"New" button** is misaligned — it appears too far to the right and not vertically aligned with the input fields.


![[misalignment.jpg]]
#### **Before (Misaligned Button)**

The "New" button is **outside the form container**, causing misalignment:
![[MA1.jpg]]

#### **After (Aligned Button) — Fix Applied**

Moved the button **inside** the `.formContainer` → wrapped in a `.formItem` for consistent styling:
![[MA2.jpg]]

## **Issue 2: Name Input Not Appearing While Typing**

### ✅ Problem Description:

On the `/new` page, when the user types in the **"Full Name" input**, the text **doesn’t appear** — the field seems unresponsive.

---

### 🧠 Root Cause:

The input is rendered with a `value` prop (`this.name`) that never updates, and there's **no `onChange` handler**. In React, this creates a controlled input that doesn't change — the browser blocks user input.

### **Before (Broken Input Code)**

`// In constructor this.name = "";  // In render() <input   type="text"   className="form-control textbox"   id="name"   placeholder="Full Name"   value={this.name}  // 🔴 Not state-bound />`

- ❌ `this.name` is a plain variable (not reactive)
    
- ❌ No `onChange` to update value
    
- 🔴 Result: Input stays blank when typing

![[IA1.jpg]]
### Fix Applied

We:

- Moved `name` to `state`
    
- Added `onChange` handler
    
- Updated JSX accordingly

![[IA2.jpg]]

## **Issue 3: Dropdown Selected Item Not Highlighting**

---

### 📄 **Documentation for Issue 3**

---

### ✅ Problem Description:

In the `/new` form, the dropdown for selecting a device type (Laptop, Desktop, etc.) works functionally, but the **currently selected item is not visually highlighted** when the dropdown is opened.

---

### 🔎 Root Cause:

The `DropdownItem` component does **not receive any visual cue** (like a CSS class) based on whether it’s the currently selected value.

### File to Update:

- `web/src/components/dropdown/Dropdown.jsx`

### 🔴 **Before (Missing Highlight):**

Your map function for dropdown items likely looks like this (from `new.jsx`):

`{this.state.availableTypes.map((type) => (   <DropdownItem value={type} key={type}>     {type}   </DropdownItem> ))}`

No logic here to highlight the selected value.

![[DropDown.jpg]]

### ✅ Fix Applied:

Pass a `className` (or prop) that marks the selected value:

`{this.state.availableTypes.map((type) => (   <DropdownItem     value={type}     key={type}     className={this.state.type === type ? "selected" : ""}   >     {type}   </DropdownItem> ))}`

![[DD2.jpg]]


### Add Highlighting CSS

📍 File: `web/src/components/dropdown/Dropdown.css`

Add this at the bottom:

`.selected {   background-color: #d0eaff;   font-weight: bold; }`

![[DD3-css.jpg]]

### **Updated `Dropdown.jsx`** to compare dropdown item types safely:

`if (child.type === DropdownItem) {     items[child.props.value] = child; }`

## From
![[DD4.jpg]]

## To
![[DD5.jpg]]

### Result After Fix:

- When dropdown is open, the current selected item is clearly highlighted
    
- Improves usability and accessibility

![[DropDown2-Final.jpg]]

## **Issue 4: Add Success Message and Form Validation**

---

### 📄 **Documentation for Issue 4**

---

### ✅ **Problem Description**

When a user submits the form on the `/new` page:

- There is **no feedback** shown after submission
    
- The form fields **do not reset**
    
- There is **no validation** to ensure that both `name` and `type` are filled before submission
    

This causes confusion, especially when the form silently fails.

---

### 🧠 **Objectives**

- ✅ Show a **confirmation message** on successful submission
    
- ✅ Show an **error message** if the user submits empty fields
    
- ✅ Reset the form after success
    
- ✅ (Optional) Add basic **server-side validation**
    

---

### 🔧 **Fix Applied**

#### ✅ 1. Add `message` and `error` to state

```
this.state = {   name: "",   type: "Laptop",   availableTypes: ["Laptop", "Desktop", "Server", "Mobile Phone"],   message: "",   error: "" };
```

![[AM11-fix.jpg]]

![[AM1.jpg]]
---

#### ✅ 2. Modify `newResult()` function

```
async newResult() {   const { name, type } = this.state;    // Client-side validation   if (!name || !type) {     this.setState({ error: "Name and Type are required.", message: "" });     return;   }    const response = await fetch(`${BACKEND_URL}api/1.0/new`, {     method: "POST",     headers: {       "Content-Type": "application/json"     },     body: JSON.stringify({ name, type })   });    if (response.ok) {     this.setState({       name: "",       type: "Laptop",       message: "Record added successfully!",       error: ""     });   } else {     this.setState({ error: "Failed to add record.", message: "" });   } }
```
![[AM22-fix.jpg]]

![[AM2.jpg]]
---

#### ✅ 3. Add feedback display in render:

```
{this.state.message && <p className="successMessage">{this.state.message}</p>} {this.state.error && <p className="errorMessage">{this.state.error}</p>}
```
![[AM3-fix.jpg]]

![[AM3.jpg]]

#### ✅ 4**Backend Validation (Server-Side Enforcement)**

📍 File: `backend/api/results.py`

#### ✅ Original (insecure) version:

`name = body.get("name") mainType = body.get("type") results._result().new(name, mainType)`

![[AM4.jpg]]
#### ✅ Updated version with validation:

```
name = body.get("name") mainType = body.get("type")  if not name or not mainType:     raise HTTPException(status_code=400, detail="Name and Type are required.")  results._result().new(name, mainType)
```

![[AM44-fix.jpg]]
### ✅ **Result After Fix**

- 🟢 If the form is submitted successfully, the user sees:
    
    > “Record added successfully!”
    
- 🔴 If they leave the `name` field blank, they see:
    
    > “Name and Type are required.”
    

![[AddMessage 1.jpg]]

![[AddMessage2.jpg]]
    
![[AddMessageBURP.jpg]]
---

### 📌 **Impact**

- Immediate user feedback improves clarity
    
- Form feels responsive and usable
    
- Prevents empty/invalid data from being submitted


