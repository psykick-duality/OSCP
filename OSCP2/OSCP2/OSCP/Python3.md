### [[Docker]] (Check this for running in 3.11)
## 🔄 Convert from Python 2 to Python 3

Many older public exploits use Python 2. To modernize:

- Replace `print` statements:
  ```python
  print "text"
  → 
  print("text")
  ```

- Update `urllib` / `requests` usage if needed

- Run 2to3:
  ```bash
  2to3 exploit.py -w
  ```

- Validate all `str` vs `bytes` operations


### ❌ Error:

```
TypeError: a bytes-like object is required, not 'str'
```

---

### 🧠 Root Cause:

In Python 3, `base64.b64encode()` requires a `bytes` object, not a `str`. So you need to **encode the string** before passing it to `b64encode()`.

---

### ✅ Fix:

Open `44976.py`, go to this line:

```python
b64 = base64.b64encode(txt_filename)
```

Change it to:

```python
b64 = base64.b64encode(txt_filename.encode())
```

If it’s later decoded again for use in a string context (like sending in a POST body), you might need to decode it too:

```python
b64 = base64.b64encode(txt_filename.encode()).decode()
```


This makes `b64` a string, which is typically what's expected in `requests.post()` data.

---

### 🛠 Quick Patch Summary:

- Before: ❌ `base64.b64encode(txt_filename)`
    
- After: ✅ `base64.b64encode(txt_filename.encode()).decode()`